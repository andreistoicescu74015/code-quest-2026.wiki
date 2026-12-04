# Security model

This page answers one question: how does the application keep a task confidential, intact and attributable to its authors, how strong is that protection, how was it tested, and where does it stop? It covers criteria C5 and C11 in [Requirements](Requirements). [Data model](Data-model) lists the fields named here.

## What is protected

A task is stored as a list of events: its creation, each hand-over and its completion. Everything attached to a task is encrypted on the device of its author and decrypted only on the devices of its participants: the title, the description, the deadline, the body of every hand-over and the note of the completion. This is end-to-end encryption. The two ends are the participants, and the server between them holds no key that opens a task.

The server works on what remains in clear, which is what it needs in order to deliver a task to the right accounts:

| The server reads | The server cannot read |
|------------------|------------------------|
| User names, display names and public keys | Passwords and private keys |
| Groups, with their names, members and roles | The title, the description and the deadline of a task |
| Who wrote each event of a task, when, which accounts it gave the task to, and its size rounded up to a multiple of 256 bytes | The body of any event: what was created, the group that a hand-over named and the roster it carried, the note of a completion |

The last row on the left has a consequence. From who gave the task to whom, the server knows the shape of the assignment chain and the number of hand-overs. A hand-over to an account gives the key to that one account, so the server knows its target. For a hand-over to a group it sees which accounts received the key and can compare them with the rosters it stores. An event that gives the task to no one is a completion, so the server can also tell that a task was completed and when. It cannot tell what the task is.

The chain drawn on a task card is built from the same signed events that hand out the task key. The accounts on the card are therefore the accounts that were given the key.

## Who can attack

