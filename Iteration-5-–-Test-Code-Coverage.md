Coverage at the end of Iteration 5, from [run 46813028579](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579) on `main`, commit [`4591c2c`](https://github.com/B-A-D-R-SL/iris/commit/4591c2c) (merge of [#809](https://github.com/B-A-D-R-SL/iris/pull/809)), December 2, 2026, 04:52 UTC.

## Coverage results

| Where | Coverage | Minimum | Status |
| --- | --- | --- | --- |
| Backend — statements and branches combined | 96.96% | 70% | Passes |
| Frontend — statements | 95.43% | No enforced minimum | Tests pass |
| SonarQube — new code, per pull request | 95.2% to 100% (table below) | 80% | Passes the quality gate |
| SonarQube — whole project on `main` (November 29, commit [`e3bfd8e`](https://github.com/B-A-D-R-SL/iris/commit/e3bfd8e)) | 95.4% | No overall coverage minimum | Reported separately from the new-code gate |

Backend detail: 8,056 statements, 163 not covered.

Frontend detail: **95.43% statements, 90.02% branches, 94.98% functions and 96.8% lines.**

Sources:

- [Backend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579/job/143227736807).
- [Frontend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579/job/143227736976). This job is red because of the dependency audit that runs after the tests ([[Iteration 5 – Bug Report]]).
- [SonarQube analyses of `main`](https://sonarcloud.io/project/activity?id=B-A-D-R-SL_iris). The one of November 29 is the last one kept for this iteration.

## New code in each pull request

SonarQube measures the lines each pull request adds or changes.

| Pull request | Coverage of new code |
| --- | --- |
| [#798](https://github.com/B-A-D-R-SL/iris/pull/798) US-93 | 96.6% |
| [#799](https://github.com/B-A-D-R-SL/iris/pull/799) FIX-27 | 95.8% |
| [#800](https://github.com/B-A-D-R-SL/iris/pull/800) US-08 | 98.9% |
| [#801](https://github.com/B-A-D-R-SL/iris/pull/801) US-48 | 96.8% |
| [#803](https://github.com/B-A-D-R-SL/iris/pull/803) US-03 | 95.2% |
| [#804](https://github.com/B-A-D-R-SL/iris/pull/804) US-15 | 97.4% |
| [#805](https://github.com/B-A-D-R-SL/iris/pull/805) US-73 | 100% |
| [#808](https://github.com/B-A-D-R-SL/iris/pull/808) US-40, [#809](https://github.com/B-A-D-R-SL/iris/pull/809) FIX-35 | Not analysed: SonarQube runs after the `frontend` job, which failed at the dependency audit |
| [#774](https://github.com/B-A-D-R-SL/iris/pull/774) FIX-36, [#802](https://github.com/B-A-D-R-SL/iris/pull/802) US-59 | No application code: documentation only, and tests with one email template |

## Compared with Iteration 4

| Where | Iteration 4 | Iteration 5 | Change |
| --- | --- | --- | --- |
| Backend | 96.71% | 96.96% | +0.25 percentage points |
| Frontend — statements | 94.93% | 95.43% | +0.5 percentage points |
| SonarQube — whole project on `main` | 95.0% | 95.4% | +0.4 percentage points |

The backend and frontend values of Iteration 4 come from its last run ([[Iteration 4 – Unit Testing]]). [[Iteration 4 – Test Code Coverage]] shows a snapshot taken one day earlier (94.63% for frontend statements).

## Not covered yet

### Backend

The lowest-covered files with code to run:

| File, relative to `backend/` | Coverage |
| --- | --- |
| `modules/categories/management/commands/seed_categories.py` | 79% |
| `modules/common/forms.py` | 79% |
| `modules/categories/domain/rules.py` | 80% |
| `modules/rules/queries.py` | 81% |
| `modules/eligibility/models.py` | 86% |
| `modules/rules/management/commands/seed_rules.py` | 86% |
| `modules/rules/services.py` | 86% |

These per-file figures are rounded by the terminal report. None of these files is new in this iteration.

### Frontend

Files at 0% statement coverage: `src/main.tsx`, which only starts the application, and three scripts of the usability protocol (`scripts/usability/preview.mjs`, `report.mjs` and `runs-file.mjs`).

Other lower-covered files:

| File, relative to `frontend/` | Statement coverage |
| --- | --- |
| `src/features/households/noticeApi.ts` | 76.11% |
| `src/areas/store/pages/usePickupClock.ts` | 76.92% |
| `src/features/reservations/api.ts` | 80% |
| `src/shared/auth/authContext.ts` | 80% |
| `src/areas/staff/pages/WalkIn/Notices.tsx` | 80.95% |
| `src/shared/forms/MoneyField.tsx` | 83.33% |

## Measurement scope

Coverage measures executed code, not complete correctness. The container, release-image, security-scan and photo-link checks described in [[Continuous Integration]] add verification that these figures do not include.
