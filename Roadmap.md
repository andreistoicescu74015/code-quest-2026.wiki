# Roadmap

This page answers one question: what was built, in which order, how was each piece checked, and what was left out? The criteria it cites (C1 to C12, A1 to A3, B1 to B3) are in [Requirements](Requirements).

## Order of work

The work was cut into slices. A slice is a piece that works from the database to the screen, so every finished slice can be shown.

| Priority | Holds | Criteria |
|----------|-------|----------|
| P0 | The path every other piece needs: accounts with their keys, encrypted tasks, hand-over to an account with its rules | C1, C2, C4, C11, and the parts of C6 and C7 that do not involve groups |
| P1 | The other scored criteria: completion notices, the chain on the card, the logs, groups, then the secured transport and the hardening | C9, C8, C10, the group parts of C6 and C7, C3, C5 |
| P2 | The bonuses | A1, A2, A3, B1, B2, B3 |

A priority started when every slice of the one before it was done. Inside a priority, a slice came after the slices it depends on, and among the slices that could come next, the one that earns more points for the same work went first. This is why the completion notices and the chain, 10 points each, came before groups. When time ran short, slices were cut from the end of the list.

Two slices left that order. The post-quantum key wrap (slice 13) was built before groups: a hand-over to a group is built on the size of a wrapped key, and changing that size afterwards would have meant building the hand-over twice. Closing an account (slice 14) was added during the event, when it turned out that a device which deleted its keys left its account open on the server, where nobody could log in to it again and others could still hand it tasks.

C12, the presentation and the version history, ran through the whole day: every slice ended with its commits and with its wiki pages updated.

## How a slice was checked

