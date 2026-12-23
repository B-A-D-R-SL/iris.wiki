Coverage at the end of Iteration 6, from [run 49720630785](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785) on `main`, commit [`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27) (merge of [#839](https://github.com/B-A-D-R-SL/iris/pull/839)), December 16, 2026, 04:44 UTC.

## Coverage results

| Where | Coverage | Minimum | Status |
| --- | --- | --- | --- |
| Backend — statements and branches combined | 96.74% | 70% | Passes |
| Frontend — statements | 95.91% | No enforced minimum | Tests pass |
| SonarQube — new code on `main` | 95.6% | 80% | Passes the quality gate |
| SonarQube — whole project on `main` | 95.6% | No overall coverage minimum | Reported separately from the new-code gate |

Backend detail: 9,342 statements, 199 not covered.

Frontend detail: **95.91% statements, 90.9% branches, 95.59% functions and 97.28% lines.**

Sources:

- [Backend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785/job/153163064847).
- [Frontend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785/job/153163064740).
- [SonarQube job](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785/job/153168150044) and [SonarQube analysis of `main`](https://sonarcloud.io/dashboard?id=B-A-D-R-SL_iris&branch=main), for the same commit.

## New code in each pull request

SonarQube measures the lines each pull request adds or changes. The minimum is 80%.

| Pull request | Coverage of new code |
| --- | --- |
| [#811](https://github.com/B-A-D-R-SL/iris/pull/811) US-02 | 99.0% |
| [#816](https://github.com/B-A-D-R-SL/iris/pull/816) US-58 | 98.2% |
| [#817](https://github.com/B-A-D-R-SL/iris/pull/817) FIX-28 | 93.8% |
| [#827](https://github.com/B-A-D-R-SL/iris/pull/827) US-27 | 96.9% |
| [#828](https://github.com/B-A-D-R-SL/iris/pull/828) US-06 | 94.9% |
| [#829](https://github.com/B-A-D-R-SL/iris/pull/829) US-42 | 100% |
| [#832](https://github.com/B-A-D-R-SL/iris/pull/832) US-46 | 89.3% |
| [#836](https://github.com/B-A-D-R-SL/iris/pull/836) US-61 | 91.8% |
| [#838](https://github.com/B-A-D-R-SL/iris/pull/838) US-43 | 98.3% |
| [#839](https://github.com/B-A-D-R-SL/iris/pull/839) US-28 | 100% |
| [#813](https://github.com/B-A-D-R-SL/iris/pull/813) FIX-37, [#835](https://github.com/B-A-D-R-SL/iris/pull/835) US-28 | No application code: dependency versions, and tests only |

## Compared with Iteration 5

Iteration 5 values are taken from [[Iteration 5 – Test Code Coverage]].

| Where | Iteration 5 | Iteration 6 | Change |
| --- | --- | --- | --- |
| Backend | 96.96% | 96.74% | −0.22 percentage points |
| Frontend — statements | 95.43% | 95.91% | +0.48 percentage points |
| SonarQube — whole project on `main` | 95.4% | 95.6% | +0.2 percentage points |

The backend grew by 1,286 statements, 36 of them not covered. Two of the new files, both for the reports of undelivered emails (US-61), are among the lowest in the table below.

## Not covered yet

### Backend

The lowest-covered files with code to run:

| File, relative to `backend/` | Coverage |
| --- | --- |
| `modules/categories/management/commands/seed_categories.py` | 79% |
| `modules/common/forms.py` | 79% |
| `modules/categories/domain/rules.py` | 80% |
| `modules/rules/queries.py` | 83% |
| `modules/eligibility/models.py` | 86% |
| `modules/rules/management/commands/seed_rules.py` | 86% |
| `modules/rules/services.py` | 86% |
| `modules/notifications/api/event_grid.py` (new) | 87% |
| `adapters/entra_keys.py` (new) | 89% |

These per-file figures are rounded by the terminal report.

### Frontend

Files at 0% statement coverage: `src/main.tsx`, which only starts the application, and three scripts of the usability protocol (`scripts/usability/preview.mjs`, `report.mjs` and `runs-file.mjs`).

Other lower-covered files:

| File, relative to `frontend/` | Statement coverage |
| --- | --- |
| `src/features/households/noticeApi.ts` | 76.11% |
| `src/areas/store/pages/usePickupClock.ts` | 76.92% |
| `src/features/reservations/api.ts` | 80% |
| `src/shared/auth/authContext.ts` | 80% |
| `src/areas/staff/pages/FailedEmails.tsx` (new) | 80.95% |
| `src/areas/staff/pages/WalkIn/Notices.tsx` | 80.95% |
| `src/shared/forms/MoneyField.tsx` | 83.33% |

## Measurement scope

Coverage measures executed code, not complete correctness. The container, release-image, security-scan and photo-link checks described in [[Continuous Integration]] add verification that these figures do not include.
