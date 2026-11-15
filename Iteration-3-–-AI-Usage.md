**Release 1** · October 21 to November 3, 2026 · [Iteration 3 milestone](https://github.com/B-A-D-R-SL/iris/milestone/33)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected. The files list and the original,
longer record are collapsed under each entry.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-01 Sign in and sign out](#us-01-sign-in-and-sign-out) | @leonlolleonlol, @VladShteren | ChatGPT (OpenAI) | 50% or more (mixed) | [#610](https://github.com/B-A-D-R-SL/iris/pull/610) |
| [US-12 Business applies to become a partner](#us-12-business-applies-to-become-a-partner) | @RyanCheung03 and @Reuven01 | Claude Code (Anthropic) and ChatGPT (OpenAI) | 50% or more | [#618](https://github.com/B-A-D-R-SL/iris/pull/618) |
| [US-16 Eligibility engine](#us-16-eligibility-engine) | @DaniK1001, @VladShteren | ChatGPT (OpenAI) | 50% or more | [#621](https://github.com/B-A-D-R-SL/iris/pull/621) |
| [US-17 Walk-in registration: household and members](#us-17-walk-in-registration-household-and-members) | @ammarranko and @DaniK1001 | ChatGPT (OpenAI) and Claude Code (Anthropic) | 50% or more | [#622](https://github.com/B-A-D-R-SL/iris/pull/622) |
| [US-33 Post a listing](#us-33-post-a-listing) | @markantoun0 and @Anthony4044 | OpenAI Codex and Claude Code (Anthropic) | 50% or more | [#611](https://github.com/B-A-D-R-SL/iris/pull/611) |
| [US-34 Listing safety checks](#us-34-listing-safety-checks) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#624](https://github.com/B-A-D-R-SL/iris/pull/624) |
| [US-35 Admin manages categories](#us-35-admin-manages-categories) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#649](https://github.com/B-A-D-R-SL/iris/pull/649) |
| [US-62 Audit log](#us-62-audit-log) | @Reuven01, @VladShteren | ChatGPT (OpenAI) and OpenAI Codex | 50% or more | [#619](https://github.com/B-A-D-R-SL/iris/pull/619) |
| [SET-14 Module skeletons and the categories reference module](#set-14-module-skeletons-and-the-categories-reference-module) | @DaniK1001 | ChatGPT (OpenAI) | 50% or more | [#608](https://github.com/B-A-D-R-SL/iris/pull/608) |
| [SET-16 Design system, translations and app shell](#set-16-design-system-translations-and-app-shell) | @Anthony4044 | Claude Code (Anthropic) | 50% or more | [#607](https://github.com/B-A-D-R-SL/iris/pull/607) |
| [SET-18 Seed data generator](#set-18-seed-data-generator) | @Lemonada10 | Claude Code (Anthropic) | 50% or more | [#617](https://github.com/B-A-D-R-SL/iris/pull/617) |
| [SET-19 AI reading spike: notice of assessment](#set-19-ai-reading-spike-notice-of-assessment) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#612](https://github.com/B-A-D-R-SL/iris/pull/612) |

## User stories

### US-01 Sign in and sign out

**Story** [#422](https://github.com/B-A-D-R-SL/iris/issues/422) (tasks [#423](https://github.com/B-A-D-R-SL/iris/issues/423), [#424](https://github.com/B-A-D-R-SL/iris/issues/424), [#425](https://github.com/B-A-D-R-SL/iris/issues/425)) · **Pull request** [#610](https://github.com/B-A-D-R-SL/iris/pull/610) (merged Oct 31) · **Directed by** @leonlolleonlol, @VladShteren · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated (one test file below 50%)

**What AI helped with.** ChatGPT (OpenAI) built the `accounts.User` model, the allauth adapter with a shared five-attempt lockout, the PostgreSQL `AuthCache`, the `/api/me/` endpoint, the bilingual sign-in form with an MFA code step and role redirects, the session provider, sign-out controls and the tests for all five roles. Leon approved the test, custom-user and frontend plans, reviewed the migration impact and specified `/staff/households` as the staff landing path. Vlad co-owned the story and wrote the user model and session API.

**How we verified it**

- All 34 focused account tests passed, exercising real sign-in, current-user lookup and sign-out for all five roles, with 100% accounts-module coverage.
- After review fixes, 135 backend tests passed against PostgreSQL, and Ruff, mypy, import-linter and the API-type drift check passed.
- The sign-in page reached 93.61% statement coverage, and after review fixes 202 frontend tests, TypeScript, ESLint, Prettier and the build passed.
- Leon recreated his local database after the custom-user migration and checked the admin, nine rule types, seven LICO sizes and the B.A.D.R. Store.

**Problems found and corrections**

- Review found a dynamic SQL string for cache-table culling and an admin lockout bypass; static SQL and a shared admin authentication form fixed both.
- Review found an inaccessible live session after a failed profile lookup, stale cached data after sign-out and no deep-link handling; a profile-only retry, cache clearing and redirects fixed them.
- Startup exposed a missing Argon2 entry in the lockfile, so `backend/uv.lock` was regenerated.
- The first routing tests used a generic staff path; Leon supplied the `/staff/households` path from US-01, and the tests were corrected before the screen was built.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/accounts/tests/test_accounts.py`
- `frontend/src/app/App.test.tsx`
- `backend/modules/accounts/`
- authentication settings/routes
- development administrator command
- affected regression tests
- `backend/{pyproject.toml,uv.lock}`
- generated API types
- `docs/03-design/{api,database-schema}.md`
- `docs/guides/auth-routing.md`
- `frontend/src/areas/public/pages/SignIn.tsx`
- `frontend/src/shared/{auth,forms}/`
- app providers and layouts
- current-user query
- French/English translations
- frontend tests
- `docs/guides/design-system.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-01.01.1 Sign-in and sign-out tests (#423)**

- Level: 50% or more AI-generated
- Pull request: [#610](https://github.com/B-A-D-R-SL/iris/pull/610)

---

**From the AI_USAGE.md table: T-01.01.2 User model and sign-in API (#424)**

- Level: 50% or more AI-generated for the marked source files, including `backend/pyproject.toml`; Below 50% AI-generated for `backend/modules/rules/tests/test_rule_set_versions.py`; generated migrations, lockfile and API declarations exempt
- Pull request: [#610](https://github.com/B-A-D-R-SL/iris/pull/610)

---

**From the AI_USAGE.md table: T-01.01.3 Sign-in screen and session handling (#425)**

- Level: 50% or more AI-generated
- Pull request: [#610](https://github.com/B-A-D-R-SL/iris/pull/610)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.01.1 Sign-in and sign-out tests (#423)**

- **Leon's direction:** implement the approved test plan and use `/staff/households` as the staff landing path, as updated in US-01.
- **What the AI produced:** expanded account API tests to exercise real sign-in, current-user lookup, and sign-out for all five roles; added a shared-browser-session logout test; expanded the app routing test to cover every role's landing area.
- **How we verified it:** all 34 focused account tests and 54 focused app/navigation tests passed. The accounts module reached 100% coverage in the focused backend run; Ruff, ESLint, TypeScript, and formatting checks passed. Only test files changed for this task, so changed-production-code coverage does not apply.
- **Problems found and corrections:** the first routing expectations used a generic staff path; Leon supplied the updated `/staff/households` path from US-01, and the tests were corrected before the screen was built.
- **Follow-on screen work:** the form, localized errors, and sign-out controls were delivered in T-01.01.3.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.01.3 Sign-in screen and session handling (#425)**

**Leon's direction and AI output:** Leon approved the frontend plan and specified `/staff/households` for staff. The AI built a bilingual sign-in form, CSRF-aware allauth requests, a conditional MFA code step, role redirects, a TanStack Query session provider, and sign-out controls. The `/api/me/` type comes from generated OpenAPI declarations; staff MFA enrollment belongs to US-09 (#436). The work is in [US-01 PR #610](https://github.com/B-A-D-R-SL/iris/pull/610).

**Verification, problems and corrections:** The first 183 frontend tests passed with 92.96% overall statement coverage; the sign-in page reached 93.61%. Review found an inaccessible live session after a failed profile lookup, stale cached data after sign-out, and missing deep-link handling; the AI added a profile-only retry, cache clearing, redirects, and tests. After these fixes, 202 frontend tests, TypeScript, ESLint, Prettier, and the build passed. Earlier corrections fixed a TypeScript parameter property, Fast Refresh lint, and translation-key shape.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.01.2 User model and authentication (#424)**

**Leon's direction and AI output:** Leon approved the custom-user plan and reviewed the migration impact. The AI built `accounts.User`, the allauth adapter with a shared five-attempt lockout, PostgreSQL `AuthCache`, the rate-limited admin form, the `/api/me/` endpoint and serializer, and account tests. It also added `UserFactory` and generated `fr | en` API types in [US-01 PR #610](https://github.com/B-A-D-R-SL/iris/pull/610).

**Verification, problems and corrections:** The backend suite initially passed 129 tests against PostgreSQL; after review fixes, 135 passed. Ruff, mypy, import-linter, and API type drift checks passed. Leon backed up and recreated his local database after the custom-user migration changed its dependency order, then verified the admin, nine rule types, seven LICO sizes, and B.A.D.R. Store. Startup exposed a missing Argon2 lockfile entry; the AI regenerated `backend/uv.lock`. Review also found a dynamic cache-table SQL string and an admin lockout bypass; static SQL and a shared admin authentication form fixed them.

</details>

### US-12 Business applies to become a partner

**Story** [#443](https://github.com/B-A-D-R-SL/iris/issues/443) (tasks [#444](https://github.com/B-A-D-R-SL/iris/issues/444), [#445](https://github.com/B-A-D-R-SL/iris/issues/445), [#446](https://github.com/B-A-D-R-SL/iris/issues/446)) · **Pull request** [#618](https://github.com/B-A-D-R-SL/iris/pull/618) (merged Nov 3) · **Directed by** @RyanCheung03 and @Reuven01 · **AI tool** Claude Code (Anthropic) and ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) analyzed US-12, then implemented the `PartnerApplication` model, the `Store` link, the submission service with its confirmation email, the public `POST /api/partner-applications/` endpoint, the read-only admin, translations and tests from Ryan's approved plan. ChatGPT (OpenAI) helped Reuven write and review the `/partner/apply` form, its API integration, translations and tests.

**How we verified it**

- The backend tests covered each acceptance criterion: bilingual field validation, the email after commit, admin permissions, duplicates under six concurrent requests and the rate limit; 408 backend tests passed.
- The frontend suite passed 265 tests, and the partner application backend API suite passed 61 tests.
- A fictional application submitted through the local page returned 201, sent an email visible in Mailpit and appeared in the admin.
- Leon's review checked duplicate prevention, public access and confirmation email scheduling against [#444](https://github.com/B-A-D-R-SL/iris/issues/444) and [#445](https://github.com/B-A-D-R-SL/iris/issues/445) ([comment](https://github.com/B-A-D-R-SL/iris/pull/618#issuecomment-6594225480)).

**Problems found and corrections**

- Ryan's review found the page's error messages differed from `forms-and-fields.md` and two files lacked AI headers; Reuven fixed both in `5c5175c` and added tests ([comment](https://github.com/B-A-D-R-SL/iris/pull/618#issuecomment-6595725582)).
- Automated review found authentication changes could reset the per-IP quota; `6945aa5` counted the limit per IP for every caller, with regression tests in `bbfb6cd`.
- Leon suggested a retry path for confirmation emails; Ryan deferred it to US-57 ([#538](https://github.com/B-A-D-R-SL/iris/issues/538)), whose acceptance criteria already require three retries ([comment](https://github.com/B-A-D-R-SL/iris/pull/618#issuecomment-6594736475)).
- Locking for concurrent throttle checks was declined; `BR-PARTNER-02` documents the best-effort limit, and a database constraint blocks duplicate open applications.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/stores/{models.py,services.py,admin.py,api/,locale/,README.md}`
- `backend/iris/{urls.py,settings/base.py}` (route
- throttle rate
- `NUM_PROXIES`
- `django.contrib.postgres`)
- `backend/pyproject.toml` (stores → categories boundary)
- regenerated API types
- `docs/03-design/{api,database-schema}.md`
- `docs/04-architecture/architecture.md`
- `backend/modules/stores/tests/{factories.py,test_partner_application_model.py,test_partner_application_service.py,test_partner_application_api.py,test_admin.py}`
- `frontend/src/areas/public/pages/PartnerApply*`
- `frontend/src/areas/public/pages/partnerApplication.ts`
- `frontend/src/app/App.tsx`
- French and English translations

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-02.12.2 PartnerApplication model and API (#445)**

- Level: 50% or more AI-generated (generated migration and API declarations exempt)
- Pull request: Not yet opened (`US-12-partner-application-api` branch)

---

**From the AI_USAGE.md table: T-02.12.1 Unit tests: Business applies to become a partner (#444)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`US-12-partner-application-api` branch)

---

**From the AI_USAGE.md table: T-02.12.3 Become a partner page (#446)**

- Level: 50% or more AI-generated
- Pull request: [#618](https://github.com/B-A-D-R-SL/iris/pull/618)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-02.12.3 Become a partner page (#446)**

- **AI assistance:** ChatGPT helped write and review the form, API integration, translations and tests using the existing requirements and partner application API.
- **Verification:** the frontend suite passed 265 tests, the partner application backend API suite passed 61 tests, and a fictional application was submitted through the local frontend and backend. Teammate review is pending.
- **Dependency:** the backend is on the open US-12 pull request, #618.

</details>

### US-16 Eligibility engine

**Story** [#457](https://github.com/B-A-D-R-SL/iris/issues/457) · **Pull request** [#621](https://github.com/B-A-D-R-SL/iris/pull/621) (merged Nov 2) · **Directed by** @DaniK1001, @VladShteren · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** Dani designed the eligibility logic and wrote the initial pseudocode. ChatGPT (OpenAI) then helped translate it into working code: the LICO rule in `domain/eligibility.py` using integer cents, the immutable decision model, the transactional decision service with staff authorization, the tests, migrations and documentation. Dani reviewed and refined the implementation throughout.

**How we verified it**

- 75 eligibility tests and all 388 backend tests passed locally, with 100% coverage of the eligibility domain code.
- All 21 mandatory threshold boundary cases passed, and the official 2024 Statistics Canada LICO thresholds were verified.
- Ruff, mypy, import-linter and the migration checks passed.

**Problems found and corrections**

- The PostgreSQL `ArrayField` configuration and several type-checking and lint errors needed fixes.
- The corrections added adult-count completeness validation and negative tests for it.
- Ammar's review flagged the test fixture's old `walk-in` channel value after the US-17 model change; Dani updated the test in `8610e96` ([review](https://github.com/B-A-D-R-SL/iris/pull/621#pullrequestreview-5732137081)).

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/eligibility/{domain/eligibility.py,models.py,services.py,tests/}`
- migrations
- documentation
- settings

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-16 Eligibility engine (#457)**

- Level: 50% or more AI-generated; migrations generated by Django
- Pull request: PR #621; 75 eligibility tests and 388 backend tests passed locally, domain coverage 100%; real household/notice integration pending

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): US-16 Eligibility engine (#457)**

- **AI contribution:** I first designed the eligibility logic and wrote
  the initial pseudocode myself. I then used ChatGPT to help translate
  my pseudocode into working code, including the LICO rule, decision model,
  service, tests, migrations, and documentation. I reviewed and refined
  the implementation throughout development.
- **Verification:** 75 eligibility tests and 388 backend tests passed locally.
  Domain coverage reached 100%; Ruff, mypy and architecture checks passed.
- **Corrections:** Fixed PostgreSQL ArrayField configuration, type-checking
  and lint issues; added adult-count completeness validation and negative tests.
- **Outstanding:** Real household/notice integration, audit events,
  and end-to-end API verification.

</details>

### US-17 Walk-in registration: household and members

**Story** [#461](https://github.com/B-A-D-R-SL/iris/issues/461) (tasks [#462](https://github.com/B-A-D-R-SL/iris/issues/462), [#463](https://github.com/B-A-D-R-SL/iris/issues/463), [#464](https://github.com/B-A-D-R-SL/iris/issues/464), [#465](https://github.com/B-A-D-R-SL/iris/issues/465)) · **Pull request** [#622](https://github.com/B-A-D-R-SL/iris/pull/622) (merged Nov 4) · **Directed by** @ammarranko and @DaniK1001 · **AI tool** ChatGPT (OpenAI) and Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) drafted the backend from Dani's skeleton and pseudocode: `Household` and `Member` models, address and person normalization, staff-only `create_walk_in` and `update_draft` services, and the household endpoints. Claude Code (Anthropic) built the four-step staff walk-in screens, API client and tests, consent fields and the migration fix. Ammar chose the story's fields over the wireframe's, four steps, and storing consent on the household, and restructured two step components himself.

**How we verified it**

- Dani ran 28 focused household tests and all 327 backend tests, which passed at 90.36% coverage, plus Ruff, mypy, import-linter and OpenAPI validation.
- 48 new Vitest tests covered form rules at the 18-year and 120-year boundaries, server-error mapping, resume logic, every role and axe checks; all 307 frontend tests passed.
- Ammar tested the screens by hand against the running backend: validation, the 18-year rule, saving and resuming drafts, English, an unknown draft and data read back.
- Two migration tests checked upgrading a seeded row and reversing it; afterwards 348 backend tests (91.2% coverage) and 308 frontend tests passed.

**Problems found and corrections**

- The first run of the new migration tests found PostgreSQL's "pending trigger events" failure in the hand-edited `0002_walk_in_registration`, which was then fixed.
- A forbidden direct import from `modules.households.api.views` into the accounts authentication module was replaced by the existing project-wide DRF authentication configuration.
- OpenAPI's `preferred_language` choices produced two warnings that blocked generated API types; aligning the choices and naming the enum explicitly fixed generation.
- An earlier AI fix script failed because its exact-text replacement did not match Ruff-formatted source; the revised script applied without changing unrelated code.
- Initial Ruff failures (imports, formatting, magic numbers) were fixed, and four mypy errors were resolved with the concrete user model type.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/staff/pages/WalkIn/`
- `frontend/src/features/households/walkInApi.ts`
- `frontend/src/app/App.tsx`
- French/English translations
- consent fields in `backend/modules/households/` (model
- services
- serializers
- tests; migration exempt)
- `backend/modules/households/{models.py,domain/address.py,domain/person.py,migrations/0001_initial.py,tests/factories.py,tests/test_address.py,README.md}`
- `backend/pyproject.toml`
- `backend/modules/households/{services.py,queries.py,api/serializers.py,api/views.py,api/urls.py,tests/test_walk_in.py,README.md}`
- `backend/iris/{urls.py,settings/base.py}`
- `frontend/src/shared/api/generated.d.ts`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-03.17.4 Walk-in form screens and T-03.17.1 tests (#465, #462)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`US-17` branch)

---

**From the AI_USAGE.md table: T-03.17.2 Household/Member models and normalization (#463)**

- Level: 50% or more AI-generated (including the AI-drafted migration; not an automatically generated migration)
- Pull request: Not yet opened (`US-17` branch; teammate review pending)

---

**From the AI_USAGE.md table: T-03.17.3 Staff walk-in registration services and API (#464)**

- Level: 50% or more AI-generated for the Python source, tests and configuration edits; generated TypeScript declarations exempt
- Pull request: Not yet opened (`US-17` branch; teammate review pending)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-03.17.2 and T-03.17.3 Walk-in household registration (#463, #464; US-17)**

- **Developer direction and AI assistance:** The owner requested implementation of the two assigned backend tasks for US-17 and chose a shared `US-17` branch. ChatGPT consulted the project proposal, team reference ZIPs, repository conventions and issue acceptance criteria, then drafted a ZIP-based implementation, two follow-up quality-fix scripts and an OpenAPI enum fix. The owner applied the files locally, executed all commands, investigated failures with ChatGPT, and retained responsibility for review, commits and integration. No pull request or merge has been completed.
- **What the AI produced:** A Django `Household`/`Member` schema and AI-drafted initial migration, address and person normalization, reusable test factories, staff-restricted `create_walk_in` / `update_draft` services, POST/GET/PATCH household endpoints, permission and draft audit-event tests, API serializers, routes, and module documentation. Supporting changes registered the routes, accommodated test-only factory imports, named the shared preferred-language enum for OpenAPI, and regenerated TypeScript API declarations. The implementation stores an in-person identity-check flag, not identification-document content.
- **Verification performed by the owner:** 28/28 focused household tests passed. The complete backend suite passed **327/327** tests at **90.36%** coverage (required minimum 70%) after the final schema changes. Ruff lint/format, mypy (270 source files), all three import-linter contracts, Django system checks and migration-drift checks passed. OpenAPI generation with validation and `--fail-on-warn`, generated API-type drift checks, and frontend TypeScript checks passed. The full frontend suite passed **259/259** tests across 21 files with **92.53% statement coverage**; ESLint and the production build also passed.
- **Problems found and corrections:**
  - A previously reused local PostgreSQL volume had an inconsistent `account` / `accounts` migration history and caused backend restart loops. The owner created a separate `iris_us17` development database instead of deleting the existing database; migrations then applied. This was a local environment issue, not a household schema test failure.
  - Initial Ruff failures (imports, formatting, a string-join recommendation and magic numbers) were corrected; four mypy errors were resolved by using the concrete user model type. A forbidden direct import from `modules.households.api.views` into the accounts authentication module was removed in favor of the existing project-wide DRF authentication configuration.
  - An earlier AI fix script failed because its exact-text replacement did not match Ruff-formatted source; the script was revised and successfully applied without changing unrelated code.
  - OpenAPI's `preferred_language` choice sets produced two warnings and blocked generated API types. The labeled choices were aligned and an explicit enum name was configured; schema validation, generated declarations and TypeScript checks then passed.
  - The default `pnpm format:check` flagged 100 frontend files on the Windows checkout. Re-running the same check with `--end-of-line auto` passed, indicating a line-ending mismatch; unrelated frontend files were not reformatted. GitHub CI's default formatting check is still to be verified.
- **Remaining review/integration:** The household draft currently has a local `HouseholdDraftEvent` audit trail; the team must decide how to integrate it with the central US-62 audit service before merging. The staff registration UI belongs to a separate task (#465), not these backend tasks. Peer review, security/dependency-audit CI results and final merge remain pending.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-03.17.4 Walk-in form screens and T-03.17.1 tests (#465, #462; US-17)**

- **What the AI produced:** with Claude Code, under Ammar Ranko's direction: the staff walk-in screens at `/staff/walk-in` and `/staff/walk-in/:id` (steps holder, address, members, review; "Save draft" and the "Draft saved" screen from Figma W3), the API client for the T-03.17.3 endpoints, the form rules and API mapping, a local select field, French and English texts, and the Vitest tests.
- **Developer direction and review:** Ammar provided the requirements the AI worked from (the acceptance criteria of user story #461, tasks #462 and #465, and the Figma W3 wireframes) and required the work to follow them and the repository's existing conventions. He stopped the work mid-way to check its direction, had each file explained, reviewed the changes, and had them committed as one commit per file so each part can be reviewed separately. He restructured `HolderStep.tsx` and `AddressStep.tsx` himself (a separate props type, field lists rendered with `map`, a shared translation prefix), and `MembersStep.tsx` and `ReviewStep.tsx` were then aligned to that structure.
- **Owner's decisions:** follow the Figma W3 look but the fields of user story #461 and the T-03.17.3 API, because the wireframe's counts, income and needs fields are not in the story's acceptance criteria; document the walk-in form in the requirements so later stories (US-18, US-19) use the same fields; use four steps as in #465 instead of the wireframe's single page; rather than send a field the API refuses, store the walk-in consent on the household for now (time given and text version), Ammar offered to add it in the backend as well and the T-03.17.3 owner agreed; work directly on the shared `US-17` branch.
- **How we verified it:** 48 new Vitest tests (33 for form rules, payload, server-error mapping and resume logic, table-driven at the 18-year and 120-year boundaries; 15 for the screen through the router: create, resume, add a member, server and network errors, French/English, every role allowed or refused, axe checks). All 307 frontend tests pass; coverage of the new code is 94% of statements. TypeScript, ESLint, Prettier (new files, `--end-of-line auto` on Windows) and the production build pass. Ammar then tested the screens by hand in the browser against the running backend (Docker Compose): validation messages, the 18-year rule, saving and resuming a draft, the address and members steps, the review and "Draft saved" screens, English, an unknown draft, and the saved data read back from the API. Everything behaved as expected.
- **Problems found and corrections:**
  - The first save must be a POST that creates the draft, and the page then moves to `/staff/walk-in/:id`; the saved draft is put in the query cache and the next step is passed in the navigation state, so the form does not reload or lose its step.
  - Mantine's select is labelled twice (input and option list), so the tests find it by its `combobox` role.
  - Translation keys must have three parts, so every new text is under `staff.walkIn`; the field labels reuse `household.registration*`.
- **Consent follow-up:** with Claude Code: two `Household` fields (`consent_data_processing_at`, `consent_text_version`) with migration `0002_household_consent`, the API field `consent_data_processing` (sending it again keeps the first time; `false` clears it), five backend tests, regenerated API types, the holder-step checkbox (required to continue, may wait in a draft), the review line, French/English texts, frontend tests, and the schema, ERD, walk-in sequence and module README updates. Verified: 33 household backend tests, Ruff, mypy, import-linter and `makemigrations --check` pass; all 308 frontend tests pass.
- **Households migration conflict (SET-18 / US-17):** following the decision on #461 (proposed by Dani, agreed by Firas; Ammar took on the fix), with Claude Code: `main` merged into `US-17`, SET-18's `0001_initial` kept, a new `0002_walk_in_registration` generated and edited by hand to convert seeded rows (channel `walk-in` to `walk_in`, NULL `unit` to empty, with `SET CONSTRAINTS ALL IMMEDIATE` so PostgreSQL allows the table changes), the consent migration renumbered to `0003`, `HouseholdStatus`/`HouseholdChannel` kept as aliases for the seed, and two small seed fixes (channel value, and `identity_checked_in_person` set for verified files). Two migration tests (upgrade of a seeded row and reverse) were added; the first run of those tests found the PostgreSQL 'pending trigger events' failure, which was then fixed. Verified: 348 backend tests (91.2% coverage), Ruff, mypy, import-linter, `makemigrations --check`, API-type drift check, and 308 frontend tests pass. Adding a holder `Member` to seeded households stays with the SET-18 owner.
- **Remaining:** the set-password email (acceptance criterion 4) depends on US-18 and US-57; staff can only reopen a draft from its link until search (US-63) exists. Peer review and CI remain pending.

</details>

### US-33 Post a listing

**Story** [#491](https://github.com/B-A-D-R-SL/iris/issues/491) (tasks [#492](https://github.com/B-A-D-R-SL/iris/issues/492), [#493](https://github.com/B-A-D-R-SL/iris/issues/493), [#494](https://github.com/B-A-D-R-SL/iris/issues/494), [#495](https://github.com/B-A-D-R-SL/iris/issues/495), [#496](https://github.com/B-A-D-R-SL/iris/issues/496)) · **Pull request** [#611](https://github.com/B-A-D-R-SL/iris/pull/611) (merged Oct 31) · **Directed by** @markantoun0 and @Anthony4044 · **AI tool** OpenAI Codex and Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex wrote the listing-posting backend and tests: validation, role and store permission checks, the POST endpoint, translated errors and safety and photo interfaces, with Mark requiring the repository architecture and no integration of Vlad's account code or Ryan's safety checker. Claude Code (Anthropic) built Anthony's phone-first posting form at `/store/listings/new` from his SET-11 flow and the time-to-post study tools. Anthony chose to send category codes rather than database IDs.

**How we verified it**

- Under Mark's direction, all 228 backend tests passed at 90.01% coverage, covering validation boundaries, permissions, server-controlled fields, safety refusals, upload checks, translated responses and CSRF enforcement.
- 32 new Vitest tests covered the form rules, payload, API client and whole screen with axe checks; all 204 frontend tests and 255 backend tests passed.
- 18 unit tests covered the timing tools, and a headless Edge run timed a post, matched it against the scenario and printed the report.
- Mark had every changed backend file explained and reviewed; Anthony reviewed the form code and checked the screen in his browser through the preview API.

**Problems found and corrections**

- Mark asked for real JPEG and PNG signature checks instead of trusting the declared content type; signature checks and mismatch tests were added.
- At Mark's request, responses dropped the private photo-storage reference, and missing posting-rule keys now return HTTP 503, with tests confirming no listing is saved.
- The 7-days-ahead check added calendar days, an hour off across the 1 November 2026 daylight-saving change; it now adds 168 hours.
- The best-before picker's minimum date silently dropped earlier dates; without it, the date stays visible with its explanation, as in the SET-11 error state.
- Anthony's practice run showed a new clock starting on return to the browser and F5 not restarting it; a page reload now drops the running clock.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/{__init__.py,apps.py,models.py,migrations/0001_initial.py,tests/}`
- `backend/modules/categories/tests/{factories.py,test_category_model.py}` (its minimal Category model and migration were replaced by #377's when `main` was merged into `US-33-post-a-listing`)
- `backend/iris/settings/base.py`
- `frontend/src/areas/store/{pages/NewListing.tsx,pages/newListingForm.ts,components/CategoryPicker.tsx}` and their CSS and tests
- `frontend/src/features/listings/`
- `frontend/src/shared/forms/IntegerField.tsx`
- `frontend/src/shared/api/csrf.ts`
- translations
- `frontend/src/app/App.tsx`; the category-code change in `backend/modules/listings/` (serializers
- service
- domain input
- tests) and `backend/modules/categories/queries.py`; regenerated API types; `docs/guides/{listing-posting,design-system}.md`
- `docs/usability/time-to-post.md` (study plan and results template)
- `frontend/scripts/usability/` (preview API
- timing rules
- report
- tests)
- `frontend/package.json` (scripts)
- `frontend/.gitignore`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-05.33.2 Listing model (#493)**

- Level: 50% or more AI-generated (generated migrations exempt)
- Pull request: Not yet opened (`US-33-post-a-listing` branch)

---

**From the AI_USAGE.md table: T-05.33.4 Posting form (#495)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`US-33-post-a-listing` branch)

---

**From the AI_USAGE.md table: T-05.33.5 Time-to-post check (#496)**

- Level: 50% or more AI-generated; the times and observations come from the sessions
- Pull request: Not yet opened (`US-33-post-a-listing` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-05.33.3 Posting service/API and T-05.33.1 tests (#494, #492)**

- **What the AI produced:** with OpenAI Codex, the independent listing-posting
  backend and tests (50% or more AI-generated): validation, role/store permission
  checks, database operations, safety/photo integration interfaces, the POST
  endpoint, translated errors, generated API types, and documentation. Mark
  required compliance with the repository architecture and testing without
  integrating Vlad's account code or implementing Ryan's safety checker.

- **How we verified it:** Codex ran the checks under Mark's direction against
  local PostgreSQL. All 228 backend tests passed with 90.01% coverage, exceeding
  the 70% gate. Ruff lint and formatting, mypy across 91 files, the existing
  import-linter contract, Django system checks, and missing-migration checks
  passed. OpenAPI validation and generated-type drift checks passed; API
  generator tests recorded seven passes and one expected Python-only skip.
  All 11 frontend tests, TypeScript checking, production build, ESLint,
  generated-declaration formatting, and Git whitespace checking passed.
  Tests cover validation boundaries, permissions, server-controlled fields,
  database writes, rule versions, safety refusals, upload checks, cleanup,
  translated responses, and CSRF enforcement. all implemented files have been reviewed.

- **Problems found and corrections:**
  - Mark requested explanations of every changed file and questioned the
    dependencies, database requirements, injection protection, and backend
    translations. The decisions and remaining integration boundaries were
    explained against the repository documentation.
  - Mark identified a leading blank line that failed formatting. Removed it
    using Ruff and reran the static checks.
  - Mark requested removal of the private photo-storage reference from
    responses. Removed it, updated schema assertions, and regenerated API types.
  - Mark requested checking actual JPEG/PNG signatures instead of trusting
    only the declared content type. Added signature checks and mismatch tests,
    and updated existing photo fixtures.
  - Mark requested controlled handling of missing or unexpected posting-rule
    keys. These now return HTTP 503, with service tests and English/French API
    tests confirming that no listing is saved.

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-05.33.4 Posting form (#495)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: the one-screen, phone-first posting form at `/store/listings/new` following his SET-11 "Store - Post a listing" flow (bottom-sheet category picker with food first, − / + steppers, day chips, unit switch, best-before date for food only, error summary, publish bar that stays above the tab bar), the API client with CSRF and `Accept-Language`, a shared `IntegerField`, French and English texts, and tests. Before the form, `main` was merged into `US-33-post-a-listing` to bring in SET-16 and SET-14.
- **Owner's decisions:** change the posting API to take the category **code**, because `GET /api/categories/` deliberately exposes no database IDs; add test-only import-linter exceptions for the listings tests rather than loosen SET-14's contract for every module; show "L'adresse de votre commerce" instead of the real address until a store endpoint exists; leave everything uncommitted for review.
- **How we verified it:** 32 new Vitest tests (form rules, payload, API client and the whole screen through the router, including axe checks) and all 204 frontend tests pass; TypeScript, ESLint, Prettier and the production build pass. Backend: 255 tests pass (90.3% coverage); Ruff, mypy, import-linter, `manage.py check` and `makemigrations --check` pass; API types regenerated and the drift check passes. Anthony reviewed the code before committing it and checked the screen in his browser through the preview API; the one-hand check is part of T-05.33.5's sessions.
- **Problems found and corrections:**
  - The 7-days-ahead check first added calendar days, which is one hour off from the server's elapsed-time rule across a daylight-saving change (1 November 2026); it now adds 168 hours, and the tests use a week without a change so they pass in any time zone.
  - The best-before date picker first had a minimum date, so an earlier date was silently dropped and the field said "Remplissez ce champ."; without it the date stays visible with its explanation, as in the SET-11 error state.
  - ESLint's React Compiler rules refused reading a ref inside the submit handler; scrolling to the notices now happens in an effect, after they render.
  - The merge with `main` registered the categories app twice and broke the listings tests against SET-14's new rules; the duplicates were removed and the tests adapted (`RuleValidationError`, constraint name).

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-05.33.5 Time-to-post check (#496)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: the study plan in `docs/usability/time-to-post.md` (set-up, French scenario card, procedure, results and fixes templates, limitations) and the tools in `frontend/scripts/usability/`: a preview API that answers as a store worker until US-01, times each participant from the form appearing to the accepted post, checks the post against the scenario and prints the median, plus a report script and 18 unit tests.
- **Owner's decisions:** time runs automatically in the preview (stopwatch as backup); run the sessions in the browser's phone view on a PC rather than on phones; one food listing for everyone; commit the tools with tests so the team can rerun the study.
- **How we verified it:** the 18 tool tests pass with the 204 existing frontend tests. End to end, a page opened in headless Edge as `?participant=P1` started P1's clock through Vite's proxy, a post was timed and matched the scenario, and the report printed the table. Anthony reviewed the code and ran a practice session with the preview. The sessions themselves, and so the times, are his to run.
- **Problems found and corrections:**
  - The categories are refetched when the tab becomes visible again, so "first request after the page loads" could have started a clock early; each participant now has their own clock, started by their page's first load and keyed by the code in the page address.
  - Anthony's practice run showed a new clock starting when he came back to the browser, and pressing F5 did not restart it; a page reload (its `/api/me/` request) now drops the running clock, and the preview prints it.
  - Vitest's Node environment cannot load the shared test set-up (it needs `document`); the tool tests run in the default jsdom environment, where Node's `http` still works.

</details>

### US-34 Listing safety checks

**Story** [#497](https://github.com/B-A-D-R-SL/iris/issues/497) (tasks [#498](https://github.com/B-A-D-R-SL/iris/issues/498), [#499](https://github.com/B-A-D-R-SL/iris/issues/499), [#500](https://github.com/B-A-D-R-SL/iris/issues/500)) · **Pull request** [#624](https://github.com/B-A-D-R-SL/iris/pull/624) (merged Nov 3) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote, from a plan Ryan reviewed first, the pure safety rule `listings/domain/safety.py`, the new messages and French translations, the store-only `GET /api/store/listings/categories/` endpoint, the form's switch to it, the tests and documentation. Ryan decided to hide prohibited categories in the form while the server still refused them, show the minimum date in the best-before message and keep the prohibited-items list as a placeholder link.

**How we verified it**

- 68 new backend tests (32 rule, 11 service, 25 API) used the real rule and PostgreSQL; 381 backend tests passed at 92.75% coverage, with Ruff, mypy and import-linter.
- 7 new frontend tests passed within the full suite of 266 tests at 92.62% coverage, with ESLint, TypeScript, the build and the type-drift check.
- The rendered messages were checked in both languages against the SET-11 mockup, for example "Choisissez le 10 oct. 2026 ou après (fin de la cueillette)."
- A stdlib script compiled the French catalog after first reproducing the committed `.mo` exactly from the old `.po`.

**Problems found and corrections**

- The AI planned a long month in the best-before date; the SET-11 mockup shows a short month ("10 oct. 2026"), so the format changed.
- The AI first left out the prohibited-items link as minor; after checking the mockup it reported the link as part of the design, and Ryan chose a placeholder.
- The AI's first explanations of the story were too dense; they were rewritten in plain language before Ryan made any decision.
- First test runs caught mistakes: `Refusal` equality including `params`, a saved `Accept-Language` header overriding French requests, and a test deleting published rule versions, replaced by patching the rule lookup.
- `SafetyRulesInvalid` went in `domain/posting.py`, not `safety.py`, so the service catches it without eagerly importing the safety module and US-33's missing-checker path still works.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/{domain/safety.py,domain/posting.py,services.py,queries.py,api/,locale/fr/LC_MESSAGES/,README.md}`
- `backend/modules/listings/tests/{test_safety.py,test_safety_service.py,test_safety_api.py}`
- `frontend/src/areas/store/{components/ProhibitedItemsLink.tsx,components/CategoryPicker.tsx,pages/NewListing.tsx,pages/NewListing.module.css,pages/NewListing.test.tsx}`
- `frontend/src/features/{listings/api.ts,listings/api.test.ts,categories/api.ts}`
- translations
- regenerated API types
- `docs/guides/listing-posting.md`
- `docs/03-design/api.md`
- `docs/02-requirements/forms-and-fields.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-34 Listing safety checks (#497: #498, #499, #500)**

- Level: 50% or more AI-generated (generated API declarations exempt; compiled catalog generated from the `.po` source)
- Pull request: Not yet opened (`feat/US-34-listing-safety` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): US-34 Listing safety checks (#497: #498, #499, #500)**

- **Feature or task:** US-34 (#497), the safety rules every listing must pass before it is published: the safe-and-allowed tick (stored with who and when), a best-before date for food on or after the pickup end date plus a margin, and no category on the prohibited list. Tasks T-05.34.1 tests (#498), T-05.34.2 safety rule (#499) and T-05.34.3 form messages (#500).
- **What the AI produced:** with Claude Code, from a plan the owner reviewed and decided on first: the pure rule `listings/domain/safety.py`, optional `params` on `Refusal` and the Montreal pickup date in `safety_payload`, the new messages and their French translations, the store-only `GET /api/store/listings/categories/` endpoint (active categories minus prohibited ones), the form's switch to that endpoint, placeholder "See the list of prohibited items" links, the tests, the regenerated API types, and the documentation. The owner's decisions: hide prohibited categories in the form (the server still refuses them); show the minimum date in the best-before message, as the spec and the SET-11 mockup do; ignore a best-before date on non-food; repeat the tick check inside the safety rule; keep the prohibited-items list as a placeholder link only; and the wording of the two messages no spec defines (prohibited category, missing best-before date).
- **How we verified it:** 68 new backend tests (32 pure rule tests, 11 service tests and 25 API tests, all with the real rule and PostgreSQL) and 7 new frontend tests. The full backend suite passed (381 tests, 92.75% coverage; `safety.py` and `queries.py` fully covered). Ruff lint and format, mypy, the three import-linter contracts, Django checks and the missing-migration check passed. The full frontend suite passed (266 tests, 92.62% coverage), and ESLint, TypeScript checking, the production build and the generated-type drift check passed. The French catalog was compiled with a stdlib script that first reproduced the committed `.mo` exactly from the old `.po`. The rendered messages were checked in both languages against the mockup ("Choisissez le 10 oct. 2026 ou après (fin de la cueillette).").
- **Problems found and corrections:**
  - The AI first planned a long month in the best-before date ("14 novembre 2026"); the SET-11 mockup shows a short month ("10 oct. 2026"), so the format was changed.
  - The AI's first explanations of the story were too dense for the owner to follow; they were rewritten in plain language before any decision was taken.
  - The AI first treated the prohibited-items link as minor and left it out; after checking the mockup it reported the link as part of the design, and the owner chose a placeholder.
  - `SafetyRulesInvalid` was placed in `domain/posting.py`, not `safety.py`, so the service can catch it without importing the safety module eagerly and US-33's "missing checker" path keeps working.
  - Test mistakes caught on the first runs: `Refusal` equality includes `params`; the API client's saved `Accept-Language` header overrode the per-request one in the French cases; published rule versions cannot be deleted, so "no rule in effect" is simulated by patching the rule lookup. Ruff also flagged naive test datetimes and mypy two loose test types; all fixed.
  - Some frontend tests (US-33's posting form and US-01's sign-in) time out at random under coverage in the local Docker container. The unchanged `main` code times out the same way, so this is not caused by US-34; with a longer test timeout every test passes.

</details>

### US-35 Admin manages categories

**Story** [#501](https://github.com/B-A-D-R-SL/iris/issues/501) (tasks [#502](https://github.com/B-A-D-R-SL/iris/issues/502), [#503](https://github.com/B-A-D-R-SL/iris/issues/503)) · **Pull request** [#649](https://github.com/B-A-D-R-SL/iris/pull/649) (merged Nov 4) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote the admin endpoints for listing, adding and changing categories by code, the admin-only `create_category` and `update_category` services, a pure `validate_default_value` rule, the extended `/staff/categories` page, translations, tests and documentation. Ammar supplied the requirements, approved a written plan first, and decided: no delete, only deactivate and reactivate; a code fixed at creation; the value limit read from the rule setting; and the admin role checked in view and service.

**How we verified it**

- 34 new tests in `test_staff_api.py` covered every field and refusal, the value limit at and above the rule setting, duplicate codes, no delete (405), every role refused and both languages.
- Three tests in `listings/tests/test_category_admin.py` checked that a used category was deactivated, not deleted, kept its listing link, and blocked posting until reactivated.
- 30 frontend tests in `categoryForm.test.ts` and `CategoriesPage.test.tsx` covered form rules, the page's add, edit, deactivate and reactivate flows, errors, both languages and an axe check.
- After the CodeRabbit fixes, 727 backend tests passed at 93% coverage and 359 frontend tests at 93%, each fix with a regression test that fails without it.

**Problems found and corrections**

- The generated API types showed `default_value_cents` as optional while the create service read it directly, risking a 500; the field became required, with a test.
- CodeRabbit found the edit form re-sent the default value, so renaming an older category after a lower limit was refused; the value is now checked only when changed.
- Two admins adding the same code at once got a 500 from the unique constraint; `create_category` now returns the duplicate-code message for that case only.
- `CategoryForm.tsx` and `categoryForm.ts` differed only in letter case, which Windows treats as one file; the dialog became `CategoryDialog.tsx`.
- Ammar rejected the AI's proposed audit of category changes because US-35 does not require it and the US-62 log covers household views and decisions only.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/tests/test_category_admin.py`
- `backend/modules/categories/` (`domain/rules.py`
- `queries.py`
- `services.py`
- `api/serializers.py`
- `api/staff_views.py`
- `api/staff_urls.py`
- `tests/test_staff_api.py`
- French catalog
- README)
- `backend/iris/urls.py`
- `backend/pyproject.toml` (test-only import exceptions)
- `frontend/src/features/categories/` (`adminApi.ts`
- `categoryForm.ts`
- `CategoryDialog.tsx`
- `CategoriesPage.tsx` and tests)
- translations
- regenerated API types
- `docs/02-requirements/forms-and-fields.md`
- `docs/03-design/{api,database-schema}.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-05.35.2 Category admin API and screen (#503) and T-05.35.1 tests (#502)**

- Level: 50% or more AI-generated (generated API declarations and compiled catalog exempt)
- Pull request: Not yet opened (`user_story/US-35` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): T-05.35.2 Category admin API and screen and T-05.35.1 tests (#503, #502; US-35)**

- **What the AI produced:** with Claude Code, under Ammar Ranko's direction: the admin endpoints `GET`/`POST /api/staff/categories/` and `PATCH /api/staff/categories/{code}/`, the admin-only `create_category` and `update_category` services (built on the existing `save_category()`), a pure `validate_default_value` rule, two read-only queries, the French catalog for the categories module, the extended `/staff/categories` page (status column, add and edit dialog, deactivate with confirmation, reactivate), French and English texts, the backend and frontend tests, and the documentation updates.
- **Developer direction and review:** Ammar provided the requirements (user story #501, task #503, the Release 1 plan and the category business rules), asked for a written plan with request and screen examples before any code, and approved it. He then took over the US-35 tests task (T-05.35.1) from Ryan. Before committing, he had every file explained by following one request through each layer (page, form, API client, view, serializer, service, pure rule, database), checked that he could explain the design choices below, and had the changes committed as one commit per file so each part can be reviewed separately.
- **Owner's decisions:**
  - Endpoints: list and add on `/api/staff/categories/`, change by code on `/api/staff/categories/{code}/`, settling the "team decision pending" note in `api.md`. The code identifies a category because the public API exposes no database IDs.
  - No delete at all, only deactivate and reactivate: listings refer to their category, so deleting one would break their history. Deactivating hides it from the posting and partner forms, and existing listings keep it. Deactivating asks for confirmation; reactivating does not.
  - The code cannot change after creation, because other modules and the seed data use it as a stable identifier.
  - The default value follows the business rules' listing value limit and is read from the `listing_posting` rule setting rather than hard-coded, so there is one place to change it. The pure rule receives the limit as an argument, as the team's `domain/` rule requires. The screen checks only formats and required fields; the server gives the limit message. On an edit, the value is checked only when it changes, so a later, lower limit does not block renaming or deactivating an older category.
  - The admin role is checked in the view and again in the service, so a later caller cannot skip it. Unknown fields are refused rather than ignored.
  - The existing `/staff/categories` page is extended rather than duplicated. The admin endpoints and calls are in new files (`staff_views.py`, `adminApi.ts`), so the public endpoint and `api.ts` (also changed by US-34) stay untouched.
  - No audit of category changes: when the AI proposed one, he asked what the story and the code actually require. US-35 does not require it, and the US-62 audit log covers household views and decisions only.
  - The test split with Ryan (T-05.35.1), later taken over, and the branch `user_story/US-35`.
- **How we verified it:** 34 new backend tests in `test_staff_api.py` (the main path through the API and the database, every field and its refusals, the value limit from the rule setting at and above the limit, duplicate and unchangeable codes, unknown fields, no delete (405), deactivation hidden from the public list and reactivation, every role refused, signed-out 401, French and English messages, the pure rule), 3 tests in `listings/tests/test_category_admin.py` (a category used by a listing is deactivated, not deleted, and keeps the listing's link; posting with a deactivated category is refused; reactivation makes it usable again) and 30 frontend tests in the new `categoryForm.test.ts` and the rewritten `CategoriesPage.test.tsx` (form rules, payloads, the page: list, add, edit, deactivate with confirmation, reactivate, server and network errors, French and English, admin-only route, axe check). Backend: 425 tests pass at 92.1% coverage (the categories module at 93%, its `domain/` at 93%); Ruff, mypy, import-linter (3 of 3 kept), `makemigrations --check` and the API type check pass. Frontend: all tests pass with 94% coverage on the categories feature; TypeScript, ESLint, Prettier and the build pass.
- **Problems found and corrections:**
  - Checking the generated API types showed `default_value_cents` was optional while the create service read it directly, so a request without it would have failed with a 500. The field is now required, with a test.
  - Re-running import-linter on its own found the new test importing the rule defaults (`rules.domain.schemas`), which the module contract forbids; a narrow, test-only exception was added, following the existing listings test exception.
  - `CategoryForm.tsx` and `categoryForm.ts` differed only in letter case, which Windows treats as the same file; the dialog was renamed `CategoryDialog.tsx`, following the team's `NewListing.tsx` / `newListingForm.ts` pattern.
  - The admin calls live in a new `adminApi.ts` so that `api.ts`, also changed by US-34 (#624), is untouched.
  - CodeRabbit's review of #649 found four issues, each checked against the code and fixed in its own commit with a regression test that fails without the fix:
    - The edit form sends the default value on every save, so the service checked it even when it had not changed; renaming an older category after the value limit was lowered was refused (and failed with 503 without the listing rules). This contradicted the decision above; the value is now checked only when it changes.
    - Two admins adding the same code at the same moment got a 500 from the database's unique rule; `create_category` now returns "This category code already exists" for that case only and lets other database errors through. (Found first in our final read-through and listed as a follow-up.)
    - Every Reactivate button showed as loading while one category was being reactivated; only that row's button does now. (Also listed as a follow-up.)
    - The category rules had no `BR-` IDs, which review rule 6 requires in tests; BR-CAT-001 to BR-CAT-003 were added to `docs/02-requirements/business-rules.md` for the reviewers to confirm, and the tests name them.
  - Two CodeRabbit checks were answered without changes: categories are shared reference data, so there is no per-category ownership beyond the admin role; and the lower bound `0` is "no negative value", not a setting (the listings rule uses the same `0`).
  - While checking the fixes, we found that the `frontend` Docker container keeps the code copied at build time, so frontend checks run with `docker compose exec frontend` used stale files. The frontend checks were re-run in a container with the working folder mounted: 359 tests pass at 93% coverage (categories feature 94%). Backend after the fixes: 727 tests pass at 93% coverage.
- **Remaining:**
  - Peer review and CI.

</details>

### US-62 Audit log

**Story** [#547](https://github.com/B-A-D-R-SL/iris/issues/547) (tasks [#548](https://github.com/B-A-D-R-SL/iris/issues/548), [#549](https://github.com/B-A-D-R-SL/iris/issues/549), [#550](https://github.com/B-A-D-R-SL/iris/issues/550)) · **Pull request** [#619](https://github.com/B-A-D-R-SL/iris/pull/619) (merged Nov 3) · **Directed by** @Reuven01, @VladShteren · **AI tool** ChatGPT (OpenAI) and OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) and OpenAI Codex produced the append-only `AuditEvent` model, the public `record()` service, PostgreSQL trigger migrations, the module README and unit and integration tests. Under Reuven's direction they then helped write and review the admin-only search API with filters and pagination, the bilingual search screen and its tests. The work reused the existing accounts code.

**How we verified it**

- 56 audit tests and all 185 backend tests passed in Docker with PostgreSQL, with 100% audit coverage and 89.30% total backend coverage.
- Ruff, mypy, all three module-boundary contracts, Django checks and migration consistency checks passed; trigger reversal and reapplication were tested on an isolated test database.
- The search integration tests ran against a temporary PostgreSQL 17 instance, and the frontend tests, type checking, lint, build and schema generation ran locally.

**Problems found and corrections**

- Target-type validation accepted a trailing newline; it was tightened, and a migration recorded the change.
- Local dependency caches meant the lint and typing checks had to target the source directories.
- Follow-up commits on [#619](https://github.com/B-A-D-R-SL/iris/pull/619) made audit events reject truncation (`1bb6528`) and handled invalid search responses (`9a46a0e`).

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/audit/tests/test_audit.py`
- `backend/modules/audit/{models.py,services.py,README.md,migrations/}`
- `backend/modules/audit/{api,queries.py,tests/test_search_api.py,README.md}`
- `backend/iris/urls.py`
- `frontend/src/areas/staff/pages/Audit*`
- `frontend/src/app/App.tsx`
- translations
- generated API types
- `docs/03-design/api.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-09.62.1 Audit tests (#548)**

- Level: 50% or more AI-generated
- Pull request: [#619](https://github.com/B-A-D-R-SL/iris/pull/619)

---

**From the AI_USAGE.md table: T-09.62.2 Audit model and service (#549)**

- Level: 50% or more AI-generated (migrations exempt)
- Pull request: [#619](https://github.com/B-A-D-R-SL/iris/pull/619)

---

**From the AI_USAGE.md table: T-09.62.3 Audit search (#550)**

- Level: 50% or more AI-generated
- Pull request: [#619](https://github.com/B-A-D-R-SL/iris/pull/619)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-09.62.3 Audit search API and screen (#550)**

- **AI assistance:** ChatGPT/Codex helped write and review code for the
  admin-only search API, filters, pagination and bilingual screen, including
  implementation and tests, under Reuven's direction.
- **Verification:** The search integration tests were run against a temporary
  PostgreSQL 17 instance. Frontend tests, type checking, lint, build and schema
  generation were run locally; teammate review remains outstanding.
- **Limits:** Search accepts household and staff UUIDs rather than names. The
  audit service and accounts work live on the parent story branch.

At least half of the AI-assisted features need an example here. For each one:

- **Feature or task:** issue number and title
- **What the AI produced:** files, commit or pull request
- **How we verified it:** the automated tests or the review comment that checked it
- **Problems found and corrections:** what was wrong or rejected, and what we changed

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-09.62.1–2 Audit tests and service (#548, #549)**

- **What the AI produced:** the append-only AuditEvent model, public `record()` service, PostgreSQL trigger migrations, concise module README, and unit/integration tests. Existing accounts code was reused; #550 is excluded.
- **How we verified it:** 56 audit tests and all 185 backend tests passed in Docker with PostgreSQL. Audit coverage was 100%; total backend coverage was 89.30%. Ruff, mypy, all three module-boundary contracts, Django checks, and migration consistency checks passed. The current database migrated successfully; trigger reversal and reapplication were tested only on the isolated test database.
- **Problems found and corrections:** tightened target-type validation to reject a trailing newline and recorded the change in a migration. Local dependency caches required source-directory targets for lint and typing checks. No databases or volumes were recreated.

</details>

## Setup and tooling

### SET-14 Module skeletons and the categories reference module

**Story** [#405](https://github.com/B-A-D-R-SL/iris/issues/405) (tasks [#377](https://github.com/B-A-D-R-SL/iris/issues/377)) · **Pull request** [#608](https://github.com/B-A-D-R-SL/iris/pull/608) (merged Oct 30) · **Directed by** @DaniK1001 · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) helped build the Categories reference module (model, migration, services, queries, pure domain rules, REST API, seed command, React page, translations, tests and reference guide) and helped scaffold the 15 Django modules, register their apps, document their interfaces and configure the import-linter checks. Dani reviewed the acceptance criteria and architecture requirements, ran the commands, found gaps in the boundary enforcement and validated the corrected configuration.

**How we verified it**

- The full regression run passed 91 backend tests at 86.86% coverage and 172 frontend tests at 94.32% statement coverage.
- Ruff, mypy, ESLint, TypeScript, migrations, the frontend build, API type generation and dependency security audits passed.
- A negative test confirmed that Categories cannot import Stores services, a positive test confirmed that Listings can import Categories services, and all three import-linter contracts passed.
- All 15 module READMEs were checked for ownership, public-function and audit-event sections.

**Problems found and corrections**

- The first import-linter configuration allowed unauthorized cross-module imports through any public services or queries; the architecture's approved dependency whitelist replaced the generic exceptions.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/categories/`
- `frontend/src/features/categories/`
- `backend/iris/urls.py`
- `frontend/src/app/App.tsx`
- translations
- API types
- and `docs/guides/reference-module.md`
- `backend/modules/` (15 module structures and READMEs)
- `backend/iris/settings/base.py`
- `backend/pyproject.toml`
- and architecture-related Rules changes

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-00.01.4 Categories reference module (#377)**

- Level: 50% or more AI-generated
- Pull request: Pending PR (`feature/SET-14`)

---

**From the AI_USAGE.md table: SET-14 Module skeletons and boundary checks (#405)**

- Level: 50% or more AI-generated
- Pull request: Pending PR (`feature/SET-14`)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-00.01.4 Categories reference module (#377) and SET-14 Module skeletons (#405)**

- **What the AI produced:** ChatGPT assisted with the Categories Django model, migration, services, queries, pure domain rules, REST API, seed command, React page, bilingual translations, tests, and reference documentation. It also assisted with scaffolding the 15 Django modules, registering their applications, documenting their interfaces, and configuring architectural dependency checks.
- **Developer involvement:** Reviewed GitHub acceptance criteria and Iris architecture requirements, executed the implementation and verification commands, identified gaps in the architectural enforcement, and validated the corrected configuration.
- **How we verified it:** The initial full regression run passed 91 backend tests with 86.86% coverage and 172 frontend tests with 94.32% statement coverage. Ruff, mypy, ESLint, TypeScript, migrations, frontend build, API type generation, and dependency security audits passed. All 15 module READMEs were checked for ownership, public-function, and audit-event sections.
- **Problems found and corrections:** The original Import Linter configuration allowed unauthorized cross-module imports through any public services or queries. Replaced the generic exceptions with the architecture's approved dependency whitelist. A negative test confirmed that Categories cannot import Stores services, a positive test confirmed that Listings can import Categories services, and the clean project passed all three Import Linter contracts.
- **Remaining verification:** Final regression checks after the documentation updates, GitHub Actions results, and teammate review are pending. The remaining modules are intentionally scaffolds; their business functionality belongs to separate backlog tasks.

</details>

### SET-16 Design system, translations and app shell

**Story** [#407](https://github.com/B-A-D-R-SL/iris/issues/407) · **Pull request** [#607](https://github.com/B-A-D-R-SL/iris/pull/607) (merged Oct 29) · **Directed by** @Anthony4044 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) built the Mantine theme from the Figma Components page of Anthony's SET-11 wireframes, the area layouts with role-based navigation and route guards, six shared form fields with bilingual validation, loading, empty and error states, the welcome page, the web app manifest, tests and the design-system guide. Anthony chose the grayscale look, a hand-written `/api/me/` type until US-01 merged, and the added libraries.

**How we verified it**

- 158 Vitest tests passed at 94.3% coverage, including axe accessibility checks on forms and pages and tests of every role's menu and redirects.
- TypeScript, ESLint, Prettier, the production build, `pnpm test:api` and `pnpm gen:api --check` passed.
- Screenshots of each area with phone emulation at 360 px and at 1024 px showed no sideways scrolling.
- Anthony read all the generated code to check its structure, naming and fit with the `app/`, `areas/`, `features/` and `shared/` architecture.

**Problems found and corrections**

- Anthony found the date rule accepted impossible dates such as `2026-02-31`; a round-trip check fixed it, with regression tests for 2026-02-31, 2026-02-29, 2026-04-31 and 2028-02-29.
- Inputs and buttons first used Mantine's 36 px `sm` size instead of the Figma 44 px inputs and 48 px buttons; `md` became the tuned default, with a theme test.
- The fields first required `value`, so `{...form.getInputProps("…")}` did not compile; `value` became optional with an empty default.
- `MoneyField` returned `null` while an amount was being typed; it now reads the parsed number from `onValueChange`.
- The 360 px screenshots showed the staff header hiding the language switch and a side-nav label overflowing; both layouts were fixed and checked again.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/app/` (theme
- providers
- routes
- layouts
- navigation
- guards
- error boundary)
- `frontend/src/areas/public/WelcomePage.tsx`
- `frontend/src/features/accounts/currentUser.ts`
- `frontend/src/shared/{forms,ui}/`
- `frontend/src/shared/i18n/{fr,en}.json`
- `frontend/src/test/`
- `frontend/public/{manifest.webmanifest,favicon.svg,icons/}`
- `frontend/index.html`
- `frontend/package.json`
- `docs/guides/design-system.md`; built from the Figma Components page (SET-11)

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-16 Design system, translations and app shell (#407)**

- Level: 50% or more AI-generated (lock file and generated icons exempt)
- Pull request: Not yet opened (`SET-16-design-system-translations-and-app-shell` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): SET-16 Design system, translations and app shell (#407)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: the Mantine theme built from the Figma Components page of the owner's SET-11 wireframes, layouts for the public, household, store and staff areas with role-based navigation and route guards, the six shared form fields (`TextField`, `DateField`, `PostalCodeField`, `PhoneField`, `MoneyField`, `FileUpload`) with French and English validation messages, loading, empty and error states, the welcome page, the web app manifest and icons, tests and `docs/guides/design-system.md`.
- **Owner's decisions:** keep the grayscale look of the wireframes; read the signed-in user from US-01's `GET /api/me/` with a hand-written type until US-01 merges, rather than building on the unmerged US-01 branch; add `@tabler/icons-react`, `@mantine/dates` and `dayjs`, `@mantine/form`, `@fontsource/inter` and an accessibility checker; deliver all of SET-16 in one change, left uncommitted for review.
- **How we verified it:** Anthony read through all of the generated code to check its structure, naming and fit with the architecture (`app/`, `areas/`, `features/`, `shared/`) and that he can explain it. 158 Vitest tests pass (94.3% coverage), including axe accessibility checks on forms and pages and tests of every role's menu and redirects; TypeScript, ESLint, Prettier, the production build, `pnpm test:api` and `pnpm gen:api --check` pass. Each area was screenshotted with phone emulation at 360 px and at 1024 px: no page scrolls sideways.
- **Problems found and corrections:**
  - Found by Anthony during his review: the date rule accepted impossible dates such as `2026-02-31`, because JavaScript's `Date.parse` rolls them into the next month. Confirmed with a test, fixed by checking that the year, month and day survive a round trip, and covered by regression tests (`2026-02-31`, `2026-02-29` and `2026-04-31` refused; `2028-02-29` accepted).
  - Inputs and buttons first rendered at Mantine's default `sm` size (36 px, 14 px text) instead of the Figma 44 px inputs and 48 px buttons with 16 px text; `md` became the default size, tuned to the Figma values, and a theme test now checks them.
  - The fields first required `value`, so the standard `{...form.getInputProps("…")}` pattern did not compile; `value` is now optional with an empty default.
  - `MoneyField` returned `null` while an amount was being typed; it now reads the parsed number from `onValueChange`.
  - The 360 px screenshots showed the staff header cutting off the language switch and a long side-nav label overflowing its row; both layouts were fixed and checked again.
  - `vitest-axe` (last released in 2022) was replaced by `axe-core`, which it only wraps.
  - The placeholder colour is darker than in the wireframes (`#6c757d` instead of `#868e96`) to meet the 4.5:1 contrast of NFR-03.

</details>

### SET-18 Seed data generator

**Story** [#409](https://github.com/B-A-D-R-SL/iris/issues/409) · **Pull request** [#617](https://github.com/B-A-D-R-SL/iris/pull/617) (merged Nov 1) · **Directed by** @Lemonada10 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) drafted the `seed` command, the fixed fictional dataset plan (seed 18), the household and reservation tables taken from the published schema, the tests and `docs/04-data/seed-data.md`. Firas drafted a plan, told the AI to implement it, reviewed the code and ran the tests.

**How we verified it**

- `test_seed_plan` checked the agreed counts, status spread, stock limits and fictional contact details.
- `test_seed` ran `manage.py seed` on an empty database, checked the user, store, household, listing and reservation counts, then reran it and checked that edited rows were kept.
- Dani's approving review checked the implementation and tests, including repeated runs without duplicates or overwrites ([review](https://github.com/B-A-D-R-SL/iris/pull/617#pullrequestreview-5729524105)).

**Problems found and corrections**

- CodeRabbit found the seed matched rows by editable fields, so an edited store, household or listing was duplicated on the next run ([comment](https://github.com/B-A-D-R-SL/iris/pull/617#discussion_r4432534724)); `4accb3d` gave each a fixed ID.
- CodeRabbit flagged a committed seed password that gave a staging superuser a known password ([comment](https://github.com/B-A-D-R-SL/iris/pull/617#discussion_r4432534729)); seed accounts stopped being superusers, and staging requires `SEED_PASSWORD`.
- A second CodeRabbit pass found that editing a reservation's pickup code caused a duplicate reservation; `9f5d029` fixed it and corrected the approval-term wording in the seed note.
- Household and reservation models did not exist yet, so the tables follow `docs/03-design/database-schema.md`, and the registration and pickup workflows stay with their own stories.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/seedset.py`
- `backend/iris/management/commands/seed.py`
- `backend/modules/households/models.py`
- `backend/modules/reservations/models.py`
- their migrations
- `backend/tests/test_seed.py`
- `backend/tests/test_seed_plan.py`
- `docs/04-data/seed-data.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-18 Seed data generator (#409)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`SET-18-data-generator` branch)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-18 Seed data generator (#409)**

- **What the AI produced:** the `seed` command, the fixed fictional plan (seed 18), household and reservation tables taken from the published schema, and `docs/04-data/seed-data.md`.
- **How we verified it:** `test_seed_plan` checks the agreed counts, status spread, stock limits, and fictional contact details. `test_seed` runs `manage.py seed` on an empty database, checks 1 admin, 2 intake workers, B.A.D.R. plus 4 partner stores, 50 households, 30 listings, and 40 reservations, then runs it again and checks that edited rows are kept.
- **Problems found and corrections:** household and reservation models did not exist yet, so the seed could not insert those rows. The tables follow `docs/03-design/database-schema.md`. Registration and pickup workflows are still owned by their own stories.

</details>

### SET-19 AI reading spike: notice of assessment

**Story** [#410](https://github.com/B-A-D-R-SL/iris/issues/410) · **Pull request** [#612](https://github.com/B-A-D-R-SL/iris/pull/612) (merged Nov 1) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) wrote the benchmark harness in `tools/notice_reading_spike/` (reader interface, scorer, run loop, Azure and Gemini readers, layout parser, tests), the runbook, draft ADR 0005 and the three Notice Reading wiki pages. Massimo ran the live measurements, copied the provider pages and screenshots that the Law 25 evidence quotes, and chose the model settings.

**How we verified it**

- 173 offline pytest tests ran both service readers through fake clients, checking request contents, error wrapping, timeouts, cost, result deletion and strict validation of model output.
- `test_score.py` checked the scoring rules: exact cents, name and street normalization, confident-and-wrong counts, and the held-out and dev columns.
- Ruff lint with a complexity limit of 15 and the format check passed, and a truth-reader run over all 50 mock notices checked the run loop and file handling.
- Claude Code reviewed each commit against its task's requirements and then the whole branch; Massimo ran two full live runs per reader on the 50 mock notices.

**Problems found and corrections**

- The Law 25 evidence marked two Azure rows "Meets" without confirmation and cited s. 18.3 duties to the wrong subparagraph; statuses now follow the quoted sources only (`fe1226c`).
- The Gemini reader imported `httpx` and `google-auth` without declaring them and used a real mock notice's amount as the prompt example; both were corrected (`c5a5acf`).
- On real Azure output the AI-written layout parser missed fields: watermark text in the income cell, a misread postal-code character and a late notice number; fixes were tested (`a7620ca`).
- The AI set temperature 0 against Google's Gemini 3.x guidance; the reader now sends no sampling parameters (`00cccd7`).
- Look-alike character correction was rejected because it would have produced a wrong postal code on notice 033, as was the AI's idea of testing on a member's real notice.

<details>
<summary>Files with substantial AI help</summary>

- `tools/notice_reading_spike/{run.py,reader.py,fields.py,score.py,records.py,truth_reader.py,azure_layout_reader.py,layout_parser.py,vlm_reader.py,tests/,pyproject.toml,uv.lock,.python-version,.env.example,README.md}`
- `docs/adr/0005-notice-reading.md`
- the `document_reader` row in `docs/04-architecture/architecture.md`
- and the wiki pages Notice Reading
- Notice Reading – Results and Notice Reading – Law 25 Evidence

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-19 AI reading spike (#410)**

- Level: 50% or more AI-generated
- Pull request: [#612](https://github.com/B-A-D-R-SL/iris/pull/612)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): SET-19 AI reading spike (#410)**

- **Feature or task:** SET-19 (#410), compare Azure AI Document Intelligence and Gemini on Vertex AI (Montréal) for reading notices of assessment.
- **What the AI produced:** with Claude Code, the benchmark harness in `tools/notice_reading_spike/` (reader interface, scorer, run loop, both service readers, the layout parser, tests), the runbook, the draft ADR 0005, and the wiki pages Notice Reading, Notice Reading – Results and Notice Reading – Law 25 Evidence. The work is in the `feature/SET-19` commits from `a2d8b4b` onwards; the commits that fixed problems are named below.
- **How we verified it:** 173 offline pytest tests in `tools/notice_reading_spike/tests/`: the two service readers run through fake clients (request contents, error wrapping, timeouts, cost, deletion of the analyze result, strict validation of model output), and `test_score.py` checks the scoring rules (exact cents, name and street normalization, confident-and-wrong counts, held-out and dev columns). Ruff lint (complexity limit 15) and format checks pass. A run of the truth reader over all 50 mock notices checks the run loop and file handling; the truth reader returns the truth, so 100% is expected there and says nothing about the scoring rules. Each commit got an AI review (Claude Code) against its task's requirements before the next task started, and a final AI review covered the whole branch. The owner ran the live measurements (two full runs per reader on the 50 mock notices, then the real-notice conditions), copied the provider pages and screenshots that the Law 25 evidence quotes, and chose the model settings. A teammate's pull-request review is still to come.
- **Problems found and corrections:**
  - Law 25 evidence (`fe1226c`): two Azure rows were marked "Meets" while the document's own "still unknown" table said they could not be confirmed, one row relied on a sentence with no source, a legal reading was not marked for legal review, and the s. 18.3 breach-notice and verification duties were cited to the wrong subparagraph. All corrected; statuses now follow the quoted sources only.
  - Gemini reader (`c5a5acf`): `httpx` and `google-auth` were imported directly but not declared as dependencies; an error message said "Law 25 allows no other region", which is wrong (the Canadian-region rule is the team's own requirement); the prompt's example amount was a real mock notice's value, which could bias that file's measurement. All corrected.
  - Document Intelligence reader (`93fa674`): the SDK's behaviour was checked in the installed package instead of assumed, which showed that `poller.result(timeout=...)` returns None on timeout instead of raising; the reader now treats that as a timeout.
  - Final branch review (`a305a42`, `517dcb9` and the evidence fix): the unit was scored unfairly against Gemini ("app. 106" against "106"), the summary columns did not match the pass criteria, runs recorded no settings or freeze rule, one unexpected error could end a paid run, and some document claims were unsourced or overstated. All corrected; the unit rule now lives in one shared function.
  - Live dev runs (`a7620ca`): the AI-written layout parser missed fields on real Azure output: watermark text inside the income cell, one misread postal-code character that lost the whole envelope block, and a notice number after the first date label. Fixed and tested on the recorded responses. Look-alike character correction was rejected, because on notice 033 it would have produced a wrong postal code.
  - Model settings (`00cccd7`): the AI had set temperature 0, which Google's Gemini 3.x guidance says not to set; the reader now sends no sampling parameters.
  - Law 25 evidence: the AI first wrote that Gemini would keep notices in Québec. Google's data residency page commits the Montréal endpoint's processing only to Canada, so the evidence and the ADR were corrected.
  - Rejected: the AI's first idea of testing on a team member's own real notice, because the team's rules allow generated data only.

</details>
