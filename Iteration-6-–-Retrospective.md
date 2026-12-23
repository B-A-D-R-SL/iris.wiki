**Release 2** · Iteration 6, December 2 to 15, 2026

> This page was compiled on December 23, 2026 from the GitHub history (issues, pull requests, reviews and CI runs). Every point links to its evidence.

What happened to the Iteration 4 actions and to the points of Iteration 5 is on [[Iteration 5 – Retrospective]]. The delivered work is on [[Iteration 6 – Summary]].

## What went well

| Point | Evidence |
| --- | --- |
| Everything planned was finished during final exams: 9 stories and 2 fixes, 23 points for 22 committed. | [[Iteration 6 – Summary]], [milestone 36](https://github.com/B-A-D-R-SL/iris/milestone/36) |
| `main` was repaired in the first days. FIX-37 cleared the dependency audit on December 5, and 8 dependency updates from Dependabot were merged the same day. When 7 new advisories for Django appeared a week later, the update was made at once. | [#813](https://github.com/B-A-D-R-SL/iris/pull/813), [`08fee63`](https://github.com/B-A-D-R-SL/iris/commit/08fee63) in [#828](https://github.com/B-A-D-R-SL/iris/pull/828) |
| Reviews were more thorough: 11 of 12 feature and fix pull requests had a technical review by a teammate, against 9 of 11 in Iteration 5. Several reviewers reproduced the problem before reporting it. | [Review of #836](https://github.com/B-A-D-R-SL/iris/pull/836#pullrequestreview-6344482372), [review of #838](https://github.com/B-A-D-R-SL/iris/pull/838#pullrequestreview-6363438378), [[Iteration 6 – Code Review Report]] |
| Reviews stopped security problems before merge. For example, the time taken by a sign-up revealed which emails already had an account, and anyone could block an invitation by signing up first. | [#811](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439465), [#811](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439454), [[Iteration 6 – Bug Report]] |
| No screen is excused from the size limits any more. At the end of Release 1, 8 components were; after Iteration 5, 5 were. | [FIX-28 #694](https://github.com/B-A-D-R-SL/iris/issues/694), [[Iteration 6 – Refactoring Report]] |
| Tests grew with the code: 817 more, for a total of 6,042, and all jobs were green on the last commit. | [[Iteration 6 – Unit Testing]] |
| Decisions were written where the work happens, with their date. | [US-42](https://github.com/B-A-D-R-SL/iris/issues/518#issuecomment-7398035192), [US-46](https://github.com/B-A-D-R-SL/iris/issues/525#issuecomment-7752848021), rule BR-RES-006 in [#838](https://github.com/B-A-D-R-SL/iris/pull/838) |

## What didn't go well

| Point | Evidence |
| --- | --- |
| There was no meeting with B.A.D.R. and there are no minutes, for the second iteration in a row. The stories were pre-approved on November 11, but the finished screens still have to be shown to B.A.D.R. | [[Iteration 6 – Stakeholder Review]], [[Iteration 6 – Sign-Off]] |
| A story was closed before it was finished. The first pull request of US-28 only added tests. The issue was reopened on the evening of December 15 to add the missing nightly job, in a pull request that was opened, reviewed and merged within 19 minutes. | [US-28 #483](https://github.com/B-A-D-R-SL/iris/issues/483), [#835](https://github.com/B-A-D-R-SL/iris/pull/835), [#839](https://github.com/B-A-D-R-SL/iris/pull/839) |
| Work piled up at the end. 4 of the 12 pull requests were merged on the last day, the last one at 11:44 pm. [#816](https://github.com/B-A-D-R-SL/iris/pull/816) stayed open for 8 days. | [[Iteration 6 – Summary]] |
| One fix was merged without a teammate's review, as were the 8 Dependabot updates. In another pull request, a later push dismissed the approval. | [#813](https://github.com/B-A-D-R-SL/iris/pull/813), [#827](https://github.com/B-A-D-R-SL/iris/pull/827), [[Iteration 6 – Code Review Report]] |
| The choice of an Azure subscription, planned for December 2, is not recorded, so there is still no staging environment. | [[Release 2 – Plan]], [[Deployment Plan]] |
| The `backend` check is close to its time limit. It is stopped after 15 minutes, and the tests alone now take more than 10. | [run 49720630785](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785), [FIX-42 #891](https://github.com/B-A-D-R-SL/iris/issues/891) |
| A test that measures time failed once on `main`: household search took 735 ms on a busy CI machine, for a limit of 500 ms. The next full run passed and the test is unchanged, so it can happen again. | [run 47580713138](https://github.com/B-A-D-R-SL/iris/actions/runs/47580713138), [[Iteration 6 – Bug Report]] |
| The two weak tests from the Release 1 audit are still there. | [[Iteration 6 – Unit Testing]] |
| AI usage entries were late. 5 of the 11 were only added on December 23, after the iteration, and all 5 still have their AI tool to confirm. | [[Iteration 6 – AI Usage]] |

## Actions for Iteration 7

Owners and dates come from the issues of [milestone 37](https://github.com/B-A-D-R-SL/iris/milestone/37).

| Action | Owner | Due |
| --- | --- | --- |
| Keep the backend tests under the CI time limit ([FIX-42](https://github.com/B-A-D-R-SL/iris/issues/891)) | @DaniK1001 | January 3, 2027 |
| Make room in the files close to 500 lines ([FIX-39](https://github.com/B-A-D-R-SL/iris/issues/888)) | @Reuven01 | January 3, 2027 |
| Merge or close the open dependency updates, with a review ([FIX-40](https://github.com/B-A-D-R-SL/iris/issues/889)) | @Anthony4044 | January 3, 2027 |
| Bring the last long function and the last long test file under the limits ([FIX-41](https://github.com/B-A-D-R-SL/iris/issues/890)) | @Reuven01 | January 5, 2027 |
| Record the decision on the Azure subscription and create the resources ([T-00.37.1](https://github.com/B-A-D-R-SL/iris/issues/846)) | @ammarranko | January 6, 2027 |
| Deploy to staging for the first time and record it on [[Deployment Records]] ([T-00.37.2](https://github.com/B-A-D-R-SL/iris/issues/847)) | @DaniK1001 | January 9, 2027 |
| Add end-to-end tests ([SET-20](https://github.com/B-A-D-R-SL/iris/issues/411)) | @Reuven01 | January 15, 2027 |
| Write the wiki pages of the iteration before it ends ([SET-40](https://github.com/B-A-D-R-SL/iris/issues/893)) | @markantoun0 | January 17, 2027 |
| Check the AI usage entries added on December 23, and fill in the AI tool where it says "To confirm" ([[Iteration 5 – AI Usage]], [[Iteration 6 – AI Usage]]) | Owner of each entry | January 2027 |
| Hold the review with B.A.D.R. on Iterations 5, 6 and 7, and write the same day what was shown, what B.A.D.R. said and how each story was approved | Whole team | January 18 or 19, 2027 |
| Close a story only when each of its criteria works on `main` | Whole team | Every story |
| Ask for a new approval after the last push, including on small fixes and dependency updates | Whole team | Every pull request |
| Make the two missing log events of US-43 and US-46 reach the log, and fix the two weak tests (no issue yet) | To assign | During Iteration 7 |
