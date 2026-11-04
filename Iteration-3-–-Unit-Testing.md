Results from CI on the last pull request of the iteration ([#649](https://github.com/B-A-D-R-SL/iris/pull/649), commit [d7e3be1](https://github.com/B-A-D-R-SL/iris/commit/d7e3be1), which contains all of `main`). Tools and conventions are on [[Testing Plan]].

| Suite | Added in Iteration 3 | Cumulative so far | Result |
| --- | --- | --- | --- |
| Backend (pytest) | 661 | 727 | All passed |
| Frontend (Vitest) | 348 | 359 in 26 files | All passed |
| API type generation (Node test runner) | 0 | 8 | All passed |
| **Total** | **1,009** | **1,094** | |

"Added" is the net change since the end of Iteration 2 (66 backend, 11 frontend and 8 API generation tests, 85 in total). A few earlier tests were rewritten along the way, such as the category page tests in US-35. The tools in `tools/` (mock notice generator, notice reading spike) have their own tests, which CI doesn't run yet.

## What's tested

Backend and frontend counts are pytest and Vitest results; parametrized tests count once per case.

| Area | Backend | Frontend | Error and edge cases covered |
| --- | --- | --- | --- |
| Sign-in and sign-out (US-01) | `accounts/tests`: 44 | `SignIn.test.tsx`, `shared/auth/api.test.ts`, `currentUser.test.ts`: 38 | The same generic message for every rejected sign-in; lockout for 15 minutes after the fifth failure, shared by the app and Django admin; limits per IP address; inactive users refused; sign-out ends the session in every tab; logs never identify the account; the MFA code step; return to the page asked for after sign-in |
| Partner application (US-12) | `stores/tests` (partner application, admin): 104 | `PartnerApply.test.tsx`: 7 | Every field checked with a clear message in French and English; boundary values; an open application with the same email gets 409; the sixth request in an hour from one IP is refused, and forged forwarded headers or signing in do not reset the limit; server-owned fields and missing CSRF tokens refused |
| Eligibility engine (US-16) | `eligibility/tests`: 75 | — | Income exactly at the threshold; households of seven or more; incomes summed in integer cents; invalid sizes, incomes and thresholds refused; missing evidence or rules create no decision; past decisions cannot be changed through Django or SQL; a new rule version never rewrites an old decision |
| Walk-in registration (US-17) | `households/tests`: 44 | `WalkIn.test.tsx`, `walkInForm.test.ts`: 49 | Holder 18 or older and dates of birth within 120 years; Canadian phone and postal code; at most 15 people; one invalid member cancels the whole creation; nothing about the ID stored; drafts saved incomplete and resumed at the right step; only intake workers and admins; the migration upgrade of seeded rows and its rollback |
| Post a listing (US-33) | `listings/tests` (model, posting rules, service, API, configuration): 158 | `NewListing.test.tsx` (US-33 part), `newListingForm.test.ts`, `features/listings/api.test.ts`, time-to-post scripts: 58 | Limits accepted at the boundary and read from the rule settings, not fixed; pickup windows across the Montréal daylight-saving change; another store's or an inactive store's staff refused; server-owned fields refused; missing or malformed rules return 503 and publish nothing; CSRF required |
| Listing safety checks (US-34) | `listings/tests` (safety rule, service, API): 85 | `NewListing.test.tsx` (US-34 part): 4 | Listing refused without the "safe and allowed" tick, with a prohibited category, or with a food best-before date too early; non-food ignores the date; messages in both languages |
| Audit log (US-62) | `audit/tests`: 73 | `Audit.test.tsx`: 12 | Events cannot be changed or deleted through Django or SQL; personal details in metadata refused; an event rolls back with the action it records; search only for admins; Montréal date boundaries; invalid filters refused |
| Categories (SET-12, US-35) | `categories/tests`: 67; `listings/tests/test_category_admin.py`: 3 | `CategoriesPage.test.tsx`, `categoryForm.test.ts`, `features/categories/api.test.ts`: 36 | Admin only; every field and its limits; default value within the listing value limit, checked only when it changes; the code cannot change; duplicate codes, including two admins at the same moment; no delete, a category in use is only deactivated and keeps its listings |
| Rule settings (SET-07, SET-08) | `rules/tests`: 31 | — | Rule versions, value schemas, seeding |
| Stores (US-11) | `stores/tests` (store, B.A.D.R. store seed): 10 | — | Only one B.A.D.R. store; invalid required details |
| Platform, seed data and API schema (SET-01, SET-15, SET-18) | `backend/tests`: 33 | — | Seed counts and fictional data only; a second seed run adds nothing and keeps edited rows; seed refuses accounts without a password outside debug mode |
| App shell, shared forms and translations (SET-13, SET-16) | — | `App.test.tsx`, `navigation.test.ts`, `validators`, `formats`, `fields`, `states`, `theme`, `AppErrorBoundary`, `i18n`, `manifest`, `logger`: 155 | Each role sees only its own screens; the same keys in French and English; a crashed screen shows a plain message and logs no details; accessibility (axe) checks on shared fields |
