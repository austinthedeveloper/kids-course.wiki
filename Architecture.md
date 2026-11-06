# Architecture

Source: [`docs/architecture/ARCHITECTURE.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/ARCHITECTURE.md). Decisions: [Decisions](Decisions).

## Goals

Local-first, responsive, testable, deterministic, modular and safe by construction. A small TypeScript application, not microservices, AI APIs or a premature backend.

## Stack (proposed)

| Concern | Choice |
| --- | --- |
| Application | Angular + strict TypeScript |
| Room drawing | Konva.js, confirmed by a touch prototype first ([SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)) |
| Geometry | Pure TypeScript module: transforms, polygon validation, clearance, containment, intersection |
| Generation | Pure TypeScript module: template filtering, placement, routing, scoring, seeded randomness |
| Storage | IndexedDB behind a typed repository; localStorage for tiny preferences only |
| Tests | Unit and property tests, Playwright end-to-end |
| Hosting | Static files on Azure, deployed by GitHub Actions |
| Backend / AI | None in MVP |

## Modules

```text
src/app/
  features/
    home/         profiles and recent courses
    spaces/       room list, editing, obstacles
    equipment/    inventory and catalog
    courses/      settings, generation, review, play
  core/
    domain/       types, schemas, IDs, units
    geometry/     polygons, transforms, clearances, routing
    generator/    templates, placement, scoring
    persistence/  IndexedDB, migrations, import/export
    safety/       policy validation and review metadata
  shared/
    ui/           reusable controls, empty states
    drawing/      canvas/editor components
```

This is a sketch; folders are created when first needed. Core modules must not import Angular, the canvas library, the DOM or persistence ([EN-002 (#12)](https://github.com/austinthedeveloper/kids-course/issues/12)).

## Data flow

User edit → typed domain command → schema validation → state update → persistence.

Generation takes an immutable snapshot (room, inventory, settings, template catalog version, seed) and returns either a candidate layout with a validation report, or structured no-solution reasons. The UI renders the result and contains no generation rules.

## Who owns what

| Owner | Responsibility |
| --- | --- |
| Room editor | Coordinates and persisted room geometry |
| Equipment catalog | Measured dimensions and allowed usages |
| Activity catalog | Required gear, steps, age/readiness metadata, review status |
| Generator | Feasible arrangements and the route |
| Validator | Non-negotiable geometry and safety rules, run after **every** edit |
| Presentation | Drawing only; never the source of truth |

## Local data

Versioned documents with stable IDs, timestamps and catalog/generator versions. Validated on load and migrated from older versions. JSON export/import exists before anyone relies on local-only storage. No identifiable child information is stored.

## Seams kept for later

`ThemeProvider` (static now, optional AI later), `StorageRepository` (IndexedDB now, optional cloud later), `CourseScorer` (manual weights), `RoomImporter` (future photo assistance). They stay simple until needed.

## Conventions

Strict TypeScript; pure logic isolated from UI; centimetres internally with unit labels in names; no pixel coordinates in geometry; meaningful error types; all randomness seeded; experimental templates behind feature flags; decisions captured in ADRs.
