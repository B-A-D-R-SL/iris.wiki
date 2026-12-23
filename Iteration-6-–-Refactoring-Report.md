Code quality at the end of Iteration 6 (December 2 to 15, 2026) and the refactoring done during it. Written on December 23, 2026 from the commits, SonarQube Cloud and measurements of the code on `main`.

## Code quality at the end of the iteration

From SonarQube Cloud on `main` (December 16, 2026, commit [`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27)):

| Measure | End of Iteration 5 | End of Iteration 6 |
| --- | --- | --- |
| Bugs | 0 | 0 |
| Code smells | 0 | 0 |
| Vulnerabilities | 0 | 0 |
| Security hotspots | 0 | 0 |
| Duplicated lines | 0.4% | 0.5% |
| Lines of code | 35,009 | 40,116 |
| Quality gate | Passed | Passed |

The values of Iteration 5 are from November 29 ([[Iteration 5 – Refactoring Report]]).

## Size and complexity limits

The team's limits are 500 lines per file, 50 lines per function and a complexity of 15, checked on every pull request ([`.coderabbit.yaml`](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml), [[Code Quality]]).

| Measure | End of Iteration 5 ([`4591c2c`](https://github.com/B-A-D-R-SL/iris/commit/4591c2c)) | End of Iteration 6 ([`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27)) |
| --- | --- | --- |
| Source files, without migrations and generated files | 794 | 900 |
| Files over 500 lines | 1 | 1 |
| Frontend components excused from the size limits in `eslint.config.js` | 5 | 0 |
| Backend functions over 50 lines, without tests | 3 | 3 |

- The file over 500 lines is a test file, [`test_suspension_api.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_suspension_api.py) (541 lines).
- Two of the three functions have a justified exception written next to the code: `_deliver` in [`notifications/tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) and `send` in [`adapters/mailer/azure.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/azure.py). The third, `_plan_member_edits` (52 lines), has none.
- Six backend files are close to 500 lines, so the next stories that change them need room first: `accounts/services.py` (496), `stores/services.py` (475), `listings/services.py` (473), `households/queries.py` (469), `settings/base.py` (469) and `reservations/services.py` (468).

## Refactoring

| What changed | Why | Commits |
| --- | --- | --- |
| **Last long screens split** (FIX-28, [#817](https://github.com/B-A-D-R-SL/iris/pull/817)). `CategoryDialog` went from 111 to 40 lines, `MembersStep` from 87 to 22, `HolderStep` from 71 to 8 and `ReviewStep` from 57 to 9. Saving a category is now in the hook `useCategorySave`. The list of excused components in `eslint.config.js` is empty. | Function size limit | [`a7e6cd0`](https://github.com/B-A-D-R-SL/iris/commit/a7e6cd0), [`c44c502`](https://github.com/B-A-D-R-SL/iris/commit/c44c502), [`47a3432`](https://github.com/B-A-D-R-SL/iris/commit/47a3432) |
| **`WalkIn.test.tsx` split** (FIX-28, [#817](https://github.com/B-A-D-R-SL/iris/pull/817)) once new tests had brought it to 523 lines. | File size limit | [`122c494`](https://github.com/B-A-D-R-SL/iris/commit/122c494) |
| **One source for the household-size limit** (FIX-28, [#817](https://github.com/B-A-D-R-SL/iris/pull/817)). The walk-in screen had its own copy; it now uses the value sent by the server. | Asked for in the review: rules come from the rule settings | [`92a1127`](https://github.com/B-A-D-R-SL/iris/commit/92a1127) |
| **An email is trusted only where the code vouches for it** (US-02, [#811](https://github.com/B-A-D-R-SL/iris/pull/811)). Before, a new account was trusted unless a flag said otherwise. | Asked for in the review: a forgotten flag must not open access | [`ffc221a`](https://github.com/B-A-D-R-SL/iris/commit/ffc221a) |
| **`accounts` no longer has a database link to the email log** of `notifications` (US-06, [#828](https://github.com/B-A-D-R-SL/iris/pull/828)). It keeps the ID only. Error codes became shared constants. | Modules depend on each other in one direction | [`37a4a02`](https://github.com/B-A-D-R-SL/iris/commit/37a4a02) |
| **One check for an active beneficiary and one lookup of a household's file** (US-27, [#827](https://github.com/B-A-D-R-SL/iris/pull/827)), shared by the home screen and the reservations. | The same rule would otherwise exist twice | [`9d09d31`](https://github.com/B-A-D-R-SL/iris/commit/9d09d31), [`b16a253`](https://github.com/B-A-D-R-SL/iris/commit/b16a253) |
| **Each module cleans its own job queue** (US-58, [#816](https://github.com/B-A-D-R-SL/iris/pull/816)). `notifications` no longer knows the name of the queue of `reservations`. | Asked for in the review: one failure stopped both cleanups | [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1) |
| **Microsoft's signing keys are read by an adapter** (US-61, [#836](https://github.com/B-A-D-R-SL/iris/pull/836)), `adapters/entra_keys.py`. The rule for a valid recipient is shared by sending and by reports. The function that checks a report went from a complexity of 17 to 12. | Outside services are called only through adapters; complexity limit | [`106a43b`](https://github.com/B-A-D-R-SL/iris/commit/106a43b), [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7), [`8303f55`](https://github.com/B-A-D-R-SL/iris/commit/8303f55) |
| **Shared helper for the lock tests** (US-43, [#838](https://github.com/B-A-D-R-SL/iris/pull/838)). | Same code in several tests | [`0a97bb9`](https://github.com/B-A-D-R-SL/iris/commit/0a97bb9), [`9f7269c`](https://github.com/B-A-D-R-SL/iris/commit/9f7269c) |

## Left for later

| Item | Where |
| --- | --- |
| `households/queries.py`, `listings/services.py` and `settings/base.py`, three of the six files close to 500 lines | [FIX-39 #888](https://github.com/B-A-D-R-SL/iris/issues/888), Iteration 7 |
| `_plan_member_edits` (52 lines) and `test_suspension_api.py` (541 lines) | [FIX-41 #890](https://github.com/B-A-D-R-SL/iris/issues/890), Iteration 7 |
