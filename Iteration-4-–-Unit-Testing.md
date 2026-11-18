Results from CI on `main` at the end of the iteration: [run 43783513530](https://github.com/B-A-D-R-SL/iris/actions/runs/43783513530), commit [`c13fc04`](https://github.com/B-A-D-R-SL/iris/commit/c13fc0482d48aa13e17c4f97455cf3207e09b905) (merge of [#724](https://github.com/B-A-D-R-SL/iris/pull/724)), November 16, 2026, 00:58 UTC, all jobs green. Tools and conventions are on [[Testing Plan]]; coverage is on [[Iteration 4 – Test Code Coverage]].

| Suite | Added in Iteration 4 | Cumulative so far | Result |
| --- | --- | --- | --- |
| Backend (pytest, real PostgreSQL 17) | 2,688 | 3,415 | All passed |
| Frontend (Vitest) | 622 | 981 in 63 files | All passed |
| API type generation (Node test runner) | 1 | 9 | All passed |
| **Total** | **3,311** | **4,405** | |

"Added" is the net change since the end of Iteration 3 (727 backend, 359 frontend, 8 API generation; [[Iteration 3 – Unit Testing]]). Backend coverage in this run is 96.71% (minimum 70%); frontend statements 94.93%.

The same run also passed checks that are not counted above:

| Check | Result |
| --- | --- |
| Photo link expiry with a real five-minute wait, against Azurite | 1 passed |
| Container images and Compose: unit tests of the smoke script, then the smoke tests inside the built images | 9, then 47 backend and 80 frontend passed |
| Release image: built from the root `Dockerfile`, booted against an isolated PostgreSQL, migrated, seeded, and `/api/ready/` checked ([release-image.yml](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/release-image.yml)) | Passed |
| ZAP baseline scan, gitleaks secret scanning, `pip-audit`, `pnpm audit`, SonarQube | Passed |

## What's tested

Backend counts are from `pytest --collect-only` on `main` (3,416 collected: the 3,415 above plus the five-minute expiry test, which runs in its own job). Frontend counts are per-file results of a Vitest run on `main`, whose total matches CI's 981. Parametrized tests count once per case.

| Area | Backend | Frontend | Error and edge cases covered (examples) |
| --- | --- | --- | --- |
| Sign-in, invitations and roles (US-01, US-04) | `accounts/tests`: 215 | `SignIn`, `AcceptInvitation`, `shared/auth`, `features/accounts`: 100 | Expired, used or invalid invitation tokens; password rules with translated messages; unknown service errors keep their details private; lockout and per-IP limits from Iteration 3 |
| Partner applications and stores (US-11, US-12, US-13, US-14) | `stores/tests`: 300 | `PartnerApply`, `PartnerApplications`, `Stores`, `StoreEdit`, `storeForm`: 75 | Rejection needs a reason; a stale application can't be approved after rejection; approval rolls back if the audit write fails; the decision email is sent only after commit; only active admins decide; protected store fields can't be edited |
| Eligibility (US-16) | `eligibility/tests`: 95 | — | Income at the threshold; households of seven or more; each decision logged and audited |
| Walk-in files: registration, notices, approval, duplicates, suspension, search (US-17, US-18, US-25, US-32, US-63) | `households/tests`: 724; `documents/tests`: 119 | `WalkIn/*`, `Household`, `Search`, `features/households`: 163 | Missing or negative notice values; each adult checked, children need no notice; name matching across accents, case and middle names; duplicates across equivalent addresses, only open and unexpired files; concurrent submissions and lock timeouts; suspending cancels open reservations and returns units; reason required and limited by the active rules; search input validated, page size capped, only returned files audited |
| Listings: posting and safety (US-33, US-34, FIX-01, FIX-02, FIX-16) | `listings/tests`: 382 | `NewListing*`, `newListingForm`, `features/listings`: 54 | Limits read from the rule settings; prohibited categories; best-before dates; failures logged without personal data; photos limited by type and size and re-encoded |
| Browse, reserve and pickup (US-36, US-41, US-44) | `reservations/tests`: 210 | household area (`Listings`, `ListingDetail*`, filters, formatting), `ReserveButton`, store `Confirm*`, `PickupScanner`, `features/reservations`: 103 | Signed-out and non-household users refused; sold out, more than the units left, units taken meanwhile; 20 households at once get exactly 5 units; no fourth active reservation from two phones; unknown code, another store's code, two live reservations with one code |
| Email (US-57) | `notifications/tests`: 246 | — | Exactly three retries with fixed delays; only transient failures retried; permanent provider rejection fails without retry; unexpected exceptions never reach log records; mail sent in the saved language |
| Audit log (US-62, FIX-08, FIX-29) | `audit/tests`: 207 | `Audit`, `AuditComponents`: 18 | Events can't be changed or deleted; personal details refused in metadata; household views, eligibility decisions, store events and system events recorded |
| Categories (US-35) | `categories/tests`: 55 | `features/categories`: 39 | Admin only; duplicate codes; deactivate instead of delete |
| Rules, common validation, privacy | `rules/tests`: 79; `common/tests`: 27; `privacy/tests`: 8 | — | Rule versions and schemas; one phone and postal-code rule (FIX-14); validation failures logged |
| Platform: access, settings, logging, files, mail adapters, release (`backend/tests`) | 749 | — | See below |
| App shell, shared forms, UI, translations, lint rules, usability scripts | — | `app/*`, `shared/forms`, `shared/ui`, `test/*`, `scripts/usability`: 429 | Each role sees only its screens; colour contrast of every token pair (80 cases); the same keys in French and English; custom lint rules |

The largest `backend/tests` files: [`test_endpoint_access.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_endpoint_access.py) (221), `test_production_settings.py` (82), `test_failure_logging.py` (51), `test_photos.py` (47), `test_observability.py` (41), `test_staging.py` (39), `test_blob_photos.py` (33), `test_mailers.py` (29).

## Kinds of tests

- **Edge and error cases.** Every Iteration 4 story has tests for refused input, boundaries or failure paths (table above).
- **Integration.**
  - The API is tested against a real PostgreSQL 17 database in CI, including thread-concurrency tests ([`reservations/tests/test_concurrency.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/tests/test_concurrency.py), `households/tests/test_submission_concurrency.py`).
  - Private blob storage against the Azurite emulator ([`tests/test_blob_photos_azurite.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos_azurite.py)).
  - Azure email with the Azure SDK mocked ([`tests/test_mailers.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_mailers.py)).
  - Background job retries through the real worker logic ([`notifications/tests/test_delivery.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_delivery.py), [`test_tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tests/test_tasks.py)).
  - django-allauth session and CSRF flows ([`accounts/tests/test_accounts.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/tests/test_accounts.py), `tests/test_headless_routes.py`).
- **Security.** An authorization matrix checks that every API endpoint denies access by default and that a new, unlisted endpoint is reported ([`test_endpoint_access.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_endpoint_access.py), FIX-07). Production settings are checked in separate processes (`test_production_settings.py`). CI also runs a ZAP baseline scan and gitleaks.
- **Accessibility.** Screen tests run axe checks through the shared render helper ([`frontend/src/test/render.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/render.tsx)); token colour contrast is tested in `app/contrast.test.ts`.
- **Performance.** Household search with 5,000 households (`households/tests/test_search_performance.py`), audit search (`audit/tests/test_search_performance.py`), and paced real HTTP requests against a live server ([`households/tests/test_search_load.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_search_load.py)). Targets are on [[Performance]].

