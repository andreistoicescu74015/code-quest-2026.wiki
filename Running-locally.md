# Running locally

This page says how to install the application, start the server and the client, and check that a device can run it. [Architecture](Architecture) describes the parts that are started here.

## What you need

- Node.js 24.11 or later, with npm.
- For the phone: an Android phone with Expo Go from the Play Store, and the phone on the same network as the laptop. At the demo that network is the Wi-Fi hotspot of the laptop.

## Install

```
git clone https://github.com/andreistoicescu74015/code-quest-2026.git
cd code-quest-2026
npm install
```

The repository is one npm workspace, so this one command installs the client, the server and the protocol package. Nothing has to be compiled.

## Start the server

```
npm run start -w @cq/server
```

The server asks for the passphrase of its database and does not show it while it is typed. It needs at least 12 characters. The first start creates the folder `apps/server/data` with the encrypted database and a random salt. Every later start has to be given the same passphrase. With a wrong one the server stops and says that the database does not open.

The server listens on port 3000 on every network interface. `http://localhost:3000/health` answers `{"status":"ok"}` with the time when the server and its database are up.

| Setting | Default | Meaning |
|---------|---------|---------|
| `CQ_DB_PASSPHRASE` | asked at start | The passphrase, for the cases where it cannot be typed |
| `CQ_PORT` | `3000`, or `3443` when the server speaks HTTPS | The port the server listens on |
| `CQ_DATA_DIR` | `data` | The folder of the database |
| `CQ_TLS_CERT` | not set | The certificate of the server followed by the chain of its authority, as a PEM file. Set together with `CQ_TLS_KEY`, it makes the server speak HTTPS (see [Serve over HTTPS](#serve-over-https)) |
| `CQ_TLS_KEY` | not set | The private key of that certificate, as a PEM file |
| `CQ_WEB_ORIGINS` | `http://localhost:8081,http://127.0.0.1:8081` | The origins that the browser client is served from, separated by commas. An origin is the scheme, host and port of a page. The server lets a browser read its answers, and opens the real-time channel for a browser, only on pages of these origins. A client served from another port, or from another machine, has to be added here |

During development, `npm run server` restarts the server whenever a source file changes. It cannot ask a question at each restart, so it reads the passphrase from the environment. In PowerShell:

```
$env:CQ_DB_PASSPHRASE = 'a passphrase of your own'
npm run server
```

## Start the client

```
npm run mobile
```

This starts the Expo development server on port 8081 and prints a QR code.

- In a browser, open `http://localhost:8081`.
- On the phone, open Expo Go and scan the QR code.

The client looks for the server on port 3000 of the machine that served it: the laptop itself for the browser, and for the phone the address in the QR code. If the laptop has several network addresses and the QR code shows the wrong one, name the right one before starting. For the hotspot of a Windows laptop, in PowerShell:

```
$env:REACT_NATIVE_PACKAGER_HOSTNAME = '192.168.137.1'
npm run mobile
```

`EXPO_PUBLIC_API_URL`, set before the same command, makes the client use another server address.

## Serve over HTTPS

The server runs in one of two ways, and the client has to be started for the same one:

| | Without a certificate | With a certificate |
|---|---|---|
| The server is started with | `npm run start -w @cq/server` | the same command, after `CQ_TLS_CERT` and `CQ_TLS_KEY` are set |
| It listens on | plain HTTP, port 3000 | HTTPS, port 3443, TLS 1.3 only |
| The client is started with | `npm run mobile` | the same command, after `EXPO_PUBLIC_API_URL` is set to `https://<host name>:3443` |
| To see that it answers | `http://localhost:3000/health` | `https://<host name>:3443/health` |

One server process speaks one of the two. A server started without a certificate does not answer on port 3443, and one started with a certificate does not answer plain HTTP.

The server speaks HTTPS, and for the real-time channel WSS, which is a WebSocket over TLS, when it is started with a certificate. Two settings name the files, as absolute paths or as paths from `apps/server`. In PowerShell:

```
$env:CQ_TLS_CERT = '<path to fullchain.pem>'
$env:CQ_TLS_KEY = '<path to privkey.pem>'
npm run start -w @cq/server
```

With both settings the server listens on port 3443, unless `CQ_PORT` names another, and accepts TLS 1.3 and nothing below it. It does not answer plain HTTP on that port. With only one of the two settings it stops at start and says that they go together. At start the server prints the address it listens on and whether it speaks TLS. `https://<host name>:3443/health` then answers `{"status":"ok"}` with the time, where `<host name>` is the name that the certificate was issued for. [Architecture](Architecture#network) says where the certificate comes from and how that name leads to the laptop.

The client learns the address of the server when Metro starts. Metro is the part of the Expo development server that puts the code of the application together, and it reads the setting at that moment:

```
$env:EXPO_PUBLIC_API_URL = 'https://<host name>:3443'
npm run mobile
```

The phone and the browser both get that address: the phone when Expo Go loads the application again from the QR code, the browser when `http://localhost:8081` is reloaded. The address has to hold the host name and not an IP address, because a client accepts the certificate only for the name it was issued for. The self-test screen shows the address the client uses, and its row about the server answering passes when the device accepts the certificate.

Three things to know when changing from one way to the other:

- Both commands are run from the root of the repository. `npm run mobile` starts Metro in the folder of the client. Started by hand from the root, Metro finds no application and fails with `Unable to resolve "../../App"`.
- Metro reads `EXPO_PUBLIC_API_URL` when it starts, so it has to be stopped and started again after the setting changes. If the client still calls the old address, start Metro once with an empty cache: `npm run start -w @cq/mobile -- --clear`.
- A setting stays in the PowerShell window it was made in. To go back to plain HTTP, open new windows, or remove the settings first: `Remove-Item Env:CQ_TLS_CERT, Env:CQ_TLS_KEY, Env:EXPO_PUBLIC_API_URL`.

For the phone, the laptop needs its hotspot on and a connection to the internet: the phone looks the host name up through the laptop, and the name leads to the address of the laptop on the hotspot.

Over HTTPS the answers carry the `Strict-Transport-Security` header. A browser that has opened the server this way uses only HTTPS for that host name for a year, on every port, so a server without a certificate is afterwards opened in that browser as `localhost` or by its IP address.

## Check a device

The first screen of the client opens the self-test. Run it on every device before creating an account there. The application does not stop a registration on a device that fails it: the screen says not to create an account until every check passes, and the choice is the user's.

| Section | What it checks |
|---------|----------------|
| Cryptography | The primitives give the answers published in RFC 7748, RFC 8032, RFC 5869 and RFC 9180 and the same answer as OpenSSL for AES-256-GCM. The suite that wraps task keys, a hybrid of X25519 and ML-KEM-768, opens the test vector published for it in draft-ietf-hpke-pq-05, Appendix A.5. Random bytes come from the secure generator: the check runs with `Math.random` replaced by a function that fails, so a hidden fallback cannot pass |
| Keeping keys | A value written to the storage of the device can be read back. On the phone, a second run after closing and reopening Expo Go shows that the value survived |
| Network | The server answers `/health`, and a WebSocket to it stays open for 5 minutes. The WebSocket check needs an account that is logged in, because the server closes a channel that does not present a session within 5 seconds |

The screen explains what it checks. The cryptography section starts with a short text on how a task is protected and why the checks run on the device. Under each check it says what the building block is, what the application uses it for, and what the check does: what it feeds in, what it compares the result with, and where that answer was published. The result and the time of the check follow.

The last button of the screen, `Delete the accounts from this device`, exists for the demo, where the database of the server is emptied and the cast is registered again. After a second press it goes through the accounts of the device and deletes none that is still open on the server. For each one it asks the server for the state of the account:

| What the server says | What the button does |
|----------------------|----------------------|
| It does not know the account, as after its database was emptied | Deletes the account from the device, with its keys |
| The account is closed, and the answer carries the closing statement, which verifies with the account's own key on the device | Deletes the account from the device, with its keys |
| The account is closed, with no statement or with one that the account did not sign | Keeps the account and its keys, and says that the server reports the account as closed without a statement that the account signed. The word of the server alone deletes no key of an open account |
| The account is open, and it is the one that is logged in | Closes it as its profile does, with the same rule: an account that still holds a task is kept |
| The account is open, and it is not logged in | Keeps it. The user logs in to it and closes it from its profile, because only then can the application check that it holds no task |
| Nothing, because it does not answer | Keeps the account and deletes nothing of it |

The screen then lists what happened to each account, by its name. The list is still there after the logout that closing the logged-in account brings.

Notifications are checked from the inbox of an account, the screen named `Inbox`: the button `Send a test notification` raises a test notification. On the phone the application asks for the permission to show notifications when an account is opened, and Android grants it to Expo Go as a whole. In a browser the same screen has a button that asks for the permission, because a browser accepts the question only from a press.

## Run an attack

`apps/server/scripts/attack.ts` plays someone who controls the server and its database. It needs the passphrase in `CQ_DB_PASSPHRASE` and can run while the server is running. From `apps/server`:

| Command | What the attacker does | What a client shows afterwards | Undo |
|---------|------------------------|--------------------------------|------|
| `node scripts/attack.ts swap-key ioana` | Replaces the encryption key of an account with a key of their own, hoping to receive the next task meant for that account | The server sent an account whose keys fail verification, and it was left out | `restore-key ioana` |
| `node scripts/attack.ts swap-account ioana` | Registers an account of their own, with valid keys they signed, under the user name of another account, and hides the real one, hoping to receive the next task meant for that user | A device that had seen the real account under that user name warns, in the list and on the account's screen, that the name now points to a different account, shows both key fingerprints, and will not hand a task to it | `restore-account` |
| `node scripts/attack.ts read-tasks` | Prints everything the database holds about tasks | Nothing changes. The output is who wrote each event, who it gave the task to, and a body that is ciphertext, then the wrapped keys of the tasks: 1168 bytes each, which neither X25519 nor ML-KEM-768 alone opens | |
| `node scripts/attack.ts flip-byte` | Changes one byte of the newest stored event | The task is marked as damaged: the signature of the event no longer verifies | `restore-byte` |
| `node scripts/attack.ts forge-event` | Adds an event to the newest task in the name of its creator | The task is marked as damaged from that event, and the state before it is shown | `remove-forged` |
| `node scripts/attack.ts edit-audit` | Changes the outcome of the newest refused login in the audit log to `ok`, as someone with the database but without the key of the log would | Nothing changes on a client. `node scripts/audit.ts verify` names the entry | `restore-audit` |
| `node scripts/attack.ts add-member dan` | Adds an account to the stored roster of the newest group, with the version raised by one, hoping that the account receives the next task handed over to the group | A device that reads the groups again says on the screen `Groups` that it refuses the roster the server sent for that group, because it is not signed by the leader of the group. The group leaves the list and is not used on that device until the roster of the leader is back | `remove-member` |

A second script plays a client that was modified to break the rules of a task. It needs no passphrase, because it talks to the server through the API like any client, with keys of its own:

```
node scripts/rogue-client.ts ana
```

It creates a task, assigns it to the account named on the command line, uses the 3 delegations, and then delegates a fourth time. The server stores that event, because it cannot read it, and the named account sees it in the task marked as rejected. Then it sends a hand-over with a wrapped key for an account that its signed event does not name, and prints the refusal of the server, 422 `grant_mismatch`.

[Roadmap](Roadmap#attacks-shown) lists all the attacks of the demo and the slice that adds each one.

## Read the audit log

`apps/server/scripts/audit.ts` reads the audit log of the server. Like the attack script, it needs the passphrase in `CQ_DB_PASSPHRASE` and can run while the server is running. From `apps/server`:

| Command | What it prints |
|---------|----------------|
| `node scripts/audit.ts` | One line for each entry: its number, the time, the action, the outcome, the user name of the account that acted, the id of the task or account concerned, and the address the request came from |
| `node scripts/audit.ts verify` | When the chain is intact, the number of entries and the last keyed hash. Otherwise one line for every entry that does not verify, with the reason: its fields were changed, or it does not continue the entry in front of it, because an entry before it is missing or the hash of the entry in front of it was replaced. The number of entries and the last hash follow, and the exit code is 1 |
| `node scripts/audit.ts verify <entries> <last hash>` | The same check, and one more against the two values that an earlier `verify` printed: the entry at that position must still carry that hash. If the entry is gone or carries another hash, the script lists it with the entries that do not verify, and the exit code is 1. If it is there and the chain is intact, a second line says so. Anything other than a number and a hash of 64 hexadecimal digits is refused |

The script checks every entry, also the ones after an entry that fails. An edited entry cannot be put right without the key, so it is listed at every verification from then on, and a change made later appears as one more line next to it.

A log that was cut short at its end still verifies, and the server continues it with its next entry, so the count soon passes the old one. Note the number of entries and the last hash somewhere outside the server after each `verify`, and give them to the next one:

```
node scripts/audit.ts verify
# The chain is intact: 5 entries, last mac 7faf2526...

node scripts/audit.ts verify 5 7faf2526...
# Entry 5 does not verify: the log does not hold it as it was noted. The end of the log was removed after the note, or the log was started again.
# The log does not verify: 8 entries, last mac fb0db50f...
```

The hash is typed in full, all 64 digits. The two values cover the entries counted when they were noted. Entries written after the note and removed from the end before the next `verify` are not detected.

## Show the database at rest

A database is at rest when it lies on the disk and no program has it open. `apps/server/scripts/at-rest.ts` plays someone who copied the disk of the server in that state. It copies the files of the database to a temporary folder, works only on that copy, and deletes it at the end. Stop the server first, with Ctrl+C in its terminal: the server then closes the database, and what is left in its data folder is the one file `server.db` with the salt next to it. Like the attack script and the audit script, this one needs the passphrase in `CQ_DB_PASSPHRASE`. From `apps/server`:

```
node scripts/at-rest.ts
node scripts/at-rest.ts "Ana Pop"
```

The second form looks for one more text in the copy, for instance a name that the audience chooses.

| Step of the output | What it shows |
|--------------------|---------------|
| 1. The copy | The files that were taken, with their sizes: the database, and the salt, 16 random bytes that go into the key together with the passphrase and are not a secret. When the server is running, or was stopped without closing the database, two more files are there: the write-ahead file, in which SQLite keeps the pages written last, and the index of that file. The script then says so, copies them as well and goes on |
| 2. The first bytes of the copy | Every SQLite file that is not encrypted starts with the same 16 bytes, the text `SQLite format 3`. The script prints them above the first 16 bytes of the copy, which are different |
| 3. Opening the copy without the passphrase | Two attempts: one with no key, and one with a wrong passphrase, which is the right one with a character added. For each the script prints the error of the database library, `SQLITE_NOTADB`, "file is not a database". It is what the library says of any file in which it finds no database |
| 4. Opening the copy with the passphrase | The same copy opens with the key derived from the passphrase, and the script counts the accounts, the sessions, the groups, the events and the audit entries in it. It shows that the copy is the whole database of the server, and that the names of step 5 are in it |
| 5. Looking for the names | The script takes the user name and the display name of every account from the opened copy and looks for each of them in the bytes that were copied in step 1, written as UTF-8 and as UTF-16. None is there. A name shorter than 4 bytes is looked for together with the name that its row holds next to it, because 3 given bytes turn up by chance among the bytes of an encrypted file, which look random: in a megabyte, in about one run out of 16 |

The exit code is 0 only when every step ended this way. With a wrong passphrase in `CQ_DB_PASSPHRASE` step 4 fails, and with a database that holds no account yet step 5 has nothing to look for. Both end with the exit code 1.

A test of the server, `apps/server/test/atrest.test.ts`, makes the search of step 5 on a temporary database: for the names of three accounts and of a group, for the action recorded in an audit entry, and for the text `SQLite format 3` of step 2. It runs while the database is open, so the write-ahead file is searched too. The test then takes the encryption off the same database and repeats the search, which now finds every text. This second half is a control: it shows that the search finds the names when they are readable, so finding none in the encrypted files is the work of the encryption.

[Security model](Security-model#three-layers-and-what-each-one-is-for) sets this layer next to the other two and says where it stops.

## Tests

```
npm test
npm run typecheck
```

`npm test` runs the tests of the protocol package and of the server with the test runner built into Node. The tests of the server use a temporary database and do not touch `apps/server/data`.

The tests of the protocol package also run the cryptography against published test vectors: 880 cases of Project Wycheproof for X25519, Ed25519, AES-256-GCM and HKDF, 80 cases of NIST for ML-KEM-768, and the vectors of the hybrid KEM from its two drafts and from NIST. The vector files are in `packages/protocol/test/vectors`, with a `README.md` that gives the source of each, and [Security model](Security-model#how-the-cryptography-was-tested) says what they cover.
