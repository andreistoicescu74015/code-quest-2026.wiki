# API

This page specifies the interface between a client and the server: the routes, the format of requests and responses, the real-time channel and the way a client synchronizes. [Data model](Data-model) describes the objects named here.

## Conventions

- Every route is under `/v1` and exchanges JSON over HTTPS.
- Byte values are strings in base64url without padding. Times are integers, in milliseconds since 1 January 1970 UTC.
- A request that needs an account carries `Authorization: Bearer <token>`. The token comes from registration or login.
- A refused request has an HTTP status and a body of the form `{"error": {"code": "stale_head", "message": "..."}}`. The client decides what to do from `code`, and shows its own text.
- The server validates every request body against a schema and refuses unknown fields and oversized bodies.
- The server generates an OpenAPI description of these routes from the same schemas and serves it, with a page to browse it, at `/docs`.

## Routes

| Method and path | Purpose | Success | Refusals |
|-----------------|---------|---------|----------|
| `POST /v1/auth/register` | Create an account | 201, the account and a token | 409 `username_taken`, 422 `invalid_keys`, 429 `rate_limited` |
| `POST /v1/auth/challenge` | Get a random challenge to sign | 200 | 429 `rate_limited` |
| `POST /v1/auth/login` | Open a session | 200, a token and the account | 401 `bad_credentials`, 429 `rate_limited` |
| `POST /v1/auth/logout` | Close the session | 204 | 401 |
| `GET /v1/me` | The account of the session | 200 | 401 |
| `GET /v1/accounts?search=` | Find accounts by user name or display name | 200, key bundles | 401 |
| `GET /v1/accounts/{id}` | One account | 200, a key bundle | 401, 404 |
| `POST /v1/groups` | Create a group from a signed roster | 201 | 401, 403 `not_leader`, 409 `group_exists`, 422 `invalid_signature`, 422 `unknown_member` |
| `GET /v1/groups` | All groups with their rosters, and the key bundles of the accounts they name | 200 | 401 |
| `PUT /v1/groups/{id}/roster` | Replace the roster with its next version | 200 | 401, 403 `not_leader`, 404, 409 `stale_version`, 422 `invalid_signature`, 422 `unknown_member` |
| `POST /v1/tasks` | Create a task from its first event | 201 | 401, 403 `not_author`, 409 `task_exists`, 422 `invalid_signature`, 422 `grant_mismatch` |
| `POST /v1/tasks/{id}/events` | Append an event, with the wrapped keys it brings | 201 | 401, 403 `not_author`, 403 `not_reader`, 404, 409 `stale_head`, 409 `task_full`, 422 `invalid_signature`, 422 `grant_mismatch` |
| `GET /v1/sync?cursor=` | Everything new for the account since a cursor | 200 | 401 |
| `GET /v1/ws` | The real-time channel, a WebSocket | 101 | |
| `GET /health` | Says that the server and its database answer | 200 | 503 |

Any route can also answer 422 `invalid_input` when the body does not match its schema, and 429 `rate_limited`.

## Authentication

