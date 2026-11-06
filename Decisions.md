# Decisions

Architecture decision records live in [`docs/decisions/`](https://github.com/austinthedeveloper/kids-course/tree/main/docs/decisions). Behaviour or technical decisions that change get a new or updated ADR in the same pull request.

| ADR | Decision | Status | Revisit when |
| --- | --- | --- | --- |
| [`docs/decisions/ADR-0001-LOCAL-FIRST.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0001-LOCAL-FIRST.md) | Local-first Angular app; IndexedDB with versioned schemas; pure TypeScript generation and validation; no accounts, sync or AI in MVP | Proposed (acceptance tracked in [EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)) | Users need multi-device sync, sharing, or backups beyond export/import |
| [`docs/decisions/ADR-0002-TOP-DOWN-EDITOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0002-TOP-DOWN-EDITOR.md) | Structured 2D top-down editor: polygon boundary, draggable corners, snapped grid, world-space centimetres; canvas is a view, not the source of truth | Proposed (settled by the canvas spike, [SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)) | Room entry proves a real obstacle, or photo drafting can feed the same polygon model accurately |
| [`docs/decisions/ADR-0003-DETERMINISTIC-GENERATOR.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0003-DETERMINISTIC-GENERATOR.md) | Rules-based, seeded, bounded generator with independent hard-constraint validation and a reviewed catalog, before any AI | Proposed (acceptance tracked in [EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)) | The core generator works and testing shows a creative benefit that justifies optional AI |
| [`docs/decisions/ADR-0005-PERSISTENCE.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0005-PERSISTENCE.md) | `idb` behind a `StorageRepository`, hand-written validators, per-version migrations, quarantine for bad records | Proposed, awaiting owner decision ([EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)) | Multi-device sync is needed, or storage limits become a real problem |
| [`docs/decisions/ADR-0004-AZURE-STATIC-HOSTING.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0004-AZURE-STATIC-HOSTING.md) | Static hosting on Azure with automated pipelines; no runtime cloud dependency | Accepted for Azure hosting; service and pipeline tool proposed ([Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89)) | Cost or plan limits bite, a backend is proposed, or a different Azure service or pipeline tool is preferred |

## Decision triggers from the roadmap

- A smarter solver: only if bounded greedy search fails representative household fixtures.
- Photo mapping: only if manual room entry is a demonstrated obstacle.
- Backend or cloud sync: only if multi-device sync becomes a common need.
- AI: only after basic activity text and course quality meet user goals, and never to create unreviewed movement instructions or override safety constraints.

Pending owner decisions are listed under [Open questions](Open-Questions).
