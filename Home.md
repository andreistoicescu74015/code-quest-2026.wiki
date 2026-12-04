# code-quest-2026

This wiki explains the application built for Code Quest 2026: what it does, how its parts fit together and how to run it. It is written for the organizers and mentors who review the project.

The brief asks for an application that lets a company hand out tasks to people and AI agents and keep track of them: a mobile client, a web backend and end-to-end encryption of task data.

| Page | What it answers |
|------|-----------------|
| [Requirements](Requirements) | What does the brief ask for, and how is each item scored? |
| [Product requirements](Product-requirements) | What does the application do, by which rules, and how does it meet each criterion? |
| [Architecture](Architecture) | Which parts does it have, what are they built with, and why? |
| [Security model](Security-model) | How is a task encrypted and signed, at what strength, and what are the limits? |
| [Data model](Data-model) | What does the server store, what does a device store, and what is in an event? |
| [API](API) | Which routes does the server offer, and how does a client synchronize? |
| [Roadmap](Roadmap) | In which order is it built, and what is built so far? |
| [Running locally](Running-locally) | How is it installed, started and checked on a device? |

The design pages describe the application as specified. [Roadmap](Roadmap) marks which slices are implemented, and a page is corrected in the same step as the code it describes. [CONTRIBUTING.md](https://github.com/andreistoicescu74015/code-quest-2026/blob/main/CONTRIBUTING.md) in the repository says how commits are written, for the code and for this wiki.
