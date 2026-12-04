# code-quest-2026

This wiki explains the application built for Code Quest 2026: what it does, how its parts fit together, how it protects a task and how to run it. It is written for the organizers and mentors who review the project.

The brief asks for an application that lets a company hand out tasks to people and AI agents and keep track of them: a mobile client, a web backend and end-to-end encryption of task data.

Each page answers one question:

| Page | The question it answers |
|------|-------------------------|
| [Requirements](Requirements) | What does the brief ask for, and how is each item scored? |
| [Product requirements](Product-requirements) | What does the application do, by which rules, and how does it meet each criterion? |
| [Architecture](Architecture) | Which parts does it have, what is each built with, how does a change travel between them, and why these technologies? |
| [Security model](Security-model) | How is a task kept confidential, intact and attributable to its authors, how strong is that, how was it tested, and where does it stop? |
| [Data model](Data-model) | What does the server store, what does a device store, and what is in an event? |
| [API](API) | Which routes does the server offer, what does each refuse, and how does a client stay synchronized? |
| [Roadmap](Roadmap) | What was built, in which order, how was each piece checked, and what was left out? |
| [Running locally](Running-locally) | How is it installed, started and checked on a device, and how are the attacks of the demo repeated? |

Every page describes the application as it was built. What was planned and not built is listed in [Roadmap](Roadmap#slices) and in [Product requirements](Product-requirements#what-is-left-out). [CONTRIBUTING.md](https://github.com/andreistoicescu74015/code-quest-2026/blob/main/CONTRIBUTING.md) in the repository says how commits are written, for the code and for this wiki.
