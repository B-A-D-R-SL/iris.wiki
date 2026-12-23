Defects found during Iteration 6 (December 2 to 15, 2026), who found them and where they were fixed. Written on December 23, 2026 from the pull requests, their reviews and the CI runs.

No issues were labelled `bug` this iteration. FIX-37 is the only issue opened for a defect. The others were found while reviewing the iteration's own pull requests, and most were fixed in the same pull request before merge.

## In numbers

| Where | Defects |
| --- | --- |
| On `main`, fixed during the iteration | 2 |
| Found in this iteration's pull requests and fixed before merge | 40 (21 by a teammate, 17 by CodeRabbit, 1 by CI, 1 by the author) |
| On `main` at the end of the iteration | 8, none of which stops a feature from working |

SonarQube reports 0 bugs and 0 vulnerabilities on `main` ([[Iteration 6 – Refactoring Report]]).

## On `main`, fixed during the iteration

| Defect | Fix |
| --- | --- |
| **The dependency audit failed on every pull request.** react-router and cross-spawn (frontend) and filelock (backend) had published advisories. Dependabot's frontend pull requests also failed, because the version of pnpm was not written in `package.json`. | [FIX-37](https://github.com/B-A-D-R-SL/iris/issues/812), [#813](https://github.com/B-A-D-R-SL/iris/pull/813), December 5: [`5d31f2a`](https://github.com/B-A-D-R-SL/iris/commit/5d31f2a) updates the three packages, [`7a77202`](https://github.com/B-A-D-R-SL/iris/commit/7a77202) sets the version of pnpm |
| **7 advisories for Django 6.1.3**, found by `pip-audit` on the first run of [#828](https://github.com/B-A-D-R-SL/iris/pull/828). | [`08fee63`](https://github.com/B-A-D-R-SL/iris/commit/08fee63) updates Django to 6.1.4, merged on December 12 |

## Found and fixed before merge

"Found by" links to the review comment. "CI" links to the failed job. "Author" means the author found it in their own pull request.

| Item | Defect | Found by | Fixed in |
| --- | --- | --- | --- |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | Anyone could block an invitation for good by signing up first with the invited email | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439454) | [`c36fc5d`](https://github.com/B-A-D-R-SL/iris/commit/c36fc5d) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | A new account counted as confirmed unless the code said otherwise | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439460) | [`ffc221a`](https://github.com/B-A-D-R-SL/iris/commit/ffc221a) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | A person signing up with an email that already has an account was never told, and stayed stuck | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439463) | [`8bc17bc`](https://github.com/B-A-D-R-SL/iris/commit/8bc17bc) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The response time revealed which emails already have an account | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439465) | [`ecf1cde`](https://github.com/B-A-D-R-SL/iris/commit/ecf1cde), [`f78f6bb`](https://github.com/B-A-D-R-SL/iris/commit/f78f6bb) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The migration locked out existing accounts with an unconfirmed email | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955974) | [`d3abf25`](https://github.com/B-A-D-R-SL/iris/commit/d3abf25) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The migration could fail when an address was already confirmed on another account | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717805) | [`c75ff51`](https://github.com/B-A-D-R-SL/iris/commit/c75ff51) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | An account confirmed at the same moment as an invitation was accepted could be deleted | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4813609940) | [`94c4f6c`](https://github.com/B-A-D-R-SL/iris/commit/94c4f6c) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | An invitation to an address confirmed on another account could never be completed | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814948508) | [`ba556b2`](https://github.com/B-A-D-R-SL/iris/commit/ba556b2) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The sign-in page said a link had been sent when none was | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808956006) | [`f7066a5`](https://github.com/B-A-D-R-SL/iris/commit/f7066a5) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | An email could be sent in the wrong language | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717800) | [`9ebb67e`](https://github.com/B-A-D-R-SL/iris/commit/9ebb67e) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The confirmation page redirected a person who had already left it | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4815233791) | [`215b053`](https://github.com/B-A-D-R-SL/iris/commit/215b053) |
| US-02 [#811](https://github.com/B-A-D-R-SL/iris/pull/811) | The "correct the form" notice stayed after the form was corrected | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955988) | [`27bfa11`](https://github.com/B-A-D-R-SL/iris/commit/27bfa11) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | Removing a person from a store disabled their account for good | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901522750) | [`37a4a02`](https://github.com/B-A-D-R-SL/iris/commit/37a4a02) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | An invitation sent to the wrong person could not be cancelled | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901522756) | [`37a4a02`](https://github.com/B-A-D-R-SL/iris/commit/37a4a02) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | Pending invitations were not shown anywhere | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901522760) | [`37a4a02`](https://github.com/B-A-D-R-SL/iris/commit/37a4a02) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | The invitation was reported as created even when its email could not be sent | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901522762) | [`37a4a02`](https://github.com/B-A-D-R-SL/iris/commit/37a4a02) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | Nothing in the database prevented two open invitations for one person | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4900980181) | [`9b5cdfa`](https://github.com/B-A-D-R-SL/iris/commit/9b5cdfa) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | Sending a partner's invitation again stopped working | [CI](https://github.com/B-A-D-R-SL/iris/actions/runs/49037559919/job/150835963691) | [`e0ea4c7`](https://github.com/B-A-D-R-SL/iris/commit/e0ea4c7) |
| US-06 [#828](https://github.com/B-A-D-R-SL/iris/pull/828) | An error stayed in French after switching to English | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901239831) | [`dc9caf5`](https://github.com/B-A-D-R-SL/iris/commit/dc9caf5) |
| US-27 [#827](https://github.com/B-A-D-R-SL/iris/pull/827) | The home screen was refused when the account ID was written in capital letters | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/827#discussion_r4828545109) | [`c36bcfb`](https://github.com/B-A-D-R-SL/iris/commit/c36bcfb) |
| US-27 [#827](https://github.com/B-A-D-R-SL/iris/pull/827) | The home screen did not refresh when a new renewal rule came into force | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/827#discussion_r4835542928) | [`e72b72f`](https://github.com/B-A-D-R-SL/iris/commit/e72b72f) |
| US-42 [#829](https://github.com/B-A-D-R-SL/iris/pull/829) | Pickup times were ambiguous on the night the clocks go back | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/829#discussion_r4905283111) | [`9512fa3`](https://github.com/B-A-D-R-SL/iris/commit/9512fa3) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | A cancelled reservation could still show its pickup code | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939578670) | [`6d6cac1`](https://github.com/B-A-D-R-SL/iris/commit/6d6cac1) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | The dialog still offered to cancel when it was no longer possible | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939578683) | [`f8bd445`](https://github.com/B-A-D-R-SL/iris/commit/f8bd445) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | "Reservation cancelled" was shown after an unclear answer from the server | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939578689) | [`7838276`](https://github.com/B-A-D-R-SL/iris/commit/7838276) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | The browser's clock decided if a cancellation was late | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939165483) | [`a60f526`](https://github.com/B-A-D-R-SL/iris/commit/a60f526) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | An ended session was shown as a connection problem | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939165477) | [`a3aa256`](https://github.com/B-A-D-R-SL/iris/commit/a3aa256) |
| US-43 [#838](https://github.com/B-A-D-R-SL/iris/pull/838) | The outline that shows the keyboard focus was hidden | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/838#discussion_r4939165467) | [`5f9a4bb`](https://github.com/B-A-D-R-SL/iris/commit/5f9a4bb) |
| US-46 [#832](https://github.com/B-A-D-R-SL/iris/pull/832) | Closing jobs piled up in the queue while the worker was busy | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/832#discussion_r4907945013) | [`2d8c8e0`](https://github.com/B-A-D-R-SL/iris/commit/2d8c8e0) |
| US-58 [#816](https://github.com/B-A-D-R-SL/iris/pull/816) | The reminder did not say which reservation, store or time it was about | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778216) | [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1) |
| US-58 [#816](https://github.com/B-A-D-R-SL/iris/pull/816) | Households without an email were checked again every minute | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778218) | [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1) |
| US-58 [#816](https://github.com/B-A-D-R-SL/iris/pull/816) | A reminder and a cancellation at the same time could block each other (deadlock) | Author | [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | One badly formed report made Iris lose the valid reports sent with it | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924305727) | [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | An ID used twice by the email service made Iris send the email again | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924305733) | [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | A recipient with an invalid character caused a server error | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924305741) | [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | The list of failed emails, which contains addresses, could be kept in the browser's cache | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924305749) | [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | Reports were lost while Microsoft changed its signing keys | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924161404) | [`106a43b`](https://github.com/B-A-D-R-SL/iris/commit/106a43b) |
| US-61 [#836](https://github.com/B-A-D-R-SL/iris/pull/836) | The names of the emails were technical and not translated | [CodeRabbit](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924161418) | [`60b5bec`](https://github.com/B-A-D-R-SL/iris/commit/60b5bec) |
| FIX-28 [#817](https://github.com/B-A-D-R-SL/iris/pull/817) | The household-size limit was written in the screen instead of coming from the rule settings | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/817#pullrequestreview-6212498257) | [`92a1127`](https://github.com/B-A-D-R-SL/iris/commit/92a1127) |
| FIX-28 [#817](https://github.com/B-A-D-R-SL/iris/pull/817) | "(QC)" was not translated | [Teammate](https://github.com/B-A-D-R-SL/iris/pull/817#discussion_r4818268446) | [`7f3107f`](https://github.com/B-A-D-R-SL/iris/commit/7f3107f) |

US-28 also had a gap found after its first merge: [#835](https://github.com/B-A-D-R-SL/iris/pull/835) only tested what already existed, and the nightly job came with [#839](https://github.com/B-A-D-R-SL/iris/pull/839) ([[Iteration 6 – Retrospective]]).

## On `main` at the end of the iteration

| Defect | Status |
| --- | --- |
| **Two events never reach the log:** `pickup_windows_closed` (US-46) and `reservation_cancelled` (US-43). The loggers of these two files have no level in [`settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py), so they only let warnings and errors through. [Raised on #832](https://github.com/B-A-D-R-SL/iris/pull/832#discussion_r4909798694) for the first one. The features themselves work. | Open. No issue yet |
| **If a closing job fails partway,** the groups of reservations already closed are not logged ([comment on #832](https://github.com/B-A-D-R-SL/iris/pull/832#discussion_r4909798681)). | Open. No issue yet |
| **Finished closing jobs are deleted after 7 days,** a value written in the code instead of the rule settings ([comment on #832](https://github.com/B-A-D-R-SL/iris/pull/832#discussion_r4909798689)). | Open. No issue yet |
| **Two sign-ups at the same moment with the same new email:** the second person gets a general error, and trying again works. The account is never created twice ([comment on #811](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4815233760)). | Known limit, left for a separate change. No issue yet |
| **The sign-up form asks to accept the terms of use, but the link opens the privacy page** ([comment on #811](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955993)). The terms exist only as an English draft ([[End-User License Agreement]]). | Open. Needs a French version approved by B.A.D.R. |
| **A speed test failed once.** `test_search_load.py` measured 735 ms for household search, for a limit of 500 ms, on a busy CI machine ([run 47580713138](https://github.com/B-A-D-R-SL/iris/actions/runs/47580713138)). The [next full run](https://github.com/B-A-D-R-SL/iris/actions/runs/47581967924) passed. | Open. The test is unchanged |
| **The privacy page shows a privacy officer** who is not the one named in US-73 and on [[Legal & Ethical Issues]]. | Open since Iteration 5. To confirm with B.A.D.R. |
| **The retention periods on the privacy page are fixed text.** | Open since Iteration 5. No issue yet |

## Failed runs on `main`

20 CI runs on `main` during the iteration: 17 passed, 1 failed, and 2 were cancelled because a newer commit replaced them ([run 47579669790](https://github.com/B-A-D-R-SL/iris/actions/runs/47579669790), [run 47583437525](https://github.com/B-A-D-R-SL/iris/actions/runs/47583437525)). The failed run is the speed test above.
