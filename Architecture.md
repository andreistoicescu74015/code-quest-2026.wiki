# Architecture

This page describes the parts of the application, what each one is built with, how a change travels between them, and why these technologies were chosen over the alternatives. [Product requirements](Product-requirements) says what the application has to do, and [Security model](Security-model) explains the cryptography. [Roadmap](Roadmap) shows which parts are built so far.

## Parts

```mermaid
flowchart LR
    subgraph ends ["Devices of the participants: tasks are readable here"]
        phone["Phone<br/>Expo Go on Android"]
        browser["Browser<br/>web build of the same code"]
    end
    subgraph laptop ["Server: ciphertext and directory data"]
        api["API<br/>Fastify on Node"]
        db[("Database<br/>one encrypted SQLite file")]
    end
    phone -- "HTTPS and WebSocket over TLS 1.3" --> api
    browser -- "HTTPS and WebSocket over TLS 1.3" --> api
    api --> db
```

| Part | Folder | Built with | Role |
|------|--------|------------|------|
| Client | `apps/mobile` | React Native 0.88 with Expo SDK 58, Expo Router, TypeScript | The screens, the local storage and the synchronization. It runs in Expo Go on an Android phone and, through react-native-web, in a desktop browser |
| Protocol package | `packages/protocol` | TypeScript, `@noble/curves`, `@noble/hashes`, `@noble/ciphers`, `hpke` with `@panva/hpke-noble`, `zod` | Everything the other parts have to agree on: the shapes of requests, the encryption and the signatures, and the rules of a task |
| Server | `apps/server` | Node 24, Fastify 5, SQLite through `better-sqlite3-multiple-ciphers` | Accounts, public keys and groups, storing and forwarding encrypted events, the audit log |

The line that matters in the diagram is the one between the two boxes. Task content exists in readable form only to its left. The server holds ciphertext, and the keys that open it never reach it.

An AI agent that carries out a task (bonus A2) was designed as a third kind of client, a command-line program on the same API, and was not built. The [Roadmap](Roadmap) says why.

## Repository

The repository is one npm workspace. One `npm install` at the root serves every part, and the protocol package is used by the others as source, without a build step.

```
apps/
  mobile/        the client: screens, store, synchronization, storage
  server/        the API, the database module, the audit log, the scripts of the demo
packages/
  protocol/      schemas, cryptography, rules of a task, and their tests
```

## Protocol package

The same code encrypts a task on the phone and in the browser, and the same code verifies it. The server uses the package to check signatures and to validate requests. Because it is one package, a test that passes in Node covers every device.

Each module is one file in `packages/protocol/src`:

| Module | Holds |
|--------|-------|
| `encoding` | base64url, UTF-8 and the signing inputs |
| `crypto` | The primitives, each behind one function: SHA-256, HKDF, AES-256-GCM, Ed25519, X25519 and the random generator |
| `account` | The id of an account, its signed key bundle, the fingerprint, the two proofs of a login and the statement that closes an account |
| `event` | Encrypting, signing, verifying and decrypting an event, and its hash |
| `wrap` | The key pair that task keys are wrapped for, wrapping a task key for a recipient with HPKE, and unwrapping it |
| `task` | The function that turns a list of events into the state of a task and applies the rules |
| `roster` | The id of a group, and signing and verifying its roster |
| `schemas` | The schema of every request and response, shared by client and server |
| `selftest` | The checks against published test vectors that run on every device |

The package uses no feature of Node, of the browser or of React Native. Its one outside need is the secure random generator, `crypto.getRandomValues`. The browser and Node have it built in. The JavaScript engine of the phone does not, so the entry file of the application, which runs before any other code, sets it to `getRandomValues` from `expo-crypto`. That function calls the generator of Android and has no fallback. Two other functions that look equivalent can fall back to `Math.random` (`getRandomBytes` in the same module, and the `expo-standard-web-crypto` package), and the application uses neither.

HPKE needs both of its packages on the phone: `hpke` alone runs on WebCrypto, which the phone does not have, and `@panva/hpke-noble` makes it run on the `@noble` primitives.

## Client

