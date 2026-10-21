The libraries Iris depends on directly, from [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml) and [frontend/package.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/package.json). Versions are pinned in the lock files (`uv.lock`, `pnpm-lock.yaml`). Why this stack: [[Architecture Overview]]. Each library keeps its own license ([[MIT License]]).

Runtimes: Python 3.13, Node 24 with pnpm 10.

## Backend

| Library | Used for |
| --- | --- |
| Django 6.1 | Web framework: database models, migrations, admin site, settings |
| Django REST Framework | The REST API |
| django-allauth (headless) | Sign-in and accounts |
| drf-spectacular | OpenAPI schema and API docs |
| Procrastinate | Background jobs, stored in PostgreSQL |
| psycopg | PostgreSQL driver |
| django-environ | Settings from environment variables |
| jsonschema | Validating rule settings, and the API schema in tests |

Development: pytest, pytest-django, pytest-cov and factory_boy (tests); Ruff (lint and format); mypy with django-stubs and types-jsonschema (types); import-linter (module boundaries); pip-audit (vulnerability audit).

## Frontend

| Library | Used for |
| --- | --- |
| React 19 | User interface |
| Mantine | UI components |
| TanStack Query | Fetching and caching data from the API |
| React Router | Routing between pages |
| i18next, react-i18next | French and English text |

Development: TypeScript and Vite (build and dev server); Vitest, Testing Library and jsdom (tests and coverage); ESLint and Prettier (lint and format); openapi-typescript (generated API types).
