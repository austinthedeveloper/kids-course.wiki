# Testing

Source: [`docs/planning/TEST_STRATEGY.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/TEST_STRATEGY.md).

Every story ships **unit tests** for its logic and error states and **Playwright** coverage for its user flow. Nothing deploys from a pipeline with failing, skipped or focused tests.

## Layers

| Layer | Share | Covers |
| --- | --- | --- |
| Unit and property tests | Most | Units, polygon validity, intersection, rotation, clearance, template compatibility, equipment counts, seeded generation, scoring, routes |
| Integration | Some | Editor command → state → persistence, migrations, template versioning, save/reopen, no-solution propagation |
| End-to-end (Playwright) | Key journeys | First-use setup, L-shaped room, inventory, generate, reject unsafe placement, lock/regenerate, save/reopen, print |
| Manual / device | Targeted | Pinch-zoom versus drag, touch handles, performance, screen reader and keyboard, contrast, print, offline/storage behaviour |

## Unit tests

- Vitest through Angular's builder, plus fast-check for property tests.
- Tests sit next to the code. Core modules are tested without Angular, a browser or IndexedDB.
- Fixtures are imported by name from a shared module.
- Coverage is reported in CI. Core modules have enforced floors, set from a measured baseline: 95% statements, 90% branches, 100% functions, 95% lines.
- `.skip` and `.only` fail CI.

Set up by [EN-001 (#11)](https://github.com/austinthedeveloper/kids-course/issues/11) and [EN-036 (#93)](https://github.com/austinthedeveloper/kids-course/issues/93).

## Playwright

- Two projects at minimum: phone-sized touch viewport and tablet/desktop.
- Each test starts from a known state: empty, or seeded rooms, inventory and courses.
- Select by role and label. Canvas behaviour is asserted through the text list, the numeric inspector or domain state, not pixels.
- Accessibility checks run inside the flows.
- Traces, screenshots and video are kept for failures.
- Runs against the local dev server and against deployed URLs.

| Milestone | End-to-end coverage | Issue |
| --- | --- | --- |
| M0 | Smoke: the shell renders | [EN-001 (#11)](https://github.com/austinthedeveloper/kids-course/issues/11) |
| M1 | Harness; inventory flows | [EN-037 (#94)](https://github.com/austinthedeveloper/kids-course/issues/94), [EN-038 (#95)](https://github.com/austinthedeveloper/kids-course/issues/95) |
| M2 | Room editor flows | [EN-039 (#96)](https://github.com/austinthedeveloper/kids-course/issues/96) |
| M3 | Generate and no-solution | [EN-040 (#97)](https://github.com/austinthedeveloper/kids-course/issues/97) |
| M4 | Full MVP paths | [EN-025 (#71)](https://github.com/austinthedeveloper/kids-course/issues/71) |

## Named fixtures

| Fixture | Proves |
| --- | --- |
| `room-rectangle-open` | A normal course can be generated |
| `room-l-narrow-couch` | Concave room with a fixed couch |
| `room-hallway-blocked` | A blocked passage is never routed through |
| `room-no-space` | Insufficient area gives an honest failure |
| `room-self-intersecting` | Invalid boundaries are rejected |
| `room-touching-edge` | Boundary contact is rejected conservatively |
| `gear-duplicate-stones` | Quantities are tracked correctly |
| `gear-unknown-size` | Unknown sizes are never placed |
| `course-locked-conflict` | A conflicting lock fails visibly |
| `course-seeded-replay` | Output is deterministic |

## Properties asserted

1. Every station clearance fits inside the boundary.
2. No station clearance intersects an obstacle or no-go zone.
3. Inventory usage never exceeds the quantity owned.
4. Every route segment stays in traversable space and is wide enough.
5. Every template is approved and compatible with the settings.
6. A valid move followed by its inverse restores the previous pose.
7. Saving and loading preserves geometry, inventory references and seed.
8. Generation returns either a fully validated layout or an explicit failure.

## Quality gates

- All named hazard fixtures run in CI.
- All P0 user stories are verified by acceptance tests.
- Zero open critical or known safety regressions before beta.
- Manual review on one phone-sized and one tablet/desktop viewport.
- A basic accessibility audit, with a keyboard alternative for every canvas-only action.

## Where tests run

| Stage | When | What |
| --- | --- | --- |
| Local | While developing | Unit tests in watch mode; Playwright against the dev server |
| Verify | Every push and pull request | Lint, unit and property tests with coverage, build, Playwright smoke, copy-claims guard |
| End-to-end | Pull requests and `main` | Full Playwright suite on both projects |
| Post-deploy | After each deployment | Smoke test against the deployed URL |
| Release | Before production | All of the above plus migration tests from every shipped schema version |
