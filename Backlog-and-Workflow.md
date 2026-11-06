# Backlog and workflow

Sources: [`docs/planning/BACKLOG.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/BACKLOG.md) (stable-ID index and requirement traceability) and [`docs/planning/GITHUB_WORKFLOW.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/GITHUB_WORKFLOW.md). Live status is on the [issues](https://github.com/austinthedeveloper/kids-course/issues) and the [project board](https://github.com/users/austinthedeveloper/projects/6).

## IDs

| Prefix | Label | Meaning |
| --- | --- | --- |
| Epic M*n* | `type:epic` | One per milestone; other issues are its sub-issues |
| `US-xxx` | `type:story` | Observable value for a parent, caregiver or maintainer |
| `EN-xxx` | `type:enabler` | Foundations, fixtures, quality and review work |
| `SP-xxx` | `type:spike` | Time-boxed investigation that ends in a decision |
| `Q-xx` | `type:open-question` | A product or safety decision for the owner |

IDs are stable and never reused. Titles start with the ID.

## Labels

- **Priority:** `P0` required for MVP, `P1` first polish, `P2` future.
- **Area:** `area:infra`, `area:domain`, `area:geometry`, `area:generator`, `area:editor`, `area:equipment`, `area:catalog`, `area:courses`, `area:persistence`, `area:safety`, `area:ux`, `area:testing`, plus `accessibility` and `documentation`.
- **`safety-critical`:** touches a hard safety rule; needs named-fixture coverage.
- **`needs-human-review`:** cannot be closed by code alone.
- **`post-mvp`:** M6–M8, not commitments.

## Picking up work

1. Work milestones in order; start with issues whose blockers are closed.
2. If a blocker is a `Q-xx`, a decision is missing: ask the owner, or build against a clearly labelled placeholder and leave the issue open.
3. Branch as `<id>-short-slug`; put the ID in commits and the PR; close the issue from the PR.
4. Tick acceptance criteria as they are demonstrably met; tick milestone checklist items only after tests and demo criteria pass.
5. Update requirements or ADRs in the same PR if behaviour or a decision changed.

**Definition of ready:** behaviour is testable; measurements, constraints and failure states are defined; any content or safety approval needed is identified.

**Definition of done:** implementation, unit/integration tests, manual UI check, error feedback and updated documentation. Safety-critical work also needs a named fixture and independent validation after every course mutation.

## Backlog snapshot

Snapshot taken 2026-11-05, listing all items whether open or closed. GitHub has live status. Sizes are rough planning estimates.

### M0 — Repository and architecture foundation

[Epic M0 (#1)](https://github.com/austinthedeveloper/kids-course/issues/1)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [US-001 (#10)](https://github.com/austinthedeveloper/kids-course/issues/10) | P0 | M | Scaffold the Angular workspace so the app runs locally |
| [EN-001 (#11)](https://github.com/austinthedeveloper/kids-course/issues/11) | P0 | M | Unit test runner, Playwright smoke test and CI on pushes/PRs |
| [EN-002 (#12)](https://github.com/austinthedeveloper/kids-course/issues/12) | P0 | S | Module skeleton and enforced dependency boundaries |
| [EN-003 (#13)](https://github.com/austinthedeveloper/kids-course/issues/13) | P0 | M | Domain primitives: units, coordinates, geometry types, IDs and schema version |
| [EN-004 (#14)](https://github.com/austinthedeveloper/kids-course/issues/14) | P0 | M | Schema validators for polygon, room, obstacle and inventory |
| [EN-005 (#15)](https://github.com/austinthedeveloper/kids-course/issues/15) | P0 | S | Named fixtures v1: rectangular room, L-shaped room with couch, common gear |
| [EN-006 (#16)](https://github.com/austinthedeveloper/kids-course/issues/16) | P0 | M | Responsive app shell and accessibility baseline |
| [SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17) | P0 | M | Spike: canvas library prototype — drag, zoom and rotate on touch |
| [EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18) | P0 | S | Decide persistence adapter and schema-validation approach; settle ADR-0001 and ADR-0003 |
| [Q-05 (#19)](https://github.com/austinthedeveloper/kids-course/issues/19) | P0 | XS | Must the MVP work fully offline after first load? |
| [EN-036 (#93)](https://github.com/austinthedeveloper/kids-course/issues/93) | P0 | S | Unit test conventions and coverage reporting for core modules |

### M1 — Equipment inventory + approved activity catalog

[Epic M1 (#2)](https://github.com/austinthedeveloper/kids-course/issues/2)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [Q-01 (#20)](https://github.com/austinthedeveloper/kids-course/issues/20) | P0 | XS | Which equipment does the initial household own, in what sizes and quantities? |
| [Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21) | P0 | S | Which activity templates are approved for the first catalog, and who reviews them? |
| [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22) | P0 | S | Which age bands are supported, and what readiness prompts does the adult see? |
| [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23) | P0 | S | What clearance values and minimum route width does the app enforce? |
| [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24) | P0 | S | How does a multi-item station define its footprint (station envelope)? |
| [Q-10 (#25)](https://github.com/austinthedeveloper/kids-course/issues/25) | P0 | S | Data model gaps: entry/exit points, inventory snapshot on Course, goal vocabulary |
| [EN-008 (#26)](https://github.com/austinthedeveloper/kids-course/issues/26) | P0 | M | Equipment definition schema and seed catalog |
| [EN-009 (#27)](https://github.com/austinthedeveloper/kids-course/issues/27) | P0 | M | Activity template schema with review metadata and versioning |
| [EN-010 (#28)](https://github.com/austinthedeveloper/kids-course/issues/28) | P0 | M | Seed approved activity templates with adult-facing instructions |
| [EN-011 (#29)](https://github.com/austinthedeveloper/kids-course/issues/29) | P0 | L | Typed IndexedDB repository with versioned schemas and validation on load |
| [US-002 (#30)](https://github.com/austinthedeveloper/kids-course/issues/30) | P0 | L | Add available gear with quantities and measured sizes |
| [US-003 (#31)](https://github.com/austinthedeveloper/kids-course/issues/31) | P0 | S | See activity restrictions for my gear |
| [US-022 (#32)](https://github.com/austinthedeveloper/kids-course/issues/32) | P0 | S | Get started from an empty inventory with a sample gear set |
| [EN-012 (#33)](https://github.com/austinthedeveloper/kids-course/issues/33) | P0 | S | Automated guard against "safe" / "certified" claims in copy and templates |
| [EN-037 (#94)](https://github.com/austinthedeveloper/kids-course/issues/94) | P0 | M | Playwright foundation: device projects, data seeding, traces and accessibility checks |
| [EN-038 (#95)](https://github.com/austinthedeveloper/kids-course/issues/95) | P0 | S | End-to-end tests: equipment inventory flows |

### M2 — Top-down room editor

[Epic M2 (#3)](https://github.com/austinthedeveloper/kids-course/issues/3)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [EN-013 (#34)](https://github.com/austinthedeveloper/kids-course/issues/34) | P0 | L | Editor canvas foundation: layers, world↔screen transform, grid, zoom/pan/fit |
| [US-004 (#35)](https://github.com/austinthedeveloper/kids-course/issues/35) | P0 | M | Enter a rectangular space quickly |
| [US-005 (#36)](https://github.com/austinthedeveloper/kids-course/issues/36) | P0 | L | Model an L-shaped space by dragging corners |
| [US-006 (#37)](https://github.com/austinthedeveloper/kids-course/issues/37) | P0 | L | Mark furniture and blocked areas |
| [US-007 (#38)](https://github.com/austinthedeveloper/kids-course/issues/38) | P0 | M | Reuse named room profiles |
| [US-023 (#39)](https://github.com/austinthedeveloper/kids-course/issues/39) | P0 | S | Choose unlimited space with a clear feasibility limitation |
| [US-024 (#40)](https://github.com/austinthedeveloper/kids-course/issues/40) | P0 | M | Edit room geometry with a numeric inspector |
| [EN-014 (#41)](https://github.com/austinthedeveloper/kids-course/issues/41) | P0 | S | Irregular-room fixtures: hallway-blocked, no-space, touching-edge |
| [EN-039 (#96)](https://github.com/austinthedeveloper/kids-course/issues/96) | P0 | M | End-to-end tests: room editor flows |

### M3 — Feasible generator v1

[Epic M3 (#4)](https://github.com/austinthedeveloper/kids-course/issues/4)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [Q-07 (#42)](https://github.com/austinthedeveloper/kids-course/issues/42) | P0 | XS | Is course flow one-direction only at launch, or are loops allowed? |
| [EN-015 (#43)](https://github.com/austinthedeveloper/kids-course/issues/43) | P0 | L | Geometry kernel: transforms, containment, intersection and epsilon policy |
| [EN-016 (#44)](https://github.com/austinthedeveloper/kids-course/issues/44) | P0 | M | Clearance geometry: station envelope from footprint and clearance spec |
| [EN-017 (#45)](https://github.com/austinthedeveloper/kids-course/issues/45) | P0 | M | Generator contract, input normalization and seeded randomness |
| [US-025 (#46)](https://github.com/austinthedeveloper/kids-course/issues/46) | P0 | M | Set course preferences: age band, goal, challenge and duration |
| [US-008 (#47)](https://github.com/austinthedeveloper/kids-course/issues/47) | P0 | M | Get only compatible activities from owned gear |
| [US-009 (#48)](https://github.com/austinthedeveloper/kids-course/issues/48) | P0 | L | Receive layouts that respect walls and clearance |
| [EN-018 (#49)](https://github.com/austinthedeveloper/kids-course/issues/49) | P0 | L | Extend placement to concave rooms and obstacles |
| [EN-019 (#50)](https://github.com/austinthedeveloper/kids-course/issues/50) | P0 | L | Route building and validation between stations |
| [EN-020 (#51)](https://github.com/austinthedeveloper/kids-course/issues/51) | P0 | L | Independent full-layout validator and validation report |
| [EN-021 (#52)](https://github.com/austinthedeveloper/kids-course/issues/52) | P0 | M | Candidate scoring for goal match and variety (soft rules only) |
| [US-010 (#53)](https://github.com/austinthedeveloper/kids-course/issues/53) | P0 | M | Receive a clear explanation when nothing fits |
| [US-011 (#54)](https://github.com/austinthedeveloper/kids-course/issues/54) | P0 | S | Replay a layout from seed and versions |
| [EN-022 (#55)](https://github.com/austinthedeveloper/kids-course/issues/55) | P0 | S | Unlimited-mode generation: station sequence without fit claims |
| [EN-023 (#56)](https://github.com/austinthedeveloper/kids-course/issues/56) | P0 | L | Property-based tests and critical-fixture regression suite |
| [EN-040 (#97)](https://github.com/austinthedeveloper/kids-course/issues/97) | P0 | M | End-to-end tests: generate a course and see no-solution results |

### M4 — Course review, play, persistence

[Epic M4 (#5)](https://github.com/austinthedeveloper/kids-course/issues/5)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [Q-06 (#57)](https://github.com/austinthedeveloper/kids-course/issues/57) | P0 | XS | Is print required for the first alpha, and does MVP need a black-and-white mode? |
| [Q-08 (#58)](https://github.com/austinthedeveloper/kids-course/issues/58) | P0 | XS | Are setup instructions primarily read on a phone or on a larger screen? |
| [US-012 (#59)](https://github.com/austinthedeveloper/kids-course/issues/59) | P0 | L | See station numbering and directions |
| [US-026 (#60)](https://github.com/austinthedeveloper/kids-course/issues/60) | P0 | M | Inspect a station: footprint, clearance, route, gear and instructions |
| [US-013 (#61)](https://github.com/austinthedeveloper/kids-course/issues/61) | P0 | L | Move, rotate and lock a station and see conflicts |
| [US-027 (#62)](https://github.com/austinthedeveloper/kids-course/issues/62) | P0 | M | Regenerate around locked stations |
| [US-014 (#63)](https://github.com/austinthedeveloper/kids-course/issues/63) | P0 | M | Save a modified course for later |
| [US-028 (#64)](https://github.com/austinthedeveloper/kids-course/issues/64) | P0 | S | See which saved courses are affected when gear changes |
| [US-015 (#65)](https://github.com/austinthedeveloper/kids-course/issues/65) | P0 | M | Follow a printable / textual setup guide |
| [US-016 (#66)](https://github.com/austinthedeveloper/kids-course/issues/66) | P0 | M | Review hazards before starting |
| [US-029 (#67)](https://github.com/austinthedeveloper/kids-course/issues/67) | P0 | M | Play the course station by station |
| [US-030 (#68)](https://github.com/austinthedeveloper/kids-course/issues/68) | P0 | M | Back up and restore my data |
| [US-031 (#69)](https://github.com/austinthedeveloper/kids-course/issues/69) | P0 | M | Start from Home: welcome notice, saved profiles and recent courses |
| [EN-024 (#70)](https://github.com/austinthedeveloper/kids-course/issues/70) | P0 | M | Keyboard and text-only alternatives for course editing |
| [EN-025 (#71)](https://github.com/austinthedeveloper/kids-course/issues/71) | P0 | L | End-to-end suite for MVP paths |
| [EN-026 (#72)](https://github.com/austinthedeveloper/kids-course/issues/72) | P0 | S | Safety review sign-off for catalog, clearances and copy |

### M5 — MVP stabilization and release

[Epic M5 (#6)](https://github.com/austinthedeveloper/kids-course/issues/6)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [EN-027 (#73)](https://github.com/austinthedeveloper/kids-course/issues/73) | P0 | L | Household usability tests and discovery experiments |
| [EN-028 (#74)](https://github.com/austinthedeveloper/kids-course/issues/74) | P0 | M | Measure editor and generator performance on target devices |
| [EN-029 (#75)](https://github.com/austinthedeveloper/kids-course/issues/75) | P0 | M | Data resilience: migrations, malformed imports, version mismatch, untrusted input |
| [EN-030 (#76)](https://github.com/austinthedeveloper/kids-course/issues/76) | P0 | M | Accessibility audit and verification of all claims and warnings |
| [EN-031 (#77)](https://github.com/austinthedeveloper/kids-course/issues/77) | P0 | S | Release readiness: known limitations, changelog, privacy notes and release checklist |
| [EN-032 (#78)](https://github.com/austinthedeveloper/kids-course/issues/78) | P0 | M | Offline use after first load (only if Q-05 says yes) |
| [Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89) | P0 | XS | Confirm Azure hosting details: service, subscription, pipeline tool and domain |
| [EN-033 (#90)](https://github.com/austinthedeveloper/kids-course/issues/90) | P0 | M | Provision Azure static hosting as infrastructure-as-code |
| [EN-034 (#91)](https://github.com/austinthedeveloper/kids-course/issues/91) | P0 | M | Continuous deployment of main to Azure |
| [EN-035 (#92)](https://github.com/austinthedeveloper/kids-course/issues/92) | P0 | S | Preview deployment for every pull request |
| [EN-041 (#98)](https://github.com/austinthedeveloper/kids-course/issues/98) | P0 | M | Release pipeline: gated production deployments, versioning and rollback |
| [EN-042 (#99)](https://github.com/austinthedeveloper/kids-course/issues/99) | P0 | S | Hosting hardening: security headers, caching, routing and domain |

### M6 — Smarter regeneration, zones, alternatives (post-MVP)

[Epic M6 (#7)](https://github.com/austinthedeveloper/kids-course/issues/7)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [US-017 (#79)](https://github.com/austinthedeveloper/kids-course/issues/79) | P1 | L | Regenerate without rearranging locked gear |
| [US-018 (#80)](https://github.com/austinthedeveloper/kids-course/issues/80) | P1 | M | Explore 2–3 alternative arrangements |
| [US-019 (#81)](https://github.com/austinthedeveloper/kids-course/issues/81) | P1 | M | Undo and redo accidental edits |
| [US-032 (#82)](https://github.com/austinthedeveloper/kids-course/issues/82) | P1 | M | Label zones within a room |
| [US-033 (#83)](https://github.com/austinthedeveloper/kids-course/issues/83) | P1 | S | Save equipment kits |

### M7 — Story cards, child profiles, richer catalog (post-MVP)

[Epic M7 (#8)](https://github.com/austinthedeveloper/kids-course/issues/8)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [US-034 (#84)](https://github.com/austinthedeveloper/kids-course/issues/84) | P2 | M | Thematic story cards from reviewed static themes |
| [US-035 (#85)](https://github.com/austinthedeveloper/kids-course/issues/85) | P2 | M | Multiple child profiles without personal identifiers |
| [US-036 (#86)](https://github.com/austinthedeveloper/kids-course/issues/86) | P2 | M | Richer reviewed equipment catalog |

### M8 — Optional AI themes and photo-assisted drafting (post-MVP)

[Epic M8 (#9)](https://github.com/austinthedeveloper/kids-course/issues/9)

| Item | Priority | Size | Summary |
| --- | --- | --- | --- |
| [US-020 (#87)](https://github.com/austinthedeveloper/kids-course/issues/87) | P2 | L | Apply a dinosaur/pirate/space theme to instructions (optional AI) |
| [US-021 (#88)](https://github.com/austinthedeveloper/kids-course/issues/88) | P2 | XL | Use a photo as a draft room, confirming geometry manually |
