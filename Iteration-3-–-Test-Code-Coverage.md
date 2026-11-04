Coverage at the end of the iteration, from CI on the last pull request ([#649](https://github.com/B-A-D-R-SL/iris/pull/649), commit [d7e3be1](https://github.com/B-A-D-R-SL/iris/commit/d7e3be1), which contains all of `main`). Minimums are on [[Code Quality]].

| Where | Coverage | Minimum | Status |
| --- | --- | --- | --- |
| Backend (lines and branches) | 92.8% | 70% | Passes |
| Frontend (statements) | 93.2% | None yet | |
| SonarQube, new code on `main` | 91.2% | 80% | Passes the quality gate |
| SonarQube, code changed in #649 | 92.3% | 80% | Passes the quality gate |
| SonarQube, whole project on `main` | 90.3% | | |

Frontend detail: 93.2% statements, 88.2% branches, 92.7% functions, 94.0% lines.

The SonarQube figures for `main` were taken before #649 was merged.

## Compared with Iteration 2

| Where | Iteration 2 | Iteration 3 |
| --- | --- | --- |
| Backend | 84.4% | 92.8% |
| Frontend (statements) | 77.8% | 93.2% |
| SonarQube, new code | 67.6% (failed the gate) | 91.2% (passes) |
| SonarQube, whole project | 70.3% | 90.3% |

## Not covered yet

- **Backend:**
  - Not tested (0%): production and test settings, and the ASGI and WSGI entry points.
  - Lowest covered modules: `rules/queries.py` (73%), the SMTP mailer adapter (79%), the `seed_categories` command (79%), `eligibility/services.py` (81%), the `seed_rules` command (83%).
- **Frontend:**
  - Not tested (0%): the app entry point (`main.tsx`), `shared/api/health.ts`, and the time-to-post report scripts (`preview.mjs`, `report.mjs`, `runs-file.mjs`).
  - Lowest covered files: `authContext.ts` (80%), `MoneyField.tsx` (83%), the walk-in `ReviewStep.tsx` (84%).
