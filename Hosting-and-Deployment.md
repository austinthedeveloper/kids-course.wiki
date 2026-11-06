# Hosting and deployment

Source: [`docs/architecture/DEPLOYMENT.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/architecture/DEPLOYMENT.md). Decision: [`docs/decisions/ADR-0004-AZURE-STATIC-HOSTING.md`](https://github.com/austinthedeveloper/kids-course/blob/main/docs/decisions/ADR-0004-AZURE-STATIC-HOSTING.md).

> **Status: planned for M5.** Nothing is provisioned yet, and development stays local until then. Hosting on Azure with automated pipelines is decided; the specific service, subscription, pipeline tool and domain are confirmed in [Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89).

## What is hosted

Only the built Angular bundle, as **static files on Azure** (proposed service: Azure Static Web Apps). There is no API, database, account system or AI service. Rooms, inventory and courses stay in the visitor's browser. The host sees ordinary web request logs and nothing about a household or child. No analytics or telemetry is enabled; adding any needs an accepted ADR.

## Environments

| Environment | Source | Purpose | Issue |
| --- | --- | --- | --- |
| Preview | Each pull request from a branch in this repository | Review UI changes on real devices; removed when the PR closes | [EN-035 (#92)](https://github.com/austinthedeveloper/kids-course/issues/92) |
| Continuous | `main` after CI passes | Always-current build for the owner | [EN-034 (#91)](https://github.com/austinthedeveloper/kids-course/issues/91) |
| Production | Tagged release with manual approval | What households use | [EN-041 (#98)](https://github.com/austinthedeveloper/kids-course/issues/98) |

Pull requests from forks are built and tested but receive no secrets and no deployment.

## Pipeline

Proposed tool: GitHub Actions.

1. **Verify** on every push and pull request: install, lint, unit and property tests with coverage, build, Playwright smoke, checks for skipped tests and prohibited safety claims.
2. **End-to-end** on pull requests and `main`: Playwright on phone and tablet/desktop.
3. **Deploy preview** for pull requests, with the URL posted on the PR.
4. **Deploy continuous** from `main`, only when the earlier stages pass, followed by a smoke test against the deployed URL.
5. **Release** from a version tag with approval: full gate including data-migration tests, publish, smoke test.

## Rules

- Nothing ships from a red pipeline, or one with skipped or focused tests. Hazard fixtures are part of the gate.
- Infrastructure is code in the repository (Bicep proposed, [EN-033 (#90)](https://github.com/austinthedeveloper/kids-course/issues/90)) and changes by pull request.
- No long-lived cloud credentials in the repository; OIDC from GitHub to Azure, or tokens held as GitHub environment secrets.
- A release must pass migration tests from every shipped schema version, so an update never strands saved rooms or courses.
- Rollback is redeploying the previous tagged version, rehearsed once before the first real release.
- Every environment shows the same adult-review and not-a-certification wording.

## Hosting requirements on the app

Deep links fall back to the app; hashed assets are cached long-term and the entry document is not; a content security policy allows no third-party origins; the running app shows its version so bug reports can name the build ([EN-042 (#99)](https://github.com/austinthedeveloper/kids-course/issues/99)).

## Delivery order

| Milestone | Work |
| --- | --- |
| M0–M4 | Local development; CI verifies every push and pull request, and nothing deploys |
| M5 | Provision hosting as code ([EN-033 (#90)](https://github.com/austinthedeveloper/kids-course/issues/90)), deploy `main` automatically ([EN-034 (#91)](https://github.com/austinthedeveloper/kids-course/issues/91)), preview per pull request ([EN-035 (#92)](https://github.com/austinthedeveloper/kids-course/issues/92)), gated releases with rollback ([EN-041 (#98)](https://github.com/austinthedeveloper/kids-course/issues/98)), hosting hardening ([EN-042 (#99)](https://github.com/austinthedeveloper/kids-course/issues/99)) |

This can be pulled forward at any time, because the app has no dependency on hosting.