| Layer | What it does |
|-------|--------------|
| Screens | Login and registration, the task list, a task with its chain, groups, people, the inbox, the local log, the profile and the self-test |
| Store | Holds the tasks, the accounts they name and the inbox in memory. Screens redraw when it changes. Groups are read from the server each time a screen that shows them opens |
| Synchronization | Calls the API, keeps the cursor in memory, listens on the WebSocket and connects again when the connection drops |
| Protocol package | Verifies and decrypts what arrives, and encrypts and signs what leaves |
| Storage | The private keys and the session token in the secure storage of the device. The inbox, the local log and what the device remembers about user names and groups in AsyncStorage. No task is stored: [Data model](Data-model#what-a-client-stores) has the list |

Four small files in `apps/mobile/src/platform` have one version for the phone and one for the browser, and the bundler picks the right one: the key storage (Android Keystore through `expo-secure-store`, or the storage of the browser profile), the storage of the session token, the notifications (`expo-notifications`, or the Notification interface of the browser), and the file that sets up the random generator.

The client decides the rules of a task. The server cannot read a hand-over, so it cannot count delegations. Each client computes the state of a task from its events and rejects an event that breaks a rule, whoever wrote it.

The cryptography runs as JavaScript, so on a phone verifying signatures is the slow part of reading a task. While the application runs, the client keeps the state it computed for each task. A synchronization brings only the events after the cursor, and they are read as the continuation of that state, so an event is verified once. When the application starts, and when the user reloads the list, the whole history of every task is fetched and verified again, which is also how a history that was changed on the server comes to light.

Everything the client stores is kept apart for each account, which is what lets several accounts use one phone in turn and several tabs of one browser hold different accounts.

## Server

The server is one Node process and one database file.

| Piece | What it does |
|-------|--------------|
| Routes | One file for each area: authentication, accounts, groups, and tasks with their synchronization. Each route declares the schema of its request and response |
| Validation and documentation | The schemas validate every request, and the OpenAPI document served at `/docs` is generated from them |
| Database module | The only place that runs SQL. It opens the encrypted file with a key derived from a passphrase that is given when the server starts, and stops with a clear error when the passphrase is wrong |
| Real-time hub | Keeps the open WebSocket of each account and sends a signal when an event is stored for a task that account can read |
| Audit log | Records every authentication attempt and every request that changes data, with its outcome. The entry is written when the answer is ready, so a client that hangs up before reading the answer is recorded all the same |
| Protection | A limit on requests per address and per account, security headers, and a list of the origins that the browser client may come from, used for cross-origin requests and for the real-time channel alike |

What the server checks about a task is structural: who is asking, whether the signature is valid, whether the event continues the stored chain, and whether the wrapped keys match the recipients that the author signed. [API](API) lists these checks.

## How a change travels

Completing a task shows the whole path. The other operations follow the same one.

```mermaid
sequenceDiagram
    participant Z as Z's client
    participant S as Server
    participant O as Clients of the other participants
    Note over Z: encrypt and sign the completion event
    Z->>S: POST /v1/tasks/{id}/events
    Note over S: check the signature and the chain<br/>store the event, write the audit entry
    S-->>Z: 201
    S-->>O: WebSocket: changed
    O->>S: GET /v1/sync
    S-->>O: the new event, still encrypted
    Note over O: verify and decrypt the event<br/>recompute the state: completed<br/>add an inbox entry, show a notification
```

The WebSocket carries only the signal that something changed. Content always travels through the synchronization route, so there is one path to verify, and a client that was offline or missed the signal catches up the next time it synchronizes: when it reconnects, and when the application returns to the foreground.

A participant is informed in three ways, from the most reliable to the least: an entry in the inbox of the application, which survives being offline; a banner inside the application while it is open; and a system notification. Expo Go on Android cannot receive push notifications from a server, and Android suspends an application within seconds of it leaving the screen. The system notification is therefore raised by the application itself, while it is open, and a participant whose application was closed or in the background finds the notice in the inbox on returning. The notification names the person who completed the task and not the task, because a notification can be read on a locked screen.

## Network

At the demo the server runs on a laptop, and the phone joins the Wi-Fi hotspot of that laptop, where the laptop has the address `192.168.137.1`.

- The server listens for HTTPS and WebSocket connections on one port, 3443, and accepts TLS 1.3 and nothing below it.
- Its certificate comes from Let's Encrypt, for a host name at DuckDNS, a free dynamic DNS service, whose record points to the hotspot address of the laptop. The certificate is obtained with the DNS challenge of the ACME protocol, because the address is private and cannot be reached from the internet. Expo Go accepts only the certificate authorities built into Android, so a self-signed certificate, or one from a private authority installed on the phone, would be refused.
- The phone has to resolve that host name, and the lookup goes out through the laptop's own internet connection. The traffic itself stays inside the hotspot network.
- The browser client is opened from `http://localhost:8081` on the laptop and calls the same server. That address is its origin: the scheme, host and port that a page was loaded from. A page of any other site, open in the same browser, can try to call the server too, so the server keeps one list of the origins it serves, the setting `CQ_WEB_ORIGINS`. It lets a browser read its answers only on pages of these origins. It opens the real-time channel for these origins, for its own address, which is the origin that the application on the phone sends, and for a client that names no origin because it is not a browser. A WebSocket request from any other origin is refused with 403.
- TLS ends in the server process itself. No tunnel or proxy of a third party sits between the phone and the server.

The client reads the address of the server from its configuration, and the server speaks TLS when it is started with the two files of the certificate ([Running locally](Running-locally#serve-over-https) gives the settings). Started without them, as on a development machine or when the host name cannot be resolved, the server is reached over plain HTTP inside the hotspot network, on port 3000. In that mode the session token and the authentication key cross the hotspot network unprotected by TLS, and someone on that network could read the directory data or alter an answer to an account search. Task content is protected in the same way in both modes: it is encrypted and signed before it leaves the device, so a stolen session token can fetch only ciphertext and cannot write an event in anyone's name.

## Choices

| Choice | Reason | Considered instead |
|--------|--------|--------------------|
| One client for the phone and the browser | The phone runs the application in Expo Go, without a native build. The same code in a browser gives the demo its second and third user on one laptop | A second phone; a separate web application |
| Cryptography in JavaScript, from `@noble` | Expo Go cannot load native modules that it does not already contain. One implementation runs on every part, so one set of tests covers them all. Its libraries for curves, hashes and ciphers are audited; the one for ML-KEM is not yet, which the tests answer with a comparison against OpenSSL | Native crypto modules, which need a native build; WebCrypto, which the JavaScript engine of the phone does not have; `expo-crypto`, which has AES-GCM, SHA-2 and random bytes but no curves and no HKDF |
| HPKE to wrap the task key | A published standard with test vectors, in place of a construction made for this project | A hand-built combination of X25519, HKDF and AES-GCM; RSA-OAEP, which needs 3072-bit keys for the same strength |
| A hybrid KEM inside HPKE: X25519 with ML-KEM-768 | The server keeps every wrapped key for as long as its task exists, so a copy taken today could be opened by a quantum computer built later. With the hybrid, an attacker has to break both mechanisms, and the suite has a published test vector that the self-test opens on every device | X25519 alone, which HPKE defines in its RFC and which stays the fallback if the phone cannot run the hybrid fast enough; ML-KEM alone, which would rest on an algorithm from 2024 and on code that is not audited yet |
| Private keys that stay on one device | No password is involved in the encryption, so its strength does not depend on what a user chooses. Stretching a password properly is also out of reach in Expo Go: written in JavaScript, it would take minutes on a phone | Keys encrypted under a password and stored on the server, which would allow a second device but would make the password the weakest point |
| AES-256-GCM for events | It is the cipher that NIST SP 800-57 measures strength against, and NIST SP 800-38D states the rule for random nonces | XChaCha20-Poly1305, which has no lookup tables and a longer nonce, but is not a published standard |
| A task as a chain of signed events | The server cannot read a task, so it cannot update one. An append-only chain needs no reading, every event names and proves its author, and the assignment chain on the card is computed from the same events | One encrypted document per task, replaced on every change: no history, no per-author signature, and the last writer wins |
| Fastify | One schema per route gives the validation, the types and the API documentation. The WebSocket shares the port of the API. It runs as TypeScript without a build step | NestJS, which needs a compile step and has more to explain; Hono; Express |
| SQLite in one encrypted file | The whole file is encrypted, schema and indexes included, which is what the bonus A1 asks for. There is no database server to start before a demo | PostgreSQL with pg_tde and MariaDB, which leave catalogs or metadata readable and need Docker; the SQLite built into Node, which cannot encrypt |
| SQL written by hand | The server has 10 tables and a handful of queries | Prisma, whose SQLite adapter is tied to the driver without encryption; Drizzle; Kysely |
| TypeScript run directly by Node 24 | Node removes the type annotations itself, so the server and the protocol package need no build | `tsx`, kept as the fallback; compiling with `tsc` |
| WebSocket as a signal, HTTPS for content | The same code works in React Native and in a browser, and a missed signal loses nothing | Server-sent events, which are one-way; polling; pushing the content itself on the socket, which would make two delivery paths |
| AsyncStorage for the cache and the local log | It works in Expo Go and in the browser with no configuration | `expo-sqlite`, which on the web needs WebAssembly and special response headers; the file system module, which has no web version |

## When something fails

| Failure | What happens |
|---------|--------------|
| The server restarts | The database is on disk, so nothing stored is lost. Clients reconnect the WebSocket and synchronize from their cursor |
| A client loses the network | It keeps what it has, says in words that the server cannot be reached, and synchronizes when the network returns |
| A call gets no answer | After 20 seconds the call counts as failed. Synchronizations run one after another, so without this limit one unanswered call would hold back every later one |
| A request is sent twice | An event that is already stored is recognized by its position and hash, and the second request succeeds without storing anything |
| Two clients append to a task at the same time | The second is refused with `stale_head`, synchronizes, applies the rules again and sends its event again if it is still valid |
| A client floods the server | The server answers 429 after the limit for that address or account |
| The database file is copied or the disk is lost | The copy is encrypted and useless without the passphrase. A backup is a copy of the same file |

## Tests

| Level | What is checked | With |
|-------|-----------------|------|
| Protocol | The published test vectors of X25519, Ed25519, HKDF, AES-GCM, HPKE and the hybrid suite that wraps task keys; the hybrid KEM against the same one put together from the primitives of OpenSSL; every rule of a task, with its refusals; that a changed byte anywhere in an event or in a wrapped key is detected | The test runner built into Node |
| Server | Every route, with its refusals (401, 403, 404, 409, 422, 429), against a temporary database | The test runner built into Node and Fastify's request injection |
| End to end | Accounts that register, create a task, hand it over and read it, through the routes of the server | Server tests whose clients are built on the protocol package, as the application is |
| Interface | The steps of each slice, in the browser and on the phone | In the browser by scripts that drive headless Edge, which are not in the repository. On the phone by hand |
| Evidence for the demo | The stored rows are ciphertext; a copied database does not open; a modified event is rejected; the audit chain verifies | Scripts in `apps/server/scripts` |
