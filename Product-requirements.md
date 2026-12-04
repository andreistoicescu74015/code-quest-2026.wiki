# Product requirements

This page answers one question: what does the application do, by which rules, and how does it meet each scored criterion in [Requirements](Requirements)? [Architecture](Architecture) says how it is built, and [Roadmap](Roadmap) says how each piece was checked.

## Problem

The brief describes a company where managers hand out work to employees and to AI agents, and where the work itself is a company secret. For such a company the application has to answer two questions:

- Who has this task now, and through whom did it get there?
- Who, apart from the people working on the task, can read it?

The application answers the first question with an assignment chain that every participant sees on the task. It answers the second with end-to-end encryption: a task can be read on the devices of its participants and nowhere else. The server stores it and forwards it without being able to read it.

The two answers are one mechanism. Handing a task over is what gives the next account the key to read it, so the accounts drawn in the chain are the accounts that were given the key.

This entry covers the people of the company. An AI agent that carries out a task was announced as a bonus and was not built ([what is left out](#what-is-left-out)).

## Users

| User | What they do in the application |
|------|---------------------------------|
| Manager | Creates a task, assigns it to a person or a group, follows its chain and learns when it is completed |
| Employee | Receives a task, works on it or delegates it, and marks it completed |
| Group leader | Creates a group and decides who its members are |
| Server operator | Runs the server and reads its audit log. The operator cannot read tasks |

Manager, employee and group leader are things an account does in a given task or group, not kinds of account. The same person can create one task and receive another.

## Terms

| Term | Meaning |
|------|---------|
| Account | A user of the application, with a user name, a display name and two pairs of keys: one to sign, one to receive the keys of tasks |
| Group | A named set of accounts with one leader |
| Task | A title, a description and a deadline, together with everything that happened to it |
| Hand-over | The act of giving a task to an account or to a group |
| Assignment | The first hand-over of a task, made by its creator |
| Delegation | Any later hand-over of the same task |
| Participant | The creator of a task and every account that received it |
| Chain | The tree of hand-overs of a task, with the creator at the root |
| Event | One signed and encrypted record in the history of a task: its creation, a hand-over or its completion |

## Rules of a task

The brief fixes some of these rules and the mentors clarified others. The rest are choices of this entry, marked as such.

1. A task is created with a title, a description and a deadline. Its creator is its first participant.
2. The creator assigns the task once, to one account or to one group. The assignment does not count as a delegation (mentors).
3. After the assignment, any participant can delegate the task to an account or to a group. A delegation has one target and counts as one, whether the target is an account or a group (choice). The reason is that the person who delegates takes one decision, with one target, and the chain shows it as one step.
4. A task has at most 3 delegations in total, counted across all the branches of its chain (brief and mentors).
5. The target of a hand-over cannot be an account that already participates in the task (brief). When the target is a group, the members who already participate are left out. If no member is left, the hand-over is refused (choice).
6. Any participant can mark the task completed. A task is completed once, and a completed task cannot be handed over (choice).
7. When a task is completed, every participant is informed (brief).
8. The title, the description and the deadline do not change after the task is created (choice).

In the example from the brief, X creates a task and assigns it to Y, which uses no delegation. Y delegates it to Z and then to T, which uses 2 of the 3. One delegation is left, for any of the four participants. Y cannot delegate the task to X, Z or T, because they already participate.

```mermaid
stateDiagram-v2
    [*] --> Created: creator creates the task
    Created --> Assigned: creator assigns it (not counted)
    Assigned --> Assigned: a participant delegates it (at most 3 times)
    Created --> Completed: creator completes it
    Assigned --> Completed: a participant completes it
    Completed --> [*]
```

## Rules of a group

The brief asks for groups and leaves their behaviour open. These are choices of this entry.

1. Any account can create a group and becomes its leader.
2. Only the leader adds and removes members.
3. Every account sees the groups and their members and can hand a task over to any group. The server holds one company.
4. A task handed over to a group goes to every member the group has at that moment. Each of them becomes a participant. An account that joins the group later does not receive the task, and an account that is removed from the group later keeps the tasks it received: it is a participant of each, holds their keys, and stays in their chains. The chain shows which version of the member list a hand-over used. An honest client uses the newest version it has verified. Clients accept any version that the leader signed, so a modified client can use an older one ([Security model](Security-model#limits)).
5. A member has one of two roles, leader or member.

## What the application does

| ID | Requirement | Criterion |
|----|-------------|-----------|
| F1 | A user registers an account with a user name, a display name and a password | C2, C4 |
| F2 | A user logs in and logs out. Several accounts can use the same device in turn | C2, C4 |
| F3 | The keys of an account are generated on the device at registration, and the private keys never leave it | C11 |
| F4 | A user finds other accounts by name | C7 |
| F5 | A user creates a task with a title, a description and a deadline | C6 |
| F6 | A user sees the list of tasks they participate in, each with its state and its deadline, and opens a task to read it | C1 |
| F7 | The creator assigns a task to an account | C7 |
| F8 | A participant delegates a task. The application applies rules 3 to 5 and, when it refuses, says which rule stopped the delegation | C7 |
| F9 | A user creates a group and, as its leader, adds and removes members | C6 |
| F10 | A task is handed over to a group | C7 |
| F11 | The task card shows the chain as a graphic above it: a node for each account or group, a line for each hand-over, who gave the task to whom and when, who holds the task now, and how many of the 3 delegations are used | C8 |
| F12 | A participant marks a task completed | C9 |
| F13 | Every participant is informed of the completion: an entry in the inbox of the application in every case, including for a participant who was offline, and a banner and a system notification while the application is open | C9 |
| F14 | An account is informed when it receives a task | C9 |
| F15 | The device keeps a log of what its user did and of every check that failed, and the user can read it in the application | C10 |
| F16 | The server keeps an audit log of every registration, login, logout and closing, and of every request that creates or changes a task or a group. A change to an old entry can be detected | C10 |
| F17 | The application shows the fingerprint of an account's keys, refuses an account whose keys do not match its id, and warns when the server shows another account under a user name the device already knows | C5, C11 |
| F20 | The database of the server is encrypted at rest | A1 |
| F26 | The key of a task is wrapped with a hybrid of X25519 and ML-KEM-768, so that tasks stored today stay confidential against someone who copies them now and has a quantum computer later | A3 |
| F27 | A user closes an account for good, with a statement that the device signs before it deletes the keys. An account that still holds a task is not closed | C5 |

The numbers that are missing from this list belong to requirements that were planned and not built. They are under [what is left out](#what-is-left-out).

| ID | Other requirement | Criterion |
|----|-------------------|-----------|
| N1 | Everything attached to a task is encrypted on the device before it is sent, with at least 128 bits of security. Only the participants hold the key | C11 |
| N2 | The server stores and forwards. It cannot read a task and it does not decide the rules of a task: the clients check them | C11 |
| N3 | Every event of a task is signed by its author. A client shows only what it has verified and reports what it rejected | C5 |
| N4 | Started with a certificate, the server speaks TLS 1.3 and nothing below it | C3, C5 |
| N5 | A change made on one client reaches the other connected clients without a manual refresh | C3 |
| N6 | The same code runs in Expo Go on an Android phone and in a desktop browser | C1 |
| N7 | Every text of the interface comes from one table of strings, written in English | C1 |
| N8 | Every implemented feature can be shown with one phone and one laptop | C12 |

## How each criterion is met

| Criterion | Met by | Shown in the demo by |
|-----------|--------|----------------------|
| C1 | The server and the mobile client, F6, N6, N7 | The application on the phone and the list of routes of the server |
| C2 | F1, F2, F5, F7 to F10, F12 | The API documentation page and the calls made by the application |
| C3 | N4, N5 | The address the client uses, and a change that appears on a second client by itself |
| C4 | F1, F2 | Registering two accounts and switching between them |
| C5 | Confidentiality: N1, N4. Integrity and authenticity: N3, F16, F17, F27. Availability: what is stored survives a restart of the server, a client that was offline catches up when it synchronizes, an event sent twice is stored once, and a flood of requests is refused | A modified event that the client rejects, replaced keys that the client reports, and a server restart in the middle of the demo |
| C6 | F5, F9 | Creating a group and a task |
| C7 | F7, F8, F10 | Three delegations, then a fourth that is refused, and a delegation to a participant that is refused |
| C8 | F11 | The chain above the card after the hand-overs from the brief's example |
| C9 | F12, F13, F14 | Completing a task on one client and the notice on the others |
| C10 | F15, F16 | The log screen on the phone, the audit log of the server and its integrity check |
| C11 | N1, N2, F3 | The rows of the database, and the body of a request as the network panel of the browser shows it, both unreadable, next to the same task read on a participant's device |
| C12 | The commits of each slice, this wiki, and the presentation | The history of the repository and the slides |

## What is left out

Each item says how it would be added.

- An AI agent that carries out a task (bonus A2, planned as F23). The format has a place for it: an account has a kind, person or agent, and an agent would use the same API and the same rules as any client.
- A hierarchy of roles in a group, and tasks split into smaller tasks for the members (bonuses B1 and B2, planned as F21 and F22). A split and the completion of each smaller task would be more kinds of event in the same task.
- The application on iOS (bonus B3, planned as F24). It was not tried, because only an Android phone was at hand.
- Confirming fingerprints by scanning a QR code (planned as F18). Two users compare them by reading them out.
- Showing the last synchronized tasks when the server cannot be reached (planned as F19). A device keeps no task between starts.
- A choice of language (planned as F25). The interface is in English only.
- Notifications while the application is closed. They need a push service and a native build of the application, which Expo Go does not allow. The application would register a push token and the server would send a push without content.
- Changing a task after creation. It would be one more kind of event, signed by the creator.
- Removing a participant from a task. The task key would be replaced and shared again with the remaining participants.
- Using an account on a second device, or after its device is lost. The private keys exist only on the device where the account was registered, and the server cannot restore them. A recovery code shown at registration would let the user move the keys to another device.
- Several companies on one server, and an administration console.
- Files attached to a task.
