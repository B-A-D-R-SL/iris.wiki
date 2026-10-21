Coverage at the end of the iteration (commit [27a2036](https://github.com/B-A-D-R-SL/iris/commit/27a2036)). Minimums are on [[Code Quality]].

| Where | Coverage | Minimum | Status |
| --- | --- | --- | --- |
| Backend (lines and branches) | 84.4% | 70% | Passes |
| Frontend (statements) | 77.8% | None yet | |
| SonarQube, new code | 67.6% | 80% | Fails the quality gate |
| SonarQube, whole project | 70.3% | | |

Frontend detail: 77.8% statements, 83.3% branches, 75% functions, 77.1% lines.

## Not covered yet

- **Backend:** production and local settings, the ASGI and WSGI entry points, and the base email adapter.
- **Frontend:** the app entry point (`main.tsx`), `App.tsx` and `providers.tsx`.