## Mocking and test doubles

| Tool | Used for | Example |
| --- | --- | --- |
| `unittest.mock` (`patch`, `Mock`) | Replacing the Azure SDK and timing in backend tests | [`tests/test_mailers.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_mailers.py), [`audit/tests/test_search_performance.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/tests/test_search_performance.py) |
| pytest `monkeypatch` | Clocks, settings and environment variables | [`households/tests/test_duplicates.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/test_duplicates.py) |
| Fake adapters | A fake mailer and an in-memory file store stand in for Azure in tests and local development | [`adapters/mailer/fake.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/fake.py), [`adapters/file_store/memory.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/file_store/memory.py) |
| Azurite | Azure Blob Storage emulator in CI and Docker Compose | [`tests/test_blob_photos_azurite.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_blob_photos_azurite.py) |
| Vitest `vi.fn` | Stubbed callbacks and API functions in frontend tests | [`features/reservations/ReserveButton.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/features/reservations/ReserveButton.test.tsx) |
| Vitest `vi.stubGlobal` | Replacing `fetch` so screens are tested without a server | [`areas/public/pages/PartnerApply.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/public/pages/PartnerApply.test.tsx), [`areas/household/pages/testListings.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/household/pages/testListings.ts) |

## Known gaps

- **No end-to-end tests.** There is no browser test of a full flow across the frontend and the API. The harness is [SET-20 #411](https://github.com/B-A-D-R-SL/iris/issues/411), open and planned for Iteration 7 ([[Iteration 5 – Plan]]).
- **No load test of the whole system.** Only household search has a paced load test. The general load test is [SET-26 #417](https://github.com/B-A-D-R-SL/iris/issues/417), open.
- **Frontend and API are tested apart.** Frontend tests use a stubbed `fetch`; the contract between them is the generated TypeScript types, checked in CI by `pnpm gen:api --check` and the API generation tests.
- **Two weak tests** were found in the Release 1 audit: `households/tests/test_search_load_server.py` has no assertion, and one test in `rules/tests/test_schemas.py` checks too little. Both are to be fixed in Iteration 5.
- **Not tested in a hosted environment.** Staging is not deployed ([[Release 1 Overview]]).
