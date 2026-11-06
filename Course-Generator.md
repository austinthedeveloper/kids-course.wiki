# Course generator

Source: [`docs/architecture/GENERATOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/GENERATOR.md). Decision: [`docs/decisions/ADR-0003-DETERMINISTIC-GENERATOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0003-DETERMINISTIC-GENERATOR.md).

The generator is a pure, deterministic TypeScript function. Its output is a **candidate that passes software checks**, not a guarantee of physical safety.

```ts
generateCourse({ room, inventory, settings, lockedStations?, seed }): GenerationResult

type GenerationResult =
  | { ok: true; course: Course; report: ValidationReport }
  | { ok: false; reasonCodes: string[]; suggestions: string[] };
```

## Pipeline

1. **Normalize inputs.** Validate schemas and units, resolve a rectangle to a polygon, snapshot room, inventory and template versions.
2. **Filter templates.** Approved only; age/readiness, goal, gear availability, duration, known dimensions, safe usage.
3. **Build station candidates.** Footprint plus clearance polygon per template and inventory variant.
4. **Place locked items first.** Re-validate them; never quietly move them.
5. **Generate placements.** Sampled positions and allowed rotations; prune invalid candidates early.
6. **Build the route.** Connect stations through unobstructed space. Grid-based A* is enough to start.
7. **Score candidates.** Station count, variety, goal match, travel simplicity, setup effort, closeness to prior poses, margin around obstacles.
8. **Validate the full result** with the independent validator; pick the best valid candidate with seeded tie-breaking.
9. **Explain.** Numbered setup and activity instructions, warnings and limitations, or structured no-solution reasons.

## Hard versus soft

| Hard (never traded) | Soft (only among valid candidates) |
| --- | --- |
| Bounds, intersections, known dimensions, stock quantity, approved templates, circulation, no-go zones, safety restrictions | Fewer furniture moves, less repositioning, novelty, balance of station types, tidy layout |

## Geometry rules worth remembering

- Containment checks the **entire rotated clearance shape**, not its centre.
- Touching a wall or hazard with required clearance is a collision.
- Routes have practical width; they are not infinitely thin lines.
- Station footprint and movement corridor are separate shapes, both displayable.
- In unlimited mode the generator may suggest a sequence but never claims spatial fit or authoritative distances.

## No-solution codes

`INVALID_ROOM`, `NO_APPROVED_ACTIVITIES`, `MISSING_DIMENSIONS`, `INSUFFICIENT_EQUIPMENT`, `INSUFFICIENT_CLEARANCE`, `BLOCKED_ROUTE`, `LOCKED_STATION_INVALID`, `TIME_BUDGET_CONFLICT`, `SEARCH_EXHAUSTED`.

Each maps to plain advice for the adult. `SEARCH_EXHAUSTED` is not proof that no layout exists; results are described as the *best candidate found within the search budget*, never as optimal.

## Determinism

Same inputs + generator version + seed produce the same layout with stable ordering. Courses record seed and versions so any report can be replayed ([US-011 (#54)](https://github.com/austinthedeveloper/kids-course/issues/54)).

## Delivery order

1. Fixed templates in rectangular rooms ([US-009 (#48)](https://github.com/austinthedeveloper/kids-course/issues/48)).
2. Concave rooms and obstacles ([EN-018 (#49)](https://github.com/austinthedeveloper/kids-course/issues/49)).
3. Route checking ([EN-019 (#50)](https://github.com/austinthedeveloper/kids-course/issues/50)) and the independent validator ([EN-020 (#51)](https://github.com/austinthedeveloper/kids-course/issues/51)).
4. Locking and regeneration ([US-027 (#62)](https://github.com/austinthedeveloper/kids-course/issues/62)).
5. Only then: better scoring and low-rearrangement regeneration ([US-017 (#79)](https://github.com/austinthedeveloper/kids-course/issues/79)).

A smarter solver is considered only if bounded greedy search fails representative household fixtures.
