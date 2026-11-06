# Safety

Source of truth: [`docs/product/SAFETY.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/SAFETY.md). Read it before proposing equipment, activities or clearance changes.

> **Not professional safety certification or medical advice.** Suggestions are planning aids. An adult must inspect the environment, the equipment, the child's readiness and the setup, and supervise play throughout. No software-only model can guarantee a safe course.

## Design policy

1. Prefer floor-level movements with conservative clearance.
2. No elevated jumps, climbing from furniture, suspended loads, improvised platforms, unstable stacking or balancing at height.
3. Nothing routed under or through ropes, loops, cords or anchored lines. A rope may only be a flat, unsecured floor line, where appropriate and supervised.
4. Hazards such as sharp edges, slippery floors, unsecured furniture, stairs, fireplaces, glass and blocked exits can be marked as exclusion zones.
5. Nothing about a child's abilities is inferred from age alone. Age bands filter a reviewed catalog; the adult judges readiness and can skip activities.
6. The manufacturer's intended use and limits override generic plans.
7. Equipment stability and condition cannot be verified by software; an explicit adult check is required before play.
8. Required clearance is part of the footprint and is never optimized away.

## Hard rules the app enforces

A layout that breaks any of these is **not generated**:

- No station footprint or clearance intersects walls, obstacles or no-go zones. Touching counts as a collision.
- Station clearances do not overlap each other.
- Entry, exit and route corridors stay unobstructed; no route crosses a wall or blocked region.
- All required equipment is in the inventory, in sufficient quantity, with known dimensions.
- The template's age band and equipment-usage rules match the chosen settings.
- Only templates with an approved review are eligible.
- Unsafe activity/equipment combinations are rejected even if they fit.

Unknown dimensions or clearances are never treated as zero: the app asks, or leaves the item out.

**Soft preferences** (short transitions, variety, low changeover time, fewer crossings) only choose among layouts that already pass every hard rule.

## Adult pre-play checklist

- Inspect the surface for slipping and tripping hazards; clear breakable objects.
- Check every item is stable, undamaged, appropriate for the use and firmly positioned.
- Check manufacturer instructions, age limits and supervision requirements.
- Check free space around stations and clear access and exit.
- Confirm the activities suit this child today; stop if the child is uncomfortable, tired or distressed.
- Supervise continuously and adjust as needed.

## Wording

The app, its docs and this wiki never describe a plan as *safe*, *certified* or *risk-free*. The approved phrase is **passes the app's layout checks**. A CI check enforces this ([EN-012 (#33)](https://github.com/austinthedeveloper/kids-course/issues/33)).

## How safety is kept honest

- Every activity template is versioned and records author, reviewer and rationale.
- An independent validator, separate from the generator, checks every candidate and every manual edit ([EN-020 (#51)](https://github.com/austinthedeveloper/kids-course/issues/51)).
- Any change to geometry rules re-runs the hazard fixtures; failing safety tests are never skipped.
- Clearance values, age bands and the approved activity set need informed human review before they ship ([Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21), [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22), [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23)), and a recorded sign-off before M4 closes ([EN-026 (#72)](https://github.com/austinthedeveloper/kids-course/issues/72)).

## Reporting a safety defect

Use the bug form and tick *safety defect* if the app produced, displayed or failed to reject a layout that breaks a hard rule, or made a safety claim. Safety defects are P0, get a named regression fixture and block release.
