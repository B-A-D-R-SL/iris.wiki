Results from CI on `main` at the end of the iteration (commit [27a2036](https://github.com/B-A-D-R-SL/iris/commit/27a2036)). Tools and conventions are on [[Testing Plan]].

| Suite | Tests | Result |
| --- | --- | --- |
| Backend (pytest) | 66 | All passed |
| Frontend (Vitest) | 11 in 3 files | All passed |
| API type generation (Node test runner) | 8 | All passed |

The mock notice generator also has 24 tests (`tools/mock_notices/tests`), which CI doesn't run yet.

## What's tested

| Area | Tests | Error and edge cases covered |
| --- | --- | --- |
| Rule settings and low-income thresholds (SET-07, SET-08) | `rules/tests`: 14 | Effective dates without a time zone, invalid values, unknown rule types, incomplete or duplicate threshold data, missing retrieval date; a failed seed leaves nothing half-loaded |
| Stores (US-11) | `stores/tests`: 12 | Invalid required details, only one B.A.D.R. store allowed, non-admins have no store permissions |
| Platform setup (SET-01) | `tests/test_backend_config.py`, `test_platform_setup.py`, `test_observability.py`: 13 | Dev admin refused outside debug mode, email requires content, request logs never expose queries or headers, correct log levels |
| API schema (SET-15) | `tests/test_api_schema.py`: 4 | The health endpoint still refuses POST |
| Home page | `HomePage.test.tsx`: 4 | Shows "unavailable" when the backend fails |
| Translations (SET-13) | `i18n.test.ts`: 6 | Same keys in French and English, no empty text |
| Logger | `logger.test.ts`: 1 | |
| API type generation (SET-15) | `test-api-generation.mjs`: 8 | Non-ASCII text, schemas over 1 MiB, symbolic and hard links rejected |

The backend has 43 test functions; some are parametrized, which is why pytest runs 66.
