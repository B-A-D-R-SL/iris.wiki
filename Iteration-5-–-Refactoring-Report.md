Code quality at the end of Iteration 5 (November 18 to December 1, 2026) and the refactoring done during it. Written on December 23, 2026 from the commits, SonarQube Cloud and measurements of the code on `main`.

## Code quality at the end of the iteration

From SonarQube Cloud on `main` (November 29, 2026, commit [`e3bfd8e`](https://github.com/B-A-D-R-SL/iris/commit/e3bfd8e), the last analysis kept for this iteration):

| Measure | Value |
| --- | --- |
| Bugs | 0 |
| Code smells | 0 |
| Vulnerabilities | 0 |
| Security hotspots | 0 |
| Duplicated lines | 0.4% |
| Lines of code | 35,009 |
| Quality gate | Passed |

The merges of [#808](https://github.com/B-A-D-R-SL/iris/pull/808) and [#809](https://github.com/B-A-D-R-SL/iris/pull/809) were not analysed on `main`: SonarQube runs after the `frontend` job, which failed at the dependency audit ([[Iteration 5 – Bug Report]]).

## Size and complexity limits

The team's limits are 500 lines per file, 50 lines per function and a complexity of 15, checked on every pull request ([`.coderabbit.yaml`](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml), [[Code Quality]]).

| Measure | End of Iteration 4 ([`c13fc04`](https://github.com/B-A-D-R-SL/iris/commit/c13fc04)) | End of Iteration 5 ([`4591c2c`](https://github.com/B-A-D-R-SL/iris/commit/4591c2c)) |
| --- | --- | --- |
| Source files, without migrations and generated files | 710 | 794 |
| Files over 500 lines | 1 | 1 |
| Frontend components excused from the size limits in `eslint.config.js` | 8 | 5 |
| Backend functions over 50 lines, without tests | 2 | 3 |

- The file over 500 lines is a test file, [`test_suspension_api.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_suspension_api.py) (541 lines).
- Two of the three functions have a justified exception written next to the code: `_deliver` in [`notifications/tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) and `send` in [`adapters/mailer/azure.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/azure.py). The third, `_plan_member_edits` (52 lines), came with FIX-27 and has none.

## Refactoring

| What changed | Why | Commits |
| --- | --- | --- |
| **Partner application screens split** (FIX-35, [#809](https://github.com/B-A-D-R-SL/iris/pull/809)). `PartnerApply` was one function of 329 lines, and `PartnerApplications` one of 275 lines with a complexity of 22. The largest function is now 50 lines. Calls to the API moved to `features/stores/partnerApplicationsApi.ts`. | Both screens were excused from the size limits | [`0f2568f`](https://github.com/B-A-D-R-SL/iris/commit/0f2568f), [`26f7d21`](https://github.com/B-A-D-R-SL/iris/commit/26f7d21) |
| **Member edits moved out of `households/services.py`** (FIX-27, [#799](https://github.com/B-A-D-R-SL/iris/pull/799)) into `_draft_members.py`. The service file went from 478 to 404 lines. | One module per responsibility, and room under the 500-line limit | [`99ed67d`](https://github.com/B-A-D-R-SL/iris/commit/99ed67d) |
| **Walk-in form split** (FIX-27, [#799](https://github.com/B-A-D-R-SL/iris/pull/799)). `WalkInForm` went from 177 to 40 lines, with its state in `useWalkInDraft.ts`. | Function size limit | [`6d3209e`](https://github.com/B-A-D-R-SL/iris/commit/6d3209e) |
| **One source for languages and errors** (US-08, [#800](https://github.com/B-A-D-R-SL/iris/pull/800)): one list of languages instead of two, the shared error format of the API, and log lines for real changes only. | Asked for in the review | [`7f3e1e8`](https://github.com/B-A-D-R-SL/iris/commit/7f3e1e8) |
| **Store changes share one module** (US-15, [#804](https://github.com/B-A-D-R-SL/iris/pull/804)). `store_updates.py` holds the checks for changing a store, used by the admin and the manager. The opening-hours fields are one component, `OpeningHoursField.tsx`, used by both forms. | The same rules would otherwise exist twice | [`8ea7ed6`](https://github.com/B-A-D-R-SL/iris/commit/8ea7ed6) |
| **Pickup code display shared** (US-48, [#801](https://github.com/B-A-D-R-SL/iris/pull/801)): `PickupCode.tsx` shows the code after reserving and in the history. | Same reason | [`be4837f`](https://github.com/B-A-D-R-SL/iris/commit/be4837f) |
| **`AuthProvider` split** (US-03, [#803](https://github.com/B-A-D-R-SL/iris/pull/803)) | Function size limit | [`29321a1`](https://github.com/B-A-D-R-SL/iris/commit/29321a1) |
| **Test code of the walk-in screens** (US-93, [#798](https://github.com/B-A-D-R-SL/iris/pull/798)): the fake server is split into one handler per route, and long groups of tests became top-level tests. | Function size limit, easier to read | [`6cda7d0`](https://github.com/B-A-D-R-SL/iris/commit/6cda7d0), [`427aaf8`](https://github.com/B-A-D-R-SL/iris/commit/427aaf8) |

The existing tests of the partner and walk-in screens passed after the splits.

## Left for later

| Item | Where |
| --- | --- |
| The 5 other components excused from the size limits (walk-in steps, notices and category dialog) | [FIX-28 #694](https://github.com/B-A-D-R-SL/iris/issues/694), done in Iteration 6 ([[Iteration 6 – Refactoring Report]]) |
| `_plan_member_edits` (52 lines) and `test_suspension_api.py` (541 lines) | [FIX-41 #890](https://github.com/B-A-D-R-SL/iris/issues/890), Iteration 7 |
