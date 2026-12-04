# API

This page specifies the interface between a client and the server: the routes, the format of requests and responses, the real-time channel and the way a client synchronizes. [Data model](Data-model) describes the objects named here.

## Conventions

- Every route is under `/v1` and exchanges JSON over HTTPS. A server started without a certificate, as on a development machine, serves the same routes over plain HTTP.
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
| `POST /v1/auth/login` | Open a session | 200, a token and the account | 401 `bad_credentials`, 403 `account_closed`, 429 `rate_limited` |
| `POST /v1/auth/logout` | Close the session | 204 | 401 |
| `GET /v1/me` | The account of the session | 200 | 401 |
| `GET /v1/accounts?search=` | Find accounts by user name or display name | 200, key bundles | 401 |
| `GET /v1/accounts/{id}` | One account | 200, a key bundle | 401, 404 |
| `GET /v1/accounts/{id}/state` | Whether the server knows an account, and whether it is closed. It needs no session | 200, `open` or `closed`, and for a closed account its closing statement | 404 |
| `POST /v1/accounts/close` | Close the account of the session, with a statement that its device signed | 200, the account with its closed mark | 401, 403 `not_owner`, 422 `invalid_signature` |
| `POST /v1/groups` | Create a group from a signed roster | 201 | 401, 403 `not_leader`, 409 `group_exists`, 422 `invalid_signature`, 422 `unknown_member`, 422 `closed_member` |
| `GET /v1/groups` | All groups with their rosters, and the key bundles of the accounts they name | 200 | 401 |
| `PUT /v1/groups/{id}/roster` | Replace the roster with its next version | 200 | 401, 403 `not_leader`, 404, 409 `stale_version`, 422 `invalid_signature`, 422 `unknown_member`, 422 `closed_member` |
| `POST /v1/tasks` | Create a task from its first event | 201 | 401, 403 `not_author`, 409 `task_exists`, 422 `invalid_signature`, 422 `grant_mismatch`, 422 `recipient_closed` |
| `POST /v1/tasks/{id}/events` | Append an event, with the wrapped keys it brings | 201 | 401, 403 `not_author`, 403 `not_reader`, 404, 409 `stale_head`, 409 `task_full`, 422 `invalid_signature`, 422 `grant_mismatch`, 422 `recipient_closed` |
| `GET /v1/sync?cursor=` | Everything new for the account since a cursor | 200 | 401 |
| `GET /v1/ws` | The real-time channel, a WebSocket | 101 | |
| `GET /health` | Says that the server and its database answer | 200 | 503 |

