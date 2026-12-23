Results from CI on `main` at the end of the iteration: [run 46813028579](https://github.com/B-A-D-R-SL/iris/actions/runs/46813028579), commit [`4591c2c`](https://github.com/B-A-D-R-SL/iris/commit/4591c2c) (merge of [#809](https://github.com/B-A-D-R-SL/iris/pull/809)), December 2, 2026, 04:52 UTC. All tests passed. The run is red because the `frontend` job stopped after its tests, at the dependency audit ([[Iteration 5 – Bug Report]]). Tools and conventions are on [[Testing Plan]]; coverage is on [[Iteration 5 – Test Code Coverage]].

| Suite | Added in Iteration 5 | Cumulative so far | Result |
| --- | --- | --- | --- |
| Backend (pytest, real PostgreSQL 17) | 643 | 4,058 | All passed |
| Frontend (Vitest) | 177 | 1,158 in 76 files | All passed |
| API type generation (Node test runner) | 0 | 9 | All passed |
| **Total** | **820** | **5,225** | |

"Added" is the net change since the end of Iteration 4 (3,415 backend, 981 frontend, 9 API generation; [[Iteration 4 – Unit Testing]]).

The same run also has checks that are not counted above:

| Check | Result |
| --- | --- |
| Photo link expiry with a real five-minute wait, against Azurite | 1 passed |
| Container images and Compose: unit tests of the smoke script, then the smoke tests inside the built images | 9, then 47 backend and 80 frontend passed |
| Release image built, booted, migrated, seeded, and `/api/ready/` checked | Passed |
| ZAP baseline scan, gitleaks secret scanning, `pip-audit` | Passed |
| `pnpm audit` | Failed: two high advisories for react-router, fixed in Iteration 6 by [FIX-37](https://github.com/B-A-D-R-SL/iris/issues/812) |
| SonarQube | Skipped, because it needs the `frontend` job. The last analysis of the iteration is from November 29 |

## What's tested

Counts come from the log of that run. Parametrized tests count once per case. The number in brackets is the change since Iteration 4.

| Area | Backend | Frontend | Error and edge cases added in Iteration 5 (examples) |
| --- | --- | --- | --- |
| Sign-in, invitations, password reset and language (US-03, US-08) | `accounts/tests`: 329 (+114) | 130 (+30) | Reset link at 3,599, 3,600 and 3,601 seconds; two requests using one link at the same time; same answer for an unknown email; sixth reset email in an hour refused; language saved to the wrong account refused |
| Partner applications and stores (US-15, FIX-35) | `stores/tests`: 418 (+118) | 132 (+57) | A manager moved to another store can't save the old draft; hours changed meanwhile by an admin are kept; a manager without a store and the fields only an admin can change are refused |
| Walk-in files and account links (US-93, FIX-27) | `households/tests`: 812 (+88); `documents/tests`: 119 | 181 (+18) | Account deactivated while it is being linked; invitation sent again while the old one is being accepted; account that already has a household refused; corrected date of birth that makes an adult with a notice a minor |
| Listings (US-40) | `listings/tests`: 402 (+20) | 55 (+1) | A value of $0 typed by the store stays $0; no value uses the category default; largest value multiplied by the quantity |
| Browse, reserve, pickup and history (US-48) | `reservations/tests`: 256 (+46) | 132 (+29) | Window that ends between two pages; incomplete API answer; next page that fails; date labels after midnight |
| Emails (US-59) | `notifications/tests`: 460 (+214) | — | Every template in both languages checked for income, score, tier, notice values and dates of birth, including behind template filters |
| Privacy page (US-73) | — | 3 (+3) | Opens from the welcome page and the partner form, in both languages; stays available when the session check fails |
| Audit log | `audit/tests`: 214 (+7) | 18 | Linking and invitation events recorded without personal details |
| Eligibility, categories, rules, common validation, privacy | 95, 55, 79, 27 and 8 | 39 (categories) | Unchanged |
| Platform: access, settings, logging, files, mail, release (`backend/tests`) | 784 (+36) | — | Every new endpoint added to the access matrix |
| App shell, shared forms, UI, translations, lint rules, scripts | — | 468 (+39) | Quick language switches; language choice made while the account loads |

The largest new test files are [`test_email_privacy.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_email_privacy.py) (212 cases), [`language.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/i18n/language.test.tsx) (41) and [`test_history_api.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_history_api.py) (35).

## Kinds of tests

- **Edge and error cases.** Every Iteration 5 story has tests for refused input, boundaries or failure paths (table above).
- **Integration.** The API is tested against a real PostgreSQL 17 database. New in this iteration:
  - tests with two connections at the same time: [`test_link_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/linking/test_link_concurrency.py), [`test_resend_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/linking/test_resend_concurrency.py) and [`password_reset/test_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/password_reset/test_concurrency.py);
  - from the linked account to a reservation, across the `accounts`, `households` and `reservations` modules: [`test_linked_holder.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/browse/test_linked_holder.py);
  - the language saved on the account used for the emails: [`test_holder_language.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/linking/test_holder_language.py).
- **Security.** The authorization matrix ([`test_endpoint_access.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_endpoint_access.py)) grew from 221 to 257 cases with the new endpoints.
- **Accessibility.** Screen tests run axe checks through the shared render helper ([`frontend/src/test/render.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/render.tsx)).
- **Performance.** Unchanged since Iteration 4: household search and audit search.

## Mocking and test doubles

The tools are those described on [[Iteration 4 – Unit Testing]]. New uses in this iteration:

| Tool | Used for | Example |
| --- | --- | --- |
| Threads with pytest `monkeypatch` | Stopping one request at the exact point where another must wait | [`linking/test_resend_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/linking/test_resend_concurrency.py) |
| Vitest `vi.stubGlobal` | Replacing `fetch` for the reset screens | [`PasswordReset.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/PasswordReset.test.tsx) |
| Vitest fake timers | Moving the clock past midnight, to check the "today" and "yesterday" labels | [`Reservations.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/household/pages/Reservations.test.tsx) |

## Known gaps

- **No end-to-end tests.** The harness is [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411), planned for Iteration 7.
- **No load test of the whole system.** Only household search has one. The general load test is [SET-26 #417](https://github.com/B-A-D-R-SL/iris/issues/417), planned for Iteration 8.
- **Frontend and API are tested apart.** The contract between them is the generated TypeScript types, checked in CI.
- **The two weak tests are still there.** [`test_search_load_server.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load_server.py) has no assertion, and one test in [`test_schemas.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/tests/test_schemas.py) checks too little. The fix was planned for this iteration.
- **Not tested in a hosted environment.** Staging is not deployed ([[Deployment Records]]).
