# Getting started

For people and coding agents picking up work. The binding instructions for agents are in [`AGENTS.md`](https://github.com/austinthedeveloper/kids-course/blob/main/AGENTS.md).

## Current state

The repository holds documentation only. There is no application scaffold yet, so there are no install or run commands. The first story, [US-001 (#10)](https://github.com/austinthedeveloper/kids-course/issues/10), creates the workspace and fills in the README's local-development section.

## Read first, in this order

1. [`docs/product/SAFETY.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/SAFETY.md)
2. [`docs/product/REQUIREMENTS.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/REQUIREMENTS.md)
3. [`docs/architecture/DATA_MODEL.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/DATA_MODEL.md)
4. [`docs/architecture/GENERATOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/GENERATOR.md)
5. [`docs/planning/MILESTONES.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/MILESTONES.md)

## First sprint

1. Workspace scaffold ([US-001 (#10)](https://github.com/austinthedeveloper/kids-course/issues/10)), then tests and CI ([EN-001 (#11)](https://github.com/austinthedeveloper/kids-course/issues/11)) and unit test conventions ([EN-036 (#93)](https://github.com/austinthedeveloper/kids-course/issues/93)).
2. Domain types and validators ([EN-003 (#13)](https://github.com/austinthedeveloper/kids-course/issues/13), [EN-004 (#14)](https://github.com/austinthedeveloper/kids-course/issues/14)).
3. Fixture rooms, including the L-shape with a fixed couch ([EN-005 (#15)](https://github.com/austinthedeveloper/kids-course/issues/15)).
4. Canvas prototype on touch devices ([SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)).
5. Persistence decision and ADR status ([EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)).
6. Azure hosting and automatic deployment of `main` ([EN-033 (#90)](https://github.com/austinthedeveloper/kids-course/issues/90), [EN-034 (#91)](https://github.com/austinthedeveloper/kids-course/issues/91)), once [Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89) is answered.

Answering [Q-01 (#20)](https://github.com/austinthedeveloper/kids-course/issues/20), [Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21), [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22), [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23) and [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24) during this sprint unblocks M1.

## Working rules

- Work in milestone order; tick a checklist item only after its tests and demo criteria pass.
- Keep generation and geometric validation as pure, testable TypeScript functions.
- Centimetres internally; convert only at UI boundaries.
- Never infer an unknown dimension or clearance. Reject it or ask.
- Every course mutation triggers independent validation.
- Prefer reviewed template IDs to freeform generated instructions.
- No AI or cloud dependency without an accepted ADR. Static hosting on Azure is covered by ADR-0004 and nothing more.
- Add a named fixture for each geometry edge case; never suppress a failing safety test.
- Never describe a generated plan as safe or certified.
- Every story ships unit tests and Playwright coverage for its flow.
- Update requirements or ADRs when behaviour or a technical decision changes.

## Picking up an issue

See [Backlog and workflow](Backlog-and-Workflow). In short: take an issue in the current milestone whose blockers are closed, branch as `<id>-short-slug`, reference the ID in commits and the PR, and tick acceptance criteria as they are demonstrably met.