The client never sends the password or a private key. It sends `authKey`, a key derived from the password on the device, and at login a signature made with the private signing key (see [Security model](Security-model#login)).

Registration:

```json
POST /v1/auth/register
{
  "bundle": { "username": "ioana", "displayName": "Ioana Mureșan", "kind": "person",
              "signPub": "...", "boxPub": "...", "createdAt": 1796390000000, "sig": "..." },
  "authKey": "..."
}
```

`bundle` is the signed key bundle of the account. The server checks that its signature is valid for the names and keys it holds, computes the account id from `signPub`, stores a salted scrypt hash of `authKey`, and answers with the account and a session token.

Login takes two requests:

```json
POST /v1/auth/challenge
{ "username": "ioana" }

200
{ "challenge": "...", "expiresAt": 1796390060000 }
```

```json
POST /v1/auth/login
{ "username": "ioana", "authKey": "...", "challenge": "...", "sig": "..." }

200
{ "token": "...", "account": { "id": "...", "username": "ioana", "...": "..." } }
```

`challenge` is 32 random bytes that the server remembers for 60 seconds and accepts once. `sig` is the account's signature over `["cq1.login", username, challenge]`. `login` answers 401 `bad_credentials` whether the name, the password or the signature is wrong.

User names are not secret. Registration says when a name is taken, and every account can search the directory, because the server is the address book of the company.

The token is 32 random bytes. The server stores only its hash, valid for 12 hours, and deletes it at logout.

## Accounts and groups

An account is returned as its key bundle:

```json
{ "id": "...", "username": "ioana", "displayName": "Ioana Mureșan", "kind": "person",
  "signPub": "...", "boxPub": "...", "createdAt": 1796390000000, "sig": "..." }
```

The client checks the signature and that `id` is the fingerprint of `signPub` before it uses a bundle. A search answers with `{"accounts": [...]}`, at most 50 of them, and an empty search lists the directory.

A group is created and changed by sending its whole roster, signed by the leader:

```json
{ "roster": { "groupId": "...", "salt": "...", "version": 2, "leader": "...", "name": "QA team",
              "members": [ ["<account id>", "leader"], ["<account id>", "member"] ] },
  "sig": "..." }
```

The server checks that `groupId` is derived from `leader` and `salt`, that the account of the session is that leader (otherwise 403 `not_leader`), that the signature is valid for the leader's key, that every member is a registered account (otherwise 422 `unknown_member`), and that `version` is 1 for a new group or one more than the stored version (otherwise 409 `stale_version`). A roster sent to the address of another group is refused with 422 `invalid_input`. The server stores the roster and its signature as they came and serves exactly those. It cannot change a roster itself, because it cannot sign one. Every client makes the same checks on a roster it receives.

`GET /v1/groups` answers with `{"groups": [...], "accounts": [...]}`: every group as its signed roster, in the order of creation, and the key bundle of every account these rosters name. A client needs the bundle of the leader to check a roster and the bundles of the members to wrap a task key for them. The list of groups is open to every account, like the directory of accounts.

## Tasks

Creating a task and appending an event send the same object, an event envelope and the wrapped keys that come with it:

```json
POST /v1/tasks/{id}/events
{
  "event": { "taskId": "...", "seq": 2, "prev": "...", "author": "...", "createdAt": 1796393600000,
             "recipients": [ "<account id>" ], "nonce": "...", "ciphertext": "...", "sig": "..." },
  "grants": [ { "account": "<account id>", "wrap": "..." } ]
}
```

`POST /v1/tasks` takes the envelope with `seq` 0, whose only recipient is the creator. A hand-over lists the accounts that receive the task. A completion lists none.

The answer is `{"changeId": 1057, "hash": "..."}`: the position of the event in the synchronization order, and its hash, which the next event of the task has to name as `prev`.

Before it stores an event the server checks, without reading the body, that:

1. the author is the account of the session (otherwise 403 `not_author`) and was already given the task (or is creating it),
2. the signature is valid for the author's key,
3. `seq` and `prev` continue the stored chain exactly: `seq` is the stored `head_seq` plus one and `prev` is the stored `head_hash`,
4. the grants match the signed recipients: there is one grant for each recipient that holds none yet, and no grant for any other account,
5. the task has fewer than 64 events.

A client that did not receive the answer can send the same event again. The server recognizes an event it already stored by its position and hash, answers 200 and stores nothing. This holds for the first event too: `task_exists` is returned only when a different first event is stored under that id.

When two clients append at the same time, the second fails check 3 and receives 409 `stale_head`. It synchronizes, applies the rules of the task again to the new history, and, if its action is still allowed, encrypts and signs a new event for the new position. This gives the events of a task one order that every participant sees, which the limit of 3 delegations needs.

The rules of a task (who may hand over, the limit, completion) depend on the encrypted body, so the server does not decide them. The clients do, as [Data model](Data-model#the-state-of-a-task) describes.

## Synchronization

A client keeps a cursor, the highest `changeId` it has seen, and asks for what is newer:

```json
GET /v1/sync?cursor=1041

200
{
  "cursor": 1057,
  "tasks": [
    { "taskId": "...", "wrap": "...",
      "events": [ { "changeId": 1049, "seq": 0, "...": "..." }, { "changeId": 1057, "seq": 1, "...": "..." } ] }
  ],
  "accounts": [ { "id": "...", "username": "ana", "...": "..." } ]
}
```

`accounts` holds the key bundle of every account that the returned events name as author or recipient, so that the client can verify signatures without asking again. The client checks each bundle against its id before it uses it.

For a task the account was already given, the answer holds the events after the cursor. For a task the account was given after the cursor, the answer holds the wrapped key and the whole history of the task from event 0, because the new participant needs it to verify the chain. A cursor of 0 returns everything the account was given. The answer always carries the newest cursor, also when nothing is new.

The first synchronization of an account on a device sets a baseline: it raises no notice. After that, a client raises a notice for an event that is newer than the last one it looked at for notices and was written by someone else, in two cases: the event gives a task to this account, or it completes a task in which this account participates. The position of the last event looked at is kept on the device, so a notice is raised once, also when the application was closed in between.

## Real-time channel

The client opens a WebSocket to `/v1/ws` and sends `{"type": "auth", "token": "..."}` as its first message. When the token belongs to an open session, the server answers `{"type": "ready"}`. It closes the connection with code 4401 when the first message is anything else or the token has no open session, and with code 4408 when 5 seconds pass without a first message.

After `ready` the server sends one small message whenever an event is stored for a task the account was given. The author of the event receives it too:

```json
{ "type": "changed", "cursor": 1057 }
```

`cursor` is the `changeId` of the stored event. The message carries no task data. The client answers it by calling `/v1/sync`, so the WebSocket is only a signal and a client that missed it loses nothing: it synchronizes again when it reconnects and when the application returns to the foreground.

The server reads nothing after the first message and refuses a message longer than 1 KB. It sends a ping every 25 seconds and drops a connection that does not answer. At the same moment it closes, with code 4401, a connection whose session has ended through logout or expiry. A client that loses the connection reconnects after 1 second, then waits twice as long after each failure, up to 15 seconds. This includes code 4408, which a phone can meet when it is busy verifying signatures at the moment the socket opens. After code 4401 the client does not reconnect, because the session is over.

The same code opens the WebSocket on the phone and in the browser. A browser cannot add headers to a WebSocket request, which is why the token travels in the first message and not in a header or in the address.

## Limits

The server enforces:

| Limit | Value |
|-------|-------|
| `register`, `challenge` and `login` | 10 requests a minute for one address |
| Other routes | 300 requests a minute for one account |
| Request body | 64 KB. For the two routes that take an event, 192 KB: an event that gives its task to 50 accounts carries 50 wrapped keys of about 1.6 KB each |
| Events in one task | 64 |

The client enforces the limits on what the server cannot read: a title of at most 200 characters and a description of at most 10,000.
