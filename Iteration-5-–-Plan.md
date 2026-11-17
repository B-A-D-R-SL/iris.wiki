**Release 2** · Iteration 5, November 18 to December 1, 2026 · Whole team

**Goal:** make Release 1 usable outside the tests. Link walk-in households to their accounts so they can browse and reserve, get staging running, and run the first usability pilot. Then close the testing and security gaps left from Release 1 ([Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)).

This plan was written on November 17, 2026 from the milestone, the open issues, [[Iteration 4 – Retrospective]] and [[Iteration 4 – Stakeholder Review]]. The team confirms it, assigns owners and adds the proposed items to the milestone at the Iteration 5 planning meeting.

## Remaining risks

| Risk | Why it matters | Covered by |
| --- | --- | --- |
| Households can't use Iris | Browse and reserve work only in tests: an approved walk-in household's account is not linked to its file | US-93 (in the milestone) |
| Staging is not deployed | No hosted instance for B.A.D.R. to try, no deployment record, no live trial. Blocked by the Azure subscription ([[Deployment Plan]]) | Staging activation (proposed) |
| No evidence from real use | The time-to-post pilot was prepared but not run | Usability pilot (proposed) |
| No end-to-end or system load tests | Flows across the frontend and the API are not tested together | SET-20, SET-26 (proposed) |
| Staff sign in without two-factor | Acceptable only while staff see fictional data; must be done before the Release 2 pilot with real households | US-09 (proposed) |
| Notice photos keep their metadata | Same: acceptable only with fictional notices | US-21 (proposed) |
| Code-structure findings | Functions over 50 lines and complexity over 15 in the frontend; a member edit that fails after a notice is recorded | FIX-28, FIX-27 (in the milestone) |
| B.A.D.R.'s November 11 requests have no issue | SMS notifications, partner and funder logos | Issues to open (proposed) |

## In the milestone

Points, priority, risk and suggested owner come from each issue.

| Priority order | Item | Points | Owner | Priority | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [US-93 Link a walk-in household to its Iris account](https://github.com/B-A-D-R-SL/iris/issues/704), with tasks [#705](https://github.com/B-A-D-R-SL/iris/issues/705) to [#709](https://github.com/B-A-D-R-SL/iris/issues/709) | 5 | @MassPaol | Must | High |
| 7 | [FIX-27 Walk-in members: correct another adult's details after their notice is recorded](https://github.com/B-A-D-R-SL/iris/issues/666) | 2 | Not assigned (suggested: Massimo Paolini) | Should | Low |
| 8 | [FIX-28 Split the screens still over the size limits](https://github.com/B-A-D-R-SL/iris/issues/694) | Not estimated | Not assigned | Not set | Not set |

US-93 goes first: its risk is high (a wrong link would show one household's file to someone else), and the household flows of Release 1 depend on it.

## Proposed additions

| Priority order | Item | Points | Proposed owner | Priority | Risk |
| --- | --- | --- | --- | --- | --- |
| 2 | Staging activation: decide subscription, region and database, run the first deployment, record it on [[Deployment Records]]. No open issue: [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed; a new task is needed. Related learning spike: [#723](https://github.com/B-A-D-R-SL/iris/issues/723) | To estimate | @ammarranko, @DaniK1001 (SET-17 owners) | Must | High (depends on Microsoft) |
| 3 | Time-to-post usability pilot with three participants ([[Pilot Usability Testing]]). No open issue: [#496](https://github.com/B-A-D-R-SL/iris/issues/496) was closed when the protocol was ready; a new task is needed | To estimate | To assign | Must | Low |
| 4 | [SET-20 End-to-end test harness](https://github.com/B-A-D-R-SL/iris/issues/411) | 5 | @ammarranko, @VladShteren (named in the November 10 minutes) | Must | Not stated |
| 5 | [US-09 Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues/436) | 3 | To assign | Must | Medium |
| 6 | [US-21 Upload notices of assessment](https://github.com/B-A-D-R-SL/iris/issues/473), which removes notice-photo metadata (SEC-06) | 3 | To assign | Must | Medium |
| 9 | [SET-26 Load test](https://github.com/B-A-D-R-SL/iris/issues/417) | 3 | To assign | Must | Not stated |
| 10 | Open issues for SMS notifications and the partner and funder logo section; record the decision on each ([[Iteration 4 – Stakeholder Review]]) | — | Iteration 5 planning meeting | — | — |
| 11 | Fix the two weak tests found in the Release 1 audit ([[Iteration 4 – Unit Testing]]) | To estimate | To assign | Should | Low |

If [FIX-32](https://github.com/B-A-D-R-SL/iris/issues/739) or [FIX-33](https://github.com/B-A-D-R-SL/iris/issues/740), opened on November 17, are not closed with Release 1, they move here.

## Points against velocity

| | Points |
| --- | --- |
| Iteration 4 velocity, all items | 130 |
| Iteration 4 velocity, user stories only | 43 |
| Iteration 5 milestone today (FIX-28 not estimated) | 7 |
| Milestone plus the estimated proposals (SET-20, US-09, US-21, SET-26) | 21 |

The plan is well under Iteration 4's velocity. Staging activation, the pilot and FIX-28 still need estimates, and staging depends on Microsoft, not on the team's time. The rest of the capacity goes to Release 2 stories chosen at the planning meeting (see Iteration 6 below).

## Stakeholder review

Hold the Iteration 5 review with B.A.D.R. by December 1, 2026: show a household browsing and reserving after US-93, on staging if it is running, and record the sign-off on the day.

## Looking ahead: Iteration 6

Iteration 6 runs December 2 to 15, 2026 ([milestone 36](https://github.com/B-A-D-R-SL/iris/milestone/36)). On November 17 the milestone has no issues. Candidates, from [[Release 2 Overview]]:

- Online registration with AI reading: [US-21](https://github.com/B-A-D-R-SL/iris/issues/473) if not done in Iteration 5, and [US-22 AI reads the notice of assessment](https://github.com/B-A-D-R-SL/iris/issues/474).
- Priority tiers and strikes, the review queue and privacy rights.
- Whatever Iteration 5 does not finish, starting with staging if Microsoft has not answered.

The team picks these at the Iteration 6 planning meeting, after the Iteration 5 review.
