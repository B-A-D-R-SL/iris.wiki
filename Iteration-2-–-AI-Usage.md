**Release 1** · October 7 to 20, 2026 · [Iteration 2 milestone](https://github.com/B-A-D-R-SL/iris/milestone/32)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected. The files list and the original,
longer record are collapsed under each entry.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-11 B.A.D.R. set up as the first store](#us-11-badr-set-up-as-the-first-store) | @leonlolleonlol | ChatGPT (OpenAI) | 50% or more | [#606](https://github.com/B-A-D-R-SL/iris/pull/606) |
| [SET-01 Development setup: backend, frontend and Docker](#set-01-development-setup-backend-frontend-and-docker) | @DaniK1001 | ChatGPT (OpenAI) | 50% or more | [#593](https://github.com/B-A-D-R-SL/iris/pull/593) |
| [SET-02 CI workflow and branch protection](#set-02-ci-workflow-and-branch-protection) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#598](https://github.com/B-A-D-R-SL/iris/pull/598) |
| [SET-05 and SET-06 Database schema, ERD and architecture diagrams](#set-05-and-set-06-database-schema-erd-and-architecture-diagrams) | @markantoun0 | ChatGPT (OpenAI) and OpenAI Codex | 50% or more | [#599](https://github.com/B-A-D-R-SL/iris/pull/599) |
| [SET-08 Low-income thresholds and Git hooks](#set-08-low-income-thresholds-and-git-hooks) | @leonlolleonlol | ChatGPT (OpenAI) | 50% or more | [#603](https://github.com/B-A-D-R-SL/iris/pull/603) |
| [SET-09 Mock notices of assessment](#set-09-mock-notices-of-assessment) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#592](https://github.com/B-A-D-R-SL/iris/pull/592) |
| [SET-12 Listing categories and safety lists](#set-12-listing-categories-and-safety-lists) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#600](https://github.com/B-A-D-R-SL/iris/pull/600) |
| [SET-13 Glossary and French/English terminology](#set-13-glossary-and-frenchenglish-terminology) | @VladShteren | ChatGPT (OpenAI) | 50% or more | [#594](https://github.com/B-A-D-R-SL/iris/pull/594) |
| [SET-15 API conventions, OpenAPI and TypeScript client](#set-15-api-conventions-openapi-and-typescript-client) | @VladShteren | ChatGPT (OpenAI) and OpenAI Codex | 50% or more | [#604](https://github.com/B-A-D-R-SL/iris/pull/604) |
| [SET-32 SonarQube Cloud quality gate](#set-32-sonarqube-cloud-quality-gate) | @VladShteren | ChatGPT (OpenAI) | 50% or more | [#605](https://github.com/B-A-D-R-SL/iris/pull/605) |

## User stories

### US-11 B.A.D.R. set up as the first store

**Story** [#439](https://github.com/B-A-D-R-SL/iris/issues/439) (tasks [#441](https://github.com/B-A-D-R-SL/iris/issues/441), [#442](https://github.com/B-A-D-R-SL/iris/issues/442)) · **Pull request** [#606](https://github.com/B-A-D-R-SL/iris/pull/606) (merged Oct 21) · **Directed by** @leonlolleonlol · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) produced the US-11 Store model with its UUID ID, one-B.A.D.R. constraint and case-insensitive email, the migration, admin registration routed through `stores.services`, `StoreFactory`, the idempotent `seed_badr_store` command, and the model, seed and admin tests. Leon set each task's scope, had the plans checked against `Iris-Requirements.md` and the architecture, database and API documents, approved them before implementation, and kept the REST endpoint out of US-11.

**How we verified it**

- Nine focused model and admin tests passed against PostgreSQL, covering validation, the database uniqueness constraint, admin permissions and case-insensitive email, with 96% Store-module coverage.
- `test_seed_badr_store.py` checked the exact placeholder address from [#442](https://github.com/B-A-D-R-SL/iris/issues/442), repeat runs, retained administrator edits and an unaffected partner store; eleven focused Store tests passed.
- Bilingual admin form tests checked the approved translated labels and that `is_badr` cannot be edited; all 65 backend tests passed with 84.90% coverage.
- The migration applied cleanly to PostgreSQL, `makemigrations --check --dry-run` found no changes, and Ruff, mypy and the API generator check passed.

**Problems found and corrections**

- The first work added production code beyond the T-02.11.1 test task; it was removed, and the local demo migration and seed were reversed.
- Django's `ModelAdmin` cannot be subscripted at runtime, so the annotation was removed; the generated migration also needed a `CITextExtension` operation before creating the table.
- Leon raised a CodeRabbit finding on untranslated admin text; lazy translation with Store-specific context fixed it after a test run caught Django's generic "Adresse e-mail" wording.
- At Leon's request, direct admin form tests replaced the admin HTTP-to-database integration test, and the REST endpoint tests became a US-14 comment.
- CI found an import-order error in the generated migration and stale API types after the language change; the migration was sorted and `generated.d.ts` regenerated.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/stores/tests/test_store.py`
- `test_seed_badr_store.py`
- `test_admin.py`
- `test_api.py` (US-14 comment only)
- `backend/modules/stores/{__init__.py,apps.py,fields.py,models.py,services.py,admin.py,migrations/0001_initial.py,locale/fr/LC_MESSAGES/,tests/factories.py}`
- `backend/iris/settings/base.py`
- `frontend/src/shared/api/generated.d.ts`
- focused test additions
- `backend/modules/stores/management/`
- `backend/modules/stores/services.py`
- `backend/modules/stores/tests/test_seed_badr_store.py`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-02.11.1 B.A.D.R. first store tests (#439)**

- Level: 50% or more AI-generated
- Pull request: [#606](https://github.com/B-A-D-R-SL/iris/pull/606); model, seed, and admin tests pass

---

**From the AI_USAGE.md table: T-02.11.2 Store model and migration (#441)**

- Level: 50% or more AI-generated (generated migration and API declarations exempt; compiled catalog generated from the marked `.po` source)
- Pull request: [#606](https://github.com/B-A-D-R-SL/iris/pull/606)

---

**From the AI_USAGE.md table: T-02.11.3 B.A.D.R. seed (#442)**

- Level: 50% or more AI-generated
- Pull request: [#606](https://github.com/B-A-D-R-SL/iris/pull/606)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-02.11.1 B.A.D.R. first store tests (#439)**

- **What the AI produced:** tests covering the Store fields and one-B.A.D.R. constraint, an idempotent seed, and Django admin access. `test_api.py` records only a comment for the later US-14 Store REST endpoint tests.
- **Leon's direction:** use the documented local administrator credentials for the admin test, with an isolated PostgreSQL test database. Keep this task limited to US-11 tests; the Store model, seed command, admin registration, migration, and app setup belong to the build tasks.
- **How we verified it:** the original model, seed, and admin tests passed against a temporary Store implementation, which was removed at Leon's request. With the #441 model in place, nine focused model and admin tests passed against PostgreSQL with 96% Store-module coverage. The seed test passes with #442; teammate review remains pending.
- **Problems found and corrections:** the initial work included production code beyond T-02.11.1. It was removed, and the local demo migration and seed were reversed. The seed test now checks the exact placeholder address from issue #442. At Leon's request, the admin HTTP-to-database integration test was replaced by direct admin form tests. REST endpoint tests were later reduced to a US-14 comment after reviewing the team requirements and architecture.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-02.11.2 Store model and migration (#441)**

- **What the AI produced:** a PostgreSQL-backed Store model with UUID ID, the partial one-B.A.D.R. constraint, case-insensitive `citext` email, Django admin registration routed through `stores.services`, an initial migration, app configuration, and a reusable `StoreFactory`.
- **Leon's contribution:** Leon supplied the #441 task scope, checked the proposed work against `Iris-Requirements.md` and the team architecture, database, and API documents, and kept the REST endpoint out of this model task. He requested a revised plan, reviewed the staged partner-application foreign key and service-layer admin writes, and approved implementation.
- **How we verified it:** the Store migration applied cleanly to local PostgreSQL; `makemigrations --check --dry-run` found no changes; nine focused tests passed, including validation, the database uniqueness constraint, admin permissions, and case-insensitive email. Focused coverage was 96%; Ruff and mypy passed on the Store module. A teammate's review is still needed.
- **Problems found and corrections:** Django's `ModelAdmin` cannot be subscripted at runtime, so its annotation was removed before generating the migration. The generated migration needed a `CITextExtension` operation before creating the table. The nullable `application_id` foreign key is staged for the PartnerApplication model rather than represented as an unvalidated UUID in #441.
- **PR review follow-up:** Leon brought a CodeRabbit finding about untranslated Django admin text and approved a minimal localization fix. The Store app name and postal-code validation message use lazy translation with a compiled French catalog; Django selects French by default and English from the request. That focused fix passed seven admin tests and all 63 backend tests, plus Ruff and mypy. Leon then requested the remaining Store admin labels in both languages. The Store field and model names now use lazy translation with Store-specific message context so project wording such as “Courriel” takes precedence over Django's generic translation. A label-only migration records the changes; bilingual admin form tests cover the approved labels. The first test run caught Django's generic “Adresse e-mail” translation, which was fixed with Store-specific context. The final run passed all 65 backend tests, Ruff, mypy, and the migration check. CI then found an import-order error in the generated migration; Leon reported it, and repository-wide Ruff lint and format checks passed after the migration was sorted and formatted.
- **PR CI follow-up:** Leon reported that a teammate's CodeRabbit suggestion made `is_badr` read-only in Django admin. The AI updated the bilingual admin test to verify the translated read-only label while checking that `is_badr` cannot be edited through the form. All 65 backend tests passed with 84.90% coverage; repository-wide Ruff lint and format, mypy, and migration checks passed. The suggestion commit's original subject failed the project's commit policy. With Leon's approval, its subject was reworded to follow the policy while preserving the teammate's author, code change, and a separate follow-up commit for the test correction.
- **Generated API types:** The next CI run found that narrowing Django's supported languages to English and French changed the OpenAPI `lang` enum. The AI exported the schema with test settings, ran the pinned `pnpm gen:api` generator in an isolated frontend container copy, and updated `frontend/src/shared/api/generated.d.ts`. The generator's check, frontend type check, and Prettier check passed.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-02.11.3 B.A.D.R. seed (#442)**

- **What the AI produced:** a `seed_badr_store` management command, a Store service that creates only a missing B.A.D.R. row, and tests for the exact placeholder address, repeat runs, retained administrator edits, and an unaffected partner store.
- **Leon's contribution:** Leon requested a plan based on the team requirements, architecture, database, and API documents, then reviewed and approved the plan before implementation. The real store details remain for B.A.D.R. to confirm.
- **How we verified it:** eleven focused Store tests passed against PostgreSQL, including both seed tests. Focused Store-module coverage was 96.59%; Ruff lint and formatting and mypy passed on the changed Python files. A teammate's review is still needed.
- **Problems found and corrections:** Ruff found an import ordering issue and mypy treated the test factory instance as a factory rather than a Store. Both were corrected before the final checks.

</details>

## Setup and tooling

### SET-01 Development setup: backend, frontend and Docker

**Story** [#373](https://github.com/B-A-D-R-SL/iris/issues/373) (tasks [#374](https://github.com/B-A-D-R-SL/iris/issues/374), [#375](https://github.com/B-A-D-R-SL/iris/issues/375), [#376](https://github.com/B-A-D-R-SL/iris/issues/376)) · **Pull request** [#593](https://github.com/B-A-D-R-SL/iris/pull/593) (merged Oct 13) · **Directed by** @DaniK1001 · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) generated the Django 6.1 backend and its environment settings, the React 19 frontend with Vite, Mantine, TanStack Query and French/English support, the five-service Docker Compose set-up with both Dockerfiles, an SMTP mailer adapter, JSON logging with request IDs, tests and the README, and helped debug them. Dani, owner of [#374](https://github.com/B-A-D-R-SL/iris/issues/374), [#375](https://github.com/B-A-D-R-SL/iris/issues/375) and [#376](https://github.com/B-A-D-R-SL/iris/issues/376), directed the work and ran the checks and container verification below.

**How we verified it**

- Four Vitest tests covered French as the default language, switching to English, a successful backend call and an unavailable backend; the build, ESLint and Prettier passed.
- All five containers started, and PostgreSQL, migrations, the health endpoint, development admin sign-in and SMTP delivery were checked; 13 backend tests passed with the observability tests added.
- pytest, Ruff, mypy and Django system checks passed, and Django reported no pending migrations after the hardening changes.

**Problems found and corrections**

- The SQLite fallback could not run Procrastinate's PostgreSQL-specific migrations, so PostgreSQL became required in every environment.
- Mantine needed `window.matchMedia`, which the test environment lacked, so the test set-up gained a mock.
- pnpm tried to reinstall dependencies without a terminal and Windows bind mounts slowed pages; installs moved into the image builds, and Docker Compose Watch replaced the mounts.
- Mounting allauth headless at both `/api/auth/` and `/_allauth/` caused six URL namespace warnings, so the legacy mount was removed.
- Ruff's format report panicked on a settings file with a UTF-8 byte-order mark; the file was replaced without the marker.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/settings/`
- `backend/manage.py`
- `backend/pyproject.toml`
- `backend/tests/test_backend_config.py`
- `backend/.env.example`
- `frontend/src/`
- `frontend/package.json`
- `frontend/vite.config.ts`
- `frontend/eslint.config.js`
- `frontend/.prettierrc.json`
- `backend/iris/{views.py,urls.py}`
- `docker-compose.yml`
- `backend/Dockerfile`
- `frontend/Dockerfile`
- `backend/adapters/mailer/`
- `backend/iris/management/commands/create_dev_admin.py`
- `backend/tests/test_platform_setup.py`
- `.env.example`
- `README.md`
- `backend/iris/observability.py`
- `backend/tests/test_observability.py`
- `backend/iris/settings/base.py`
- `frontend/src/shared/logger.ts`
- `frontend/src/shared/logger.test.ts`
- `backend/iris/urls.py`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-00.01.1 Backend project (#374)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`setup` branch)

---

**From the AI_USAGE.md table: T-00.01.2 Frontend project (#375)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`setup` branch)

---

**From the AI_USAGE.md table: T-00.01.3 Docker Compose and README (#376)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`setup` branch)

---

**From the AI_USAGE.md table: SET-01 Setup hardening (#373, #374–#376)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`setup` branch)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-00.01.1 Backend project (#374)**

- **What the AI produced:** the Django 6.1 backend using Python 3.13 and uv, environment-specific settings (`base`, `local`, `test`, `production`), configuration for Django REST Framework, django-allauth, drf-spectacular, Procrastinate, and PostgreSQL, along with automated tests and Ruff/mypy configuration.
- **How we verified it:** ran pytest, Ruff, mypy, and Django system checks. Verified PostgreSQL connectivity, successful database migrations, API documentation routing, and local Django startup.
- **Problems found and corrections:**
  - Django initially failed to load the secret key correctly. Fixed the environment configuration using `django-environ`.
  - PostgreSQL needed to be configured locally. Created a PostgreSQL 17 Docker container and successfully applied the database migrations.
  - The SQLite fallback was incompatible with Procrastinate's PostgreSQL-specific migrations. PostgreSQL is now required for all environments.
  - Fixed Ruff import-order warnings and reran the backend checks.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-00.01.2 Frontend project (#375)**

- **What the AI produced:** the React 19 frontend with TypeScript, Vite, Mantine UI, React Router, TanStack Query, and French/English internationalization. Also generated the homepage, backend health-check integration, automated tests, and frontend quality tooling.
- **How we verified it:** four Vitest tests passed before hardening, covering French as the default language, English switching, successful backend communication, and unavailable backend handling. Production build, ESLint, and Prettier checks also passed before hardening.
- **Problems found and corrections:**
  - Mantine required `window.matchMedia`, which was unavailable in the test environment. Added a mock to the test setup.
  - Configured the Vite API proxy to allow React to communicate with Django.
  - Resolved ESLint/Prettier compatibility issues and corrected formatting.
  - Enabled strict TypeScript type-checking in both the application and Node configuration files.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-00.01.3 Docker Compose and README (#376)**

- **What the AI produced:** the five-service Docker Compose environment (Django, React, PostgreSQL, Azurite, Mailpit), backend and frontend Dockerfiles, automatic migrations, development administrator creation, SMTP mailer adapter, integration tests, and updated README documentation.
- **How we verified it:** all five containers started; PostgreSQL, migrations, health endpoint, development admin authentication, and SMTP delivery were verified. Eight backend and four frontend tests passed before hardening, and 13 backend tests passed after adding observability tests. Additional formatting and typing verification remains in progress.
- **Problems found and corrections:**
  - pnpm attempted to reinstall dependencies without an interactive terminal. Moved dependency installation into image builds and reused the installed packages.
  - The frontend homepage timed out through host port `5173`. Changed the host port to `5174`.
  - Windows frontend bind mounts slowed page loading. Replaced them with Docker Compose Watch.
  - Fixed Ruff and mypy issues and excluded generated pnpm caches from formatting.
  - Azurite's SDK integration is deferred because the requested API version is unsupported by the emulator.
  - Updated the README with the Docker development workflow, credentials, ports, checks and current limitations.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-01 Setup hardening (#373, #374–#376)**

- **What the AI produced:** strict TypeScript configuration, PostgreSQL-only database settings, structured JSON logging with request IDs, an event-only frontend logger, a single allauth headless mount at `/api/auth/`, supporting tests, and documentation.
- **How we verified it:** after the first application, 13 backend pytest tests passed and Django reported no pending migrations. Additional Ruff, mypy, and Django routing issues were detected and corrected in a subsequent full-file replacement; the full suite must be rerun before committing.
- **Problems found and corrections:**
  - Mounting django-allauth headless under both `/api/auth/` and `/_allauth/` caused six URL namespace warnings. Removed the legacy mount.
  - Ruff required `datetime.UTC` instead of `timezone.utc`.
  - mypy could not infer the type of a test lambda. Replaced it with a typed callback.
  - Ruff's format report panicked on a file containing a UTF-8 byte-order mark. Replaced the affected production settings file without the marker and formatted relevant Django entry points.
  - The public authentication contract remains a SET-15 decision. Only routing changed; no custom authentication handlers were implemented.
  - Request logs exclude raw URL paths, query strings, request bodies, authorization tokens, and arbitrary message content to avoid exposing personal data.

</details>

### SET-02 CI workflow and branch protection

**Story** [#378](https://github.com/B-A-D-R-SL/iris/issues/378) (tasks [#379](https://github.com/B-A-D-R-SL/iris/issues/379), [#380](https://github.com/B-A-D-R-SL/iris/issues/380), [#381](https://github.com/B-A-D-R-SL/iris/issues/381)) · **Pull request** [#598](https://github.com/B-A-D-R-SL/iris/pull/598) (merged Oct 19) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote the `backend` and `frontend` jobs in `.github/workflows/ci.yml`, the 70% coverage gate and first import-linter contract in `backend/pyproject.toml`, the Vitest coverage settings, the `typecheck` and `test:coverage` scripts and the README CI section. Ammar directed the work and left the `main` ruleset ([#381](https://github.com/B-A-D-R-SL/iris/issues/381)) as a GitHub setting to apply after merge, because its required checks must first exist on `main`.

**How we verified it**

- Every CI step ran locally against PostgreSQL 17 and Node 24 before the pull request opened, with backend coverage at 74%.
- Negative checks confirmed that each gate failed: a Ruff error, a failing test, coverage below 70% and a TypeScript error each exited non-zero.
- The pull request's own CI and SonarCloud runs were the final check and caught the executable-bit and action-pinning problems below.

**Problems found and corrections**

- uv picked Python 3.14 on Windows because `backend/` cannot see the root `.python-version`; a new `backend/.python-version` pinned 3.13 to match CI and Docker.
- The first CI run failed because `backend/manage.py` had a shebang but no executable bit (Ruff EXE001 on Linux); it was marked executable in git.
- SonarCloud flagged unpinned third-party actions and `uv run` calls that could rebuild packages; every action was pinned to a full SHA, and installs used `uv sync --locked --no-build`.
- Prettier flagged every frontend file on Windows; the cause was CRLF line endings from `core.autocrlf`, not style, and `--end-of-line auto` passed.

<details>
<summary>Files with substantial AI help</summary>

- `.github/workflows/ci.yml`
- `backend/pyproject.toml` (coverage and import-linter settings)
- `frontend/vite.config.ts` (coverage settings)
- `frontend/package.json` (scripts)
- `README.md` (checks and CI section)

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-02 CI workflow and branch protection (#378, #379, #380, #381)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-02 CI workflow and branch protection (#378, #379, #380, #381)**

- **What the AI produced:** the `backend` and `frontend` jobs in `.github/workflows/ci.yml`, the coverage (70% minimum) and import-linter settings in `backend/pyproject.toml`, the Vitest coverage settings, the `typecheck` and `test:coverage` scripts, and the README CI section. The `main` ruleset (#381) is configured in the GitHub settings after this merges, not in code.
- **How we verified it:** ran every CI step locally against PostgreSQL 17 (Docker Compose) and Node 24 before opening the pull request; backend total coverage is 74%. Checked that each gate fails on bad input: a ruff error, a failing test, coverage below the minimum and a TypeScript error all exit non-zero. The pull request's own CI run is the final check.
- **Problems found and corrections:**
  - uv picked Python 3.14 for the backend on a Windows machine because the root `.python-version` is not seen from `backend/`. Added `backend/.python-version` (3.13) so local runs match CI and the Docker image; CI also pins 3.13.
  - Prettier reported every frontend file on Windows. The cause is `core.autocrlf` (CRLF in the working copy), not style: `prettier --check --end-of-line auto` passes, and the Linux runner checks out LF.
  - The first CI run failed: `backend/manage.py` has a shebang but was stored in git as not executable, which ruff (EXE001) only reports on Linux. Marked it executable in git (`git update-index --chmod=+x`).
  - SonarCloud failed the security rating on `ci.yml`: third-party actions not pinned to a commit and `uv run` calls that can re-resolve or build packages. Pinned every action to a full SHA, installed with `uv sync --locked --no-build` and called the tools straight from the synced environment.
  - `backend/modules/` does not exist yet, so the first import-linter contract only keeps `adapters/` independent of the Django project package. The module contracts are SET-14's job.

</details>

### SET-05 and SET-06 Database schema, ERD and architecture diagrams

**Story** [#384](https://github.com/B-A-D-R-SL/iris/issues/384) · **Pull request** [#599](https://github.com/B-A-D-R-SL/iris/pull/599) (merged Oct 18) · **Directed by** @markantoun0 · **AI tool** ChatGPT (OpenAI) and OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) and OpenAI Codex drafted the Release 1 database schema, ERD, domain model and migration order, plus the architecture documentation, Mermaid diagrams and PNG exports. Mark reviewed and changed the drafts to reflect member discussions and the agreed Release 1 scope, requested plain-language relationship explanations and consistent fields between Markdown and diagrams, and kept uncertain requirements open for team agreement.

**How we verified it**

- The documents were read, reviewed and modified to reflect member discussions and the agreed Release 1 scope.
- Ryan's review found category column names that conflicted with SET-12; Mark renamed them to match [#600](https://github.com/B-A-D-R-SL/iris/pull/600) in `02dc046` ([review](https://github.com/B-A-D-R-SL/iris/pull/599#discussion_r4303655383)).
- The initial diagrams rendered in Mermaid; the record noted that the final edited sources and exports still needed a consistency check.

**Problems found and corrections**

- The migration-order draft omitted models and fields; review identified them and clarified address storage, user names and Django password hashing.
- The system context did not connect the notice of assessment to Iris; the diagram was corrected.
- Eligibility called back into Households; the revised design passes decision inputs to Eligibility and removes that service dependency.
- Notification recipients were unclear; Mark renamed the actor "Proposed store manager", whose application email receives both approval and rejection notices ([comment](https://github.com/B-A-D-R-SL/iris/pull/599#issuecomment-6223957792)).
- Failed-pickup and no-show rules were undecided, so the documents mark the proposed handling for agreement and keep later features out of Release 1 flows.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-05 Database schema review and ERD (#384)**

- **What the AI produced:** 50% or more AI-generated drafts of the
  Release 1 database schema, ERD, domain model and migration order.
- **How we verified it:** documents were read, reviewed and modified
  to reflect member discussions and the agreed Release 1 scope.
- **Problems found and corrections:**
  - Reviewed missing fields and omitted models in the migration order.
  - Clarified address storage, user names and Django password hashing.
  - Improved diagram readability and relationship explanations.
  - Requested consistency between Markdown fields and diagrams.
  - Left uncertain requirements open for agreement before implementation.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-06 Architecture diagrams**

- **What the AI produced:** 50% or more AI-generated architecture
  documentation, Mermaid diagrams and PNG exports for Release 1.
- **How we verified it:** documents were read, reviewed and modified
  following member discussions. Initial diagrams were rendered in
  Mermaid; final edited sources and exports require a consistency check.
- **Problems found and corrections:**
  - Connected the notice of assessment to Iris in the system context.
  - Clarified approval and rejection notifications to the proposed
    store manager.
  - Revised the dependency design so Eligibility receives decision
    inputs without calling back into Households.
  - Documented proposed failed-pickup and no-show handling, with final
    rules to be agreed before implementation.
  - Kept later features, including strikes and AI registration,
    outside the active Release 1 flows.

</details>

### SET-08 Low-income thresholds and Git hooks

**Story** [#394](https://github.com/B-A-D-R-SL/iris/issues/394) · **Pull request** [#603](https://github.com/B-A-D-R-SL/iris/pull/603) (merged Oct 20) · **Directed by** @leonlolleonlol · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) drafted `docs/04-data/lico-thresholds.md` with the official Statistics Canada values, the 2024 LICO CSV, the `seed_rules` loader changes and tests, the pre-commit and commit-msg hooks, and the pull-request commit-policy workflow. Leon stopped the first implementation to request a plan, asked for comparisons with `Iris-Requirements.md`, approved the revised scopes, clarified that commit subjects may start with `T`, and directed the follow-ups to CodeRabbit and SonarQube feedback.

**How we verified it**

- Six focused tests in `test_seed_rules.py` passed, covering all seven exact cent amounts, idempotence, and rejection of missing or duplicate data and missing retrieval metadata.
- Leon ran `seed_rules` in his local Docker environment and inspected the stored `lico_thresholds` version 1 values and metadata.
- A temporary Git repository confirmed that invalid messages and staged whitespace failed, `T`, `SET`, `US` and `ES` messages passed, and a real merge commit succeeded.
- An isolated local PR simulation rejected an invalid subject even when the PR replaced its hook with an always-succeeding script.

**Problems found and corrections**

- The first LICO implementation started before Leon's review; at his request the work returned to a plan and narrowed to documenting the official values.
- The seed loader used the run date as `retrieved_on`, misstating when the data was obtained; source and retrieval metadata now travel with the CSV and are validated.
- CodeRabbit found the commit-policy check ran the hook from the PR, so a contributor could replace it; the workflow now runs the base branch's hook.
- SonarQube Cloud flagged `actions/checkout` under `pull_request_target`; the workflow now fetches Git objects without checking out PR files.
- Atlassian's example hooks assumed `issue-` branches and older Python syntax, so the hooks were adapted to Iris's ID format.

<details>
<summary>Files with substantial AI help</summary>

- `.githooks/pre-commit`
- `.githooks/commit-msg`
- `.gitattributes`
- `.github/workflows/commit-policy.yml`
- `README.md`
- `docs/04-data/lico-thresholds.md`
- `backend/modules/eligibility/data/lico_2024.csv`
- `backend/modules/rules/management/commands/seed_rules.py`
- `backend/modules/rules/tests/test_seed_rules.py`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-08.3 Git hooks and commit policy**

- Level: 50% or more AI-generated
- Pull request: Not yet opened

---

**From the AI_USAGE.md table: T-00.08.1 Official LICO table (#394)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (commit `5e3baad`)

---

**From the AI_USAGE.md table: T-00.08.2 LICO threshold seed**

- Level: 50% or more AI-generated
- Pull request: Not yet opened

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-08.3 Git hooks and commit policy**

- **What the AI produced:** tracked pre-commit and commit-msg hooks, a pull-request commit-policy check, Git line-ending attributes for the hooks, and setup instructions.
- **Leon's contribution:** Leon requested and approved the implementation plan, clarified that commit subjects may begin with `T` as well as `SET`, `US`, or `ES`, and activated the hooks in his clone. He brought CodeRabbit and SonarQube feedback back for review, including the untrusted-validator concern, and directed the follow-up changes before committing.
- **How we verified it:** enabled the tracked hooks in this checkout; used a temporary Git repository to confirm that ordinary invalid messages and staged whitespace fail, `T`, `SET`, `US`, and `ES` messages pass, and a real merge commit succeeds. A second temporary repository exercised the original pull-request check. The revised workflow passed YAML and shell syntax checks; an isolated local PR simulation rejected an invalid subject even when the PR replaced its hook with a script that always succeeds, and accepted a valid subject. Its GitHub-hosted behavior needs verification after it is merged into the base branch.
- **Problems found and corrections:** Atlassian's examples assume `issue-` branches and use older Python syntax, so the hooks were adapted to Iris's approved ID format. Local hooks cannot enforce policy across other clones by themselves; the pull-request check was added. CodeRabbit then found that the check executed the hook from the PR, allowing a contributor to replace it. The workflow was changed to run the base branch's hook and read PR commits only as data. SonarQube Cloud subsequently flagged the `actions/checkout` step under `pull_request_target`; the workflow now fetches Git objects without checking out PR files and executes only the hook extracted from the trusted base commit. The first PR needs human review because the trusted workflow is unavailable on the base branch until merge. A repository administrator must require the check, prevent direct pushes, and allow `pull_request_target` in the Actions event policy before GitHub's default block takes effect on November 2, 2026.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-00.08.1 Official LICO table (#394)**

- **What the AI produced:** a draft of `docs/04-data/lico-thresholds.md` recording the official table, selection criteria, retrieval date, and seven threshold values.
- **Leon's contribution:** Leon stopped the initial implementation to request a plan, asked for a comparison with `Iris-Requirements.md` and a rewrite, then approved the revised scope before implementation. He reviewed the resulting documentation and committed it as `5e3baad`.
- **How we verified it:** the published document records Statistics Canada table 11-10-0241-01, the before-tax series for communities of 500,000 and over, reference year 2024, retrieval on October 18, 2026, and the seven values for family sizes 1 through 7 or more. It includes the selected-table link so a teammate can check the figures against the source.
- **Problems found and corrections:** the first implementation preceded Leon's review. At his request, the work returned to a reviewable plan and was narrowed to fetching and documenting the official values; the CSV and rule seeding were left for T-00.08.2.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-00.08.2 LICO threshold seed**

- **What the AI produced:** the reviewed 2024 LICO CSV, a seed loader for its source and retrieval metadata, and focused seed tests.
- **Leon's contribution:** Leon requested a comparison of the draft with `Iris-Requirements.md`, approved the resulting plan, and ran `seed_rules` in his local Docker environment. He inspected the stored `lico_thresholds` version 1 values and metadata and asked for confirmation that the unit test covers all seven family sizes and cent amounts.
- **How we verified it:** the default seed path publishes version 1 with all seven exact cent amounts from the SET-08.1 source document, the Statistics Canada link, and the recorded retrieval date. Six focused tests passed, including idempotence and rejection of missing or duplicate data and missing retrieval metadata. Ruff lint, Ruff formatting, and mypy passed on the changed Python files. Teammate review remains pending.
- **Problems found and corrections:** the earlier seed loader used the date when the command ran as `retrieved_on`, which could misstate when the data was obtained. Source and retrieval metadata now travel with the CSV, and the loader validates them before publishing.

</details>

### SET-09 Mock notices of assessment

**Story** [#397](https://github.com/B-A-D-R-SL/iris/issues/397) (tasks [#398](https://github.com/B-A-D-R-SL/iris/issues/398), [#399](https://github.com/B-A-D-R-SL/iris/issues/399), [#400](https://github.com/B-A-D-R-SL/iris/issues/400)) · **Pull request** [#592](https://github.com/B-A-D-R-SL/iris/pull/592) (merged Oct 14) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote the mock-notice generator (`generate.py`, `notices.py`, `tax.py`, `layout.py`), the phone-photo pipeline in `photos.py`, the tests, the tool README and the published spec. It worked from the team draft and Massimo's decisions: the exact counts, a separate `applicants.csv`, a standalone uv project and committing the output.

**How we verified it**

- 26 pytest checks in `tools/mock_notices/tests/` covered byte-identical output for seed 42, counts and cases, watermarks, `truth.csv` matching line 199, and failed runs keeping previous files.
- Deliberately changing a value in the committed `truth.csv`, a committed PDF and a committed photo made the tests fail, as intended.
- The layout was compared with a redacted sample notice and the line labels with the official 2025 TP-1; each PDF and photo was inspected by hand.

**Problems found and corrections**

- The AI invented the first layout (one page, ISO dates) without checking a real notice; it was redesigned to two pages after comparison with a redacted 2018 sample.
- CodeRabbit found a changed return could produce a negative declared amount with seeds 50, 98 and 213; the excluded slip is now capped at employment income, with a test.
- CodeRabbit also found `generate()` deleted old documents before building new ones, leaving CSVs without documents for seed 533; notices are now built first, with a test.
- The first lighting effect left dark triangles in photo corners, and the first unreadable photo hid the watermark; a cropped gradient and an out-of-focus blur replaced them.
- The team draft contradicted itself on file counts; the final decision was 50 files (34 PDFs and 16 photos), and the spec now matches.

<details>
<summary>Files with substantial AI help</summary>

- `tools/mock_notices/{generate.py,notices.py,tax.py,layout.py,photos.py,tests/test_generate.py,pyproject.toml,README.md}`
- `docs/04-data/mock-notices-of-assessment.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-09 Mock notices of assessment (#397)**

- Level: 50% or more AI-generated
- Pull request: [#592](https://github.com/B-A-D-R-SL/iris/pull/592)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-09 Mock notices of assessment (#397, #398, #399, #400)**

- **What the AI produced:** the generator (`generate.py`, `notices.py`, `tax.py`, `layout.py`), the phone-photo pipeline (`photos.py`), the tests, the tool README and the published spec, from the team draft and the owner's decisions (exact counts, a separate `applicants.csv`, a standalone uv project, committing the output).
- **How we verified it:** 26 pytest checks in `tools/mock_notices/tests/` (byte-identical output for seed 42; counts and cases; watermark and footer on both pages; `XXX XXX XXX` identification number; the cover page and line 199 `Montant établi` equal `truth.csv`; changed returns; calculation columns that add up; no negative declared amount with other seeds; edge cases; name and address rules on `applicants.csv`; committed output up to date, byte for byte; a failed run keeps the previous files). The layout was compared with a redacted sample notice and the line labels with the official 2025 TP-1. We changed a value in the committed `truth.csv`, a committed PDF and a committed photo on purpose and checked that the tests failed. We also looked at the PDFs and photos one by one.
- **Problems found and corrections:**
  - The team draft contradicted itself (50 PDFs + 15 photos in one table, 50 files in total in another). The final amount decided was 50 files (34 PDFs + 16 photos), and the spec now matches it.
  - The first lighting effect rotated a gradient and left dark triangles in the photo corners. Fixed by cropping the centre of a larger rotated gradient.
  - The first "unreadable" photo was so overexposed that the SPÉCIMEN watermark disappeared too. Replaced by an out-of-focus blur that loses the values but keeps the large watermark legible.
  - uv picked Python 3.14 for the tool because the root `.python-version` is not seen from a nested project. Pinned 3.13 in `tools/mock_notices/.python-version`.
  - A test expected the double space before the postal code, but PDF text extraction collapses it. The test now normalizes spaces.
  - The first layout (one page, four summary lines, ISO dates, `Last, First` name) was invented by the AI and never checked against a real notice. After it was asked, it was compared with a redacted sample notice (tax year 2018) and redesigned: two pages (cover page, then `Détail des calculs` with `Montant déclaré` / `Montant établi`), envelope-window address, notice number, French dates, footer box on every page, and some changed returns. Line labels now come from the 2025 TP-1. Photos show both pages side by side.
  - CodeRabbit found two bugs that only show with other seeds (the committed seed 42 output was not affected). The slip left out of a changed return could be larger than the employment income on line 101, giving a negative declared amount (seeds 50, 98, 213); it is now capped at that income. And `generate()` deleted the previous PDFs and photos before building the notices, so a seed that cannot give every case (533) left the old CSV files with no documents; the notices are now built first. Both have a test.

</details>

### SET-12 Listing categories and safety lists

**Story** [#403](https://github.com/B-A-D-R-SL/iris/issues/403) · **Pull request** [#600](https://github.com/B-A-D-R-SL/iris/pull/600) (merged Oct 20) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote the Listings section of `docs/02-requirements/business-rules.md` (16 categories with codes, French and English names, food flags and default values; the prohibited-items list; and their use) and the seed file `categories.yaml`. Ryan decided to publish only the SET-12 section, keep the draft's 16 categories and 8 prohibited items, and use the `categories_category` table's column names.

**How we verified it**

- A line-by-line comparison found the category table identical to the team draft.
- A script checked that every YAML entry matched its document row in order (code, both names, food flag, value in cents, active).
- The same script checked the French and English names against the SET-13 `categories` keys in `fr.json` and `en.json`.

**Problems found and corrections**

- The AI added French wording for prohibited items that was not in the team draft; it was removed until the glossary owner (SET-13) agrees the wording.
- The YAML keys first followed the draft schema and conflicted with SET-05; the owners agreed on `name_fr`, `name_en`, `is_food` and `is_active`, and dropped `sort_order`.
- The team draft contradicted itself on prohibited categories; the document follows the business rules, and US-34's wording went to the team to confirm.
- A sentence on the `listing_safety` setting came from the unmerged SET-07 branch, not the team draft, and was flagged for the SET-07 owner to confirm.

<details>
<summary>Files with substantial AI help</summary>

- `docs/02-requirements/business-rules.md` (Listings section)
- `backend/modules/categories/data/categories.yaml`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-12 Listing categories and safety lists (#403)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`feature/SET-12` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): SET-12 Listing categories and safety lists (#403)**

- **What the AI produced:** with Claude Code, the Listings section of `docs/02-requirements/business-rules.md` (16 categories with code, French and English names, food or not and default value; the prohibited items list; how food categories, default values and the "safe and allowed" confirmation are used) and the seed file `backend/modules/categories/data/categories.yaml`, from the team draft and the owner's decisions (publish only the SET-12 section, keep the draft's 16 categories and 8 prohibited items, use the column names of the `categories_category` table).
- **How we verified it:** compared the category table with the team draft line by line (identical); a script checked that every YAML entry matches the document row in the same order (code, both names, food flag, value in cents, active) and that the French and English names match the SET-13 `categories` keys in `fr.json` and `en.json`. TODO: list agreed with the team on 2026-10-16.
- **Problems found and corrections:**
  - The AI first added French wording for the prohibited items that was not in the team draft. Removed: the list stays as in the draft until the French wording is agreed with the glossary owner (SET-13).
  - The team draft contradicts itself: the business rules say prohibited items have no category, but US-34 says "categories on the prohibited list cannot be selected". The document follows the business rules; US-34 is to be reworded or confirmed by the team.
  - The YAML keys first followed the team draft schema, including `sort_order`, while the SET-05 branch used other names (`french_label`, `food_indicator`, `active_indicator`) and no sort order. Agreed with the SET-05 owner: keep `name_fr`, `name_en`, `is_food`, `is_active` (consistent with `is_active` and `is_badr` on other tables) and drop `sort_order`.
  - The sentence on the `listing_safety` setting (`prohibited_category_codes`, empty by default) comes from the unmerged SET-07 branch, not the team draft; to be confirmed with the SET-07 owner.

</details>

### SET-13 Glossary and French/English terminology

**Story** [#404](https://github.com/B-A-D-R-SL/iris/issues/404) · **Pull request** [#594](https://github.com/B-A-D-R-SL/iris/pull/594) (merged Oct 14) · **Directed by** @VladShteren · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) produced the glossary in `docs/01-project/glossary.md`, the shared French and English translation content in `en.json` and `fr.json`, wording consistency fixes and the translation validation tests in `i18n.test.ts`, and gave a PR-readiness review. Vlad directed the work, checked the terminology against the SET-13 acceptance criteria and documented the translation-key naming convention in the glossary.

**How we verified it**

- Checks confirmed that the glossary gave one French and one English wording per term and that shared translation keys matched across both languages.
- `i18n.test.ts` enforced matching keys and the documented key naming convention in both languages; the frontend tests, build, lint and formatting checks passed.
- Dani's review found that `i18n.test.ts` lacked its AI declaration ([comment](https://github.com/B-A-D-R-SL/iris/pull/594#discussion_r4276537903)); Vlad added it before Mark approved.

**Problems found and corrections**

- Legacy homepage and backend keys predate the `area.screen.element` convention, so they were kept unchanged rather than renamed.
- New translation keys were standardized to `area.screen.element`, with camelCase segments for multi-word names.
- The French wording of project terms such as B.A.D.R., notices of assessment, pickup, household files and staff review was reviewed.

<details>
<summary>Files with substantial AI help</summary>

- `docs/01-project/glossary.md`
- `frontend/src/shared/i18n/en.json`
- `frontend/src/shared/i18n/fr.json`
- `frontend/src/test/i18n.test.ts`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-13 Glossary and French/English terminology (#404)**

- Level: 50% or more AI-generated
- Pull request: [#594](https://github.com/B-A-D-R-SL/iris/pull/594)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-13 Glossary and French/English terminology (#404)**

- **What the AI produced:** 50% or more AI-generated translation support for French/English terminology, wording consistency, shared translation content, and translation validation tests.
- **How we verified it:** compared terminology against the SET-13 acceptance criteria, checked that the glossary includes one French and one English wording per term, verified that shared translation keys match across languages, and ran the frontend tests, build, lint, and formatting checks.
- **Problems found and corrections:**
  - Kept legacy homepage/backend keys unchanged because they predate the `area.screen.element` convention.
  - Standardized new translation keys to `area.screen.element` with camelCase segments for multi-word names.
  - Reviewed French wording for project-specific terms such as B.A.D.R., notices of assessment, pickup, household files, and staff review.

</details>

### SET-15 API conventions, OpenAPI and TypeScript client

**Story** [#406](https://github.com/B-A-D-R-SL/iris/issues/406) · **Pull request** [#604](https://github.com/B-A-D-R-SL/iris/pull/604) (merged Oct 21) · **Directed by** @VladShteren · **AI tool** ChatGPT (OpenAI) and OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) and OpenAI Codex produced the health response schema metadata and regression tests, the pinned openapi-typescript generator scripts and generated declarations, temporary-copy drift tests, a CI drift check, the generation guide and the API conventions document, and helped with review and pull-request preparation. Vlad directed the work; the team draft's conventions and endpoint catalog were kept, with implementation status and unresolved decisions marked.

**How we verified it**

- 13 focused backend tests and Ruff passed, and isolated frontend validation passed type checking, ESLint, formatting, all 11 Vitest tests, the build and the drift test.
- Documentation checks compared all 10 convention rows and 69 endpoint rows with the supplied draft, plus Markdown formatting and local links.
- After review fixes, all eight generator tests passed with local Python and seven with a piped schema, covering Unicode schemas larger than 1 MiB.
- After the CI follow-up, the locked dependency audit reported no known vulnerabilities, and the schema drift and Ruff checks passed.

**Problems found and corrections**

- openapi-typescript 7.13.0 needed a TypeScript 5 peer, so version 6.7.6 was chosen and tested without peer overrides or a compiler downgrade.
- Vitest collected the Node-only regression test; renaming the file fixed it without changing the Vitest configuration.
- Review fixes on [#604](https://github.com/B-A-D-R-SL/iris/pull/604) added explicit UTF-8 Python output, removed the default subprocess buffer limit, skipped only symlink creation on Windows, and added a schema-stdin mode.
- The dependency audit flagged PYSEC-2026-4320, so `certifi` moved to 2026.10.19, and ten older commit subjects were reworded to the required format.
- GitHub rejected an empty `.github/workflows/story-test-task.yml` before running any jobs, so it was removed.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/settings/base.py`
- `backend/tests/test_api_schema.py`
- `frontend/scripts/{gen-api,test-api-generation}.mjs`
- `frontend/src/shared/api/generated.d.ts`
- `frontend/src/test/api-types.typecheck.ts`
- `frontend/package.json`
- `frontend/pnpm-lock.yaml`
- `.github/workflows/ci.yml`
- `docs/guides/api-generation.md`
- `docs/03-design/api.md`
- `README.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-15 OpenAPI and TypeScript generation (#406), partial implementation**

- Level: 50% or more AI-generated
- Pull request: [#604](https://github.com/B-A-D-R-SL/iris/pull/604); categories compliance (#377) and documented team decisions remain pending

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-15 OpenAPI and TypeScript generation (#406)**

- **What the AI produced:** health response schema metadata and regression tests, a pinned openapi-typescript generator and generated declarations, temporary-copy drift tests, an added CI drift check, a generation guide, and the reviewed team API conventions document. The draft's conventions and endpoint catalog are preserved with implementation status and unresolved decisions identified.
- **How we verified it:** 13 focused backend tests and Ruff checks passed. Isolated frontend validation with pnpm 10.34.6 and TypeScript 6.0.3 passed type checking, ESLint, formatting, all 11 Vitest tests, production build, and the generation/drift regression test. Schema export passed validation. Existing lockfile entries and CI checks were compared and remain unchanged. Documentation validation checked all 10 convention rows and 69 endpoint rows against the supplied draft, plus Markdown formatting and local links/anchors.
- **Problems found and corrections:** openapi-typescript 7.13.0 requires a TypeScript 5 peer, so 6.7.6 was selected and tested without peer overrides or a compiler downgrade. Vitest initially collected the Node-only regression test; its filename was changed without altering Vitest configuration. The local backend environment uses Python 3.14.8 rather than CI's 3.13; CI execution and PostgreSQL-dependent backend tests remain to be verified. PR #604 review fixes add explicit UTF-8 Python output, remove the default subprocess buffer limit, and skip only symbolic-link creation on Windows. A schema-stdin mode supports generation and drift tests across the separate Docker containers; the README now lists both API checks and the command to copy regenerated declarations back to the checkout. Regression coverage includes Unicode schemas larger than 1 MiB through both Python and stdin.
- **PR #604 review verification:** all eight generator tests passed with local Python, and seven passed with a piped schema (the Python-only export test is skipped in that mode). Generated declarations match the validated schema. Four backend schema tests, all 11 Vitest tests, TypeScript checking, ESLint, and formatting of changed frontend files and the generation guide passed. Validation used Python 3.13 and Node 22.23.2; CI uses Node 24. Native Windows and the full container workflow were not run; the Docker daemon was stopped.
- **CI follow-up:** updated only `certifi` from 2026.7.22 to 2026.10.19 to address the dependency audit finding PYSEC-2026-4320. Merged current `main` so the PR base matches the newly introduced commit-policy workflow, and reworded the ten older SET-15 commit subjects to the required ID-first format while preserving each commit's tree, authorship, and merge structure. The original branch head is retained locally as `backup/SET-15-before-ci-fix-b9933c2`. Removed the empty `.github/workflows/story-test-task.yml`, which GitHub rejected before running any jobs. The locked dependency audit reports no known vulnerabilities after the update; 13 focused backend tests, all eight generator tests, schema drift checking, and Ruff lint/format checks passed after the merge.

</details>

### SET-32 SonarQube Cloud quality gate

**Story** [#595](https://github.com/B-A-D-R-SL/iris/issues/595) · **Pull request** [#605](https://github.com/B-A-D-R-SL/iris/pull/605) (merged Oct 21) · **Directed by** @VladShteren · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) produced the SonarQube Cloud CI integration that reuses the coverage artifacts, the repository-wide `sonar-project.properties`, the setup guide `docs/guides/sonarqube-cloud.md` and a commit-policy fix, and helped review and validate the workflows. Vlad directed the work, which widened the analysis to tools, workflows and configuration files.

**How we verified it**

- Backend and frontend CI and the Sonar quality gate passed before the last scope changes, and local workflow, scope and commit-policy checks passed afterwards.
- Massimo's review asked to widen `sonar.sources` or document the narrower scope before he approved ([review](https://github.com/B-A-D-R-SL/iris/pull/605#pullrequestreview-5593996847)).
- Ammar updated the Sonar token secret and confirmed that the Sonar job then passed on the pull request.

**Problems found and corrections**

- The first set-up ran the tests twice and had wrong coverage paths and lint exclusions; the duplicate runs were removed and the paths and exclusions fixed.
- Third-party actions were not pinned and `certifi` was out of date; the actions were pinned and `certifi` updated.
- The first analysis scope left out tools, workflows and configuration files; it was widened, with tools excluded only from coverage.
- The commit-policy check validated against a stale base; the fix corrected it and takes effect once it reaches `main`.

<details>
<summary>Files with substantial AI help</summary>

- `sonar-project.properties`
- `.github/workflows/{ci,commit-policy}.yml`
- `frontend/vite.config.ts`
- `frontend/eslint.config.js`
- `backend/uv.lock`
- `README.md`
- `docs/guides/sonarqube-cloud.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-32 SonarQube Cloud quality gate (#595)**

- Level: 50% or more AI-generated
- Pull request: [#605](https://github.com/B-A-D-R-SL/iris/pull/605)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-32 SonarQube Cloud quality gate (#595)**

- **What the AI produced:** SonarQube Cloud CI integration reusing coverage artifacts, repository-wide analysis configuration, setup documentation, and a commit-policy fix.
- **How we verified it:** Backend/frontend CI and the Sonar quality gate passed before the latest scope changes. Local workflow, scope, and commit-policy checks passed; latest integration still needs hosted validation.
- **Problems found and corrections:** Removed duplicate test runs, fixed coverage paths and lint exclusions, pinned Actions, updated certifi, expanded analysis to tools/workflows/configs, and corrected stale-base validation. Tools are excluded only from coverage. Existing quality gates remain unchanged; the policy fix activates after reaching main.

</details>
