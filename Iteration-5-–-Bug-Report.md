Defects found during Iteration 5 (November 18 to December 1, 2026), who found them and where they were fixed. Written on December 23, 2026 from the pull requests, their reviews and the CI runs.

No issues were labelled `bug` this iteration. FIX-27 is the only planned bug fix. The other defects were found while reviewing the iteration's own pull requests, and fixed in the same pull request before merge.

## In numbers

| Where | Defects |
| --- | --- |
| Bug from Release 1, fixed as FIX-27 | 1 |
| Found in this iteration's pull requests and fixed before merge | 32 (16 by a teammate, 12 by CodeRabbit, 4 by the author) |
| On `main` at the end of the iteration | 3 (1 fixed since, 2 open) |

SonarQube reports 0 bugs and 0 vulnerabilities on `main` ([[Iteration 5 – Refactoring Report]]).

## Bug from Release 1

| Item | Defect | Fix |
| --- | --- | --- |
| [FIX-27 #666](https://github.com/B-A-D-R-SL/iris/issues/666) | In a walk-in file, staff could not correct another adult's name or date of birth once that adult's notice was recorded. The corrected member looked like a new person, so Iris tried to delete the old one, which the notice prevents. Found in the review of [#661](https://github.com/B-A-D-R-SL/iris/pull/661). | [#799](https://github.com/B-A-D-R-SL/iris/pull/799): a member sent with its ID is updated in place ([`0f072d7`](https://github.com/B-A-D-R-SL/iris/commit/0f072d7), [`402424e`](https://github.com/B-A-D-R-SL/iris/commit/402424e)), with a test for each case |

## Found and fixed before merge

"Found by" links to the review comment. "Author" means the author found it in their own pull request.

| Item | Defect | Found by | Fixed in |
| --- | --- | --- | --- |
| US-03 [#803](https://github.com/B-A-D-R-SL/iris/pull/803) | The reset key stayed in the address bar and in the browser history | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703550331) | [`006aa9f`](https://github.com/B-A-D-R-SL/iris/commit/006aa9f) |
| US-03 [#803](https://github.com/B-A-D-R-SL/iris/pull/803) | No hourly limit on reset emails to one address. It is now 5 per hour | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703550336) | [`006aa9f`](https://github.com/B-A-D-R-SL/iris/commit/006aa9f) |
| US-03 [#803](https://github.com/B-A-D-R-SL/iris/pull/803) | A profile request still running during the reset could keep the ended session on screen | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/803#issuecomment-7208929090) | [`b2a035b`](https://github.com/B-A-D-R-SL/iris/commit/b2a035b) |
| US-03 [#803](https://github.com/B-A-D-R-SL/iris/pull/803) | Account data stayed in the browser's cache after a reset | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703527251) | [`b2ed759`](https://github.com/B-A-D-R-SL/iris/commit/b2ed759) |
| US-08 [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | Two language changes at the same time were compared without locking the account | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702238296) | [`76f3ae0`](https://github.com/B-A-D-R-SL/iris/commit/76f3ae0) |
| US-08 [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | Quick switches could save an older choice | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702238315) | [`557b1e6`](https://github.com/B-A-D-R-SL/iris/commit/557b1e6) |
| US-08 [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | A save still waiting could reach the account of the next person who signs in | Author | [`c5b8e1c`](https://github.com/B-A-D-R-SL/iris/commit/c5b8e1c), [`8267a35`](https://github.com/B-A-D-R-SL/iris/commit/8267a35) |
| US-08 [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | A choice made while the account was loading was lost | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702690599) | [`036fb98`](https://github.com/B-A-D-R-SL/iris/commit/036fb98) |
| US-08 [#800](https://github.com/B-A-D-R-SL/iris/pull/800) | Every failed save wrote the same line in the log, whatever the cause | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702707913) | [`036fb98`](https://github.com/B-A-D-R-SL/iris/commit/036fb98) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | A draft could be saved to the wrong store after the manager was moved to another one | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730245164) | [`7347a13`](https://github.com/B-A-D-R-SL/iris/commit/7347a13) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | Changing the hours of one day could overwrite another day changed by an admin | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730252756) | [`7347a13`](https://github.com/B-A-D-R-SL/iris/commit/7347a13) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | The form could still be edited after the server refused access | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730258883) | [`7347a13`](https://github.com/B-A-D-R-SL/iris/commit/7347a13) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | Untouched fields kept old values after a refresh | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730262065) | [`7347a13`](https://github.com/B-A-D-R-SL/iris/commit/7347a13) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | The 15-second timeout was skipped for the page's requests | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4730264229) | [`7347a13`](https://github.com/B-A-D-R-SL/iris/commit/7347a13) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | Notes in older opening hours were dropped when saving | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4728841065) | [`0d1b69c`](https://github.com/B-A-D-R-SL/iris/commit/0d1b69c) |
| US-15 [#804](https://github.com/B-A-D-R-SL/iris/pull/804) | An old error banner stayed on screen | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/804#discussion_r4728841071) | [`0d1b69c`](https://github.com/B-A-D-R-SL/iris/commit/0d1b69c) |
| US-48 [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | A pickup window ending between two pages showed one reservation twice and hid another | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702759706) | [`f34afd1`](https://github.com/B-A-D-R-SL/iris/commit/f34afd1) |
| US-48 [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | An incomplete API answer crashed the screen | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702761831) | [`f34afd1`](https://github.com/B-A-D-R-SL/iris/commit/f34afd1) |
| US-48 [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | The number of upcoming reservations only counted the loaded pages | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702769501) | [`edff383`](https://github.com/B-A-D-R-SL/iris/commit/edff383) |
| US-48 [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | Loaded reservations disappeared when the next page failed | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4703375234) | [`8cc54c8`](https://github.com/B-A-D-R-SL/iris/commit/8cc54c8) |
| US-48 [#801](https://github.com/B-A-D-R-SL/iris/pull/801) | "Today" and "yesterday" did not change after midnight | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4703375228) | [`882ab47`](https://github.com/B-A-D-R-SL/iris/commit/882ab47) |
| US-59 [#802](https://github.com/B-A-D-R-SL/iris/pull/802) | The new test missed a sensitive field written with a template filter | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/802#discussion_r4702720899) | [`95ba444`](https://github.com/B-A-D-R-SL/iris/commit/95ba444) |
| US-73 [#805](https://github.com/B-A-D-R-SL/iris/pull/805) | The contact labels were not translated | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733052327) | [`c04556e`](https://github.com/B-A-D-R-SL/iris/commit/c04556e) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | An account deactivated during the operation could still be linked | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4675525129) | [`c8ac9ae`](https://github.com/B-A-D-R-SL/iris/commit/c8ac9ae) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | Sending an invitation again while the old one was being accepted could block both (deadlock) | Author | [`41a3fd9`](https://github.com/B-A-D-R-SL/iris/commit/41a3fd9) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | The set-password page showed the wrong message when the household was already linked | Author | [`b76873d`](https://github.com/B-A-D-R-SL/iris/commit/b76873d) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | The email and the staff card promised access even when the file was suspended | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4675525140) | [`0e4f5dc`](https://github.com/B-A-D-R-SL/iris/commit/0e4f5dc), [`10230ee`](https://github.com/B-A-D-R-SL/iris/commit/10230ee) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | A note pointed staff to a button that was not on the screen | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4675525165) | [`f6a408b`](https://github.com/B-A-D-R-SL/iris/commit/f6a408b) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | A failed second try showed the old success message next to the error | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4690381492) | [`bf74382`](https://github.com/B-A-D-R-SL/iris/commit/bf74382) |
| US-93 [#798](https://github.com/B-A-D-R-SL/iris/pull/798) | The first invitation was missing from the audit log | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4690381501) | [`b2ec1ad`](https://github.com/B-A-D-R-SL/iris/commit/b2ec1ad) |
| FIX-27 [#799](https://github.com/B-A-D-R-SL/iris/pull/799) | A newly added member lost its ID before the next edit | Author | [`3a387bc`](https://github.com/B-A-D-R-SL/iris/commit/3a387bc) |
| FIX-27 [#799](https://github.com/B-A-D-R-SL/iris/pull/799) | The "member not found" message was confusing | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/799#discussion_r4700003151) | [`f71b38c`](https://github.com/B-A-D-R-SL/iris/commit/f71b38c) |

## On `main` at the end of the iteration

| Defect | Status |
| --- | --- |
| **The dependency audit fails.** react-router 8.4.0 has two high advisories (GHSA-2rq8-3rm6-2w8f and GHSA-qhgm-jj2j-75wj), so the `frontend` job fails on every pull request. First seen on `main` in [run 46771537896](https://github.com/B-A-D-R-SL/iris/actions/runs/46771537896), after [#808](https://github.com/B-A-D-R-SL/iris/pull/808). The update was tried in [#809](https://github.com/B-A-D-R-SL/iris/pull/809) ([`35d3d3a`](https://github.com/B-A-D-R-SL/iris/commit/35d3d3a), [`f71477f`](https://github.com/B-A-D-R-SL/iris/commit/f71477f)), then taken out to keep that pull request to its subject ([`c41b8b7`](https://github.com/B-A-D-R-SL/iris/commit/c41b8b7)). | Fixed on December 5 by [FIX-37](https://github.com/B-A-D-R-SL/iris/issues/812) ([#813](https://github.com/B-A-D-R-SL/iris/pull/813)) |
| **The privacy page shows a privacy officer** who is not the one named in the acceptance criteria of US-73 and on [[Legal & Ethical Issues]] ([comment on #805](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733109525)). | Open. To confirm with B.A.D.R. ([[Iteration 5 – Stakeholder Review]]) |
| **The retention periods on the privacy page are fixed text.** If a period changes in the rule settings, the page will not follow ([comment on #805](https://github.com/B-A-D-R-SL/iris/pull/805#discussion_r4733109522)). | Open. No issue yet |

## Failed runs on `main`

12 CI runs on `main` during the iteration: 9 passed, 3 failed.

| Run | Cause | Defect in the code? |
| --- | --- | --- |
| [run 45748876262](https://github.com/B-A-D-R-SL/iris/actions/runs/45748876262) | The SonarQube scan step only; the tests passed | No |
| [run 46771537896](https://github.com/B-A-D-R-SL/iris/actions/runs/46771537896) | Dependency audit | Yes, see above |
| [run 46813028579](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579) | Dependency audit | Yes, see above |
