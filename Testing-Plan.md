How Iris is tested. Status on November 17, 2026, against `main` at `c13fc04`. The last CI run on `main` ([run 43783513530](https://github.com/B-A-D-R-SL/iris/actions/runs/43783513530)) passed 3,415 backend tests with 96.71% coverage and 981 frontend tests with 94.93% statement coverage.

## How every story is tested

- Each scheduled story has a unit-tests task, for example [T-03.16.1 Unit tests: Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues/458). Release 1 has 20.
- At least one test per acceptance criterion ([[Acceptance Criteria]]), including at least one error or edge case per feature.
- Every pull request says how it was tested; the PR policy check fails a code change with no test change and no `No tests:` reason.

## Test rules

- Test names say the rule they check.
- Generated data only (factories); no real names, addresses or documents.
- Outside services use fake adapters or mocks (below).
- No fixed sleeps.

The team's unit testing standards (file names, coverage) are on [[Rules]].

## Tools

| Part | Tools | Where the tests live |
| --- | --- | --- |
| Backend | pytest, pytest-django, factory_boy, pytest-cov (coverage.py) | `backend/tests` (cross-module) and `backend/modules/<module>/tests`, files named `test_*.py` |
| Frontend | Vitest, Testing Library (React, user-event, jest-dom), jsdom, axe-core, `@vitest/coverage-v8` | Next to the code (`*.test.ts`, `*.test.tsx`) and `frontend/src/test` |
| API types | Node's test runner; `pnpm gen:api --check` | [test-api-generation.mjs](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/scripts/test-api-generation.mjs) |
| CI scripts | Python `unittest` | `.github/scripts/test_*.py` |
| Security scans | gitleaks, OWASP ZAP baseline, pip-audit, pnpm audit | [[Continuous Integration]] |

All of these run in [[Continuous Integration]].

## What each level covers

| Level | What it covers | Examples |
| --- | --- | --- |
| Unit | Business rules and domain logic without the database: eligibility, listing safety, notice checks, photo processing, validators; frontend helpers and single components | [test_notice_rules.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/documents/tests/test_notice_rules.py), [test_photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_photos.py), [contrast.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/contrast.test.ts) |
| Integration (backend) | API views, services and the real PostgreSQL 17 database together; sign-in with allauth sessions and CSRF; audit writes in the same transaction; email jobs and their retries; the photo store against the Azurite emulator | [test_post_listing_api.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/tests/test_post_listing_api.py), [test_accounts.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/test_accounts.py), [test_walk_in_audit.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_walk_in_audit.py), [test_tasks.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_tasks.py), [test_blob_photos_azurite.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos_azurite.py) |
| Screen (frontend) | Whole screens rendered with the app's providers and router, driven with user-event, with `fetch` stubbed; checks what the user sees, sends and is told on errors | [WalkIn.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/staff/pages/WalkIn/WalkIn.test.tsx), [PartnerApply.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/PartnerApply.test.tsx) |
| API contract | The frontend's generated API types must match the backend's OpenAPI schema; CI fails on drift | `pnpm gen:api --check` in the `backend` job, [api-types.typecheck.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/api-types.typecheck.ts) |
| Permissions | Every API route is in an access table; each role is tried against each route and must be allowed or refused as listed; routes missing from the table fail | [test_endpoint_access.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_endpoint_access.py) |
| Concurrency | Parallel requests in threads against real PostgreSQL: no over-booking, no fourth active reservation, overlapping walk-in submissions, cancellations | [reservations/tests/test_concurrency.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_concurrency.py), [test_cancel_concurrency.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_cancel_concurrency.py), [test_submission_concurrency.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_submission_concurrency.py) |
| Accessibility | axe-core on rendered screens in 20 test files, plus theme contrast ratios | `expectNoAxeViolations` in [render.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/render.tsx); [[Accessibility]] |
| Performance | Household search with 5,000 households (first search under 1 second; 95% of 300 requests at 100 per second under 500 ms on a live server); audit search with 100,010 events; fixed query counts | [test_search_performance.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_performance.py), [test_search_load.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load.py); [[Performance]] |
| Containers and release | Images build, run as non-root, migrate, seed and answer the smoke test | `containers` and `release-image` jobs ([[Continuous Integration]]) |

## Mocking and test doubles

| Double | What it replaces | Where |
| --- | --- | --- |
| Fake mailer | Email sending; stores sent messages in memory, reset before each test | [adapters/mailer/fake.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/fake.py), reset in [backend/conftest.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/conftest.py) |
| In-memory file store | Private Blob Storage for notice files | [adapters/file_store/memory.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/file_store/memory.py) |
| Mocked Azure email client | Azure Communication Services; a `MagicMock` client checks what is sent and how failures are handled | [test_mailers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_mailers.py) |
| Azurite | Azure Blob Storage, as a real emulator in a CI service container (and in Docker Compose locally) | [test_blob_photos_azurite.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos_azurite.py), the `photo-expiry` job |
| `unittest.mock` (`MagicMock`, `patch`) | Outside clients and failure paths that are hard to cause for real | [test_mailers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_mailers.py), [test_submission.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_submission.py) |
| pytest `monkeypatch` | Settings, environment variables and module functions for one test (used in about 60 backend test files) | [test_mailers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_mailers.py), [test_blob_photos.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos.py) |
| Vitest `vi.fn` and `vi.stubGlobal` | `fetch` and callbacks in frontend tests, so screens get fixed API answers and the request sent can be checked | [PartnerApply.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/PartnerApply.test.tsx), [AcceptInvitation.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/AcceptInvitation.test.tsx) |

The frontend and the API are tested separately: screens use a stubbed `fetch`, and the generated-types check keeps both sides on the same contract. No test yet runs the real frontend against the real API; that is the end-to-end gap below.

## Coverage

| Part | Tool | Minimum | Where the report is |
| --- | --- | --- | --- |
| Backend | coverage.py through pytest-cov, branch coverage ([pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml)) | 70% (`fail_under`); CI fails below | Printed in the `backend` job log; `backend/coverage.xml` uploaded as the `backend-coverage` artifact and imported into SonarQube Cloud |
| Frontend | Vitest with the v8 provider ([vite.config.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/vite.config.ts)) | None set | Printed in the `frontend` job log; `frontend/coverage/lcov.info` uploaded as the `frontend-coverage` artifact and imported into SonarQube Cloud |

Locally, `pytest --cov` in `backend/` and `pnpm test:coverage` in `frontend/` print the same reports.

## Gaps

| Layer | What's missing | Issue |
| --- | --- | --- |
| End to end | The 3 Release 1 flows in a real browser on seeded data, more each release (Playwright) | [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411), open, not scheduled to an iteration |
| Load | A popular listing drop on staging with Locust ([[Performance]]); only household search has a load test today | [SET-26 #417](https://github.com/B-A-D-R-SL/iris/issues/417), open, not scheduled to an iteration |
| Weak tests | [test_search_load_server.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load_server.py) has no assertion of its own, and one test in [rules/tests/test_schemas.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/tests/test_schemas.py) checks little; both found in the Release 1 audit | No issue yet |
