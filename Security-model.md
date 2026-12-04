# Security model

This page describes how the application keeps a task confidential, intact and attributable to its authors: who can attack it, which keys exist, which algorithms are used and at what strength, and what the design does not protect against. It covers criteria C5 and C11 in [Requirements](Requirements). [Data model](Data-model) lists the fields named here.

## What is protected

Everything attached to a task is encrypted on the device of its author and decrypted only on the devices of its participants: the title, the description, the deadline, the target of every hand-over and the note of the completion. This is end-to-end encryption. The two ends are the participants, and the server between them holds no key that opens a task.

The server works on what remains in clear, which is what it needs in order to deliver a task to the right accounts:

| The server reads | The server cannot read |
|------------------|------------------------|
| User names, display names and public keys | Passwords and private keys |
| Groups, with their names, members and roles | The title, the description and the deadline of a task |
| Who wrote each event of a task, when, which accounts it gave the task to, and its size rounded up to a multiple of 256 bytes | The body of any event: what was created, which account or group a hand-over named as its target, the note of a completion |

The second row on the left has a consequence that this page states plainly. From who gave the task to whom, the server knows the shape of the assignment chain and the number of hand-overs. An event that gives the task to no one is, in this version, a completion, so the server can also tell that a task was completed and when. It cannot tell what the task is.

The chain drawn on a task card is built from the same signed events that hand out the task key. The server stores a wrapped key only for the accounts that an event names as its recipients, and a client draws every recipient, including those of a hand-over it rejected. The accounts on the card are therefore the accounts that were given the key.

## Who can attack

