# Roadmap

This page says in which order the application is built, when a piece of work counts as done, how the demo is cast, what the design assumes that only a real phone can confirm, and what is built so far. The requirements it refers to (F1, C7 and so on) are in [Product requirements](Product-requirements) and [Requirements](Requirements).

## Priorities

| Priority | Holds | Criteria |
|----------|-------|----------|
| P0 | The path every other piece needs: accounts with their keys, encrypted tasks, hand-over to an account with its rules | C1, C2, C4, C11, and the parts of C6 and C7 that do not involve groups |
| P1 | The other scored criteria, in the order of points earned for the work: completion notices, the chain on the card, the logs, groups, then the secured transport and the hardening | C9, C8, C10, the group parts of C6 and C7, C3, C5 |
| P2 | The bonuses and the extras | A1, A2, B1, B2, B3 |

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
3. The wiki pages it changes are updated in the same step.
4. It is committed, one commit for each logical change, as [CONTRIBUTING.md](https://github.com/andreistoicescu74015/code-quest-2026/blob/main/CONTRIBUTING.md) describes.

## Slices

| # | Slice | Priority | Criteria | Time box | Done when | Status |
|---|-------|----------|----------|---------:|-----------|--------|
| 0 | Foundations | P0 | C1 | 40 min | The workspace installs with one command. The server answers `/health` from an encrypted database. The application opens in Expo Go and in the browser, and its self-test screen passes the rows marked for slice 0 in [what only the phone can confirm](#what-only-the-phone-can-confirm) | Planned |
| 1 | Accounts | P0 | C2, C4, C11 | 45 min | One user registers on the phone and another in the browser. Each logs out and in again. A second account on the same phone works. A wrong password is refused, and so is a login from a device that does not hold the account's keys. Each user finds the other by name and sees the fingerprint | Planned |
| 2 | Tasks | P0 | C1, C2, C6, C11 | 45 min | A user creates a task with a title, a description and a deadline, and finds it again after restarting the application. The row in the database is ciphertext. A stored event with one changed byte makes the client mark the task as damaged | Planned |
| 3 | Hand-over to an account | P0 | C7 | 35 min | The example from the brief works: X assigns to Y, Y delegates to Z and to T. A fourth delegation is refused and the application says why. A delegation to a participant is refused. Two hand-overs sent at the same moment end in one order on every client | Planned |
| 4 | Completion and notices | P1 | C9, C3 | 40 min | A participant completes a task. Every other participant whose application is open sees a banner, a notification and an inbox entry within seconds, without refreshing. A participant who was offline finds the inbox entry at the next start. An account is also told when it receives a task | Planned |
| 5 | Chain on the card | P1 | C8 | 45 min | The task screen shows the chain as a tree above the card: who gave the task to whom and when, who holds it now, and how many of the 3 delegations are used. The card in the list shows the chain as a strip of nodes. Both read correctly for the example from the brief | Planned |
| 6 | Logs | P1 | C10 | 25 min | The server records every authentication attempt and every change. The script that verifies the audit chain passes, and fails after one row is edited by hand. The log screen on the phone lists the user's actions and the events the client rejected | Planned |
| 7 | Groups | P1 | C6, C7 | 40 min | A user creates a group and adds two members. A task handed over to the group reaches each member and the chain shows the group as one node. A roster that the leader did not sign is refused by the server and by the clients | Planned |
| 8 | Transport and hardening | P1 | C3, C5 | 40 min | The phone reaches the server over TLS 1.3 with a certificate that Android trusts. Too many requests are answered with 429. A user name that suddenly maps to another account raises the warning. The evidence scripts run | Planned |
| 9 | Database at rest, shown | P2 | A1 | 15 min | With the server stopped, a copy of the database file cannot be opened without the passphrase and contains no known user name. The same file opens with the passphrase | Planned |
| 10 | Group hierarchy and subtasks | P2 | B1, B2 | 60 min | Members of a group have ranks. The leader of a group splits a task into smaller tasks for members, and the task completes when all of them are completed | Planned |
| 11 | AI agent | P2 | A2 | 60 min | An account of kind `agent`, run from the command line, receives a task, produces its result and completes it. The other participants are informed as for a person | Planned |
| 12 | Extras | P2 | B3, F18, F19, F25 | | Fingerprints are confirmed by scanning a QR code. The last synchronized tasks are shown without the server. The user switches the interface between Romanian and English. The application is tried in Expo Go on iOS | Planned |

## The demo

Every slice is checked against the same cast, which is also the cast of the presentation. The phone shows what the brief grades on a mobile client. The laptop shows the other accounts side by side, each in its own browser window at the width of a phone.

| Account | Where | Role in the example from the brief |
|---------|-------|------------------------------------|
| X | The phone | Creates the task, watches the chain grow, receives the completion notice |
| Y | Browser window 1 | Receives the task from X and delegates it to Z and to T |
| Z | Browser window 2 | Uses the third delegation, then tries a fourth and is refused |
| T | Browser window 3 | Completes the task |

The sequence: X creates a task on the phone and assigns it to Y. Y delegates it to Z and to T. The chain on the phone grows without a refresh. Z delegates once more, and the next attempt is refused with its reason. T completes the task, and the phone shows the notice. Then come the pieces of evidence: the body of a request in the browser's network panel, the rows of the database, an event changed by hand that the client marks as damaged, the audit chain verified, and a copy of the database that does not open.

A script empties the database, and a button on the self-test screen makes a device forget its accounts, so that the cast can be registered again from nothing.

## Decisions taken early

These cost nothing at the start and keep a P2 slice from needing a rewrite.

| Decision | Keeps possible |
|----------|----------------|
| The database is an encrypted file from the first commit | A1 |
| An account has a `kind`, `person` or `agent`, and the protocol package runs in plain Node | A2 |
| A group roster stores a role for each member | B1 |
| A task is a list of events, so a new kind of event is an addition and not a change | B2, and editing a task |
| Nothing in the client is specific to Android | B3 |
| Every text shown to the user comes from one table of strings, in Romanian and in English | The choice of language (F25) |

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
