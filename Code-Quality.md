The tools that keep Iris's code consistent, and where each is configured. All of them run in [[Continuous Integration]] on every pull request.

Reviewed: December 23, 2026, against `main` ([`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27)).

## Linters, formatters and static analysis

| Tool | Part | What it checks | Configuration | CI step |
| --- | --- | --- | --- | --- |
| Ruff (lint) | Backend, `.github/scripts` | Default rules plus time zones (`DTZ`), banned APIs (`TID251`), magic numbers in `domain/` (`PLR2004`), PEP 8 names (`N`), cyclomatic complexity at most 15 (`C901`) | `[tool.ruff.lint]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `ruff check` |
| Ruff (format) | Backend, `.github/scripts` | Code formatting | [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `ruff format --check` |
| mypy with django-stubs | Backend | Static types | `[tool.mypy]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `mypy .` |
| import-linter | Backend | Module boundaries (4 contracts): adapters don't import the Django project; modules talk only through public services and queries; domain code has no framework or infrastructure imports; only the seed command imports module models | `[tool.importlinter]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `lint-imports` |
| vulture | Backend | Dead code (confidence 80% or more) | `[tool.vulture]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `vulture` |
| Django checks | Backend | Missing migrations; production deployment settings | [production.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/production.py) | `makemigrations --check`, `check --deploy` |
| ESLint | Frontend | TypeScript and React rules. Outside tests: functions at most 50 lines, complexity at most 15, and each layer (`app`, `areas`, `features`, `shared`) imports only from the layers below it | [frontend/eslint.config.js](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js) | `pnpm lint` |
| Prettier | Frontend | Code formatting | [.prettierrc.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/.prettierrc.json), [.prettierignore](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/.prettierignore) | `pnpm format:check` |
| TypeScript (`tsc`) | Frontend | Static types in strict mode | [tsconfig.app.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/tsconfig.app.json), [tsconfig.node.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/tsconfig.node.json) | `pnpm typecheck` |
| API types check | Backend and frontend | The frontend's API types, generated from the backend's schema, are up to date | [gen-api.mjs](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/scripts/gen-api.mjs) | `pnpm gen:api --check`, in the `backend` job |
| SonarQube Cloud | Whole repository | Bugs, vulnerabilities, code smells, duplication, coverage, security hotspots | [sonar-project.properties](https://github.com/B-A-D-R-SL/iris/blob/main/sonar-project.properties) | `sonar` job |

Ruff also enforces some of the [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md):

- no dates or times without a time zone (rule 6)
- money never stored as a float or decimal (rule 6)
- outside services called only through adapters: `requests`, `httpx`, `urllib.request` and `smtplib` are banned outside `adapters/` (rule 9)
- no magic numbers in business-rule code under `domain/` (rule 2)
- no fixed sleeps (`time.sleep` banned outside `adapters/`)

## Size and complexity limits

| Limit | Backend | Frontend |
| --- | --- | --- |
| 500 lines per file | CodeRabbit | CodeRabbit |
| 50 lines per function | CodeRabbit | ESLint and CodeRabbit |
| Complexity of 15 | Ruff and CodeRabbit | ESLint and CodeRabbit |

CodeRabbit's "Size and complexity" check ([.coderabbit.yaml](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml)) looks at the code each pull request adds or changes, and requests changes when it fails. Code over a limit passes only if a comment next to it gives a specific technical reason.

State of `main` on December 23, 2026:

- **Frontend:** no component is excused from the limits any more. At the end of Release 1, [eslint.config.js](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js) listed 8 components that were over them. The list has been empty since FIX-28 ([#694](https://github.com/B-A-D-R-SL/iris/issues/694), merged on December 6, 2026 in [#817](https://github.com/B-A-D-R-SL/iris/pull/817)).
- **Backend:** three functions outside the tests are over 50 lines. `_deliver` in [notifications/tasks.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) (80 lines) and `send` in [mailer/azure.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/azure.py) (58) have their reason written next to the code. `_plan_member_edits` in [_draft_members.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/_draft_members.py) (52) has none. Five test functions are also over the limit, by 1 to 12 lines.
- **Files:** one source file is over 500 lines, the test file [test_suspension_api.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_suspension_api.py) (541).
- **Planned in Iteration 7:** FIX-41 ([#890](https://github.com/B-A-D-R-SL/iris/issues/890)) shortens `_plan_member_edits` and splits the test file. FIX-39 ([#888](https://github.com/B-A-D-R-SL/iris/issues/888)) makes room in three files that are close to 500 lines.

The measures at the end of each iteration are on its refactoring report ([[Iteration 6 – Refactoring Report]]).

## Logging

| Part | Utility | Configuration |
| --- | --- | --- |
| Backend | Python `logging`. Every record goes to one console handler as one JSON line, written by `JsonLogFormatter`, which keeps only an allowlist of fields (for example event name, level, logger, route, method, status code, duration and opaque IDs) and drops message text and personal data. `QueueLogPrivacyFilter` applies the same rule to the job queue's loggers. Request status codes map to levels: 5xx is ERROR, 4xx is WARNING. The normal session check of a signed-out visitor (401) is INFO. | `LOGGING` in [backend/iris/settings/base.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py); formatter and filters in [backend/iris/observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/observability.py) |
| Frontend | `logger` accepts only a fixed list of events and is the only place that calls `console` | [frontend/src/shared/logger.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/logger.ts) |

Tests: [test_observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_observability.py), [test_failure_logging.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_failure_logging.py), [logger.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/logger.test.ts). No `print` is used in production backend code. More on [[Security]] (SEC-09) and [[Infrastructure & Tools]].

**Known gap:** two events are never written, `reservation_cancelled` (US-43) and `pickup_windows_closed` (US-46). They are logged at INFO by two loggers of the reservations module that have no level in `LOGGING`, so only WARNING and above gets through ([[Iteration 6 – Bug Report]]).

## Coverage

| Where | Minimum | On `main`, December 15, 2026 |
| --- | --- | --- |
| Backend, in CI | 70% total; CI fails below (`fail_under` in [pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml)) | 96.74% |
| Frontend, in CI | Measured, no minimum set | 95.91% of statements |
| SonarQube quality gate | 80% on new code | 95.6% |

The values come from [CI run 49720630785](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785) and SonarQube Cloud; the details are on [[Iteration 6 – Test Code Coverage]]. Tools and reports are on [[Testing Plan]]; the team's rules are on [[Rules]].

## SonarQube Cloud

Pull requests and `main` are scanned after the `backend` and `frontend` jobs pass ([dashboard](https://sonarcloud.io/project/overview?id=B-A-D-R-SL_iris), [setup guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/sonarqube-cloud.md)). The whole repository is analysed; tests and generated folders are excluded, and `tools/`, `.github/scripts/` and migrations are left out of coverage. The job waits for the quality gate and fails if it fails, but it is not a required check for merging.

The quality gate checks new code (confirmed through SonarQube Cloud's public project status on December 23, 2026). On `main`, new code is everything changed since October 14, 2026, and the gate passes:

| Condition | On `main` |
| --- | --- |
| Reliability, security and maintainability rated A | A for all three |
| Coverage at least 80% | 95.6% |
| Duplication at most 3% | 0.2% |
| Every security hotspot reviewed | 100% |

The last analysis of `main` (December 15, 2026, `09bab27`) covers 40,116 lines of code. It shows 0 bugs, 0 vulnerabilities, 0 code smells and 0.5% duplication.
