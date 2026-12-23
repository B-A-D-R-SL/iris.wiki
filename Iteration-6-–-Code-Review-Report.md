Code reviews of the 12 feature and fix pull requests merged during Iteration 6 (December 2 to 15, 2026). Written on December 23, 2026 from the review history on GitHub. The rules are on [[Pull Request & Code Review Process]].

The 8 dependency updates opened by Dependabot and merged on December 5 are not counted here (see "What did not follow the process").

## In numbers

| Measure | Iteration 5 | Iteration 6 |
| --- | --- | --- |
| Pull requests reviewed by a teammate before merge | 11 of 11 | 11 of 12 |
| Reviews with technical content: a question, a requested change, or what was checked | 9 of 11 (82%) | 11 of 12 (92%) |
| Reviews that led to changes in the pull request | 8 of 11 | 8 of 12 |
| Teammate's approval covers the last commit | 9 of 11 | 10 of 12 |
| Comments on lines of code, from teammates | 24 | 35 |
| Comments on lines of code, from CodeRabbit | 44 | 77 |
| Time from opening to the first teammate review (median) | 4.7 hours | 2.5 hours |
| Time from opening to merge (median) | 9.4 hours | 17.2 hours |
| Merge method | Merge commits only | Merge commits only |

CodeRabbit reviewed the pull requests too, but its comments and approvals don't count as a teammate's review. The values of Iteration 5 are from [[Iteration 5 – Code Review Report]].

## Reviews by pull request

| Pull request | Reviewer | What the review raised or checked | Result |
| --- | --- | --- | --- |
| [#811](https://github.com/B-A-D-R-SL/iris/pull/811) US-02 | @ammarranko | [Four points](https://github.com/B-A-D-R-SL/iris/pull/811#pullrequestreview-6200961135): invitations that anyone could block, accounts trusted by default, no message when the email already has an account, response time that reveals accounts | Changed, then approved |
| [#813](https://github.com/B-A-D-R-SL/iris/pull/813) FIX-37 | None | CodeRabbit only | Merged 25 minutes after opening |
| [#816](https://github.com/B-A-D-R-SL/iris/pull/816) US-58 | @ammarranko | [Four points](https://github.com/B-A-D-R-SL/iris/pull/816#pullrequestreview-6213139868): reminder without the store or the time, needless checks every minute, cleanup that depends on another module, working notes left in the repository | Changed, then approved |
| [#817](https://github.com/B-A-D-R-SL/iris/pull/817) FIX-28 | @MassPaol | [Compared each split screen with the original](https://github.com/B-A-D-R-SL/iris/pull/817#pullrequestreview-6212498257) and changed the code to see the new tests fail; found a limit written in the screen and missing AI declarations | Changed, then approved |
| [#827](https://github.com/B-A-D-R-SL/iris/pull/827) US-27 | @Reuven01 | [Home screen not refreshed when a renewal rule comes into force](https://github.com/B-A-D-R-SL/iris/pull/827#discussion_r4835542928) | Changed after the review (see below) |
| [#828](https://github.com/B-A-D-R-SL/iris/pull/828) US-06 | @ammarranko | [13 comments, 4 of them major](https://github.com/B-A-D-R-SL/iris/pull/828#pullrequestreview-6316607399): removal that disables the account for good, invitations that can't be seen or cancelled, success shown when the email failed | Changed, then approved |
| [#829](https://github.com/B-A-D-R-SL/iris/pull/829) US-42 | @Lemonada10 | [Checked what the tests cover](https://github.com/B-A-D-R-SL/iris/pull/829#pullrequestreview-6321404452): reading the QR code, the email in both languages, the clock change, every role that can't reserve | Approved |
| [#832](https://github.com/B-A-D-R-SL/iris/pull/832) US-46 | @DaniK1001 | [Ran the 17 new tests](https://github.com/B-A-D-R-SL/iris/pull/832#pullrequestreview-6324243385) and two more checks: jobs that pile up in the queue, test data left behind | Changed, then approved |
| [#835](https://github.com/B-A-D-R-SL/iris/pull/835) US-28 | @ammarranko | [Read the test against the code it runs](https://github.com/B-A-D-R-SL/iris/pull/835#pullrequestreview-6361843181), boundary by boundary | Approved |
| [#836](https://github.com/B-A-D-R-SL/iris/pull/836) US-61 | @DaniK1001 | [Five points](https://github.com/B-A-D-R-SL/iris/pull/836#pullrequestreview-6344482372), each one reproduced: lost reports, email sent twice, server error, addresses kept in the browser's cache, blank recipient | Changed, then approved |
| [#838](https://github.com/B-A-D-R-SL/iris/pull/838) US-43 | @DaniK1001 | [Four points](https://github.com/B-A-D-R-SL/iris/pull/838#pullrequestreview-6363438378), reproduced with tests: code still shown, wrong offer to cancel, false confirmation, test that could pass by accident | Changed, then approved |
| [#839](https://github.com/B-A-D-R-SL/iris/pull/839) US-28 | @markantoun0 | [Compared it with #835](https://github.com/B-A-D-R-SL/iris/pull/839#pullrequestreview-6364863704) and checked that the nightly job and its tests cover the story | Approved |

The defects these reviews found are listed on [[Iteration 6 – Bug Report]].

## What did not follow the process

- **Merged without a teammate's review.** [#813](https://github.com/B-A-D-R-SL/iris/pull/813) repaired `main`, which was blocking every pull request, and was merged after CodeRabbit's review only. The 8 Dependabot updates ([#725](https://github.com/B-A-D-R-SL/iris/pull/725), [#726](https://github.com/B-A-D-R-SL/iris/pull/726), [#727](https://github.com/B-A-D-R-SL/iris/pull/727), [#728](https://github.com/B-A-D-R-SL/iris/pull/728), [#729](https://github.com/B-A-D-R-SL/iris/pull/729), [#734](https://github.com/B-A-D-R-SL/iris/pull/734), [#814](https://github.com/B-A-D-R-SL/iris/pull/814), [#815](https://github.com/B-A-D-R-SL/iris/pull/815)) were merged without an approval.
- **Approval after the last push.** On [#827](https://github.com/B-A-D-R-SL/iris/pull/827), the change asked for by the review was pushed after it, which dismissed the approval. CodeRabbit's approval was then the last one before merge.
- **The reviewer also wrote code.** On [#836](https://github.com/B-A-D-R-SL/iris/pull/836), the reviewer pushed the last fix ([`8303f55`](https://github.com/B-A-D-R-SL/iris/commit/8303f55)) and [explained it](https://github.com/B-A-D-R-SL/iris/pull/836#issuecomment-7753208853). Nobody else reviewed that commit.
- **Comments without an answer.** Three CodeRabbit comments on [#832](https://github.com/B-A-D-R-SL/iris/pull/832) were closed without a reply, and the defects they describe are still on `main` ([[Iteration 6 – Bug Report]]).

## Progress on the points of Iteration 5

| Point | Iteration 6 |
| --- | --- |
| General approvals that don't say what was checked | None |
| Merged with a failing check | None. On [#813](https://github.com/B-A-D-R-SL/iris/pull/813) the SonarQube check was cancelled |
| Approval dismissed by a later push | 1 pull request, against 2 |
