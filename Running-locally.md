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
| Cryptography | The primitives give the answers published in RFC 7748, RFC 8032, RFC 5869 and RFC 9180 and the same answer as OpenSSL for AES-256-GCM. Random bytes come from the secure generator: the check runs with `Math.random` replaced by a function that fails, so a hidden fallback cannot pass |
| Keeping keys | A value written to the storage of the device can be read back. On the phone, a second run after closing and reopening Expo Go shows that the value survived |
| Network | The server answers `/health`, and a WebSocket to it stays open for 5 minutes |

## Run an attack

`apps/server/scripts/attack.ts` plays someone who controls the server and its database. It needs the passphrase in `CQ_DB_PASSPHRASE` and can run while the server is running. From `apps/server`:

```
node scripts/attack.ts swap-key ioana
node scripts/attack.ts restore-key ioana
```

`swap-key` replaces the encryption key of the account with a key of the attacker, who hopes to receive the next task meant for that account. A client that looks the account up afterwards says that the server sent an account whose keys fail verification, and leaves it out. `restore-key` puts the real key back. [Roadmap](Roadmap#attacks-shown) lists the attacks and the slice that adds each one.

## Tests

```
npm test
npm run typecheck
```

`npm test` runs the tests of the protocol package and of the server with the test runner built into Node. The tests of the server use a temporary database and do not touch `apps/server/data`.
