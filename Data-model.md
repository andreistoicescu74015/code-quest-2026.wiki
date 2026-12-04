# Data model

This page answers one question: what does the server store, what does a device store, and what is inside the events that make up a task? [Security model](Security-model) explains the cryptography behind the fields named here, and [API](API) shows how the data travels.

The data falls into two classes. Directory data is what the server has to read in order to work: accounts, public keys, groups, and which accounts were given which task. Task data is what the server only stores and forwards: the bodies of the events of a task, encrypted on the device of their author.

## What the server stores

```mermaid
erDiagram
    ACCOUNT ||--o| ACCOUNT_CLOSING : "is closed by"
    ACCOUNT ||--o{ SESSION : "logs in"
    ACCOUNT ||--o{ GROUP_MEMBER : "belongs to"
    GROUP ||--|{ GROUP_MEMBER : "has"
    ACCOUNT ||--o{ TASK : "creates"
    TASK ||--|{ TASK_EVENT : "has"
    TASK ||--|{ TASK_GRANT : "is readable by"
    ACCOUNT ||--o{ TASK_GRANT : "holds"
    ACCOUNT ||--o{ TASK_EVENT : "signs"
    ACCOUNT ||--o{ AUDIT_ENTRY : "acts in"
```

Byte values are stored as blobs. Times are integers, in milliseconds since 1 January 1970 UTC. One more table, `meta`, holds the version of the database format, which the server checks when it starts. The attack script of the demo also keeps there the values it needs to undo each attack.

### account

| Column | Type | Meaning |
|--------|------|---------|
| id | text, primary key | The first 16 bytes of the SHA-256 hash of `sign_pub`, in base64url. The id of an account is the fingerprint of its signing key |
| username | text, unique | The name used to log in and to find the account: 3 to 32 characters from `a-z`, `0-9`, `.`, `_` and `-` |
| display_name | text | The name shown in the interface |
| kind | text | `person` or `agent` |
| sign_pub | bytes (32) | Ed25519 public key. It verifies the account's signatures |
| box_pub | bytes (1216) | Public key of the hybrid KEM: 1184 bytes of ML-KEM-768, then 32 of X25519. Task keys are wrapped for it |
| keys_created_at | integer | The time written in the signed key bundle |
| keys_sig | bytes (64) | Signature of the key bundle, which covers the user name, the display name, the kind, both public keys and `keys_created_at` |
| auth_salt, auth_hash | bytes | A salted scrypt hash of the authentication key that the client derives from the password. The password itself never reaches the server |
| created_at | integer | |

The server holds no private key of an account, in any form. No route changes an account after registration.

### account_closing

| Column | Type | Meaning |
|--------|------|---------|
| account_id | text, primary key | The account that was closed. It refers to `account.id` |
| closed_at | integer | The time written in the closing statement, by the clock of the device that signed it |
| sig | bytes (64) | The account's signature of the closing statement, which covers the account id and that time |

