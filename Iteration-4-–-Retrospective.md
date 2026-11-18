**Release 1** · Iteration 4, November 4 to 17, 2026

> This page was compiled on November 17, 2026 from the [[Meeting Minutes]] and the GitHub history (issues, pull requests, reviews and CI runs), and was reviewed by the team in a meeting. Every point links to its evidence.

The Iteration 3 actions are on [[Iteration 3 – Retrospective]]. The delivered work is on [[Iteration 4 – Summary]].

## What went well

| Point | Evidence |
| --- | --- |
| Every planned story was finished. All 11 user stories closed with code on `main`, and 130 of 136 planned points closed. | [[Iteration 4 – Summary]] |
| The code-quality audit of November 3 became tracked work. 29 FIX tasks (65 points) were opened as issues against the rubric and closed with pull requests or wiki revisions. | [FIX-01](https://github.com/B-A-D-R-SL/iris/issues/627) to [FIX-31](https://github.com/B-A-D-R-SL/iris/issues/717) |
| Testing grew with the code. 1,094 tests at the end of Iteration 3, 4,405 at the end of Iteration 4; backend coverage 96.71%, frontend statements 94.93%. | [[Iteration 4 – Unit Testing]], [CI run 43783513530](https://github.com/B-A-D-R-SL/iris/actions/runs/43783513530) |
| New automatic gates in CI: secret scanning and a ZAP baseline scan, a test that every endpoint denies access by default, Dependabot and dependency audits, a release-image boot check. | [#676](https://github.com/B-A-D-R-SL/iris/pull/676), [#673](https://github.com/B-A-D-R-SL/iris/pull/673), [#724](https://github.com/B-A-D-R-SL/iris/pull/724), [#700](https://github.com/B-A-D-R-SL/iris/pull/700), [[Continuous Integration]] |
| Two Iteration 3 retrospective actions were applied: every pull request into `main` must say `Closes #N`, and a code change needs a test change in the same pull request. The PR policy check enforces both. | [#650](https://github.com/B-A-D-R-SL/iris/pull/650) |
| All pull requests were merged with merge commits; none were squashed or rebased. | [[Pull Request & Code Review Process]] |
| B.A.D.R. saw the app on November 11 and was positive about the design and the work. | [[Iteration 4 – Stakeholder Review]] |

## What didn't go well

| Point | Evidence |
| --- | --- |
| Staging was not deployed. SET-17 merged the workflow and infrastructure code, but the student subscription could not create the PostgreSQL server in any region both Azure policies allow. B.A.D.R., with the help of @ammarranko, escalated to Microsoft for its nonprofit Azure grant. As a result there was no live deployment and no trial on a hosted instance in Release 1. | [Activation update on #700](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431), [[Deployment Plan]] |
| A story gap was found late. Browse (US-36) and reserve (US-41) work in tests, but nothing links an approved walk-in household to its account, so no household can use them in a running instance. US-93 was opened on November 14 to close the gap. This is the problem the Iteration 3 card "Stop treating a story as done as soon as its PR merges" warned about. | [US-93 #704](https://github.com/B-A-D-R-SL/iris/issues/704), [[Iteration 3 – Retrospective]] |
| The coding deadline slipped. The November 10 minutes set Saturday, November 14 as the end of coding; code pull requests still merged on November 15 and 16 (for example [#700](https://github.com/B-A-D-R-SL/iris/pull/700), [#701](https://github.com/B-A-D-R-SL/iris/pull/701), [#710](https://github.com/B-A-D-R-SL/iris/pull/710), [#715](https://github.com/B-A-D-R-SL/iris/pull/715), [#716](https://github.com/B-A-D-R-SL/iris/pull/716), [#724](https://github.com/B-A-D-R-SL/iris/pull/724)). | [[Meeting Minutes]] (November 10) |
| End-to-end tests were planned but not written. The November 10 minutes assigned them to Ammar and Vlad; [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411) is still open with no milestone. | [[Meeting Minutes]] (November 10) |
| CodeRabbit's approval was used as the second review. The November 10 minutes say to use its approval option for the second pass. In six Iteration 4 pull requests a later push dismissed the human approval and CodeRabbit's approval was the last one before merge ([#669](https://github.com/B-A-D-R-SL/iris/pull/669), [#680](https://github.com/B-A-D-R-SL/iris/pull/680), [#681](https://github.com/B-A-D-R-SL/iris/pull/681), [#685](https://github.com/B-A-D-R-SL/iris/pull/685), [#686](https://github.com/B-A-D-R-SL/iris/pull/686), [#693](https://github.com/B-A-D-R-SL/iris/pull/693)). The course rubric does not count bot reviews. Three feature pull requests had no substantive human review before merge ([#657](https://github.com/B-A-D-R-SL/iris/pull/657), [#674](https://github.com/B-A-D-R-SL/iris/pull/674), [#699](https://github.com/B-A-D-R-SL/iris/pull/699)). | Review history of each pull request |
| Sign-off was recorded late. The November 10 minutes planned a document of all user stories for the sponsor to sign. Ten `signed-off` labels were added on November 14 with no record behind them; the B.A.D.R. approval and the other ten labels were recorded on November 17. | [[Iteration 4 – Sign-Off]] |
| Meeting records are thin. The minutes have no attendee lists, and there are no minutes between November 3 and November 10, although weekly meetings were agreed on October 5. | [[Meeting Minutes]] |
| The time-to-post usability check was not run. Its task (#496) was closed on October 30 when the protocol was ready, but the results section of `docs/usability/time-to-post.md` is still empty. | [[Pilot Usability Testing]] |
| B.A.D.R.'s November 11 requests (SMS notifications, a partner and funder logo section) were recorded in the minutes but not turned into issues during the iteration; they were opened on November 17 as [US-94 #747](https://github.com/B-A-D-R-SL/iris/issues/747) and [US-95 #748](https://github.com/B-A-D-R-SL/iris/issues/748). | [[Iteration 4 – Stakeholder Review]] |

## Actions for Iteration 5

| Action | Owner | Due |
| --- | --- | --- |
| Follow up with Microsoft on the Azure subscription; once it is active, decide region and database, run the first staging deployment and record it on [[Deployment Records]] | @ammarranko, @DaniK1001 (SET-17 owners) | Follow-up by December 1, 2026; deployment once the subscription is active |
| Link walk-in households to their accounts (US-93), then demonstrate browse, reserve and pickup end to end on `main` before closing the story | @MassPaol | December 1, 2026 |
| Before closing any story, check the whole flow works on `main`, not only the pull request's tests | Whole team | Every story |
| A teammate approves again after the last push; CodeRabbit's approval does not replace the human review | Whole team | From November 18, 2026 |
| Run the time-to-post pilot with three participants and fill in the results | To assign at the Iteration 7 planning meeting | January 19, 2027 |
| Build the end-to-end harness (SET-20 #411) and decide on the load test (SET-26 #417); both are planned for Iteration 7 on [[Iteration 5 – Plan]] | Owners chosen at the Iteration 7 planning meeting | January 19, 2027 |
| Write minutes for every weekly meeting, with attendees | Note-taker of each meeting | Every meeting |
| Open issues for B.A.D.R.'s November 11 requests and record the decision on each | Iteration 5 planning meeting | November 2026 |
| Hold the Iteration 5 stakeholder review and record its sign-off on the day | @ammarranko (B.A.D.R. contact in Iteration 3) | December 1, 2026 |

The full plan is on [[Iteration 5 – Plan]].
