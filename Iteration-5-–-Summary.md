**Release 2** · November 18 to December 1, 2026 · Whole team

**Goal:** a light iteration at the end of the fall term. Link walk-in households to their accounts so they can browse and reserve (US-93), fix one small walk-in issue (FIX-27), give every other team member one small story or fix, and close the loose ends left from Release 1 ([[Iteration 5 – Plan]], [Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)).

## Delivered

Points come from each issue. Owners are the issue's assignees. Sub-tasks (`T-xx`) are counted in their story, as on [[Iteration 4 – Summary]].

### User stories

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [US-03 Reset a forgotten password](https://github.com/B-A-D-R-SL/iris/issues/427) | 1 | @DaniK1001 | [#803](https://github.com/B-A-D-R-SL/iris/pull/803) |
| [US-08 Choose French or English](https://github.com/B-A-D-R-SL/iris/issues/435) | 2 | @ammarranko | [#800](https://github.com/B-A-D-R-SL/iris/pull/800) |
| [US-15 Store manager edits store details](https://github.com/B-A-D-R-SL/iris/issues/455) | 2 | @leonlolleonlol | [#804](https://github.com/B-A-D-R-SL/iris/pull/804) |
| [US-40 Estimated value per listing](https://github.com/B-A-D-R-SL/iris/issues/511) | 2 | @RyanCheung03 | [#808](https://github.com/B-A-D-R-SL/iris/pull/808) |
| [US-48 Pickup history](https://github.com/B-A-D-R-SL/iris/issues/527) | 2 | @Anthony4044 | [#801](https://github.com/B-A-D-R-SL/iris/pull/801) |
| [US-59 No sensitive details in emails](https://github.com/B-A-D-R-SL/iris/issues/543) | 2 | @Lemonada10 | [#802](https://github.com/B-A-D-R-SL/iris/pull/802) |
| [US-73 Plain-language privacy page](https://github.com/B-A-D-R-SL/iris/issues/566) | 2 | @markantoun0 | [#805](https://github.com/B-A-D-R-SL/iris/pull/805) |
| [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704) | 5 | @MassPaol | [#798](https://github.com/B-A-D-R-SL/iris/pull/798) |
| **Stories** | **18** | | |

### Fixes

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [FIX-27 Walk-in members: correct another adult's details after their notice is recorded](https://github.com/B-A-D-R-SL/iris/issues/666) | 2 | @VladShteren | [#799](https://github.com/B-A-D-R-SL/iris/pull/799) |
| [FIX-35 Split PartnerApply and PartnerApplications under the size limits](https://github.com/B-A-D-R-SL/iris/issues/758) | 1 | @Reuven01 | [#809](https://github.com/B-A-D-R-SL/iris/pull/809) |
| [FIX-36 Align the repository docs with the tentative Release 2 deployment target](https://github.com/B-A-D-R-SL/iris/issues/759) | 1 | @MassPaol | [#774](https://github.com/B-A-D-R-SL/iris/pull/774) |
| **Fixes** | **4** | | |

**Total closed: 11 items, 22 points.**

All 23 issues of the milestone are closed: the 11 items above and the 12 tasks of their stories.

## In numbers

- 12 pull requests merged between November 18 and December 1, 2026: one for each item above, and [#749](https://github.com/B-A-D-R-SL/iris/pull/749), which links the Release 1 presentation in the README.
- 22 of 22 committed points closed (100%), including 18 of 18 story points ([[Release 2 – Plan]]).
- 5,225 automated tests passing in [CI run 46813028579](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579) on `main` (commit [`4591c2c`](https://github.com/B-A-D-R-SL/iris/commit/4591c2c), December 2, 2026, 04:52 UTC): 4,058 backend, 1,158 frontend and 9 API generation ([[Iteration 5 – Unit Testing]]). The run itself is red: after its tests, the `frontend` job stopped at the dependency audit because of two new advisories for react-router ([[Iteration 5 – Bug Report]]).
- Coverage in that run: backend 96.96% (minimum 70%), frontend statements 95.43% ([[Iteration 5 – Test Code Coverage]]).
- Velocity: 36 points in Iteration 2, 49 in Iteration 3, 137 in Iteration 4, 22 in Iteration 5. The drop was planned: Iterations 5 and 6 fall at the end of the term and during final exams.

## Release 2 status

- **The gap left at the end of Release 1 is closed.** The account of an approved walk-in household can be linked to its file (US-93), so the household can browse and reserve in a running instance ([[Iteration 4 – Summary]]).
- **Staging is not deployed.** Every `deploy-staging` run was skipped and GitHub records no deployment. The choice of an Azure subscription was planned for December 2 ([[Deployment Plan]]).
- **Two small tasks of the plan were not done.** The two weak tests from the Release 1 audit are unchanged ([[Iteration 5 – Unit Testing]]), and the review with B.A.D.R. was not held ([[Iteration 5 – Stakeholder Review]]).

## More on this iteration

- [[Iteration 5 – Plan]]
- [[Iteration 5 – Stakeholder Review]]
- [[Iteration 5 – Sign-Off]]
- [[Iteration 5 – Retrospective]]
- [[Iteration 5 – Unit Testing]]
- [[Iteration 5 – Test Code Coverage]]
- [[Iteration 5 – Bug Report]]
- [[Iteration 5 – Refactoring Report]]
- [[Iteration 5 – Code Review Report]]
- [[Iteration 5 – AI Usage]]
- [[Iteration 6 – Summary]]