Any route can also answer 422 `invalid_input` when the body does not match its schema. Any route except `/health` can answer 429 `rate_limited` when its caller has sent more requests than the [limits](#limits) allow, with a `Retry-After` header that gives the seconds to wait.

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

An account that was closed carries one more field, in every answer that holds it:

```json
{ "id": "...", "username": "ioana", "...": "...", "closed": { "at": 1796400000000, "sig": "..." } }
```

`closed` holds the time and the signature of the closing statement of the account (see [closing an account](#closing-an-account)). The client checks that signature with `signPub`, together with the key bundle, and refuses an account whose mark does not verify. A closed account stays in the directory, because the events it signed are still verified with its key. The mark tells a client to stop offering the account as the target of a hand-over or as a member of a group, both of which the server refuses.

A group is created and changed by sending its whole roster, signed by the leader:

```json
{ "roster": { "groupId": "...", "salt": "...", "version": 2, "leader": "...", "name": "QA team",
              "members": [ ["<account id>", "leader"], ["<account id>", "member"] ] },
  "sig": "..." }
```

The server checks that `groupId` is derived from `leader` and `salt`, that the account of the session is that leader (otherwise 403 `not_leader`), that the signature is valid for the leader's key, that every member is a registered account (otherwise 422 `unknown_member`) and none of them is closed (otherwise 422 `closed_member`), and that `version` is 1 for a new group (otherwise 422 `invalid_input`) or one more than the stored version for a group that exists (otherwise 409 `stale_version`). A roster sent to the address of another group is refused with 422 `invalid_input`. The server stores the roster and its signature as they came and serves exactly those. It cannot change a roster itself, because it cannot sign one. Every client makes the same checks on a roster it receives.

`GET /v1/groups` answers with `{"groups": [...], "accounts": [...]}`: every group as its signed roster, in the order of creation, and the key bundle of every account these rosters name. A client needs the bundle of the leader to check a roster and the bundles of the members to wrap a task key for them. The list of groups is open to every account, like the directory of accounts.

### Closing an account

The private keys of an account exist on one device. Before a device deletes them, it closes the account with a statement signed with the signing key of the account:

```json
POST /v1/accounts/close
{ "account": "<account id>", "closedAt": 1796400000000, "sig": "..." }

200
{ "id": "...", "username": "ioana", "...": "...", "closed": { "at": 1796400000000, "sig": "..." } }
```

`sig` is the account's signature over `["cq1.close", account, closedAt]`, and `closedAt` is the time on the device. The server checks that the request has a session, that `account` is the account of that session (otherwise 403 `not_owner`), and that the signature is valid for the signing key it stores for that account (otherwise 422 `invalid_signature`). It does not compare `closedAt` with its own clock. It then stores the statement, deletes every session of the account, and answers with the account as the directory now shows it. The real-time connections of the account are closed with code 4401 at the next ping, like those of any session that ended.

A closing cannot be undone: no route removes a statement. The account stays on the server with its public keys and its user name, because the events it signed are still verified with those keys. After a closing the server answers these requests as follows:

| Request | Answer |
|---------|--------|
| `POST /v1/auth/login` for the account | 403 `account_closed`, after the signature and the password were both verified. A login that fails either of them gets 401 `bad_credentials`, as for any account |
| `POST /v1/auth/register` with its user name | 409 `username_taken` |
| `POST /v1/tasks` and `POST /v1/tasks/{id}/events` with the account among the recipients of the event | 422 `recipient_closed`, and nothing is stored |
| `POST /v1/groups` and `PUT /v1/groups/{id}/roster` with the account among the members | 422 `closed_member` |

A roster that was stored before the account closed stays as it is. A hand-over to that group names as recipients every member who does not take part in the task yet. When the closed account is one of them, the hand-over is refused with `recipient_closed`, until the leader signs a version of the roster without it.

The server does not check whether the account still holds tasks. Who holds a task is inside the encrypted events, so this rule is kept by the client, like the other rules of a task (see [Security model](Security-model#closing-an-account)).

A device that is not logged in to an account asks for its state before it deletes the keys:

```json
GET /v1/accounts/{id}/state

200
{ "state": "open" }
```

`state` is `open` or `closed`. For a closed account the answer also carries the statement, as `"closed": { "at": ..., "sig": "..." }`, and the device checks it with the signing key it holds before it deletes anything: the word of the server alone must not make a device give up the keys of an open account. The answer is 404 `not_found` when the server holds no account with this id, for instance after its database was emptied: the keys can then be deleted, because there is nothing to close. The route needs no session, because the device has none for that account, and it tells nothing that the directory does not give to every registered account. The same route answers a device that sent a closing and received no answer, when the session it would ask in may be gone.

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

The server reads nothing after the first message and refuses a message longer than 1 KB. It sends a ping every 25 seconds and drops a connection that does not answer. At the same moment it closes, with code 4401, a connection whose session has ended through logout or expiry. A client that loses the connection reconnects after 1 second, then waits twice as long after each failure, up to 15 seconds. This includes code 4408, which a phone can meet when it is busy verifying signatures at the moment the socket opens. After code 4401 the client does not reconnect, because the session is over: it ends the session on the device and shows the login screen, which says once that the session has ended and the user has to log in again.

The same code opens the WebSocket on the phone and in the browser. A browser cannot add headers to a WebSocket request, which is why the token travels in the first message and not in a header or in the address.

The server decides from the `Origin` header whether it serves a request at all, the one that opens the channel included. An origin is the scheme, host and port that a page was loaded from. A browser sends it with the request that opens a WebSocket and with every request that changes something, and a page of any site can make such requests: CORS, the rule by which a browser asks a server whether a page of another origin may read its answers, keeps the page from reading the answer and does not keep the browser from sending the request. The server serves a request in three cases: the request has no `Origin`, as from a client that is not a browser; the `Origin` is the server's own, which is the scheme the server speaks followed by the `Host` header of the same request, and is what React Native on Android sends; or the `Origin` is in the list of the browser client, the setting `CQ_WEB_ORIGINS` in [Running locally](Running-locally#start-the-server), which is also the list that the CORS answers follow. Any other request is answered with 403 `origin_not_allowed` before it is counted against a limit or written to the audit log, and the server writes the refused origin to its own log. This keeps a page of another site, open in a user's browser, from holding channels on the server and from using up the request limit of that user's address, which would lock the user out of login. It proves nothing about a caller that is not a browser, which can send any `Origin` or none: what opens the channel for an account is the token in the first message.

## Limits

The server enforces:

| Limit | Value |
|-------|-------|
| `register`, `challenge` and `login` | 60 requests a minute for one address, the three routes counted together. The limit keeps one address from making the server compute scrypt without end: a registration, and a login that carries a valid signature, each cost one computation. It is not what holds back password guessing, because a login is refused before any password is tried unless it carries a signature made with the key of the device. The number leaves room for the accounts of a demo, which register and log in from behind one address |
| Other routes | 300 requests a minute, counted for one account when the request carries the token of an open session, whichever of its sessions that is, and for one address otherwise. `/health` is not limited |
| Request body | 64 KB. For the two routes that take an event, 192 KB: an event that gives its task to 50 accounts carries 50 wrapped keys of about 1.6 KB each |
| Events in one task | 64 |

A request over one of the first two limits is answered with 429 `rate_limited`, in the shape of every refusal, before its body is read. The answer carries a `Retry-After` header with the number of seconds until the minute of that caller ends, and the audit log records the refusal for the routes it records, once a minute for one caller and one route, so that a flood of refused requests cannot fill the log. A minute starts with the first request of a caller. Every answer of a limited route also says where its caller stands, in the headers `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. The counts are kept in the memory of the server, so a restart clears them, and a count for each address does not hold back a sender with many addresses.

The client enforces the limits on what the server cannot read: a title of at most 200 characters and a description of at most 10,000.
