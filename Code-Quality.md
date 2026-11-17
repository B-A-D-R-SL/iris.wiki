The tools that keep Iris's code consistent, and where each is configured. All of them run in [[Continuous Integration]] on every pull request.

Reviewed: November 17, 2026, against `main`.

## Linters, formatters and static analysis

| Tool | Part | What it checks | Configuration | CI step |
| --- | --- | --- | --- | --- |
| Ruff (lint) | Backend, `.github/scripts` | Default rules plus time zones (`DTZ`), banned APIs (`TID251`), magic numbers in `domain/` (`PLR2004`), PEP 8 names (`N`), cyclomatic complexity at most 15 (`C901`) | `[tool.ruff.lint]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `ruff check` |
| Ruff (format) | Backend, `.github/scripts` | Code formatting | [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `ruff format --check` |
| mypy with django-stubs | Backend | Static types | `[tool.mypy]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `mypy .` |
| import-linter | Backend | Module boundaries (4 contracts): adapters don't import the Django project; modules talk only through public services and queries; domain code has no framework or infrastructure imports; only the seed command imports module models | `[tool.importlinter]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `lint-imports` |
| vulture | Backend | Dead code (confidence 80% or more) | `[tool.vulture]` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) | `vulture` |
| Django checks | Backend | Missing migrations; production deployment settings | [production.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/production.py) | `makemigrations --check`, `check --deploy` |
| ESLint | Frontend | TypeScript and React rules, functions at most 50 lines, complexity at most 15 (tests excluded) | [frontend/eslint.config.js](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js) | `pnpm lint` |
| Prettier | Frontend | Code formatting | [.prettierrc.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/.prettierrc.json), [.prettierignore](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/.prettierignore) | `pnpm format:check` |
| TypeScript (`tsc`) | Frontend | Static types in strict mode | [tsconfig.app.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/tsconfig.app.json), [tsconfig.node.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/tsconfig.node.json) | `pnpm typecheck` |
| SonarQube Cloud | Whole repository | Bugs, vulnerabilities, code smells, duplication, coverage, security hotspots | [sonar-project.properties](https://github.com/B-A-D-R-SL/iris/blob/main/sonar-project.properties) | `sonar` job |

The frontend's ESLint configuration lists 8 existing components that are above the function-size or complexity limit, each with its current size, so they can't grow ([eslint.config.js](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js)). They are still over the limit and need to be split.

Ruff also enforces some of the [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md):

- no dates or times without a time zone (rule 6)
- money never stored as a float or decimal (rule 6)
- outside services called only through adapters: `requests`, `httpx`, `urllib.request` and `smtplib` are banned outside `adapters/` (rule 9)
- no magic numbers in business-rule code under `domain/` (rule 2)
- no fixed sleeps (`time.sleep` banned outside `adapters/`)

## Logging

| Part | Utility | Configuration |
| --- | --- | --- |
| Backend | Python `logging`. Every record goes to one console handler as one JSON line, written by `JsonLogFormatter`, which keeps only an allowlist of fields (for example event name, level, logger, route, method, status code, duration and opaque IDs) and drops message text and personal data. `QueueLogPrivacyFilter` applies the same rule to the job queue's loggers. Request status codes map to levels: 5xx is ERROR, 4xx is WARNING. | `LOGGING` in [backend/iris/settings/base.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py); formatter and filters in [backend/iris/observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/observability.py) |
| Frontend | `logger` accepts only a fixed list of events and is the only place that calls `console` | [frontend/src/shared/logger.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/logger.ts) |

Tests: [test_observability.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_observability.py), [test_failure_logging.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_failure_logging.py), [logger.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/logger.test.ts). No `print` is used in production backend code. More on [[Security]] (SEC-09) and [[Infrastructure & Tools]].

## Coverage

| Where | Minimum |
| --- | --- |
| Backend, in CI | 70% total; CI fails below (`fail_under` in [pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml)) |
| Frontend, in CI | Measured, no minimum set |
| SonarQube quality gate | 80% on new code |

Tools and reports are on [[Testing Plan]]; the team's rules are on [[Rules]].

## SonarQube Cloud

Pull requests and `main` are scanned after the `backend` and `frontend` jobs pass ([dashboard](https://sonarcloud.io/project/overview?id=B-A-D-R-SL_iris), [setup guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/sonarqube-cloud.md)). The whole repository is analysed; tests and generated folders are excluded, and `tools/` is left out of coverage. The job waits for the quality gate and fails if it fails, but it is not a required check for merging.

The quality gate checks new code (confirmed through SonarQube Cloud's public project status on November 17, 2026):

- reliability, security and maintainability rated A
- coverage at least 80%
- duplication at most 3%
- every security hotspot reviewed
