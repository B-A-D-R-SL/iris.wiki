Results from CI on `main` at the end of the iteration: [run 49720630785](https://github.com/B-A-D-R-SL/iris/actions/runs/49720630785), commit [`09bab27`](https://github.com/B-A-D-R-SL/iris/commit/09bab27) (merge of [#839](https://github.com/B-A-D-R-SL/iris/pull/839)), December 16, 2026, 04:44 UTC, all jobs green. Tools and conventions are on [[Testing Plan]]; coverage is on [[Iteration 6 – Test Code Coverage]].

| Suite | Added in Iteration 6 | Cumulative so far | Result |
| --- | --- | --- | --- |
| Backend (pytest, real PostgreSQL 17) | 622 | 4,680 | All passed |
| Frontend (Vitest) | 195 | 1,353 in 91 files | All passed |
| API type generation (Node test runner) | 0 | 9 | All passed |
| **Total** | **817** | **6,042** | |

"Added" is the net change since the end of Iteration 5 (4,058 backend, 1,158 frontend, 9 API generation; [[Iteration 5 – Unit Testing]]).

The same run also passed checks that are not counted above:

| Check | Result |
| --- | --- |
| Photo link expiry with a real five-minute wait, against Azurite | 1 passed |
| Container images and Compose: unit tests of the smoke script, then the smoke tests inside the built images | 9, then 47 backend and 80 frontend passed |
| Release image built, booted, migrated, seeded, and `/api/ready/` checked | Passed |
| ZAP baseline scan, gitleaks secret scanning, `pip-audit`, `pnpm audit`, SonarQube | Passed |

## What's tested

Counts come from the log of that run. Parametrized tests count once per case. The number in brackets is the change since Iteration 5.

| Area | Backend | Frontend | Error and edge cases added in Iteration 6 (examples) |
| --- | --- | --- | --- |
| Household sign-up, sign-in and store teams (US-02, US-06) | `accounts/tests`: 512 (+183) | 184 (+54) | Confirmation link valid at 24 hours and refused one second later; same answer and same amount of work for an email that already has an account; terms not accepted; two managers inviting the same person at the same time; a manager can't remove another manager; removed staff can come back only to the same store |
| Partner applications, stores and team screens (US-06) | `stores/tests`: 418 | 188 (+56) | Pending invitation cancelled or sent again; error shown in the current language |
| Household files: status and nightly expiry (US-27, US-28) | `households/tests`: 891 (+79); `documents/tests`: 119 | walk-in 185 (+4), home screen 10 (+10) | Nightly job at 02:00 in Montréal, also on the days the clocks change; expiry exactly at, before and after the time; file changed while the job runs; another household's file never shown |
| Reservations: confirmation, cancelling, reminder, closing (US-42, US-43, US-46, US-58) | `reservations/tests`: 406 (+150) | 195 (+63) | Cancelling twice at once returns the units once; cancelling while the store confirms has one winner; window boundaries to the microsecond; pickup confirmed while the closing job runs; reminder never sent twice or after the window |
| Emails and undelivered emails (US-42, US-58, US-61) | `notifications/tests`: 593 (+133) | 2 (+2) | Pickup times on the night the clocks change; badly formed report in a group of reports; unknown signing key; report that arrives before the email is saved |
| Listings | `listings/tests`: 402 | 55 | Unchanged |
| Audit log | `audit/tests`: 223 (+9) | 19 (+1) | Team invitations and removals recorded without personal details |
| Categories | `categories/tests`: 55 | 43 (+4) | Saving a category after the split of its dialog (FIX-28) |
| Eligibility, rules, common validation, privacy | 95, 79, 27 and 8 | 3 (privacy page) | Unchanged |
| Platform: access, settings, logging, files, mail, release (`backend/tests`) | 852 (+68) | — | Every new endpoint added to the access matrix |
| App shell, shared forms, UI, translations, lint rules, scripts | — | 469 (+1) | Unchanged |

New test folders and files: `accounts/tests/signup` (56 cases), `accounts/tests/store_team` (118), [`test_nightly_expiry.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_nightly_expiry.py) (46), [`test_reservation_confirmation_email.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_reservation_confirmation_email.py) (45), and the tests of cancelling (42) and reminders (47) in `reservations/tests`.

## Kinds of tests

- **Edge and error cases.** Every Iteration 6 story has tests for refused input, boundaries or failure paths (table above).
- **Integration.** The API is tested against a real PostgreSQL 17 database. New in this iteration:
  - the whole sign-up, from the form to the confirmed email and the first sign-in: [`signup/test_journey.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/signup/test_journey.py);
  - the nightly job run by the real worker, then a refused reservation: [`test_household_expiry_api.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_household_expiry_api.py);
  - the closing job run by the real worker, then the pickup history: [`test_expiry.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_expiry.py);
  - an undelivered email, from the signed report to the list seen by the administrator: [`test_acs_bounces.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_acs_bounces.py);
  - operations at the same time: [`test_cancel_reservation_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_cancel_reservation_concurrency.py), [`test_pickup_reminder_locking.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_pickup_reminder_locking.py) and [`store_team/test_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/store_team/test_concurrency.py).
- **Security.** The authorization matrix ([`test_endpoint_access.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_endpoint_access.py)) grew from 257 to 311 cases. [`signup/test_access.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/signup/test_access.py) checks that sign-up does not reveal which emails have an account.
- **Accessibility.** Screen tests run axe checks through the shared render helper ([`frontend/src/test/render.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/render.tsx)).
- **Performance.** Unchanged since Iteration 4: household search and audit search.

## Mocking and test doubles

The tools are those described on [[Iteration 4 – Unit Testing]]. New uses in this iteration:

| Tool | Used for | Example |
| --- | --- | --- |
| Signed test tokens with pytest `monkeypatch` | Standing in for Azure when it reports an undelivered email | [`test_acs_bounces.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_acs_bounces.py) |
| Threads on two database connections | Cancelling and confirming the same reservation at the same time | [`test_cancel_reservation_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_cancel_reservation_concurrency.py) |
| Vitest fake timers | A fixed date for screens that depend on the pickup window | [`ReservationsCancel.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/household/pages/ReservationsCancel.test.tsx) |

## Known gaps

- **No end-to-end tests.** The harness is [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411), in Iteration 7.
- **No load test of the whole system.** The general load test is [SET-26 #417](https://github.com/B-A-D-R-SL/iris/issues/417), planned for Iteration 8.
- **One test depends on the speed of the machine.** [`test_search_load.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load.py) failed once on `main` during the iteration ([[Iteration 6 – Bug Report]]).
- **The two weak tests are still there.** [`test_search_load_server.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load_server.py) has no assertion, and one test in [`test_schemas.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/rules/tests/test_schemas.py) checks too little.
- **Frontend and API are tested apart.** The contract between them is the generated TypeScript types, checked in CI.
- **Not tested in a hosted environment.** Staging is not deployed, so reports of undelivered emails (US-61) have not been received from Azure itself.