A row exists only for a closed account, and no route removes one. Closing leaves the row in `account` as it is, with its public keys and its user name: the events that the account signed are still verified with those keys, and the name stays taken. The server hands out `closed_at` and `sig` with the account, so that a client can check that the account itself signed the closing. [Security model](Security-model#closing-an-account) gives the reasons.

### session

| Column | Type | Meaning |
|--------|------|---------|
| token_hash | bytes (32), primary key | SHA-256 of the session token. The token itself is not stored |
| account_id | text | |
| created_at, expires_at | integer | |

### group and group_member

| Column | Type | Meaning |
|--------|------|---------|
| group.id | text, primary key | The first 16 bytes of the SHA-256 hash of the leader's id and a random salt, in base64url. Only the leader can sign a roster for this id |
| group.leader_id | text | The account that signs the roster. It does not change |
| group.version | integer | The version of the current roster. It grows by one with every change |
| group.roster | text (JSON) | The signed roster: the salt, the name of the group and its members with their roles |
| group.roster_sig | bytes (64) | The leader's signature of the roster |
| group_member.group_id, account_id | text, primary key together | One row per member, copied from the roster when it is stored. No route reads these rows: the list of groups serves every roster to every account |
| group_member.role | text | `leader` or `member` |

### task, task_event and task_grant

| Column | Type | Meaning |
|--------|------|---------|
| task.id | text, primary key | 16 random bytes in base64url, chosen by the creator's device |
| task.creator_id | text | |
| task.created_at | integer | The time the server stored the first event |
| task.head_seq | integer | The sequence number of the last event |
| task.head_hash | bytes (32) | The hash of the last event. A new event is accepted only if it names this hash as its predecessor |
| task_event.change_id | integer, primary key | A counter over all events of all tasks. Clients use it as their synchronization cursor |
| task_event.task_id, seq | text, integer, unique together | The position of the event in its task, starting at 0 |
| task_event.prev | bytes (32) | The hash of the previous event of the task, or 32 zero bytes for the first |
| task_event.hash | bytes (32) | The hash of this event |
| task_event.author_id | text | The account that signed the event |
| task_event.created_at | integer | The time written and signed by the author |
| task_event.received_at | integer | The time the server stored the event |
| task_event.recipients | text (JSON) | The ids of the accounts that this event gives the task to, as signed by the author |
| task_event.nonce | bytes (12) | The nonce of the encryption |
| task_event.ciphertext | bytes | The encrypted body of the event. The server cannot read it |
| task_event.sig | bytes (64) | The author's signature |
| task_grant.task_id, account_id | text, primary key together | One row per account that was given the task |
| task_grant.wrap | bytes (1168) | The key of the task, wrapped with HPKE for this account's `box_pub`: 1120 bytes that only the account can turn into the shared secret, then the sealed key of 48 bytes |
| task_grant.change_id | integer | The event that brought the grant. Its author is the account that gave the task |

### audit_entry

| Column | Type | Meaning |
|--------|------|---------|
| id | integer, primary key | |
| at | integer | |
| account_id | text or null | Null when the request was not authenticated |
| action | text | For example `auth.login`, `task.append`, `group.update` |
| target | text or null | The id of the task, group or account concerned |
| outcome | text | `ok`, or the error code of the refusal |
| ip | text | The address the request came from |
| prev_mac, mac | bytes (32) | Each entry carries a keyed hash of its own fields and of the previous entry's `mac`, so an entry that was changed, or removed from anywhere but the end, breaks the chain. Entries removed from the end are found by comparing the log with the count and the last hash that an earlier verification printed |

## Events

A task is the ordered list of its events. An event travels and is stored as an envelope that the server can read, around a body that it cannot.

### Envelope

| Field | Meaning |
|-------|---------|
| taskId | The task |
| seq | 0 for the creation, then 1, 2 and so on |
| prev | The hash of the previous event |
| author | The id of the account that wrote the event |
| createdAt | The author's clock |
| recipients | The ids of the accounts that the event gives the task to, sorted. The creator alone for the creation, the receiving accounts for a hand-over, empty for a completion |
| nonce, ciphertext | The body, encrypted with the key of the task |
| sig | The author's signature over all the fields above |

### Body

The body is a JSON object, padded with spaces to a multiple of 256 bytes and then encrypted. Its `type` field is one of:

| Type | Fields | Written by |
|------|--------|------------|
| `create` | `title`, `description`, `deadline` | The creator, as event 0 |
| `handover` | `target`: either an account id, or a group id together with the signed roster the author used | A participant |
| `complete` | `note`: an optional text | A participant |

## The state of a task

No one stores the state of a task. Every client computes it by reading the events in order. Each event passes two sets of checks.

The first set is about integrity. If an event fails one of them, the history is damaged or forged from that point: the client shows the state before that event, marks the task as damaged, and reads nothing after it.

| Integrity check |
|-----------------|
| The event names this task and the position at which it is read |
| The signature is valid for the key of `author`, and the id of `author` is the fingerprint of that key |
| `prev` is the hash of the event before it |
| The body decrypts with the key of the task and has the fields of its type |
| For a hand-over to a group, the device holds the verified key of the leader that the roster names, so that it can judge the roster |
| The event extends the history that this device verified before, or repeats it. An event sent again for a position already read is skipped, and a different event at the last verified position is a conflict: the state is kept as it was verified |

The second set is the rules of the task. An event that breaks a rule is left out of the state, shown as rejected in the history of the task and written to the local log. The events after it are still read.

| Rule | Applies to |
|------|-----------|
| `seq` is 0 and the only recipient is the author | `create` |
| The author is a participant and the task is not completed | `handover`, `complete` |
| There is at least one recipient, and no recipient is already a participant | `handover` |
| When the target is an account, it is the only recipient | `handover` |
| When the target is a group, the roster in the body is signed by the leader that the group id belongs to, and the recipients are exactly the members in that roster who do not participate yet | `handover` |
| The first valid hand-over is the assignment. Every other hand-over is a delegation, and it is valid only while fewer than 3 valid delegations came before it | `handover` |
| There are no recipients | `complete` |

Before the first valid hand-over the creator is the only participant, so the assignment is always written by the creator.

The result is the state shown in the interface:

| Part of the state | Computed from |
|-------------------|---------------|
| Title, description, deadline | The `create` event |
| Participants | The creator and the recipients of every valid hand-over |
| Chain | One edge from the author of each valid hand-over to its target. A rejected hand-over is drawn too, marked as rejected, because its recipients received the key |
| Holders | The participants who received the task and did not hand it over. The creator, while the task is not assigned |
| Delegations used | The number of valid hand-overs, without the assignment |
| Status | `created`, `assigned` after the first valid hand-over, `completed` after a valid `complete` |
| Head | The position and the hash of the last verified event |

A client lists a task when its own account is a participant in the computed state. A task whose first event cannot be verified or decrypted on the device has no state: it is listed as damaged, with no content.

## What a client stores

What a client stores belongs to one account: the name of each such entry carries the id of the account. Two more entries are shared by the accounts of a device. One lists the accounts registered on it, with their user names, so that the login screen knows which accounts it holds keys for. The other is the open session, one on a phone and one in each tab of a browser. Two accounts that use the same phone in turn, or two tabs of the same browser, never share a cursor, a cache or an inbox.

| Data | On the phone | In the browser |
|------|--------------|----------------|
| Private keys | The secure storage of the device | The storage of the browser profile |
| Session token | The secure storage of the device | The storage of the tab, so that each tab can hold a different account |
| Own account | The key bundle of the account, checked against the private keys at each start | Same |
| Known user names | For each user name that a search or the screen of an account showed, the account id seen first under it | Same |
| Known groups | For each group, the highest roster version that the device has verified | Same |
| Tasks | Nothing between starts. While the application runs, the events, the unwrapped keys, the state of each task and the synchronization cursor are in memory, and at each start the history is read from the server again | Same |
| Inbox | One entry for each task received and each completion: the task id, the position of the event, its kind, who wrote it, when, and a read mark. The title is decrypted when the entry is shown. Next to the entries, the position of the last event that was looked at for notices, so that an event raises its notice once. The newest 100 entries are kept | Same |
| Local log | One entry for each action of the user and each failed check: the time, the kind, the ids of the task and the account concerned, and a position and a reason code where they apply. It holds no title and no name: the screen looks them up when it draws an entry. A failed check that the log already holds is not added a second time; instead its one entry counts how often that check has failed, records when it failed last, and moves to the front as the newest. At most 20 entries for accounts whose key bundle failed verification are kept, the newest, so that a server sending many such accounts cannot push an earlier trace out of the log. The newest 200 entries overall are kept | Same |

Task content is kept in memory only, encrypted or decrypted. The inbox and the log keep their most recent entries and drop the oldest, because the storage of a phone application is limited to a few megabytes.
