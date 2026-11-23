**Release 2** · Iteration 5, November 18 to December 1, 2026 · Whole team

**Goal:** a light iteration. Link walk-in households to their accounts so they can browse and reserve (US-93), fix one small walk-in issue (FIX-27), give every other team member one small story or fix, and close the loose ends left from Release 1. The larger Release 2 work (testing, security and online registration) is planned for Iteration 7, December 16, 2026 to January 19, 2027, the longest iteration of the release, and Iteration 8 ([[Release 2 – Plan]]; [Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)).

This plan was written on November 17, 2026 from the milestone, the open issues, [[Iteration 4 – Retrospective]] and [[Iteration 4 – Stakeholder Review]], and updated on November 23, 2026, when items 3 to 10 were added, FIX-27 was assigned and the later iterations were aligned with [[Release 2 – Plan]]; FIX-36 (item 11) brings the repository docs in line with it.

## In the milestone

Points, priority and risk come from each issue; the owner is the assignee.

| Order | Item | Points | Owner | Priority | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704), with tasks [#705](https://github.com/B-A-D-R-SL/iris/issues/705) to [#709](https://github.com/B-A-D-R-SL/iris/issues/709) | 5 | @MassPaol | Must | High |
| 2 | [FIX-27 Walk-in members: correct another adult's details after their notice is recorded](https://github.com/B-A-D-R-SL/iris/issues/666) | 2 | @VladShteren | Should | Low |
| 3 | [US-03 Reset a forgotten password](https://github.com/B-A-D-R-SL/iris/issues/427), with unit-tests task [#752](https://github.com/B-A-D-R-SL/iris/issues/752) | 1 | @DaniK1001 | Must | Low |
| 4 | [US-08 Choose French or English](https://github.com/B-A-D-R-SL/iris/issues/435), with unit-tests task [#751](https://github.com/B-A-D-R-SL/iris/issues/751) | 2 | @ammarranko | Must | Low |
| 5 | [US-48 Pickup history](https://github.com/B-A-D-R-SL/iris/issues/527), with unit-tests task [#754](https://github.com/B-A-D-R-SL/iris/issues/754) | 2 | @Anthony4044 | Must | Low |
| 6 | [US-59 No sensitive details in emails](https://github.com/B-A-D-R-SL/iris/issues/543), with unit-tests task [#757](https://github.com/B-A-D-R-SL/iris/issues/757) | 2 | @Lemonada10 | Must | Low |
| 7 | [US-73 Plain-language privacy page](https://github.com/B-A-D-R-SL/iris/issues/566), with unit-tests task [#756](https://github.com/B-A-D-R-SL/iris/issues/756) | 2 | @markantoun0 | Must | Low |
| 8 | [US-15 Store manager edits store details](https://github.com/B-A-D-R-SL/iris/issues/455), with unit-tests task [#753](https://github.com/B-A-D-R-SL/iris/issues/753) | 2 | @leonlolleonlol | Should | Low |
| 9 | [US-40 Estimated value per listing](https://github.com/B-A-D-R-SL/iris/issues/511), with unit-tests task [#755](https://github.com/B-A-D-R-SL/iris/issues/755) | 2 | @RyanCheung03 | Should | Low |
| 10 | [FIX-35 Split PartnerApply and PartnerApplications under the size limits](https://github.com/B-A-D-R-SL/iris/issues/758), part of FIX-28 | 1 | @Reuven01 | Should | Low |
| 11 | [FIX-36 Align the repository docs with the tentative Release 2 deployment target](https://github.com/B-A-D-R-SL/iris/issues/759), PR [#774](https://github.com/B-A-D-R-SL/iris/pull/774) | 1 | @MassPaol | Should | Low |

US-93 goes first: its risk is high (a wrong link would show one household's file to someone else), and the household flows of Release 1 depend on it.

Items 3 to 10 were chosen on November 23 to fit the winter break: each is 1 or 2 points, depends only on closed work, and builds on code that already exists (for example the language switch, the password-reset email, the store form and the category default values). Each person owns one item, and the stories are ordered Must before Should. Pair partners review each other's pull requests.

## Small tasks (no story points)

| Task | Owner | By |
| --- | --- | --- |
| Follow up on B.A.D.R.'s Microsoft case for its nonprofit grant (opened by B.A.D.R. with @ammarranko's help on November 14, severity C, no reply on November 17). The goal is staging on B.A.D.R.'s own subscription; the grant is not in question, only Microsoft's validation. Azure for Students is still blocked; if there is still no answer by Iteration 6, the fallback is a larger paid database on the student subscription, which would use the 100 USD credit much faster. There is no rush: the deployment code and scripts are ready, so deploying only needs the subscription purchased and set up, with no code changes or only a few small ones ([[Deployment Plan]]) | @ammarranko, @DaniK1001 (SET-17 owners) | December 1, 2026 |
| Fix the two weak tests found in the Release 1 audit ([[Iteration 4 – Unit Testing]]) | To assign | December 1, 2026 |
| Iteration 5 pages ([[Release 2 Overview]] lists them) and the stakeholder review below | Whole team | December 1, 2026 |

## Moved to later iterations

| Item | Points | Planned for | Why it matters |
| --- | --- | --- | --- |
| Staging deployment and its first record on [[Deployment Records]] (a new task: [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed; learning spike [#723](https://github.com/B-A-D-R-SL/iris/issues/723)) | 3 (estimate) | Iteration 7 (tentative), after the subscription decision on December 2 | No hosted instance for B.A.D.R. to try until then |
| Time-to-post usability pilot with three participants ([[Pilot Usability Testing]]; a new task is needed, [#496](https://github.com/B-A-D-R-SL/iris/issues/496) is closed) | 2 (estimate) | Iteration 8, on the deployed app | First evidence from real use |
| [SET-20 End-to-end test harness](https://github.com/B-A-D-R-SL/iris/issues/411) | 5 | Iteration 7 | Flows across the frontend and the API aren't tested together |
| [US-09 Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues/436) | 3 | Iteration 7 | Needed before real household data enters Iris |
| [US-21 Upload notices of assessment](https://github.com/B-A-D-R-SL/iris/issues/473), which removes notice-photo metadata (SEC-06) | 3 | Iteration 7 | Same |
| [FIX-28 Split the screens still over the size limits](https://github.com/B-A-D-R-SL/iris/issues/694) | 2 (estimate) | Iteration 6 (the rest); the two partner screens were split out as FIX-35 for Iteration 5 | Functions over 50 lines and complexity over 15 in the frontend |
| [SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417) | 3 | Iteration 8, against the deployed app | Only search has a load test today |

## Points against velocity

| | Points |
| --- | --- |
| Iteration 4 velocity, all items | 137 |
| Iteration 4 velocity, user stories only | 43 |
| Iteration 5 plan | 22 |

Iteration 5 is deliberately small: 22 points against 137 in Iteration 4 (7 when it was first planned on November 17).

## Stakeholder review

Hold the Iteration 5 review with B.A.D.R. by December 1, 2026: show a household browsing and reserving after US-93 (locally, since staging isn't running yet), demo whichever of items 3 to 10 are merged, confirm the Release 2 deployment target (a private Azure deployment with fictional data; the pilot with real households moves to Release 3, [[Release 2 – Plan]]), and record the sign-off on the day.

## Looking ahead

- **Iteration 6** (December 2 to 15, 2026, [milestone 36](https://github.com/B-A-D-R-SL/iris/milestone/36)): a light iteration like this one, during final exams, and the choice of Azure subscription on December 2 ([[Release 2 – Plan]]).
- **Iteration 7** (December 16, 2026 to January 19, 2027, [milestone 37](https://github.com/B-A-D-R-SL/iris/milestone/37)): most of Release 2: online registration with AI reading, the review queue, priority tiers, two-factor sign-in, end-to-end tests and the first private deployment on Azure. Iteration 8 (January 20 to February 5, 2027) adds automatic approval and strikes, then deploys and tags Release 2 ([[Release 2 – Plan]]).

[[Release 2 – Plan]] has the proposed items; the team confirms each iteration's items at its planning meeting, after the Iteration 5 review.
