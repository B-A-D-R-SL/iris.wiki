Every library, tool and base image Iris depends on directly, with its licence and why it's there. Sources: [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml), [frontend/package.json](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/package.json), the three Dockerfiles ([root](https://github.com/B-A-D-R-SL/iris/blob/main/Dockerfile), [backend](https://github.com/B-A-D-R-SL/iris/blob/main/backend/Dockerfile), [frontend](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/Dockerfile)) and [docker-compose.yml](https://github.com/B-A-D-R-SL/iris/blob/main/docker-compose.yml).

- The "Version" column is the constraint in the manifest. Exact versions are pinned in the lock files ([`uv.lock`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/uv.lock), [`pnpm-lock.yaml`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/pnpm-lock.yaml)), and CI installs with `--locked` / `--frozen-lockfile`.
- Licences were read on November 17, 2026 from each installed package's own metadata (Python `importlib.metadata`, `node_modules/<package>/package.json`).
- Runtimes: Python 3.13, Node 24 with pnpm, uv 0.12 for Python installs.
- Why the overall stack: [ADR 0001](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md) and [[Architecture Overview]].

## Attribution

Iris itself is released under the [MIT License](https://github.com/B-A-D-R-SL/iris/blob/main/LICENSE) ([[MIT License]]). Every dependency below keeps its own licence. All of them are permissive (MIT, BSD, Apache-2.0, OFL, MIT-CMU, MPL-2.0) except psycopg, which is LGPL-3.0: Iris only imports it as an unmodified library, which the LGPL allows without changing Iris's licence. MPL-2.0 (axe-core) is used only in tests and is not shipped.

No third-party source code is copied into the repository: a search on November 17, 2026 for "adapted from", "copied from", "ported from" and "source:" in source files found only references to the team's own files.

## Main framework choices

The "Source" column says where the reason comes from. ADR 0001 compares the overall stack with alternatives; for the libraries it only names, the reason given is the team's, written down here for the first time (November 17, 2026), and no formal comparison was recorded at the time.

| Choice | Main alternative | Why | Source |
| --- | --- | --- | --- |
| Django | Spring Boot, ASP.NET, NestJS | Admin, security and migrations built in; Python suits the notice-reading work | ADR 0001 |
| PostgreSQL 17 with plain Python rules | Supabase (backend-as-a-service) | Rules stay in tested, versioned Python, not SQL; one database and one atomic update protect the last unit | ADR 0001 |
| One container on Azure App Service | Microservices, serverless functions | Cheaper and easier to hand over; serverless has cold starts, hard local testing and awkward transactions | ADR 0001 |
| Procrastinate | A separate broker (for example Celery with Redis) | ADR 0001 picks a "job queue in PostgreSQL": no extra service to host or pay for | ADR 0001 (the Celery comparison is the team's) |
| Django REST Framework | Plain Django views | Serializers validate input before services run; permission classes check access on every view | Team |
| django-allauth (headless) | Writing our own sign-in | Maintained sign-in, invitations and password reset callable from React | Team |
| React 19 + TypeScript + Vite | Not compared | The team's existing skills; one typed single-page app | Team |
| Mantine | Building our own components | Ready accessible components and a theme the palette plugs into ([[UI Design Overview]]) | Team |
| TanStack Query | Hand-written fetch state | Caching, loading and error states for every API call | Team |

## Backend: runtime

| Library | Version | Licence | Used for |
| --- | --- | --- | --- |
| Django | >=6.1,<6.2 | BSD-3-Clause | Web framework: models, migrations, admin site, settings |
| djangorestframework | >=3.18.3 | BSD-3-Clause | The REST API: serializers, views, permissions, throttling |
| django-allauth[headless] | >=65.19.7 | MIT | Sign-in, invitations and password reset through an API |
| drf-spectacular | >=0.30.0 | BSD-3-Clause | OpenAPI schema at `/api/schema/` and the docs at `/api/docs/` |
| procrastinate[django] | >=3.10.0 | MIT | Background jobs stored in PostgreSQL (email delivery, cleanup) |
| psycopg[binary] | >=3.3.6 | LGPL-3.0-only | PostgreSQL driver |
| django-environ | >=0.14.0 | MIT | Settings and secrets from environment variables |
| argon2-cffi | >=25.1.0 | MIT | Argon2 password hashing (`PASSWORD_HASHERS`) |
| jsonschema | >=4.26,<5 | MIT | Validating rule settings, and the API schema in tests |
| pillow | >=13.0,<14 | MIT-CMU | Checking and re-encoding listing photos ([`adapters/photos.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/photos.py)) |
| azure-storage-blob | >=12.31,<13 | MIT | Private Blob Storage for notices and listing photos |
| azure-communication-email | >=1.1,<2 | MIT | Sending email through Azure Communication Services |
| gunicorn | >=23,<24 | MIT | Web server in the release image |
| whitenoise | >=6.12,<7 | MIT | Serves the built React app and static files from Django |
| pyyaml | >=6,<7 | MIT | Reading the category seed file |

## Backend: development

| Library | Version | Licence | Used for |
| --- | --- | --- | --- |
| pytest | >=9.1.1 | MIT | Test runner |
| pytest-django | >=4.14.0 | BSD | Django test database and settings for pytest |
| pytest-cov | >=7.1.0 | MIT | Coverage, with the 70% gate in CI |
| factory-boy | >=3.3.3 | MIT | Test data factories |
| ruff | >=0.16.10 | MIT | Lint and format |
| mypy | >=2.4.0 | MIT | Type checking |
| django-stubs | >=6.1,<6.2 | MIT | Django types for mypy |
| types-jsonschema | >=4.26,<5 | Apache-2.0 | jsonschema types for mypy |
| import-linter | >=2.15 | BSD-2-Clause | Module boundary contracts |
| vulture | >=2.16 | MIT | Finding unused code |
| pip-audit | >=2.10.1 | Apache-2.0 | Known-vulnerability audit in CI |

Mocking: backend tests use Python's standard `unittest.mock` and pytest's `monkeypatch`, plus in-memory fakes for the outside services (file storage, photos, email) behind the adapters in [`backend/adapters`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/adapters). No test calls a real Azure service.

## Frontend: runtime

| Library | Version | Licence | Used for |
| --- | --- | --- | --- |
| react, react-dom | ^19.2.8 | MIT | User interface |
| @mantine/core, hooks, form, dates | ^9.7.1 | MIT | UI components, form state, date inputs |
| dayjs | ^1.11.23 | MIT | Date handling for Mantine dates and the walk-in form |
| @tanstack/react-query | ^5.104.1 | MIT | Fetching and caching API data |
| react-router | ^8.4.0 | MIT | Routes per area |
| i18next, react-i18next | ^26.4.2, ^17.0.16 | MIT | French and English text |
| @tabler/icons-react | ^3.50.0 | MIT | Icons |
| @fontsource/inter | ^5.3.0 | OFL-1.1 | The Inter font, bundled so no request goes to a font service ([`main.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/main.tsx)) |
| @zxing/browser | ^0.2.1 | MIT | Reading the pickup QR code with the store's camera ([`PickupScanner.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/store/components/PickupScanner.tsx)) |

## Frontend: development

| Library | Version | Licence | Used for |
| --- | --- | --- | --- |
| typescript | ~6.0.2 | Apache-2.0 | Types |
| vite, @vitejs/plugin-react | ^8.3.0, ^6.1.1 | MIT | Build and dev server |
| vitest, @vitest/coverage-v8 | ^5.0.4 | MIT | Tests and coverage |
| @testing-library/react, jest-dom, user-event | ^16.3.3, ^7.0.1, ^14.6.7 | MIT | Rendering components and simulating users in tests |
| jsdom | ^30.1.2 | MIT | Browser environment for tests |
| axe-core | ^4.14.0 | MPL-2.0 | Accessibility checks in component tests |
| eslint, @eslint/js, typescript-eslint | ^10.15.0, ^10.0.1, ^8.69.0 | MIT | Lint |
| eslint-plugin-react-hooks, eslint-plugin-react-refresh | ^7.1.1, ^0.5.6 | MIT | React lint rules |
| eslint-config-prettier, prettier | ^10.1.8, ^3.9.9 | MIT | Format |
| globals | ^17.12.0 | MIT | Global names for ESLint |
| openapi-typescript | 6.7.6 | MIT | TypeScript types generated from the OpenAPI schema |
| @types/node, @types/react, @types/react-dom | ^24.13.3, ^19.2.18, ^19.2.7 | MIT | Types |

Mocking: frontend tests use Vitest's `vi.fn` / `vi.mock` and replace `fetch` per test; no extra mocking library.

## Base images and local services

| Image | Where | Licence of the main software | Used for |
| --- | --- | --- | --- |
| `python:3.13-slim` (pinned by digest in the root Dockerfile) | Release and backend images | PSF License (Python), Debian packages under their own licences | Backend runtime |
| `node:24-alpine` (pinned by digest in the root Dockerfile) | Release and frontend images | MIT (Node.js) | Building the React app |
| `postgres:17` | Compose | PostgreSQL License | Local database |
| `mcr.microsoft.com/azure-storage/azurite:3.35.0` | Compose | MIT | Local Blob Storage emulator |
| `axllent/mailpit:v1.27.4` | Compose | MIT | Local email catcher |

The release image is published to the GitHub Container Registry (`ghcr.io/b-a-d-r-sl/iris`, [release-image workflow](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/release-image.yml)).

## Spike tools (not part of the app)

The two folders under [`tools/`](https://github.com/B-A-D-R-SL/iris/tree/main/tools) have their own `pyproject.toml` and are never installed with the app.

| Tool | Libraries (licence) |
| --- | --- |
| [`tools/mock_notices`](https://github.com/B-A-D-R-SL/iris/blob/main/tools/mock_notices/pyproject.toml): fictional notices of assessment | faker (MIT), pillow (MIT-CMU), pypdfium2 (BSD-3-Clause and Apache-2.0), reportlab (BSD) |
| [`tools/notice_reading_spike`](https://github.com/B-A-D-R-SL/iris/blob/main/tools/notice_reading_spike/pyproject.toml): SET-19 notice-reading spike ([[Notice Reading]]) | azure-ai-documentintelligence (MIT), google-genai (Apache-2.0), google-auth (Apache-2.0), httpx (BSD-3-Clause), pillow (MIT-CMU), pypdfium2 (BSD-3-Clause and Apache-2.0) |

Dependency updates and vulnerability checks are described on [[Continuous Integration]].
