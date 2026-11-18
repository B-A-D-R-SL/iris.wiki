**Release 2** · Iteration 5, November 18 to December 1, 2026 · Whole team

**Goal:** a light iteration. Link walk-in households to their accounts so they can browse and reserve (US-93), fix one small walk-in issue (FIX-27), and close the loose ends left from Release 1. The larger Release 2 work (testing, security, online registration and the usability pilot) is planned for Iteration 7, December 16, 2026 to January 19, 2027, the longest iteration of the release ([Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)).

This plan was written on November 17, 2026 from the milestone, the open issues, [[Iteration 4 – Retrospective]] and [[Iteration 4 – Stakeholder Review]]. 
## In the milestone

Points, priority, risk and suggested owner come from each issue.

| Order | Item | Points | Owner | Priority | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704), with tasks [#705](https://github.com/B-A-D-R-SL/iris/issues/705) to [#709](https://github.com/B-A-D-R-SL/iris/issues/709) | 5 | @MassPaol | Must | High |
| 2 | [FIX-27 Walk-in members: correct another adult's details after their notice is recorded](https://github.com/B-A-D-R-SL/iris/issues/666) | 2 | Not assigned (suggested: Massimo Paolini) | Should | Low |

US-93 goes first: its risk is high (a wrong link would show one household's file to someone else), and the household flows of Release 1 depend on it.

## Small tasks (no story points)

| Task | Owner | By |
| --- | --- | --- |
| Open issues for B.A.D.R.'s November 11 requests (SMS notifications; partner and funder logos) and record the decision on each ([[Iteration 4 – Stakeholder Review]]) | Iteration 5 planning meeting | November 2026 |
| Follow up on B.A.D.R.'s Microsoft case for its nonprofit grant (opened by B.A.D.R. with @ammarranko's help on November 14, severity C, no reply on November 17). The goal is staging on B.A.D.R.'s own subscription; the grant is not in question, only Microsoft's validation. An answer is expected very soon. Azure for Students is still blocked; the worst-case fallback, to be discussed at Iteration 6 only if there is still no answer, is a larger paid database on the student subscription, which would use the 100 USD credit much faster. There is no rush: the deployment code and scripts are ready, so deploying only needs the subscription purchased and set up, with no code changes or only a few small ones ([[Deployment Plan]]) | @ammarranko, @DaniK1001 (SET-17 owners) | December 1, 2026 |
| Fix the two weak tests found in the Release 1 audit ([[Iteration 4 – Unit Testing]]) | To assign | December 1, 2026 |
| Iteration 5 pages ([[Release 2 Overview]] lists them) and the stakeholder review below | Whole team | December 1, 2026 |

## Moved to later iterations

| Item | Points | Planned for | Why it matters |
| --- | --- | --- | --- |
| Staging deployment and its first record on [[Deployment Records]] (a new task: [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed; learning spike [#723](https://github.com/B-A-D-R-SL/iris/issues/723)) | To estimate | Once B.A.D.R.'s grant comes through, or the team agrees on the worst-case fallback (Iteration 6 or 7) | No hosted instance for B.A.D.R. to try until then |
| Time-to-post usability pilot with three participants ([[Pilot Usability Testing]]; a new task is needed, [#496](https://github.com/B-A-D-R-SL/iris/issues/496) is closed) | To estimate | Iteration 7 | First evidence from real use |
| [SET-20 End-to-end test harness](https://github.com/B-A-D-R-SL/iris/issues/411) | 5 | Iteration 7 | Flows across the frontend and the API aren't tested together |
| [US-09 Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues/436) | 3 | Iteration 7 | Needed before real household data enters Iris |
| [US-21 Upload notices of assessment](https://github.com/B-A-D-R-SL/iris/issues/473), which removes notice-photo metadata (SEC-06) | 3 | Iteration 7 | Same |
| [FIX-28 Split the screens still over the size limits](https://github.com/B-A-D-R-SL/iris/issues/694) | Not estimated | Iteration 7 (milestone moved on November 17) | Functions over 50 lines and complexity over 15 in the frontend |
| [SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417) | 3 | Iteration 7 or 8 | Only search has a load test today |

## Points against velocity

| | Points |
| --- | --- |
| Iteration 4 velocity, all items | 135 |
| Iteration 4 velocity, user stories only | 43 |
| Iteration 5 plan | 7 |

Iteration 5 is deliberately small: 7 points against 135 in Iteration 4.

## Stakeholder review

Hold the Iteration 5 review with B.A.D.R. by December 1, 2026: show a household browsing and reserving after US-93 (locally, since staging isn't running yet), and record the sign-off on the day.

## Looking ahead

- **Iteration 6** (December 2 to 15, 2026, [milestone 36](https://github.com/B-A-D-R-SL/iris/milestone/36)): whatever Iteration 5 doesn't finish, and the staging deployment if a subscription can host it by then. The milestone has no issues yet.
- **Iteration 7** (December 16, 2026 to January 19, 2027, [milestone 37](https://github.com/B-A-D-R-SL/iris/milestone/37)): most of Release 2. The items moved above, then online registration with AI reading ([US-21](https://github.com/B-A-D-R-SL/iris/issues/473), [US-22](https://github.com/B-A-D-R-SL/iris/issues/474)), priority tiers and strikes, the review queue and privacy rights ([[Release 2 Overview]]).

The team picks the Iteration 6 and 7 work at their planning meetings, after the Iteration 5 review.
