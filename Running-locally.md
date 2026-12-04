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
| `CQ_PORT` | `3000` | The port the server listens on |
| `CQ_DATA_DIR` | `data` | The folder of the database |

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

## Check a device

The first screen of the client opens the self-test. Run it on every device before using the application there, because no key is made on a device that fails it.

| Section | What it checks |
|---------|----------------|
| Cryptography | The primitives give the answers published in RFC 7748, RFC 8032, RFC 5869 and RFC 9180 and the same answer as OpenSSL for AES-256-GCM. The suite that wraps task keys, a hybrid of X25519 and ML-KEM-768, opens the test vector published for it in draft-ietf-hpke-pq-05, Appendix A.5. Random bytes come from the secure generator: the check runs with `Math.random` replaced by a function that fails, so a hidden fallback cannot pass |
| Keeping keys | A value written to the storage of the device can be read back. On the phone, a second run after closing and reopening Expo Go shows that the value survived |
| Network | The server answers `/health`, and a WebSocket to it stays open for 5 minutes. The WebSocket check needs an account that is logged in, because the server closes a channel that does not present a session within 5 seconds |

Notifications are checked from the inbox of an account, the screen named `Noutăți`: the button `Trimite o notificare de probă` raises a test notification. On the phone the application asks for the permission to show notifications when an account is opened, and Android grants it to Expo Go as a whole. In a browser the same screen has a button that asks for the permission, because a browser accepts the question only from a press.

## Run an attack

`apps/server/scripts/attack.ts` plays someone who controls the server and its database. It needs the passphrase in `CQ_DB_PASSPHRASE` and can run while the server is running. From `apps/server`:

| Command | What the attacker does | What a client shows afterwards | Undo |
|---------|------------------------|--------------------------------|------|
| `node scripts/attack.ts swap-key ioana` | Replaces the encryption key of an account with a key of their own, hoping to receive the next task meant for that account | The server sent an account whose keys fail verification, and it was left out | `restore-key ioana` |
| `node scripts/attack.ts read-tasks` | Prints everything the database holds about tasks | Nothing changes. The output is who wrote each event, who it gave the task to, and a body that is ciphertext, then the wrapped keys of the tasks: 1168 bytes each, which neither X25519 nor ML-KEM-768 alone opens | |
| `node scripts/attack.ts flip-byte` | Changes one byte of the newest stored event | The task is marked as damaged: the signature of the event no longer verifies | `restore-byte` |
| `node scripts/attack.ts forge-event` | Adds an event to the newest task in the name of its creator | The task is marked as damaged from that event, and the state before it is shown | `remove-forged` |
| `node scripts/attack.ts edit-audit` | Changes the outcome of the newest refused login in the audit log to `ok`, as someone with the database but without the key of the log would | Nothing changes on a client. `node scripts/audit.ts verify` names the entry | `restore-audit` |
| `node scripts/attack.ts add-member dan` | Adds an account to the stored roster of the newest group, with the version raised by one, hoping that the account receives the next task handed over to the group | The roster that the server now serves fails the check that every client makes on a roster: its signature is not the leader's | `remove-member` |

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
| `node scripts/audit.ts verify` | When the chain is intact, the number of entries and the last keyed hash. Otherwise the first entry that does not verify and why: its fields were changed, or an entry before it is missing. The exit code is then 1 |

The number of entries and the last hash are worth noting somewhere outside the server: a log that was cut short at its end still verifies, and only these two values show it.

## Tests

```
npm test
npm run typecheck
```

`npm test` runs the tests of the protocol package and of the server with the test runner built into Node. The tests of the server use a temporary database and do not touch `apps/server/data`.
