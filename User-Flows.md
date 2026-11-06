# User flows

Source: [`docs/product/UX_FLOWS.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/UX_FLOWS.md).

**Navigation:** Home → Spaces → Equipment → Course Settings → Generate → Review → Play / Save / Print. Saved profiles are reachable directly from Home.

## Flow A: first use

1. A welcome explains the tool is adult-directed and requires supervision.
2. Pick a space mode: **Unlimited**, **Rectangle** (width × length) or **Custom shape**.
3. Custom shape starts as an editable rectangle. Add and drag corner handles on a grid; live dimensions and floor area show while the shape is valid.
4. Add obstacles: couch, table, shelf, doorway/clear path, freeform no-go polygon.
5. Save the room with a name.
6. Choose equipment from the catalog; set count, size and limits.
7. Set age band, goal, challenge and duration.
8. Generate: feasibility summary, numbered course, setup checklist.
9. The adult reviews the physical setup; warnings are shown before the play view.

## Flow B: returning user

Saved room + existing inventory → preferences → generate → accept or tweak → save or play. The aim is a few interactions.

## Flow C: edit a generated plan

- **Tap a station** to highlight its footprint, clearance zone, route, equipment and instructions.
- **Move or rotate** a station: it is re-validated immediately, and a failed move says *why*.
- **Lock** a station, then regenerate around it. A locked station is never moved silently.
- **Regenerate** keeps seed and history and offers a different candidate when one exists.
- **Reset** discards unsaved edits only after confirmation.

## Editor behaviour

- Geometry is in real-world centimetres; the canvas is only a view.
- 15 cm (about 6 in) grid and snap by default, with optional fine movement and a numeric panel.
- Feet/inches by default in the UI; centimetres are stored.
- Large touch handles; pan and zoom are independent of dragging shapes.
- A non-canvas inspector and a text list of stations and warnings make the core flows usable by keyboard and screen reader.

## When things go wrong

| Situation | What the app does |
| --- | --- |
| No equipment | Asks for gear; offers a sample set |
| Invalid polygon | Explains the problem and keeps the last valid shape |
| Item too large | Shows the footprint/clearance conflict and alternatives |
| No valid course | Suggests fewer stations, different gear or a different room |
| Unlimited space | States that placement and clearance cannot be verified |
| Missing dimensions | Requires an estimate or excludes the item; never assumes it fits |
| Saved course uses edited gear | Shows the affected station and asks for regeneration or review |

## Tone

Adult-facing setup is short and verb-first. Child-facing activity names are playful with simple movement instructions. Benefits are described as *practice goals*, never promised outcomes.
