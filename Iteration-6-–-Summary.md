**Release 2** · December 2 to 15, 2026 · Whole team

**Goal:** a second light iteration, during final exams. Take the first step of online registration (US-02), complete the reservation flow (QR code, cancelling, reminders, closing after the pickup window), and show households the status of their file. Every item depends only on closed work ([[Release 2 – Plan]], [Iteration 6 milestone](https://github.com/B-A-D-R-SL/iris/milestone/36)).

## Delivered

Points come from each issue, and from the project board for FIX-28. Owners are the issue's assignees. Sub-tasks (`T-xx`) are counted in their story, as on [[Iteration 5 – Summary]].

### User stories

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [US-02 Create a household account](https://github.com/B-A-D-R-SL/iris/issues/426) | 3 | @MassPaol | [#811](https://github.com/B-A-D-R-SL/iris/pull/811) |
| [US-06 Store manager invites store staff](https://github.com/B-A-D-R-SL/iris/issues/433) | 2 | @leonlolleonlol | [#828](https://github.com/B-A-D-R-SL/iris/pull/828) |
| [US-27 Status and expiry on the home screen](https://github.com/B-A-D-R-SL/iris/issues/482) | 2 | @VladShteren | [#827](https://github.com/B-A-D-R-SL/iris/pull/827) |
| [US-28 Expired files limited automatically](https://github.com/B-A-D-R-SL/iris/issues/483) | 2 | @Lemonada10 | [#835](https://github.com/B-A-D-R-SL/iris/pull/835), [#839](https://github.com/B-A-D-R-SL/iris/pull/839) |
| [US-42 QR code and confirmation email](https://github.com/B-A-D-R-SL/iris/issues/518) | 2 | @Anthony4044 | [#829](https://github.com/B-A-D-R-SL/iris/pull/829) |
| [US-43 Cancel a reservation](https://github.com/B-A-D-R-SL/iris/issues/519) | 2 | @RyanCheung03 | [#838](https://github.com/B-A-D-R-SL/iris/pull/838) |
| [US-46 Close reservations when the window ends](https://github.com/B-A-D-R-SL/iris/issues/525) | 3 | @markantoun0 | [#832](https://github.com/B-A-D-R-SL/iris/pull/832) |
| [US-58 Pickup window reminder](https://github.com/B-A-D-R-SL/iris/issues/542) | 2 | @DaniK1001 | [#816](https://github.com/B-A-D-R-SL/iris/pull/816) |
| [US-61 Failed emails listed for staff](https://github.com/B-A-D-R-SL/iris/issues/545) | 2 | @Reuven01 | [#836](https://github.com/B-A-D-R-SL/iris/pull/836) |
| **Stories** | **20** | | |

### Fixes

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [FIX-28 Split the screens still over the size limits](https://github.com/B-A-D-R-SL/iris/issues/694) | 2 | @ammarranko | [#817](https://github.com/B-A-D-R-SL/iris/pull/817) |
| [FIX-37 Clear the dependency audit failures on main and keep Dependabot's frontend lockfiles valid](https://github.com/B-A-D-R-SL/iris/issues/812) | 1 | @ammarranko | [#813](https://github.com/B-A-D-R-SL/iris/pull/813) |
| **Fixes** | **3** | | |

**Total closed: 11 items, 23 points.**

All 21 issues of the milestone are closed. FIX-37 was not in the plan: it was added on December 5, because the dependency audit was failing on every pull request. The strike for a missed pickup, which was a criterion of US-46, [moved to US-54](https://github.com/B-A-D-R-SL/iris/issues/525#issuecomment-7752848021) in Iteration 8, because it needs the priority module.

## In numbers

- 20 pull requests merged between December 2 and 15, 2026: 12 for the items above, and 8 dependency updates from Dependabot, all on December 5.
- 23 points closed for 22 committed: the 22 planned points and FIX-37 ([[Release 2 – Plan]]).
- 6,042 automated tests passing in [CI run 49720630785](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785) on `main` (commit [`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27), December 16, 2026, 04:44 UTC), all jobs green: 4,680 backend, 1,353 frontend and 9 API generation ([[Iteration 6 – Unit Testing]]).
- Coverage in that run: backend 96.74% (minimum 70%), frontend statements 95.91% ([[Iteration 6 – Test Code Coverage]]).
- Velocity: 36 points in Iteration 2, 49 in Iteration 3, 137 in Iteration 4, 22 in Iteration 5, 23 in Iteration 6.

## Release 2 status

| Iteration | Committed points | Closed points |
| --- | --- | --- |
| 5 | 22 | 22 |
| 6 | 22 | 23 |

- **Online registration has started.** A household can create its account and confirm its email (US-02). The application form, the consent step and the upload of notices are Iteration 7 stories.
- **The reservation flow is complete on the household side:** reserve, receive the code and a QR code, get a reminder, cancel, and see the reservation closed after the window. The "Renew" button of the home screen is shown but disabled until the renewal flow exists ([US-30](https://github.com/B-A-D-R-SL/iris/issues/485), tentatively in Release 3).
- **Staging is not deployed.** The choice of an Azure subscription, planned for December 2, is not recorded. It is now [T-00.37.1](https://github.com/B-A-D-R-SL/iris/issues/846) (January 6, 2027), followed by the first deployment, [T-00.37.2](https://github.com/B-A-D-R-SL/iris/issues/847) (January 9, 2027).
- **Next:** Iteration 7, December 16, 2026 to January 19, 2027 ([milestone 37](https://github.com/B-A-D-R-SL/iris/milestone/37), [tracking issue #894](https://github.com/B-A-D-R-SL/iris/issues/894)).

## More on this iteration

- [[Release 2 – Plan]]
- [[Iteration 6 – Stakeholder Review]]
- [[Iteration 6 – Sign-Off]]
- [[Iteration 6 – Retrospective]]
- [[Iteration 6 – Unit Testing]]
- [[Iteration 6 – Test Code Coverage]]
- [[Iteration 6 – Bug Report]]
- [[Iteration 6 – Refactoring Report]]
- [[Iteration 6 – Code Review Report]]
- [[Iteration 6 – AI Usage]]