| Check | What it is |
|-------|------------|
| Tests | The automated tests of the protocol package and of the server, 78 and 61 of them, run with `npm test`, and the type check, `npm run typecheck` |
| Browser check | A script that drives the web build of the client in headless Edge through the steps of the slice, against a running server, with one browser profile for each account. These scripts are not in the repository |
| Phone | The same steps by hand, in Expo Go on an Android phone (API level 36) |
| Attack | A script in `apps/server/scripts` that changes the database as someone who controls the server would, or that plays a client modified to break the rules. [Running locally](Running-locally#run-an-attack) lists the commands |

A slice counted as done when its tests passed, it worked in the browser and on the phone, each attack it defends against ended as the table of [attacks shown](#attacks-shown) says, and the wiki pages it changes were updated.

## Slices

| # | Slice | Criteria | Built | Checked by | Not done |
|---|-------|----------|-------|------------|----------|
| 0 | Foundations | C1 | The workspace installs with one command. The server answers `/health` from an encrypted database. The application opens in Expo Go and in the browser, with a self-test screen that checks the cryptography, the storage and the network of the device | Tests. The self-test, on the phone and in the browser: no check failed | The application does not stop a registration on a device that fails the self-test. The screen says not to create an account there, and the choice is the user's |
| 1 | Accounts | C2, C4, C11 | Registration with keys made on the device, login with the password and a signature of the device, logout, several accounts on one device in turn, and a directory in which a user finds the others by name and sees their fingerprints | Tests. Browser check. Attacks: a login without the key of the device, and a replaced public key. On the phone, accounts were registered | |
| 2 | Tasks | C1, C2, C6, C11 | A user creates a task with a title, a description and a deadline. The server stores it as ciphertext. A stored event that was changed makes the client mark the task as damaged | Tests. Browser check. Attacks: reading the database, one changed byte, an event inserted in the name of the creator. On the phone, a task was created | A device keeps no copy of a task. It reads its tasks from the server at each start, so it shows none without the server |
| 3 | Hand-over to an account | C7 | The example of the brief: X assigns to Y, Y delegates to Z and to T. A fourth delegation and a delegation to a participant are refused, each with its reason. Two hand-overs sent at the same moment end in one order on every client | Tests. Browser check on five devices. Attack: the modified client. On the phone, a task was handed over | |
| 4 | Completion and notices | C9, C3 | A participant completes a task. Every other participant whose application is open gets a banner, a notification and an inbox entry within seconds, without refreshing. A participant who was offline finds the inbox entry at the next start. An account is also told when it receives a task. After the server restarts, the real-time channel of an open client comes back by itself | Tests. Two browser checks: the notices with five accounts, and the reconnection. On the phone, with a second account in a browser, a test notification, the notice of a task received and the notice of a completion each appeared | Notifications while the application is closed. They need a push service and a native build, which Expo Go does not allow |
| 5 | Chain on the card | C8 | The task screen draws the chain as a tree above the card: who gave the task to whom and when, who holds it now, and how many of the 3 delegations are used. A rejected hand-over is a row marked with its reason. The card in the list shows the chain as a strip of nodes. The chain is also given in words for a screen reader | Browser check, also on a screen 320 wide. On the phone, the chain of a task assigned from another account was seen | |
| 6 | Logs | C10 | The server writes an audit entry for every registration, login, logout, closing, task creation, append, group creation and roster change, accepted or refused, and chains the entries with a keyed hash. A script verifies the chain and names every entry that fails. The device keeps a log of the user's actions and of every check that failed, with a screen that lists them | Tests. Attack: an edited audit entry is named by the script, and the chain verifies again after the undo. Browser check of the device log | A login whose answer fails the check of the account is refused, but not written to the device log |
| 7 | Groups | C6, C7 | A user creates a group, and its leader adds and removes members. A task handed over to a group reaches each member and counts as one hand-over: the assignment when it is the first, one delegation otherwise. The chain draws the group as one node, with its members and the version of the roster that was used. A roster that the leader did not sign is refused by the server and by every client, and a device refuses a roster older than one it has verified | Tests. Attack: an account added to the stored roster. Browser check with three accounts | Not played in a browser check: adding a member on the group screen, a delegation to a group, and a member completing the task. The chain does not mark a hand-over that used an older roster than the device knows. It shows the version used |
| 8 | Transport and hardening | C3, C5 | Started with a certificate, the server speaks HTTPS and WSS and accepts nothing below TLS 1.3. Requests are limited for each address and each account, and the request over the limit is answered with 429. The real-time channel opens only for the origins the server knows. A device warns when a user name it knows points to another account, and does not offer that account for a hand-over. A session that the server no longer knows leads to the login screen with a notice | Tests. The server reached from the laptop through its public host name: TLS 1.3, the certificate accepted by the default authorities, a client that offers TLS 1.2 at most refused, a client that offers only the hybrid group X25519MLKEM768 accepted. Attack: an account of the attacker put under a known user name. Browser check. All the attacks, run once in a row against one server, each followed by its undo, from a command-line client built on the protocol package | The application on the phone was not moved to HTTPS: the phone was checked against the certificate with its browser only. A device learns a user name from a search and from the screen of an account, not from a synchronization. The reaction of the client to a channel closed for an ended session was not played in a browser check |
| 9 | Database at rest, shown | A1 | A script plays someone who copied the disk of the server: the copy does not start like a plain SQLite file, does not open without the passphrase, opens with it, and holds none of the user names in its bytes | The script, on a copy of the data folder of a server that held accounts. A test makes the same search with a control: once the encryption is taken off, the search finds every text | |
| 10 | Group hierarchy and subtasks | B1, B2 | Nothing. A roster has two roles, leader and member | | Left out. The scored criteria and their checks took the time of the event |
| 11 | AI agent | A2 | Nothing. An account has a kind, person or agent, and the chain draws the two differently | | Left out, so that the scored criteria could be finished and shown |
| 12 | Extras | B3 | Nothing | | Left out: confirming fingerprints by QR code, showing tasks without the server, a choice of language (the interface is in English only), and iOS, which was not tried because only an Android phone was at hand |
| 13 | Post-quantum key wrap | A3 | The key of a task is wrapped with a hybrid of X25519 and ML-KEM-768 | Tests: the published vector of the suite, 1038 cases of published vectors, and the same mechanism put together from the primitives of OpenSSL 3.5. On the phone the self-test opens the published vector of the suite | Signatures stay on Ed25519. [Security model](Security-model#against-a-quantum-computer) says why |
| 14 | Closing an account | C5, C11 | A device closes its account with a statement it signs, before it deletes the keys. The server keeps the statement and afterwards refuses a login, a task and a place in a group for the account. Every client sees the account as closed. An account that still holds a task is not closed | Tests. Browser check, including a server that says closed without a statement the account signed, and a closing whose answer was lost | Not played in a check: a closing while the server is stopped, and the button that makes a device forget an account the server does not know |

The screens of slices 6, 7, 8 and 14 were built in the last hours of the event. Each passed its browser check. On the phone they were tried by hand at the end of the event, without following the steps of the checks, and the attacks were not run there.

Slices 4, 8 and 14 were reviewed after they were built. Each finding was reproduced by running it, and the faults found were corrected and are covered by tests:

- a server could make a client replace a verified state with an older one,
- one call without an answer could hold back every later synchronization,
- a request refused by the limits still wrote an audit entry, each login of one account brought a new allowance, and a page of another site could use up the allowance of a user's address,
- a device deleted its keys on the word of the server alone,
- a task could still be handed over to a closed account that held a key from an earlier, rejected event.

Two findings were kept as [limits](Security-model#limits): a hand-over to a group is accepted with an older roster that the leader also signed, and a bad first wrapped key leaves an account unable to read its task. The screens of the client written for slices 7, 8 and 14 were not reviewed.

## The demo

Every slice was checked against the same cast, which is also the cast of the presentation. The phone shows what the brief grades on a mobile client. The laptop shows the other accounts side by side, each in its own browser window at the width of a phone.

| Account | Where | Role in the example from the brief |
|---------|-------|------------------------------------|
| X | The phone | Creates the task, watches the chain grow, receives the completion notice |
| Y | Browser window 1 | Receives the task from X and delegates it to Z and to T |
| Z | Browser window 2 | Uses the third delegation, then tries a fourth and is refused |
| T | Browser window 3 | Completes the task |

The sequence: X creates a task on the phone and assigns it to Y. Y delegates it to Z and to T. The chain on the phone grows without a refresh. Z delegates once more, and the next attempt is refused with its reason. T completes the task, and the phone shows the notice. Then come the attacks.

The cast is registered again from nothing by deleting the data folder of the server while the server is stopped and pressing the button on the self-test screen that removes the accounts from a device. [Running locally](Running-locally#check-a-device) says what that button does to each account.

### Attacks shown

The application is built for the case where things go wrong, the server included. Each attack below is carried out for real, by a script that has full access to the server and its database, or by a client that was modified to break the rules.

| Attack | What happens | Slice |
|--------|--------------|------:|
| A password is stolen | Login from another device is refused, because that device cannot sign the challenge. The application says that the device does not hold the keys of the account, and a request made without the application is refused by the server with `bad_credentials` | 1 |
| Someone who controls the server replaces the public key of an account, to receive the next task meant for it | Every client refuses the key bundle: its signature no longer verifies | 1 |
| The same attacker reads the database | The rows of a task are ciphertext, while the same task is readable on a participant's device | 2 |
| The same attacker changes one byte of a stored event, or inserts an event in a participant's name | The client marks the task as damaged from that event, because the signature does not verify | 2 |
| A modified client delegates a fourth time, or attaches a key for an account that its event does not name | Every honest client marks the fourth delegation as rejected, and the server refuses keys that do not match the signed recipients | 3 |
| The audit log is edited | The verification script names every entry that no longer verifies | 6 |
| The attacker adds an account to a group | The roster is refused, because only the key of the leader signs a roster for the id of the group | 7 |
| The server answers a search for a known user name with another account | The device warns that the name now points to a different account | 8 |
| The traffic is captured | TLS on the wire, and under it a request body that is ciphertext, as the network panel of the browser shows | 8 |
| The database file, or the whole disk, is copied | The copy does not open without the passphrase | 9 |
| The wrapped task keys are copied today, to be opened when a quantum computer exists | Each wrapped key needs both X25519 and ML-KEM-768 to be broken. The attack script prints the wrapped keys, and a test shows that the secret of one half alone does not give the key | 13 |

## Decisions taken early

These cost nothing at the start and kept a later slice from needing a rewrite.

| Decision | What it kept possible |
|----------|-----------------------|
| The database is an encrypted file | A1, built as slice 9 |
| A task is a list of events, so a new kind of event is an addition and not a change | Closing an account and groups, added without changing how a task is stored |
| An account has a `kind`, `person` or `agent`, and the protocol package runs in plain Node | A2, not built: an agent would be one more client of the same API |
| A group roster stores a role for each member | B1, not built |
| Every text shown to the user comes from one table of strings | A second language, not built |

## What the phone confirmed

The design rests on a few facts about Expo Go and about the network that tests on a laptop cannot settle. Each was checked on the phone of the demo (Android, API level 36) on 4 December 2026.

| The design assumes | Checked by | Result |
|--------------------|------------|--------|
| The cryptography, written in JavaScript, runs in Expo Go and gives the same results as in Node | The self-test: it generates keys, signs and verifies, encrypts and decrypts, wraps and unwraps a key, and compares against published test vectors | No check failed |
| The random generator of the phone is the secure one | The self-test draws random bytes with `Math.random` replaced by a function that fails, so a hidden fallback stops the test | No check failed |
| The secure storage keeps a key, and the phone reaches the server through the hotspot of the laptop | The self-test writes a value and reads it back, and asks the server for `/health` | No check failed. Two checks of the self-test need time: a value read back after a restart of Expo Go, and a real-time channel that stays open for 5 minutes. They show as waiting until then, and whether they were watched to the end on the phone was not recorded |
| The phone resolves the public host name of the server to the hotspot address | `/health`, opened through the name from the phone | It answered |
| A notification raised by the application appears on screen | The test button of the inbox, a task received and a completion | Each came down over the screen |
| Android accepts the certificate of the server | `/health` over HTTPS, opened in the browser of the phone | It opened with no warning, over TLS 1.3. Not checked for the application itself, which was not moved to HTTPS. Until it is, the fallback is plain HTTP inside the hotspot network, with the end-to-end encryption and the signatures unchanged |
| The hybrid key wrap runs in Expo Go, and fast enough to use | The self-test: the published vector of the suite, and the times below | Passed |

The cryptography runs on the phone as JavaScript. These are the times the self-test measured there:

| Operation | Phone |
|-----------|------:|
| Making a new pair of signing keys | 7 ms |
| Signing | 15 ms |
| Verifying a signature | 32 ms |
| Wrapping a task key for a recipient | 74 ms |
| Unwrapping it | 133 ms |

At these times, verifying a task with all its 6 possible valid events takes about 0.2 seconds on the phone. An unwrap happens once for each task when the application starts, and a wrap once for each account that receives a task.
