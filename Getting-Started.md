# Getting started

For people and coding agents picking up work. The binding instructions for agents are in [`AGENTS.md`](https://github.com/austinthedeveloper/kids-course/blob/main/AGENTS.md).

## Current state

M0 is nearly done: the workspace, app shell, tests, CI, domain types, validators, fixtures and a canvas prototype are on `main`. Two M0 items are still open: the real-device check for the prototype ([SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)) and the storage decisions ([EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)).

## Run it locally

You need Node 22 (`.nvmrc`; an unsupported version fails on install).

```bash
nvm use
npm ci
npx playwright install chromium
npm start
```

The app runs at http://localhost:4200, and the room prototype is at `/spaces`.

| Task | Command |
| --- | --- |
| Unit and property tests | `npm test` |
| Unit tests with coverage | `npm run test:coverage` |
| End-to-end tests | `npm run e2e` |
| Lint, boundaries, skipped-test and copy-claims checks | `npm run lint` |
| Everything CI runs | `npm run check` |

## Read first, in this order

1. [`docs/product/SAFETY.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/SAFETY.md)
2. [`docs/product/REQUIREMENTS.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/REQUIREMENTS.md)
3. [`docs/architecture/DATA_MODEL.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/DATA_MODEL.md)
4. [`docs/architecture/GENERATOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/GENERATOR.md)
5. [`docs/planning/MILESTONES.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/MILESTONES.md)

## What's next

| Needed | Unblocks |
| --- | --- |
| Try `/spaces` on a real phone and tablet ([SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)) | The room editor ([EN-013 (#34)](https://github.com/austinthedeveloper/kids-course/issues/34)) |
| Accept or change the storage decisions ([EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)) | Storage ([EN-011 (#29)](https://github.com/austinthedeveloper/kids-course/issues/29)), then the Playwright harness ([EN-037 (#94)](https://github.com/austinthedeveloper/kids-course/issues/94)) |
| Answer [Q-01 (#20)](https://github.com/austinthedeveloper/kids-course/issues/20), [Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21), [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22), [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23) and [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24) | The equipment and activity catalog (M1) |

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
