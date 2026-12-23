**Release 2** · Iteration 5, November 18 to December 1, 2026

> This page was compiled on December 23, 2026 from the GitHub history (issues, pull requests, reviews and CI runs). Every point links to its evidence.

The Iteration 4 actions are on [[Iteration 4 – Retrospective]]. The delivered work is on [[Iteration 5 – Summary]].

## What went well

| Point | Evidence |
| --- | --- |
| Every planned item was finished: 8 stories and 3 fixes, 22 of 22 points, at the end of the fall term. | [[Iteration 5 – Summary]], [milestone 35](https://github.com/B-A-D-R-SL/iris/milestone/35) |
| The riskiest story went first, as planned. US-93 was the first story merged, and it closed the gap found at the end of Release 1: a walk-in household can now use its account to browse and reserve. | [US-93 #704](https://github.com/B-A-D-R-SL/iris/issues/704), [#798](https://github.com/B-A-D-R-SL/iris/pull/798) |
| Small, independent items worked well. Each person had one item that depended only on closed work, and merges were spread over six days instead of piling up at the end. | [[Iteration 5 – Plan]], [[Iteration 5 – Summary]] |
| Reviews found real problems before merge. A teammate reviewed all 11 pull requests, and 8 of the reviews led to changes, for example to a form that could save changes to the wrong store and a reset link that stayed in the browser history. | [#804](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730245164), [#803](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703550331), [[Iteration 5 – Code Review Report]] |
| Tests grew with the code: 820 more than at the end of Iteration 4. Backend coverage went from 96.71% to 96.96%, frontend statements from 94.93% to 95.43%. | [[Iteration 5 – Unit Testing]], [[Iteration 5 – Test Code Coverage]] |
| All pull requests were merged with merge commits; none were squashed or rebased, and nothing was pushed directly to `main`. | [[Pull Request & Code Review Process]] |

## What didn't go well

| Point | Evidence |
| --- | --- |
| The review with B.A.D.R. planned by December 1 was not held. The Release 2 target (a private deployment with fictional data) is still to be confirmed with them. | [[Iteration 5 – Plan]], [[Iteration 5 – Stakeholder Review]] |
| The approval of the stories was recorded late. B.A.D.R. pre-approved them on November 11, but seven of the eight `signed-off` labels were added on December 4, after the iteration. | [[Iteration 5 – Sign-Off]] |
| There are no minutes after November 11, although weekly minutes were an Iteration 4 action. | [[Meeting Minutes]] |
| `main` was red at the end of the iteration. Two new advisories for react-router made the dependency audit fail, and the last two pull requests were merged with a failing `frontend` check. The reason was written on both. The update was tried in FIX-35, then taken out to keep that pull request to its subject. | [Note on #808](https://github.com/B-A-D-R-SL/iris/pull/808#issuecomment-7329283726), [note on #809](https://github.com/B-A-D-R-SL/iris/pull/809#issuecomment-7335321459), [run 46813028579](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579) |
| In two pull requests, a later push dismissed the teammate's approval, and CodeRabbit's approval was the last one before merge. The same happened six times in Iteration 4. | [#799](https://github.com/B-A-D-R-SL/iris/pull/799), [#801](https://github.com/B-A-D-R-SL/iris/pull/801) |
| The two weak tests from the Release 1 audit were not fixed. The task was in the plan without an owner. | [[Iteration 5 – Plan]], [[Iteration 5 – Unit Testing]] |
| The follow-up on B.A.D.R.'s Microsoft case is not recorded, so staging still waits for a subscription. | [[Deployment Plan]] |
| AI usage entries were late. 6 of the 11 were only added on December 23, after the iteration, and 4 of them still have their AI tool to confirm. | [[Iteration 5 – AI Usage]] |

## What happened to the Iteration 4 actions

| Action | Outcome |
| --- | --- |
| Follow up with Microsoft on the Azure subscription, then deploy to staging | No follow-up recorded and no deployment. Now [T-00.37.1](https://github.com/B-A-D-R-SL/iris/issues/846) and [T-00.37.2](https://github.com/B-A-D-R-SL/iris/issues/847) in Iteration 7 |
| Link walk-in households to their accounts (US-93), then demonstrate browse, reserve and pickup on `main` | US-93 is done, with a test that goes from the linked account to a reservation ([`test_linked_holder.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/browse/test_linked_holder.py)). The demonstration is not recorded |
| Before closing a story, check the whole flow on `main` | Not recorded on the issues, so it can't be confirmed |
| A teammate approves again after the last push | Followed in 9 of 11 pull requests |
| Run the time-to-post pilot | Moved to Iteration 8, on the deployed app ([#797](https://github.com/B-A-D-R-SL/iris/issues/797)) |
| End-to-end harness (SET-20) and load test (SET-26) | Planned: [SET-20](https://github.com/B-A-D-R-SL/iris/issues/411) in Iteration 7, [SET-26](https://github.com/B-A-D-R-SL/iris/issues/417) in Iteration 8 |
| Write minutes for every weekly meeting | Not done |
| Open issues for B.A.D.R.'s November 11 requests and decide on each | Done: US-95 is a stretch item of Iteration 8, US-94 moves to Release 3 ([[Release 2 – Plan]]) |
| Hold the Iteration 5 stakeholder review and record its sign-off on the day | Not held. The stories had been pre-approved on November 11 ([[Iteration 5 – Sign-Off]]) |

## What Iteration 6 did about these points

Iteration 6 was already over when this page was written, so this table shows what was done instead of listing new actions. The actions for Iteration 7 are on [[Iteration 6 – Retrospective]].

| Point | Outcome in Iteration 6 |
| --- | --- |
| Red `main` | Fixed on December 5 by [FIX-37](https://github.com/B-A-D-R-SL/iris/issues/812) ([#813](https://github.com/B-A-D-R-SL/iris/pull/813)), which also repaired Dependabot's frontend pull requests |
| Approval after the last push | Followed in 10 of 12 pull requests ([[Iteration 6 – Code Review Report]]) |
| Review with B.A.D.R., minutes | None in Iteration 6 either. The review is planned for January 18 or 19, 2027 ([SET-40 #893](https://github.com/B-A-D-R-SL/iris/issues/893)) |
| Weak tests | Still unchanged |
| Azure subscription | No decision recorded. [T-00.37.1](https://github.com/B-A-D-R-SL/iris/issues/846) is due on January 6, 2027 |
