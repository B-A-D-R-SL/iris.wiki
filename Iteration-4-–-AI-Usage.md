**Release 1** · November 4 to 17, 2026 · [Iteration 4 milestone](https://github.com/B-A-D-R-SL/iris/milestone/34)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected. The files list and the original,
longer record are collapsed under each entry.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-04 Accept an invitation and set a password](#us-04-accept-an-invitation-and-set-a-password) | @leonlolleonlol | ChatGPT (OpenAI) | 50% or more | [#657](https://github.com/B-A-D-R-SL/iris/pull/657) |
| [US-13 Admin reviews partner applications](#us-13-admin-reviews-partner-applications) | @Reuven01 | ChatGPT (OpenAI) | 50% or more | [#665](https://github.com/B-A-D-R-SL/iris/pull/665) |
| [US-14 Admin edits or deactivates a store](#us-14-admin-edits-or-deactivates-a-store) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#710](https://github.com/B-A-D-R-SL/iris/pull/710) |
| [US-18 Walk-in registration: notices and approval](#us-18-walk-in-registration-notices-and-approval) | @MassPaol, @ammarranko, @VladShteren | Claude Code (Anthropic) | 50% or more (mixed) | [#661](https://github.com/B-A-D-R-SL/iris/pull/661), [#675](https://github.com/B-A-D-R-SL/iris/pull/675), [#698](https://github.com/B-A-D-R-SL/iris/pull/698) |
| [US-25 Catch duplicate households](#us-25-catch-duplicate-households) | @VladShteren | ChatGPT (OpenAI) | 50% or more | [#660](https://github.com/B-A-D-R-SL/iris/pull/660) |
| [US-32 Suspend or reactivate a file](#us-32-suspend-or-reactivate-a-file) | @VladShteren | OpenAI Codex | 50% or more | [#669](https://github.com/B-A-D-R-SL/iris/pull/669) |
| [US-36 Browse listings](#us-36-browse-listings) | @Anthony4044 | Claude Code (Anthropic) | 50% or more | [#685](https://github.com/B-A-D-R-SL/iris/pull/685) |
| [US-41 Reserve a unit](#us-41-reserve-a-unit) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#691](https://github.com/B-A-D-R-SL/iris/pull/691) |
| [US-44 Confirm pickup by scan or code](#us-44-confirm-pickup-by-scan-or-code) | @Lemonada10 | Claude Code (Anthropic), with OpenAI Codex for the [#522](https://github.com/B-A-D-R-SL/iris/issues/522) review follow-up | 50% or more | [#684](https://github.com/B-A-D-R-SL/iris/pull/684), [#686](https://github.com/B-A-D-R-SL/iris/pull/686) |
| [US-57 Email system and core emails](#us-57-email-system-and-core-emails) | @leonlolleonlol | OpenAI Codex | 50% or more | [#697](https://github.com/B-A-D-R-SL/iris/pull/697) |
| [US-63 Find a household](#us-63-find-a-household) | @markantoun0 | ChatGPT (OpenAI) | 50% or more | [#662](https://github.com/B-A-D-R-SL/iris/pull/662) |
| [SET-17 Azure staging environment and deploy workflow](#set-17-azure-staging-environment-and-deploy-workflow) | @DaniK1001 | OpenAI Codex | 50% or more | [#700](https://github.com/B-A-D-R-SL/iris/pull/700) |
| [SET-31 Project wiki: professional and context pages](#set-31-project-wiki-professional-and-context-pages) | @Reuven01 | ChatGPT (OpenAI), OpenAI Codex | 50% or more | [#620](https://github.com/B-A-D-R-SL/iris/pull/620) (closed without merging; the pages were published in the wiki on November 17, 2026) |
| [SET-33 Colour prototypes for every Release 1 screen](#set-33-colour-prototypes-for-every-release-1-screen) | @Lemonada10 | Claude Code (Anthropic) | 50% or more | [#668](https://github.com/B-A-D-R-SL/iris/pull/668) |
| [SET-34 Apply the colour palette in the app](#set-34-apply-the-colour-palette-in-the-app) | @Reuven01 | OpenAI Codex | 50% or more | [#671](https://github.com/B-A-D-R-SL/iris/pull/671) |
| [SET-35 create-pr skill for opening pull requests](#set-35-create-pr-skill-for-opening-pull-requests) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#693](https://github.com/B-A-D-R-SL/iris/pull/693) |
| [SET-36 Move the AI usage record to the wiki](#set-36-move-the-ai-usage-record-to-the-wiki) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#719](https://github.com/B-A-D-R-SL/iris/pull/719) (merged Nov 15) |
| [FIX-01 Listing posting refactor and failure logging](#fix-01-listing-posting-refactor-and-failure-logging) | @markantoun0 | OpenAI Codex | 50% or more | [#699](https://github.com/B-A-D-R-SL/iris/pull/699) |
| [FIX-02 Private listing-photo processing and storage](#fix-02-private-listing-photo-processing-and-storage) | @markantoun0 | OpenAI Codex | 50% or more | [#678](https://github.com/B-A-D-R-SL/iris/pull/678) |
| [FIX-03 Eligibility decision refactor and logging](#fix-03-eligibility-decision-refactor-and-logging) | @DaniK1001 | OpenAI Codex | 50% or more | [#687](https://github.com/B-A-D-R-SL/iris/pull/687) |
| [FIX-04 Production settings and entry points](#fix-04-production-settings-and-entry-points) | @leonlolleonlol | OpenAI Codex | 50% or more | [#683](https://github.com/B-A-D-R-SL/iris/pull/683) |
| [FIX-05 Request and email failure diagnostics](#fix-05-request-and-email-failure-diagnostics) | @DaniK1001 | OpenAI Codex | 50% or more | [#688](https://github.com/B-A-D-R-SL/iris/pull/688) |
| [FIX-06 Remove TODO-only scaffolding and unused code](#fix-06-remove-todo-only-scaffolding-and-unused-code) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#712](https://github.com/B-A-D-R-SL/iris/pull/712) (merged Nov 15) |
| [FIX-07 Deny-by-default endpoint access test](#fix-07-deny-by-default-endpoint-access-test) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#673](https://github.com/B-A-D-R-SL/iris/pull/673) |
| [FIX-08 Household access and eligibility audit](#fix-08-household-access-and-eligibility-audit) | @DaniK1001 | OpenAI Codex | 50% or more | [#701](https://github.com/B-A-D-R-SL/iris/pull/701) |
| [FIX-09 Rule publishing audit and refactoring](#fix-09-rule-publishing-audit-and-refactoring) | @Reuven01 | Claude Code (Anthropic) | 50% or more | [#658](https://github.com/B-A-D-R-SL/iris/pull/658) |
| [FIX-10 Translation files by area](#fix-10-translation-files-by-area) | @VladShteren | Claude Code (Anthropic) | 50% or more | [#679](https://github.com/B-A-D-R-SL/iris/pull/679) |
| [FIX-11 Shared role groups and authentication events](#fix-11-shared-role-groups-and-authentication-events) | @VladShteren | Claude Code (Anthropic) | 50% or more | [#681](https://github.com/B-A-D-R-SL/iris/pull/681) |
| [FIX-12 Split the listing posting screen and log posting failures](#fix-12-split-the-listing-posting-screen-and-log-posting-failures) | @Anthony4044 | Claude Code (Anthropic) | 50% or more | [#689](https://github.com/B-A-D-R-SL/iris/pull/689) |
| [FIX-13 App shell: routes per area, layer rule, no placeholder routes](#fix-13-app-shell-routes-per-area-layer-rule-no-placeholder-routes) | @Anthony4044 | Claude Code (Anthropic) | 50% or more | [#695](https://github.com/B-A-D-R-SL/iris/pull/695) |
| [FIX-14 Shared phone and postal-code rules](#fix-14-shared-phone-and-postal-code-rules) | @leonlolleonlol | OpenAI Codex | 50% or more | [#702](https://github.com/B-A-D-R-SL/iris/pull/702) |
| [FIX-15 Seed command boundary and household expiry](#fix-15-seed-command-boundary-and-household-expiry) | @Lemonada10 | Claude Code (Anthropic) | 50% or more | [#663](https://github.com/B-A-D-R-SL/iris/pull/663) |
| [FIX-16 One best-before rule for listings](#fix-16-one-best-before-rule-for-listings) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#696](https://github.com/B-A-D-R-SL/iris/pull/696) |
| [FIX-17 CI security gates: secret scanning and ZAP baseline](#fix-17-ci-security-gates-secret-scanning-and-zap-baseline) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#676](https://github.com/B-A-D-R-SL/iris/pull/676) |
| [FIX-19 Performance and naming pages; naming and complexity in Ruff](#fix-19-performance-and-naming-pages-naming-and-complexity-in-ruff) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#720](https://github.com/B-A-D-R-SL/iris/pull/720) (merged Nov 15) |
| [FIX-21 Split the mock notice page-drawing functions](#fix-21-split-the-mock-notice-page-drawing-functions) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#667](https://github.com/B-A-D-R-SL/iris/pull/667) |
| [FIX-23 Frontend development dependency security](#fix-23-frontend-development-dependency-security) | @VladShteren | Claude Code (Anthropic) | 50% or more | [#680](https://github.com/B-A-D-R-SL/iris/pull/680) |
| [FIX-24 Dockerfile hardening](#fix-24-dockerfile-hardening) | @leonlolleonlol | OpenAI Codex | 50% or more | [#711](https://github.com/B-A-D-R-SL/iris/pull/711) |
| [FIX-25 Dependabot and dependency audits for every project](#fix-25-dependabot-and-dependency-audits-for-every-project) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#724](https://github.com/B-A-D-R-SL/iris/pull/724) (merged Nov 15) |
| [FIX-29 Audit the walk-in notice and decision summary screens](#fix-29-audit-the-walk-in-notice-and-decision-summary-screens) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#715](https://github.com/B-A-D-R-SL/iris/pull/715) |
| [FIX-30 Require consent before recording a walk-in notice](#fix-30-require-consent-before-recording-a-walk-in-notice) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#716](https://github.com/B-A-D-R-SL/iris/pull/716) |
| [FIX-31 Clear the last SonarCloud issues and Dependabot alerts](#fix-31-clear-the-last-sonarcloud-issues-and-dependabot-alerts) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#721](https://github.com/B-A-D-R-SL/iris/pull/721) (merged Nov 15) |
| [FIX-32 Bring the repository documents in line with the code for Release 1](#fix-32-bring-the-repository-documents-in-line-with-the-code-for-release-1) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#742](https://github.com/B-A-D-R-SL/iris/pull/742) (merged Nov 17) |
| [FIX-33 List the AI tools in AI_USAGE.md](#fix-33-list-the-ai-tools-in-ai_usagemd) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#741](https://github.com/B-A-D-R-SL/iris/pull/741) (merged Nov 17) |
| [FIX-34 Describe the admin merge bypass and the AI_USAGE.md tools list in the contributor docs](#fix-34-describe-the-admin-merge-bypass-and-the-ai_usagemd-tools-list-in-the-contributor-docs) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#744](https://github.com/B-A-D-R-SL/iris/pull/744) (merged Nov 17) |

## User stories

### US-04 Accept an invitation and set a password

**Story** [#428](https://github.com/B-A-D-R-SL/iris/issues/428) (tasks [#429](https://github.com/B-A-D-R-SL/iris/issues/429), [#430](https://github.com/B-A-D-R-SL/iris/issues/430), [#431](https://github.com/B-A-D-R-SL/iris/issues/431)) · **Pull request** [#657](https://github.com/B-A-D-R-SL/iris/pull/657) (merged Nov 7) · **Directed by** @leonlolleonlol · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) wrote, under Leon's approved plan, the tests first ([#429](https://github.com/B-A-D-R-SL/iris/issues/429)), then the `Invitation` model, migration, secure tokens, atomic acceptance API and RuleSet lifetime ([#430](https://github.com/B-A-D-R-SL/iris/issues/430)), and the public `/invitation/:token` password page with its API helper and translations ([#431](https://github.com/B-A-D-R-SL/iris/issues/431)). Leon decided that invitations create new accounts only, that only a SHA-256 hash of each token is stored, that links expire after `invitations.expires_after_days` (seven days), and that acceptance does not sign anyone in.

**How we verified it**

- At the tests-first commit, all 74 backend and 11 frontend invitation cases failed because the model, endpoint and page did not exist yet.
- The full backend suite passed 816 tests at 92.96% coverage, including 88 invitation cases for malformed configuration, database constraints, rollback and competing invitations.
- All 395 frontend tests passed with 100% coverage of the added lines, and Chromium checks passed in French and English at 360 px and 1024 px.
- Final targeted runs passed 129 backend invitation cases, including 37 error-mapping and privacy cases, and 47 frontend cases; Ruff, mypy, ESLint, TypeScript and the build passed.

**Problems found and corrections**

- Focused tests showed password fields lacked `aria-invalid` for backend field errors, and one test used an ambiguous status query; both were corrected.
- Focus followed the error object, so editing or switching language could move the visitor's focus; Leon had it tied to a counter that advances only on failed submissions.
- Arbitrary exception text could reach users; approved translations now replace it, unknown codes get generic feedback, and unexpected page failures log only a fixed event.
- The four new logging tests first used a faulty per-phase log-capture fixture; it was corrected and the tests were rerun with `iris.settings.test`.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/public/pages/AcceptInvitation{,.test}.tsx`
- `frontend/src/features/accounts/invitations{,.test}.ts`
- `frontend/src/app/App.tsx`
- `frontend/src/shared/i18n/{fr,en}.json`
- `frontend/src/shared/logger.ts`
- `.coderabbit.yaml`
- `backend/modules/accounts/README.md`
- `docs/03-design/api.md`
- `backend/modules/accounts/{models.py,services.py,api/,locale/fr/LC_MESSAGES/,README.md,migrations/0005_invitation.py}`
- `backend/modules/accounts/tests/{conftest,test_invitations,test_invitation_logging,test_invitation_errors}.py`
- `backend/modules/rules/{domain/schemas.py,tests/test_invitation_rules.py}`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/{api,database-schema,domain-model}.md`
- `docs/04-architecture/architecture.md`
- `frontend/src/shared/api/generated.d.ts`
- `backend/modules/accounts/tests/{factories,conftest,test_invitations,test_api}.py`
- `backend/modules/rules/tests/test_invitation_rules.py`
- `frontend/src/areas/public/pages/AcceptInvitation.test.tsx`
- test-only import exceptions in `backend/pyproject.toml`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-01.04.3 Invitation password page (#431)**

- Level: 50% or more AI-generated
- Pull request: [#657](https://github.com/B-A-D-R-SL/iris/pull/657)

---

**From the AI_USAGE.md table: T-01.04.2 Invitation model, services and acceptance API (#430)**

- Level: 50% or more AI-generated for source changes; Django migration, compiled catalog and generated API declarations exempt
- Pull request: [#657](https://github.com/B-A-D-R-SL/iris/pull/657)

---

**From the AI_USAGE.md table: T-01.04.1 Invitation acceptance tests (#429)**

- Level: 50% or more AI-generated
- Pull request: [#657](https://github.com/B-A-D-R-SL/iris/pull/657); implementation supplied by #430 and #431

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.04.3 Invitation password page (#431)**

- **What the AI produced:** under Leon's approved plan, the public
  `/invitation/:token` password-and-confirmation page, generated-type API
  helper, French/English messages, additional page/helper tests and updated
  API/module documentation. Confirmation stays in the browser; the backend
  remains responsible for token validation and the full password policy.
- **Owner's decisions:** successful anonymous acceptance opens `/sign-in`.
  An existing session is preserved, with completion guidance to use the
  existing sign-out control before signing into the new account. Issuing
  screens, email delivery and approval workflows remain in their own stories.
- **Initial implementation verification:** all **395 frontend tests across 28 files** passed,
  including 15 page cases and 21 API-helper cases. Added executable frontend
  lines have **100% coverage** (87/87); overall frontend line coverage is
  **94.37%**. The full run used two workers and a 15-second per-test timeout
  after existing listing cases exceeded the default five seconds; no tests
  were skipped or assertions changed to accommodate this. Frontend type
  checking, ESLint, Prettier and the production build passed.
  Disposable Chromium checks passed in French and English at
  360px and 1024px, including expiry/retry, CSRF bootstrap, live translation,
  navigation to sign-in and signed-in completion. Browser API responses were
  mocked; these checks did not write database data or replace #430's backend
  API-to-database tests.
- **Problems found and corrections:** focused tests exposed missing explicit
  `aria-invalid` on password controls for backend field errors and an ambiguous
  test status query. Both were corrected. Backend field text is hidden after
  a language switch until the visitor submits again; entered passwords remain.
- **PR #657 focus correction:** under Leon's direction, replaced error-object
  focus dependencies with a counter that advances only on failed submissions.
  Editing, blur validation and language changes keep the visitor's focus;
  repeated local or API failures still focus the summary. The temporary
  reproduction failed before the fix and passed afterward. All **38 invitation
  tests** passed (17 page cases and 21 API-helper cases), including two new
  focus regressions and a language-switch focus assertion. ESLint, Prettier,
  TypeScript and the production build passed for this correction.
- **PR #657 pre-merge corrections:** under Leon's approved scope, renamed the
  role/API tests to `test_api.py` and updated the import-boundary exception;
  added event-only backend logs after commit and frontend failure events;
  documented size exceptions for the shared references and test-registration
  callbacks. `.coderabbit.yaml` excepts only the file length of the two complete
  locale catalogs, without changing function or complexity limits. The accounts
  README documents the new commit-time events. Intentional translated password
  validation feedback remains available to users.
- **Review-fix verification:** 132 existing accounts/invitation-rule cases and
  all four new logging tests passed. The new tests inspect raw event records,
  verify deferred emission and rollback suppression, and reject recipient or
  secret data in logs. All 45 focused frontend tests passed with one worker and
  a 15-second test timeout, including real logger-output privacy assertions,
  the invitation page and translation parity. Ruff, mypy, module boundaries,
  ESLint, Prettier, TypeScript, production build, YAML parsing and individual
  function/test size checks passed. The four new logging cases were rerun with
  `iris.settings.test` after correcting their per-phase log-capture fixture.

- **PR #657 remaining error/size checks:** restored the ledger's adjacent size
  justification and extracted persisted-account assertions while retaining the
  API-to-database-to-sign-in path. Django password codes and safe parameters now
  survive service wrapping; approved invitation/password translations replace
  arbitrary exception text. Unknown codes and field names receive generic
  feedback. The French catalog was compiled from the updated `.po`. Unexpected
  page failures log only a fixed event, and handled API errors are not logged
  twice. The accounts README documents this behavior.
- **Final targeted verification:** all 129 invitation API, service, logging,
  error-mapping and RuleSet cases passed with `iris.settings.test`, including
  37 new mapping/privacy cases. All 47 focused frontend cases passed (19 page,
  21 helper, one logger and six translation cases), including two new page-error
  regressions. Ruff, mypy, module boundaries, ESLint, Prettier, TypeScript,
  production build and translation-catalog checks passed. Individual changed
  functions/tests satisfy 50 lines; the main integration test and its account
  helper have assertion-inclusive complexity scores of nine and eight.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.04.2 Invitation model, services and acceptance API (#430)**

- **What the AI produced:** under Leon's approved plan, the Invitation model
  and incremental migration, secure token creation, atomic acceptance, the
  public API and translated errors, the invitation RuleSet schema/default,
  regenerated API types and documentation aligned with new accounts only.
- **Owner's decisions:** an existing active or inactive account is never
  overwritten. Tokens encode 32 random bytes and only their SHA-256 hash is
  stored. The saved expiry comes from `invitations.expires_after_days`, whose
  initial value is seven days. Acceptance does not sign in or switch sessions.
  Issuing screens, email delivery and other stories' approval workflows remain
  separate; the public password page is #431.
- **Verification:** all 88 invitation backend cases passed, including the
  #429 tests and additional malformed-configuration, database-constraint,
  rollback and competing-invitation cases. Ruff, mypy, module-boundary checks,
  Django system/migration checks, OpenAPI validation, API declaration drift
  checking and the frontend TypeScript/production build passed.
  The full backend suite passed **816 tests** with **92.96% overall coverage**.
  Added executable lines in changed production files have **97.42% coverage**
  (151/155); the modified RuleSet domain module has **100% coverage**.
  The local invitation migration applied cleanly. The idempotent rule seed
  added invitation version 1 and a previously missing `listing_posting`
  version 1 without rewriting existing versions.
- **Problems found and corrections:** the local backend image does not contain
  GNU `msgfmt`; the existing host Babel compiler produced the tracked French
  catalog without introducing a runtime dependency. Email uniqueness races
  are translated only for the known email constraints, and the tests verify
  that unrelated database failures roll back and propagate.

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): T-01.04.1 Invitation acceptance tests (#429)**

- **What the AI produced:** under Leon's approved plan, executable service,
  API-to-database, RuleSet and public-page tests, generated invitation inputs,
  deterministic clock fixtures and narrowly scoped test import exceptions.
- **Owner's decisions:** invitations create new accounts only; existing active
  and inactive accounts must never be overwritten. The initial invitation
  lifetime is seven days, configured as `invitations.expires_after_days` in
  RuleSet. Invitation issuing screens, email delivery, partner approval and
  household approval remain with their respective stories.
- **Verification at the tests-first commit:** all 74 backend cases collected
  without importing absent invitation symbols at module load. They failed
  because the Invitation model, acceptance endpoint and invitation RuleSet did
  not exist yet; all 11 frontend cases failed because the route/page did not
  exist. The existing 75 accounts/rules backend tests and 29 sign-in and
  translation frontend tests pass. Mypy, frontend type checking, Ruff, ESLint,
  formatting and module-boundary checks pass for the test changes.
- **Follow-up verification:** #430 supplied the backend implementation and
  passed 88 invitation cases. #431 supplied the public page and passed its
  original 11 cases plus four added page cases and 21 API-helper cases.
  No test is skipped or replaced with a fake implementation. Story PR checks
  and teammate review remain required before closing the task.

</details>

### US-13 Admin reviews partner applications

**Story** [#447](https://github.com/B-A-D-R-SL/iris/issues/447) (tasks [#448](https://github.com/B-A-D-R-SL/iris/issues/448), [#449](https://github.com/B-A-D-R-SL/iris/issues/449), [#450](https://github.com/B-A-D-R-SL/iris/issues/450), [#451](https://github.com/B-A-D-R-SL/iris/issues/451)) · **Pull request** [#665](https://github.com/B-A-D-R-SL/iris/pull/665) (merged Nov 12) · **Directed by** @Reuven01 · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI), under Reuven's direction, built the staff partner-applications API and review screen, the approval and rejection services (locked decisions, store and invitation creation, audit records, emails after commit), an operator command that reissues invitation links, translations, tests and documentation. Reuven kept the existing rejection validation order and later had the API return a server-owned `can_decide` flag, so the screen no longer decides button visibility from the status.

**How we verified it**

- On 2026-11-11, all 942 backend tests passed on PostgreSQL 17 and all 413 frontend tests passed, including 14 partner-review screen cases.
- An API test with no invitation RuleSet checks for a 400 answer and that the store, invitation, decision and audit writes all roll back.
- After the `can_decide` change and the main merge, 2,030 backend tests passed at 95.66% coverage, with 98.17% coverage of added backend lines, and 658 frontend tests passed.
- Ryan [approved](https://github.com/B-A-D-R-SL/iris/pull/665#pullrequestreview-5869027562) after testing the admin flow end to end, from filtering applications to approving or rejecting them with the right emails.

**Problems found and corrections**

- Ryan [found](https://github.com/B-A-D-R-SL/iris/pull/665#discussion_r4532829243) that the screen dropped the API's error text, so an existing-account refusal looked like an already-decided application; the screen now shows the API's message.
- Approval did not check the frontend-origin setting before locking the application; it now raises a clear configuration error first, with tests.
- There was no way to resend a lost invitation; an operator command now expires old links and sends a fresh one without exposing contact details or tokens in logs.
- The details drawer looked up business type and frequency in the wrong translation namespace; it was fixed, and tests now assert Grocery, Épicerie, Weekly and Chaque semaine.
- A review suggestion to reorder rejection validation was declined, because access, body, lookup and decision-state checks already run safely in the current order.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/staff/pages/PartnerApplications{,.test}.tsx`
- `frontend/src/app/App{,.test}.tsx`
- `frontend/src/shared/i18n/{en,fr}/store.json`
- `frontend/src/shared/logger.ts`
- `.env.example`
- `docker-compose.yml`
- `backend/modules/stores/{queries.py,README.md,api/serializers.py,api/staff_views.py,api/staff_urls.py,tests/test_staff_application_api.py,locale/fr/LC_MESSAGES/django.po}`
- `backend/iris/urls.py`
- `backend/pyproject.toml`
- `docs/03-design/api.md`
- `docs/04-architecture/architecture.md`
- generated API types
- `backend/modules/stores/tests/{conftest,test_application_decisions,test_application_recovery,test_staff_application_api}.py`
- `backend/modules/stores/{services.py,management/commands/resend_partner_invitation.py,tests/test_application_decisions.py,README.md}`
- `backend/modules/accounts/services.py`
- `backend/iris/{settings/base.py,observability.py}`
- `backend/tests/test_observability.py`
- `backend/.env.example`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-02.13.4 Partner review screens (#451)**

- Level: 50% or more AI-generated
- Pull request: [#665](https://github.com/B-A-D-R-SL/iris/pull/665)

---

**From the AI_USAGE.md table: T-02.13.3 Partner applications staff API (#450)**

- Level: 50% or more AI-generated; compiled catalog and generated API declarations exempt
- Pull request: [#665](https://github.com/B-A-D-R-SL/iris/pull/665)

---

**From the AI_USAGE.md table: T-02.13.1 Partner application review tests (#448)**

- Level: 50% or more AI-generated
- Pull request: [#665](https://github.com/B-A-D-R-SL/iris/pull/665)

---

**From the AI_USAGE.md table: T-02.13.2 Partner application decision service (#449)**

- Level: 50% or more AI-generated
- Pull request: [#665](https://github.com/B-A-D-R-SL/iris/pull/665)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-02.13.1 Partner application review tests (#448)**

- **What the AI produced:** Additional decision-service tests for each non-admin role, the rejection reason length boundary, audit failure rollback, and privacy-safe handling of email failure. PR review fixes add frontend-origin validation, invitation recovery and command tests, and structured logging privacy checks. Staff API and listing tests are included in `test_staff_application_api.py` (#450).
- **Verification:** On 2026-11-11, all 939 backend tests passed against an isolated native PostgreSQL 17 instance, including all 37 decision/configuration/recovery cases. Ruff and all four import-linter contracts passed. Coverage was not measured in this run. Changes are committed in [PR #665](https://github.com/B-A-D-R-SL/iris/pull/665).

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-02.13.2 Partner application decision service (#449)**

- **What the AI produced:** Under Reuven’s direction, ChatGPT implemented approval and rejection services with locked decisions, store and invitation creation, audit records, after-commit emails, frontend URL configuration, tests and module documentation. The free-text application hours are retained in the store’s `opening_hours.notes`. PR review fixes add explicit frontend-origin configuration errors before application locking and an operator recovery command that expires old invitation links and sends a fresh one after commit. Recovery does not repeat the application decision or expose contact details or tokens in logs.
- **Verification:** On 2026-11-11, all 939 backend tests passed on PostgreSQL 17, including 37 decision/configuration/recovery cases. Ruff, mypy for the four changed production Python files, Django system checks, and all four import-linter contracts passed. Coverage was not measured in this run. The implementation and review fixes are committed in [PR #665](https://github.com/B-A-D-R-SL/iris/pull/665).

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): PR #665: review follow-up for the staff screen and API tests**

- **What the AI produced:** An API test proving that unavailable invitation rules return 400 and roll back the store, invitation, decision and audit writes; French/English API tests for existing-account refusal; translated business-type/frequency lookups and value assertions; cookie cleanup; public API error-message rendering with generic server/network fallbacks and privacy-safe diagnostic events. Compose invitation URLs now default to the configured frontend port, while explicit URL overrides are preserved.
- **Owner's decisions:** Retain the rejection validation order. A later instruction authorizes server-owned `can_decide` availability in place of status-based button visibility. An early existing-account check on public application submission remains a product discussion; it is not part of these fixes.
- **Verification (2026-11-11):** All **942 backend tests** passed on native PostgreSQL 17 and all **413 frontend tests across 29 files** passed, including 14 partner-review screen cases. The frontend suite required localhost access for its preview-server tests. Ruff, mypy for the changed API test file, ESLint, TypeScript checks, the production frontend build, and formatting checks for the changed files passed. Compose YAML and the documented Bash-compatible nested-default expression were checked for the default port, a changed port, an explicit URL, and an empty URL; the Docker Compose executable was unavailable, so `docker compose config` was not run. Coverage was not measured.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): PR #665: server-owned availability and main conflict resolution**

- **What changed:** Per the owner's follow-up, the staff API returns `can_decide` using the same active-admin/submitted-state predicate as write enforcement; the UI renders that flag. Main's split translation catalogs and structured logging helpers are preserved during conflict resolution, and the new endpoints are registered in its global access matrix. Remaining valid review checks add translated email/recovery text, HTTPS outside loopback, a finite SMTP timeout and after-commit decision logs. The duplicate beneficiary test was removed, recovery tests/fixtures were separated, and fixed rejection storage semantics are documented as BR-PARTNER-04.
- **Verification (2026-11-11):** 2030 backend tests passed on PostgreSQL 17 (5 optional integration skips, one CI-excluded slow-expiry case); 658 frontend tests passed. Combined backend coverage is 95.66%, added backend executable-line coverage is 98.17%, and domain line coverage is 99.35%. Full lint, formatting, type, import, schema/generator, migration, build and dependency-audit checks passed. See `docs/03-design/verification/US-13-review-checks.md` for scope, counts and reproduction. GitHub checks are verified after publishing.

</details>

### US-14 Admin edits or deactivates a store

**Story** [#452](https://github.com/B-A-D-R-SL/iris/issues/452) (tasks [#453](https://github.com/B-A-D-R-SL/iris/issues/453), [#454](https://github.com/B-A-D-R-SL/iris/issues/454)) · **Pull request** [#710](https://github.com/B-A-D-R-SL/iris/pull/710) (merged Nov 15) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) built, from a plan Ryan reviewed and decided first, the store rules, the update, deactivate and reactivate services, the cancellation of open listings and reservations on deactivation, new audit actions, the cancellation email, five admin endpoints, and the Stores list and edit screens from Figma W7, with translations, tests and docs. Ryan decided the cancellation order and scope, required a reason for status changes, included reactivation, and kept audit events to field names only.

**How we verified it**

- Backend tests cover the pure rules, audit metadata, cancellation, every editable field, refusals, rollback and every API role, plus an API-to-database edit, deactivate and reactivate test.
- A test confirms that a store deactivated through the service can no longer post (AC2); new frontend code is about 96% covered, with axe checks.
- Ryan ran the whole flow by hand on local data: edit, deactivate with the emails in Mailpit, posting refused, reactivate, audit log, B.A.D.R. and both languages.
- Leon's [review](https://github.com/B-A-D-R-SL/iris/pull/710#issuecomment-6888171551) found a deadlock risk with household suspension and lost edits on a language switch; both were fixed in `63237df` with new tests.

**Problems found and corrections**

- `Store.full_clean()` refused any edit of a store whose opening hours were still empty, such as B.A.D.R.; the edit now validates only the submitted fields.
- The AI first assumed the team pack had no store reactivation; Ryan found it in Figma W7.5, and the decision was reversed.
- The time pickers turned a typed 20:00 into 02:00 in 12-hour locales; they became 24-hour text boxes, and a test caught an `08:3` completion bug before use.
- A bare "! invalid" marker stayed under the hours grid after the hours were fixed; the grid now clears it, with a test repeating Ryan's steps.
- The first dialog, heading and table did not follow the Figma sizes, borders and spacing; they were redone from the Figma design context.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/stores/{domain/store_rules.py,services.py,queries.py,api/staff_store_serializers.py,api/staff_store_views.py,api/staff_store_urls.py,locale/fr/LC_MESSAGES/,README.md}`
- `backend/modules/stores/tests/{test_store_rules.py,test_store_admin_service.py,test_staff_store_api.py}`
- `backend/modules/audit/{models.py,migrations/0008_auditevent_store_actions.py,services.py,README.md,tests/test_store_events.py}`
- `backend/modules/listings/{services.py,queries.py,README.md,tests/test_cancel_for_store.py,tests/test_post_listing_api.py}`
- `backend/modules/reservations/{services.py,queries.py,README.md,tests/test_cancel_for_store.py}`
- `backend/modules/households/{queries.py,README.md}`
- `backend/modules/notifications/{rendering.py,templates/notifications/*/reservation_cancelled_by_store_body.txt,README.md,tests/test_cancellation_email.py,tests/test_rendering.py}`
- `backend/{iris/urls.py,pyproject.toml,tests/test_endpoint_access.py}`
- `frontend/src/features/stores/` (`adminApi.ts`
- `storeForm.ts`
- `useStoreSave.ts`
- `OpeningHoursField.tsx`
- `StoreFormCards.tsx`
- `StoreStatusDialog.tsx`
- CSS and tests)
- `frontend/src/areas/staff/pages/{Stores.tsx,StoreEdit.tsx,Stores.test.tsx,StoreEdit.test.tsx,AuditComponents.tsx,auditHelpers.ts}`
- `frontend/src/test/staffStores.ts`
- `frontend/src/app/{navigation.ts,routes/staffRoutes.tsx,App.test.tsx,navigation.test.ts}`
- translations
- regenerated API types
- `docs/02-requirements/{business-rules.md,forms-and-fields.md}`
- `docs/03-design/{api.md,database-schema.md}`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-14 Admin edits or deactivates a store (#452: #453, #454)**

- Level: 50% or more AI-generated (generated API declarations and compiled catalog exempt)
- Pull request: Not yet opened (`feat/US-14-edit-deactivate-store` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): US-14 Admin edits or deactivates a store (#452: #453, #454)**

- **Feature or task:** US-14 (#452), an admin edits, deactivates or reactivates a store. Tasks T-02.14.1 tests (#453) and T-02.14.2 store admin API and screen (#454).
- **What the AI produced:** with Claude Code, from a plan Ryan reviewed and decided on first (`.plans/US-14/`): the pure store rules (opening hours, reason, changed fields); `update_store`, `deactivate_store` and `reactivate_store` with their queries; `listings.services.cancel_all_for_store`; `reservations.services.cancel_for_cancelled_listings`; the `update` and `deactivate` audit actions with their metadata rules; the store cancellation email naming the quantity, listing and store; the five admin endpoints; the Stores list and edit screens from Figma W7 with the deactivate and reactivate dialogs; French and English text; tests and documentation.
- **Owner's decisions:**
  - Deactivation cancels listings first, then the reservations on those listings, in one transaction run by the stores service; listings cannot call reservations back because reservations already imports listings.
  - Only listings and reservations whose pickup has not ended are cancelled; ended ones are left for US-45 no-shows.
  - An edit never changes the ID, B.A.D.R. flag, application, timestamps or status; the status changes only through deactivate and reactivate. The store contact email is edited, never the manager's sign-in email.
  - Reactivation is included, as Figma W7.5 shows it, and restores nothing. The B.A.D.R. store cannot be deactivated.
  - Deactivation and reactivation both need a reason (at most 500 characters, kept only in the audit event), although the Figma dialogs have no reason box.
  - One email per cancelled reservation, naming the quantity, listing and store, with a fixed "not caused by you" sentence instead of the admin action.
  - Audit events record the changed field names, never their values. Address edits show on every listing (no copy). One PR, opened by Ryan.
  - After his own end-to-end test, Ryan asked that the Stores list, its table, the edit heading and the deactivate and reactivate dialogs match Figma W7 (nodes 261:6107, 261:6370 and 261:8057), including the Figma subtitle about coordinators and managers, with the row hover kept; and that changed but unsaved fields show "*" after their label, with a notice at the top, so the admin can check edits before saving. The form documentation follows the screen's label "Nom du commerce".
- **How we verified it:** new backend tests for the pure rules, the audit metadata, listing and reservation cancellation, the store services (every editable field, refusals, B.A.D.R., 409, reasons, rollback) and the API (every role, 404, field errors, French messages, schema) plus an API-to-database test of edit, deactivate and reactivate, and a test that a store deactivated through the US-14 service can no longer post (AC2); frontend tests for the form helpers, both screens, the dialogs, typed 24-hour times, the unsaved-change markers, the hours error clearing, server and network errors, both languages, the admin-only route and axe. Ruff, mypy, import-linter, migrations check, TypeScript, ESLint and Prettier pass; new frontend code is about 96% covered. Ryan then ran the whole flow by hand on local data (`.plans/US-14/us14_demo_data.py`): edit, deactivate with the emails in Mailpit, posting refused, reactivate, audit log, B.A.D.R. and both languages.
- **Problems found and corrections:**
  - The AI first assumed the team pack had no store reactivation; Ryan found it in Figma W7.5, and the decision was reversed.
  - `Store.full_clean()` refused any edit of a store whose opening hours were still empty (B.A.D.R. and approved partners); the edit now validates only the submitted fields.
  - The privacy check does not treat a phone number as sensitive, so a test reason was changed to an ID number the check does catch.
  - Locally the backend container forces local settings, so delivery and connection-reuse tests fail without `--ds=iris.settings.test`; they fail the same way on `main`.
  - ESLint's 50-line limit split the store pages into smaller components and a `useStoreSave` hook.
  - Ryan's manual test found the opening-hours boxes hard to use: the browser time picker showed "--:--" and, in a 12-hour locale, turned a typed 20:00 into 02:00. They became 24-hour text boxes that add the colon ("2000" becomes 20:00, "8" becomes 08:00 on leaving the box). A first version of that completion turned "08:3" into "00:83"; its own test caught it before use.
  - After a save refused for missing hours, a bare "! invalid" stayed under the grid once the hours were fixed: the client-side marker error was shown as text and never cleared. The grid now clears it as soon as every day is valid and never displays the marker; a test repeats Ryan's steps.
  - The AI's first dialog, heading and table did not follow the Figma sizes, borders and spacing; they were redone from the Figma design context. Replacing Mantine's table scroll container then removed its scrollbar padding, which had made the last row look taller.
  - Copying the whole frontend source into the dev container at once triggered hundreds of hot reloads and left Ryan's browser tab blank; the build itself was fine. Restarting the dev server fixed it, and later syncs copy only changed files.
- **Remaining:** peer review and CI; tell the Staff & insight pair about the new audit actions.

</details>

### US-18 Walk-in registration: notices and approval

**Story** [#466](https://github.com/B-A-D-R-SL/iris/issues/466) (tasks [#467](https://github.com/B-A-D-R-SL/iris/issues/467), [#468](https://github.com/B-A-D-R-SL/iris/issues/468), [#469](https://github.com/B-A-D-R-SL/iris/issues/469), [#470](https://github.com/B-A-D-R-SL/iris/issues/470)) · **Pull request** [#661](https://github.com/B-A-D-R-SL/iris/pull/661) (merged Nov 8), [#675](https://github.com/B-A-D-R-SL/iris/pull/675) (merged Nov 10), [#698](https://github.com/B-A-D-R-SL/iris/pull/698) (merged Nov 14) · **Directed by** @MassPaol, @ammarranko, @VladShteren · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated (three supporting files in [#661](https://github.com/B-A-D-R-SL/iris/pull/661) below 50%)

**What AI helped with.** Claude Code (Anthropic) wrote three parts of US-18. For Massimo it built the file-store adapter, `IncomeNotice` model, upload and signed staff file links ([#661](https://github.com/B-A-D-R-SL/iris/pull/661)); Massimo chose one current notice per adult and Iris-signed links over Azure SAS URLs. For Ammar it built the Notices screen and approve endpoint ([#675](https://github.com/B-A-D-R-SL/iris/pull/675)), merged `main` and added submit-before-approval ([#698](https://github.com/B-A-D-R-SL/iris/pull/698)), keeping BR-DOC-007 as Ammar decided. Massimo had it write his own review fixes on [#698](https://github.com/B-A-D-R-SL/iris/pull/698). Vladimir's approval service ([#469](https://github.com/B-A-D-R-SL/iris/issues/469)) has no recorded tool.

**How we verified it**

- [#661](https://github.com/B-A-D-R-SL/iris/pull/661) added 185 tests, including link expiry at 299, 300 and 301 seconds and a file one byte over the limit; the backend suite passed 912/912.
- Vladimir's [review](https://github.com/B-A-D-R-SL/iris/pull/661#issuecomment-6714224330) questioned holder edits after a notice; two API tests in `test_walk_in_holder_edits.py` pin the kept behaviour and fail on three broken versions.
- Massimo's [review of #698](https://github.com/B-A-D-R-SL/iris/pull/698#pullrequestreview-5900206218) requested changes to approval, logging, file sizes and frontend rules; he approved after a second round of fixes.
- On the final branch, 2,972 backend tests passed at 96.50% coverage and all 850 frontend tests passed; Ruff, mypy, import-linter and `pnpm gen:api --check` were clean.

**Problems found and corrections**

- An independent Claude Code review found three bugs, each fixed test-first; one was that saving the member list deleted every member, blocking a forgotten child.
- A tax year of 0, a negative year or a five-digit year crashed the notice-date check with a 500 error; the rule now refuses tax years that have not ended.
- Massimo [found](https://github.com/B-A-D-R-SL/iris/pull/698#discussion_r4570392490) that a file in review could be re-approved, duplicating reasons and audit rows; approving a file already in review is now refused.
- Moving approval into `approval_services.py` dropped the completeness check, so a blanked address was approved; approval now calls `require_complete_file`, as submission does.
- Claude Code's claim that a missing "seen in person" box would read as `False` was rejected after DRF 3.18.3's source showed it stays `None`.

<details>
<summary>Files with substantial AI help</summary>

- `backend/adapters/file_store/`
- `backend/modules/documents/` (domain
- messages
- model
- services
- queries
- API
- French catalogue
- tests
- README)
- `backend/modules/households/{services.py,domain/person.py,api/notice_serializers.py,api/notice_views.py,api/urls.py,tests/test_walk_in_notices.py,tests/test_walk_in_holder_edits.py,tests/test_person.py,README.md}`
- `backend/modules/accounts/{queries.py,tests/test_intake_staff.py}`
- `backend/modules/rules/domain/schemas.py`
- `backend/iris/{urls.py,settings/}`
- `backend/conftest.py`
- `backend/tests/test_file_store.py`
- `docker-compose.yml`
- docs (`business-rules.md`
- `api.md`
- `database-schema.md`
- `architecture.md`)
- `frontend/src/areas/staff/pages/WalkIn/{Notices,Notices.test,noticeForm,noticeForm.test}.ts(x)`
- `frontend/src/features/households/noticeApi.ts`
- `frontend/src/areas/staff/pages/WalkIn/{DraftSaved,WalkIn}.tsx`
- `frontend/src/app/App.tsx`
- `frontend/src/shared/i18n/{fr,en}/staff.json`
- `docs/02-requirements/forms-and-fields.md`
- `docs/04-architecture/architecture.md`
- `backend/modules/households/api/{approval_views,urls}.py`
- `backend/modules/households/tests/test_walk_in_approve_api.py`
- `backend/modules/households/README.md`
- `docs/03-design/api.md`
- generated API types
- `backend/modules/households/{services,notice_services,_approval}.py`
- `backend/modules/households/tests/test_walk_in_notice_safety.py`
- `backend/modules/documents/{services,messages}.py`
- `backend/modules/documents/domain/notice.py`
- `backend/modules/documents/README.md`
- `backend/modules/documents/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/documents/tests/{test_notice_rules,test_notice_rule_limits}.py`
- `backend/modules/rules/{domain/schemas.py,tests/test_schemas.py}`
- `backend/modules/accounts/queries.py`
- `frontend/src/areas/staff/pages/WalkIn/NoticesDecision.test.tsx`
- `frontend/src/shared/i18n/{en,fr}/staff.json`
- `docs/02-requirements/business-rules.md`
- `backend/.env.example`
- `backend/adapters/file_store/azure_blob.py`
- `backend/modules/documents/tests/{test_notice_rules,test_income_notice_model,test_record_notice,test_file_link_api}.py`
- `backend/modules/rules/tests/test_schemas.py`
- `frontend/src/areas/staff/pages/WalkIn/{Notices,Notices.test}.tsx`
- `backend/modules/households/{queries,services}.py`
- `backend/modules/households/tests/{conftest,test_submission,test_submission_api,test_submission_concurrency,test_household_size}.py`
- `backend/modules/notifications/{services.py,README.md,tests/test_set_password_email.py}`
- `backend/modules/households/{README.md,tests/test_walk_in_approval.py}`
- `backend/iris/settings/{base,local,test}.py`
- `backend/{.env.example,conftest.py,pyproject.toml,uv.lock}`
- `backend/modules/households/{services,queries,policies,_approval,approval_services,notice_services}.py`
- `backend/modules/households/api/{urls,approval_views,notice_views}.py`
- `backend/modules/households/{README.md,locale/fr/LC_MESSAGES/django.po}`
- `backend/modules/households/tests/approval/{conftest,helpers,test_outcomes,test_side_effects}.py` and `backend/modules/households/tests/notices/{conftest,helpers,test_record_notice,test_member_edits_and_list}.py` (split from `test_walk_in_approval.py` and `test_walk_in_notices.py`)
- `backend/iris/observability.py`
- `backend/tests/test_observability.py`
- `backend/modules/eligibility/services.py`
- `backend/modules/audit/services.py`
- `backend/modules/notifications/{services.py,README.md}`
- `backend/iris/settings/{base,production}.py`
- `backend/{.env.example,pyproject.toml}`
- `backend/tests/test_endpoint_access.py`
- `frontend/src/areas/staff/pages/WalkIn/{Notices,NoticeCard,NoticeFields,NoticeSummary,DecisionSummary,DecisionOutcome}.tsx`
- `frontend/src/areas/staff/pages/WalkIn/{Notices.test,NoticesDecision.test,DraftSaved}.tsx`
- `frontend/src/test/walkInNotices.tsx`
- `frontend/src/areas/staff/pages/WalkIn/{noticeForm,noticeForm.test,shownDecision,useDecision,useLanguage,useNoticeCard,useNoticeEditing}.ts`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.module.css`
- `frontend/eslint.config.js`
- `frontend/src/app/routes/staffRoutes.tsx`
- `frontend/src/shared/api/generated.d.ts`
- `docs/02-requirements/{business-rules,forms-and-fields}.md`
- `docs/guides/observability.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-03.18.2 IncomeNotice model and upload (#468) and its T-03.18.1 tests (#467)**

- Level: 50% or more AI-generated; Below 50% AI-generated for `backend/modules/rules/tests/test_schemas.py`, `backend/.env.example` and `docs/02-requirements/business-rules.md`; generated migration, `uv.lock`, `.mo` files and API declarations exempt
- Pull request: [#661](https://github.com/B-A-D-R-SL/iris/pull/661)

---

**From the AI_USAGE.md table: T-03.18.4 Walk-in notices and decision summary screen (#470)**

- Level: 50% or more AI-generated
- Pull request: [#675](https://github.com/B-A-D-R-SL/iris/pull/675) into US-18, then the US-18 pull request into `main`

---

**From the AI_USAGE.md table: US-18 Walk-in approve endpoint (#466)**

- Level: 50% or more AI-generated; generated API declarations exempt
- Pull request: [#675](https://github.com/B-A-D-R-SL/iris/pull/675) into US-18, then the US-18 pull request into `main`

---

**From the AI_USAGE.md table: US-18 review fixes by Massimo on PR #698 (#466, #468)**

- Level: 50% or more AI-generated; compiled catalog exempt
- Pull request: The US-18 pull request into `main` (#698)

---

**From the AI_USAGE.md table: US-18 CodeRabbit fixes on PR #698 (#466, #470)**

- Level: 50% or more AI-generated
- Pull request: The US-18 pull request into `main` (#698)

---

**From the AI_USAGE.md table: US-18 merge of `main` after US-57 email system (#466, #698)**

- Level: 50% or more AI-generated; `uv.lock` generated
- Pull request: The US-18 pull request into `main` (#698)

---

**From the AI_USAGE.md table: US-18 into main: merge of `main` and submit before approval (#466, #470)**

- Level: 50% or more AI-generated; generated API declarations and compiled catalogs exempt
- Pull request: The US-18 pull request into `main`

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-03.18.2 IncomeNotice model and upload and T-03.18.1 tests (#468, #467; US-18)**

- **Developer direction and AI assistance:** with Claude Code, under Massimo Paolini's direction. He asked for #468 to be completed against the grading scheme and the repository rules, with low complexity, safe code and good engineering practice. Claude Code first explored the issue, the story (#466), its sibling tasks (#469, #470), the module boundaries and the design documents, then asked one question at a time and proposed approaches; Massimo answered each, approved a written design and a step-by-step plan, and chose a task branch with small commits. The work was then written test first, one commit per step.
- **What the AI produced:** the `file_store` adapter (contract, in-memory test fake, Azure Blob implementation) and the `FILE_STORE_BACKEND` setting; the `notice_upload` rule type (10 MB, 5-minute links); the pure notice rules BR-DOC-001 to BR-DOC-004 with French and English messages; the `IncomeNotice` model with its constraints and reversible migration; `record_staff_notice`, `issue_file_link`, `open_file` and `current_notices`; the staff link and download endpoints; `record_walk_in_notice`, `is_adult` and the walk-in notice endpoint in households; the regenerated API types; tests; and the documentation updates.
- **Owner's decisions:**
  - Every value of a filed notice is required (file, tax year, line-199 income, name and postal code on the notice, notice date, the "seen in person" answer), more than the story's minimum, for a complete evidence trail.
  - A second entry for the same adult replaces the current one and keeps the old row and file as history (one current notice per adult, enforced by the database), so staff can correct a mistake and approval reads exactly one notice.
  - Files are opened through a link to Iris signed for one staff user and usable only with that user's session, not an Azure SAS URL: a leaked link is useless, it works the same with Azurite, Blob Storage and the test fake, and no storage key is needed to sign it.
  - The 10 MB and 5-minute limits are a new `notice_upload` RuleSet type (review rule 2, like the listing photo limit), not constants.
  - The upload endpoint is in `households`, which checks the household and the member and then calls `documents`, because `documents` may not import `households`.
  - A task branch with small commits; he decides later how it reaches the story branch. He installed Docker Desktop so the tests run against the project's PostgreSQL 17.
- **How we verified it:** 185 new tests (rules, adapter, domain, model, service, API, integration): the main path goes through the API, the database and the file store, then downloads the same bytes through a signed link; every role is tested on all three endpoints; edge and error cases include the 18th birthday, December 31 and January 1 notice dates, the exact size limit and one byte over, an HTML file named `scan.pdf`, an expired link at 299, 300 and 301 seconds, another staff user's link, a missing file, unavailable storage and a database failure after the upload. The full backend suite passes **912/912** at **93.92%** coverage (documents rules 100%, documents services 98%); Ruff, the formatter, mypy, import-linter (3 of 3 kept), `makemigrations --check`, pip-audit, the OpenAPI validation, `pnpm gen:api --check` and `pnpm test:api` pass; the migration was reversed and reapplied; a manual upload, download and delete against the Compose Azurite passed with a private container.
- **Problems found and corrections:**
  - A tax year of 0, a negative year or a five-digit year made the notice-date check crash (`date()` out of range, a 500 error). The rule now refuses tax years that have not ended and compares dates only for a valid year; tests cover each case.
  - The first rule draft refused an unticked "seen in person" box on a "did not file" entry, which a form sends as `false`; only a ticked box is refused now.
  - The planned logs carried notice and user identifiers, but the team's observability guide forbids identifiers and the JSON formatter keeps only the event name, so each outcome has its own static event name instead.
  - The generated TypeScript type described the upload as a URI string; the field is now documented as binary, with a test.
  - The Azure adapter tests' stub clashed with the SDK's `name` argument and mypy's types; the stub was fixed and the tests cast it to `ContainerClient`.
  - Users with store roles need a store (database constraint), so the role tests create one; documents tests got a narrow, test-only import exception for the store factory.
  - Azurite refused the SDK's newer storage API version; Compose now starts Azurite with `--skipApiVersionCheck`, which resolves the README's known limitation.
  - An independent review of the whole branch (a separate Claude Code reviewer) found three problems, each fixed with a test that failed first: the 18th-birthday test pinned the clock while the rule fixture used the real date, so it would have failed from the next day; the link-expiry test failed about 3% of runs because of the fraction of a second (now on a controlled clock); and saving the walk-in member list deleted every member, so once an adult had a notice staff could not add a forgotten child (unchanged members now keep their record).
  - The owner then asked for every minor finding to be fixed too, each with a test that failed first where code changed: one shared rule for who counts as intake staff (`accounts.queries.is_intake_staff`) instead of two copies; the store built once per process, and a malformed storage connection string answering 503 instead of 500; a distinct 503 (`notice_settings_missing`) when the `notice_upload` rule is missing; a link's lifetime signed into it, so changing the rule does not change links already issued; downloads accepting any `Accept` header with a binary PDF, JPEG or PNG schema; its own message for a reason typed on a filed notice; French labels for the notice status and source; tests for the two untested 503 paths; and the architecture note corrected (files are read whole, the household stays locked during the upload).
  - Peer review (Vladimir Shterenkiker) asked whether changing the holder's name or date of birth should be refused once they have a notice, as it is for other members. The owner kept the edit allowed: the holder keeps one record, the notice keeps the name it was recorded with, and staff need to correct typing mistakes on a draft. Two API tests in `test_walk_in_holder_edits.py` pin this (a corrected identity, and the same identity with a new phone). They were run against three broken versions of `update_draft`: refusing the edit fails the first, and recreating the holder record or superseding the notice fails both.
- **Remaining:**
  - Peer review and CI; `python manage.py seed_rules` on databases created before this change, so the `notice_upload` rule exists.
  - #469 reads notices with `documents.queries.current_notices`; #470 builds the screens on the new endpoints.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-03.18.3 Walk-in approval (#469), local work on 2026-11-08**

- **User direction:** implement on US-18 and bring in the required invitation implementation from `main`. The user then approved 12 logical commits and one push. Human review is still pending.
- **Produced:** transactional approval, rejection and review outcomes; current adult evidence and corrected-name checks; RuleSet-based expiry; central audit; beneficiary invitations and French/English setup emails after commit. The US-04 model, migration, services, acceptance API/page and tests were brought from `main`, preserving US-18's staff policy and notice-upload rules.
- **Verification:** 1,125 backend tests passed at 94.16% coverage; 399 frontend tests and eight API-generator tests passed. Ruff, mypy, import contracts, migration drift, TypeScript, ESLint, formatting, build and diff checks passed. During commit splitting, staged frontend and pure-domain tests passed; a fresh database rerun was blocked by paused Docker.
- **Corrections:** migration tests now restore dependent notice tables before later transaction tests. Simultaneous approvals produce one decision, invitation and email. Console/file mail backends are refused for invitations so setup links cannot enter logs or loose files. Tests sent no real email.
- **Not included:** the approval endpoint/screens, household-account linking, durable email retries and staff resend flow. Existing-account emails retain US-04's refusal policy; a failed invitation rolls back approval.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): US-18 review fixes by Massimo on PR #698 (#466, #468)**

- **Developer direction and AI assistance:** Massimo Paolini reviewed PR #698 with Claude Code (Anthropic) against the course rubric and the team's review rules. He decided which findings to fix himself: those in his own T-03.18.2 notice code, and the last small items after Ammar's second round. Claude Code wrote each fix test-first; Massimo chose the fixes and pushed the commits from his account.
- **What the AI produced:**
  - `7bc113b`: notices are refused on anonymized walk-in files (404), like every other walk-in path.
  - `52a4d3d`: the notice file is stored before the household row is locked; the row is then locked and the draft checked again to save, and a refused save removes the stored file. `documents` gained `prepare_staff_notice`, `save_prepared_notice` and `discard_prepared_notice`.
  - `e897062`: the file-store settings test stores and reads a file through `configured_store` instead of comparing a setting's text.
  - `133b7ce` and `c22363d`: the earliest tax year, the reason length and a new maximum income (500,000 $) come from the `notice_upload` rule instead of module constants; incomes above the maximum are refused in English and French.
  - `8cfa918`: `accounts.queries.BENEFICIARY_ROLE`, so the approval no longer passes the role as text.
  - `d61c851`: the note shown when the household's email already has an account no longer says the household can sign in; that account is not linked to the file (US-93, #704).
- **Problems found and corrected:**
  - Claude Code's automated review claimed that a missing "seen in person" box would be read as `False`. DRF 3.18.3's source showed that `allow_null` keeps it `None`, so the finding was dropped.
  - Claude Code first also wrote fixes for the parts of the review that were Ammar's to make. Massimo kept those out of the pull request and they were never pushed.
- **How we verified it:** each fix started with a test that failed on the previous code (an anonymized file accepted with 201; another connection saw the household locked during the upload; rule limits ignored; the note still promising sign-in). Before the first five commits were pushed, the full backend suite passed locally (2,691 passed, 5 skipped), with ruff, mypy, import-linter and the migration check. For `8cfa918` and `d61c851`, 280 accounts and approval tests and 135 walk-in screen and translation tests passed locally before pushing.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): US-18 CodeRabbit fixes on PR #698 (#466, #470)**

- **Developer direction and AI assistance:** Ammar Ranko asked Claude Code (Anthropic) to check CodeRabbit's 12 findings on PR #698 against the code and fix those worth fixing. Claude Code verified each finding, proposed the triage and wrote the fixes; Ammar reviewed and approved them before the commit.
- **Fixed:** `.env.example` no longer sets an empty `FILE_STORE_BACKEND` (it overrode the Azure default, so notice files returned 503); the notice file store refuses an existing container that allows public access, as the listing-photo store already does; BR-DOC-001 to BR-DOC-006 tests carry `# rule:` comments; the Notices screen uses theme tones instead of literal colours, explains a 400 with no field errors, and shows a saved approval (with its date) or rejection after a reload. Each fix has a test; the three screen tests fail on the previous code.
- **Submission now requires notices:** CodeRabbit found that the submit API accepted a walk-in with an adult missing a notice; since notices are draft-only, that file could never be approved. Ammar chose the smallest fix: `submit_walk_in` calls a new `require_adult_notices` check (the same count approval uses) and refuses with a `notices` field error, enforcing the order he set in the earlier merge on the server as well as the screen. US-25's shared `ready_household_factory` now gives the holder a non-filing notice, and five US-25 tests that add adults or delete the holder were adjusted (extra members are children where only the head count matters).
- **Not changed, with reasons given on the PR:** a staff resend for walk-in setup links (a new feature; the US-57 queue now retries delivery), server-provided upload limit and notice requirements (the server already enforces both; needs new API fields), and splitting `Notices.tsx` (covered by the documented FIX-13 size exception).
- **How we verified it:** ruff, mypy and import-linter pass; 1,016 households, documents and eligibility tests and 213 file-store, documents and rules tests pass; frontend lint and typecheck pass and all 794 frontend tests pass.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): US-18 merge of `main` after US-57 email system (#466, #698)**

- **Developer direction and AI assistance:** Ammar Ranko asked Claude Code (Anthropic) to merge `main` into the US-18 branch and resolve the 11 conflicted files on PR #698. Claude Code proposed and applied the resolution; Ammar reviewed and approved each change before it was committed.
- **What changed:** US-57 replaced direct email sending with a queued, template-based `notifications.send` service and renamed the link setting `FRONTEND_URL` to `PUBLIC_APP_ORIGIN`. US-18's `queue_set_password_email` now builds `PUBLIC_APP_ORIGIN/invitation/<token>` and sends US-57's `walk_in_set_password` template through `send`, so the walk-in link gets queued retries and an `EmailLog` record. US-18's direct SMTP sender, its `FRONTEND_URL` setting and its four French strings were removed. Other conflicts kept both sides: settings, test fixtures, `is_intake_staff` beside `invitation_is_usable`, dependencies and import-linter exceptions.
- **Behaviour change:** a missing or invalid `PUBLIC_APP_ORIGIN` no longer blocks approval with a validation error; it records a failed `EmailLog` (`email_configuration_invalid`), matching how US-57 treats every other email.
- **How we verified it:** on the merged tree in Docker, 2,672 backend tests passed with 96.19% coverage; 5 subprocess settings tests timed out over the Windows Docker mount and passed when rerun alone (36 passed). ruff, ruff format, mypy, import-linter (4 contracts kept), the migration check, the production `check --deploy` and `pnpm gen:api --check` passed. Frontend lint, typecheck and Prettier (line endings ignored on Windows) passed.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): US-18 into main: merge, conflict resolution and submit before approval (#466, #470)**

- **Developer direction and AI assistance:** Ammar Ranko had Claude Code (Anthropic) bring the US-18 story branch, 215 commits behind `main`, up to date and fix the issues blocking its pull request. Claude Code resolved the conflicts and fixed the issues; Ammar oversaw every action, approved each change before it was committed and checked that no US-18 or `main` work was lost.
- **Owner's decisions:**
  - Ammar decided the walk-in order keeps the original business rules unchanged: notices are recorded on the draft (BR-DOC-007), the file is then submitted with the US-25 duplicate check, and approval comes after (BR-DUP-002). Approval refuses a draft. The Notices screen enables "Submit the file" only when every adult has a notice or a non-filing reason, then offers "Approve the file" and warns about a possible duplicate. He chose this over accepting notices after submission, which would have changed BR-DOC-007, and kept the docs, tests and diagram consistent with it.
  - Where both branches held the same code, `main`'s version is kept: the invitation code, the household expiry rule, role groups and settings.
- **Why the copied invitation code was removed:** on 2026-11-08 the T-03.18.3 commits added Leon's US-04 invitation code (model, migration, services, API, password page and their tests) to US-18 as new commits instead of merging `main`; the T-03.18.3 entry above records this ("bring in the required invitation implementation from `main`"). Compared with #657 the code is identical apart from five docstrings. Keeping `main`'s copy removes the duplicate without losing behaviour and keeps Leon's commits as the authored history. Vladimir's own US-18 work (approval service, setup email, notice-name matching, calendar-month expiry) is kept. The expiry rule is FIX-15's copy of the same code.
- **What the AI produced:** the resolution of the 34 conflicted files; US-18's translations moved into the split `staff.json` files; `is_intake_staff` rebuilt on FIX-11's `STAFF_ROLES`; the set-password and household-status emails kept side by side; the submit call and the submit-then-approve flow on the Notices screen; tests for both; docs and the walk-in sequence diagram.
- **Problems found and corrections:**
  - US-18 called `walk_in_for_staff` without the staff user that US-63 now requires (mypy).
  - The `notice_upload` rule type was missing from FIX-09's rule-publication audit list, so `seed` failed.
  - FIX-07's endpoint access table had no entry for the four US-18 endpoints.
  - The Notices test fixture lacked the household fields US-32 added; one French message was duplicated after the merge.
  - FIX-13 (merged meanwhile) moved routes into `app/routes/` and capped function size: the Notices route moved to `staffRoutes.tsx`, `noticeErrors` was split into two helpers, `WalkIn.tsx` stays at `main`'s size (the draft screen reads the household id from the URL), and `Notices.tsx` first joined FIX-13's over-the-limit list; the review fixes below split it and removed that entry.
  - No screen called the US-25 submit endpoint, and US-18 approved drafts directly, which skipped the duplicate check.
- **How we verified it:** after the merge, 2,287 backend tests passed with 96.17% coverage (14 subprocess tests that timed out over the Windows Docker mount passed when rerun alone); ruff, mypy, import-linter, the migration check and the production `check --deploy` passed. After the submit-before-approval change, 916 households, documents and endpoint-access tests passed. Frontend: TypeScript, ESLint, Prettier and the build passed; the 690 tests pass (5-second timeouts on this machine also occur on a clean `main` and pass with a longer timeout), including 99 Notices and translation tests after the change. The API types were regenerated from the backend schema.
- **Review fixes (Massimo's review of #698):** Ammar had Claude Code apply the review and reviewed each change.
  - Backend: notice and approval code moved out of `services.py` (under 500 lines) into `notice_services.py` and `approval_services.py`; `can_manage_walk_ins` calls `is_intake_staff`; `eligibility_inputs` reuses the adult-notice check; `UserRole.BENEFICIARY` replaces the literal; an `on_commit` `walk_in_decision` log records each outcome; approving a file already in review is refused; `check_complete` and `IDENTITY_NOT_VERIFIED` were removed because submission already checks them; the approval tests now go through the real submit step; a read-only `decision-summary` endpoint returns household size, total income, threshold and the ready and review answers.
  - Frontend: `Notices.tsx` split into small components and hooks so every function is within the size rules, and its over-the-limit entry removed; confirmation before approval (Figma W6.3 S26); header, card titles and decision numbers as in Figma, with the numbers read from the API; colons moved into the translations; the inline style moved to the CSS module; a missing income shows "Non fournie" instead of 0 $.
  - Ammar chose, for Massimo's two stuck-file cases: an email that already has an account is approved without an invitation (the decision says `invitation_not_sent` and staff see a note), and a member who turned 18 after submission sends the file to review with the reason `NOTICE_MISSING`. Both are tested and need Massimo's confirmation.
  - Figma W6.2b/W6.3 follow-up: the decision summary also returns `eligible`, `approved_months` and `valid_until`, so the screen shows the Eligible / Not eligible banner, an "Approve for 12 months" button and the end date in the confirmation, all from the API. Approval and the summary share one `file_validity` helper (`_approval.validity`) so the date shown is the date saved; the three US-18 date displays share `formatDate` in `shared/forms/formats.ts`.
  - CodeRabbit and Massimo on `noticeForm.ts`: the summary also returns `adult_member_ids` and `notice_rules`, so the screen no longer works out who is an adult or copies the notice limits (10 MB, 500,000 $, 500 characters, tax year 2000); a published `notice_upload` change reaches the form. `documents.services.notice_limits` is the public read; the summary answers 503 when the rule is missing, like recording a notice.
  - Verification: frontend TypeScript, ESLint and the walk-in tests passed locally. Backend tests, ruff and mypy were not run on this machine (no Docker or Postgres); CI runs them. The API types were edited by hand for the new endpoint and should be checked with `pnpm gen:api --check`.
- **CI fixes and Massimo's second review (#698):** Claude Code worked from Ammar's observations and instructions; Ammar monitored the work and took part in resolving and explaining the conflicts and issues.
  - Synced with `main` (#691 US-41, #693 SET-35, #699 FIX-01). Conflicts in `AI_USAGE.md`, `households/services.py` (module docstring) and `rules/tests/test_schemas.py` kept both sides.
  - ruff: import order in `_approval.py` and `services.py`, and formatting in the approval tests.
  - import-linter: `_approval.py` imported `modules.accounts.roles`, which the module contract forbids; it passes `role="beneficiary"` again, as `stores` does, so the `UserRole.BENEFICIARY` change above is reverted.
  - mypy: a `MemberFactory` result in `test_walk_in_approve_api.py` is typed `Any`, as in the other households tests.
  - 29 approval tests failed once the real date passed their fixed clock (2026-11-08): the shared `household_size` rule is published at the real time, so at the fixed time it did not exist yet. Both approval test setups now publish it with their other rules.
  - Moving approval into `approval_services.py` had dropped the completeness check, so a submitted file whose address was later blanked was approved. Approval now calls `services.require_complete_file`, the same checks submission runs (renamed from `_submission_members`), so the rule stays in one place.
  - `test_the_summary_is_not_ready_while_an_adult_has_no_notice` contradicted the stuck-file choice above (a submitted file with a missing notice goes to review); it now checks a draft, where the notice can still be added.
  - The API types had been edited by hand and did not match the schema; `pnpm gen:api` regenerated them.
  - Massimo: the JSON log formatter dropped `household_id`, `outcome` and `reason_codes`, so `walk_in_decision` said nothing useful. `iris/observability.py` now allows exactly these fields for `walk_in_decision` (registered reason codes only) and `household_id` plus the `email_already_registered` reason for `walk_in_invitation_skipped`; tests check the formatted output, including a review with two codes, and that other values and events are dropped.
  - Massimo: files over 500 lines. `test_walk_in_approval.py` (564) and `test_walk_in_notices.py` (558) became the `tests/approval/` and `tests/notices/` packages (shared setup in each `conftest.py` and `helpers.py`, largest file 356 lines); `Notices.test.tsx` (662) became `Notices.test.tsx` and `NoticesDecision.test.tsx` with shared fakes in `src/test/walkInNotices.tsx`. The test names and counts are unchanged (28, 31 and 27).
  - Verification, on Ammar's machine with Postgres 17 and Azurite in Docker: ruff, ruff format, mypy, import-linter, the migration check, `pnpm gen:api --check`, TypeScript, ESLint, Prettier and the production build passed. 2,972 backend tests passed with 96.50% coverage. The search load test (`test_api_p95_under_500ms_at_100_requests_per_second`) misses its 500 ms target on this laptop and fails the same way on unchanged `main`, so CI is the reference for it. All 850 frontend tests passed with a 30-second test timeout; with the default 5 seconds some typing-heavy tests time out on this machine, and each passes when run alone.
- **Remaining:** Massimo's re-review. Notice files and listing photos use two Azure Blob adapters (`adapters/file_store`, FIX-02's photo store); both stay for Release 1. The backend submit endpoint now checks that every adult has a notice or a non-filing reason (`require_adult_notices`), and the screen keeps Submit disabled until then. Existing databases need `python manage.py seed_rules` for `notice_upload`.

</details>

### US-25 Catch duplicate households

**Story** [#477](https://github.com/B-A-D-R-SL/iris/issues/477) (tasks [#478](https://github.com/B-A-D-R-SL/iris/issues/478), [#479](https://github.com/B-A-D-R-SL/iris/issues/479)) · **Pull request** [#660](https://github.com/B-A-D-R-SL/iris/pull/660) (merged Nov 9) · **Directed by** @VladShteren · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI) helped Vladimir build the duplicate-household search, the submission service with advisory locks, the staff API, translations, a migration, tests and documentation. The approved policy counts suspended files as possible duplicates but not expired ones, and lets active intake workers and admins share non-anonymized walk-in files, with `created_by` kept as provenance only. Approval stays in US-18.

**How we verified it**

- Six concurrency tests use two database connections; the final run passed 1,268 backend tests at 93.94% coverage, including 490 household, RuleSet and configuration tests.
- A 15-person boundary test and tests at a configured limit of 3 and with missing configuration check the shared household-size rule (BR-HH-001).
- Regression tests failed on the original load-test queue and on the old search query; after the fixes, the Linux HTTP test measured 56.71 ms p95 against 500 ms.
- Massimo's [review](https://github.com/B-A-D-R-SL/iris/pull/660#pullrequestreview-5808611664) requested six code changes, including a shared size limit and a recorded submitter; he approved after Vladimir made them.

**Problems found and corrections**

- Massimo found two different household-size limits; draft, submission and serializer checks now share the `household_size` RuleSet value, seeded to 15 including the holder.
- Submissions did not record who submitted; a SUBMITTED event now stores the actor in the same transaction, and outcomes are logged only after commit.
- The benchmark server's 10-connection queue could overflow under the 64-worker driver; the test server now queues 128 connections, with targets unchanged.
- A redundant household ID subquery caused a second table scan and missed the 500 ms CI target; ChatGPT removed it after inspecting query plans.
- A creator-only access change broke the shared access Mark confirmed for US-63; it was reverted after Massimo's [check with Mark](https://github.com/B-A-D-R-SL/iris/pull/660#issuecomment-6730240599).

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/households/`
- `backend/iris/settings/base.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`
- generated API types

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-25 duplicate check and tests (#479, #478)**

- Level: 50% or more AI-generated
- Pull request: [#660](https://github.com/B-A-D-R-SL/iris/pull/660)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): US-25 Duplicate checking and tests (#479, #478)**

- **AI help:** ChatGPT helped build the search, submission service, locks, staff API, translations, migration, tests, and docs.
- **Approved policy:** suspended files count as possible duplicates; files whose `expires_at` is in the past do not. Active intake workers and admins share non-anonymized walk-in files, including another worker's and unassigned files. `created_by` records provenance. Approval stays in US-18.
- **Initial checks:** 803 backend tests passed, with 93.21% coverage. The 120 household tests reached 93.49%, including six tests with two database connections. Domain coverage exceeds 90%. Lint, types, module rules, migration checks, schema generation, eight API-generator tests, and TypeScript checks passed.
- **Fixes:** migration 0004 updates old search keys. Rollback keeps those keys; names and addresses stay unchanged. The API keeps its existing status type name. The development database was not migrated.
- **PR review:** ChatGPT helped split the concurrency test, record submission actors, log outcomes after commit, and add the 15-person boundary test. Draft, submission and serializer checks share the household-size RuleSet; its approved seed default is 15 including the holder, with tests at a configured limit of 3 and for missing configuration (BR-HH-001). A public lock-and-check context keeps the caller's write in the transaction. French status labels follow the glossary.
- **Review checks:** 825 backend tests passed at 93.34% coverage; 142 household tests passed at 94.13%. All six concurrency cases, lint, formatting, typing, module boundaries, migration checks, API generation, eight generator tests, and TypeScript checks passed.
- **RuleSet update:** the full backend suite passed 840 tests at 93.38% coverage. Household and rule tests cover configured limits, missing configuration and idempotent seeding. Existing databases need `python manage.py seed_rules`; existing versions are kept.
- **Policy checks:** 303 household and RuleSet tests passed, including expiry boundaries, suspended candidates and staff permissions. Ruff lint and formatting, type checks for the changed views, queries and services, and diff checks passed.
- **Main integration:** ChatGPT resolved the search, invitation and settings conflicts while keeping the approved household rules. Search excludes anonymized files before counts, pages and audits; resume flags follow the walk-in edit rule. A merge migration joins the search and duplicate-check branches. API types were regenerated.
- **Merge checks:** 1,240 backend tests and 443 frontend tests passed. Ruff, backend/frontend type checks, frontend lint, module boundaries, migration checks, API types and diff checks passed.
- **CI load test:** ChatGPT found that the benchmark server's 10-connection queue could overflow under the 64-worker driver. A Linux regression failed with the original queue. The test server now queues 128 connections; the 100 requests/second and 500 ms p95 targets stay unchanged. Failed assertions include the complete timing report.
- **Load-test checks:** 1,241 backend tests passed with 93.95% coverage. All 16 load-server/client checks passed in a two-CPU Linux container. Ruff, targeted type checks and diff checks passed.
- **Final review fixes:** duplicate advisory locks use a positive, configurable wait limit and restore the caller's timeout after acquisition. A timeout rolls back before returning a generic 503. Missing or invalid size rules use the same translated response and a privacy-safe log event. Tests now use real deactivated sessions and verify transaction boundaries without Django's test wrapper. Staff access tests are grouped in `test_api.py`; repeated duplicate cases were removed.
- **Final checks:** 1,268 backend tests passed with 93.94% coverage, including 490 household, RuleSet and configuration tests. Ruff, backend/frontend type checks, module boundaries, migration checks, API drift checks, eight generator tests and diff checks passed.
- **Access-test follow-up:** ChatGPT split the API, query and service tests by operation, keeping all 64 staff-access cases. All 85 access tests and 1,268 backend tests passed; coverage stayed at 93.94%. Ruff, complexity checks, mypy and diff checks passed. The PR description and verified issue checkboxes were updated.
- **Search-load follow-up:** after CI exceeded the 500 ms p95 target, ChatGPT inspected query plans and removed a redundant household ID subquery that caused a second table scan. A regression failed on the old query and passed on the direct predicate. All 85 focused search tests passed. The two-CPU Linux HTTP tests passed at the unchanged 100 requests/second and 500 ms limits (56.71 ms p95); Ruff, mypy, module boundaries and diff checks passed.
- **Shared-access restoration:** following [MassPaol's confirmation with Mark](https://github.com/B-A-D-R-SL/iris/pull/660#issuecomment-6730240599), ChatGPT restored shared staff access in queries, resume permissions, tests and docs. Cross-worker submissions preserve the original creator and record the submitting actor. Anonymized files, inactive accounts and nonstaff roles remain refused. All 1,266 backend tests passed at 93.97% coverage; Ruff, mypy, module boundaries, migration checks, API drift and diff checks passed.

</details>

### US-32 Suspend or reactivate a file

**Story** [#487](https://github.com/B-A-D-R-SL/iris/issues/487) (tasks [#488](https://github.com/B-A-D-R-SL/iris/issues/488), [#489](https://github.com/B-A-D-R-SL/iris/issues/489)) · **Pull request** [#669](https://github.com/B-A-D-R-SL/iris/pull/669) (merged Nov 11) · **Directed by** @VladShteren · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex implemented the admin-only suspend and reactivate endpoints, the atomic cancellation of reserved reservations with stock release, audit actions with reasons, the localized holder email after commit, the staff household actions screen, API types, tests and documentation. Vladimir decided to keep the approval expiry, allow reactivation only before expiry, cancel only `reserved` reservations with `late_cancel=false`, and log email failures without rolling back the status change.

**How we verified it**

- [#669](https://github.com/B-A-D-R-SL/iris/pull/669) reports 31 focused suspension tests and full runs of 1,374 backend and 446 frontend tests, with 95.91% backend line coverage.
- Allow and refuse tests cover suspend and reactivate for every role and for anonymized files, and suspended households are refused by the listings API.
- Reuven [requested changes](https://github.com/B-A-D-R-SL/iris/pull/669#pullrequestreview-5836828840) and Firas [reviewed](https://github.com/B-A-D-R-SL/iris/pull/669#pullrequestreview-5843861041) the transitions, reservation release, permissions, notifications, screen and tests before merge.

**Problems found and corrections**

- Reuven [found](https://github.com/B-A-D-R-SL/iris/pull/669#discussion_r4521188939) that releasing units in reservation order could deadlock two suspensions; units are now released in sorted listing-ID order (`bf2f684`).
- Reuven [asked](https://github.com/B-A-D-R-SL/iris/pull/669#discussion_r4521229941) why the sensitive-reason filter had only English words; it now covers French terms, with regression tests.
- CodeRabbit's 12 later findings were addressed in `465eecf`, including queued mail delivery, privacy and RuleSet enforcement, and failure-path tests.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-04.32.2 Suspend service and buttons and T-04.32.1 tests (#489, #488; US-32)**

- **What the AI produced:** Codex implemented the admin-only suspend/reactivate endpoints, atomic cancellation of reserved reservations with stock release, audit actions and reasons, localized post-commit holder email, the staff household actions screen, API types, tests and documentation.
- **Owner's decisions:** preserve the approval expiry; reactivate only before expiry; cancel only `reserved` reservations with `late_cancel=false`; allow counter-only files without email to change status; log email delivery failures without rolling back; keep the design within existing services and adapters.
- **Verification:** focused household and audit backend tests, frontend component tests, Ruff, mypy, import-linter, migration checks, TypeScript, ESLint and Prettier. Full frontend tests pass except the existing usability preview tests when sandbox networking forbids their local listener; they are rerun outside that restriction.

</details>

### US-36 Browse listings

**Story** [#504](https://github.com/B-A-D-R-SL/iris/issues/504) (tasks [#505](https://github.com/B-A-D-R-SL/iris/issues/505), [#507](https://github.com/B-A-D-R-SL/iris/issues/507)) · **Pull request** [#685](https://github.com/B-A-D-R-SL/iris/pull/685) (merged Nov 11) · **Directed by** @Anthony4044 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic), under Anthony's direction, built the household browse screen (`/listings`, with filter chips, bottom sheets, cards and empty states) and the listing detail screen from the Figma H1 frames, the listings client, Montreal-time formatting, French and English text, and 33 tests. Anthony decided on no backend change, reusing the browse card for the detail screen until `GET /api/listings/{id}/` exists, leaving reserving to US-41, and scoping the H1 colours to these two screens.

**How we verified it**

- The 33 new tests pass with the rest of the frontend suite (502 tests), at about 97% line coverage of the new code.
- Axe checks cover the list, no-result, not-approved and detail states; TypeScript, ESLint and Prettier passed.
- Screenshots in Edge emulating a 360 x 800 phone showed no screen wider than 360 px, and Anthony reviewed the code and checked the screens in the preview.

**Problems found and corrections**

- New `listing.*` keys would have replaced the store's keys under FIX-10's shallow merge; they moved under `household.browse` and `household.listingDetail`.
- Server errors were first retried with back-off, delaying the error screen by seconds; a server answer now shows at once, and only lost connections retry.
- Running Prettier on whole folders converted teammates' line endings; those files were restored, leaving only the intended changes.
- Mark's [test](https://github.com/B-A-D-R-SL/iris/pull/685#issuecomment-6807373748) found listing photos cropped from the top; Anthony fixed it in `08a4fa3`, and Mark confirmed the fix.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/household/` (`pages/{Listings,ListingDetail}.tsx` and their CSS and tests
- `components/`
- `browseFilters.ts`
- `listingFormat.ts`
- `useListingText.ts`
- `household.module.css`
- tests)
- `frontend/src/features/listings/browse.ts` and its tests
- `frontend/src/app/App.tsx`
- `frontend/src/shared/i18n/{fr,en}/household.json`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-05.36.3 Browse and detail screens (#507) and T-05.36.1 tests (#505)**

- Level: 50% or more AI-generated
- Pull request: Not yet opened (`US-36-browse-and-detail-screens` branch)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-05.36.3 Browse and detail screens and T-05.36.1 tests (#507, #505; US-36)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: the household browse screen (`/listings`: today, category and store filter chips with bottom sheets, cards, 20 more on request, the not-approved and no-result states) and the listing detail screen (`/listings/:id`), built from the Figma H1 "Find and reserve" frames; the client for `GET /api/listings/`; Montreal-time formatting of pickup windows and dates; French and English texts; 33 tests.
- **Owner's decisions:** no backend change: the detail screen reuses the browse card (description, total quantity, maximum per household and pickup instructions wait for the planned `GET /api/listings/{id}/`), and a link opened directly finds its card in the browse pages; reserving is left to US-41; the store filter offers the stores of the listings loaded so far, as households have no store list; the H1 mockup colours apply to these two screens only, through scoped CSS variables, while the rest of the app keeps SET-16's grayscale theme.
- **How we verified it:** the 33 new tests pass with the rest of the frontend suite (502 tests) (about 97% line coverage of the new code), with axe checks on the list, the no-result, the not-approved and the detail states; TypeScript, ESLint and Prettier pass. The screens were screenshotted in Edge emulating a 360 x 800 phone: list, detail, category sheet, active filters and no results, none wider than 360 px. Anthony reviewed the code and checked the screens himself in the preview.
- **Problems found and corrections:**
  - The translation files are now merged with a shallow spread (FIX-10), so new `listing.*` keys in `household.json` would have replaced the store's `listing.*` keys; the new keys are under `household.browse` and `household.listingDetail` instead.
  - Server errors were first retried with back-off, which delayed the error screen by seconds; a server answer now shows at once with « Réessayer », and only a lost connection is retried.
  - Running Prettier on whole folders converted the line endings of teammates' files; those files were restored, leaving only the intended changes.

</details>

### US-41 Reserve a unit

**Story** [#513](https://github.com/B-A-D-R-SL/iris/issues/513) (tasks [#514](https://github.com/B-A-D-R-SL/iris/issues/514), [#515](https://github.com/B-A-D-R-SL/iris/issues/515), [#516](https://github.com/B-A-D-R-SL/iris/issues/516), [#517](https://github.com/B-A-D-R-SL/iris/issues/517)) · **Pull request** [#691](https://github.com/B-A-D-R-SL/iris/pull/691) (merged Nov 14) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) built, from a plan Ryan reviewed and decided first, the reservation model changes, pickup-code and limit rules, a single conditional `take_units` update, the household lock, the `reserve` service and `POST /api/reservations/`, the Reserve button and confirmation, translations, tests and docs. Ryan decided that the per-household maximum counts across live reservations, that the household row is locked while reserving, that pickup codes stay at six characters, and that ended pickups cannot be reserved.

**How we verified it**

- 104 new backend tests cover every refusal of `reserve()` with nothing changed afterwards, and the API for every role and each refusal in French and English.
- Three PostgreSQL thread tests show 20 households get exactly 5 reservations for 5 units, and they fail when `take_units` is replaced by a read-then-save version.
- The backend passed 1,187 tests at 95% coverage and the frontend 454 tests, 11 new with axe checks; rendered pages were compared with the Figma frames.
- Leon's [peer review](https://github.com/B-A-D-R-SL/iris/pull/691#issuecomment-6844276596) found two issues, both confirmed and fixed with tests that fail on the old code.

**Problems found and corrections**

- The AI first recommended reading the pickup-code length from a setting; after Ryan asked what the design documents say, it corrected this to a fixed six characters.
- The AI's fix for clearing the refusal notice reset the request on any quantity change, allowing a second reservation; the stepper is now disabled while a request is out.
- `reserve()` read the clock before waiting for the household lock, so a waiting request could pass an expiry or pickup end; the clock is now read after the lock.
- A lost race always said "sold out"; `reserve()` now rereads the listing and answers "not enough units" or "not available" when that is the case.
- The AI first read the wrong Figma frames; the correct H1.4 and H1.5 frames then showed three styling mismatches, all fixed.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/reservations/{models.py,migrations/0002_reservation_timestamps_and_indexes.py,domain/codes.py,domain/limits.py,services.py,api/reserve_views.py,api/reserve_serializers.py,api/urls.py,locale/fr/LC_MESSAGES/,README.md}`
- `backend/modules/reservations/tests/{factories.py,test_reserve_domain.py,test_reservation_model.py,test_reserve_service.py,test_reserve_api.py,test_concurrency.py}`
- `backend/modules/listings/{services.py,queries.py,README.md,tests/test_take_units.py}`
- `backend/modules/households/{services.py,README.md,tests/test_lock_household.py}`
- `frontend/src/features/reservations/` (`api.ts`
- `ReserveButton.tsx`
- `QuantityPicker.tsx` and its CSS
- `quantity.ts`
- `RefusalNotice.tsx` and its CSS
- `refusalMessage.ts`
- `ReservationConfirmation.tsx` and its CSS
- and tests)
- `frontend/src/areas/household/household.module.css`
- `frontend/src/areas/household/pages/{ListingDetail.tsx,ListingDetail.module.css,ListingDetail.test.tsx,ListingDetailReserve.test.tsx,testListings.ts}`
- `backend/modules/rules/{domain/schemas.py,tests/test_schemas.py}`
- `backend/modules/reservations/api/serializers.py`
- `backend/tests/test_endpoint_access.py`
- translations
- regenerated API types
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-41 Reserve a unit (#513: #514, #515, #516, #517)**

- Level: 50% or more AI-generated (generated API declarations and compiled catalog exempt)
- Pull request: Not yet opened (`feat/US-41-reserve-a-unit` branch)

---

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): US-41 Reserve a unit (#513: #514, #515, #516, #517)**

- **Feature or task:** US-41 (#513), a household reserves units of a listing in one tap and gets a 6-character pickup code. Tasks T-06.41.1 tests (#514), T-06.41.2 Reservation model (#515), T-06.41.3 reserve service (#516) and T-06.41.4 Reserve button and confirmation (#517).
- **What the AI produced:** with Claude Code, from a plan Ryan reviewed and decided on first (built on the US-36 branch): the model's `created_at`/`updated_at` and the `(household, status)` and `(status, listing)` indexes with a reversible migration and a factory; the pure rules `reservations/domain/codes.py` and `domain/limits.py`; `listings.services.take_units` (one conditional UPDATE) and `listings.queries.reservable_listing`; `households.services.lock_approved_household`; `reservations.services.reserve`; `POST /api/reservations/` in `api/reserve_views.py` and `api/reserve_serializers.py` with French messages; the `ReserveButton` and `ReservationConfirmation` components with French and English texts; the tests; the regenerated API types; rules BR-RES-006 to BR-RES-010 and the documentation.
- **Owner's decisions:**
  - Build on `user_story/US-36` (PR #659) and reuse its approval check and permission rather than writing new ones.
  - The listing's maximum per household counts in total across the household's live reservations on that listing, not per request.
  - Lock the household's row while reserving, so two phones cannot pass the limit of 3 active reservations together. Acceptance criterion 2 is unchanged: it already covers this, and a concurrency test proves it.
  - The pickup code is fixed at 6 characters: the team pack does not mark it as a setting, the column holds 6 characters, and reading a setting would break every reservation if an admin set more than 6. On November 11 Ryan decided to remove the unused `reservations.pickup_code_length` setting from the rule schema; rule versions already stored keep the old key, which only matters when republishing them.
  - "Pickup not ended" is part of the conditional UPDATE, so an ended listing that the nightly job has not closed yet cannot be reserved.
  - Keep `made_by_type = household` (the pack says `self`; the seed already uses `household`); add both indexes from the pack.
  - The Reserve button is a separate component, mounted on US-36's listing screen once it existed. That screen follows the H1 mockup: refusal notices at the top of the page (4a sold out, 4b limit reached), and the confirmation (step 5) is US-41's, since US-42 (#518) covers only the QR code and the email; it is shown in place for now. "1 réservation active sur 3" and "sur 10" are left out.
- **How we verified it:** 104 new backend tests (pure rules, model constraints, `take_units`, the household lock, every refusal of `reserve()` with nothing changed afterwards, the API for every role, bad input and each refusal in French and English) and 3 concurrency tests with threads on PostgreSQL: 20 households for 5 units give exactly 5 reservations; two phones of one household cannot make a fourth active reservation or pass a listing's maximum. The concurrency tests passed 5 runs in a row, and they fail when `take_units` is temporarily replaced by a read-then-save version (20 reservations for 5 units), so they do catch over-booking. Backend: 1187 tests pass at 95% coverage (`reservations/services.py` and `reserve_views.py` 96%, the new `domain/` files 100%); Ruff, format, mypy, the four import-linter contracts, `makemigrations --check` and reversing the migration pass. Frontend: 454 tests pass (11 new, with axe checks), about 97% line coverage on the new folder; ESLint, TypeScript, Prettier, the build and the API type check pass.
- **Problems found and corrections:**
  - The AI's first explanations of the story were too dense for the owner; they were rewritten in plain language with one example before any decision.
  - The AI first recommended reading the code length from the rule setting; after Ryan asked what the design documents say, it found the pack defines a fixed 6 characters and corrected the advice.
  - US-44 (Firas) already uses BR-RES-001 to BR-RES-005, so these rules start at BR-RES-006. `AuditEvent` only allows the actions `view` and `decision`, so, as in US-44, no audit event is written; the reservation row keeps who made it and when.
  - Test mistakes caught on the first runs: store roles need a store (database constraint); factory objects needed casts for mypy; tests checking "must run inside a transaction" need `transaction=True`, because ordinary tests already run in one.
  - drf-spectacular refused `extend_schema` on the view class with an `operation_id`; it moved to `extend_schema_view(post=...)`.
  - The backend image has no GNU `msgfmt` and this machine has no Python, so the French catalog was compiled with a stdlib script run in the container and read back with `gettext` to check.
  - Locally, the backend container sets `DJANGO_SETTINGS_MODULE=iris.settings.local`, which overrides the test settings and turns off connection reuse, so US-63's connection-reuse test fails there. With `--ds=iris.settings.test`, as in CI, every test passes.
  - Some unchanged frontend tests (posting form, partner application, walk-in) time out under coverage in the local container; they pass alone and in the full run without coverage.
  - Rebasing onto `main` after US-36 and US-44 merged: both stories had filled the same starter files, so `reservations/services.py`, the README and the French catalog were combined by hand; the translations moved into FIX-10's `household.json`; the `.mo` was recompiled. FIX-07's new access test then required the reserve endpoint in its role table.
  - CodeRabbit's size check fails functions over 50 lines: `reserve()` (56) moved its read-only checks into `_check_request`, and `ReserveButton` (61) was split into `QuantityPicker`, `RefusalNotice` and `refusalMessage.ts`. US-36's `ListingDetail` (about 70 lines) was split the same way when the button was added.
  - The refusal-message lookup first used a plain object index, so a code such as `constructor` would have matched a built-in property; it uses `Object.hasOwn`, with a test.
  - Ryan asked for the screens to match Figma (Wireframes, Household > Find and reserve: H1.4 listing 108:1268, H1.5 confirmation 108:1304). The AI first read the store's "S2 · Confirm a pickup" frames instead, which Ryan said was the wrong version; nothing had been changed from them. Read through the Figma MCP, the right frames gave the exact values; the rendered pages were then captured in headless Chrome at 360 × 800 and compared with the frames, and computed styles checked (title 22/28 bold, code 30/38 mono bold with 6 px spacing, `#fef3ea` code box, 48 px green button). That pass found three mismatches, all fixed: the shared stepper drew − and + inside the field (Figma has three boxes, so `QuantityPicker` composes them, keeping the shared accessible names); the check mark was too thick (Tabler scales stroke with size); and the refusal notice scrolled under the sticky app bar. JetBrains Mono, the design's code font, is not bundled; the code falls back to the system monospace font.
  - CodeRabbit's review of #691 found four real issues, each fixed in its own commit with tests that fail on the old code:
    - The confirmation was drawn from the listing query, so a later reload (after a minute, or back in the app) that no longer found the listing (its last unit taken) or failed hid the pickup code; the page now keeps a copy of the listing with the reservation. The AI first said this happened right after reserving; the tests showed the page refreshes the browse list, not the listing query, so it only happens on a later reload, and the explanation was corrected.
    - A lost race always said "sold out"; `reserve()` now reads the listing again and says "not enough units" while some remain, or "not available" if it closed.
    - The refusal notice stayed while the household changed the quantity or retried; it is now cleared.
    - The spelled pickup code used `aria-label` on a paragraph, which ARIA does not allow; it is now visually hidden text.

    Its two failed checks were also fixed: the English refusal-message test now compares exact texts, and the browse tests moved to `tests/browse/` so `test_api.py` is under 500 lines. Ruff rejects fixtures imported by name (F811), so they live in that folder's `conftest.py`. Answered without changes: the hex `--h1-peach` colour and its grey fallback follow US-36's scoped H1 palette; the quantity cap only uses limits the API sends, and the server checks them again; the listing-page styling came from matching Figma.
  - The second review round (CodeRabbit, and leonlolleonlol's peer review) found two more issues, both confirmed and fixed with tests that fail on the old code:
    - The AI's fix for clearing the refusal notice reset the request whenever the quantity changed, even while a request was still out. That dropped the button's loading lock, so a second tap could create a second reservation. The stepper is now disabled while a request is out.
    - `reserve()` read the clock before waiting for the household lock, so a request that waited could pass a file expiry or a pickup end that came meanwhile; the clock is now read after the lock.
- **Remaining:**
  - Choose whether the confirmation keeps its in-place screen or gets its own route; peer review and CI.

</details>

### US-44 Confirm pickup by scan or code

**Story** [#520](https://github.com/B-A-D-R-SL/iris/issues/520) (tasks [#521](https://github.com/B-A-D-R-SL/iris/issues/521), [#522](https://github.com/B-A-D-R-SL/iris/issues/522), [#523](https://github.com/B-A-D-R-SL/iris/issues/523)) · **Pull request** [#684](https://github.com/B-A-D-R-SL/iris/pull/684) (merged Nov 11), [#686](https://github.com/B-A-D-R-SL/iris/pull/686) (merged Nov 13) · **Directed by** @Lemonada10 · **AI tool** Claude Code (Anthropic), with OpenAI Codex for the [#522](https://github.com/B-A-D-R-SL/iris/issues/522) review follow-up · **Level** 50% or more AI-generated

**What AI helped with.** Under Firas's direction, Claude Code (Anthropic) built `lookup_pickup` and `confirm_pickup`, scoped to the staff member's store and protected by a row lock, the two `/api/store/pickups/` endpoints, rules BR-RES-001 to BR-RES-005 and their tests ([#684](https://github.com/B-A-D-R-SL/iris/pull/684)), then the store Confirm screen with camera QR scanning, a typed-code fallback and French and English refusal messages ([#686](https://github.com/B-A-D-R-SL/iris/pull/686)). Firas left late no-show confirmation to US-45. OpenAI Codex wrote a later lock-timing fix.

**How we verified it**

- 963 backend tests passed at 93.6% coverage, including tests for every role and refusal and six simultaneous confirmations where only one succeeds.
- Three regression cases for a lock wait crossing the pickup deadline failed on the original code and passed after the Codex fix.
- Screen unit tests cover typed lookup, review, confirm, each refusal and a denied camera with the scanner mocked; [#686](https://github.com/B-A-D-R-SL/iris/pull/686) also describes manual desktop and phone tests.
- Mark [reviewed](https://github.com/B-A-D-R-SL/iris/pull/684#pullrequestreview-5865627369) the store permissions, duplicate confirmations and window checks, and all 269 tests he ran passed.

**Problems found and corrections**

- Pickup codes are unique per listing, not per store, so one code could match two live reservations; the lookup now refuses that case (BR-RES-004).
- Anthony [found](https://github.com/B-A-D-R-SL/iris/pull/684#discussion_r4543496927) the pickup views overrode the project's authentication, answering signed-out callers with 403 instead of 401; the override was removed and tests updated.
- Mark's [review](https://github.com/B-A-D-R-SL/iris/pull/686#discussion_r4545422307) found three screen bugs, including a pasted spaced code losing its last character; Mark confirmed the changes were applied.
- Confirmation read the clock before taking the reservation lock, so a wait could cross the pickup deadline; the read now happens after the lock.
- Seeded codes such as `000001` use characters outside the wireframe's alphabet, so the lookup checks only length and letters or digits.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/store/pages/{Confirm,ConfirmSteps,useConfirmPickup,usePickupClock,confirmCode,confirmFormat,confirmFacts,confirmMessages}.*`
- `frontend/src/areas/store/components/PickupScanner.*`
- `frontend/src/features/reservations/pickupApi.ts` and tests
- `frontend/src/app/App.tsx`
- `frontend/src/shared/{i18n/{en,fr}/household.json,logger.ts}`
- `frontend/{package.json,vite.config.ts}`
- `frontend/pnpm-lock.yaml`
- `backend/iris/settings/local.py`
- `docker-compose.yml`
- `.env.example`
- `backend/modules/reservations/{queries.py,services.py,permissions.py,domain/pickup.py,README.md}`
- `backend/modules/reservations/api/{pickup_serializers,pickup_views,store_permissions,store_urls}.py`
- `backend/modules/reservations/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/reservations/tests/{conftest,test_pickup_domain,test_pickup_service,test_pickup_api}.py`
- `backend/modules/households/{queries.py,domain/names.py,tests/test_pickup_names.py,README.md}`
- `backend/modules/listings/{queries.py,README.md}`
- `backend/iris/{urls.py,settings/base.py}`
- `backend/pyproject.toml`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`
- `frontend/src/shared/api/generated.d.ts`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: T-06.44.3 Scan screen (#523), part of US-44 (#520)**

- Level: 50% or more AI-generated; lockfile exempt
- Pull request: [#686](https://github.com/B-A-D-R-SL/iris/pull/686)

---

**From the AI_USAGE.md table: T-06.44.2 Confirm pickup service and API, with T-06.44.1 tests (#522, #521)**

- Level: 50% or more AI-generated (compiled catalog `django.mo` and generated API declarations exempt)
- Pull request: Not yet opened (`US-44-confirm-pickup` branch)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-06.44.3 Scan screen (#523)**

- **Firas's direction:** implement the store Confirm screen for US-44 after the pickup API (#522) landed on main: camera scan with `@zxing/browser`, typed-code fallback, review of holder/alternate/quantity, one-tap confirm, and clear refusal messages, without changing backend behaviour or conflicting with main.
- **What the AI produced:** `/store/confirm` wired to `Confirm.tsx`; `PickupScanner` (rear-camera QR decode, safe stop on leave); typed 6-character code path; lookup then confirm clients; French/English copy for every refusal code; unit tests with a mocked scanner (camera-denied still leaves typing working).
- **How we verified it:** frontend unit tests for the screen, code helpers, API client and i18n catalogs; typecheck and lint on the touched files.
- **Problems found and corrections:** the QR payload format (US-42) is still open, so a scan sends the decoded text the same way as a typed code (`{code}`), extracting a six-character token when the payload is longer; late confirmation of a no-show stays US-45.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): T-06.44.2 Confirm pickup service and API, with T-06.44.1 tests (#522, #521)**

- **Firas's direction:** implement #522 with its #521 tests in one pull request, following US-44's acceptance criteria, the "Confirm a pickup" wireframe, the architecture's pickup sequence and the review rules, and stay clear of the open pull requests (#659, #661, #662). The scan screen (#523) and late confirmation of a no-show (US-45) are later work.
- **What the AI produced:** `lookup_pickup` and `confirm_pickup`, scoped to the staff member's store, with a row lock so a pickup is recorded once; the two `/api/store/pickups/` endpoints with the shared error shape and fixed French/English messages; `pickup_listings` in listings and `pickup_names` (first name and last initial) in households; BR-RES-001 to BR-RES-005; tests for every role and every refusal, including six simultaneous confirmations; the API documentation and generated types.
- **How we verified it:** 963 backend tests passed with 93.6% coverage; ruff, mypy, lint-imports (4 contracts kept) and `makemigrations --check` were clean. The OpenAPI schema validated with `--fail-on-warn`. Trial merges against the open pull requests found only documentation, translation-catalog and append-only conflicts.
- **Problems found and corrections:**
  - Pickup codes are unique per listing, not per store, so one code can match two live reservations at the same store. The lookup refuses that case instead of picking one (BR-RES-004), as the architecture's sequence proposes.
  - Seeded codes such as `000001` use characters the wireframe's alphabet leaves out, so the lookup checks only the length and letters/digits, not that alphabet.
  - The docs leave stock on pickup open. Lowering `quantity_reserved` would offer handed-over units again, so confirming leaves stock unchanged (BR-RES-005, marked **Default**). The seed counts only `reserved` rows in `quantity_reserved`; that difference is left for the reservations owner.
  - `AuditEvent` has no pickup action, so no audit row is written; the reservation keeps who and when, and a `pickup_confirmed` log line has no names or codes.
  - The container has no gettext tools, so `django.mo` was compiled with a standard-library script and checked by a test that every refusal message has a French translation.

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): US-44 local review follow-up (#522)**

- **Tool:** OpenAI Codex.
- **Scope:** `backend/modules/reservations/services.py`, `backend/iris/settings/base.py`, `backend/modules/reservations/tests/test_pickup_service.py`, and this entry.
- **Contribution:** 50% or more AI-generated. Moved the confirmation clock read after acquiring the reservation lock, enabled the pickup success logger, and added regression coverage for a lock wait crossing the deadline and for the timestamp saved after a wait. The logging test now uses the project's configured log level.
- **Verification:** The three regression cases failed against the original implementation before the fixes were applied. Changes are local and uncommitted; no pull request or push was made.

</details>

### US-57 Email system and core emails

**Story** [#538](https://github.com/B-A-D-R-SL/iris/issues/538) (tasks [#539](https://github.com/B-A-D-R-SL/iris/issues/539), [#540](https://github.com/B-A-D-R-SL/iris/issues/540), [#541](https://github.com/B-A-D-R-SL/iris/issues/541)) · **Pull request** [#697](https://github.com/B-A-D-R-SL/iris/pull/697) (merged Nov 13) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex, under Leon's direction, built the shared email system: ACS, SMTP/Mailpit and fake mailer adapters, a queued `notifications.send` service with retries and `EmailLog` records, 18 bilingual template families, and household status notices. It routed partner, US-13 approval and rejection, and household emails through the queue. Leon kept the stored partner rejection reason and, after Ammar's review, US-32's validated suspension reason; live Azure delivery was left to SET-17.

**How we verified it**

- A native PostgreSQL, queue, worker and Mailpit run delivered approval, recovery, rejection and four household status emails, each `sent` on its first attempt.
- The inline review fixes passed 735 targeted backend tests, and the CodeRabbit follow-up passed 316 backend tests plus 10 ZAP gate tests, with Ruff, mypy and import contracts clean.
- An earlier full backend run passed 2,159 tests at 95.51% coverage; its only failure, the household-search benchmark, also failed on the unchanged base.
- Ammar [requested changes](https://github.com/B-A-D-R-SL/iris/pull/697#pullrequestreview-5886577453) in three inline comments and [approved](https://github.com/B-A-D-R-SL/iris/pull/697#pullrequestreview-5887153372) after Leon addressed them.

**Problems found and corrections**

- Ammar [found](https://github.com/B-A-D-R-SL/iris/pull/697#discussion_r4559962856) that an email validation error could roll back the business decision; such failures now record a failed `EmailLog` with zero attempts and no job.
- Ammar [noticed](https://github.com/B-A-D-R-SL/iris/pull/697#discussion_r4559962865) the household email dropped the suspension reason; the validated US-32 reason was restored and is escaped once in HTML.
- Unsupported allauth templates raised a `ValueError` that would become a 500 error ([comment](https://github.com/B-A-D-R-SL/iris/pull/697#discussion_r4559962870)); they are now skipped with a static log event.
- Review corrected retry-attempt accounting, removed database access from the async retry callback and filtered raw queue diagnostic records.

<details>
<summary>Files with substantial AI help</summary>

- `backend/adapters/mailer/`
- `backend/modules/notifications/`
- account/store integrations including merged main/US-13 approval
- rejection and reissue
- affected household tests
- rules/audit policy registration
- settings/configuration/tests
- environment examples
- Compose
- preserve the producer-validated US-32 suspension/reactivation reason with a 2
- 000-character queued capture ceiling
- and skip unsupported allauth prefixes with static logging. The CodeRabbit follow-up adds central-reference size justifications
- safe invalid Azure Retry-After diagnostics
- and existing BR-ID traceability in tests (BR-PARTNER-05 for recovery/invitation preflight). The later FIX-17 merge adds CI compatibility through synthetic SMTP/public sender/HTTPS origin configuration and invalid ZAP-report rejection
- preserving runtime guards and upstream verification history. Merging FIX-12 also requires conditional forwarding of supplied blur/focus handlers in `frontend/src/shared/forms/fieldProps.ts`
- preserving invitation password validation; `frontend/src/areas/public/pages/AcceptInvitation.test.tsx` adds the blur regression. [Verification and corrections](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/README.md#pr-verification-and-set-17-handoff) distinguish historical results
- passing targeted checks and the successful native worker/Mailpit rerun from deployed Azure verification owned by SET-17.

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-57 Email system and core emails (#538; tests #539, adapters #540, templates/jobs #541)**

- Level: 50% or more AI-generated (OpenAI Codex; generated migration and lockfile exempt)
- Pull request: [#697](https://github.com/B-A-D-R-SL/iris/pull/697)

</details>

### US-63 Find a household

**Story** [#551](https://github.com/B-A-D-R-SL/iris/issues/551) (tasks [#552](https://github.com/B-A-D-R-SL/iris/issues/552), [#553](https://github.com/B-A-D-R-SL/iris/issues/553), [#554](https://github.com/B-A-D-R-SL/iris/issues/554)) · **Pull request** [#662](https://github.com/B-A-D-R-SL/iris/pull/662) (merged Nov 8) · **Directed by** @markantoun0 · **AI tool** ChatGPT (OpenAI) · **Level** 50% or more AI-generated

**What AI helped with.** ChatGPT (OpenAI), under Mark's direction, built the staff household search API with normalized search columns, indexes and a migration, audit integration, and the French and English search screen with pagination and a typing delay, plus tests, API types and docs. Search covers partial or accented names, email, phone, address and member number. Mark had the backend built before the frontend, required the existing Docker setup to be kept, and reviewed the database connection, backup and migration.

**How we verified it**

- Mark reviewed the implementation, the saved-draft flow, the local database, the search fields and the household and member links himself.
- Automated tests cover role permissions, shared staff access, anonymized-file refusal, read-only queries, API-to-database integration, accents, pagination, migration reversal and audit failure handling.
- Firas's [review](https://github.com/B-A-D-R-SL/iris/pull/662#issuecomment-6714241844) confirmed partial and accented names, a 5,000-household test of the under-one-second goal, and backend-made access decisions.
- The record keeps no coverage or timing numbers for US-63; repeatable commands and thresholds are in the [verification guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/household-search.md).

**Problems found and corrections**

- Broad searches needed normalized search columns and trigram indexes, and healthy database connections are now reused instead of being set up repeatedly.
- Firas [noted](https://github.com/B-A-D-R-SL/iris/pull/662#issuecomment-6714241844) that `asgi.py` overwrote any configured `DATABASE_CONN_MAX_AGE`; settings now disable persistence without rewriting the configured lifetime.
- WSGI startup now validates routes before accepting requests, and test diagnostics use structured logging while the subprocess JSON protocol stays separate.
- Search access is decided by the API, including the frontend screen's access probe, and existing PostgreSQL extensions are reused in their installed schemas.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/households/`
- `backend/modules/audit/{services.py,README.md,tests/test_household_views.py}`
- `backend/iris/{asgi.py,settings/base.py,settings/local.py}`
- `backend/{.env.example,tests/test_backend_config.py}`
- `frontend/src/app/{App,RequireHouseholdSearch}.tsx`
- `frontend/src/areas/staff/pages/Search*`
- `frontend/src/features/households/{searchApi,useHouseholdSearch}*`
- `frontend/src/test/{householdSearch.ts,render.tsx}`
- routes
- translations
- generated API types and search documentation

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: US-63 Household search (#553, #554; tests #552)**

- Level: 50% or more AI-generated; generated migration and API types exempt
- Pull request: [#662](https://github.com/B-A-D-R-SL/iris/pull/662)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): US-63 Household search and tests (#552, #553, #554)**

- **What the AI produced:** under Mark's direction, the staff search API,
  normalized search columns and indexes, migration, audit integration and
  French/English search screen with pagination and a typing delay. Search covers
  partial or accented member names, email, phone, address and member number.
  ChatGPT also helped write tests, generated API types and documentation.
- **Owner's decisions:** Mark requested the backend before the frontend and
  required the existing Docker setup to be preserved. For safety, he reviewed
  the database connection, backup and migration.
- **Verification:** Mark reviewed the implementation, saved-draft flow, local
  database, search fields and household/member links. Automated checks cover role
  permissions, shared staff access, anonymized-file refusal, read-only queries,
  API/database integration, accents, pagination, migration reversal, audit failure
  handling, response validation and search authorization in the frontend. Lint,
  formatting, type checks, module boundaries and migration checks are part of the
  verification workflow. Current test and coverage results belong in CI output;
  this record does not retain numerical performance or coverage snapshots for US-63.
- **Problems found and corrections:** normalized search columns and trigram
  indexes address broad searches, WSGI startup validates routes before accepting
  requests, and healthy database connection reuse avoids repeated connection
  setup. The ASGI entry point identifies its server interface before Django loads
  settings; settings disable persistence without rewriting the configured lifetime.
  Test diagnostics use structured logging; the subprocess JSON protocol remains
  separate. Existing PostgreSQL extensions are reused in their installed schemas.
  Search access is decided by the API, including the frontend screen's access
  probe. Mark confirmed shared staff access and accepted the central AI inventory's
  size. Staging and phone/4G checks remain deployment verification. Repeatable
  commands and thresholds are in the [verification guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/household-search.md).

</details>

## Setup and tooling

### SET-17 Azure staging environment and deploy workflow

**Story** [#408](https://github.com/B-A-D-R-SL/iris/issues/408) · **Pull request** [#700](https://github.com/B-A-D-R-SL/iris/pull/700) (merged Nov 15) · **Directed by** @DaniK1001 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex built the staging release path: a non-root multi-stage release image, staging settings, a locked migrate-and-seed setup command, Gunicorn and Procrastinate supervision, a readiness check, CI that boots the image, and a deploy workflow that stays off until configured. The owner kept it from committing, pushing or creating paid Azure resources, held hosting to the USD 100 six-month budget, and left region choice and live activation as owner actions.

**How we verified it**

- The locally built image ran as UID 10001, migrated and seeded a fresh database, and passed the revision, database, worker, deep-link and static-file smoke checks.
- Real container tests confirmed that a worker death exits 1, SIGTERM exits 0, and missing seed credentials refuse startup.
- Staging, readiness, setup and process tests passed at 98.52% branch coverage; the final repair passed 61 workflow and policy tests, and the last follow-up all 65 script tests.
- Leon [reviewed](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6873988605) the six commits and CodeRabbit's checks, and Leon and Ammar approved the final diff.

**Problems found and corrections**

- Leon [found](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6873988605) the smoke check gave up after about 445 seconds while the guide allows 600; it now uses a 600-second deadline, with five fake-clock regressions.
- SonarCloud flagged a predictable PID file and install-time package scripts; the PID file moved to a private `/run/iris` folder and install scripts were disabled.
- Failed smoke attempts and gate refusals had no structured logs; they now log the event and exception type without messages, URLs or tokens, with four regression tests.
- An interrupted send could be retried blindly; recovery now marks only `SENDING` logs as failed with `delivery_outcome_unknown` before retrying, avoiding duplicate emails.
- The first helper inherited development settings, and an overlapping coverage run collided on a test database; reruns used explicit CI settings and separate databases.

<details>
<summary>Files with substantial AI help</summary>

- Root release `Dockerfile`/`.dockerignore`
- staging settings/routes/views/setup/supervision and tests
- backend server dependencies
- CI/deploy workflows and helper tests
- staging guides and region/cost ADR
- architecture

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-17 Azure staging and deploy workflow (#408)**

- Level: 50% or more AI-generated; lockfile generated
- Pull request: Owner review pending (`setup/SET-17`)

---

**From [ai-usage-set17.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-set17.md): SET-17 PR #700 remaining pre-merge findings (15 November 2026)**

- Checked the pushed `73beac4` against CodeRabbit's retained pre-merge report: the two size findings and five absent-file claims refer to the previous range. CI is 445 lines, architecture is 447, and all five declared files exist in the pushed PR diff.
- Added structured stdlib logging for every failed smoke attempt and deployment-gate refusal. Records include an event, exception type and attempt where applicable; raw exception messages, response bodies, URLs and tokens are excluded. GitHub error annotations remain on stderr, and the 600-second deadline is unchanged. Four logging regressions cover recovered retries, final failures, elapsed deadlines and safe refusal diagnostics; missing-log cases failed before implementation, and all 65 script tests pass after the fix.
- Clarified the existing interrupted-delivery behavior under BR-NOTIF-001, added matching rule tags to real-queue recovery tests and linked the notification README to that rule. Independent review found no blocking issue. The remote CodeRabbit review remains rate-limited; local verification does not claim a new remote pass. No commit, push, Azure change or bot message was performed by Codex.

---

**From [ai-usage-set17.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-set17.md): SET-17 PR #700 merge and size-check repair (15 November 2026)**

- Merged current main while retaining its architecture workflow split and AI history. Moved the release-image CI job unchanged into a reusable workflow; all changed non-generated files remain within 500 lines. Updated architecture and API documentation for pending staging hosting, the Canada East production target, implemented process supervision and public staging readiness.
- Replaced the smoke probe's approximately 445-second retry window with the documented 600-second allowance, limiting requests and retry sleeps by the remaining time. Added five fake-clock regressions covering late readiness, unavailable releases, final sleeps, request timeouts and expired deadlines.
- Verification: 61 workflow/policy tests, Ruff (534 backend files formatted), Linux-target mypy (518 sources), four import contracts, workflow validation with two existing CI shellcheck warnings excluded, independent review, final release image build and live local database/worker/revision/SPA/static smoke passed. The broad frontend run encountered localhost sandbox denials and timeouts; a reduced-worker retry also encountered timeouts. No frontend application source differs from main. Broader backend testing is separate from this focused repair; GitHub CI and CodeRabbit must validate the pushed merge.
- No Azure resources, comments, commits or pushes were made by Codex. Region/subscription selection and live activation remain owner actions; deployment remains disabled by default.

---

**From [ai-usage-set17.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-set17.md): SET-17 staging deployment follow-up (#408)**

- **User direction:** continue Ammar's `setup/SET-17` handover, connect GitHub and prepare deployment without committing/pushing or creating paid Azure resources. Preserve USD 100 for six months; Daniel confirmed on 13 November 2026 that the student PostgreSQL allowance is available for all six months. This is user-reported confirmation; the actual hosting quote and remaining credit still need the owner cost check.
- **Implementation:** one non-root multi-stage release image, built React and WhiteNoise assets, inherited production guards, a staging-only idempotent migration/seed command serialized with a PostgreSQL advisory lock, and coupled Gunicorn/Procrastinate supervision with bounded group shutdown. Readiness checks the release revision, database and worker process; staging refuses unresolved Key Vault reference literals before startup. CI boots the release against isolated PostgreSQL; deployment requires current main's successful push CI, uses public GHCR digest references and scoped Azure OIDC, and remains disabled until explicitly configured. A publish-only bootstrap requires no Azure access.
- **Integration and budget decisions:** merged current main to include US-57's Azure mailer and FIX-04/FIX-05 guards. Preserved Ammar's resource inventory and the Canadian production target; proposed an explicit West US 2 fictional-staging ADR. B1/B1ms fits the proposed USD 15/month allocation only with verified six-month free PostgreSQL compute/storage/backup and a subscription quote. Otherwise hosting stays off. Documented early budget alerts, no paid ACR/slots/scale-out/telemetry, role-assignment owner requirements, vault references, outbound-IP firewall rules, activation checks and rollback limits.
- **Verification:** staging/readiness/setup/process tests passed with 98.52% branch coverage; dependency audit found no known vulnerabilities. The locally built image runs as UID 10001, migrates/seeds a fresh isolated DB, starts both children and passes revision/DB/worker/deep-link/static smoke. Ruff, mypy (431 sources), all four import contracts, 54 policy/deploy unit tests and deployment actionlint passed. The general CI-settings run had 595 passes, three optional skips and one slow-expiry deselection; its strict fresh-process deployment check passed on retry after creating its missing isolated source DB. The module run had 1,881 passes and two skips; its search-load benchmark failed under concurrent local load, passed on an isolated branch retry, and also failed on unchanged main (898.83 ms p95 against 500 ms). No threshold was changed. Final focused staging coverage includes 35 passing cases. Actual container tests confirmed worker death exits 1, SIGTERM exits 0 and missing seed credentials refuse startup; nine changed backend files/lockfiles match the final image byte for byte.
- **Corrections and boundary:** initial helper inherited development settings, and an overlapping coverage run collided on a test DB; reruns use explicit CI settings and distinct isolated DB names. No development database was reset. Azure provisioning, live ACS/photo/proxy checks, actual cost/free-meter evidence, commits and pushes remain owner actions. Local tests do not establish Azure delivery, billing or availability.

---

**From [ai-usage-set17.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-set17.md): SET-17 PR #700 SonarCloud security follow-up (14 November 2026)**

- **Scope and evidence:** the public SonarCloud issues API reported exactly three open PR findings, matching GitHub's three Advanced Security comments: `python:S5443` (predictable PID file in a publicly writable directory), `docker:S6505` (npm install lifecycle scripts) and `docker:S8541` (pip source-package setup scripts). Other CodeRabbit requests are separate from this commit.
- **Changes:** moved worker readiness state into `/run/iris/worker.pid`; the image creates its parent as UID/GID 10001 with mode 0700. Disabled npm/pnpm install lifecycle scripts and limited the uv bootstrap to pip binary wheels. Added CI checks proving the runtime user can write the marker while an unrelated UID cannot forge it, plus a supervisor regression for PID-write permission failure and child cleanup.
- **Verification:** 36 focused tests passed with 98.52% branch coverage across setup/supervision/readiness. Ruff lint/format and mypy for the changed Python files passed. The release image rebuilt React/TypeScript and collected static assets with install scripts disabled. Both exact CI permission checks passed, as did the real release revision/DB/worker/SPA/JS/admin-CSS smoke and CI workflow syntax validation. Detailed evidence and owner commands are in the PR #700 local validation handoff. SonarCloud's remote result requires the owner's commit/push and a new analysis; no alert was dismissed and no commit, push or Azure change was performed by Codex.

---

**From [ai-usage-set17.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-set17.md): SET-17 PR #700 CodeRabbit follow-up (14 November 2026)**

- **Scope:** addressed six inline findings, setup-event logging and the additional translation note; preserved the prior Sonar fixes and main-only deployment controls. Smoke fetches every referenced JS/CSS asset. Public readiness is documented. The guide creates the `iris` database explicitly and explains the deployment identity's indirect runtime-secret access and required repository/environment protections.
- **Startup:** PID 1 installs TERM/INT handling before setup, forwards cancellation to its process group, waits for database cleanup and never starts web/worker processes after cancellation. Setup logs fixed start/migration/seed/completion/failure events and sanitizes dependency failures. Registry-safe lazy gettext and compiled English/French catalogs support `IRIS_OPERATOR_LANGUAGE` before Django initializes.
- **Recovery decision:** registered periodic heartbeat-based recovery through Iris task discovery. The notification service changes only interrupted SENDING logs to FAILED/`delivery_outcome_unknown` before native retry, avoiding blind duplicate sends; SENT/FAILED remain terminal and pending/retrying mail retains normal delivery. Legacy untracked mail is failed conservatively. Other stalled jobs retry normally; live-heartbeat jobs are untouched. Queue failures expose only static diagnostics.
- **Validation:** 358 related staging/notification/account/store tests passed with warnings treated as errors and 96.45% scoped branch coverage; 15 recovery tests passed after four additional malformed-payload/maintenance cases. All 56 policy/deployment tests, Ruff lint/format (457 files), mypy (434 sources), four import contracts, migration drift and Django checks passed. The release image built and passed full asset/readiness smoke; recovery registration was verified in the image. A real container stopped while setup waited on a held PostgreSQL advisory lock: exit 0, a cancellation event and no web/worker startup. The final handoff records verification boundaries. No Azure changes, comments, commits or pushes were made by Codex.

</details>

### SET-31 Project wiki: professional and context pages

**Story** [#590](https://github.com/B-A-D-R-SL/iris/issues/590) · **Pull request** [#620](https://github.com/B-A-D-R-SL/iris/pull/620) (closed without merging; the pages were published in the wiki on November 17, 2026) · **Directed by** @Reuven01 · **AI tool** ChatGPT (OpenAI), OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Pull request [#620](https://github.com/B-A-D-R-SL/iris/pull/620) was closed without merging on November 17, 2026; @ammarranko published the pages directly in the wiki (commits `8b71daa`, `f81bc88`). This entry covers the drafts made in #620. Reuven selected [#590](https://github.com/B-A-D-R-SL/iris/issues/590) and directed the work around the team's existing requirements, documentation and wiki. ChatGPT (OpenAI) and OpenAI Codex organized, expanded and polished that material across five wiki page drafts, drafted new prose, and proposed an illustrative consultant-cost model and risk follow-ups for review. The project ideas, scope, privacy commitments and policy decisions came from the team.

**How we verified it**

- The drafts were compared with the repository and the existing wiki, and legal and funding claims were checked against official CAI, Quebec legislation and Microsoft references.
- One-off checks passed for seven Markdown files, five pending review records, 68 links, table structures, and the cost model's totals and sensitivity cases; `git diff --check` passed.
- Human review and stakeholder confirmation were not yet recorded; teammate reviews, wiki publication and issue closure remain pending on the open pull request.

**Problems found and corrections**

- The USD 35 to 50 per month cloud figure was kept as an unverified planning estimate rather than presented as a current quote.
- The Canada-only project policy was separated from the legal rules for processing data outside Quebec.
- Consultant hours and rates were marked as illustrative, and an inconsistent privacy-officer spelling was flagged for confirmation.

<details>
<summary>Files with substantial AI help</summary>

- `docs/wiki/` (five page drafts and review/publishing guide)
- `docs/README.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-31 Professional and context wiki pages (#590)**

- Level: 50% or more AI-generated
- Pull request: This change (`SET-31-project-wiki-professional-and-context-pages`)

---

**Entry proposed in open PR #620**

- **Project ideas and direction:** The underlying project ideas, scope,
  architecture, privacy commitments and stakeholder priorities came from the
  team's existing requirements, documentation and wiki. Reuven selected #590
  and directed the work around those established materials.
- **AI assistance — refinement and polishing:** ChatGPT/Codex helped organize,
  expand, refine and polish the presentation of that material across the five
  pages, improving wording, consistency, source references and explicit
  assumptions. AI also drafted new prose and proposed the illustrative
  consultant-cost model and risk follow-up details for review. The generation
  disclosure describes that writing contribution; it does not attribute the
  original project idea or policy decisions to AI.
- **Review status:** Human review and stakeholder confirmations have not yet
  been recorded. The repository keeps wiki-ready Markdown and publication
  instructions.
- **Verification:** Compared the drafts with the current repository and existing
  wiki; checked official CAI, Quebec legislation and Microsoft references for
  legal and funding claims. One-off checks passed for seven Markdown files,
  five pending review records, 68 links, table structures and the cost model's
  totals, sensitivity cases and annualized cloud figures. `git diff --check`
  passed. Application tests were not run for this documentation-only change.
- **Corrections and limits:** Preserved the original USD 35–50/month cloud figure
  as an unverified planning estimate rather than a current quote. Separated the
  Canada-only project policy from the legal rules for processing outside Quebec.
  Marked consultant hours/rates as illustrative, retained funding evidence from
  #591, and flagged inconsistent privacy-officer spelling for confirmation.
  Teammate reviews, wiki publication and issue closure remain pending.

</details>

### SET-33 Colour prototypes for every Release 1 screen

**Story** [#651](https://github.com/B-A-D-R-SL/iris/issues/651) · **Pull request** [#668](https://github.com/B-A-D-R-SL/iris/pull/668) (merged Nov 9) · **Directed by** @Lemonada10 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Under Firas's direction, Claude Code (Anthropic) renamed and restored the mockup exports under `docs/03-design/mockups/` and wrote the Theme section of `docs/guides/design-system.md`: the token table, status colour map, colour rules and Foundations link. Firas kept the Step 4 file names so existing links still work, had the later-release grayscale exports restored, and kept the wiki and pull request himself. Firas and Anthony made the coloured mockups in Figma.

**How we verified it**

- The mockups folder was checked against the Step 4 file list, and the later-release PNGs were checked to match `HEAD`.
- The Theme hex values and Mantine shade names were checked against the Foundations export.
- No automated tests apply, as [#668](https://github.com/B-A-D-R-SL/iris/pull/668) changes only documentation and Figma exports.

**Problems found and corrections**

- The first exports used Figma page names such as `W4 · …`; the coloured files were copied onto the Step 4 names and the Figma-named copies removed.

<details>
<summary>Files with substantial AI help</summary>

- `docs/03-design/mockups/` (Release 1 coloured exports under the existing names
- plus `Foundations.png` and the new-screen PNGs)
- `docs/guides/design-system.md` (Theme tokens and status map)

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-33 Colour prototypes and design docs (#651)**

- Level: 50% or more AI-generated for the Theme documentation; mockup PNGs are Figma exports
- Pull request: [#668](https://github.com/B-A-D-R-SL/iris/pull/668)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): SET-33 Colour prototypes and design docs (#651)**

- **Firas's direction:** keep the Step 4 repository file names so existing links still work, restore later-release grayscale exports, and replace the Theme section in `design-system.md` with the Foundations token table and status map. The wiki and the pull request stay with Firas.
- **What the AI produced:** the renames and restores under `docs/03-design/mockups/`, and the Theme section (token table, status colour map, colour rules, Foundations link).
- **How we verified it:** the mockups folder matches the Step 4 file list; later-release PNGs match `HEAD`; the Theme hex values and Mantine shade names match the Foundations export.
- **Problems found and corrections:** the first exports used Figma page names (`W4 · …`, `S2 · …`). Step 4 needs the old names (`Staff Review-partnership-application.png`, `Store - Confirm a pickup.png`, …), so the coloured files were copied onto those names and the Figma-named copies were removed.

</details>

### SET-34 Apply the colour palette in the app

**Story** [#652](https://github.com/B-A-D-R-SL/iris/issues/652) (tasks [#653](https://github.com/B-A-D-R-SL/iris/issues/653), [#654](https://github.com/B-A-D-R-SL/iris/issues/654)) · **Pull request** [#671](https://github.com/B-A-D-R-SL/iris/pull/671) (merged Nov 11) · **Directed by** @Reuven01 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex, under Reuven's direction, added colour tokens and Mantine aliases, bilingual status badges with shared notice icons, semantic colours across the built screens, accessible control and hover states, WCAG contrast tests and review rule 11. Reuven first allowed placeholder colours, then had the work integrated with SET-33's Foundations palette once it merged; all 70 palette shades match the export.

**How we verified it**

- Contrast tests cover all semantic pairs, primary button states, destructive text and placeholders; badge tests cover every status in both languages, unknown values and axe.
- After the main merge, all 610 frontend tests passed across 33 files at 95.09% line coverage, with TypeScript, lint, formatting and the build.
- Browser checks covered 76 French and English before-and-after captures at 360 px, and staff screens at 1024 px, with no page errors or horizontal overflow.
- Ammar's [review](https://github.com/B-A-D-R-SL/iris/pull/671#pullrequestreview-5851542659) found broken hover states and duplicated status labels; Reuven fixed them in `f3c4d7e`, and Ammar approved.

**Problems found and corrections**

- Ammar [found](https://github.com/B-A-D-R-SL/iris/pull/671#discussion_r4532208037) that hover was lost on filled, light and default buttons; each tone got a distinct hover token, and light-hover text meets 4.5:1.
- Household status labels existed twice; the old `household.status.*` keys and label map were removed, and search validates against the shared status map.
- The global theme changes touched screens outside the pull request; a complete route and override inventory was added at Ammar's request.
- A tone-key cast was replaced with a type guard, and success and warning contrast checks on the page surface were added after CodeRabbit's review.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): SET-34 Colour tokens and status badge (#652, #653, #654)**

- **Tool and level:** Codex (OpenAI), 50% or more AI-generated.
- **Developer direction:** Reuven requested SET-34 from current `main`, initially
  authorized placeholder colours, then requested integration and completion after
  SET-33 merged. The working branch is `SET-34-apply-colour-palette-and-status-badges`.
- **What changed:** colour tokens and Mantine aliases; bilingual status badges with
  generated enum coverage where available, shared notice icons and scoped unknown-status
  logging; semantic colours across built screens, including the newly merged household
  search; accessible control boundaries, inline errors, destructive actions, selected
  controls and primary hover/pressed states; WCAG contrast tests and review rule 11.
- **SET-33 integration (November 9, 2026):** PR #668 merged at `fd73186` and closed #651.
  The earlier #664 draft was not the delivery. Existing local work was backed up before
  fast-forwarding to `origin/main`; the design guide conflict was resolved by keeping
  SET-33's token/status tables and adding the implementation guidance. All 70 original
  palette shades match the Foundations export's swatches exactly. Neutral status,
  input-border, placeholder, hover and pressed values come from its component-token note.
  The decorative border is kept separate from the accessible input border.
- **Verification:** 529 frontend tests passed across 32 files, with 94.72% line coverage.
  TypeScript, ESLint, Prettier, production build and the required colour-literal scans
  passed. Contrast checks include all semantic pairs, primary button states, destructive
  text, placeholders, both control backgrounds, and black/white/self edge cases. Badge
  tests cover every status in both languages, hidden icons, unknown/inherited-property
  values, logging and axe; search integration checks success/danger badges.
- **Browser review:** 76 French/English before-and-after captures at 360 px and staff
  also at 1024 px, using fictional responses and no backend writes. No page errors or
  page-level horizontal overflow; status labels do not clip. Primary normal/hover/pressed
  colours passed live computed-style checks. Existing business flows/layouts were retained.
  The evidence and available-prototype comparisons are in the local SET-34 handoff report.
- **Pull request:** [#671](https://github.com/B-A-D-R-SL/iris/pull/671).
- **Delivery:** screenshot evidence is committed under
  `docs/03-design/verification/SET-34/`. CI, CodeRabbit, teammate review, merge and the
  post-merge team announcement remain tracked in the pull request; local checks do not
  substitute for those external steps.

- **Review follow-up:** added success/warning contrast checks on the page surface,
  clarified the neutral-token reference and replaced the tone-key cast with a type guard.
  Added function documentation and split the enlarged test suites. Historical verification
  entries moved into two linked files below 500 lines, retaining root feature anchors;
  historical wording is unchanged and one relative link was adjusted for its new folder.
  The pre-existing category-page/table structure remains intact for this colour task.

- **Main integration:** retained main's split translation catalogs and all translation-file
  checks, moving shared status labels into each language's common catalog and removing
  the obsolete monolithic catalogs. Adapted the new household suspension detail screen
  to shared status badges/notices and semantic action colours, preserving its server-led
  permissions and transitions. Retained both logger event sets and all main AI records.
  Merge verification: all 610 frontend tests pass across 33 files, with 95.09% line
  coverage. TypeScript, lint, formatting and production build pass. Main translation
  values and all 50 AI verification entries were checked for preservation.
- **Ammar review follow-up:** removed the duplicate household/category status labels and
  the household label map; search now validates the shared status map against both API
  status types. Added filled/light/default hover tokens and contrasting light-hover text,
  keeping all 70 Foundations swatches unchanged. Added a complete route/override inventory,
  supplemental fictional-data browser captures, and regression/contrast coverage.
  Verification: 578 frontend tests pass (94.72% line coverage), plus TypeScript, lint,
  formatting and production build. Browser checks cover 32 route captures, two control
  matrices and 42 hover measurements, with no page errors/overflow. Disabled controls
  stay unchanged; filled/light hover text meets 4.5:1. No GitHub review reply was posted.

AI-assisted files for this entry:

- `frontend/src/areas/staff/pages/Household.tsx`
- `frontend/src/areas/staff/pages/Household.test.tsx`
- `frontend/src/shared/i18n/en/common.json`
- `frontend/src/shared/i18n/en/household.json`
- `frontend/src/shared/i18n/fr/common.json`
- `frontend/src/shared/i18n/fr/household.json`

- `frontend/src/features/households/searchApi.test.ts`
- `frontend/src/features/households/searchApi.ts`
- `docs/03-design/verification/SET-34/ammar-review.zip`
- `docs/03-design/verification/SET-34/affected-screens.md`
- `AI_USAGE.md`
- `docs/03-design/verification/SET-34/README.md`
- `docs/03-design/verification/SET-34/categories-before-after.png`
- `docs/03-design/verification/SET-34/screenshots.zip`
- `docs/03-design/verification/SET-34/sign-in-validation-before-after.png`
- `docs/05-process/ai-usage-verification-1.md`
- `docs/05-process/ai-usage-verification-2.md`
- `docs/05-process/review-rules.md`
- `docs/guides/design-system.md`
- `frontend/src/app/contrast.test.ts`
- `frontend/src/app/contrast.ts`
- `frontend/src/app/layouts/Wordmark.tsx`
- `frontend/src/app/layouts/layouts.module.css`
- `frontend/src/app/theme.module.css`
- `frontend/src/app/theme.test.tsx`
- `frontend/src/app/theme.ts`
- `frontend/src/app/tokens.ts`
- `frontend/src/areas/public/pages/PartnerApply.tsx`
- `frontend/src/areas/staff/pages/Search.module.css`
- `frontend/src/areas/staff/pages/Search.test.tsx`
- `frontend/src/areas/staff/pages/SearchResults.tsx`
- `frontend/src/areas/staff/pages/WalkIn/DraftSaved.tsx`
- `frontend/src/areas/staff/pages/WalkIn/MembersStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/ReviewStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.module.css`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.tsx`
- `frontend/src/areas/store/components/CategoryPicker.tsx`
- `frontend/src/areas/store/pages/NewListing.tsx`
- `frontend/src/features/categories/CategoriesPage.tsx`
- `frontend/src/shared/auth/SignOutButton.tsx`
- `frontend/src/shared/forms/FileUpload.tsx`
- `frontend/src/shared/forms/fields.module.css`
- `frontend/src/shared/logger.test.ts`
- `frontend/src/shared/logger.ts`
- `frontend/src/shared/ui/EmptyState.tsx`
- `frontend/src/shared/ui/ErrorState.tsx`
- `frontend/src/shared/ui/LoadingState.tsx`
- `frontend/src/shared/ui/Notice.module.css`
- `frontend/src/shared/ui/Notice.tsx`
- `frontend/src/shared/ui/StatusBadge.test.tsx`
- `frontend/src/shared/ui/StatusBadge.tsx`
- `frontend/src/shared/ui/index.ts`
- `frontend/src/shared/ui/statusTones.ts`
- `frontend/src/shared/ui/toneIcons.ts`
- `frontend/src/test/i18n.test.ts`
- `frontend/src/test/render.tsx`

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): SET-34 Colour tokens and status badge (#652, #653, #654)**

Detailed colour implementation, review history, changed-file declarations and
verification evidence are preserved in
[the historical verification ledger](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md#set-34-colour-tokens-and-status-badge-652-653-654).

</details>

### SET-35 create-pr skill for opening pull requests

**Story** [#692](https://github.com/B-A-D-R-SL/iris/issues/692) · **Pull request** [#693](https://github.com/B-A-D-R-SL/iris/pull/693) (merged Nov 14) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) generated the `create-pr` skill (`.claude/skills/create-pr/SKILL.md`), its `scripts/check_pr.py` helper that runs the pull request policy check on the local diff before pushing, and the guide `docs/guides/create-pr.md`. Ryan decided what the skill had to do, its behaviour, restrictions and limitations, and tested it.

**How we verified it**

- [#693](https://github.com/B-A-D-R-SL/iris/pull/693) was opened with the skill itself, and `check_pr.py` passed on its title and description before the push.
- `gh pr view` confirmed the pull request got its assignee, milestone and Project Iris, as the skill describes.
- Massimo's [review](https://github.com/B-A-D-R-SL/iris/pull/693#pullrequestreview-5886400294) requested five changes; Ryan addressed all five in `c21866a` before Massimo approved.

**Problems found and corrections**

- The first `gh pr create` failed because the project was passed as "Iris" instead of "Project Iris"; the retry opened the pull request.
- Two story requirements were not implemented (repeating answers in one line, checking for an open PR); they were removed from [#692](https://github.com/B-A-D-R-SL/iris/issues/692) rather than claimed as done.
- Massimo found the guide claimed the full run matched CI while it skipped the production `check --deploy` and `pnpm test:api`; it now lists what is left to CI.
- The guide still listed an existing-PR check that had been dropped; it now says `gh pr create` fails after the push instead.

<details>
<summary>Files with substantial AI help</summary>

- `.claude/skills/create-pr/{SKILL.md,scripts/check_pr.py}`
- `docs/guides/create-pr.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: SET-35 create-pr skill for opening pull requests (#692)**

- Level: 50% or more AI-generated
- Pull request: [#693](https://github.com/B-A-D-R-SL/iris/pull/693)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): SET-35 create-pr skill for opening pull requests (#692)**

- **What the AI produced:** Claude Code generated the skill: `.claude/skills/create-pr/SKILL.md`, `scripts/check_pr.py` and the guide `docs/guides/create-pr.md`.
- **Owner's decisions:** Ryan decided what the skill had to do, its behaviour, and its restrictions and limitations, and tested the skill.
- **How we verified it:** PR #693 was opened with the skill itself. `check_pr.py` passed on its title and description before the push, and the PR got its assignee, milestone and Project Iris as the skill describes (checked with `gh pr view`).
- **Problems found and corrections:** the first `gh pr create` failed because the project was passed as "Iris" instead of its full title, "Project Iris"; the PR was opened on the retry. Checking the story against the skill showed two requirements were not implemented (repeating the command's answers back in one line, and checking for an already open PR before pushing); they were removed from #692 rather than claimed as done.

</details>

### SET-36 Move the AI usage record to the wiki

**Story** [#718](https://github.com/B-A-D-R-SL/iris/issues/718) · **Pull request** [#719](https://github.com/B-A-D-R-SL/iris/pull/719) (merged Nov 15) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) moved the AI usage record from `AI_USAGE.md` and `docs/05-process/` to these wiki pages, wrote the short summary for each entry, turned `AI_USAGE.md` into a pointer, added instructions for AI assistants, and wrote the PR policy check that refuses AI usage files in the repository, with its tests. Massimo chose the structure (a main page plus one page per iteration), kept the pointer file, and decided the corrections to the moved records.

**How we verified it**

- Seven `AiUsageRecordTests` in `.github/scripts/test_pr_policy.py` cover edits, deletion, new and renamed AI usage files, and look-alike names that must pass; all 72 script tests and Ruff passed.
- The published pages were downloaded and checked: all 60 summary-table links reach their entries, and the whole Iteration 4 page renders.
- Spot checks compared the new summaries with their original records, which stay collapsed under each entry.

**Problems found and corrections**

- FIX-07's record held US-35's corrections, and FIX-07's own review corrections sat under US-18; both were put back with the right feature.
- Nine entries had no recorded tool and FIX-04 named the wrong one; Massimo set the tools, and Vlad was added as co-owner of US-01, US-16 and US-62 from the issue assignments and commits.
- The local policy run failed on this PR's own pointer change; GitHub runs `main`'s copy of the check, which passes, so this is the one intended exception.

<details>
<summary>Files with substantial AI help</summary>

- `AI_USAGE.md`
- `AGENTS.md`
- `CLAUDE.md`
- `.github/copilot-instructions.md`
- `.github/pull_request_template.md`
- `.github/scripts/{pr_policy,test_pr_policy}.py`
- `.claude/skills/create-pr/SKILL.md`
- `docs/02-requirements/business-rules.md`, `docs/guides/{azure-staging,container-hardening}.md`
- The wiki pages AI Usage and Iteration 1 to 5 – AI Usage

</details>

## Fixes

### FIX-01 Listing posting refactor and failure logging

**Story** [#627](https://github.com/B-A-D-R-SL/iris/issues/627) · **Pull request** [#699](https://github.com/B-A-D-R-SL/iris/pull/699) (merged Nov 14) · **Directed by** @markantoun0 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex split listing-posting validation into text, quantity/value and pickup-time checks, renamed the exception to `PostingUnavailableError`, standardized translated 503 responses, and added publication, refusal and dependency-failure log events with privacy filtering. Mark reviewed the proposed approach, questioned the exception rename and the decision to keep the API `quantity` field, and checked the reasoning against the issue. `quantity` stayed for client compatibility. Mark verified the final work against the acceptance criteria.

**How we verified it**

- The full PostgreSQL backend suite passed 2,514 tests (5 skipped, slow photo-expiry test excluded) at 95.96% coverage.
- A focused listing, authorization, API-error, schema and observability suite passed 599 tests, with 2 skipped.
- Tests cover English and French 503 messages, storage failures, cleanup, rollback, malformed JSON, denied permissions, duplicate-event prevention and each sensitive log marker separately.
- Ruff, mypy, four import contracts, migration and generated API-type checks, and Lizard's 50-line and 15-complexity limits passed.

**Problems found and corrections**

- Review found that permission and request-parser refusals bypassed the new logging; API-boundary handling and tests now cover them without duplicating service events.
- The privacy assertions now check each sensitive marker separately.
- Verification first ran without Django test settings and lost Unicode in the schema transfer; the reported API-type drift was that encoding error, and the corrected check passed.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-01 Listing posting refactor and failure logging (#627)**

- **Tool and contribution level:** OpenAI Codex; 50% or more AI-generated. Refactored posting validation, renamed the exception to `PostingUnavailableError`, standardized translated 503 responses, and added publication, refusal and dependency-failure events with privacy filtering.
- **AI-assisted files:** `backend/iris/observability.py`, `backend/modules/listings/api/views.py`, `backend/modules/listings/domain/posting.py`, `backend/modules/listings/services.py`, `backend/modules/listings/tests/test_post_listing_api.py`, `backend/modules/listings/tests/test_post_listing_service.py`, `backend/modules/listings/tests/test_posting_logging.py`, `backend/modules/listings/tests/test_posting_rules.py`, `backend/modules/listings/tests/test_safety_api.py`, `backend/modules/listings/tests/test_safety_service.py`, `docs/guides/listing-posting.md`, `docs/guides/observability.md`, `AI_USAGE.md`.
- **Owner's decisions and review:** Mark reviewed the proposed approach, questioned the exception-class rename and the decision to preserve API `quantity`, and verified their reasoning against the issue requirements. He requested additional reviewer-style checks and corrections, reviewed the changed code and test results, and verified the final work against the acceptance criteria. The existing API field was retained for client compatibility.
- **How we verified it:** full PostgreSQL backend suite: 2,514 passed, 5 skipped, slow-expiry test excluded, 95.96% coverage. Focused listing, authorization, API-error, schema and observability suite: 599 passed, 2 skipped. Ruff lint/format, mypy, four import contracts, migration checks, generated API-type checks and Lizard's 50-line/15-complexity limits pass. The full run used an isolated native Linux copy verified byte-for-byte against the changed Python files.
- **Problems found and corrections:** review found that permission and request-parser refusals bypassed the new logging; API-boundary handling and tests now cover these without duplicating service events. Privacy assertions were strengthened to check each sensitive marker separately. Verification commands were corrected to use Django test settings and preserve Unicode during schema transfer; the reported API-type drift was an encoding error, and the corrected check passes.

</details>

### FIX-02 Private listing-photo processing and storage

**Story** [#628](https://github.com/B-A-D-R-SL/iris/issues/628) · **Pull request** [#678](https://github.com/B-A-D-R-SL/iris/pull/678) (merged Nov 10) · **Directed by** @markantoun0 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Under Mark's direction, OpenAI Codex implemented JPEG/PNG validation, Pillow resizing, EXIF orientation correction, metadata removal, private blob storage, five-minute read-only links, listing integration, failure cleanup, tests and documentation. Mark asked for a step-by-step plan before coding, clarified the split of work with teammates, kept the task to photos and excluded unrelated frontend placeholders. His local test accounts stayed in his own database; no credentials were committed.

**How we verified it**

- Mark posted listings as a store user and confirmed the photos were saved, shown through signed URLs, resized and stripped of metadata.
- He confirmed a link worked during its five-minute lifetime and returned `AuthorizationFailure` after expiry.
- The full backend run passed 1,444 tests and the standalone photo suite 79; Ruff, mypy and all four import-boundary checks passed.
- Real Azurite tests exercised uploads, private access, scoped links and deletion; the real five-minute expiry test passed in an earlier run.

**Problems found and corrections**

- Mark had posting and browsing share one storage loader, and had the shared result and error types moved out of the Azure adapter.
- The AI code checked container privacy once per photo; at Mark's request it now checks once per browse page.
- Mark supplied SonarQube findings on the generated code, and Codex corrected them.
- Two photos seemed to share one Azurite storage file; listing the blobs showed two separate objects and references, not an overwrite.

<details>
<summary>Files with substantial AI help</summary>

- `backend/adapters/{photos.py,blob_photos.py,photo_types.py}`
- `backend/modules/listings/{contracts.py,photo_storage.py,services.py,queries.py,tests/,locale/,README.md}`
- `backend/modules/reservations/{api/serializers.py,api/views.py,tests/test_api.py,locale/}`
- `backend/{tools/,tests/test_photos.py,tests/test_photo_demo.py,tests/test_blob_photos.py,tests/test_blob_photos_azurite.py,photos.ini,iris/settings/base.py,pyproject.toml,.dockerignore,.env.example}`
- `.env.example`
- `docker-compose.yml`
- `.github/workflows/ci.yml`
- `docs/guides/listing-photo-*.md`
- `docs/guides/listing-posting.md`
- `docs/03-design/api.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-02 Private listing-photo processing and storage (#628)**

- Level: 50% or more AI-generated; generated lock file, compiled catalogs and API declarations exempt
- Pull request: Not yet opened (`FIX-02-listing-photo-processing` branch)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-02 Private listing-photo processing and storage (#628)**

- **What the AI produced:** under Mark’s (@markantoun0) direction, Codex implemented JPEG/PNG validation, Pillow resizing, EXIF orientation correction, metadata removal, private blob storage, five-minute read-only links, listing integration, failure cleanup, tests and documentation. Mark  requested sharing one storage loader between posting and browsing, moving shared result/error types out of the Azure adapter, and checking container privacy once per browse page instead of once per photo. He also provided SonarQube findings for correction, and directed that unrelated UI and backend issues remain outside the task’s scope.
- **Developer direction and learning:** Mark requested a step-by-step plan before coding and asked how image processing, storage adapters, Azure/Azurite, permissions and signed-link expiry fit together. He clarified the division of work with teammates, supplied SonarQube findings, reviewed the proposed simplifications and directed corrections. He kept the work focused on the photo task and explicitly excluded unrelated frontend placeholders. Local test accounts and setup data were kept in his local database; no credentials or account seed changes were committed.
- **Mark's manual verification:** Mark signed in as a store user, posted listings with different pictures and checked that the uploaded photos were saved and could be displayed through the returned signed URLs. He inspected Azurite blob storage in Docker and investigated why two photos appeared inside one internal storage file; listing the actual blobs confirmed two separate objects and references, rather than an overwrite. He verified that a working photo link allowed access during its five-minute lifetime and that requesting the same link after expiry returned `AuthorizationFailure`; an already downloaded image can remain visible in a browser tab. Using the test pictures, Mark also checked metadata removal and the change in pixel dimensions after processing.
- **Automated verification performed with AI assistance:** the latest full backend regression run passed 1,444 tests, covering the whole backend rather than only this feature; the real five-minute waiting test was excluded from that run. The standalone photo suite passed 79 tests, and Ruff, mypy and all four import-boundary checks passed. Real Azurite tests exercised uploads, private access, scoped links and deletion; the real five-minute expiry test had also passed in an earlier run. These checks complement Mark's manual tests; real Azure staging verification remains pending.

</details>

### FIX-03 Eligibility decision refactor and logging

**Story** [#629](https://github.com/B-A-D-R-SL/iris/issues/629) · **Pull request** [#687](https://github.com/B-A-D-R-SL/iris/pull/687) (merged Nov 12) · **Directed by** @DaniK1001 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex moved evidence validation and staff authorization out of `decide_for_household` into helpers, renamed the public exception to `EligibilityEvidenceUnavailableError`, and added post-commit `eligibility_decided` logging with an event-specific JSON allowlist that keeps income amounts, names and evidence out of the event. Danial reviewed the changes, then committed and pushed them himself; the AI did not commit or push.

**How we verified it**

- New caplog and JSON tests cover staff and automatic decisions, both outcomes, per-decision snapshots, invalid evidence, rollback, failed inserts and privacy filtering.
- The full PostgreSQL run passed 1,936 tests (5 skipped) at 95.54% coverage; the focused eligibility and observability run passed 114 at 91.72%.
- Ruff, mypy (399 files), four import contracts, Django and migration checks, `pip-audit` and 36 PR-policy tests passed.

**Problems found and corrections**

- The new log fields needed a matching formatter allowlist, now limited to `iris.eligibility` / `eligibility_decided`.
- Startup and load-timing failures on the Windows-mounted run cleared in a byte-verified native Linux copy, with thresholds unchanged.
- A search of the whole tracked repository found no remaining references to the retired exception name, including imports outside the eligibility module.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-03 Eligibility decision refactor and application logging (#629)**

- **Tool and contribution level:** OpenAI Codex; 50% or more AI-generated. Extracted evidence validation and staff authorization, renamed the public exception to `EligibilityEvidenceUnavailableError`, and added post-commit `eligibility_decided` logging with an event-specific JSON allowlist. Income amounts, names and evidence stay out of the event.
- **AI-assisted files:** `backend/modules/eligibility/services.py`, `backend/modules/eligibility/tests/test_decision_service.py`, `backend/iris/observability.py`, `backend/tests/test_observability.py`, `backend/modules/eligibility/README.md`, `docs/guides/observability.md`, `AI_USAGE.md`.
- **Verification:** existing eligibility assertions retained with renamed exception references; new caplog/JSON tests cover staff/automatic decisions, both outcomes, per-decision snapshots, invalid evidence, rollback, failed inserts and privacy filtering. Full PostgreSQL run: 1,936 passed, 5 skipped, slow-expiry deselected, 95.54% coverage. Focused run: 114 passed, 91.72% coverage. Ruff, mypy (399 files), four import contracts, Django/migration checks, pip-audit and 36 PR-policy tests pass.
- **Corrections and review follow-up:** logging extras required a matching formatter allowlist. Windows-mounted startup/load timing failures cleared in a byte-verified native Linux copy, with thresholds unchanged. A full tracked-repository search for the retired exception name found no remaining references, including imports outside the eligibility module.
- **Owner review and pull request:** owner reviewed, committed and pushed [PR #687](https://github.com/B-A-D-R-SL/iris/pull/687); Codex did not commit or push. The review-status wording and typo were corrected, and this entry was condensed without removing verification history to respect the 500-line file limit.

</details>

### FIX-04 Production settings and entry points

**Story** [#630](https://github.com/B-A-D-R-SL/iris/issues/630) · **Pull request** [#683](https://github.com/B-A-D-R-SL/iris/pull/683) (merged Nov 11) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Following Leon's approved plan, OpenAI Codex produced production secret and mailer validation, HTTPS/HSTS and proxy settings, production WSGI/ASGI defaults, an active-admin permission for the API documentation, production request limits with translated 429 responses, regression tests and guidance. Leon's decisions kept local settings and existing sign-in limits, set limits of 60/minute anonymous and 300/minute per account, kept HSTS preload off, and left Azure and CI security jobs to SET-17 and FIX-17.

**How we verified it**

- All 65 new cases passed: 36 fresh-process configuration and startup cases, and 29 API and error cases through real routed views on isolated PostgreSQL.
- After Danial's review, 145 focused backend cases passed, including real login requests with spoofed headers behind zero, one or two trusted proxy hops, as did six frontend auth tests.
- The strict production deployment check passed with only the documented preload warning acknowledged, and [published CI](https://github.com/B-A-D-R-SL/iris/actions/runs/42977759704) passed on `ed442e0`.
- Subprocess coverage measured production startup: all 52 added security lines were covered, at 95.51% overall coverage.

**Problems found and corrections**

- Danial's review led to refusing wildcard production hosts and adding allauth's own `ALLAUTH_TRUSTED_PROXY_COUNT`, since `DRF_NUM_PROXIES` did not configure allauth's client IPs.
- CodeRabbit's review led to also refusing dummy and file-based production mailers and restricting rate periods to explicit second, minute, hour and day aliases.
- The email guard now inspects Django 6.1's effective `MAILERS` configuration, and tests also refuse a non-admin with `is_staff`, because Iris's admin role differs from that flag.
- Coverage hooks leaked into the search benchmark's load-driver subprocess; a shared environment filter now removes them, with regression tests. No threshold or request count was relaxed.
- Search-load experiments with queries, indexes, serializers and workers found no reliable fix and were removed at Leon's request.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/{settings/base.py,settings/production.py,wsgi.py,asgi.py,api.py,throttling.py}`
- `backend/tests/{__init__,security_helpers,test_backend_config,test_production_settings,test_api,test_api_errors,test_endpoint_access}.py`
- `backend/modules/accounts/tests/test_accounts.py`
- `backend/modules/households/tests/{search_load_client,test_search_load,test_search_load_client}.py`
- `backend/{.env.example,pyproject.toml}`
- `frontend/src/shared/auth/api.test.ts`
- `README.md`
- `docs/03-design/api.md`
- `docs/04-architecture/architecture.md`
- `docs/guides/{production-settings,auth-routing,household-search}.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-04 Production settings and entry points (#630)**

- Level: 50% or more AI-generated
- Pull request: [#683](https://github.com/B-A-D-R-SL/iris/pull/683)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-04 Production settings and entry points (#630)**

- **What the AI produced:** under Leon Kojakian's approved plan, production secret/mailer validation, HTTPS/HSTS and proxy configuration, production defaults for WSGI/ASGI, an active-admin documentation permission, production anonymous/account request limits and translated 429 envelopes, regression tests, environment guidance and architecture/API updates.
- **Developer decisions:** retain local management/Compose settings, existing partner application and sign-in limits; use configurable general production limits of 60/minute for anonymous callers and 300/minute for authenticated accounts. Keep HSTS preload disabled pending domain-owner approval, explicitly acknowledge only Django's `security.W021`, and retain a strict deployment check for every other warning. Keep Azure resource changes and dedicated CI security jobs in SET-17 and FIX-17.
- **Initial verification:** all 65 new FIX-04 cases passed in the complete backend run: 36 fresh-process configuration/startup cases and 29 API/error cases. Production API requests use the real routed views, factories and pytest's isolated PostgreSQL database; they cover all roles, anonymous/inactive users, quota boundaries, French/English errors, proxy identities and `Retry-After`. The strict production deployment check passes with only the documented preload warning acknowledged. Ruff lint/format, mypy, all four import-boundary contracts, migration checks, OpenAPI validation and generated-type drift checks pass. Subprocess coverage measures production startup: all 52 added executable security lines are covered; overall coverage is 95.51%. The complete run reports 1,641 passed, one failed and one deselected (the separate five-minute photo-expiry test). The failure is the existing 100 requests/second household-search benchmark; it also fails on the unchanged committed baseline without coverage in this environment (p95 about 4.80 seconds against a 500 ms target). The local backend starts normally with current locked dependencies and its health/schema/docs URLs return 200. Azure deployment and deployed-proxy validation remain outstanding under SET-17.
- **Problems found and corrections:** the production email guard inspects Django 6.1's effective `MAILERS` configuration. Iris's application admin role differs from `is_staff`; tests also refuse a nonadmin with that flag. Existing connection-policy tests needed a valid production key and delivery backend. Production settings are copied so local/test dictionaries are unchanged. Coverage includes the fresh production subprocesses. Search-load investigation changes were reverted at Leon's request; the existing benchmark failure is deferred to a later task. An outdated local image lacked the Azure dependency already merged on main; rebuilding and recreating only the backend restored local startup without resetting the development database.

- **Final acceptance audit:** moved the API role cases to the required `backend/tests/test_api.py` name and updated references. All 29 API/error cases passed again after the rename; Ruff lint/format and mypy also passed.
- **CodeRabbit review follow-up:** refused Django's dummy and file-based production mailers alongside console/in-memory backends, restricted rate periods to explicit second/minute/hour/day aliases including plurals, and updated environment/deployment guidance. Removed the duplicate development-documentation test while retaining the stronger schema and Swagger tests. All 92 focused cases passed (60 configuration/startup, 28 API/error and four existing schema/documentation cases), including actual DRF quota/duration checks for all 18 accepted aliases and refusal of `month`/`hello` for both rate variables. Ruff lint/format, mypy, all four import contracts and migration checks passed again. [Published CI](https://github.com/B-A-D-R-SL/iris/actions/runs/42977759704) passed for review commit `ed442e0`. Search-load remediation remains deferred.
- **Dani's review follow-up:** rejected wildcard production hosts and added allauth's independent `ALLAUTH_TRUSTED_PROXY_COUNT`, defaulting to zero with negative values refused. Real request tests cover ignored spoofed headers, stable client addresses across changing ports and isolated login quotas behind zero/one/two trusted proxy hops. Added the protected-route permission-before-throttle regression and documented that boundary. Backend and frontend tests now distinguish allauth's native `{"status": 429}` response from DRF's envelope and failed-login HTTP 400 lockouts; no frontend behavior change was needed. All 145 focused backend cases passed (64 production configuration, 24 production API, eight error, four schema and 45 account cases), as did all six frontend authentication API tests. Ruff lint/format, mypy, four import contracts, migration checks, and the changed frontend test's ESLint/Prettier checks passed. These fixes are locally validated and require CI after commit/push. Azure's actual proxy chain remains SET-17 deployment verification; no trusted hop count was assumed and no Azure resources were changed.

- **Search benchmark follow-up:** fixed coverage instrumentation leaking into the load-driver subprocess; the real WSGI server and driver now share an environment filter that removes coverage hooks while retaining application settings. Added an environment regression and a real child-process coverage-startup regression. All 103 related search/access/audit/connection tests passed, and all 15 driver tests passed again with subprocess coverage hooks active. Ruff lint/format, mypy, all four import contracts and migration checks passed. Published CI for `99d5e30` is [green](https://github.com/B-A-D-R-SL/iris/actions/runs/42979854471); these additional benchmark changes need CI after commit/push. Leon confirmed that his two-CPU VM exists to host local Docker development, and capacity acceptance belongs in CI and staging. The local load failure is recorded as a resource-dependent result, not reported as a green full suite. No threshold, request count, dataset, audit requirement or CI test was relaxed. Query/index/serializer/worker experiments did not establish a reliable fix and were removed; application behavior, database schema and dependencies are unchanged. Actual staging capacity remains deployment verification.

- **Test-suite size review:** split `frontend/src/shared/auth/api.test.ts` into three top-level suites of 29, 43 and 31 lines, keeping all six test bodies, mocks and assertions unchanged. All six tests passed in Docker; the changed file also passed ESLint and Prettier. This regrouping needs CI after commit/push.

- **Localization documentation review:** corrected the API implementation status to reflect the configured `LocaleMiddleware`, supported French/English request-language selection and translated DRF throttling messages. Verified against base settings, the shared exception handler and the existing French/English request regression; this documentation-only change does not claim translation coverage for every endpoint.

</details>

### FIX-05 Request and email failure diagnostics

**Story** [#631](https://github.com/B-A-D-R-SL/iris/issues/631) · **Pull request** [#688](https://github.com/B-A-D-R-SL/iris/pull/688) (merged Nov 13) · **Directed by** @DaniK1001 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex implemented safe exception-type and registered-reason fields in the JSON log formatter, typed SMTP failures that log `email_send_failed` and raise a generic `MailerError`, and INFO-level logging for the expected signed-out session check across Iris, Django and runserver. Danial reviewed the result, checked it against the issue, and pushed it.

**How we verified it**

- The focused suite passed 97 tests at 98.77% observability and mailer coverage, including real Django 500 and session requests, privacy filtering and SMTP failure cases.
- 1,967 backend tests passed across two isolated regression groups and a separate load check (5 skipped, slow-expiry test excluded).
- After merge review on `main` `35892e5`, 2,446 regression tests and 438 focused tests passed at 96.33% focused coverage.
- Ruff, mypy (424 files), four import contracts, Django checks and 46 policy-script tests passed.

**Problems found and corrections**

- Coverage was extended to view exceptions Django converts into a 500, and to duplicate framework and runserver warnings.
- Exception strings and unregistered reason values are now rejected, so personal data cannot reach the logs.
- An SMTP test fixture was corrected to use protocol bytes.
- Merge review kept US-57's sanitized retryable errors, queue privacy and FIX-03 event fields, and added the requested Django default reason and strict numeric SMTP codes.
- The search-load check missed its target in a combined run but passed alone on unchanged `main` and on FIX-05; its threshold was not changed.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-05 Request and email failure diagnostics (#631)**

- **Tool and contribution level:** OpenAI Codex; 50% or more AI-generated. Implemented safe exception/reason diagnostics, typed SMTP failures and INFO-level signed-out session checks across Iris, Django and runserver.
- **AI-assisted files:** `backend/iris/observability.py`, `backend/iris/settings/base.py`, `backend/adapters/mailer/base.py`, `backend/adapters/mailer/smtp.py`, `backend/tests/test_failure_logging.py`, `backend/tests/test_mailer.py`, `docs/guides/observability.md`, `AI_USAGE.md`.
- **Initial verification:** 1,967 backend tests passed across two isolated regression groups and the separate load check (5 skipped; slow-expiry excluded); focused suite 97 passed with 98.77% observability/mailer coverage. Ruff, mypy (401 files), four import contracts, Django/migration checks and 36 PR-policy tests pass.
- **Corrections:** covered Django-converted exceptions and duplicate framework/runserver warnings; rejected exception strings and unregistered reasons to protect personal data; corrected an SMTP fixture to protocol bytes. The load check missed its target in a combined run but passed independently on both unchanged main and FIX-05, with no threshold changes.
- **Owner review, commits, push and PR:** Reviewed by owner and made sure all is good and aligned then pushed

- **PR #688 merge/review validation:** preserved US-57 sanitized retryable errors, queue privacy, Azure logging restrictions and FIX-03 event fields; added the requested Django default reason and strict numeric SMTP codes. On main `35892e5`, 2,446 regression tests and 438 focused tests pass (96.33% focused coverage); Ruff, mypy (424 files), four import contracts, Django checks and 46 policy-script tests pass. The isolated search-load test misses 500 ms on both unchanged main (880 ms) and the merged branch (601 ms); its threshold remains unchanged. Existing development-database migration history is inconsistent; validation used isolated databases without modifying that data.

</details>

### FIX-06 Remove TODO-only scaffolding and unused code

**Story** [#632](https://github.com/B-A-D-R-SL/iris/issues/632) · **Pull request** [#712](https://github.com/B-A-D-R-SL/iris/pull/712) (merged Nov 15) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Ryan asked Claude Code to carry out FIX-06 against the current `main`. It surveyed the stubs, unused code and vulture findings, deleted 47 TODO-only backend files, removed unused frontend and backend code, split `CategoriesPage` into a hook and two components, and added a vulture configuration and a no-scaffolding guard test. Ryan chose to keep the inert prohibited-items link with a plain note, reviewed each change, and decided which CodeRabbit findings to fix. After Ammar's review, Claude Code made the three requested changes, including running vulture in CI.

**How we verified it**

- Frontend typecheck, ESLint, Prettier and all 914 Vitest tests passed; backend Ruff, mypy, four import contracts, `manage.py check`, `makemigrations --check` and vulture passed.
- The guard test `test_no_scaffolding.py` failed on a temporary TODO-only stub, and the new confirmation test failed without its fix.
- All CI checks on [#712](https://github.com/B-A-D-R-SL/iris/pull/712) passed, including the full backend suite; 44 local Docker failures also fail on `main` (email, file store, load timing).
- CI now runs vulture after `lint-imports`, and the backend job passed with it on `0c1f3c4`.

**Problems found and corrections**

- The first split left `CategoryTable` at 52 lines (ESLint limit 50) and a type error on the request language; both were fixed before committing.
- `prettier --write` on Windows rewrote the line endings of seven unrelated category files; they were restored.
- After CodeRabbit's review, another category's deactivation confirmation now stays open when a reactivation ends, with refusal-message tests (`ffff0ea`).
- CodeRabbit's suggestions to let the API decide which category buttons show, and to restore tests for deleted helpers, were declined with reasons on the PR.
- Vulture flagged the required `frame` parameter of SET-17's two signal handlers; `frame` was added to the justified ignore list.
- Ammar's review asked for three changes, all made in `0c1f3c4`: the `CategoriesPage` exception was removed from ESLint's `OVER_THE_LIMIT` list, the empty `privacy/tests/__init__.py` was restored now that `main` adds a test there, and vulture became a locked dev dependency that CI runs.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/*/` (stub deletions and READMEs)
- `backend/modules/categories/{services,queries}.py`
- `backend/modules/categories/tests/test_services.py`
- `backend/modules/reservations/services.py`
- `backend/pyproject.toml`
- `backend/tests/test_no_scaffolding.py`
- `frontend/src/features/categories/{CategoriesPage,CategoriesPage.test,CategoryTable,DeactivateCategoryModal}.tsx`
- `frontend/src/features/categories/useCategoryActions.ts`
- `frontend/src/shared/{logger,logger.test}.ts`
- `frontend/src/areas/store/components/ProhibitedItemsLink.tsx`
- `frontend/package.json`
- `docs/guides/reference-module.md`
- `docs/03-design/{api,api-implementation-notes}.md`
- `.github/workflows/ci.yml`
- `frontend/eslint.config.js`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-06 Remove TODO-only scaffolding and unused code (#632)**

- Level: 50% or more AI-generated
- Pull request: [#712](https://github.com/B-A-D-R-SL/iris/pull/712)

---

**Entry proposed in open PR #712**

- **Developer direction and AI assistance:** Ryan Cheung asked Claude Code (Anthropic) to carry out FIX-06 against the current `main`, since the issue was two weeks old and new code had landed. Claude Code surveyed the stubs, unused code and vulture findings and proposed what to change and what to keep. Ryan chose to keep the inert prohibited-items link from US-34 with a plain note instead of a TODO, chose to explain vulture's false positives in the pull request rather than in code comments, reviewed each change and approved the commits. Ryan then had Claude Code check CodeRabbit's review of PR #712 and decided which findings to fix.
- **What the AI produced:**
  - Deleted 47 TODO-only backend files and the empty `api/`, `domain/` and `tests/` packages they left. Rewrote the priority, review, reporting and privacy READMEs to list the stories that will add their files, and removed README entries for deleted files.
  - Removed `health.ts`, `icons.svg`, `@emotion/react` (lock file regenerated with pnpm 10.34.6), the `backend_health_unavailable` logger event, and `deactivate_category` and `get_active_category` with their tests.
  - Split `CategoriesPage` into `useCategoryActions`, `CategoryTable` and `DeactivateCategoryModal`. Added `[tool.vulture]` to `backend/pyproject.toml`, added `backend/tests/test_no_scaffolding.py`, and updated `docs/guides/reference-module.md`.
  - After CodeRabbit's review: another category's deactivation confirmation now stays open when a reactivation ends (`ffff0ea`, with refusal-message tests), the guard test is checked on sample files (`6101fe5`), and the root-level vulture command is documented (`a299a48`).
- **Problems found and corrected:**
  - Two files were kept to avoid conflicts with open pull requests: `stores/domain/__init__.py` (PR #710) and `eligibility/queries.py` (PR #701). The guard test's exception for the second was removed once #701 merged.
  - `prettier --write` on Windows rewrote the line endings of seven category files that were not part of the change. They were restored.
  - The first split left `CategoryTable` at 52 lines (ESLint limit 50) and a type error on the request language. Both were fixed before committing.
  - Two staged deletions landed in the wrong local commit. The commits were not yet pushed, so they were redone so each holds its own files.
  - CodeRabbit's suggestions to have the API decide which category buttons to show, and to restore tests for the deleted helpers, were declined with reasons on the pull request.
  - After `main` brought in SET-17's `iris/release.py`, vulture flagged the `frame` parameter of its two signal handlers, which Python's signal API requires. `frame` was added to the justified ignore list.
- **How we verified it:** frontend typecheck, ESLint, Prettier and all 914 Vitest tests passed. Backend ruff, mypy, import-linter (4 of 4 contracts), `manage.py check`, `makemigrations --check` and vulture (no findings) passed. The guard test was shown to fail on a temporary TODO-only stub, and the new confirmation test to fail without its fix. The local backend suite had 44 failures in Docker that also fail on `main` (email, file store and load-timing tests). On PR #712 all CI checks passed, including the full backend suite.

</details>

### FIX-07 Deny-by-default endpoint access test

**Story** [#633](https://github.com/B-A-D-R-SL/iris/issues/633) · **Pull request** [#673](https://github.com/B-A-D-R-SL/iris/pull/673) (merged Nov 10) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote `backend/tests/test_endpoint_access.py` from Ammar's instructions: route discovery through Django's URL resolver, the `ACCESS`, `PUBLIC` and `NON_DRF` tables, a spy on DRF's permission check, and anonymous and per-role tests, plus the Permissions row in `docs/03-design/api.md`. Ammar chose the design: walk the resolver, keep public and plain Django routes as exceptions with a written reason, and judge requests by DRF's permission step. He reviewed the code line by line.

**How we verified it**

- `test_endpoint_access.py` calls every DRF endpoint anonymously (unless public) and as each of the five roles; 107 cases pass on PostgreSQL 17.
- It also fails on missing or stale table entries, unlisted plain Django routes, and stand-in `path`, `re_path` and ViewSet routes.
- Massimo's [review](https://github.com/B-A-D-R-SL/iris/pull/673#pullrequestreview-5844353637) requested changes to the test logic; the fixes landed in `c2330fe` before his approval.
- Ruff, ruff format, mypy and import-linter passed.

**Problems found and corrections**

- [Review](https://github.com/B-A-D-R-SL/iris/pull/673#discussion_r4526732098) found that any 403 counted as a refusal, even one from a later business rule; refusals must now happen at `check_permissions`.
- ViewSet routes were found with no methods and passed silently, and top-level `re_path` routes were skipped; both are now checked, with sample routes.
- The schema's "for the generated TypeScript client" reason was wrong, since `gen:api` never calls the URL; Ammar corrected it and left admin-only schema access to FIX-04.
- A missing `ACCESS` entry raised a pile of bare `KeyError` failures; the missing-entry test now reports it once with a clear message.
- A separate test only asserted a constant in the same file; it was folded into the access-entry test, and test users now come from `UserFactory`.

<details>
<summary>Files with substantial AI help</summary>

- `backend/tests/test_endpoint_access.py`
- `docs/03-design/api.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-07 Deny-by-default endpoint access test (#633)**

- Level: 50% or more AI-generated
- Pull request: [#673](https://github.com/B-A-D-R-SL/iris/pull/673)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-07 Deny-by-default endpoint access test (#633)**

- **Feature or task:** FIX-07 (#633), the automatic SEC-05 check: every API endpoint must refuse anonymous visitors and every role it does not allow, and a new endpoint without an entry in the access table fails the build.
- **What the AI produced:** with Claude Code, under Ammar Ranko's direction: `backend/tests/test_endpoint_access.py` (route discovery through Django's URL resolver, the `ACCESS`, `PUBLIC` and `NON_DRF` tables, a spy on DRF's permission check, and the anonymous and per-role tests), the Permissions row in `docs/03-design/api.md`, and this entry.
- **Developer direction and review:** Ammar chose the design: walk the resolver rather than list endpoints by hand, keep public endpoints and plain Django routes as explicit exceptions with a written reason, and judge each request by DRF's permission step rather than the status code alone. He reviewed the code line by line and checked the results locally before the pull request.
- **How we verified it:** the test file runs every DRF endpoint anonymously (unless public) and as each of the five roles against PostgreSQL, plus checks for missing or stale table entries, unlisted plain Django routes, and stand-in `path`, `re_path` and ViewSet routes. Ruff and mypy pass.
- **Problems found and corrections:**
  - Anonymous requests answered 401, not 403, because session authentication sends a `WWW-Authenticate` header; the anonymous test accepts both.
  - The peer review of #673 (MassPaol) and CodeRabbit found that only allowed roles were checked against the permission step: for anonymous visitors and refused roles, any 403 passed, including one raised later by a query or service (for example the household search query). A permission class raising by itself also skipped the first spy on `permission_denied`. The spy now wraps `check_permissions` and records whether the request passed or was refused there, and every case asserts it.
  - The review also found that the AI's discovery code missed ViewSet routes (their handlers are named `list` and `create`, so no methods were found and nothing was called) and `re_path` routes (their text starts with `^api/`). Both are now detected, with tests, and a DRF endpoint with no methods fails.
  - The AI's reason for the public schema ("for the generated TypeScript client") was wrong: `pnpm gen:api` builds the schema with `manage.py`, not the URL. The reason was corrected. FIX-04 (#630) now restricts production schema/docs access to active Iris admins; this table describes the local/test settings, with production access covered separately.
  - The AI's comments referred to a role matrix in `business-rules.md` that does not exist yet; they now point to US-07 (#434), and the `api.md` row states exactly what the test does and does not call.
  - The review also asked for the project's `UserFactory` instead of `create_user`, a skip instead of a `KeyError` for an endpoint missing from the table, and the reason check folded into the access-table test rather than kept as its own test. All done.
  - Two CodeRabbit pre-merge checks were answered without changes: the overlap with `test_signed_out_cannot_search` is intended, since this test covers every endpoint automatically; and splitting this shared file is a team decision.
- **Remaining:** after merge, the wiki Testing Plan and Security pages get SEC-05's status and a link to the test.

</details>

### FIX-08 Household access and eligibility audit

**Story** [#634](https://github.com/B-A-D-R-SL/iris/issues/634) · **Pull request** [#701](https://github.com/B-A-D-R-SL/iris/pull/701) (merged Nov 15) · **Directed by** @DaniK1001 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex added audit events for walk-in creation, detail reads, edits and submission, and for every eligibility decision, with automatic decisions under a system actor. It wrote migrations `0006` and `0007`, a database actor/role constraint, strict metadata validation, translated audit labels and tests. Detail reads fail closed when auditing fails. Commits, pushes, remote CI and the `signed-off` label stayed with Danial as owner; the AI posted no review replies.

**How we verified it**

- 288 targeted PostgreSQL tests and 973 related household, store, rule and access tests passed, plus 55 frontend tests, at 94.90% audit/eligibility branch coverage.
- After syncing with `main`, 546 selected backend cases passed, including approval rollback and concurrency, as did 62 frontend cases.
- Migration tests check that the actor constraint is added NOT VALID, validated after commit, and keeps staff and system history on reversal.
- Ruff, mypy (434 sources), four import contracts, Django and schema checks, frontend type, lint, format and build checks, and the offline PR policy passed.

**Problems found and corrections**

- Review fixes made the code validate saved automatic decisions, enforce actor consistency in the database, stop background detail refetches, translate errors and split oversized tests and docs.
- The actor constraint is now added NOT VALID and validated after its brief lock commits, and test fixtures use factories.
- Approval assertions now distinguish submission, eligibility and outcome audits, including rollback and concurrency.
- Splitting the oversized test files kept all 55 original tests exactly once.
- The merge with `main` resolved five conflicts, kept US-18 approvals and FIX-14 contact tests, and unified the workflow and API docs.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/audit/{models.py,services.py,api/serializers.py,migrations/0006_household_events_and_system_actor.py,migrations/0007_enforce_system_actor.py,tests/,locale/fr/LC_MESSAGES/,README.md}`
- `backend/modules/households/{services.py,api/views.py,tests/factories.py,tests/test_walk_in_audit.py,tests/approval/{helpers,test_outcomes,test_side_effects}.py,README.md}`
- `backend/modules/eligibility/{queries.py,services.py,tests/,README.md}`
- `backend/pyproject.toml`
- `frontend/src/areas/staff/pages/{Audit.test.tsx,AuditComponents.tsx,auditHelpers.ts,WalkIn/WalkIn.tsx,WalkIn/WalkIn.test.tsx}`
- `frontend/src/shared/i18n/{en,fr}/staff.json`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/{api,household-api}.md`
- `docs/04-architecture/{architecture,architecture-workflows,workflow-diagrams}.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-08 Household access and eligibility audit (#634)**

- Level: 50% or more AI-generated (OpenAI Codex; audit migrations explicitly declared; compiled catalog and generated API types exempt)
- Pull request: [#701](https://github.com/B-A-D-R-SL/iris/pull/701); review fixes validate saved automatic decisions, enforce database actor consistency, prevent background detail refetches, translate errors and split oversized tests/docs

---

**Notes kept at the top of AI_USAGE.md**

 FIX-08 synchronization with main, 14 November 2026: resolved five conflicts
against 27946c1, retained US-18 approvals/FIX-14 contact tests and unified the
workflow/API docs. Approval assertions now distinguish submission, eligibility
and outcome audits, including rollback and concurrency. The actor constraint is
added NOT VALID and validated after committing its brief lock; fixtures use
factories. Validation: 546 selected backend cases passed (545 in the suite and
the corrected import case on retry), 62 frontend cases passed; Ruff, mypy,
four import contracts, Django/migration checks, API drift and frontend build
passed. The resolved merge is left for the owner's commit/push and remote CI. 

 FIX-08 review verification, 14 November 2026: 288 targeted PostgreSQL tests
and 973 related household/store/rule/access tests passed; 55 frontend tests passed.
Audit/eligibility branch coverage: 94.90%. Ruff, mypy (434 sources), all four
import contracts, Django/schema checks, frontend types/lint/format/build and
offline PR policy passed. All 55 original split-file tests were retained once.
The unchanged HTTP load benchmark and optional slow-expiry case were excluded.
PR metadata and issue links were updated; commit/push, remote CI and post-merge
signed-off remain owner actions. No review replies were posted by Codex. 

</details>

### FIX-09 Rule publishing audit and refactoring

**Story** [#635](https://github.com/B-A-D-R-SL/iris/issues/635) · **Pull request** [#658](https://github.com/B-A-D-R-SL/iris/pull/658) (merged Nov 11) · **Directed by** @Reuven01 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) split the LICO CSV loader and the Audit search page into smaller functions and components, and added an append-only `rule_published` audit record written in the same transaction as each publication, with a static log event after commit. Reuven gave the rules seed account the admin role, kept a closed audit allowlist instead of arbitrary strings, and declared `test_rule_set_versions.py` below 50% AI-generated.

**How we verified it**

- PostgreSQL tests cover the publication audit record, the structured log after commit, rollback when the audit write fails, invalid metadata and the seed account's role.
- The targeted rules, audit and seeding suite passed 151 PostgreSQL tests; Audit page tests cover French and English publication details and malformed metadata.
- [GitHub CI](https://github.com/B-A-D-R-SL/iris/actions/runs/43071352931) passed the backend and frontend checks, the photo-expiry test and the SonarQube scan on `5a0f13c`.
- Massimo's [review](https://github.com/B-A-D-R-SL/iris/pull/658#pullrequestreview-5837377039) requested eight inline changes; he [approved](https://github.com/B-A-D-R-SL/iris/pull/658#pullrequestreview-5863220616) after re-checking the fixes, AI declarations and CI.

**Problems found and corrections**

- The [publication log line](https://github.com/B-A-D-R-SL/iris/pull/658#discussion_r4521571822) was silently dropped (INFO under a WARNING logger), kept its data in message text and logged `actor_id`; it now uses `iris.rules` and a static event field.
- The rules seed account defaulted to the beneficiary role, so seeded rules showed a household as publisher; new and legacy seed accounts are now admins.
- `audit` imported `rules` inside a function to hide a circular import; Reuven removed it but kept a closed allowlist, checked by an integration test, over arbitrary strings.
- Review asked for edge cases (wrong target type, `version` as `"1"`, non-string `rule_type`, a direct `record()` call); all four tests were added.
- `publish()` and later the seed command's `handle()` exceeded 50 lines; helpers were extracted, bringing `handle()` to 47 lines.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/{rules,audit}/`
- `backend/tests/{test_rule_publication.py,test_seed.py}`
- `frontend/src/areas/staff/pages/{Audit*,auditHelpers.ts}`
- audit and rule-seeding translations and generated API types

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-09 Rule publishing audit and refactoring (#635)**

- Level: 50% or more AI-generated overall; `backend/modules/rules/tests/test_rule_set_versions.py` is below 50%; generated migration, compiled catalogs and API types exempt
- Pull request: [#658](https://github.com/B-A-D-R-SL/iris/pull/658)

</details>

### FIX-10 Translation files by area

**Story** [#636](https://github.com/B-A-D-R-SL/iris/issues/636) · **Pull request** [#679](https://github.com/B-A-D-R-SL/iris/pull/679) (merged Nov 11) · **Directed by** @VladShteren · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) split the English and French translations into matching common, public, household, store and staff JSON files, wrote a resource module that keeps the existing namespace, added parity, size, loading and empty-string tests, and updated the glossary and design-system guide. Every original key and value stayed the same and no screen code or wording changed; the largest file went from 686 to 182 lines.

**How we verified it**

- All 458 frontend tests passed at 93.69% statement coverage, including 21 translation tests; ESLint, Prettier, TypeScript and the production build passed.
- The tests discover every area file, reject overlapping top-level prefixes, check that every file is loaded and resolve every key in both languages.
- They also check the French fallback when English entries are missing, and the key fallback when neither language has an entry.
- Leon's review confirmed every key and value was preserved, reran the translation tests, and found no problems; backend and frontend CI passed.

**Problems found and corrections**

- None recorded.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/shared/i18n/{en,fr}/*.json`
- `frontend/src/shared/i18n/{index,resources}.ts`
- `frontend/src/test/i18n.test.ts`
- `docs/01-project/glossary.md`
- `docs/guides/design-system.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-10 Translation files by area (#636)**

- Level: 50% or more AI-generated
- Pull request: [#679](https://github.com/B-A-D-R-SL/iris/pull/679)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-10 Translation files by area (#636)**

- **What the AI produced:** matching common, public, household, store and staff JSON files for English and French; a resource module that keeps the existing translation namespace; file-level parity, size, loading and empty-string tests; glossary and design-system updates.
- **Preserved:** every original key and value matches the files on `main`. No screen calls or translation wording changed. The largest file is now 182 lines instead of 686.
- **Verification:** all 458 frontend tests passed at 93.69% statement coverage, including 21 translation tests. ESLint, Prettier, TypeScript and the production build passed. Tests discover every area file, reject overlapping top-level prefixes, check that every file is loaded, and resolve every key in both languages. They also check French fallback when English entries are missing and key fallback when neither language has an entry.

</details>

### FIX-11 Shared role groups and authentication events

**Story** [#637](https://github.com/B-A-D-R-SL/iris/issues/637) · **Pull request** [#681](https://github.com/B-A-D-R-SL/iris/pull/681) (merged Nov 11) · **Directed by** @VladShteren · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) produced shared store and staff role groups and an admin check, reused by model constraints and permissions, Django session signal handlers for sign-in and sign-out events, UUID-only success log fields, browser-only headless authentication, tests and documentation. `User.Role` aliases the enum in `accounts/roles.py` to avoid a circular import, and audit search stays admin-only.

**How we verified it**

- All 1,378 backend tests passed at 94.16% coverage, covering role separation, admin access, session events, log privacy, app-route 404 responses and the browser config endpoint.
- Ruff, mypy, all four import contracts, migration checks, all eight API-generator tests and TypeScript passed; regenerated API types showed no changes.
- Anthony's review checked the shared role groups, the UUID-only sign-in and sign-out logging and the browser auth, and found one source of truth for roles.

**Problems found and corrections**

- None recorded.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/accounts/{roles,queries,models,apps,signals}.py`
- account role/event tests
- accounts README
- permission checks in listings/eligibility/audit/households
- `backend/iris/{settings/base,observability}.py`
- route/logging tests
- `backend/pyproject.toml`
- `docs/guides/observability.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-11 Shared role groups and authentication events (#637)**

- Level: 50% or more AI-generated
- Pull request: [#681](https://github.com/B-A-D-R-SL/iris/pull/681)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-11 Shared role groups and authentication events (#637)**

- **What the AI produced:** shared store/staff role groups and an admin check, reused by model constraints and permissions; Django session signal handlers; UUID-only success log fields; browser-only headless authentication; tests and documentation.
- **Design:** `User.Role` aliases the enum in `accounts/roles.py` so the model can import public query groups without a circular import. Both user and invitation store constraints use the same group. Audit search remains admin-only. Household staff permissions also use the shared staff group.
- **Logging:** Django signals cover browser and admin sessions once per sign-in/out. Only `iris.auth` success events can serialize a UUID `user_id`; failed attempts, anonymous sign-out, credentials and other personal details are excluded.
- **Verification:** all 1,378 backend tests passed at 94.16% coverage. Ruff, mypy, all four import contracts, migration checks, all eight API-generator tests and TypeScript passed. API types were regenerated without changes; no migration was needed. Tests cover role separation, admin access, session events, log privacy, app-route 404 responses and the browser config endpoint.

</details>

### FIX-12 Split the listing posting screen and log posting failures

**Story** [#638](https://github.com/B-A-D-R-SL/iris/issues/638) · **Pull request** [#689](https://github.com/B-A-D-R-SL/iris/pull/689) (merged Nov 13) · **Directed by** @Anthony4044 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Under Anthony's direction, Claude Code split `NewListingForm` (244 lines) into a `useNewListingMutation` hook, a `usePostingFeedback` hook and section components, split `CategoryPicker` and `FileUpload`, shortened `IntegerField` and `TextField` through the shared `useFieldWrapper`, and added a `listing_post_failed` logger event carrying only the status code. Anthony decided to log 4xx failures as warnings and 5xx or lost connections as errors, and limited the shared wrapper to the fields named in the issue.

**How we verified it**

- Every component in these files is 50 lines or fewer under ESLint `max-lines-per-function`.
- The 15 existing posting tests, axe checks included, passed unchanged, with 3 new log-event tests (503, 400, lost connection) and 1 logger test.
- All 647 frontend tests, TypeScript, ESLint, Prettier and the production build passed.

**Problems found and corrections**

- The React Compiler lint rule read the feedback state as a ref because the hook returned the scroll target in the same object; the ref is now returned separately.
- CodeRabbit found that a 400 naming no field showed no notice, a gap already on `main`; it now shows the server's message or a fallback, with 2 new tests.
- A CodeRabbit suggestion to follow an API display order instead of food first was declined: the spec asks for food first and the API has no display order.
- A teammate's review found a 201 with an unreadable body was logged like a lost connection; it now keeps 201 and logs as an error, with 2 new tests.
- The first posting test sometimes exceeded Testing Library's 1-second wait on a loaded machine; timing showed the same range on `main`, so the tests stayed unchanged.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/store/pages/{NewListing.tsx,useNewListingMutation.ts,NewListing.test.tsx}`
- `frontend/src/areas/store/components/{NewListingSections.tsx,CategoryPicker.tsx}`
- `frontend/src/shared/forms/{fieldProps.ts,TextField.tsx,IntegerField.tsx,FileUpload.tsx}`
- `frontend/src/shared/{logger.ts,logger.test.ts}`
- `frontend/src/features/listings/{api.ts,api.test.ts}`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-12 Split the listing posting screen and log posting failures (#638)**

- Level: 50% or more AI-generated
- Pull request: [#689](https://github.com/B-A-D-R-SL/iris/pull/689)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-12 Split the listing posting screen and log posting failures (#638)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: `NewListingForm` (244 lines) split into a `useNewListingMutation` hook, a `usePostingFeedback` hook and section components (notices, photo, details, pickup window, final checks); `CategoryPicker` (97) split into a grouping hook, the sheet and its parts; `FileUpload` (90) into the chosen-file row and the drop zone; `IntegerField` (57) and `TextField` (55) shortened by moving the props every field forwards into the shared `useFieldWrapper`; a `listing_post_failed` logger event carrying only the status code, with tests.
- **Owner's decisions:** log 4xx failures as warnings and 5xx or a lost connection as errors, like the backend's request logs; a lost connection is logged with `status_code: null`; only the fields named in the issue adopt the shared wrapper.
- **How we verified it:** every component in these files is 50 lines or fewer (ESLint `max-lines-per-function`); the 15 existing posting tests, axe checks included, pass without any change to them, with 3 new tests for the log event (503, 400, lost connection) and 1 logger test; all 647 frontend tests, TypeScript, ESLint, Prettier and the production build pass. Anthony's review is still to do.
- **Problems found and corrections:**
  - The React Compiler lint rule treated reading the feedback state as reading a ref, because the hook returned the scroll target inside the same object; the ref is now returned separately.
  - On a loaded machine the first posting test sometimes exceeds Testing Library's 1-second wait for the form to appear. Timing it alone showed the same range on `main` and on this branch (about 0.7 to 1 s), so the tests were left unchanged as the issue requires.
  - CodeRabbit found that a 400 naming no field (or with no JSON body) showed no notice at all, a gap already on `main`. It now shows the server's message, or "Réessayez dans quelques minutes." when there is none, with 2 new tests. A second CodeRabbit suggestion, to follow an API display order instead of food first, was declined: the spec asks for food first and the API has no display order. A teammate's review found that a 201 with an unreadable body was logged with `status_code: null`, like a lost connection; it now keeps 201 and is logged as an error, with 2 new tests.

</details>

### FIX-13 App shell: routes per area, layer rule, no placeholder routes

**Story** [#639](https://github.com/B-A-D-R-SL/iris/issues/639) · **Pull request** [#695](https://github.com/B-A-D-R-SL/iris/pull/695) (merged Nov 13) · **Directed by** @Anthony4044 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Under Anthony's direction, Claude Code moved routes into one module per area, removed placeholder routes, wrote the frontend layer rule and enforced it with ESLint, moved `CurrentUser`, roles and `AppBar` into `shared`, built role groups from the generated API `Role` type, and added phone and postal-code rules and ESLint size limits with tests. Anthony chose landing pages per role, kept `/privacy` as the one placeholder, made size limits errors now, and adopted the forms-and-fields phone and postal rules early.

**How we verified it**

- TypeScript, ESLint with the new rules on all of `src/`, Prettier on the changed files and the production build passed.
- All 721 frontend tests passed, including 16 that run ESLint on sample code to prove the layer and size rules fire.
- After CodeRabbit's review, 6 new lint tests prove that upward dynamic `import()` calls are also caught.

**Problems found and corrections**

- CodeRabbit found that `no-restricted-imports` skips dynamic `import()`, so an upward `React.lazy` import would pass; a `no-restricted-syntax` selector now applies the same rule.
- Route modules had to sit in `app`, because they use its layouts and guards.
- jsdom replaces `URL`, so the lint test now runs ESLint from `frontend/` instead of building a path.
- The failed sign-out test now looks for its alert inside the account menu, because the landing screens show their own error state in tests.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/eslint.config.js`
- `frontend/src/app/{App,App.test,navigation,navigation.test,PlaceholderScreen,RequireRole,RequireHouseholdSearch}.ts(x)`
- `frontend/src/app/routes/*.tsx`
- `frontend/src/app/layouts/{StaffLayout,MobileAreaLayout}.tsx`
- `frontend/src/shared/auth/{roles,roles.test,currentUser,currentUser.test,authContext,AuthProvider}.ts(x)`
- `frontend/src/shared/ui/{AppBar.tsx,AppBar.module.css,index.ts}`
- `frontend/src/shared/forms/{validators.ts,validators.test.tsx}`
- `frontend/src/test/{lintRules.test.ts,render.tsx}`
- `docs/guides/design-system.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-13 App shell: routes per area, layer rule, no placeholder routes (#639)**

- Level: 50% or more AI-generated
- Pull request: [#695](https://github.com/B-A-D-R-SL/iris/pull/695)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-13 App shell: routes per area, frontend layer rule, no placeholder routes (#639)**

- **What the AI produced:** with Claude Code, under Anthony Monaco's direction: routes in one module per area (`app/routes/`), so `App` and `StaffLayout` are under 50 lines; the placeholder routes and their tabs removed; the layer rule (app, areas, features, shared; never upward) written in `docs/guides/design-system.md` and enforced with ESLint `no-restricted-imports`; `CurrentUser` and the roles moved to `shared/auth`, `AppBar` to `shared/ui`; role groups and `homePathFor` built from the generated API `Role` type; phone and postal-code rules that ignore case and spacing and use the backend's Canada Post letters; ESLint limits of 50 lines per function and complexity 15 for `src/`, with tests that check the rules.
- **Owner's decisions:** beneficiaries land on `/listings` and store workers on `/store/listings/new` until their home screens exist; `/privacy` stays as the one placeholder, because the partner form's consent text links to it, and the other links to unbuilt screens are removed; the size limits are errors now, with files already over them held at today's size in a named list; the phone and postal-code checks follow forms-and-fields.md now rather than waiting for FIX-14.
- **How we verified it:** TypeScript, ESLint (with the new rules on all of `src/`), Prettier on the changed files and the production build pass; all 721 frontend tests pass, including 16 that run ESLint on sample code to prove the layer and size rules fire. Anthony's review is still to do.
- **Problems found and corrections:** route modules must sit in `app`, because they use its layouts and guards; jsdom replaces `URL`, so the lint test runs ESLint from `frontend/` instead of building a path; the landing screens show their own error state in tests, so the failed sign-out test now looks for its alert inside the account menu. CodeRabbit found that `no-restricted-imports` skips dynamic `import()`, so an upward `React.lazy` import would pass; a `no-restricted-syntax` selector now applies the same pattern, with 6 new lint tests.

</details>

### FIX-14 Shared phone and postal-code rules

**Story** [#640](https://github.com/B-A-D-R-SL/iris/issues/640) · **Pull request** [#702](https://github.com/B-A-D-R-SL/iris/pull/702) (merged Nov 15) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex wrote shared Python phone and postal-code normalizers used by Store, PartnerApplication and Household through Django, DRF and admin adapters, matching frontend helpers that keep invalid pasted input, and reversible migrations that change validator state without rewriting records. Leon approved the implementation draft before any code changed. The approved draft kept US-17 postal folding and duplicate keys, ASCII digits and incomplete walk-in drafts, and removed dormant MFA until US-09.

**How we verified it**

- Shared contract, typing, paste, API, admin, PATCH and approval tests were added; backend Ruff, mypy, four import contracts, migration and production deployment checks passed.
- After review, 60 focused backend tests and 3 postal paste cases passed; exact paste-retention tests check both stored and displayed values.
- After the size split, 94 affected frontend cases passed, and a parser confirmed all 80 test bodies, parameter tables and timeouts were unchanged.
- The two slow safety-message cases in `NewListing.test.tsx` passed with individual 15-second limits; no global timeout changed.

**Problems found and corrections**

- Contact normalization rejected input silently; review fixes log an INFO event with only an allowlisted field name, keeping the invalid input and all validation errors.
- CodeRabbit rejected fixture and reference comments as reasons for a size exception; the files were split instead, all under 500 lines with functions of at most 46 lines.
- Two slow safety-message cases timed out; they got individual 15-second limits, with every interaction and assertion kept.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/common/`
- `backend/iris/observability.py`
- household/store models
- serializers
- admin and contact tests; shared JSON contact fixtures; frontend form normalizers/fields/tests
- auth API/context/provider
- sign-in/sign-out
- translations and ESLint exemption; contact/auth/architecture/observability documentation and implementation draft. Review fixes add private rejection diagnostics and exact paste-retention assertions. New migrations update validator state without rewriting data.

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-14 Shared contact rules and auth/store cleanup (#640)**

- Level: 50% or more AI-generated (OpenAI Codex; generated migrations exempt)
- Pull request: [#702](https://github.com/B-A-D-R-SL/iris/pull/702)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-14 Shared phone/postal rules and auth/store cleanup (#640)**

- **Tool and contribution:** OpenAI Codex; 50% or more AI-generated. The user approved the implementation draft before code changes. Shared Python normalizers now serve Store, PartnerApplication and Household through Django, DRF and admin form adapters; matching frontend helpers retain invalid pasted input instead of truncating it. Reversible migrations change validator state without rewriting records.
- **Implementation decisions:** preserve US-17 postal folding and duplicate keys, use ASCII canonical digits and the existing national first-digit restriction, retain incomplete walk-in drafts, and remove dormant MFA until US-09. Generated frontend Unicode tables preserve the backend's combining classes and reject newer browser compatibility characters. Existing installed catalog messages were reused. Sign-out and the admin test were shortened; the placeholder Store API test was deleted.
- **Verification:** shared contract and typing/paste/API/admin/PATCH/approval tests were added. Backend Ruff, formatting, mypy, four import contracts, migration and production deployment checks pass; frontend TypeScript, lint and formatting checks pass. Full coverage/build outcomes and the local timeout constraint are recorded in [the implementation draft](https://github.com/B-A-D-R-SL/iris/blob/main/docs/06-planning/fix-14-contact-validation-draft.md). The owner committed the initial implementation and opened [PR #702](https://github.com/B-A-D-R-SL/iris/pull/702).
- **Timeout follow-up:** gave only the two slow safety-message cases in [NewListing.test.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/store/pages/NewListing.test.tsx) individual 15-second test limits, preserving every interaction and assertion. Only those two cases were rerun, with one worker and V8 coverage: **2 passed, 19 excluded by the name filter**, in **13.80 seconds**. No global timeout setting changed and no full suite was restarted for this fix.
- **PR #702 review follow-up:** replaced silent contact-normalization rejection with an INFO event containing only an allowlisted field name, preserving invalid input and collection of all validation errors. Exact paste-retention tests now check both stored and displayed values. The first size-check attempt added fixture/reference comments; CodeRabbit rejected those as insufficient reasons for an exception. **60 focused backend tests** passed across the targeted runs and **3 postal paste cases** passed; edited-file Ruff, mypy, ESLint and formatting checks passed. No full suite was repeated.
- **Structural size fix:** split listing posting/safety/logging cases with shared fixtures in `frontend/src/test/listingPosting.tsx`; replaced long test-suite callbacks with smaller behavior groups or named top-level cases. Split API implementation notes and architecture workflows into linked companions, retaining all original heading anchors and diagrams. Parser verification found all 80 test-registration bodies, parameter tables and timeout arguments unchanged; all affected files are below 500 lines, functions at most 46 lines and complexity at most 10. **94 distinct affected frontend cases passed across targeted runs (64 + 30)**, with one worker; TypeScript, ESLint and formatting passed. No backend or full frontend suite was repeated.

</details>

### FIX-15 Seed command boundary and household expiry

**Story** [#641](https://github.com/B-A-D-R-SL/iris/issues/641) · **Pull request** [#663](https://github.com/B-A-D-R-SL/iris/pull/663) (merged Nov 7) · **Directed by** @Lemonada10 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) produced the exception note at the top of `seed.py`, the import-linter contract that only the seed command imports module models, `households/domain/expiry.py` with `test_expiry.py`, and the matching seed, `test_seed.py`, architecture and model edits. Firas decided to keep the seed's direct writes as a documented exception, to move the expiry rule into the households domain so US-18 can reuse it, and to leave out edits that would collide with open pull requests.

**How we verified it**

- `test_expiry.py` covers month ends, leap years, year crossings, the Montreal calendar, dates without a timezone, invalid month counts and each household status.
- 881 backend tests passed at 93% coverage; Ruff, mypy, lint-imports (4 contracts kept) and `makemigrations --check` were clean.
- `manage.py seed` on a local database still gave 50 households, 30 listings and 40 reservations; trial merges with open pull requests found no new code conflicts.
- Massimo's [review](https://github.com/B-A-D-R-SL/iris/pull/663#pullrequestreview-5815036252) requested seven code changes; Firas answered and fixed each before Massimo approved.

**Problems found and corrections**

- Massimo's review found approved demo files lasted 12 months and 30 days, counted from the seed date, and `test_seed.py` mirrored the bug; both now count from approval.
- Months were counted on the UTC calendar, so 30 January 22:00 in Montreal gave 27 February; the seed now passes Montreal time, with a test.
- The seed caught every `ValueError` as a bad month count; the domain now raises `InvalidApprovedMonths`, and tests cover a missing rule and a broken count.
- The import contract covered only `iris`; it now covers `adapters` too, and `Household.Status` builds its status names from the domain constants.
- CodeRabbit flagged a minimum-month constant in `domain/` and a stale pull request link; both were removed or updated.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/management/commands/seed.py`
- `backend/modules/households/domain/expiry.py`
- `backend/modules/households/models.py`
- `backend/modules/households/tests/test_expiry.py`
- `backend/tests/test_seed.py`
- `backend/pyproject.toml`
- `docs/04-architecture/architecture.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-15 Seed command boundary and household expiry (#641)**

- Level: 50% or more AI-generated
- Pull request: [#663](https://github.com/B-A-D-R-SL/iris/pull/663)

---

**From [ai-usage-verification-1.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-1.md): FIX-15 Seed command boundary and household expiry (#641)**

- **Firas's direction:** keep the seed's direct writes as a documented exception rather than routing fictional rows through services that cannot create those states, and move the expiry rule into the households domain so US-18 can reuse it. Edits that would collide with open pull requests were left out (the households README).
- **What the AI produced:** the exception note at the top of `seed.py`; the import-linter contract "Only the seed command imports module models"; `households/domain/expiry.py` (calendar months, approved expiry, expiry per status); `test_expiry.py`; the seed changes; and the matching `test_seed.py`, `architecture.md` and model edits.
- **How we verified it:** 881 backend tests passed with 93% coverage; ruff, mypy, lint-imports (4 contracts kept) and `makemigrations --check` were clean. `manage.py seed` on a local database still gave 50 households, 30 listings and 40 reservations. Trial merges against the open pull requests found no new conflicts in code.
- **Problems found and corrections:**
  - CodeRabbit flagged a minimum-month module constant in `domain/` and a stale pull request link here; both were removed or updated.
  - MassPaol's review found that approved demo files lasted 12 months and 30 days, because the months were counted from the seed date instead of the backdated approval. `test_seed.py` built its expected value the same way, so it passed anyway. The seed now counts from the approval date, and the test fails on the old behaviour.
  - Months were counted on the UTC calendar: 30 January 22:00 in Montreal gave 27 February instead of 28 February. The seed now passes Montreal local time, and a test covers that case.
  - The seed caught every `ValueError` as a bad month count; the domain now raises `InvalidApprovedMonths` and only that is caught. Tests were added for a missing `file_validity` rule and a broken month count.
  - The contract covered `iris` only; it now covers `adapters` too. The three status names were duplicated in the domain and the model; `Household.Status` now builds them from the domain constants.

</details>

### FIX-16 One best-before rule for listings

**Story** [#642](https://github.com/B-A-D-R-SL/iris/issues/642) · **Pull request** [#696](https://github.com/B-A-D-R-SL/iris/pull/696) (merged Nov 13) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code removed the unused `validate_best_before_date` and `BestBeforeDateError` from `categories/domain/rules.py` with their tests, added named cases to `listings/tests/test_safety.py` plus one carried-over case, and pointed the reference-module guide at `listings/domain/safety.py`. Ryan chose to keep the US-34 rule, which posting already uses and which also checks rule values and date types. He reviewed the written plan, set the branch name and reviewed the changes before committing.

**How we verified it**

- Every deleted test case was matched to an existing or new case in `test_safety.py`, and a search found no remaining reference to the deleted names.
- Named cases cover same day, exact margin, one day short, a date before the pickup end, food without a date, and non-food with and without one.
- In local Docker, Ruff, mypy, four import contracts and the migration check passed; 104 safety and categories tests and the full suite (2,022 tests, 95.65%) passed.
- One unrelated WSGI connection test failed locally because `settings/local.py` sets `CONN_MAX_AGE = 0`; CI runs it with the test settings.

**Problems found and corrections**

- The first plan named the branch after the bare `FIX-xx-name` remote branches instead of the team's `fix/` prefix; Ryan corrected it before the branch was created.


<details>
<summary>Original record, moved from the repository</summary>

**From [ai-usage-verification-2.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-2.md): FIX-16 One best-before rule for listings (#642)**

- **Tool and level:** Claude Code, 50% or more AI-generated.
- **What the AI produced:** removal of the unused `validate_best_before_date` and
  `BestBeforeDateError` from `categories/domain/rules.py` and of their tests in
  `categories/tests/test_rules.py`; named test cases in `listings/tests/test_safety.py`
  (same day, exact margin, one day short, non-food) plus one new case carried over from
  the deleted tests (a date before the pickup end with a margin above 0); and the
  reference-module guide now pointing at `listings/domain/safety.py`.
- **Developer direction:** Ryan chose to keep the US-34 rule in `listings/domain/safety.py`,
  which posting already uses and which also checks rule values and date types, and to
  delete the categories copy. He reviewed the written plan, set the branch name
  (`fix/FIX-16-one-best-before-rule`) and asked to review the changes before committing.
- **How we verified it:** every deleted test case was matched to an existing or new case in
  `test_safety.py` (food without a date, same day, exact margin, one day short, before the
  pickup end, non-food with and without a date, negative margin through `read_settings`).
  A search finds no remaining reference to the deleted names. In the local Docker
  backend: Ruff lint and format, mypy, the four import-linter contracts and the
  missing-migration check pass; the safety and categories tests pass (104); the full
  suite passes 2,022 tests at 95.65% coverage. One unrelated test,
  `test_wsgi_reuses_database_connection_between_http_requests`, fails locally because
  `settings/local.py` sets `CONN_MAX_AGE = 0`; this change touches neither settings nor
  households, and CI runs it with the test settings.
- **Problems found and corrections:** the first plan named the branch after the bare
  `FIX-xx-name` branches on the remote instead of the team pack's `fix/` prefix; Ryan
  corrected it before the branch was created.

AI-assisted files for this entry:

- `backend/modules/categories/domain/rules.py`
- `backend/modules/categories/tests/test_rules.py` (deleted)
- `backend/modules/listings/tests/test_safety.py`
- `docs/guides/reference-module.md`
- `docs/05-process/ai-usage-verification-2.md`

</details>

### FIX-17 CI security gates: secret scanning and ZAP baseline

**Story** [#643](https://github.com/B-A-D-R-SL/iris/issues/643) · **Pull request** [#676](https://github.com/B-A-D-R-SL/iris/pull/676) (merged Nov 13) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote, from Ammar's instructions, a `check --deploy` CI step for production settings, a `secret-scan` job running gitleaks 8.30.1 checked against its SHA-256, and a `zap-baseline` job that scans a seeded backend with ZAP 2.17.0 and fails on unaccepted High-risk alerts through `zap_gate.py`. Ammar chose the exact gitleaks release over gitleaks-action, which needs a licence for organisations, reviewed the code line by line and tested it manually.

**How we verified it**

- `test_zap_gate.py` covers comment lines, High-risk blocking, accepted alerts, lower risks passing, exit codes and a missing report.
- `test_ci_scan_settings.py` checks that the scan settings equal production except `SECURE_SSL_REDIRECT`, keep `DEBUG` off and still refuse a short `DJANGO_SECRET_KEY`.
- Locally, gitleaks found no leaks in the full history and caught a planted key, `check --deploy` failed with a short key, and ZAP reported no High-risk alert.
- Anthony [approved](https://github.com/B-A-D-R-SL/iris/pull/676#pullrequestreview-5885555828) after checking the workflow, the gitleaks allowlist and the ZAP report; the SonarCloud gate passed with 100% coverage on new code.

**Problems found and corrections**

- CodeRabbit found that gitleaks skipped secrets appearing only in merge commits; both scans now pass `--diff-merges=first-parent`, checked on a throwaway repository.
- SonarCloud flagged path injection, non-HTTPS redirects and a world-writable folder; the gate now takes no path arguments, `curl` is HTTPS-only and ZAP's user owns the folder.
- The first full-history gitleaks run found 6 false positives (the public Azurite key, made-up test passwords); they were accepted in `.gitleaks.toml`, keeping provider-specific rules.
- CodeRabbit's request to make the scans required checks was deferred: it is a ruleset setting, added by an admin after merge so open PRs stay unblocked.

<details>
<summary>Files with substantial AI help</summary>

- `.github/workflows/ci.yml`
- `.github/scripts/{zap_gate,test_zap_gate}.py`
- `.gitleaks.toml`
- `.zap/rules.tsv`
- `backend/iris/settings/ci_scan.py`
- `backend/tests/test_ci_scan_settings.py`
- `README.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-17 CI security gates: gitleaks and ZAP baseline (#643)**

- Level: 50% or more AI-generated
- Pull request: [#676](https://github.com/B-A-D-R-SL/iris/pull/676)

</details>

### FIX-19 Performance and naming pages; naming and complexity in Ruff

**Story** [#645](https://github.com/B-A-D-R-SL/iris/issues/645) · **Pull request** [#720](https://github.com/B-A-D-R-SL/iris/pull/720) (merged Nov 15) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code turned on Ruff's naming (`N`) and complexity (`C901`, limit 15) rules. It found that the audit table had no search index and that the date filter would have blocked one anyway, then added two indexes and a time-range filter. It wrote the query-count and timed audit tests and the [[Performance]] and [[Naming Conventions]] pages. Exceptions keep names without the `Error` suffix, documented on the naming page, instead of 26 renames.

**How we verified it**

- `tests/test_lint_rules.py` lints sample code with the project's Ruff settings. Complexity 15 passes and 16 fails, and names that break PEP 8 fail. It failed before the rules were turned on.
- `audit/tests/test_search_performance.py`: `EXPLAIN` showed a sequential scan of the audit table before the indexes. On 100,010 events, the 95th percentile went from 104 ms to 12 ms. A page takes two queries, however many events there are.
- The Montreal day across the November 1 clock change passed before and after the date-filter change.
- `test_fix19_posting_takes_a_fixed_number_of_queries`: 35 queries, with 0 or 10 earlier listings.
- Ryan's [review](https://github.com/B-A-D-R-SL/iris/pull/720#pullrequestreview-5913119987) checked the migration, that the time range means the same as the old date filter, the tests' assertions and the reason for turning off N818. It found the first two problems below.

**Problems found and corrections**

- The first timed test had three problems. It picked a household with no event in the week it searched. It counted the cold first request (about 1 second of URL loading) as a search. It took a 95th percentile from 18 samples that came out above the maximum. It now takes a household from that week's events, logs the cold request separately and uses an inclusive percentile.
- The new indexes changed the order in which PostgreSQL returned audit events to a test that didn't order them, so `test_suspension_api.py` failed in CI. That test and the shared approval test helper now order by `created_at` and `pk`.
- The time range added a day to the end date, so `?to=9999-12-31` caused a 500 error (that day has no next day). That end date now sets no upper bound, and a test covers the first and last possible dates.

<details>
<summary>Files with substantial AI help</summary>

- `backend/pyproject.toml`, `backend/adapters/photos.py`, `backend/tests/test_lint_rules.py`
- `backend/modules/audit/{models.py,queries.py,migrations/0009_search_indexes.py}`
- `backend/modules/audit/tests/{test_search_performance.py,test_search_api.py}`
- `backend/modules/listings/tests/test_post_listing_api.py`
- `backend/modules/households/tests/{test_suspension_api.py,approval/helpers.py}`
- Wiki: [[Performance]], [[Naming Conventions]]

</details>

### FIX-21 Split the mock notice page-drawing functions

**Story** [#647](https://github.com/B-A-D-R-SL/iris/issues/647) · **Pull request** [#667](https://github.com/B-A-D-R-SL/iris/pull/667) (merged Nov 10) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) split `_draw_cover_page` and `_draw_calculation_page` into one helper per page block, wrote the four functions that choose text and row order (`review_message`, `important_message`, `calculation_order`, `change_explanation`), and wrote `tests/test_layout.py` before the code. The canvas calls kept their order, so the 50 committed notices stayed byte-identical, and the longest function in `layout.py` is now 19 lines.

**How we verified it**

- `test_committed_output_is_up_to_date` regenerated the 50 notices and still matched the committed files byte for byte.
- Seven deliberate bugs were each caught: five by the new tests, and two drawing changes (row spacing, explanation gap) by the committed-output test.
- 34 tests passed and Ruff was clean in local runs, because CI does not run this tool's tests.
- Danial's review checked the helper split and the edge-case tests for TP-1 line order and missing declared lines before approving.

**Problems found and corrections**

- A planned test that "377.1" sorts as a number could never fail, as real line numbers have three digits; a test placing a declared-only line in number order replaced it.

<details>
<summary>Files with substantial AI help</summary>

- `tools/mock_notices/layout.py`
- `tools/mock_notices/tests/test_layout.py`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-21 Split the mock notice page-drawing functions (#647)**

- Level: 50% or more AI-generated
- Pull request: [#667](https://github.com/B-A-D-R-SL/iris/pull/667)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-21 Split the mock notice page-drawing functions (#647)**

- **What the AI produced:** the split of `_draw_cover_page` and `_draw_calculation_page` into one helper per block of the page; the four functions that choose the text and row order (`review_message`, `important_message`, `calculation_order`, `change_explanation`); and `tests/test_layout.py`, written before the code.
- **How we verified it:** `test_committed_output_is_up_to_date` regenerates the 50 notices and still matches the committed files byte for byte. Seven deliberate bugs were each caught: five by the new tests, and two drawing changes (row spacing and the gap above the explanation) by the committed-output test. 34 tests passed and ruff was clean; these were local runs, because CI does not run this tool's tests.
- **Problems found and corrections:** the first plan had a test that "377.1" sorts as a number rather than as text. Every real line number has three digits, so both orders agree and that test could never fail. It was replaced by a test that a line only declared is placed in number order.

</details>

### FIX-23 Frontend development dependency security

**Story** [#614](https://github.com/B-A-D-R-SL/iris/issues/614) · **Pull request** [#680](https://github.com/B-A-D-R-SL/iris/pull/680) (merged Nov 11) · **Directed by** @VladShteren · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code (Anthropic) added scoped pnpm overrides for jsdom's Undici 8.12.4 and openapi-typescript's Undici 6.29.1, regenerated the lockfile, wrote an HTTP redirect regression test that uses Undici without Node's built-in fetch, and classified that standalone runner as a test for Sonar. The approach kept openapi-typescript 6.7.6 and TypeScript 6 compatible, removed the old busboy dependency, and picked up the November 5 security fixes.

**How we verified it**

- Frozen install, dependency tree, ESLint, Prettier, TypeScript, build, unchanged generated API types and all 9 generator tests passed.
- All 443 frontend tests passed at 93.68% statement coverage, run with four workers after three tests timed out with the default 30.
- The audit showed no Undici or busboy findings; two existing findings remain (Zod 4.6.5 high, minimatch 10.2.6 moderate).
- Ryan's review confirmed the overrides fix the Undici and busboy alerts, the lockfile matches, and the redirect test checks Undici 6 under openapi-typescript.

**Problems found and corrections**

- None recorded.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/package.json`
- `frontend/scripts/test-api-generation.mjs`
- `sonar-project.properties`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-23 Frontend development dependency security (#614)**

- Level: 50% or more AI-generated; lockfile exempt
- Pull request: [#680](https://github.com/B-A-D-R-SL/iris/pull/680)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-23 Frontend development dependency security (#614)**

- **What the AI produced:** scoped pnpm overrides for jsdom's Undici 8.12.4 and openapi-typescript's Undici 6.29.1, the regenerated lockfile, an HTTP redirect regression test that uses Undici without Node's built-in fetch, and Sonar test classification for that standalone runner.
- **Why:** keep openapi-typescript 6.7.6 and TypeScript 6 compatible. Undici 6.29.1 removes the old busboy dependency. Undici 8.12.4 also covers the November 5 security fixes published after this issue.
- **Verification:** frozen install, dependency tree, ESLint, Prettier, TypeScript, build, unchanged generated API types, all 9 generator tests, and all 443 frontend tests passed (93.68% statement coverage). The coverage run used four workers after three tests timed out with the default 30 workers.
- **Audit:** no Undici or busboy findings remain. The full development audit still reports two existing findings: Zod 4.6.5 (high, GHSA-mrhx-c7xc-m3w5) and minimatch 10.2.6 (moderate, GHSA-g3hv-75wg-m249). GitHub alerts must be checked again after merging into main.

</details>

### FIX-24 Dockerfile hardening

**Story** [#615](https://github.com/B-A-D-R-SL/iris/issues/615) · **Pull request** [#711](https://github.com/B-A-D-R-SL/iris/pull/711) (merged Nov 15) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex made both images run as non-root users with restricted copies and recursive credential and output ignores, made Python installs use wheels only, disabled frontend lifecycle scripts, added Compose host UID/GID mapping, and wrote a CI smoke runner that exercises real disposable images and services. Leon approved the implementation plan before any change. After Ryan's review, a separate runtime image built from the frozen lock without dev dependencies became the default backend target.

**How we verified it**

- The full disposable smoke runner passed with all six services, non-root identities, excluded credential canaries, protected Python dependencies and Watch add, edit and delete.
- Image tests try to append to, chmod and delete packaged backend files and require refusal; nine offline HTTP-boundary tests and Ruff passed.
- Clean builds, strict production deployment checks, 15 shared-contact tests, 47 photo tests (97.56% focused coverage) and frontend lint, type and build checks passed.
- Ryan's three review comments were all judged relevant and fixed; the complete smoke suite then passed with both backend targets.

**Problems found and corrections**

- Review corrections kept the root-owned Python environment outside source mounts, allowed an existing non-root group ID, and stopped the actual Watch process during cleanup.
- Sonar found three low-severity security findings; packaged files are now root-owned and read-only, and HTTP probes allow only a numeric loopback port and three fixed paths.
- Ryan's review moved backend ignores to the context root and kept tests, tools, uv and dependency metadata out of the runtime image's final layers.
- Sonar flagged a synthetic password in the offline runtime probe's PostgreSQL URL; the probe now uses a password-free URL and asserts no database connection opens.
- The first full frontend run hit nine UI timeouts and lacked the contact fixture; after a read-only mount fix, all 48 contact and nine timed-out cases passed.

<details>
<summary>Files with substantial AI help</summary>

- Backend/frontend Dockerfiles and ignore files
- Compose and sample environment
- CI container smoke runner and HTTP boundary tests
- frontend API-generation tests
- README and container/production guides
- this record.

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-24 Dockerfile hardening (#615)**

- Level: 50% or more AI-generated (OpenAI Codex)
- Pull request: [#711](https://github.com/B-A-D-R-SL/iris/pull/711)

---

**From [ai-usage-verification-3.md](https://github.com/B-A-D-R-SL/iris/blob/9d07a4968c33b1a6fb333d2f923161a2bd5fc7ed/docs/05-process/ai-usage-verification-3.md): FIX-24 Dockerfile hardening (#615)**

- **Tool and contribution:** OpenAI Codex; 50% or more AI-generated. The user approved the implementation plan before changes. Both images now use non-root accounts, restricted copies and recursive credential/output ignores; Python installs use wheels only and frontend installs disable lifecycle scripts. Compose supports Linux host UID/GID mapping, and CI exercises real disposable images and services.
- **Review corrections:** preserve the root-owned Python environment outside source mounts, allow an existing non-root group ID, and terminate the actual Watch process during cleanup. Read-only mounts provide shared contact fixtures and the Unicode reference table to documented container tests. API security tests pass empty stdin only when the output target must be rejected before schema reading; exit-status, error-message and unchanged-file assertions remain intact.
- **Verification:** clean image builds, strict production deployment checks, backend shared-contact tests (15), photo tests (47; 97.56% focused coverage), frontend lint/format/type checks and production build pass. The initial full frontend run passed 857 cases, hit nine UI timeouts and lacked the shared-contact fixture. After the mount fix, all 48 contact cases and the nine timed-out cases passed in a focused single-worker run; the full suite was not repeated. The image smoke tests pass eight API-generation cases (the host-Python case is deliberately skipped with stdin) and 80 focused Vitest cases with V8 coverage. [Container verification and staging boundaries](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/container-hardening.md).
- **Compose verification:** the complete disposable smoke runner passed with all six services, non-root identities, excluded credential canaries, protected Python dependencies, writable developer outputs, Watch add/edit/delete, and frontend replacement after a dependency-manifest change. Its containers, volumes and network were removed after the run. Local Docker lacks Buildx, so this run selected the legacy builder with `DOCKER_BUILDKIT=0`; the Dockerfile checks themselves required no build exceptions.
- **External acceptance:** the live SET-17 staging rollout and zero-vulnerability SonarQube Cloud result on `main` require deployment/merge verification; local checks do not establish those outcomes.
- **PR #711 Sonar follow-up:** the review identified three low-severity security findings and fourteen Bash conditional suggestions. Packaged backend files and all parent directories now stay root-owned and read-only; the image tests attempt append, chmod and deletion and require refusal. HTTP probes now validate a numeric loopback port, allow only three fixed paths and disable curl configuration, proxies and redirects. Outer Bash conditionals use the double-bracket test; embedded POSIX-shell checks remain compatible. Nine offline boundary tests and Ruff lint/format checks pass. The full image/Compose suite passed again, including the source modification refusals, normal bind-mounted developer writes and Watch synchronization/rebuild. CI runs the new tests before the image/Compose suite; no scanner exclusions, suppressions or accepted-issue overrides were added.
- **PR #711 human review follow-up:** all three of Ryan's comments were relevant. Backend environment/generated-output ignores now apply at the context root; recursive credential and tool-cache exclusions remain. Compose selects the development target, while a normal backend build defaults to a separate runtime image using the frozen lock with `--no-dev`. Application tests, repository tools, uv and dependency metadata never enter its final layers. The FIX-24 history moved here, with its heading and link retained in `AI_USAGE.md`. The complete smoke suite passed with both backend targets, nested resource canaries, real seed/translation/template/migration files, protected sources, production setup without a database connection, and production deployment/seed checks against the disposable database. Development checks still passed: 47 photo tests, eight API-generation cases, 80 focused Vitest cases, frontend build and Watch synchronization/rebuild. Nine offline HTTP-boundary tests, shell syntax, Compose configuration and whitespace checks passed. The first local image build ran out of host disk space; after removing unused build cache, the suite passed with serial legacy-builder builds.
- **Runtime smoke credential correction:** CI passed all application/container checks after merging the latest `main`, but Sonar identified the synthetic password in the offline runtime probe's PostgreSQL URL. The probe now supplies a password-free URL: it runs without a network and asserts Django opens no database connection. Online deployment and seed checks still receive the disposable database credentials through configuration; no scanner suppression was added.

</details>

### FIX-25 Dependabot and dependency audits for every project

**Story** [#616](https://github.com/B-A-D-R-SL/iris/issues/616) · **Pull request** [#724](https://github.com/B-A-D-R-SL/iris/pull/724) (merged Nov 15) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code built FIX-25 from the issue: `dependabot.yml` (grouped weekly uv, npm and GitHub Actions updates), the `dependency-audit.yml` workflow (`pip-audit` on every uv project, `tools/` included, and `pnpm audit` with development dependencies), the Dependabot exception in Commit policy, a test that every locked project is covered, and the README section. Ammar decided to audit development dependencies in a non-required workflow, then reviewed and audited the code.

**How we verified it**

- `test_dependency_coverage.py` (9 tests) fails when a tracked `uv.lock` or `pnpm-lock.yaml` is missing from `dependabot.yml` or from the audit workflow. Removing `tools/notice_reading_spike` from a copy of `dependabot.yml` made it fail and name the project.
- The workflow's steps were run locally. Before FIX-31 merged, the audit caught `pyasn1` 0.6.4 in the reading spike and `zod` 4.6.5 in the frontend dev tools. On the merged branch, every project passes.
- The Commit policy exception was simulated in a throwaway repository: Dependabot's own commit is skipped, and a person's commit on the same pull request is still checked.
- All 81 `.github/scripts` tests and Ruff lint and format pass.

**Problems found and corrections**

- The issue names Dependabot's `pip` ecosystem. The `uv` ecosystem is used instead, because `pip` would update `pyproject.toml` without `uv.lock` and break `uv sync --locked` in CI.
- The AI's first lock file fix (`pnpm update --depth Infinity`) also bumped `@babel/runtime`. FIX-31 fixed the same advisories on `main` in the meantime, so the lock files were restored to `main` and the pull request changes none.
- A review against the CodeRabbit checks before the pull request opened, which Ammar asked for and checked, found that:
  - the first Commit policy change skipped the whole job on Dependabot pull requests, so a person's commit pushed onto one went unchecked. It now skips only Dependabot's own commits;
  - two tests only checked truthy values; they now check exact sets;
  - a push to `main` could cancel the weekly scheduled audit; only pull request runs are cancelled now;
  - the deprecated `America/Montreal` time zone became `America/Toronto`, and the local `pip-audit` command was pinned.
- CodeRabbit's [review](https://github.com/B-A-D-R-SL/iris/pull/724#discussion_r4580999038) found that the GitHub Actions group had no `update-types`, so it would bundle major Action updates, against the one-PR-per-major rule. The AI's own review had missed it. The group now takes only minor and patch updates, and the coverage test requires that of every group; it fails on the old configuration.

<details>
<summary>Files with substantial AI help</summary>

- `.github/dependabot.yml`
- `.github/workflows/{dependency-audit,commit-policy}.yml`
- `.github/scripts/test_dependency_coverage.py`
- `README.md`

</details>

### FIX-29 Audit the walk-in notice and decision summary screens

**Story** [#713](https://github.com/B-A-D-R-SL/iris/issues/713) · **Pull request** [#715](https://github.com/B-A-D-R-SL/iris/pull/715) (merged Nov 15) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code added audit events to three walk-in endpoints that recorded nothing: `view` events on the notices list and decision summary, and an `update` event in the same transaction as recording a notice. It made `audited_file_response` the single rule for the three reads, recording only on GET after serialization. Massimo raised the gap while documenting security status for FIX-20 and had the audit tests written first.

**How we verified it**

- Audit tests were written first and watched failing (7 failures); each read and notice recording now records exactly one event with the right action, actor and role.
- Refused requests, HEAD probes and a failed audit write record and disclose nothing, for intake workers and admins on all three reads.
- The full backend suite passed 3,369 tests (5 skipped) at 96.0% coverage in the Linux container; Ruff, mypy and four import contracts passed.
- Danial's [review](https://github.com/B-A-D-R-SL/iris/pull/715#pullrequestreview-5909385572) found no functional or security blocker and requested more test coverage, then approved after the fixes.

**Problems found and corrections**

- Danial's [review](https://github.com/B-A-D-R-SL/iris/pull/715#discussion_r4577268209) found the decision summary missing from the shared audit tests; they now cover it for both roles, refusals, HEAD probes and a failed audit.
- Danial [suggested](https://github.com/B-A-D-R-SL/iris/pull/715#discussion_r4577273691) preventing caching of income responses; the notices list and decision summary now send `Cache-Control: private, no-store`, with tests asserting the header.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/households/{notice_services.py,api/views.py,api/notice_views.py,api/approval_views.py,README.md}`
- `backend/modules/households/tests/{test_walk_in_audit,test_walk_in_approve_api}.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/household-api.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-29 Audit the walk-in notice and decision summary screens (#713)**

- Level: 50% or more AI-generated (Claude Code)
- Pull request: The pull request that closes #713. Verified by the audit tests written first and watched failing: each read and notice recording records one event, while refused requests, HEAD probes and a failed audit write record and disclose nothing. Review fixes from Danial on the PR add the decision summary to the shared audit tests (both roles, refusals, HEAD, failed audit) and send `Cache-Control: private, no-store` on the notices list and decision summary, with tests asserting the header

</details>

### FIX-30 Require consent before recording a walk-in notice

**Story** [#714](https://github.com/B-A-D-R-SL/iris/issues/714) · **Pull request** [#716](https://github.com/B-A-D-R-SL/iris/pull/716) (merged Nov 15) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code made `notice_services._notice_member` refuse a walk-in notice until the draft records data-processing consent, checking before the file is stored and again under the household row lock, and removing the stored file if consent disappears. It added `Household.has_data_processing_consent` as the one consent rule, reused by submission, plus the French message and a `consented` factory trait. Massimo raised the PRV-02 gap while documenting privacy status for FIX-20.

**How we verified it**

- Tests written first failed with 201 before the fix; a notice without consent is now refused in French before any upload.
- `test_prv_02_consent_withdrawn_during_the_upload_still_refuses` shows consent removed mid-upload is caught under the row lock and the stored file removed.
- Mutation checks: removing the early check fails the first test, and checking only the consent time fails the missing-text-version case.
- 3,352 backend tests passed on Windows (95.9% coverage); 16 Windows-only failures in unchanged SET-17 tests pass in the Linux container.

**Problems found and corrections**

- Danial's [review](https://github.com/B-A-D-R-SL/iris/pull/716#discussion_r4577329437) found the refusal test checked only current notices; it now compares every notice row and audit event before and after a refusal.
- He also asked to test a missing consent time and a missing text version separately; a mutation keeping only the time check now fails.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/households/{models.py,services.py,notice_services.py,README.md,locale/fr/LC_MESSAGES/django.po}`
- `backend/modules/households/tests/{factories.py,notices/conftest.py,notices/test_record_notice.py,test_walk_in_holder_edits.py,test_walk_in_notice_safety.py}`
- `docs/02-requirements/business-rules.md`

</details>

<details>
<summary>Original record, moved from the repository</summary>

**From the AI_USAGE.md table: FIX-30 Require consent before recording a walk-in notice (#714)**

- Level: 50% or more AI-generated (Claude Code); compiled catalog exempt
- Pull request: The pull request that closes #714. Verified by tests written first and watched failing (201 before the fix): a notice without consent is refused in French before any upload, and consent withdrawn during the upload is caught under the row lock and the file removed. A mutation check confirmed that removing the early check fails the first test. Review fixes from Danial on the PR test a missing consent time and a missing text version separately (a mutation keeping only the time fails), and compare every notice row and audit event of the household before and after a refusal

</details>

### FIX-31 Clear the last SonarCloud issues and Dependabot alerts

**Story** [#717](https://github.com/B-A-D-R-SL/iris/issues/717) · **Pull request** [#721](https://github.com/B-A-D-R-SL/iris/pull/721) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code listed the open SonarCloud issues and Dependabot alerts, wrote the FIX-31 issue and fixed each one. It removed the `User.Role` alias, so code uses `UserRole` (other modules import it from `accounts.queries`), and rewrote the email pattern to run in linear time. It also updated pyasn1, minimatch (eslint 10.15 plus one scoped override) and Zod. The alias was removed rather than the warning hidden, and the dev audit's Zod advisory was added to the issue.

**How we verified it**

- `validators.test.tsx`: tests written first failed on the old pattern. It accepted `a@b..ca`, `a@.b.ca` and `a@b.ca.`, and took 8.9 s on 100,000 dots; the new one is under 100 ms and gives the French message.
- `test_role_groups.py::test_one_role_enum_and_no_case_only_alias` failed while `User.Role` existed. It also checks that the field's choices come from `queries.UserRole`.
- 3,387 backend tests and all frontend tests, lint, types and build passed. The household search load test misses 500 ms on the laptop on `main` too, and passes in CI.
- `pnpm audit` with development dependencies and `pip-audit` on the spike find no known vulnerability. SonarCloud shows 0 new issues on the PR.
- Ryan's [review](https://github.com/B-A-D-R-SL/iris/pull/721#pullrequestreview-5913183328) checked that nothing outside accounts uses `accounts.roles` or `User.Role`, and that the lockfile only moves eslint, minimatch and Zod.

**Problems found and corrections**

- The AI's rename script also rewrote the new test's docstring and added a duplicate import. Fixed by hand.
- A partial `__all__` in `accounts/queries.py` would have hidden its public functions. Dropped.
- `pnpm update --depth Infinity` also bumped `@babel/runtime` into a second copy. The lock was rebuilt from `main` and only Zod refreshed.
- Ryan's review: the long-input test used 50,000 dots, not the 100,000 in #717, and only checked `not.toBeNull()`. It now uses 100,000 and checks the message. He also asked why the minimatch override is there; the README now lists each override and when to remove it. The record moved from `AI_USAGE.md` to this page.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/shared/forms/{validators.ts,validators.test.tsx}`
- `backend/modules/accounts/{models.py,queries.py,services.py,README.md}`
- `backend/modules/accounts/tests/{factories.py,test_accounts.py,test_api.py,test_invitation_logging.py,test_invitations.py,test_role_groups.py}`
- `backend/modules/reservations/tests/{conftest.py,test_pickup_api.py,test_pickup_service.py}`
- `backend/modules/stores/tests/{conftest.py,test_application_decisions.py,test_application_recovery.py,test_staff_application_api.py,test_staff_store_api.py,test_store_admin_service.py}`
- `backend/iris/management/commands/seed.py`, `backend/tests/{test_api.py,test_endpoint_access.py,test_seed.py}`
- `backend/pyproject.toml`, `frontend/package.json`, `README.md`
- Generated lockfiles (exempt): `frontend/pnpm-lock.yaml`, `tools/notice_reading_spike/uv.lock`

</details>

### FIX-32 Bring the repository documents in line with the code for Release 1

**Story** [#739](https://github.com/B-A-D-R-SL/iris/issues/739) · **Pull request** [#742](https://github.com/B-A-D-R-SL/iris/pull/742) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** From Massimo's Release 1 audit, Claude Code found the documents that disagreed with the code and rewrote them: README, the architecture docs and ADR notes, the overview, glossary, business rules (including a new permission matrix built from the DRF permission classes and route guards), forms and guides. It also removed empty files and the leftover eligibility plan. Massimo chose the scope, checked the findings and split the commits.

**How we verified it**

- @RyanCheung03's approving review checked the README steps and required checks, two permission-matrix rows against the views' `permission_classes`, the workflow 6 consent and audit steps against `notice_services.py`, and that nothing linked to the deleted files ([review](https://github.com/B-A-D-R-SL/iris/pull/742)).
- A script checked every relative link and anchor in the changed files: 0 broken. Required CI checks passed.

**Problems found and corrections**

- The AI's brief said households "can't sign in". Walk-in approval does create an account and email an invitation; it just isn't linked to the household (US-93). Massimo caught it and the wording was fixed everywhere before merge (`acb7440`).
- The first commits put the file deletions into the README commit; they were redone so each commit holds only its own files.
- While checking, the AI found that `business-rules.md` itself was wrong in four places (approval of `review_required` files, a nightly expiry job that doesn't exist, the unbuilt "today's pickups" fallback, a wrong file path); these were corrected against the code.

<details>
<summary>Files with substantial AI help</summary>

- `README.md`
- `backend/pyproject.toml`
- `docs/01-project/glossary.md`, `docs/01-project/overview.md`
- `docs/02-requirements/business-rules.md`, `docs/02-requirements/forms-and-fields.md`
- `docs/03-design/verification/SET-34/affected-screens.md`
- `docs/04-architecture/adr-set17-student-staging.md`, `architecture-initial-draft.md`, `architecture-workflows.md`, `architecture.md`, `workflow-diagrams.md`
- `docs/05-process/how-we-work.md`, `docs/05-process/review-rules.md`
- `docs/06-planning/iteration-2.md`, `docs/README.md`, `docs/adr/0001-tech-stack.md`
- `docs/guides/api-generation.md`, `auth-routing.md`, `container-hardening.md`, `design-system.md`, `listing-photo-storage.md`, `listing-posting.md`
- `docs/usability/time-to-post.md`

</details>

### FIX-33 List the AI tools in AI_USAGE.md

**Story** [#740](https://github.com/B-A-D-R-SL/iris/issues/740) · **Pull request** [#741](https://github.com/B-A-D-R-SL/iris/pull/741) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote the tools table in `AI_USAGE.md` (the rubric reads the tools from that file) from the wiki's AI Usage page, after checking CodeRabbit's two commits and Copilot's reviews in the history, and wrote the exception note in `AGENTS.md` and `AI_USAGE.md`. Massimo decided to keep entries in the wiki only and to merge past the by-design `pr-policy` failure.

**How we verified it**

- @RyanCheung03's approving review compared the table with the wiki's "Tools we use" table, checked that no entries were added, and opened the five iteration links ([review](https://github.com/B-A-D-R-SL/iris/pull/741)).
- The bypass reason was posted on the pull request before merging.

**Problems found and corrections**

- CodeRabbit flagged that `AGENTS.md` said `AI_USAGE.md` "only points" to the wiki, so the table contradicted the team's policy. The exception was written into `AGENTS.md` and `AI_USAGE.md` (`180522c`) and the thread resolved.

<details>
<summary>Files with substantial AI help</summary>

- `AI_USAGE.md`
- `AGENTS.md`

</details>

### FIX-34 Describe the admin merge bypass and the AI_USAGE.md tools list in the contributor docs

**Story** [#743](https://github.com/B-A-D-R-SL/iris/issues/743) · **Pull request** [#744](https://github.com/B-A-D-R-SL/iris/pull/744) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code expanded `CONTRIBUTING.md` into a short summary of the branch, commit, pull request, review and merge rules, and described when the new admin merge bypass may be used (only for a by-design or external check failure, never to skip review, reason posted on the pull request) in it, the README and `how-we-work.md`. Massimo set the bypass rule.

**How we verified it**

- The ruleset settings described (4 required checks, 1 approval after the last push, resolved threads, admin bypass for pull requests only) were read back from ruleset 25370900 with `gh api`.
- @RyanCheung03's approving review checked `CONTRIBUTING.md` against the PR template and the `commit-msg` hook, the ruleset settings it describes, and the new links, and re-approved after `a53ba97` ([review](https://github.com/B-A-D-R-SL/iris/pull/744)). CodeRabbit approved after the fix.

**Problems found and corrections**

- CodeRabbit noted that the commit format didn't say the scope must start with a lowercase letter and hold only lowercase letters, digits and hyphens, which the hook enforces. Added in `a53ba97`.

<details>
<summary>Files with substantial AI help</summary>

- `CONTRIBUTING.md`
- `README.md`
- `docs/05-process/how-we-work.md`
- `docs/README.md`
- `.claude/skills/create-pr/SKILL.md`

</details>
