**Due:** November 17, 2026 (end of Iteration 4)

**Released:** November 17, 2026: tag `Release1` on commit [`96ecb2e`](https://github.com/B-A-D-R-SL/iris/commit/96ecb2ea67d5b98e628062fd6df56bd5ac0777b4) ([release notes](https://github.com/B-A-D-R-SL/iris/releases/tag/Release1)). Not deployed: see [[Deployment Records]].

## What B.A.D.R. gets

Partners apply and admins review them; admins edit or deactivate stores; staff register walk-in households, record their notices of assessment and approve them, with duplicate checks, suspension and household search; stores post listings and confirm pickups by scan or code; the platform sends email and keeps an audit log.

Households browsing and reserving (US-36, US-41) is implemented and tested through the API, but no household can use it in a running instance yet. An approved walk-in household gets an account, but that account is not linked to its file, and the seed data creates no household accounts. Linking is [US-93](https://github.com/B-A-D-R-SL/iris/issues/704), planned for Iteration 5. There is no "my reservations" screen and no way for a household to cancel yet.

## Where it runs

Staging is **not deployed** for Release 1. The deployment workflow and the infrastructure code are merged ([SET-17](https://github.com/B-A-D-R-SL/iris/issues/408), [#700](https://github.com/B-A-D-R-SL/iris/pull/700)), but the Azure student subscription could not create the PostgreSQL server in any region both Azure policies allow, so deployment stays switched off. B.A.D.R., with the help of @ammarranko, has opened a case with Microsoft to receive its nonprofit Azure grant, so that staging can run on B.A.D.R.'s own subscription; on November 17, 2026 Microsoft had not replied ([[Deployment Plan]]).

What was exercised instead:

- **Release image in CI.** On every pull request and every push to `main`, CI builds the root `Dockerfile`, boots it against an isolated PostgreSQL, runs the migrations and the seed, and checks `/api/ready/` ([release-image.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/release-image.yml)).
- **Local Docker Compose.** The full stack (backend, worker, frontend, PostgreSQL, Azurite and Mailpit) runs locally; CI also boots the Compose images and runs smoke tests in them.

In Iteration 5 the team follows up on the Microsoft case. If there is still no answer by Iteration 6, the fallback is a larger paid database on the student subscription ([[Iteration 5 – Plan]]). Deployments are recorded on [[Deployment Records]].

## In scope

From the [architecture](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#scope):

- Sign-in
- Partner applications and approval
- Staff-led walk-in household registration and eligibility decisions
- Posting and browsing goods
- Reservations and pickup confirmation
- Staff search
- Audit records and email delivery
- Deployment to staging (not done: see above)

Later releases: online registration with AI reading and automatic approval, priority tiers and strikes, the full review queue, privacy-rights workflows, reporting, needs, the resource assistant, furniture and production.

## Iterations

| Iteration | Due | Summary | Sign-off |
| --- | --- | --- | --- |
| 1 | October 6, 2026 | [[Iteration 1 – Summary]] | [[Iteration 1 – Sign-Off]] |
| 2 | October 20, 2026 | [[Iteration 2 – Summary]] | [[Iteration 2 – Sign-Off]] |
| 3 | November 3, 2026 | [[Iteration 3 – Summary]] | [[Iteration 3 – Sign-Off]] |
| 4 | November 17, 2026 | [[Iteration 4 – Summary]] | [[Iteration 4 – Sign-Off]] |

## Stories

Release 1 delivered 20 user stories: 1 in Iteration 2, 8 in Iteration 3 and 11 in Iteration 4. All 20 are closed with code on `main`, were approved verbally by B.A.D.R. at the November 11, 2026 meeting, where the team went through all the user stories, and carry the `signed-off` label. The full backlog is on [[User Stories]].

## Known limitations

- Households can't browse or reserve in a running instance until US-93; no "my reservations" screen or cancel.
- Staff two-factor sign-in ([US-09](https://github.com/B-A-D-R-SL/iris/issues/436)) and metadata removal for notice photos ([US-21](https://github.com/B-A-D-R-SL/iris/issues/473)) are Release 2 work; Release 1 uses only fictional data ([[Security]]).
- No end-to-end or whole-system load tests yet ([[Iteration 4 – Unit Testing]]).
- The time-to-post usability pilot has not been run ([[Pilot Usability Testing]]).
