Coverage snapshot for Iteration 4, reviewed November 15, 2026.

Results come from [CI run #43743499476](https://github.com/B-A-D-R-SL/iris/actions/runs/43743499476) on `main`, commit [`9d07a49`](https://github.com/B-A-D-R-SL/iris/commit/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed), after [PR #716](https://github.com/B-A-D-R-SL/iris/pull/716) merged.



## Coverage results

| Where | Coverage | Minimum | Status |
| --- | --- | --- | --- |
| Backend — statements and branches combined | 96.71% | 70% | Passes |
| Frontend — statements | 94.63% | No enforced minimum | Tests pass |
| SonarQube — new code on `main` | 95.1% | 80% | Passes the quality gate |
| SonarQube — code changed in PR #716 | 100.0% | 80% | Passes the quality gate |
| SonarQube — whole project on `main` | 95.0% | No overall coverage minimum | Reported separately from the new-code gate |

Frontend detail: **94.63% statements, 89.17% branches, 93.8% functions and 95.98% lines.**

Sources:

- [Backend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/43743499476/job/132901620148).
- [Frontend coverage output](https://github.com/B-A-D-R-SL/iris/actions/runs/43743499476/job/132901620522).
- [SonarQube main analysis](https://sonarcloud.io/dashboard?id=B-A-D-R-SL_iris&branch=main), verified against revision `9d07a49`.
- [SonarQube PR #716 analysis](https://sonarcloud.io/dashboard?id=B-A-D-R-SL_iris&pullRequest=716).

The CI run also retains the `backend-coverage` and `frontend-coverage` report artifacts.

## Compared with Iteration 3

Iteration 3 values are taken from [[Iteration 3 – Test Code Coverage]].

| Where | Iteration 3 | Iteration 4 snapshot | Change |
| --- | --- | --- | --- |
| Backend | 92.8% | 96.71% | +3.91 percentage points |
| Frontend — statements | 93.2% | 94.63% | +1.43 percentage points |
| SonarQube — new code on `main` | 91.2% | 95.1% | +3.9 percentage points |
| SonarQube — whole project on `main` | 90.3% | 95.0% | +4.7 percentage points |

The codebase and coverage configuration evolved between iterations, so these are project-level trends rather than measurements of an unchanged set of files.

## Not covered yet

### Backend

The lowest-covered executable files in this report include:

| File, relative to `backend/` | Coverage |
| --- | --- |
| `modules/categories/management/commands/seed_categories.py` | 79% |
| `modules/common/forms.py` | 79% |
| `modules/categories/domain/rules.py` | 80% |
| `modules/rules/queries.py` | 81% |

These per-file figures are rounded by the terminal report.

Production settings now report 98% coverage. The backend configuration captures subprocess coverage, including checks that load production settings in separate Python processes.

### Frontend

Executable files reporting 0% statement coverage include:

- `src/main.tsx`.
- `src/shared/api/health.ts`.
- `scripts/usability/preview.mjs`.
- `scripts/usability/report.mjs`.
- `scripts/usability/runs-file.mjs`.

Other lower-covered files include:

| File, relative to `frontend/` | Statement coverage |
| --- | --- |
| `src/features/households/noticeApi.ts` | 76.11% |
| `src/areas/store/pages/usePickupClock.ts` | 76.92% |
| `src/areas/staff/pages/WalkIn/Notices.tsx` | 79.48% |
| `src/shared/auth/authContext.ts` | 80% |
| `src/shared/forms/MoneyField.tsx` | 83.33% |
| `src/areas/staff/pages/WalkIn/ReviewStep.tsx` | 84.21% |

Type-only and generated entries with no executable statements should not be interpreted as uncovered application behavior merely because the report displays 0%.

## Measurement scope
Coverage measures executed code, not complete correctness. Container, release-image, security-scan and real photo-link-expiry checks provide additional verification described in [[Continuous Integration]].