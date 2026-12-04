# Requirements

The organizers handed out the brief for the Software Development section when the event started, on 4 December 2026. The brief is in Romanian; this page restates it in English. Other pages cite the scored criteria as C1 to C12, the bonus items as B1 to B3 and the tasks added during the event as A1 onward.

## What the brief asks for

Companies now give work to AI agents as well as to employees, and a manager has to define the requirements for both. The brief asks for one application that helps a company hand out tasks to people and agents and keep track of them. The application has two parts:

- a mobile application for Android or iOS
- a web backend

The application carries company secrets, so it has to keep its data confidential, intact and available.

## Scored criteria

| ID | Criterion | Points |
|----|-----------|-------:|
| C1 | A server component (minimal API) and a mobile client for Android or iOS with an intuitive UI | 5 |
| C2 | Endpoints for registration, authentication and task management | 4 |
| C3 | Efficient communication between client and server over suitable, secured protocols | 5 |
| C4 | Users can register and authenticate in the application | 5 |
| C5 | Mechanisms that secure the data the application sends and stores: confidentiality, integrity, authenticity and availability | 6 |
| C6 | Users can create groups of users and create tasks with a title, a description and a deadline | 5 |
| C7 | A task can be assigned to another user or to a group. A task can be delegated at most 3 times, and a user cannot be delegated a task they have already received | 5 |
| C8 | The UI shows the flow of a task: X assigns it to Y, who assigns it to Z and to T. The task can be a card, with its assignment chain drawn above it in an intuitive, graphical form | 10 |
| C9 | The participants in a task are informed when it is completed | 10 |
| C10 | Activity in the application is logged for audit, both on the device and on the server | 5 |
| C11 | The information attached to tasks is end-to-end encrypted, with at least 128 bits of security | 20 |
| C12 | Final presentation and version control of the source code | 20 |
| | Total | 100 |

## Bonus items

When two entries have the same score, the organizers compare them on the bonus items below, on how relevant the solution is and on how original its ideas are.

- B1: a hierarchy inside a group.
- B2: when a task is assigned to a group, the group leader can split it into smaller tasks and assign each one to a member. When all the smaller tasks are completed, the main task is completed automatically.
- B3: the application runs on both Android and iOS.

## Tasks added during the event

The brief lets the organizers add tasks while the event runs, each with its own points. This section lists the ones received so far.

- A1: encryption of the database at rest. Everything the application has stored stays encrypted on disk, so that a copy of the database taken while the application is not running cannot be read. This earns bonus points on top of the criteria above, apart from the end-to-end encryption in C11. The number of points is not known yet.

## Rules of the event

- Participants build the software on their own laptops. The brief does not prescribe a language, framework or tool.
- The time limit is 12 hours from the start of the event.
- The deliverable is one GitHub repository that holds all the software components of the application.
- The work is shown in a PowerPoint presentation about the software components and a demo of every implemented feature. The presentation has to fit in 10 to 15 minutes.
- The brief recommends keeping the use of AI tools to a minimum, in an assistive role (AI-assisted) and not as the implementer of the whole solution (AI-executed). It says that not respecting this can lead to some implementations being invalidated.
- The organizers can hand out new tasks during the event. Those are scored separately, and the ones received so far are listed above.
