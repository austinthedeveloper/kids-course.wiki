# Kids Course Builder

An adult-directed planner for at-home movement courses. A parent draws the room they actually have, lists the gear they actually own, picks an age band and a goal, and gets a course that fits, with station-by-station setup and play instructions. Courses can be edited, saved, replayed and printed.

> **Status: early implementation (M0).** The app shell, core geometry and validators, and a room-drawing prototype exist and run locally. Rooms can't be saved and courses can't be generated yet. Nothing is deployed; hosting arrives in M5.

> **Not a safety certification.** The app produces plans that *pass the app's layout checks*. An adult must inspect the room, the equipment and the child's readiness, and supervise play throughout. See [Safety](Safety).

## Start here

| If you want to… | Read |
| --- | --- |
| Understand what is being built and for whom | [Product overview](Product-Overview) |
| See how a parent uses it, screen by screen | [User flows](User-Flows) |
| Know the rules the app will never break | [Safety](Safety) |
| Understand the technical shape | [Architecture](Architecture), [Domain model](Domain-Model), [Course generator](Course-Generator) |
| Know how it is tested | [Testing](Testing) |
| Know where it runs and how it ships | [Hosting and deployment](Hosting-and-Deployment) |
| See the order of work | [Roadmap and milestones](Roadmap-and-Milestones) |
| Find a story or pick up work | [Backlog and workflow](Backlog-and-Workflow), [Getting started](Getting-Started) |
| See what still needs deciding | [Open questions](Open-Questions) |
| Understand why things are the way they are | [Decisions](Decisions), [FAQ](FAQ) |
| Look up a term | [Glossary](Glossary) |

## The idea in six steps

1. **Create a space:** unlimited/open, a rectangle, or a traced polygon; mark furniture and blocked areas.
2. **Add gear:** equipment, quantities, measured dimensions and limits.
3. **Set preferences:** age band, goal, challenge level, duration.
4. **Generate:** compatible activity stations are placed and connected without blocked routes.
5. **Review and customize:** move, rotate and lock stations; every change is re-validated.
6. **Save and replay:** reuse rooms, gear and courses.

## Guiding principles

- **Safety before density.** An unsafe layout is rejected, even if that means fewer stations or none.
- **Parents remain in control.** Dimensions, clearance, editing and explicit approval are theirs.
- **Useful without AI.** Results are repeatable and explainable.
- **Fast to reuse.** Save a room once; generate many courses.
- **Approachable.** Plain instructions, clear numbering, accessible controls.

## Where things live

| Place | Role |
| --- | --- |
| [Repository docs](https://github.com/austinthedeveloper/kids-course/tree/main/docs) | **Source of truth** for product, safety, architecture and planning |
| [Issues](https://github.com/austinthedeveloper/kids-course/issues) and [milestones](https://github.com/austinthedeveloper/kids-course/milestones) | Live status of every story |
| [Project board](https://github.com/users/austinthedeveloper/projects/6) | Status, priority and size at a glance |
| This wiki | Reader-friendly overview that links back to the above |

If this wiki and the repository docs disagree, the repository docs win; please fix the wiki.
