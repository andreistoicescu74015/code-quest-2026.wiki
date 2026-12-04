# Roadmap

This page says in which order the application is built, when a piece of work counts as done, how the demo is cast, what the design assumes that only a real phone can confirm, and what is built so far. The requirements it refers to (F1, C7 and so on) are in [Product requirements](Product-requirements) and [Requirements](Requirements).

## Priorities

| Priority | Holds | Criteria |
|----------|-------|----------|
| P0 | The path every other piece needs: accounts with their keys, encrypted tasks, hand-over to an account with its rules | C1, C2, C4, C11, and the parts of C6 and C7 that do not involve groups |
| P1 | The other scored criteria, in the order of points earned for the work: completion notices, the chain on the card, the logs, groups, then the secured transport and the hardening | C9, C8, C10, the group parts of C6 and C7, C3, C5 |
| P2 | The bonuses and the extras | A1, A2, A3, B1, B2, B3 |

C12, the presentation and the version history, is worked on throughout: every slice ends with a commit and with its wiki pages updated, and the end of the day is kept for the slides.

The rules that decide the order:

1. The work is cut into slices. A slice is a piece that works from the database to the screen.
2. A priority starts only when every slice of the one before it is done.
3. Inside a priority, a slice comes after the slices it depends on. Among slices that could come next, the one that earns more points for the same work goes first. This is why the completion notices and the chain, 10 points each, come before groups.
4. Each slice has a time box. A slice that passes its box by half is cut down to what already works, and the rest moves to the end of the list.
5. When time runs short, slices are cut from the end of the list, never from the middle.
6. No slice starts in the last 90 minutes of the event. The last hour belongs to the slides and to one full run of the demo.
7. A decision that costs nothing now and keeps a later slice possible is taken at the start. The list is under [decisions taken early](#decisions-taken-early).

## When a slice is done

1. Its automated checks pass: the tests of the protocol package and of the server, and the type check.
2. It works on the phone in Expo Go and in the browser, following the steps in its row below.
3. If the slice builds the defence against one of the [attacks shown](#attacks-shown) in the demo, the script that carries out the attack exists and ends as that table says.
4. The wiki pages it changes are updated in the same step.
5. It is committed, one commit for each logical change, as [CONTRIBUTING.md](https://github.com/andreistoicescu74015/code-quest-2026/blob/main/CONTRIBUTING.md) describes.

## Slices

| # | Slice | Priority | Criteria | Time box | Done when | Status |
|---|-------|----------|----------|---------:|-----------|--------|
| 0 | Foundations | P0 | C1 | 40 min | The workspace installs with one command. The server answers `/health` from an encrypted database. The application opens in Expo Go and in the browser, and its self-test screen passes the rows marked for slice 0 in [what only the phone can confirm](#what-only-the-phone-can-confirm) | Done. On the phone (Android, API level 36) and in the browser, no check of the self-test fails |
| 1 | Accounts | P0 | C2, C4, C11 | 45 min | One user registers on the phone and another in the browser. Each logs out and in again. A second account on the same phone works. A wrong password is refused, and so is a login from a device that does not hold the account's keys. Each user finds the other by name and sees the fingerprint | Done. It passes in the browser, and accounts were created on the phone |
| 2 | Tasks | P0 | C1, C2, C6, C11 | 45 min | A user creates a task with a title, a description and a deadline, and finds it again after restarting the application. The row in the database is ciphertext. A stored event with one changed byte makes the client mark the task as damaged | Done. It passes in the browser with its three attacks, and a task was created on the phone. The client reads everything from the server at each start and keeps no copy of its own yet |
| 3 | Hand-over to an account | P0 | C7 | 35 min | The example from the brief works: X assigns to Y, Y delegates to Z and to T. A fourth delegation is refused and the application says why. A delegation to a participant is refused. Two hand-overs sent at the same moment end in one order on every client | Done. It passes in the browser on five devices, with the modified client, and a task was handed over from the phone. The chain is shown as text until slice 5 draws it |
| 4 | Completion and notices | P1 | C9, C3 | 40 min | A participant completes a task. Every other participant whose application is open sees a banner, a notification and an inbox entry within seconds, without refreshing. A participant who was offline finds the inbox entry at the next start. An account is also told when it receives a task | Done. In the browser, a check with five accounts passes all its 38 steps: the task, the banner, the inbox entry and the notification reach each participant without a reload, a participant that was offline or had the application closed is told when it returns, and nobody is told about its own event. A second check passes its 4 steps: after the server is stopped and started again, the channel of an open client comes back by itself. On the phone, with a second account in a browser on the laptop, the test notification, the notice of a task received and the notice of a completion each appeared at its step. The events are still read from the server at each start, and what the device keeps between starts is the inbox. A review of the slice by separate reviewers found two faults, both corrected and covered by tests: a server could make a client replace a verified state with an older one, and one call without an answer could hold back every later synchronization |
| 5 | Chain on the card | P1 | C8 | 45 min | The task screen shows the chain as a tree above the card: who gave the task to whom and when, who holds it now, and how many of the 3 delegations are used. The card in the list shows the chain as a strip of nodes. Both read correctly for the example from the brief | Done in the browser. A check passes all its 20 steps: the tree grows on the creator's screen without a reload as the task is assigned and delegated, each level is drawn further in, the two accounts that hold the task are both marked, the meter shows 2 of 3, a hand-over rejected for passing the limit is a row marked in words with its reason, a completed task marks the account that completed it, the card of the list shows the route with the other branch as a count, and the strip fits a screen 320 wide. The chain is also given in words for a screen reader. The earlier checks of slices 3 and 4 pass on the new screens. On the phone a task was assigned from another account and its chain was seen, drawn as in the browser |
| 6 | Logs | P1 | C10 | 25 min | The server records every authentication attempt and every change. The script that verifies the audit chain passes, and fails after one row is edited by hand. The log screen on the phone lists the user's actions and the events the client rejected | Done in the tests and in the browser. On the server, every registration, login, logout, task creation, append, group creation and roster change leaves an entry, accepted or refused, and 7 tests cover what is recorded and how the chain reports an entry that was edited, removed or moved. Against a server that had just played the browser checks, the script listed 44 entries and found the chain intact, named entry 44 after the attack changed its outcome, and found the chain intact again after the undo. On the device, the log keeps the actions of the user and every failed check, and a screen reached from the profile lists them in words, the newest first. A browser check passes all its 15 steps: the actions of a user in their order, an action refused by a rule, the fourth delegation of the modified client, a byte changed in the database and a swapped key each recorded as a failed check, a failed check recorded once however often it is found again, and a stored log that holds ids and codes and no title or name. The log screen has not been opened on the phone yet |
| 7 | Groups | P1 | C6, C7 | 40 min | A user creates a group and adds two members. A task handed over to the group reaches each member and the chain shows the group as one node. A roster that the leader did not sign is refused by the server and by the clients | In progress. The protocol package makes the id of a group, signs a roster and checks one, with tests for every refusal: a roster changed after it was signed, one signed by another account, one whose group id does not come from its leader. The rule for handing a task over to a group is in the protocol package as well, with 7 tests: the task goes to the members who do not take part yet, a roster that the leader did not sign is rejected, and the whole hand-over counts as one delegation. The server stores and serves the rosters: one route creates a group, one replaces its roster with the next version, one lists every group with the key bundles of the accounts its rosters name. Its 8 tests cover each refusal, among them a roster signed by a member who is not the leader, and show that what is stored is byte for byte what the leader sent. The attack was played against a running server: an account added to the stored roster in the database is served in a roster that fails the check of every client with `bad_signature`, and the undo makes it verify again. The screens are not built yet |
| 8 | Transport and hardening | P1 | C3, C5 | 40 min | The phone reaches the server over TLS 1.3 with a certificate that Android trusts. Too many requests are answered with 429. A user name that suddenly maps to another account raises the warning. All the attacks built so far are run once in a row, as in the demo | In progress. The server half is done. With a certificate the server speaks HTTPS and WSS and accepts nothing below TLS 1.3: started with the certificate of the demo and reached through its public host name from the laptop, it answered `/health` over TLS 1.3 with the certificate accepted by the default authorities, and refused a client that offers TLS 1.2 at most. A Node client and the Edge browser both agreed with it on the hybrid group X25519MLKEM768. Registration, challenge and login share 60 requests a minute for one address, every other route has 300 a minute, and the request over the limit is answered 429 `rate_limited` and recorded in the audit log. The real-time channel opens only without an Origin, for the server's own origin and for the listed web origins. 5 tests cover the limits and the origins. The application on the phone was not moved to HTTPS on the day: the phone was checked against the certificate with its browser only. The warning about a user name, the ended session and the run of all attacks are being built |
| 9 | Database at rest, shown | P2 | A1 | 15 min | With the server stopped, a copy of the database file cannot be opened without the passphrase and contains no known user name. The same file opens with the passphrase | Done. A script plays someone who copied the disk of the server. On a copy of the data folder of a server that held three accounts, it showed that the file does not start with the header of a plain SQLite file, that the library refuses it with no key and with a wrong passphrase, that it opens with the right one, and that none of the six user names and display names is in the copied bytes, written as UTF-8 or as UTF-16. With a wrong passphrase the script ends with exit code 1. A test makes the same search on the files of an open database, with a control: once the encryption is taken off, the search finds every text. [Security model](Security-model#three-layers-and-what-each-one-is-for) says what this layer covers next to the other two, and its limit |
| 10 | Group hierarchy and subtasks | P2 | B1, B2 | 60 min | Members of a group have ranks. The leader of a group splits a task into smaller tasks for members, and the task completes when all of them are completed | Planned |
| 11 | AI agent | P2 | A2 | 60 min | An account of kind `agent`, run from the command line, receives a task, produces its result and completes it. The other participants are informed as for a person. The model behind the agent is a hosted one first, then one that runs on the laptop itself, which keeps the text of the task inside the chain | Dropped on the day of the event. With the time that was left, the scored criteria and their presentation came first. Nothing has to be undone: an account keeps its kind, `person` or `agent`, the chain draws the two differently, and an agent would be one more client of the same API |
| 12 | Extras | P2 | B3, F18, F19, F25 | | Fingerprints are confirmed by scanning a QR code. The last synchronized tasks are shown without the server. The user switches the interface between Romanian and English. The application is tried in Expo Go on iOS | Planned |
| 13 | Post-quantum key wrap | P2 | A3 | 45 min | The key of a task is wrapped with a hybrid of X25519 and ML-KEM-768. The suite opens its published test vector in the self-test, on the phone as well. The hybrid agrees with a second implementation. Every earlier check still passes | Done in the tests and in the browser. It was built ahead of slices 7 and 8, by a decision of the day: the hand-over to a group is built on the size of a wrapped key, so changing that size afterwards would have meant doing it twice. The published vector of the suite passes. The KEM agrees with one put together from the primitives of OpenSSL 3.5. The 50 tests of the protocol and the 32 of the server pass, and so do the browser checks of slices 3, 4 and 5 with the new keys. The database of the server that played them holds public keys of 1216 bytes and wrapped keys of 1168. On the phone (Android, API level 36, Expo Go) every check of the self-test passes, the published vector of the hybrid suite included. Wrapping a key takes 74 ms there and unwrapping one 133 ms, against 39 ms and 38 ms with X25519 alone, so the hybrid stays. The larger sets of published vectors, 1038 cases for the hybrid KEM, ML-KEM-768, X25519, Ed25519, AES-256-GCM and HKDF, now run with the tests of the protocol package, as [Security model](Security-model#how-the-cryptography-was-tested) describes |

## The demo

Every slice is checked against the same cast, which is also the cast of the presentation. The phone shows what the brief grades on a mobile client. The laptop shows the other accounts side by side, each in its own browser window at the width of a phone.

| Account | Where | Role in the example from the brief |
|---------|-------|------------------------------------|
| X | The phone | Creates the task, watches the chain grow, receives the completion notice |
| Y | Browser window 1 | Receives the task from X and delegates it to Z and to T |
| Z | Browser window 2 | Uses the third delegation, then tries a fourth and is refused |
| T | Browser window 3 | Completes the task |

The sequence: X creates a task on the phone and assigns it to Y. Y delegates it to Z and to T. The chain on the phone grows without a refresh. Z delegates once more, and the next attempt is refused with its reason. T completes the task, and the phone shows the notice. Then come the attacks.

The database is emptied by deleting the data folder of the server while the server is stopped, and a button on the self-test screen makes a device forget its accounts, so that the cast can be registered again from nothing.

### Attacks shown

The application is built for the case where things go wrong, the server included. Each attack below is carried out for real during the demo, by a script that has full access to the server and its database, or by a client that was modified to break the rules. The script is written in the slice that builds the defence.

| Attack | What happens | Slice |
|--------|--------------|------:|
| A password is stolen | Login from another device is refused, because that device cannot sign the challenge | 1 |
| Someone who controls the server replaces the public key of an account, to receive the next task meant for it | Every client refuses the key bundle: the key does not match the id of the account | 1 |
| The same attacker reads the database | The rows of a task are ciphertext, while the same task is readable on a participant's device | 2 |
| The same attacker changes one byte of a stored event, or inserts an event in a participant's name | The client marks the task as damaged from that event, because the signature or the chain does not verify | 2 |
| A modified client delegates a fourth time, or attaches a key for an account that its event does not name | The server refuses keys that do not match the signed recipients, and every honest client marks the fourth delegation as rejected | 3 |
| The audit log is edited | The verification script names every entry that no longer verifies | 6 |
| The attacker adds an account to a group | The roster is refused, because only the leader's key produces the id of the group | 7 |
| The server answers a search for a known user name with another account | The device warns that the name now points to a different account | 8 |
| The traffic is captured | TLS on the wire, and under it a request body that is ciphertext, as the browser's network panel shows | 8 |
| The database file, or the whole disk, is copied | The copy does not open without the passphrase | 9 |
| The wrapped task keys are copied today, to be opened when a quantum computer exists | Each wrapped key needs both X25519 and ML-KEM-768 to be broken. The attack script prints the wrapped keys, and a test shows that the secret of one half alone does not give the key | 13 |

## Decisions taken early

These cost nothing at the start and keep a P2 slice from needing a rewrite.

| Decision | Keeps possible |
|----------|----------------|
| The database is an encrypted file from the first commit | A1 |
| An account has a `kind`, `person` or `agent`, and the protocol package runs in plain Node | A2 |
| A group roster stores a role for each member | B1 |
| A task is a list of events, so a new kind of event is an addition and not a change | B2, and editing a task |
| Nothing in the client is specific to Android | B3 |
| Every text shown to the user comes from one table of strings | A second language (F25) |

## What only the phone can confirm

The design rests on a few facts about Expo Go and about the network that documentation and tests on a laptop cannot settle. Each is checked on the phone in the slice named in its row, before anything is built on top, and each has a fallback. Two things were run on the laptop before the design was fixed: the cryptographic libraries pass the published test vectors of X25519, Ed25519, HKDF and HPKE, also with WebCrypto removed as on the phone, and the encrypted database opens with its key and refuses to open without it.

| The design assumes | Slice | Checked by | If it fails |
|--------------------|------:|------------|-------------|
| The JavaScript cryptography runs in Expo Go and gives the same results as in Node | 0 | The self-test generates keys, signs and verifies, encrypts and decrypts, wraps and unwraps a key, and compares against the published test vectors | For HPKE alone: the same wrap written directly on X25519, HKDF and AES-GCM from `@noble`. For the rest there is no substitute, which is why this check comes first |
| The random generator of the phone is the secure one | 0 | The self-test runs key generation with `Math.random` replaced by a function that fails, so a hidden fallback stops the test | None. Keys are not generated from a weaker source |
| The secure storage keeps a key across a reload and a restart of Expo Go | 0 | Write, reload, restart, read | The accounts of the demo are registered again on the day. The name of the application in its configuration is fixed before the first key is made, because Expo Go ties stored data to it |
| The shared package is bundled for the phone and for the browser | 0 | The self-test imports it | Imports without file extensions, and `tsx` to run the server |
| The phone reaches the server through the hotspot, and a WebSocket stays open | 0 | A request to `/health` and an idle socket for 5 minutes | A firewall rule for the port; on Android 17, the permission for local network access |
| The phone resolves the public host name of the server to the hotspot address | 0 | A lookup of the name from the phone, as soon as the name exists | Plain HTTP inside the hotspot network |
| A notification raised by the application appears on screen | 4 | One test notification | The banner inside the application and the inbox carry the notice alone |
| Android accepts the certificate of the server | 8 | Opening `/health` over HTTPS from the phone | Plain HTTP inside the hotspot network, with the end-to-end encryption and the signatures unchanged |
| The hybrid key wrap runs in Expo Go, and fast enough to use | 13 | The self-test: the published vector of the suite, and the times of making a key pair, wrapping and unwrapping | The X25519 suite of HPKE that the application used before, restored by reverting one commit |

The self-test was run on the phone of the demo (Android, API level 36) on 4 December 2026, and none of its checks failed. The cryptography runs there as JavaScript, and these are the times it measured, next to the same code in a browser on the laptop:

| Operation | Phone | Browser on the laptop |
|-----------|------:|----------------------:|
| Making a new pair of keys | 7 ms | under 1 ms |
| Signing | 15 ms | under 1 ms |
| Verifying a signature | 32 ms | 1 ms |
| Wrapping a task key for a recipient | 39 ms | 1 ms |
| Unwrapping it | 38 ms | 1 ms |

At these times, verifying a task with all its 6 possible valid events takes about 0.2 seconds on the phone.

The two rows about wrapping were measured with the X25519 suite, before the key wrap became a hybrid of X25519 and ML-KEM-768 in slice 13. On the laptop, in Node, the hybrid takes 1.8 ms to wrap and 2.2 ms to unwrap, against 1.4 ms and 1.3 ms before. On the phone, measured by the self-test after the change, it takes 74 ms to wrap and 133 ms to unwrap. An unwrap happens once for each task when the application starts, and a wrap once for each account that receives a task.

The public host name of the server was looked up on the same day, from the phone on the hotspot and from the laptop: `/health`, opened through the name, answered on both. The phone therefore resolves the name to the hotspot address, which the certificate of slice 8 depends on.

The certificate was obtained on the same day too, ahead of slice 8, because it is the one step that depends on services outside the laptop and a failure had to show early. It comes from Let's Encrypt through the DNS challenge of the ACME protocol: the proof is a TXT record, set through the interface of DuckDNS, and setting it left the address record of the name in place. The ACME account has no contact address. The certificate has an ECDSA P-256 key and is valid until 4 March 2027. Its chain goes from the certificate through the intermediate YE2 and the root YE to ISRG Root X2, signed in turn by ISRG Root X1, which Android has trusted since version 7.1.

It was checked on a stand-in HTTPS server on port 3443 that accepts nothing below TLS 1.3:

| Check | Result |
|-------|--------|
| The steps, run first against the test environment of Let's Encrypt | A test certificate after 33 seconds, with the TXT record on all 9 name servers of DuckDNS |
| `/health` from the laptop, with the certificate store of Windows and with the one of Node | The certificate is accepted. The connection is TLS 1.3 with `TLS_AES_256_GCM_SHA384` |
| A client that offers TLS 1.2 at most | The handshake is refused |
| `/health` from the browser of the phone, on the hotspot | It opens with no warning, over TLS 1.3 |

The row about notifications was confirmed on the phone on the same day, after slice 4: a notification raised by the application comes down over the screen in Expo Go, for the test button of the inbox, for a task received and for a completion.

The checks of the certificate settle its row in the table above for the browser of the phone. The application in Expo Go takes its trusted authorities from Android itself and not from the browser, so the same row is confirmed for the application when slice 8 moves the server and the client to HTTPS.