| Attacker | What they can do | What stops them |
|----------|------------------|-----------------|
| Someone who listens on the network | Record or change the traffic | TLS between client and server, and under it the encryption and the signatures of every event |
| Someone who copies the database of the server | Read every stored row | Task content is ciphertext, and the keys that open it are not on the server. The database file is also encrypted at rest (bonus A1) |
| The server operator, or someone who controls the server | Read and change stored data, answer requests falsely | Cannot read a task. Cannot forge or alter an event, a key bundle or a group roster, because each is signed with a key the server does not have. What the operator can still do is listed under [limits](#limits) |
| An account that does not participate in a task | Ask the server for it | The server refuses, and without a wrapped key the events could not be decrypted anyway |
| A participant who breaks the rules of a task | Write an event the rules forbid, such as a fourth delegation, or try to give the key to an account without showing it | Every client checks every event against the rules and rejects the ones that break them. The recipients are part of what the author signs, and the server stores no key for anyone else |

## Algorithms and strength

| Purpose | Algorithm | Parameters | Strength |
|---------|-----------|------------|----------|
| Encrypting an event | AES-256-GCM (NIST SP 800-38D) | 256-bit key, random 96-bit nonce, 128-bit tag | 256 bits |
| Wrapping a task key for a participant | HPKE in base mode (RFC 9180) with the hybrid KEM MLKEM768-X25519, HKDF-SHA256 and ChaCha20-Poly1305 | Suite 0x647a, 0x0001, 0x0003, one of the suites of draft-ietf-hpke-pq-05 (its Appendix A.5) | 128 bits, the level its combination of the two mechanisms aims at. Against today's computers it rests on X25519 (NIST SP 800-186, Table 1). Against a quantum computer it rests on ML-KEM-768, which FIPS 203 places in security category 3 |
| Signing | Ed25519 (RFC 8032, FIPS 186-5) | 256-bit keys | 128 bits (FIPS 186-5) |
| Hashing | SHA-256 (FIPS 180-4) | 256-bit output | 128 bits against collisions (NIST SP 800-57 Part 1, Table 3) |
| Identifying an account or a group | The first 16 bytes of a SHA-256 hash | 128-bit identifier | 128 bits against a second input with the same identifier |
| Storing the password check on the server | scrypt (RFC 7914) | N = 2^17, r = 8, p = 1, 16-byte random salt | Bounded by the password. It does not protect task content |
| Transport | TLS 1.3 (RFC 8446) | | 128 bits or more |
| Database of the server at rest | ChaCha20-Poly1305, applied to each page | 256-bit key | 256 bits |

The brief asks for at least 128 bits of security. The primitives that set the level of this design are the two on Curve25519, and NIST rates both at 128 bits:

- NIST SP 800-186, Table 1, lists Curve25519 and Edwards25519 at a security strength of 128 bits, in the same row as P-256.
- FIPS 186-5 approves Ed25519 for signatures, with "128 bits of security strength for Ed25519".
- NIST SP 800-57 Part 1 Rev. 5, Table 2, gives the comparable sizes for 128 bits: AES-128 among symmetric ciphers, 3072-bit keys for RSA, and elliptic curves of 256 to 383 bits. Its Table 4 rates 128 bits as acceptable beyond 2030.

RFC 7748, which defines X25519, is more exact about the same curve: it puts the cost of the best known attack "slightly under the standard 128-bit level" and accepts this "because the standard security levels are primarily driven by much simpler, symmetric primitives where the security level naturally falls on a power of two". The classification by NIST above is the one this page relies on. A design that must stay above 128 bits under every reading can use the 448-bit curves, which the same libraries and HPKE support, at a cost in speed on a phone.

The key of a task is wrapped with two mechanisms at once, X25519 and ML-KEM-768, and stays secret as long as one of them holds. [Against a quantum computer](#against-a-quantum-computer) says why, what it covers and how it was tested.

Every key that protects task content is random. No password is part of the encryption: the password only opens a session with the server.

Strength and approval are two different things. FIPS 186-5 approves Ed25519 for signatures. NIST SP 800-56A Rev. 3 does not list Curve25519 among its curves for key agreement, although RFC 7748 defines it for that purpose and TLS 1.3 uses it. ML-KEM, the other half of the key wrap, is a NIST standard (FIPS 203). For a deployment that must use only NIST-approved curves, the same HPKE draft defines the hybrid over P-256, MLKEM768-P256.

The same implementation of these algorithms runs on the phone, in the browser, on the server and in the tests: the `@noble` libraries, written in JavaScript. For three of them, the curves, the hashes and the ciphers, their documentation names independent audits of earlier versions. The fourth, `@noble/post-quantum`, which brings ML-KEM-768, has none: its documentation says "The library has not been independently audited yet". That is one reason why ML-KEM is used only together with X25519, and why the tests of the project compare it with a second implementation. HPKE comes from the `hpke` library, with the `@panva/hpke-noble` package that makes it run on those same primitives.

### Random numbers

Every key and every nonce comes from the secure random generator of the platform. The browser and Node provide it as `crypto.getRandomValues`. The JavaScript engine of the phone does not, so the first file the application loads on the phone sets `crypto.getRandomValues` to the function of the same name in `expo-crypto`, which calls the generator of Android and has no fallback. The cryptographic libraries stop with an error when the function is missing. The application never uses a source that can fall back to `Math.random`.

## Keys

| Key | Kind | Lives | Used for |
|-----|------|-------|----------|
| Signing key of an account | Ed25519 pair | Private half only on the device where the account was registered; public half on the server | Signing events, the key bundle, group rosters and the login challenge |
| Encryption key of an account | Pair of the hybrid KEM MLKEM768-X25519: a secret seed of 32 bytes, and a public key of 1216 bytes (1184 of ML-KEM-768, then 32 of X25519) | Same | Receiving the keys of tasks |
| Task key | 32 random bytes, one per task | Wrapped once for each participant, on the server | Encrypting the events of the task |
| Session token | 32 random bytes | On the device; the server stores its hash | Authenticating requests |
| Database key and audit key | 32 bytes each | In the memory of the server. Both are derived from a passphrase given when the server starts, which is not written to disk | Encrypting the database file; chaining the entries of the audit log |

## Account

### Registration

The device generates the two key pairs from random bytes and keeps the private halves in its own storage (see [transport and storage](#transport-and-storage)). They never leave the device, in any form. It then signs a key bundle that ties the public halves to the user name, the display name and the kind of the account. The signing input is `["cq1.keys", username, displayName, kind, signPub, boxPub, createdAt]`.

The id of the account is computed from the signing key, as the first 16 bytes of its SHA-256 hash. Anyone who holds an account id can therefore check that a signing key belongs to it, and through the signed bundle that the encryption key, the names and the kind do too. The server cannot swap a key for an id that is already known, and cannot present an agent as a person. Finding a second key for an existing id takes about 2^128 hash computations. Finding two keys that share an id takes about 2^64, and gains nothing: both keys would belong to the attacker's own account.

### Login

Logging in takes two proofs: knowing the password and holding the private signing key.

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Server
    D->>S: challenge(user name)
    S-->>D: 32 random bytes, valid for 60 seconds
    Note over D: authKey = HKDF-SHA256(password, salt = "cq1.auth." + user name, 32 bytes)<br/>sig = Ed25519(signing key, ["cq1.login", user name, challenge])
    D->>S: login(user name, authKey, challenge, sig)
    Note over S: check that the challenge is its own and unused<br/>verify sig with the account's signPub<br/>compare scrypt(authKey, salt) with the stored hash
    S-->>D: session token
```

What each part does, and does not do:

- The device sends `authKey` and not the password, so the password itself does not reach the server or its logs. HKDF is fast, so someone who obtains `authKey` can test password guesses against it. TLS protects it on the way.
- The server stores only a scrypt hash of `authKey`, so a copy of the database does not let anyone log in or test guesses quickly.
- The signature means a stolen password is not enough: a device that does not hold the private key cannot sign the challenge. The server checks the signature before it computes scrypt.
- The password guards sessions. It does not guard task content, which no password can open.

Several accounts can use one device in turn. Each account has its own entries in the storage of the device, and logging out removes the session token and keeps the keys.

## Task

### Creating a task

The device draws a random task key and a random task id, encrypts the body of the first event, signs the envelope, and wraps the task key for the creator's own encryption key, so that the creator can open the task again in a later session.

### Encrypting and signing an event

```
aad        = ["cq1.event.aad", taskId, seq, prev, author]
ciphertext = AES-256-GCM(taskKey, nonce, padded body, aad)
sig        = Ed25519(author signing key,
                     ["cq1.event", taskId, seq, prev, author, createdAt, recipients, nonce, ciphertext])
hash       = SHA-256(signing input, followed by sig)
```

A signing input is the UTF-8 text of a JSON array with a fixed order of elements. Its first element is a label that says what is being signed, so that a signature made for one purpose is never valid for another. The arrays hold only strings, integers and lists of these, with byte values in base64url and lists of ids sorted, so every platform produces the same bytes.

Each choice above closes one attack:

- `prev` is the hash of the previous event, so the events of a task form a chain. Removing, reordering or replacing an event in the middle changes every later hash.
- The associated data binds the ciphertext to its task, its position and its author. A ciphertext copied into another task, another position or under another author's name does not decrypt.
- The signature covers the ciphertext and the whole envelope. The server checks it before storing the event, and every participant checks it again before trusting the event, so neither a stranger nor the server can write an event in someone else's name.
- `recipients` lists the accounts that the event gives the task key to. It is signed, and the server refuses a request whose wrapped keys are for any other set of accounts. A participant cannot hand the key to an account without that account appearing in the signed history.
- The body is padded with spaces to the next multiple of 256 bytes before it is encrypted, so the size of an event does not give away the length of a title or of a description.
- The nonce is random, 96 bits long, and drawn again for every encryption, including when an event is sent again after a refusal. NIST SP 800-38D allows random nonces of this length for at most 2^32 encryptions with one key. A task key encrypts the events of one task, and the server accepts at most 64 of them.

### Handing a task over

To give an account access, a participant wraps the task key for that account's encryption key with HPKE:

```
info                = ["cq1.wrap", taskId, recipient id]
(enc, wrappedKey)   = HPKE.SealBase(recipient boxPub, info, aad = empty, taskKey)
wrap                = enc, followed by wrappedKey
```

For every wrap HPKE does two things with the recipient's public key. It encapsulates a random secret for the ML-KEM-768 half, which gives a ciphertext of 1088 bytes, and it makes a fresh X25519 key pair and combines it with the X25519 half. The two secrets are hashed together, with SHA3-256, into one shared secret. From that secret and from `info` HPKE derives a ChaCha20-Poly1305 key and encrypts the task key with it. `enc` is the ML-KEM ciphertext followed by the public half of the fresh X25519 pair, 1120 bytes, and the whole wrap has 1168. The private half of the fresh pair is discarded, so only the recipient's private key can compute the shared secret again, and it needs both of its halves to do so. Binding `info` to the task and to the recipient means a wrap cannot be reused for another task or presented to another account.

HPKE in base mode does not say who the sender was. The hand-over event does: its author signs it, its envelope lists the recipients, and its encrypted body names the target. For a group, the body also carries the signed roster that the author used, so every participant can check, now and later, that the recipients were the members of the group at that moment.

```mermaid
sequenceDiagram
    participant Y as Y's device
    participant S as Server
    participant Z as Z's device
    Note over Y: check Z's key bundle against Z's id<br/>wrap the task key for Z<br/>encrypt and sign the hand-over event
    Y->>S: append event, with the wrap for Z
    Note over S: check the signature, that the event continues<br/>the chain, and that the wraps match the recipients.<br/>Store both, without reading the body
    S-->>Z: signal on the real-time channel
    Z->>S: synchronize
    S-->>Z: the wrap and the whole history of the task
    Note over Z: unwrap the task key<br/>verify every event from the first<br/>apply the rules of the task
```

### Reading a task

A device that receives a task unwraps the task key, then walks the events from the first. For each one it verifies the signature, the link to the previous event and the decryption, and then applies the rules of the task, as listed in [Data model](Data-model#the-state-of-a-task). The limit of 3 delegations and the rule that an account cannot receive a task twice are checked here, on every device, because the server cannot read a hand-over.

Two kinds of failure are treated differently:

- An event that is intact but breaks a rule is not applied. It is shown as rejected and recorded in the local log, and the events after it are still read.
- An event whose signature, link or decryption fails means the history was damaged or forged from that point. The device shows the state before that event, marks the task as damaged, and reads nothing after it.

A device shows a task, and lets its user write to it, only when the first event verifies and decrypts with the unwrapped key and the account of the device is a participant in the computed state. This also covers a wrapped key made by someone who is not a participant: it opens nothing in the real history, so the task is not shown.

A device remembers the hash of the last event it verified for each task and accepts only events that extend it. Whatever the server sends later for positions the device has already read is skipped, so a server that sends an older history again cannot take back a verified event, such as a completion. If the server presents a different event at the last verified position, the device keeps what it had, marks the task as being in conflict and writes nothing more to it. The task screen shows the position and the first 8 hexadecimal digits of that hash, so two participants can compare what they see.

This memory lasts while the application runs. The verified events are not kept on the device between starts yet, so at a start, and when the user reloads the list, the history comes from the server again and is verified from its first event.

The server adds its own checks, which need no reading: an event must continue the stored chain exactly, which gives all participants the same order of events, and the wrapped keys must match the signed recipients.

## Groups

A group is defined by its roster: the id and name of the group, its leader, its members with their roles, and a version number. The leader signs it, with the signing input `["cq1.roster", groupId, salt, version, leader, name, members]`, where `members` is a list of `[id, role]` pairs sorted by id.

The id of a group is computed from its leader, as the first 16 bytes of the SHA-256 hash of `["cq1.group", leader, salt]`, with `salt` drawn at random when the group is created. A client rejects a roster whose leader does not produce the id of the group, so no other account, the server's own accounts included, can sign a roster for it. A client also remembers the highest version it has seen for each group and rejects a lower one, so the server cannot bring back a roster that the client has already seen replaced.

## Knowing that a key is the right one

The server hands out the public keys, so a server under an attacker's control could answer a search for a user name with an account the attacker made. Three things limit this:

- An account id is the fingerprint of its signing key. Once a device knows an id, from an earlier search or from inside a signed event, no other key is accepted for it.
- A device remembers which id it saw first for each user name and warns if the server later answers with another.
- The profile screen shows the fingerprint as 8 groups of 4 hexadecimal digits. Two users who compare them, by reading them out or by scanning a QR code, know that no one stands between them. The interface marks an account as confirmed after that.

## Transport and storage

- Client and server talk over TLS 1.3, for both the HTTPS routes and the WebSocket. TLS protects what end-to-end encryption does not cover: the directory data, the session token, the authentication key and the metadata of each request.
- On the phone, the session token and the private keys are kept in the secure storage of the device, which encrypts them with a key held in the Android Keystore. In the browser the private keys are kept in the storage of the browser profile, and the session token in the storage of the tab.
- A device stores tasks the way they arrived, as ciphertext. Decrypted content stays in memory.
- The database of the server is one file, encrypted as a whole (bonus A1). Its key is derived, with scrypt, from a passphrase that is given to the server when it starts and is not written to disk, so neither a copy of the file nor a copy of the disk can be opened without the passphrase.

## Logs

The server writes an audit entry for every authentication attempt and every request that changes data, with the account, the action, the target and the outcome. A request that is refused is recorded with the code of its refusal. An entry holds ids and nothing that a client typed, so a user name that does not exist, a token or a key never reaches the log. Each entry carries a keyed hash (HMAC-SHA256) over its fields and over the previous entry's hash. Someone who edits or removes an entry in a copy of the database, without the key, breaks the chain from that point on, and a script verifies the chain from the first entry. The script prints the number of entries and the last hash. Noted outside the server, these two values also expose a log that was cut short or rebuilt.

Each device keeps a log of what its user did and of every check that failed: a signature that did not verify, an event that broke a rule, a user name whose account id changed, a task whose history conflicts with the one already seen. It is a record for the user of the device and has no protection against that user. Neither log holds task content. The server has none, and the device log records ids and actions only.

## Against a quantum computer

A large quantum computer would break X25519 and Ed25519, the two algorithms on Curve25519 that this design started from. No such computer exists today. The danger that exists today is called "harvest now, decrypt later": someone copies the encrypted data now and decrypts it when the computer exists. NIST IR 8547, the draft plan for the transition to post-quantum cryptography, names it as the reason to act before such a computer is built.

This application is exposed to exactly that. A task is a long-lived record, the server keeps every wrapped task key for as long as the task exists, and the design assumes that the server can be compromised. Whoever copies its database holds, for each task, a wrap that X25519 alone would no longer protect.

So the key of a task is wrapped with a hybrid: X25519 together with ML-KEM-768, the key-encapsulation mechanism that NIST standardized in FIPS 203 and that is built on lattices, a kind of problem for which no fast quantum method is known. The shared secret of a wrap is a hash over the secrets of both, so an attacker has to break both. This way of joining the two is called X-Wing. It is registered at IANA as the HPKE KEM 0x647A, and its Internet-Draft states the claim like this: "X-Wing is secure if SHA3 is secure, and either X25519 is secure, or ML-KEM-768 is secure." The hybrid is there for two reasons. ML-KEM is young next to X25519, and its JavaScript implementation is not audited yet, so a flaw found in either would leave the wrap as strong as X25519 is today. And a quantum computer that breaks X25519 would leave it as strong as ML-KEM-768. TLS 1.3 makes the same choice with its group X25519MLKEM768.

| What | Against an attacker with a quantum computer |
|------|---------------------------------------------|
| The content of tasks stored today, copied from the server or from the network | Protected. The events are encrypted with AES-256-GCM under a random 256-bit key, and that key is wrapped with the hybrid |
| The database of the server at rest | Protected as far as its passphrase is strong. It is encrypted with a symmetric cipher under a 256-bit key derived from that passphrase |
| The key agreement of the transport | Protected when the client offers the hybrid group. The TLS library of the server, OpenSSL 3.5, puts X25519MLKEM768 first by default, and a Node client and the server were seen to agree on it. Which group the browser and the phone offer is checked when the server moves to HTTPS |
| Signatures: who wrote an event, who an account is, who is in a group | Not protected. They are Ed25519. An account id is the fingerprint of an Ed25519 key, so replacing the signatures means replacing the identities |
| Ids of 128 bits | Weakened. Finding a second input for a given 128-bit id would take about 2^64 steps of a quantum search |

The signatures were left as they are on purpose, and the same NIST document gives the reason: "Unlike with encryption, where there is a threat of 'harvest now, decrypt later,' an authentication system remains secure as long as the cryptographic algorithms and keys used to perform the authentication are secure when the authentication is performed." A signature made today cannot be attacked in advance. The post-quantum signature that NIST standardized, ML-DSA (FIPS 204), has signatures of about 3.3 KB where Ed25519 has 64 bytes, on every event, and it would be verified in JavaScript on a phone. The way forward is a second signature next to the first in the key bundle and in each event, which the versioned labels of the signed data (`cq1.`) leave room for.

How it was tested:

| Check | What it shows |
|-------|---------------|
| The published test vector of the suite, draft-ietf-hpke-pq-05, Appendix A.5 | The key pair derived from the published keying material and the text opened from the published ciphertext are the published ones. The check is part of the self-test, so it runs on every device, the phone included, through the same functions that wrap a task key |
| The other published vectors of the KEM, run once on the laptop while the change was prepared | The 3 vectors of the X-Wing draft, the 10 of the IRTF draft on hybrid KEMs and the key generations and decapsulations that NIST publishes for X-Wing and for ML-KEM-768 all give the published values. The encapsulations in the NIST file for X-Wing could not be reproduced from the inputs the file gives, although the ciphertexts in it are valid and decapsulate to the listed secrets |
| A second implementation | The same KEM put together from the primitives of OpenSSL 3.5 (ML-KEM-768, X25519, SHAKE256, SHA3-256), written in C by other people, gives the same public key for the same secret key, opens what the application encapsulated, and the reverse |
| Both halves are needed | With the right secret of one half and a guess for the other, the shared secret comes out different |
| Changes are detected | One changed byte in any part of a wrap, in the ML-KEM ciphertext, in the X25519 key, in the sealed key or in its tag, makes the unwrap fail |
| The whole application | Every test of the protocol and of the server, and the browser checks of the slices, pass with the hybrid in place |
| The phone | In Expo Go on Android, where the cryptography runs as JavaScript, the self-test passes with the published vector of the suite, and a task assigned from another account opens. Wrapping a key takes 74 ms and unwrapping one 133 ms |

The cost is size. A public key grows from 32 bytes to 1216 and a wrapped key from 80 to 1168. The secret key that a device keeps is still 32 bytes.
## Limits

- The server learns who works with whom and when, the shape of every chain, and when a task was completed. Through the real-time channel, which is a standing connection, it also sees when an account has the application open.
- The first search for a user name trusts the server, until the two users compare fingerprints. The first time a device sees a group, it trusts the server to show the latest roster and not an older one that the leader also signed.
- A participant can copy a task out of the application. Encryption decides who can read a task, not what a reader does with it.
- A client that ignores the rules can write an event that breaks them. Honest clients reject the event, but the accounts it names as recipients still receive the task key. They are drawn on the card, marked as rejected.
- A participant with a modified client can also append an event that carries a valid signature and a body that no client can read. Honest clients treat it as damage and stop reading the task at that position, so one participant can freeze a task for the others. The event names its author, because it is signed.
- The server can withhold events, including a completion, or show two participants different continuations of a task. Each continuation would have to be validly signed by participants, but each could carry its own delegations, so the limit of 3 holds per history and not across both. Participants detect this by comparing the position and hash shown on the task screen. The application does not compare them automatically.
- The private keys exist on one device. An account cannot be used from a second device, and a lost or reset device loses the account, until moving the keys with a recovery code is built.
- There is no forward secrecy. Someone who obtains an account's private key and the stored ciphertext can read every task of that account. This is accepted because a task is a long-lived record that a new participant has to read from its beginning.
- The operator of the server holds the key of the audit log and could rebuild the whole chain. Only the count and the last hash, kept somewhere else, would show it.
- The AES code that encrypts events is written in JavaScript and uses lookup tables, so its timing depends on the key. Exploiting that needs code running on the same device. The AES-GCM built into the platform, which Expo exposes, would remove it. The key wrap is not affected: ChaCha20-Poly1305 uses no tables. The libraries make no promise of constant time for any of their code, ML-KEM included, because a JavaScript engine does not allow one.
- The browser keeps private keys in ordinary profile storage, which any script on the page can read. The browser client exists to show several users on one laptop. The phone is the reference client.
- In the demo the phone loads the code of the application from a development server on the laptop. End-to-end encryption is only as trustworthy as that code. A released application would be a signed build.
- An AI agent that sends a task to a hosted model gives the text of the task to that service. The chain shows the agent, not the service behind it. An agent that uses a model on the company's own machine keeps the task inside the chain.
- Signatures stay on Ed25519, which a large quantum computer would break, and the draft NIST transition plan (IR 8547) disallows it after 2035. Someone with such a computer could then sign in the name of an account: write events, key bundles and group rosters that verify. They could still not read the tasks stored before. [Against a quantum computer](#against-a-quantum-computer) gives the reasoning and the way forward.
- The hybrid KEM is specified in Internet-Drafts that are not final (draft-ietf-hpke-pq-05 for its use in HPKE). Its two halves are final: X25519 in RFC 7748 and ML-KEM-768 in FIPS 203. A later version of the draft could change the encoding, and wraps made today would then need the version of the library that made them.
