# Domain model

Source: [`docs/architecture/DATA_MODEL.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/DATA_MODEL.md) (draft). The TypeScript interfaces live there; this page is the summary.

## Units and coordinates

- **Centimetres** everywhere internally. Feet/inches are a display preference converted at the UI boundary.
- 2D top-down world coordinates: origin at the room's bounding-box top-left, x to the right, y down.
- Rotation in degrees, clockwise.
- Screen pixels come from zoom/pan transforms and are never stored.

## Entities

| Entity | What it is | Key fields |
| --- | --- | --- |
| `Room` | A saved space | `mode` (unlimited / rectangle / polygon), `boundary`, `obstacles`, `schemaVersion` |
| `Obstacle` | Furniture or a blocked area | `shape` (polygon), `type` (furniture / hazard / keep-clear), `label` |
| `EquipmentDefinition` | A supported kind of gear | `footprint` (rect or circle), `allowedTemplateIds`, `manufacturerNotes` |
| `InventoryItem` | Gear the household owns | `equipmentDefinitionId`, `quantity`, `footprintOverride`, `available` |
| `ActivityTemplate` | A reviewed activity | `version`, `instructions`, `goalTags`, `ageBands`, `challenge`, `equipmentRequirements`, `clearance`, `reviewStatus` |
| `ClearanceSpec` | Required free space | `frontCm`, `rearCm`, `leftCm`, `rightCm` |
| `Station` | A placed activity | `templateId` + version, `inventoryAssignments`, `pose`, `locked` |
| `Course` | A generated or edited plan | `roomSnapshot`, `stations`, `route`, `settings`, `seed`, `generatorVersion` |
| `CourseSettings` | What the adult asked for | `ageBand`, `challenge`, `goal`, `durationMinutes`, optional `stationCount` |

## Invariants

- A polygon is simple (no self-intersection), has non-zero area and no duplicate adjacent vertices.
- Dimensions are finite and greater than zero where physically meaningful; quantities are non-negative integers.
- Boundary and obstacles share one coordinate reference.
- Every station references an approved template; all equipment assignments exist and fit the owned quantities.
- Clearance geometry is derived from the template and the specific equipment. A freeform, unvalidated clearance override is never stored.
- Courses store poses and snapshots, so editing gear or the catalog later does not silently change a saved course.
- Persistence is always versioned; arbitrary unversioned JSON is never the storage contract.

## Known gaps (undecided)

- How a station made of several items defines its footprint: [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24).
- Room entry/exit points, an inventory snapshot on `Course`, and a fixed list of goals: [Q-10 (#25)](https://github.com/austinthedeveloper/kids-course/issues/25).
- The allowed age bands: [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22).

These are owner decisions. They are not to be settled by assumption in code.
