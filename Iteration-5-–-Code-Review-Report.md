Code reviews of the 11 feature and fix pull requests merged during Iteration 5 (November 18 to December 1, 2026). Written on December 23, 2026 from the review history on GitHub. The rules are on [[Pull Request & Code Review Process]].

[#749](https://github.com/B-A-D-R-SL/iris/pull/749), which only adds a link to the README, was also reviewed by a teammate. It is not counted here.

## In numbers

| Measure | Result |
| --- | --- |
| Pull requests reviewed by a teammate before merge | 11 of 11 |
| Reviews with technical content: a question, a requested change, or what was checked | 9 of 11 (82%) |
| Reviews that led to changes in the pull request | 8 of 11 |
| Teammate's approval covers the last commit | 9 of 11 |
| Comments on lines of code | 24 from teammates, 44 from CodeRabbit |
| Time from opening to the first teammate review (median) | 4.7 hours |
| Time from opening to merge (median) | 9.4 hours |
| Merge method | Merge commits only |

CodeRabbit reviewed the pull requests too, but its comments and approvals don't count as a teammate's review.

## Reviews by pull request

| Pull request | Reviewer | What the review raised or checked | Result |
| --- | --- | --- | --- |
| [#774](https://github.com/B-A-D-R-SL/iris/pull/774) FIX-36 | @ammarranko | [The README pointed to the Release 2 plan without a link](https://github.com/B-A-D-R-SL/iris/pull/774#pullrequestreview-6033635941) | Changed, then approved |
| [#798](https://github.com/B-A-D-R-SL/iris/pull/798) US-93 | @ammarranko | [Four points](https://github.com/B-A-D-R-SL/iris/pull/798#pullrequestreview-6051849990): a success message that stays after an error, the first invitation missing from the audit log, an endpoint name typed as any text, a tool setting unrelated to the story | Three changed, one [answered with a reason](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4690721955), then approved |
| [#799](https://github.com/B-A-D-R-SL/iris/pull/799) FIX-27 | @Anthony4044 | [Unclear "member not found" message](https://github.com/B-A-D-R-SL/iris/pull/799#discussion_r4700003151) | Changed after the approval (see below) |
| [#800](https://github.com/B-A-D-R-SL/iris/pull/800) US-08 | @MassPaol | [Seven points](https://github.com/B-A-D-R-SL/iris/pull/800#pullrequestreview-6067119075): choice lost while the account loads, all failures logged the same way, two lists of languages, error format rebuilt by hand | Changed, then approved |
| [#801](https://github.com/B-A-D-R-SL/iris/pull/801) US-48 | @Lemonada10 | Three points: [repeated or missing reservations between pages](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702759706), [crash on an incomplete answer](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702761831), [wrong count of upcoming reservations](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702769501) | Changed after the approval (see below) |
| [#802](https://github.com/B-A-D-R-SL/iris/pull/802) US-59 | @Anthony4044 | [Ran the 212 tests](https://github.com/B-A-D-R-SL/iris/pull/802#pullrequestreview-6067350048) and put a sensitive field in a template to see them fail | Approved |
| [#803](https://github.com/B-A-D-R-SL/iris/pull/803) US-03 | @ammarranko, @leonlolleonlol | [Reset key left in the browser history, no hourly limit on emails](https://github.com/B-A-D-R-SL/iris/pull/803#pullrequestreview-6068149942); [ended session that could stay on screen](https://github.com/B-A-D-R-SL/iris/pull/803#issuecomment-7208929090), reproduced by the reviewer | Changed, then approved by both |
| [#804](https://github.com/B-A-D-R-SL/iris/pull/804) US-15 | @DaniK1001 | [Five points](https://github.com/B-A-D-R-SL/iris/pull/804#pullrequestreview-6101657166) on saving with outdated data: moved manager, hours changed by an admin, refused access, old fields, skipped timeout | Changed, then approved |
| [#805](https://github.com/B-A-D-R-SL/iris/pull/805) US-73 | @Anthony4044 | General approval | Approved |
| [#808](https://github.com/B-A-D-R-SL/iris/pull/808) US-40 | @Reuven01 | General approval | Approved |
| [#809](https://github.com/B-A-D-R-SL/iris/pull/809) FIX-35 | @DaniK1001 | [Two points](https://github.com/B-A-D-R-SL/iris/pull/809#pullrequestreview-6144403096) on where the API file belongs and how much each component receives | Changed, then approved |

The defects these reviews found are listed on [[Iteration 5 – Bug Report]].

## What did not follow the process

- **Approval after the last push.** On [#799](https://github.com/B-A-D-R-SL/iris/pull/799) and [#801](https://github.com/B-A-D-R-SL/iris/pull/801), the changes asked for by the review were pushed after the approval, which dismissed it. CodeRabbit's approval was then the last one before merge.
- **General approvals.** The approvals of [#805](https://github.com/B-A-D-R-SL/iris/pull/805) and [#808](https://github.com/B-A-D-R-SL/iris/pull/808) don't say what was checked, so they are not counted as technical reviews.
- **Merged with a failing check.** [#808](https://github.com/B-A-D-R-SL/iris/pull/808) and [#809](https://github.com/B-A-D-R-SL/iris/pull/809) were merged while the `frontend` check failed at the dependency audit, which had nothing to do with their changes. The reason is written on each ([#808](https://github.com/B-A-D-R-SL/iris/pull/808#issuecomment-7329283726), [#809](https://github.com/B-A-D-R-SL/iris/pull/809#issuecomment-7335321459)). [#749](https://github.com/B-A-D-R-SL/iris/pull/749) was merged with failing policy checks, also [with a reason](https://github.com/B-A-D-R-SL/iris/pull/749#issuecomment-7032937955).
- **Comments without an answer.** Two CodeRabbit comments on [#805](https://github.com/B-A-D-R-SL/iris/pull/805) have no answer: the [name of the privacy officer](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733109525) and the [retention periods written as fixed text](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733109522).

What Iteration 6 did better or worse: [[Iteration 6 – Code Review Report]].