| Attacker | What they can do | What stops them |
|----------|------------------|-----------------|
| Someone who listens on the network | Record or change the traffic | TLS between client and server, and under it the encryption and the signatures of every event |
| Someone who copies the database of the server | Read every stored row | Task content is ciphertext, and the keys that open it are not on the server. The database file is also encrypted at rest (bonus A1) |
| The server operator, or someone who controls the server | Read and change stored data, answer requests falsely | Cannot read a task. Cannot forge or alter an event, a key bundle or a group roster, because each is signed with a key the server does not have. What the operator can still do is listed under [limits](#limits) |
| An account that does not participate in a task | Ask the server for it | The server serves an account only the tasks for which it holds a wrapped key, and without that key the events could not be decrypted anyway |
| A participant who breaks the rules of a task | Write an event the rules forbid, such as a fourth delegation, or try to give the key to an account without showing it | Every client checks every event against the rules and rejects the ones that break them. The recipients are part of what the author signs, and the server stores no key for anyone else |

## Algorithms and strength

These terms are used from here on. A hash is a short value of fixed length computed from data, such that nobody can find other data with the same value. A signature is a value that only the holder of a private key can compute over a message, and that anyone checks with the matching public key. A nonce is a value that must not be used twice with the same key. Wrapping a key means encrypting it for one recipient. TLS is the protocol that encrypts a connection between two programs, the one behind HTTPS. A key derivation function computes a key from another secret: HKDF is a fast one, for secrets that are already strong, and scrypt is a slow one on purpose, for secrets that a person chose, such as a password. A salt is a random value, not a secret, that is mixed into such a computation so that equal inputs do not give equal results. Curve25519 is the elliptic curve on which X25519, used to agree on a secret, and Ed25519, used to sign, are built.

| Purpose | Algorithm | Parameters | Strength |
|---------|-----------|------------|----------|
| Encrypting an event | AES-256-GCM (NIST SP 800-38D) | 256-bit key, random 96-bit nonce, 128-bit tag | 256 bits |
| Wrapping a task key for a participant | HPKE in base mode (RFC 9180), a standard way to encrypt a short message to the holder of a public key. Its three parts here are the hybrid KEM MLKEM768-X25519, HKDF-SHA256 and ChaCha20-Poly1305. A KEM, or key-encapsulation mechanism, is the step that gets a fresh secret to the holder of a public key | Suite 0x647a, 0x0001, 0x0003, one of the suites of draft-ietf-hpke-pq-05 (its Appendix A.5) | 128 bits, the level its combination of the two mechanisms aims at. Against today's computers it rests on X25519 (NIST SP 800-186, Table 1). Against a quantum computer it rests on ML-KEM-768, which FIPS 203 places in security category 3 |
| Signing | Ed25519 (RFC 8032, FIPS 186-5) | 256-bit keys, 64-byte signatures | 128 bits (FIPS 186-5) |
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

Strength and approval are two different things. FIPS 186-5 approves Ed25519 for signatures. NIST SP 800-56A Rev. 3 does not list Curve25519 among its curves for key agreement, although RFC 7748 defines it for that purpose and TLS 1.3 uses it. ML-KEM, the other half of the key wrap, is a NIST standard (FIPS 203). For a deployment that must use only NIST-approved curves, the same HPKE draft defines the hybrid over P-256, MLKEM768-P256.

Every key that protects task content is random. No password is part of the encryption: the password only opens a session with the server.

The application writes none of these algorithms itself. The same libraries run on the phone, in the browser, on the server and in the tests: the `@noble` libraries, written in JavaScript, and `hpke` with `@panva/hpke-noble` for HPKE. The documentation of `@noble/curves`, `@noble/hashes` and `@noble/ciphers` names independent audits of earlier versions. `@noble/post-quantum`, which brings ML-KEM-768, has none: its documentation says "The library has not been independently audited yet". That is one reason why ML-KEM is used only together with X25519, and why the tests compare it with a second implementation.

### Random numbers

Every key and every nonce comes from the secure random generator of the platform. The browser and Node provide it as `crypto.getRandomValues`. The JavaScript engine of the phone does not, so the first file the application loads on the phone sets `crypto.getRandomValues` to the function of the same name in `expo-crypto`, which calls the generator of Android and has no fallback. The cryptographic libraries stop with an error when the function is missing, and the application never uses a source that can fall back to `Math.random`.

## Keys

| Key | Kind | Lives | Used for |
|-----|------|-------|----------|
| Signing key of an account | Ed25519 pair | Private half only on the device where the account was registered; public half on the server | Signing events, the key bundle, group rosters, the login challenge and the statement that closes the account |
| Encryption key of an account | Pair of the hybrid KEM MLKEM768-X25519: a secret seed of 32 bytes, and a public key of 1216 bytes (1184 of ML-KEM-768, then 32 of X25519) | Same | Receiving the keys of tasks |
| Task key | 32 random bytes, one per task | Wrapped once for each participant, on the server. Unwrapped, only in the memory of a participant's device | Encrypting the events of the task |
| Session token | 32 random bytes | On the device; the server stores its hash, valid for 12 hours | Authenticating requests |
| Database key and audit key | 32 bytes each | In the memory of the server. Both are derived from a passphrase given when the server starts, which is not written to disk | Encrypting the database file; chaining the entries of the audit log |

## Account

### Registration

The device generates the two key pairs from random bytes and keeps the private halves in its own storage. They never leave the device, in any form. It then signs a key bundle that ties the public halves to the user name, the display name and the kind of the account. The signing input is `["cq1.keys", username, displayName, kind, signPub, boxPub, createdAt]`.

The id of the account is computed from the signing key, as the first 16 bytes of its SHA-256 hash. Anyone who holds an account id can therefore check that a signing key belongs to it, and through the signed bundle that the encryption key, the names and the kind do too. The server cannot swap a key for an id that is already known. Finding a second key for an existing id takes about 2^128 hash computations. Finding two keys that share an id takes about 2^64, and gains nothing: both keys would belong to the attacker's own account.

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

### Closing an account

The private keys of an account exist on one device. If that device deletes them and the account stays open, nobody can log in to the account again, and other accounts can still hand it tasks that nobody can open. So a device closes the account before it deletes the keys, while it can still prove who asks.

The proof is a closing statement: the signature of the account's signing key over `["cq1.close", account id, closedAt]`. The device sends it in a session of the account, and the server accepts it only when it names the account of that session and its signature verifies with the stored signing key. Closing therefore takes an open session and the private key: a stolen session token is not enough, and neither is the key without the password that opens a session.

The server keeps the statement and hands it out with every answer that holds the account. A client verifies it with the signing key of the account, in the same step in which it verifies the key bundle, and refuses an account whose closed mark does not verify. So the server cannot mark an account as closed by itself, and neither can someone who edits its database. It can leave a real mark out, as it can withhold anything else, and clients then go on offering an account that nobody can use.

After a closing the server deletes every session of the account and refuses a login to it, a wrapped task key for it and a group roster that names it. The row of the account, its public keys and its user name stay: the events that the account signed are still verified with its key, and the name stays reserved so that nobody else can register it. A closing cannot be undone. [API](API#closing-an-account) gives the routes and their answers.

An account that still holds a task must not be closed, because the task would stay with an account that nobody can use. This rule is kept by the client, like the other rules of a task, and the server does not check it: who holds a task is computed from the bodies of its events, which the server cannot read. A check made from what the server does see would be wrong in both directions, because the server also stores events that every client rejects. A modified client can therefore close an account that still holds tasks, and a hand-over that reaches the server between the last synchronization of an honest client and its closing also leaves a task with a closed account.

The device deletes the private keys only after the server has answered with the account and its closed mark, and the mark verifies with the key the device still holds. When the answer to the closing does not arrive, the device asks for the state of the account and deletes the keys only if that answer carries a closing statement that verifies with its own key. When neither call is answered, the keys stay. Closing does not cover a device that is lost or reset before it can sign: [limits](#limits) says what happens to its account.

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
- The associated data (`aad`) binds the ciphertext to its task, its position and its author. A ciphertext copied into another task, another position or under another author's name does not decrypt.
- The signature covers the ciphertext and the whole envelope. The server checks it before storing the event, and every participant checks it again before trusting the event, so neither a stranger nor the server can write an event in someone else's name.
- `recipients` lists the accounts that the event gives the task key to. It is signed, and the server refuses a request whose wrapped keys are for any other set of accounts. A participant cannot hand the key to an account without that account appearing in the signed history.
- The body is padded with spaces to the next multiple of 256 bytes before it is encrypted, so the size of an event does not give away the length of a title or of a description.
- The nonce is random, 96 bits long, and drawn again for every encryption. NIST SP 800-38D allows random nonces of this length for at most 2^32 encryptions with one key. A task key encrypts the events of one task, and the server accepts at most 64 of them.

### Handing a task over

To give an account access, a participant wraps the task key for that account's encryption key with HPKE:

```
info                = ["cq1.wrap", taskId, recipient id]
(enc, wrappedKey)   = HPKE.SealBase(recipient boxPub, info, aad = empty, taskKey)
wrap                = enc, followed by wrappedKey
```

For every wrap HPKE does two things with the recipient's public key. It encapsulates a random secret for the ML-KEM-768 half, which gives a ciphertext of 1088 bytes, and it makes a fresh X25519 key pair and combines it with the X25519 half. The two secrets are hashed together into one shared secret, from which HPKE derives a ChaCha20-Poly1305 key that encrypts the task key. `enc` is the ML-KEM ciphertext followed by the public half of the fresh X25519 pair, 1120 bytes, and the whole wrap has 1168. Only the recipient's private key can compute the shared secret again, and it needs both of its halves to do so. Binding `info` to the task and to the recipient means a wrap cannot be reused for another task or presented to another account.

HPKE in base mode does not say who the sender was. The hand-over event does: its author signs it, its envelope lists the recipients, and its encrypted body names the target. The wrapped key itself travels next to the event and is not under that signature. A recipient finds out whether a wrap is good by using it: a wrap that does not open, or that opens to a key that does not decrypt the first event, leaves the task marked as unreadable on that device, and the device cannot tell whether the author or the server gave it the bad wrap. For a group, the body also carries the signed roster that the author used, so every participant can check, now and later, that the recipients were the members of the group at that moment.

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

A device shows the content of a task, and lets its user write to it, only when the first event verifies and decrypts with the unwrapped key and the account of the device is a participant in the computed state. A task that the device was given and cannot read is listed as damaged, with no content.

A device remembers the hash of the last event it verified for each task and accepts only events that extend it. Whatever the server sends later for positions the device has already read is skipped, so a server that sends an older history again cannot take back a verified event, such as a completion. If the server presents a different event at the last verified position, the device keeps what it had, marks the task as being in conflict and writes nothing more to it. The task screen shows the position and the first 8 hexadecimal digits of that hash, so two participants can compare what they see.

This memory lasts while the application runs. At a start, and when the user reloads the list, the history comes from the server again and is verified from its first event.

The server adds its own checks, which need no reading: an event must continue the stored chain exactly, which gives all participants the same order of events, and the wrapped keys must match the signed recipients.

## Groups

A group is defined by its roster: the id and name of the group, its leader, its members with their roles, and a version number. The leader signs it, with the signing input `["cq1.roster", groupId, salt, version, leader, name, members]`, where `members` is a list of `[id, role]` pairs sorted by id.

The id of a group is computed from its leader, as the first 16 bytes of the SHA-256 hash of `["cq1.group", leader, salt]`, with `salt` drawn at random when the group is created. A client rejects a roster whose leader does not produce the id of the group, so no other account, the server's own accounts included, can sign a roster for it.

A client also remembers the highest version of each roster that it has verified, and refuses a lower one that the server sends. This protects the list of groups that the device shows and the roster that the device itself puts into a hand-over. It does not stop a participant with a modified client from handing a task over with an older roster that the leader also signed: [limits](#limits) says why.

## Knowing that a key is the right one

The server hands out the public keys, so a server under an attacker's control could answer a search for a user name with an account the attacker made. Three things limit this:

- An account id is the fingerprint of its signing key. Once a device knows an id, from an earlier search or from inside a signed event, no other key is accepted for it.
- A device remembers which id it saw first for each user name, in a search or on the screen of an account, and warns if the server later answers with another.
- The profile screen of an account and the screen of any other account show the fingerprint as 8 groups of 4 hexadecimal digits. Two users who read them out to each other and find them equal know that no one stands between them. The application does not record that a fingerprint was compared, and it has no QR code for the comparison.

## Transport and storage

- Started with a certificate, the server speaks TLS 1.3, for the HTTPS routes and for the WebSocket alike, and accepts no older version. TLS ends in the server process itself, with no proxy in front of it. The certificate comes from a public certificate authority, Let's Encrypt, so the phone and the browser check it against the authorities they already trust and nothing is installed on a device. A server started without a certificate, as the tests and a development machine start it, speaks plain HTTP, and so did the server that the phone used at the event. [Architecture](Architecture#network) says what that exposes.
- On the phone, the session token and the private keys are kept in the secure storage of the device, which encrypts them with a key held in the Android Keystore. In the browser the private keys are kept in the storage of the browser profile, and the session token in the storage of the tab.
- A device keeps no task between starts. The events, the unwrapped task keys and the decrypted content are in memory while the application runs, and at each start the history is read from the server again and verified from its first event. [Data model](Data-model#what-a-client-stores) lists what a device does keep.
- The database of the server is one file, encrypted as a whole (bonus A1). Its key is derived, with scrypt, from a passphrase that is given to the server when it starts and is not written to disk.

### Three layers, and what each one is for

The data passes through three layers of encryption. Each one answers a different attacker and stops at a different point.

| Layer | What it protects | From whom | What it does not protect |
|-------|------------------|-----------|--------------------------|
| TLS on the wire | Everything that travels between a device and the server: the session token, the authentication key of a login, the directory data and the metadata of each request. The events of tasks travel inside it as well, already encrypted | Someone who listens on the network or changes the traffic | Anything that has arrived. TLS ends at the server, which reads what was sent, and so does whoever controls the server |
| End-to-end encryption of tasks | The content of a task: its title, its description and its deadline, the body of every hand-over and the note of a completion | The server itself: whoever runs it, whoever breaks into it while it runs, and whoever opens a copy of its database, with the passphrase or without it | What the server has to read in order to deliver a task: who wrote each event, when, and which accounts it gave the task to. The accounts, the groups and the logs are outside it too |
| Encryption of the database at rest | Everything in the files of the database: the accounts with their names and public keys, which account was given which task, who wrote each event and when, the groups and their members, the audit log, the hashes that verify a password and the hashes of the session tokens. The encrypted bodies of the events are in these files too, so they are encrypted twice | Someone who holds the files and not the passphrase: a disk or a backup that was copied or stolen | A server that was broken into while it runs. The key of the database is then in its memory, and the server answers queries in clear |

Neither of the last two replaces the other. Without end-to-end encryption, whoever runs the server or breaks into it reads every task. Without encryption at rest, a stolen disk gives away who is in the organization and who works with whom and when, and the hashes against which a guessed password can be tested on the attacker's own machines, where no server slows the attempts down or records them.

The layer at rest is as strong as the passphrase and as the care taken with it. Someone who holds a copy can test guesses of the passphrase, each at the cost of one scrypt computation, and a passphrase that is also written somewhere on the same disk, for instance in the history file of a shell where it was typed as part of a command, opens the copy. A copy also shows a little without any key: the sizes of the files, the page size of the database, and in the write-ahead file, where SQLite keeps the pages written last, the number of each page that was written. None of this is content.

[Running locally](Running-locally#show-the-database-at-rest) describes the script that plays the copied disk.

## Logs

The server writes an audit entry for every registration, login, logout and closing, and for every request that creates or changes a task or a group, with the account, the action, the target and the outcome. A request that is refused is recorded with the code of its refusal. Requests that only read, the request for a login challenge and the real-time channel are not recorded, also when the token they carry is refused. An entry holds ids and nothing that a client typed, so a user name that does not exist, a token or a key never reaches the log.

Each entry carries a keyed hash (HMAC-SHA256), a hash that only the holder of a key can compute, over its fields and over the keyed hash of the entry before it. Someone who holds the database without the key cannot edit an entry, or remove one that has entries after it, without leaving an entry that fails. A script walks the chain and names every entry that does not verify. Entries removed from the end are the exception: the chain still verifies. For these the script prints the number of entries and the last hash, and checks both at the next verification. Kept outside the server, the two values expose a log that was cut short or rebuilt. They cover the entries counted when they were noted. [Running locally](Running-locally#read-the-audit-log) shows the commands.

Each device keeps a log of what its user did and of every check that failed: a signature that did not verify, an event that broke a rule, a user name whose account id changed, a roster that the leader did not sign, a task whose history conflicts with the one already seen. It is a record for the user of the device and has no protection against that user. Neither log holds task content. The server has none, and the device log records ids and actions only.

## Against a quantum computer

A large quantum computer would break X25519 and Ed25519, the two algorithms on Curve25519. No such computer exists today. The danger that exists today is called "harvest now, decrypt later": someone copies the encrypted data now and decrypts it when the computer exists. NIST IR 8547, the draft plan for the transition to post-quantum cryptography, names it as the reason to act before such a computer is built.

This application is exposed to exactly that. A task is a long-lived record, the server keeps every wrapped task key for as long as the task exists, and the design assumes that the server can be compromised.

So the key of a task is wrapped with a hybrid: X25519 together with ML-KEM-768, the key-encapsulation mechanism that NIST standardized in FIPS 203 and that is built on lattices, a kind of problem for which no fast quantum method is known. The shared secret of a wrap is a hash over the secrets of both, so an attacker has to break both. This way of joining the two is called X-Wing. It is registered at IANA as the HPKE KEM 0x647A, and its Internet-Draft states the claim like this: "X-Wing is secure if SHA3 is secure, and either X25519 is secure, or ML-KEM-768 is secure." The hybrid is there for two reasons. ML-KEM is young next to X25519, and its JavaScript implementation is not audited yet, so a flaw found in either would leave the wrap as strong as X25519 is today. And a quantum computer that breaks X25519 would leave it as strong as ML-KEM-768. TLS 1.3 makes the same choice with its group X25519MLKEM768.

| What | Against an attacker with a quantum computer |
|------|---------------------------------------------|
| The content of tasks stored today, copied from the server or from the network | Protected. The events are encrypted with AES-256-GCM under a random 256-bit key, and that key is wrapped with the hybrid |
| The database of the server at rest | Protected as far as its passphrase is strong. It is encrypted with a symmetric cipher under a 256-bit key derived from that passphrase |
| The key agreement of the transport | Protected when the client offers the hybrid group, X25519MLKEM768. The TLS library of the server, OpenSSL 3.5, supports it: a client that offers only that group connects. On the day of the event a Node 24 client and the Edge browser each agreed with the server on that group. The server does not insist on it: a client that offers only X25519 is accepted, and such a connection is not protected against a quantum computer. Which group the application on the phone agrees on was not read |
| Signatures: who wrote an event, who an account is, who is in a group | Not protected. They are Ed25519. An account id is the fingerprint of an Ed25519 key, so replacing the signatures means replacing the identities |
| Ids of 128 bits | Weakened. Finding a second input for a given 128-bit id would take about 2^64 steps of a quantum search |

The signatures were left as they are on purpose, and the same NIST document gives the reason: "Unlike with encryption, where there is a threat of 'harvest now, decrypt later,' an authentication system remains secure as long as the cryptographic algorithms and keys used to perform the authentication are secure when the authentication is performed." A signature made today cannot be attacked in advance. The post-quantum signature that NIST standardized, ML-DSA (FIPS 204), has signatures of about 3.3 KB where Ed25519 has 64 bytes, on every event, and it would be verified in JavaScript on a phone. The way forward is a second signature next to the first in the key bundle and in each event, which the versioned labels of the signed data (`cq1.`) leave room for.

The cost of the hybrid is size. A public key has 1216 bytes where X25519 alone has 32, and a wrapped key 1168 where it would have 80. The secret key that a device keeps is still 32 bytes. On the phone, wrapping a key takes 74 ms and unwrapping one 133 ms.

## How the cryptography was tested

Three things can go wrong with algorithms that come from libraries. The JavaScript engine of a phone can compute something different from the engine the libraries were tested on. The pieces can be put together in a wrong way. And a parameter can be wrong, such as the length of a nonce or a label. Three kinds of test answer this:

- A known-answer test feeds a function an input that a standard or a public project published together with the output it has to give, and compares the two. Such a pair is called a test vector.
- A comparison with a second implementation gives the same input to code that other people wrote, here OpenSSL, the C library that Node is built with, and expects the same output.
- A negative test feeds in input that was damaged or built by an attacker, and expects a refusal.

The tests run in two places. The self-test runs on every device, with one check for each building block ([Running locally](Running-locally#check-a-device) shows it). The larger sets of vectors, 1038 cases, run on the laptop with `npm test`, so anyone who clones the repository can repeat them. The files are in `packages/protocol/test/vectors`, with a list of the source, the address and the licence of each. Two sources appear in several rows below: Project Wycheproof, a public collection of edge cases, which are inputs built to make an implementation slip, and ACVP-Server, the server with which NIST validates implementations of its algorithms.

| Building block | What the application uses it for | Published vectors | Second implementation | Where it runs |
|----------------|----------------------------------|-------------------|-----------------------|---------------|
| SHA-256 | Linking each event of a task to the one before it, and computing the id of an account or of a group | The example message "abc" of its standard, FIPS 180-4: 1 case. HKDF is built on SHA-256, so the 83 valid HKDF cases below pass only if it is right | Not compared | The example on every device, the HKDF cases on the laptop |
| X25519 | One of the two halves of the hybrid KEM. The application does not use it alone | RFC 7748, section 6.1: 1 exchange, computed from both sides. Project Wycheproof: 518 cases | OpenSSL, as a half of the hybrid KEM | RFC 7748 on every device, Wycheproof on the laptop |
| Ed25519 | Signing events, key bundles, group rosters, the login challenge and the closing statement | RFC 8032, section 7.1: 1 case. Project Wycheproof: 210 cases | Not compared | RFC 8032 on every device, Wycheproof on the laptop |
| HKDF | Deriving the authentication key of a login from the password. HPKE also uses it, to derive the key that seals a task key | RFC 5869, appendix A.1: 1 case. Project Wycheproof: 86 cases | Not compared | RFC 5869 on every device, Wycheproof on the laptop |
| AES-256-GCM | Encrypting the body of every event under the key of its task | Project Wycheproof: its 66 cases with a 256-bit key, a 96-bit nonce and a 128-bit tag, the sizes the application uses | OpenSSL: 20 random messages, encrypted by one and decrypted by the other, both ways. The one case of the self-test has its expected bytes from OpenSSL too | The OpenSSL case on every device, the rest on the laptop |
| HPKE | Wrapping the key of a task for one participant | RFC 9180: 1 case, in its suite with X25519 alone and AES-256-GCM. draft-ietf-hpke-pq-05, Appendix A.5: 1 case, in the suite of the application | Not compared | Both on every device |
| ML-KEM-768 | The half of the hybrid KEM that is expected to hold against a quantum computer | ACVP-Server, for FIPS 203: 80 cases, which are 25 key generations, 25 encapsulations, 10 decapsulations and 20 checks of a key | OpenSSL, as a half of the hybrid KEM | On the laptop. On a device it runs inside the vector of the hybrid suite |
| The hybrid KEM, MLKEM768-X25519 | Producing the secret of a wrap from both halves | draft-ietf-hpke-pq-05, Appendix A.5: 1 case. The X-Wing draft: 3. The IRTF draft on hybrid KEMs: 10. ACVP-Server: 25 key generations, 25 encapsulations and 15 decapsulations | OpenSSL 3.5: the same KEM put together from its ML-KEM-768, X25519, SHAKE256 and SHA3-256 gives the same public key for the same secret key, opens what the application encapsulated, and the reverse | Appendix A.5 on every device, the rest on the laptop |
| The random generator | Every key and every nonce | None: random output has no known answer. The self-test draws 32 bytes twice and expects two different values, with `Math.random` replaced by a function that fails, so a library that falls back to it is caught | Does not apply | On every device |

Two more tests are about the wrap as a whole. With the right secret of one half of the hybrid and a guess for the other, the shared secret comes out different, so both halves are needed. And one changed byte in any part of a wrap, in the ML-KEM ciphertext, in the X25519 key, in the sealed key or in its tag, makes the unwrap fail.

### What the edge cases showed

In none of the sets did this implementation do less than its source expects. Everything marked invalid is refused, among it the 64 Ed25519 signatures that were altered, wrongly encoded, cut short or made longer, the 27 AES-256-GCM ciphertexts with a changed tag, and the 5 malformed ML-KEM-768 public keys, of the kind a hostile server could hand out. Where a source allows either answer, the tests record the one given: X25519 refuses the 31 public keys of low order, special values for which the shared secret is all zeros whatever the private key is, and Ed25519 refuses the 8 public keys of that kind, under which anyone could sign, but accepts the 21 that are an ordinary key with such a value added, under which only the holder of the private key can sign.

The one disagreement found is with a file, not with a standard. In the set that NIST published for X-Wing on 1 December 2026, 35 of the 40 encapsulation and decapsulation cases list an answer that the listed input does not give. Its 25 encapsulations cannot be reproduced from the inputs the file gives: the 32 bytes of randomness meant for ML-KEM are all zeros there, and the ciphertexts were made with other values. They are valid all the same and decapsulate to the listed secrets. For its 10 decapsulations of a changed ciphertext the file lists the secret of the ciphertext before the change: with the changed bit flipped back, all 10 give the listed secret. The tests state both as they are. What points at the file is the rest: the 13 vectors of the two drafts, the 25 key generations of NIST and the 30 valid ciphertexts of the same file all give the published values.

### What was not tested

- Side channels were not measured. A side channel is a way for a secret to leak through something other than the output, such as the time an operation takes. It matters here because the cryptography runs as JavaScript, where the engine decides how the code is executed: the README of `@noble/post-quantum` says that the library "does not claim constant-time execution", and [limits](#limits) names the most exposed part, the AES code.
- The larger sets ran in Node on the laptop. On a phone only the self-test runs, with one case for each building block.
- Four building blocks were not compared with a second implementation: SHA-256, Ed25519, HKDF and HPKE.
- No outside party reviewed how the pieces are put together in this application: the formats, what each signature covers, the rules of a task. The attacks of the demo ([Running locally](Running-locally#run-an-attack)) test that design against a hostile server and against a participant who breaks the rules. They do not test the primitives.
- No library was audited in the version installed, and the one for ML-KEM not at all, as [algorithms and strength](#algorithms-and-strength) says. The READMEs of `hpke` and `@panva/hpke-noble` name no audit.
- A test vector shows that a function gives the right output for the inputs that were tried, and says nothing about the others.

## Limits

- The server learns who works with whom and when, the shape of every chain, and when a task was completed. Through the real-time channel, which is a standing connection, it also sees when an account has the application open.
- The first search for a user name trusts the server, until the two users compare fingerprints. The first time a device sees a group, it trusts the server to show the latest roster and not an older one that the leader also signed.
- A hand-over to a group is accepted with any roster that the leader of the group signed, also an older one. A participant with a modified client can therefore give the task to the members of an earlier version, a removed member included. The rules of a task cannot refuse this, because they have to give every device the same state and cannot depend on which versions one device has seen. An honest client reads the groups right before it sends and uses the newest roster it has verified, and the chain shows which version a hand-over used.
- A participant can copy a task out of the application. Encryption decides who can read a task, not what a reader does with it.
- A client that ignores the rules can write an event that breaks them. Honest clients reject the event, but the accounts it names as recipients still receive the task key. They are drawn on the card, marked as rejected.
- The server keeps one wrapped key for an account in a task: the one that came with the first event that named the account, also when every client rejected that event. A later, valid hand-over to the same account therefore brings no new key. If the first wrap was a bad one, written by a participant with a modified client, that account stays unable to read the task, although the others see it as a participant.
- A participant with a modified client can also append an event that carries a valid signature and a body that no client can read. Honest clients treat it as damage and stop reading the task at that position, so one participant can freeze a task for the others. The event names its author, because it is signed.
- The server can withhold events, including a completion, or show two participants different continuations of a task. Each continuation would have to be validly signed by participants, but each could carry its own delegations, so the limit of 3 holds per history and not across both. Participants detect this by comparing the position and hash shown on the task screen. The application does not compare them automatically.
- The server can leave out the closed mark of an account, and a modified client can close an account that still holds tasks, as [closing an account](#closing-an-account) explains.
- The private keys exist on one device. An account cannot be used from a second device, and a lost or reset device loses the account. A lost account cannot be closed either, because the closing statement needs the lost key: it stays open on the server, and other accounts can still hand it tasks that nobody can open.
- A group whose leader closed the account keeps its last roster for good: only the leader can sign a roster for the id of the group, and the key that signs is deleted. That roster names a closed account, and the server refuses a wrapped key for one, so a task can no longer be handed over to the group, except a task whose key the leader was given before the closing.
- There is no forward secrecy, the property that a key stolen later cannot open what was recorded earlier. Someone who obtains an account's private key and the stored ciphertext can read every task of that account. This is accepted because a task is a long-lived record that a new participant has to read from its beginning.
- A device keeps no task between starts. An application that is started while the server cannot be reached shows no task.
- The operator of the server holds the key of the audit log and could rebuild the whole chain. Only the count and the last hash, kept somewhere else, would show it. Entries written after the two values were noted and removed from the end before the next verification are not detected.
- The AES code that encrypts events is written in JavaScript and uses lookup tables, so its timing depends on the key. Exploiting that needs code running on the same device. The AES-GCM built into the platform, which Expo exposes, would remove it. The key wrap is not affected: ChaCha20-Poly1305 uses no tables. The libraries make no promise of constant time for any of their code, ML-KEM included, because a JavaScript engine does not allow one.
- The browser keeps private keys in ordinary profile storage, which any script on the page can read. The browser client exists to show several users on one laptop. The phone is the reference client.
- In the demo the phone loads the code of the application from a development server on the laptop. End-to-end encryption is only as trustworthy as that code. A released application would be a signed build.
- The application on the phone was run over plain HTTP inside the hotspot network of the laptop. HTTPS was checked from the laptop and from the browser of the phone, and not from the application on the phone. [Architecture](Architecture#network) says what plain HTTP exposes.
- Signatures stay on Ed25519, which a large quantum computer would break, and the draft NIST transition plan (IR 8547) disallows it after 2035. Someone with such a computer could then sign in the name of an account: write events, key bundles and group rosters that verify. They could still not read the tasks stored before.
- The hybrid KEM is specified in Internet-Drafts that are not final (draft-ietf-hpke-pq-05 for its use in HPKE). Its two halves are final: X25519 in RFC 7748 and ML-KEM-768 in FIPS 203. A later version of the draft could change the encoding, and wraps made today would then need the version of the library that made them.
