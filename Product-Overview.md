# Product overview

Source: [`docs/product/PRODUCT_BRIEF.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/product/PRODUCT_BRIEF.md), [`README.md`](https://github.com/austinthedeveloper/kids-course/blob/main/README.md).

## The problem

Obstacle-course ideas are easy to find. Plans that fit an L-shaped room with a fixed couch, a narrow passage and an incomplete set of gear are not. Setting up and rearranging by trial and error takes time.

## The differentiator

This is a **spatial planner**, not a list of exercise ideas. It understands irregular room boundaries, furniture and no-go zones, equipment footprints, clearance needs and the path between stations. It tries to make good use of a real room while putting safety and ease of setup first.

## Who it is for

- **Primary:** a caregiver planning a supervised home course for a young child.
- **Later, not MVP:** homeschool groups, small childcare groups, pediatric movement professionals (never as a clinical tool in MVP).
- The adult reads the instructions first; child-facing names and wording support play.

## Jobs to be done

1. Given my L-shaped room and fixed couch, show what can fit.
2. Given my existing toys and cushions, do not recommend gear I do not have.
3. Given limited time, generate a new course quickly.
4. Given a setup I like, change the activities with as little rearranging as possible.
5. Given a child's age band and readiness, avoid inappropriate challenges and explain each station clearly.

## Success measures

Targets to validate, not promises:

- A new user saves a first approximate room and inventory without a tutorial.
- A returning user generates a candidate course from saved inputs in a few interactions.
- Every generated station has an instruction, required equipment, movement order and clearances.
- Zero known safety-rule violations in the automated acceptance fixtures.
- When a course cannot fit, the app explains why instead of faking a solution.

## MVP scope

**In:** manual grid room editor, equipment inventory, a small curated activity catalog, deterministic generator, no-solution explanations, adult review gate, saved courses, print view.

**Assumptions:** one household, one device, no login or sync; one age band per course with adult supervision; 2D floors; dimensions entered by the adult; a small catalog of low-risk equipment and activities; no paid AI calls.

**Out:** camera or AI room scanning; accounts, social sharing or a marketplace; multi-child scheduling; health or therapy prescriptions; custom equipment design or any claim of safety certification; body tracking, AR/VR or sensors.

## After MVP

Not commitments. See [Roadmap and milestones](Roadmap-and-Milestones).

- **Next:** regeneration that reuses the current setup, alternative candidates, room zones, undo/redo, equipment kits.
- **Later:** optional creative AI themes over validated templates, photo-assisted room drafts that the adult must correct, cross-device sync, group play, a richer activity library.
