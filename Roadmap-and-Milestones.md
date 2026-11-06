# Roadmap and milestones

Sources: [`docs/planning/MILESTONES.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/MILESTONES.md), [`docs/planning/ROADMAP.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/planning/ROADMAP.md). Live status: [milestones](https://github.com/austinthedeveloper/kids-course/milestones) and the [project board](https://github.com/users/austinthedeveloper/projects/6).

**Current position: finishing M0.** No dates are committed. Milestones are worked in order; each has a demo and an exit gate, and a checklist item is ticked only after its tests and demo criteria pass.

## Release sequence

| Stage | Outcome |
| --- | --- |
| Foundations (M0) | Running app and domain contracts |
| Describe reality (M1–M2) | Inventory and an irregular-room editor |
| Solve layout (M3) | A verified feasible course, or reasons it cannot be made |
| Use it at home (M4) | Instructions, editing, locking, saved courses |
| Beta/release (M5) | A reliable, accessible, practical MVP, hosted on Azure |
| Improve (M6+) | Less rearranging, themes, optional assistance; driven by user evidence |

## MVP milestones

### [M0 — Repository and architecture foundation](https://github.com/austinthedeveloper/kids-course/milestone/1)

- **Goal:** reproducible local app and test setup; shared conventions.
- **Demo:** starts locally, CI green, sample room visible.
- **Exit gate:** clean setup, automated smoke test and domain type tests pass.
- **Tracking:** [Epic M0 (#1)](https://github.com/austinthedeveloper/kids-course/issues/1), 11 issues

### [M1 — Equipment inventory + approved activity catalog](https://github.com/austinthedeveloper/kids-course/milestone/2)

- **Goal:** parents can accurately describe what they own.
- **Demo:** configure a realistic household inventory and reload unchanged.
- **Exit gate:** no unspecified dimension silently becomes zero; only approved activities can be selected.
- **Tracking:** [Epic M1 (#2)](https://github.com/austinthedeveloper/kids-course/issues/2), 16 issues

### [M2 — Top-down room editor](https://github.com/austinthedeveloper/kids-course/milestone/3)

- **Goal:** make awkward rooms representable without CAD complexity.
- **Demo:** draw an L-shaped living room, add couch/table, reload.
- **Exit gate:** geometry and UI agree; no invalid polygon can be persisted.
- **Tracking:** [Epic M2 (#3)](https://github.com/austinthedeveloper/kids-course/issues/3), 9 issues

### [M3 — Feasible generator v1](https://github.com/austinthedeveloper/kids-course/milestone/4)

- **Goal:** produce a correct, modest course without AI.
- **Demo:** generate and reject appropriate layouts in rectangular/L-shaped spaces.
- **Exit gate:** all critical geometry/safety fixtures pass; no knowingly invalid layout is returned.
- **Tracking:** [Epic M3 (#4)](https://github.com/austinthedeveloper/kids-course/issues/4), 16 issues

### [M4 — Course review, play, persistence](https://github.com/austinthedeveloper/kids-course/milestone/5)

- **Goal:** make generated plans usable in a real home.
- **Demo:** build, review, adjust, print, replay a course.
- **Exit gate:** all P0 requirements and MVP E2E paths pass; safety review completed.
- **Tracking:** [Epic M4 (#5)](https://github.com/austinthedeveloper/kids-course/issues/5), 16 issues

### [M5 — MVP stabilization and release](https://github.com/austinthedeveloper/kids-course/milestone/6)

- **Goal:** reliable, accessible, practical MVP.
- **Demo:** fresh install through saved course on phone/tablet, from the deployed site.
- **Exit gate:** agreed beta quality gate reached; no critical safety defects.
- **Tracking:** [Epic M5 (#6)](https://github.com/austinthedeveloper/kids-course/issues/6), 12 issues

## After MVP (not commitments)

- **[M6 — Smarter regeneration, zones, alternatives (post-MVP)](https://github.com/austinthedeveloper/kids-course/milestone/7)**: Smarter no-rearrangement regeneration, room zones and alternative courses. [Epic M6 (#7)](https://github.com/austinthedeveloper/kids-course/issues/7), 5 issues.
- **[M7 — Story cards, child profiles, richer catalog (post-MVP)](https://github.com/austinthedeveloper/kids-course/milestone/8)**: Thematic story cards, multiple child profiles without personal identifiers, richer equipment catalog. [Epic M7 (#8)](https://github.com/austinthedeveloper/kids-course/issues/8), 3 issues.
- **[M8 — Optional AI themes and photo-assisted drafting (post-MVP)](https://github.com/austinthedeveloper/kids-course/milestone/9)**: Optional AI themes and photo-assisted room drafting, always manually validated. Requires accepted ADRs first. [Epic M8 (#9)](https://github.com/austinthedeveloper/kids-course/issues/9), 2 issues.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| A geometrically feasible layout is not physically safe | Conservative hard rules, adult review, never claiming certified safety |
| Polygon and collision edge cases | Pure geometry tests, property tests, deliberately tricky fixtures |
| No solution found in narrow spaces | Clear failure explanations, bounded search improvements, fewer-station fallback |
| Room drawing too fiddly on a phone | Start from a rectangle, drag handles, numeric inspector, tablet testing |
| Equipment measurements are guesses | Visible estimates, required dimensions, stated limitations |
| Too many templates before review | Small approved catalog with versioned reviews |
| AI cost or invented instructions | No AI in MVP; optional themes only over validated templates |
| Local data lost | Export/import, clear local-only warning, later opt-in sync |
| A deployment breaks saved data or serves a stale build | Migration tests gate releases, entry document not cached, version stamp, rehearsed rollback |
| Hosting secrets leak or cost drifts | OIDC or environment secrets, no secrets for fork PRs, cost alert, static-only resources |

## Discovery experiments

Tracked in [EN-027 (#73)](https://github.com/austinthedeveloper/kids-course/issues/73):

1. Watch an adult trace a real irregular room without instructions.
2. Time the path from saved room to physical course setup.
3. Ask whether the generated course fits without moving furniture.
4. Check whether regenerating around locked items reduces work.
5. Check real equipment dimensions and activity instructions against supervised play.
