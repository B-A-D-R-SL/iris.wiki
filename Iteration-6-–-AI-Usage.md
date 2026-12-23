**Release 2** · December 2 to 15, 2026 · [Iteration 6 milestone](https://github.com/B-A-D-R-SL/iris/milestone/36)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-02 Create a household account](#us-02-create-a-household-account) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#811](https://github.com/B-A-D-R-SL/iris/pull/811) |
| [FIX-28 Split the screens still over the size limits](#fix-28-split-the-screens-still-over-the-size-limits) | @ammarranko | Claude Code (Anthropic) | 50% or more | [#817](https://github.com/B-A-D-R-SL/iris/pull/817) |
| [US-27 Status and expiry on the home screen](#us-27-status-and-expiry-on-the-home-screen) | @VladShteren | OpenAI Codex | 50% or more | [#827](https://github.com/B-A-D-R-SL/iris/pull/827) |
| [US-06 Store manager invites store staff](#us-06-store-manager-invites-store-staff) | @leonlolleonlol | OpenAI Codex | 50% or more | [#828](https://github.com/B-A-D-R-SL/iris/pull/828) |
| [US-46 Close reservations when the window ends](#us-46-close-reservations-when-the-window-ends) | @markantoun0 | OpenAI Codex | 50% or more | [#832](https://github.com/B-A-D-R-SL/iris/pull/832) |
| [US-43 Cancel a reservation](#us-43-cancel-a-reservation) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#838](https://github.com/B-A-D-R-SL/iris/pull/838) |
| [US-28 Expired files limited automatically](#us-28-expired-files-limited-automatically) | @Lemonada10 | To confirm | 50% or more | [#835](https://github.com/B-A-D-R-SL/iris/pull/835), [#839](https://github.com/B-A-D-R-SL/iris/pull/839) |
| [US-42 QR code and confirmation email](#us-42-qr-code-and-confirmation-email) | @Anthony4044 | To confirm | 50% or more | [#829](https://github.com/B-A-D-R-SL/iris/pull/829) |
| [US-58 Pickup window reminder](#us-58-pickup-window-reminder) | @DaniK1001 | To confirm | 50% or more | [#816](https://github.com/B-A-D-R-SL/iris/pull/816) |
| [US-61 Failed emails listed for staff](#us-61-failed-emails-listed-for-staff) | @Reuven01 | To confirm | 50% or more | [#836](https://github.com/B-A-D-R-SL/iris/pull/836) |
| [FIX-37 Clear the dependency audit failures on main and keep Dependabot's frontend lockfiles valid](#fix-37-clear-the-dependency-audit-failures-on-main-and-keep-dependabots-frontend-lockfiles-valid) | @ammarranko | To confirm | 50% or more | [#813](https://github.com/B-A-D-R-SL/iris/pull/813) |

Entries marked "To confirm" were written from their pull requests on December 23, 2026. Their owner still has to confirm the AI tool.

## User stories

### US-02 Create a household account

**Story** [#426](https://github.com/B-A-D-R-SL/iris/issues/426) (task [#760](https://github.com/B-A-D-R-SL/iris/issues/760)) · **Pull request** [#811](https://github.com/B-A-D-R-SL/iris/pull/811) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote the online sign-up and the mandatory email confirmation: the allauth signup form and settings, the opt-in email trust and the migration that keep existing accounts signing in, invitations that replace an unconfirmed sign-up, the `account_exists` email, the US-93 refusal for unconfirmed accounts, the `/sign-up` and `/verify-email` pages, sign-in's unconfirmed message, tests and docs. I chose mandatory confirmation that blocks sign-in, refusing staff links to unconfirmed accounts, and a confirm button instead of confirming on load.

**How we verified it**

- `modules/accounts/tests/signup/`: every field rule, the 24-hour boundary (24 h confirms, 24 h + 1 s is refused), same and other browser, a key used twice, each signed-in role, the same answer for an existing email, and a PostgreSQL journey from sign-up to `GET /api/me/` with a mixed-case email.
- `test_trusted_emails.py` (no existing account path is locked out, and an account saved any other way must confirm), `signup/test_invitation_after_signup.py` and `households/tests/linking/test_unconfirmed_account.py` (staff cannot link an unconfirmed account, in both languages).
- Frontend `SignUp.test.tsx`, `VerifyEmail.test.tsx`, `SignIn.unconfirmed.test.tsx`, `signup.test.ts`, with axe checks; the flow was walked once in the running app with Mailpit.
- A fresh AI reviewer read the whole branch before the PR; its findings are below. Teammate review: @ammarranko's [review](https://github.com/B-A-D-R-SL/iris/pull/811#pullrequestreview-6200961135) requested four changes; they and the corrections are below. @ammarranko then [approved](https://github.com/B-A-D-R-SL/iris/pull/811#pullrequestreview-6208857108) the corrections before the merge.

**Problems found and corrections**

- allauth's headless signup validates the password without the user, so "similar to the email" never applied; the signup form re-checks it.
- The emailed link encodes the key (`%3A`); the first tests read it raw and got 400. The tests now decode it, and the page test opens an encoded link.
- Walking the flow in the app showed the JSON log formatter dropped `user_id` from `signup_completed` and `email_confirmed`; the tests had only checked the log record. Fixed with a formatter test.
- The review found allauth strips spaces around passwords while the client counted them and the README said they were kept; the client now counts the trimmed length and a test pins the stripping.
- The review found that someone signing up again with an existing account's email had no way forward; the "check your email" screen now points to sign-in and password reset without revealing whether the account exists.
- CodeRabbit's [review](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955974) found that the migration skipped existing accounts whose only address was unverified, so those accounts could no longer sign in. The migration now verifies each account's sign-in address ([d3abf25](https://github.com/B-A-D-R-SL/iris/commit/d3abf25a0898902f3e0a52f873ea0130d9edab3e)), and two tests in `test_trusted_emails.py` cover it.
- CodeRabbit [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955983) that the staff refusal message offered a password reset instead of confirming, but a reset does not confirm the email. Confirming is now the required step, and the reset an extra step for someone who did not create the account ([5bf422a](https://github.com/B-A-D-R-SL/iris/commit/5bf422a6383d4a11a3a64b8e5a1f3779b9853076)). We rejected its [suggestion](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808956000) to drop the reset: confirming alone would leave the account with a password another person set.
- CodeRabbit [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955988) that the sign-up "check the fields" notice stayed after the visitor fixed the fields. Any edit now clears it ([27bfa11](https://github.com/B-A-D-R-SL/iris/commit/27bfa11004c252f5398aa259607af48bbeae5b96)), and a new test in `SignUp.test.tsx` covers it.
- CodeRabbit [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808956006) that the unconfirmed sign-in message said a new link was sent, even within the 3-minute wait when none is. It now says the link stays valid 24 hours and that signing in again after 3 minutes sends a new one ([f7066a5](https://github.com/B-A-D-R-SL/iris/commit/f7066a5a54aebbcce3f36440d2932d734c22dc6b)).
- @ammarranko [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439454) that an online sign-up nobody confirmed blocked every invitation for that email for good. Accepting an invitation now replaces an unconfirmed account, because the link proves the email; a confirmed account, or one other records point to, keeps it ([c36fc5d](https://github.com/B-A-D-R-SL/iris/commit/c36fc5d4b5f3242a8f18b02289a73c333fe58ccf)). The first test of the fix showed the invitation preflight refused the same case, so walk-in approval skipped its invitation; `test_invitation_after_signup.py` covers both.
- @ammarranko [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439460) that new accounts were trusted unless an unsaved flag, set in one place, said otherwise, so any other way of creating an account would silently skip confirmation. Trust is now opt-in: only `create_user`, `seed` and `create_dev_admin` confirm the email ([ffc221a](https://github.com/B-A-D-R-SL/iris/commit/ffc221a4aacbd8e6255e3a6e22d88add84fd0ae6)), and a test checks that an account saved any other way has no verified address.
- @ammarranko [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439463) that dropping allauth's "account already exists" email protected nothing, since it goes only to the address's owner, and left the owner no way to find out. This corrects our choice: it is now the bilingual `account_exists` email with a password-reset link ([8bc17bc](https://github.com/B-A-D-R-SL/iris/commit/8bc17bc0f50b314bb0b0f4cedf526acd36b0e00c)).
- @ammarranko [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4809439465) that an existing email got its answer faster, because allauth skips hashing the password, so the timing revealed which emails have accounts. The form now hashes on that path too ([ecf1cde](https://github.com/B-A-D-R-SL/iris/commit/ecf1cdeaeaf622429da408ca34a4edf030f71bd1)); a test counts one hash on both paths and failed before the fix.
- CodeRabbit's second review [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4813609937) that the compensating hash also ran for a refused form, but only for an existing email, so a refused sign-up still told the two apart by timing. It now runs only once the form passes validation ([f78f6bb](https://github.com/B-A-D-R-SL/iris/commit/f78f6bb9898bb9bbd3755ae22860c1fba25a3885)), and a test checks that a refused sign-up hashes nothing for either email.
- CodeRabbit [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4813609940) that acceptance locked the user row while confirming an email saves only the address row, so a confirmation committing between the read and the delete removed a just-confirmed account. Acceptance now re-reads the addresses under a lock ([94c4f6c](https://github.com/B-A-D-R-SL/iris/commit/94c4f6c25d8e002acd8b696af1be8cb9d845c627)); a test confirms the email right after the first read. It also [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4813609947) that BR-INV-003 still contradicted BR-SIGNUP-005 ([82436ee](https://github.com/B-A-D-R-SL/iris/commit/82436ee80dc550eedec12f7a4a9600449430f0de)).
- CodeRabbit's pre-merge checks found that the confirmation page dropped a failed profile reload without logging it (now the `email_confirmation_profile_unavailable` warning, [c3dbee1](https://github.com/B-A-D-R-SL/iris/commit/c3dbee18498456dedbbbea9df848a7b702322e15)), a test that only compared a setting with a constant (removed), and an invitation email test that only called the preflight: it now sends the email through the worker, and fails if the old preflight is restored ([61fdfb0](https://github.com/B-A-D-R-SL/iris/commit/61fdfb04317bd00db1701a3426cbc74346dec7fd)).
- CodeRabbit's third review [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717805) that migration 0007 would abort if another account had already verified an account's sign-in address as an extra one (allauth allows one verified row per email). We decided the sign-in address belongs to its account: the other account's copy is set unverified first ([c75ff51](https://github.com/B-A-D-R-SL/iris/commit/c75ff515787fa36ed147704f586ef821e385558f)). A test covers a missing and an unverified sign-in row, and it raised the IntegrityError before the fix.
- It also [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717808) that issuing and sending an invitation counted only a verified sign-in address as confirmed, while acceptance counted any verified address. Acceptance now checks the sign-in address only ([142cf11](https://github.com/B-A-D-R-SL/iris/commit/142cf1195188adeddcf2ded4c956305286d0be69)). We kept the narrower rule because household linking must not trust an account that never proved this email.
- It [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717800) that the `account_exists` email used the browser's language, because allauth names no account for it. The adapter now looks up the account and uses its saved language ([9ebb67e](https://github.com/B-A-D-R-SL/iris/commit/9ebb67e9d815325070f3d4c1c5508739a8640cc4)). Smaller fixes:
  - `create_user` saves the account and its address in one transaction ([ebdbc54](https://github.com/B-A-D-R-SL/iris/commit/ebdbc546c669935b39733caa456067b34ef3c7fa)).
  - The terms checkbox has `aria-required` ([40e6a07](https://github.com/B-A-D-R-SL/iris/commit/40e6a0747219f5f3ae3236936d9096e6555f57b1)).
  - The check-email page no longer promises a 24-hour link, which an existing account's reset email doesn't have ([64f0a90](https://github.com/B-A-D-R-SL/iris/commit/64f0a9001d5a62966efbdb3f976f749e8566b1c1)).
  - The README no longer says that email is skipped ([d0d8b76](https://github.com/B-A-D-R-SL/iris/commit/d0d8b76b157381d58cb9b5c1e7f461ddc463cb61)).

  We rejected its [suggestion](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814717817) to read the 10-character password minimum from the RuleSet: it is Django's password validator setting, which the server enforces.
- CodeRabbit's fourth review [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814948508) the same conflict on invitations: if another account had verified the invited email as an extra address, acceptance hit the constraint and could never complete. `trust_email` now applies the migration's rule ([ba556b2](https://github.com/B-A-D-R-SL/iris/commit/ba556b20e60e6ae990186b168cd04cc4eb1a9465)); a test accepts such an invitation, and it raised the IntegrityError before the fix. Smaller fixes:
  - The terms checkbox now sets `aria-invalid` when unticked; Mantine shows the error but does not set it ([326437c](https://github.com/B-A-D-R-SL/iris/commit/326437cd44df235831870cca50e68243651d6e94)).
  - The dev admin test only counted verified addresses, and the seed test had the same gap; both now check the sign-in address ([64f8c7a](https://github.com/B-A-D-R-SL/iris/commit/64f8c7a533aac16dcd8187dba132e17be25cf62f)).
  - BR-SIGNUP-005 and its restatements now say that an unconfirmed account whose records block its deletion is kept, and the invitation stays unused ([09f830d](https://github.com/B-A-D-R-SL/iris/commit/09f830d94e15d5542686a7a0ee348b5b4647d875)).
  - Its size check flagged two test blocks over 50 lines; they are split ([62616ac](https://github.com/B-A-D-R-SL/iris/commit/62616acf9dfdd4bb41166499e3014f02a67f7525)).

  We rejected its [suggestion](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4814948505) to make migration 0007's reverse restore the unverified copies: that would first need the owner's sign-in row unverified again, which locks the owner out while confirmation is required.
- CodeRabbit's last comments [found](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4815233791) that a slow confirmation could redirect a visitor who had already opened another page; it now redirects only while the page is open ([215b053](https://github.com/B-A-D-R-SL/iris/commit/215b053cb2f72c1cc122ce17055b8381bb5bf578)), and a test that leaves for the privacy page failed before the fix. It also found doc gaps in BR-HH-ACCOUNT-004, the acceptance error table, the routing guide and the language default ([972e6f3](https://github.com/B-A-D-R-SL/iris/commit/972e6f3dbf64b7d7f73207f4a51f882c2ce05e4f)). We kept the language starting on the page's language, so a visitor who switched to English starts on English, and reworded BR-SIGNUP-001 to match. We left its [concurrent sign-up race](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4815233760) as a follow-up: the database already prevents a duplicate account.
- Deferred: CodeRabbit [asked](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955993) for the terms link to open the terms of use, not only the privacy policy. The terms exist only as an English draft ([[End-User License Agreement]]), and Iris must show an approved French version first (Charter of the French language, s. 55).

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/management/commands/create_dev_admin.py`
- `backend/iris/management/commands/seed.py`
- `backend/iris/observability.py`
- `backend/iris/settings/base.py`
- `backend/modules/accounts/README.md`
- `backend/modules/accounts/adapter.py`
- `backend/modules/accounts/forms.py`
- `backend/modules/accounts/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/accounts/migrations/0007_confirm_existing_emails.py`
- `backend/modules/accounts/models.py`
- `backend/modules/accounts/queries.py`
- `backend/modules/accounts/services.py`
- `backend/modules/accounts/signals.py`
- `backend/modules/accounts/tests/signup/__init__.py`
- `backend/modules/accounts/tests/signup/conftest.py`
- `backend/modules/accounts/tests/signup/helpers.py`
- `backend/modules/accounts/tests/signup/test_access.py`
- `backend/modules/accounts/tests/signup/test_confirmation.py`
- `backend/modules/accounts/tests/signup/test_fields.py`
- `backend/modules/accounts/tests/signup/test_invitation_after_signup.py`
- `backend/modules/accounts/tests/signup/test_journey.py`
- `backend/modules/accounts/tests/test_account_for_email.py`
- `backend/modules/accounts/tests/test_accounts.py`
- `backend/modules/accounts/tests/test_notification_adapter.py`
- `backend/modules/accounts/tests/test_trusted_emails.py`
- `backend/modules/households/README.md`
- `backend/modules/households/account_link_queries.py`
- `backend/modules/households/account_link_services.py`
- `backend/modules/households/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/households/tests/linking/test_unconfirmed_account.py`
- `backend/modules/notifications/README.md`
- `backend/modules/notifications/rendering.py`
- `backend/modules/notifications/templates/notifications/en/account_confirmation_body.txt`
- `backend/modules/notifications/templates/notifications/en/account_exists_body.txt`
- `backend/modules/notifications/templates/notifications/en/account_exists_subject.txt`
- `backend/modules/notifications/templates/notifications/fr/account_confirmation_body.txt`
- `backend/modules/notifications/templates/notifications/fr/account_exists_body.txt`
- `backend/modules/notifications/templates/notifications/fr/account_exists_subject.txt`
- `backend/modules/notifications/tests/test_email_privacy.py`
- `backend/modules/notifications/tests/test_rendering.py`
- `backend/pyproject.toml`
- `backend/tests/test_observability.py`
- `backend/tests/test_platform_setup.py`
- `backend/tests/test_seed.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`
- `docs/03-design/database-schema.md`
- `docs/03-design/domain-model.md`
- `docs/03-design/household-api.md`
- `docs/04-architecture/architecture.md`
- `docs/guides/auth-routing.md`
- `docs/guides/observability.md`
- `frontend/src/app/App.test.tsx`
- `frontend/src/app/routes/publicRoutes.tsx`
- `frontend/src/areas/public/WelcomePage.tsx`
- `frontend/src/areas/public/pages/CheckEmail.tsx`
- `frontend/src/areas/public/pages/SignIn.test.tsx`
- `frontend/src/areas/public/pages/SignIn.tsx`
- `frontend/src/areas/public/pages/SignIn.unconfirmed.test.tsx`
- `frontend/src/areas/public/pages/SignUp.test.tsx`
- `frontend/src/areas/public/pages/SignUp.tsx`
- `frontend/src/areas/public/pages/SignUpFields.tsx`
- `frontend/src/areas/public/pages/VerifyEmail.test.tsx`
- `frontend/src/areas/public/pages/VerifyEmail.tsx`
- `frontend/src/areas/public/pages/signUpForm.ts`
- `frontend/src/areas/staff/pages/HouseholdAccount.test.tsx`
- `frontend/src/areas/staff/pages/HouseholdAccount.tsx`
- `frontend/src/features/accounts/passwordReset.ts`
- `frontend/src/features/accounts/signup.test.ts`
- `frontend/src/features/accounts/signup.ts`
- `frontend/src/shared/auth/api.test.ts`
- `frontend/src/shared/auth/api.ts`
- `frontend/src/shared/i18n/en/household.json`
- `frontend/src/shared/i18n/en/public.json`
- `frontend/src/shared/i18n/fr/household.json`
- `frontend/src/shared/i18n/fr/public.json`
- `frontend/src/shared/logger.ts`

</details>

### US-06 Store manager invites store staff

**Story** [#433](https://github.com/B-A-D-R-SL/iris/issues/433) (unit-tests task [#767](https://github.com/B-A-D-R-SL/iris/issues/767)) · **Pull request** [#828](https://github.com/B-A-D-R-SL/iris/pull/828) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Codex drafted the plan and implemented the bilingual Team screen, the own-store API, invitation delivery, staff removal, tests and documentation. I approved the scope for managers to invite staff and managers and remove staff from their own store. I directed the review fixes for pending invitations, delivery feedback and restoration of removed staff through a same-store invitation.

**How we verified it**

- `store_team/test_api.py`, `test_concurrency.py` and `test_workflow.py` cover role and store restrictions, simultaneous invitations for the same email, delivery failures, and session revocation. `test_invitation_actions.py` and `test_restoration.py` verify that resend and cancellation invalidate old links and that restoration keeps the account while old sessions stay invalid.
- `Team.test.tsx`, `TeamRemoval.test.tsx`, `TeamPendingInvitations.test.tsx` and `teamApi.test.ts` exercise bilingual errors, delivery feedback, confirmation dialogs and stale-session safeguards. 634 targeted backend tests and 123 frontend tests passed locally.
- The final backend, frontend and dependency audit jobs passed, along with the SonarQube quality gate. Ammar approved the fixes after reviewing the invitation and removal flows. [CI checks](https://github.com/B-A-D-R-SL/iris/pull/828/checks) · [Ammar’s approval](https://github.com/B-A-D-R-SL/iris/pull/828#pullrequestreview-6316835186)

**Problems found and corrections**

- CodeRabbit flagged duplicate enforcement that relied on a store lock, invitations that could get stuck after a queue failure, and Team visibility hardcoded in React. The database now enforces pending-invitation uniqueness, a failed enqueue can be recovered through a new link, and the API supplies the Team capability and available roles. [CodeRabbit review](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4900980181) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/9b5cdfa)
- The new uniqueness constraint exposed a regression in the second partner-invitation resend, which tried to move the expiry of an already expired link forward. Resend now expires only live links. [Failing backend job](https://github.com/B-A-D-R-SL/iris/actions/runs/49037559919/job/150835963691) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/e0ea4c7)
- CodeRabbit found that a French refusal could remain visible after switching to English and that JSON parse errors were discarded silently. The screen now uses a translated fallback after a language change, and parsing failures log an event name and HTTP status. [Inline finding](https://github.com/B-A-D-R-SL/iris/pull/828#discussion_r4901239831) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/dc9caf5)
- Ammar found that removal was irreversible, pending invitations were invisible, and immediate delivery failures looked like success. A removed staff member can now set a new password through a same-store invitation. Managers can see, resend and cancel pending links, including manager invitations before acceptance. The follow-up also added invitation-role audit metadata, a language choice and UUID validation. [Ammar’s review](https://github.com/B-A-D-R-SL/iris/pull/828#pullrequestreview-6316607399) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/37a4a02)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/accounts/api/{serializers,team_serializers,team_views,urls,views}.py`
- `backend/modules/accounts/{models,queries,services,team_services}.py` and the team invitation migrations
- `backend/modules/accounts/tests/store_team/` and `backend/tests/test_endpoint_access.py`
- `backend/modules/audit/services.py` and `backend/modules/notifications/{outcomes,services,tasks}.py`
- `frontend/src/app/navigation.ts` and `frontend/src/app/routes/{StoreTeamRoute,storeRoutes}.tsx`
- `frontend/src/areas/store/components/{TeamInviteForm,TeamPendingInvitations,TeamRoster}.tsx`
- `frontend/src/areas/store/pages/{Team,Team.test,TeamPendingInvitations.test,TeamRemoval.test}.tsx`
- `frontend/src/features/stores/{teamApi,teamApi.test,useStoreTeamMutation}.ts`
- `frontend/src/shared/i18n/{en,fr}/store.json`
- `docs/02-requirements/{business-rules,forms-and-fields}.md` and `docs/03-design/{api,database-schema,domain-model}.md`

</details>

### US-43 Cancel a reservation

**Story** [#519](https://github.com/B-A-D-R-SL/iris/issues/519) · **Pull request** [#838](https://github.com/B-A-D-R-SL/iris/pull/838) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote the plan, the cancellation rule, service and endpoint, the cancel button and dialog, the tests and the documentation. Ryan approved the plan and decided that a late cancellation also returns the units and that no cancellation date is stored. The team decided that a file only has to be valid when reserving.

**How we verified it**

- `test_cancellation_domain.py` and `test_cancel_service.py`: the exact start and end of the pickup window, every refusal, and the units returned.
- `test_cancel_api.py`: access for each role, French and English messages, and a second household reserving the cancelled unit.
- `test_cancel_reservation_concurrency.py`: cancelling at the same moment as another cancel, a pickup confirmation or a store deactivation.
- `cancel.test.ts` and `ReservationsCancel.test.tsx`: both dialogs, retry after an error, double submit and accessibility.
- Ryan tried the flow in the running app before, during and after pickup, and checked the English screens.

**Problems found and corrections**

- The new endpoint was missing from the access inventory; `test_endpoint_access.py` caught it and it was added.
- In the browser, a French closing quotation mark wrapped onto its own line; non-breaking spaces fixed it.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/reservations/domain/cancellation.py`
- `backend/modules/reservations/cancellation_services.py`
- `backend/modules/reservations/api/cancel_views.py`
- `backend/modules/reservations/api/cancel_serializers.py`
- `frontend/src/features/reservations/cancel.ts`
- `frontend/src/areas/household/useCancelReservation.ts`
- `frontend/src/areas/household/components/CancelReservationDialog.tsx`
- `frontend/src/areas/household/components/ReservationCard.tsx`
- `frontend/src/areas/household/pages/Reservations.tsx`
- The test files named above

</details>

### US-28 Expired files limited automatically

**Story** [#483](https://github.com/B-A-D-R-SL/iris/issues/483) (task [#762](https://github.com/B-A-D-R-SL/iris/issues/762)) · **Pull request** [#835](https://github.com/B-A-D-R-SL/iris/pull/835) and [#839](https://github.com/B-A-D-R-SL/iris/pull/839) · **Directed by** @Lemonada10 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the job that runs at 02:00 in Montréal and marks approved files past their expiry date as "renewal needed", and its tests. A first pull request (#835) only tested the refusals and the history that already existed. It was reverted, and #839 delivered the job and the tests together.

**How we verified it**

- `test_nightly_expiry.py`: 02:00 on normal days and on the days the clocks change, every file status, repeated runs, a file changed while the job runs.
- `test_household_expiry_api.py`: the real worker, then a refused reservation and an unchanged history.
- Reviews by [@ammarranko](https://github.com/B-A-D-R-SL/iris/pull/835#pullrequestreview-6361843181) on #835 and [@markantoun0](https://github.com/B-A-D-R-SL/iris/pull/839#pullrequestreview-6364863704) on #839.

**Problems found and corrections**

- The first pull request left out the nightly job, so the story was reopened. [`45b69f9`](https://github.com/B-A-D-R-SL/iris/commit/45b69f9) · [`7dfab0a`](https://github.com/B-A-D-R-SL/iris/commit/7dfab0a)
- Two CodeRabbit suggestions on the tests were rejected with a reason. [First](https://github.com/B-A-D-R-SL/iris/pull/839#discussion_r4940869332) · [second](https://github.com/B-A-D-R-SL/iris/pull/839#discussion_r4940872550)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/reservations/tests/test_household_expiry_api.py`
- `backend/modules/households/README.md`
- `backend/modules/households/domain/expiry.py`
- `backend/modules/households/services.py`
- `backend/modules/households/tasks.py`
- `backend/modules/households/tests/test_nightly_expiry.py`
- `docs/02-requirements/business-rules.md`

</details>

### US-42 QR code and confirmation email

**Story** [#518](https://github.com/B-A-D-R-SL/iris/issues/518) (task [#763](https://github.com/B-A-D-R-SL/iris/issues/763)) · **Pull request** [#829](https://github.com/B-A-D-R-SL/iris/pull/829) · **Directed by** @Anthony4044 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the QR code shown after reserving and in "Mes réservations", the confirmation email with the store, its address, the pickup window and the code, and the tests. The QR code is drawn with `@zxing/browser`, which the store's scanner already uses, so there is no new runtime dependency.

**How we verified it**

- `test_reservation_confirmation_email.py` and `test_pickup_details.py`: the text in both languages, personal fields refused, invalid values refused, pickup times when the clocks change.
- `test_confirmation_email_api.py`: from the reservation request to the delivered email.
- `qr.test.ts`: the image is decoded and gives back the reservation and its code.
- Review by [@Lemonada10](https://github.com/B-A-D-R-SL/iris/pull/829#pullrequestreview-6321404452).

**Problems found and corrections**

- Pickup times were ambiguous on the night the clocks go back. [Review](https://github.com/B-A-D-R-SL/iris/pull/829#discussion_r4905283111) · [`9512fa3`](https://github.com/B-A-D-R-SL/iris/commit/9512fa3)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/queries.py`
- `backend/modules/listings/README.md`
- `backend/modules/notifications/README.md`
- `backend/modules/notifications/rendering.py`
- `backend/modules/notifications/domain/__init__.py`
- `backend/modules/notifications/domain/pickup_details.py`
- `backend/modules/notifications/templates/notifications/en/reservation_confirmed_body.txt`
- `backend/modules/notifications/templates/notifications/fr/reservation_confirmed_body.txt`
- `backend/modules/notifications/tests/test_email_privacy.py`
- `backend/modules/notifications/tests/test_pickup_details.py`
- `backend/modules/notifications/tests/test_rendering.py`
- `backend/modules/notifications/tests/test_reservation_confirmation_email.py`
- `backend/modules/reservations/README.md`
- `backend/modules/reservations/services.py`
- `backend/modules/reservations/domain/confirmation.py`
- `backend/modules/reservations/tests/test_confirmation_domain.py`
- `backend/modules/reservations/tests/test_confirmation_email_api.py`
- `backend/modules/reservations/tests/test_reserve_confirmation.py`
- `backend/pyproject.toml`
- `docs/02-requirements/business-rules.md`
- `frontend/package.json`
- `frontend/src/areas/household/components/ReservationCard.tsx`
- `frontend/src/areas/household/pages/ListingDetailReserve.test.tsx`
- `frontend/src/areas/household/pages/Reservations.test.tsx`
- `frontend/src/areas/household/pages/Reservations.tsx`
- `frontend/src/features/reservations/PickupCode.module.css`
- `frontend/src/features/reservations/PickupCode.tsx`
- `frontend/src/features/reservations/PickupQr.tsx`
- `frontend/src/features/reservations/qr.test.ts`
- `frontend/src/features/reservations/qr.ts`
- `frontend/src/features/reservations/ReservationCode.test.tsx`
- `frontend/src/features/reservations/ReservationCode.tsx`
- `frontend/src/features/reservations/ReservationConfirmation.module.css`
- `frontend/src/features/reservations/ReservationConfirmation.tsx`
- `frontend/src/shared/i18n/en/household.json`
- `frontend/src/shared/i18n/fr/household.json`
- `frontend/src/test/qr.ts`

</details>

### US-58 Pickup window reminder

**Story** [#542](https://github.com/B-A-D-R-SL/iris/issues/542) (task [#766](https://github.com/B-A-D-R-SL/iris/issues/766)) · **Pull request** [#816](https://github.com/B-A-D-R-SL/iris/pull/816) · **Directed by** @DaniK1001 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the job that looks every minute for pickup windows that have opened, the reminder email in French and English with the store, the item and the closing time, the migration and the tests. A household gets one reminder per listing and pickup window, which a database constraint guarantees.

**How we verified it**

- `test_pickup_reminders.py`: both ends of the window, every reservation status, repeated scans, retries.
- `test_pickup_reminder_groups.py`, `_locking.py`, `_migration.py` and `_cleanup.py`: one reminder per window, no deadlock with a cancellation, existing data migrated, finished jobs deleted.
- `test_pickup_window_email.py`: the content in both languages.
- Review by [@ammarranko](https://github.com/B-A-D-R-SL/iris/pull/816#pullrequestreview-6213139868), with four points.

**Problems found and corrections**

- The reminder did not say which reservation, store or time it was about. [Review](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778216) · [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1)
- Households without an email were checked again every minute, and the cleanup of `notifications` depended on `reservations`. [Review](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778218), [review](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778224) · [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1)
- A reminder and a cancellation at the same time could block each other. Reproduced first, then fixed by locking in the same order. [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1)
- The AI's working notes had been added under `docs/`. They were removed. [Review](https://github.com/B-A-D-R-SL/iris/pull/816#discussion_r4818778227) · [`27988c1`](https://github.com/B-A-D-R-SL/iris/commit/27988c1)

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/observability.py`
- `backend/modules/households/queries.py`
- `backend/modules/households/services.py`
- `backend/modules/listings/queries.py`
- `backend/modules/notifications/README.md`
- `backend/modules/notifications/rendering.py`
- `backend/modules/notifications/templates/notifications/en/pickup_window_open_body.txt`
- `backend/modules/notifications/templates/notifications/fr/pickup_window_open_body.txt`
- `backend/modules/notifications/tests/test_email_privacy.py`
- `backend/modules/notifications/tests/test_pickup_window_email.py`
- `backend/modules/notifications/tests/test_rendering.py`
- `backend/modules/reservations/README.md`
- `backend/modules/reservations/migrations/0003_reservation_pickup_reminder_queued_at.py`
- `backend/modules/reservations/migrations/0004_pickup_reminder.py`
- `backend/modules/reservations/models.py`
- `backend/modules/reservations/services.py`
- `backend/modules/reservations/tasks.py`
- `backend/modules/reservations/tests/test_pickup_reminder_cleanup.py`
- `backend/modules/reservations/tests/test_pickup_reminder_groups.py`
- `backend/modules/reservations/tests/test_pickup_reminder_locking.py`
- `backend/modules/reservations/tests/test_pickup_reminder_migration.py`
- `backend/modules/reservations/tests/test_pickup_reminders.py`
- `backend/pyproject.toml`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/database-schema.md`

</details>

### US-61 Failed emails listed for staff

**Story** [#545](https://github.com/B-A-D-R-SL/iris/issues/545) (task [#768](https://github.com/B-A-D-R-SL/iris/issues/768)) · **Pull request** [#836](https://github.com/B-A-D-R-SL/iris/pull/836) · **Directed by** @Reuven01 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the endpoint that receives Azure's reports of undelivered emails, the check of their signature, the page where administrators see the failed emails (recipient and template, never the content), and the tests.

**How we verified it**

- `test_acs_bounces.py`: from the signed report to the administrator's list; refused tokens, a change of signing key, badly formed reports, a report that arrives before the email is saved.
- `test_failed_email_api.py` and `FailedEmails.test.tsx`: administrators only, and no content shown.
- Review by [@DaniK1001](https://github.com/B-A-D-R-SL/iris/pull/836#pullrequestreview-6344482372), with five points, each checked by running the code.
- Not verified with the real Azure service yet: it needs the staging environment.

**Problems found and corrections**

- One badly formed report lost the valid ones sent with it, an ID repeated by the provider could send an email again, an invalid character caused a server error, and the list could stay in the browser's cache. [Review](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924305727) · [`51e6ce7`](https://github.com/B-A-D-R-SL/iris/commit/51e6ce7)
- Reports were lost while Microsoft changed its signing keys. [Review](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924161404) · [`106a43b`](https://github.com/B-A-D-R-SL/iris/commit/106a43b)
- The names of the emails were technical and not translated. [Review](https://github.com/B-A-D-R-SL/iris/pull/836#discussion_r4924161418) · [`60b5bec`](https://github.com/B-A-D-R-SL/iris/commit/60b5bec)
- The function that checks a report was too complex (17, now 12), and database failures were not handled. The reviewer pushed this fix. [Note](https://github.com/B-A-D-R-SL/iris/pull/836#issuecomment-7753208853) · [`8303f55`](https://github.com/B-A-D-R-SL/iris/commit/8303f55)

<details>
<summary>Files with substantial AI help</summary>

- `backend/.env.example`
- `backend/adapters/entra_keys.py`
- `backend/adapters/mailer/azure.py`
- `backend/adapters/mailer/base.py`
- `backend/adapters/mailer/fake.py`
- `backend/adapters/mailer/smtp.py`
- `backend/iris/settings/base.py`
- `backend/iris/urls.py`
- `backend/modules/notifications/README.md`
- `backend/modules/notifications/api/__init__.py`
- `backend/modules/notifications/api/event_grid.py`
- `backend/modules/notifications/api/event_grid_auth.py`
- `backend/modules/notifications/api/urls.py`
- `backend/modules/notifications/api/views.py`
- `backend/modules/notifications/bounces.py`
- `backend/modules/notifications/migrations/0002_acs_bounce_metadata.py`
- `backend/modules/notifications/models.py`
- `backend/modules/notifications/recipients.py`
- `backend/modules/notifications/tasks.py`
- `backend/modules/notifications/tests/test_acs_bounces.py`
- `backend/modules/notifications/tests/test_delivery.py`
- `backend/pyproject.toml`
- `backend/tests/test_endpoint_access.py`
- `backend/tests/test_failed_email_api.py`
- `backend/tests/test_mailer.py`
- `backend/tests/test_mailers.py`
- `backend/tests/test_platform_setup.py`
- `backend/uv.lock`
- `docs/02-requirements/business-rules.md`
- `frontend/src/app/App.test.tsx`
- `frontend/src/app/navigation.ts`
- `frontend/src/app/routes/staffRoutes.tsx`
- `frontend/src/areas/staff/pages/FailedEmails.test.tsx`
- `frontend/src/areas/staff/pages/FailedEmails.tsx`
- `frontend/src/shared/api/generated.d.ts`
- `frontend/src/shared/i18n/en/common.json`
- `frontend/src/shared/i18n/en/staff.json`
- `frontend/src/shared/i18n/fr/common.json`
- `frontend/src/shared/i18n/fr/staff.json`

</details>

## Fixes

### FIX-28 Split the screens still over the size limits

**Story** [#694](https://github.com/B-A-D-R-SL/iris/issues/694) · **Pull request** [#817](https://github.com/B-A-D-R-SL/iris/pull/817) · **Directed by** @ammarranko · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code split the last four screens held in `OVER_THE_LIMIT`: `HolderStep`, `MembersStep` and `ReviewStep` into smaller components, and `CategoryDialog`'s form and save into a `useCategorySave` hook. It then emptied the list and updated the size guide. It also wrote the tests, and the review fixes below. I chose to keep the split's markup, text and behaviour the same, and to send the household limit from the server rather than keep a copy in the screen.

**How we verified it**

- ESLint with `OVER_THE_LIMIT` empty: every frontend function is 50 lines or fewer, complexity 15 or less. The other existing walk-in and category tests still pass; `walkInForm.test.ts` "allows 14 other people and refuses a 15th" is replaced, since the screen no longer counts people.
- `CategoriesPage.test.tsx`: a 400 with no matching field, a network failure, and a 409 or 500 refusal all show in the dialog, which keeps what was typed. `WalkInMembers.test.tsx`: the add-person button turns off at the server's limit (15, or 3) and stays on with no limit; the review step shows "Montréal (QC) H2X 1Y4".
- `test_household_size.py`: the draft returns the published limit, or `null` without one (BR-HH-001).
- Each new test failed against a deliberately broken copy of the code it covers.
- @MassPaol's [review](https://github.com/B-A-D-R-SL/iris/pull/817#pullrequestreview-6212498257) checked that each split renders the same markup, props and order, and that the tests fail when the limit check or messages are broken. It requested the changes below.

**Problems found and corrections**

- CodeRabbit's "Error And Edge Tests" check found that the moved save paths and the add-person limit had no tests. Tests were added ([ea9ef78](https://github.com/B-A-D-R-SL/iris/commit/ea9ef7893453fb08105cf9993abe19ad5dafb1b9), [409feae](https://github.com/B-A-D-R-SL/iris/commit/409feae0b04dfb709602e2e6c3b389238929d90b)).
- @MassPaol found that the walk-in screen hard-coded the household limit (`MAX_OTHER_MEMBERS = 14`) while the server reads it from the RuleSet (review rules 2 and 8), and that the new test locked the copy in place. The draft now returns `max_people`, the screen uses it, and the screen no longer counts people itself ([92a1127](https://github.com/B-A-D-R-SL/iris/commit/92a1127c2c3e1ce6b7c691b874bd0bc08806e7ef)). The issue predates this fix.
- @MassPaol [found](https://github.com/B-A-D-R-SL/iris/pull/817#discussion_r4818268446) that the review step's "(QC)" bypassed translations (review rule 7). The city line and province now come from translations ([7f3107f](https://github.com/B-A-D-R-SL/iris/commit/7f3107fc96779ef9e23c3682dd79f818d051fae8)).
- @MassPaol [found](https://github.com/B-A-D-R-SL/iris/pull/817#discussion_r4818264177) that `useCategorySave` had no test for a refusal other than 400. A test now covers it ([1e81e79](https://github.com/B-A-D-R-SL/iris/commit/1e81e79ed0b8be8a8366353042a0621eb04d8a21)).
- @MassPaol found that the pull request did not list `WalkIn.test.tsx` and `CategoriesPage.test.tsx`, though both are headed as AI-generated. The list now matches the file headers.
- @MassPaol found that `WalkIn.test.tsx` had grown to 523 lines, over the 500-line file limit. Its helpers moved to `src/test/walkInRegistration.tsx` and the members-step tests to `WalkInMembers.test.tsx`, with the same 20 tests ([122c494](https://github.com/B-A-D-R-SL/iris/commit/122c49431902feffb8e0bd365bcdc4d6579f1b76)). The issue's "Done when" now lists the server-side limit and the province translation.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/households/api/serializers.py`
- `backend/modules/households/tests/test_household_size.py`
- `docs/guides/design-system.md`
- `frontend/eslint.config.js`
- `frontend/src/areas/staff/pages/WalkIn/AddressStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/HolderStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/MembersStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/ReviewStep.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.test.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkInMembers.test.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.tsx`
- `frontend/src/areas/staff/pages/WalkIn/walkInForm.test.ts`
- `frontend/src/areas/staff/pages/WalkIn/walkInForm.ts`
- `frontend/src/features/categories/CategoriesPage.test.tsx`
- `frontend/src/features/categories/CategoryDialog.tsx`
- `frontend/src/features/categories/useCategorySave.ts`
- `frontend/src/shared/i18n/en/household.json`
- `frontend/src/shared/i18n/en/staff.json`
- `frontend/src/shared/i18n/fr/household.json`
- `frontend/src/shared/i18n/fr/staff.json`
- `frontend/src/test/walkInNotices.tsx`
- `frontend/src/test/walkInRegistration.tsx`

</details>

### FIX-37 Clear the dependency audit failures on main and keep Dependabot's frontend lockfiles valid

**Story** [#812](https://github.com/B-A-D-R-SL/iris/issues/812) · **Pull request** [#813](https://github.com/B-A-D-R-SL/iris/pull/813) · **Directed by** @ammarranko · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped update react-router, cross-spawn and filelock past their security advisories, and name the pnpm version in `frontend/package.json` so that Dependabot creates valid lockfiles. Only dependency files changed.

**How we verified it**

- `pnpm audit` and `pip-audit --strict`: no high or critical advisory left (before: 1 critical and 4 high in the frontend, 30 advisories in the backend).
- `pnpm install --frozen-lockfile` passes and keeps the security overrides.
- Frontend lint, type check and build locally; both test suites in CI.

**Problems found and corrections**

- No problem in the AI's output is recorded on the pull request.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/package.json`
- `frontend/pnpm-lock.yaml`
- `backend/uv.lock`

</details>

### US-27 Status and expiry on the home screen

**Story** [#482](https://github.com/B-A-D-R-SL/iris/issues/482) (unit tests [#761](https://github.com/B-A-D-R-SL/iris/issues/761)) · **Pull request** [#827](https://github.com/B-A-D-R-SL/iris/pull/827) · **Directed by** @VladShteren · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex wrote the household status API, the bilingual Home screen, the expiry countdown and renewal banner, the navigation changes, tests, and documentation. I kept the scope to showing file status, expiry, and days left. The banner uses the active ruleset with a 30-day default. The Renew button stays disabled until the renewal flow is available.

**How we verified it**

- `test_api.py` covers file ownership, allowed and refused roles, changed sessions, missing expiry dates, the banner threshold, and expired approvals. `test_expiry.py` covers refresh timing across both Montréal clock changes.
- `HouseholdHome.test.tsx` covers English and French display, missing file and expiry states, the renewal banner, refresh at expiry, and retry after an invalid response or account change.
- Before review, 1,228 frontend tests and 315 focused backend tests passed locally. A focused run on the commit used to open the PR passed 96 frontend tests.
- The GitHub backend and frontend checks passed, along with the SonarCloud quality gate. [PR checks](https://github.com/B-A-D-R-SL/iris/pull/827/checks)

**Problems found and corrections**

- Switching accounts during an in-flight request can leave the old screen waiting for a response under a new session. The frontend ties the request to the account, and the API rejects a mismatched account. A regression test checks that retry verifies the account first.
- CodeRabbit found that an uppercase UUID for the same account could incorrectly return `409 account_changed`. I fixed the comparison to use parsed UUIDs and added tests for uppercase, blank, and malformed headers. 1,757 backend tests passed. [Review](https://github.com/B-A-D-R-SL/iris/pull/827#discussion_r4828545109) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/c36bcfb)
- Reuven pointed out that a scheduled renewal rule could take effect while Home was open. Home now refreshes at the earliest of the next scheduled rule activation, Montréal midnight, or file expiry. A regression test confirms the banner appears when the threshold changes from 7 to 30 days with 20 days left. 387 focused backend tests and 10 Home screen tests passed. [Review](https://github.com/B-A-D-R-SL/iris/pull/827#discussion_r4835542928) · [Fix](https://github.com/B-A-D-R-SL/iris/commit/e72b72f)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/accounts/queries.py`
- `backend/modules/households/api/{home_views,urls}.py`
- `backend/modules/households/domain/expiry.py`
- `backend/modules/households/queries.py`
- `backend/modules/households/tests/home/{__init__,test_api}.py`
- `backend/modules/households/tests/test_expiry.py`
- `backend/modules/reservations/api/permissions.py`
- `backend/tests/test_endpoint_access.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/household-api.md`
- `docs/04-architecture/architecture.md`
- `docs/guides/design-system.md`
- `frontend/src/app/App.test.tsx`
- `frontend/src/app/navigation{,.test}.ts`
- `frontend/src/app/routes/householdRoutes.tsx`
- `frontend/src/areas/household/components/NotApproved.tsx`
- `frontend/src/areas/household/pages/HouseholdHome{,.test}.tsx`
- `frontend/src/areas/household/pages/Listings.test.tsx`
- `frontend/src/areas/public/pages/{SignIn,SignUp,VerifyEmail}.test.tsx`
- `frontend/src/areas/staff/pages/Search.test.tsx`
- `frontend/src/areas/store/pages/StoreProfile.test.tsx`
- `frontend/src/features/households/homeApi.ts`
- `frontend/src/shared/auth/roles{,.test}.ts`
- `frontend/src/shared/i18n/{en,fr}/household.json`
- `backend/modules/rules/queries.py`

</details>

### US-46 Close reservations when the window ends

**Story** [#525](https://github.com/B-A-D-R-SL/iris/issues/525) (unit-tests task [#765](https://github.com/B-A-D-R-SL/iris/issues/765)) · **Pull request** [#832](https://github.com/B-A-D-R-SL/iris/pull/832) · **Directed by** @markantoun0 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Codex planned and implemented the 15-minute job that marks overdue reservations as no-shows and closes expired listings. It wrote the PostgreSQL tests and revised the job after review to process bounded batches and prune old queue records. I chose to keep strike recording and its acceptance test in the Priority follow-up. [US-54](https://github.com/B-A-D-R-SL/iris/issues/534)

**How we verified it**

- `test_expiry.py` covers job scheduling, pickup history through the API, the exact deadline, concurrent pickup confirmation, rollback and retry, and queue cleanup.
- The targeted PostgreSQL run passed 1,194 tests with 2 skipped. Ruff, mypy, import boundaries, and migration checks passed locally. SonarQube reported 90.2% coverage on new code and passed its quality gate. [SonarQube result](https://github.com/B-A-D-R-SL/iris/pull/832#issuecomment-7685980734)

**Problems found and corrections**

- The first worker test let the scheduler enqueue a second sweep that could hide a bug in the delayed job. The revised test uses a dedicated test queue. A deliberately reintroduced timestamp bug made it fail as expected.
- The first sweep could hold locks across the full backlog and retain completed jobs indefinitely. The revised sweep commits bounded batches, revisits locked rows on a later run, and prunes terminal jobs older than seven days from its own queue.
- CodeRabbit flagged the deferred strike test in the linked task and suggested reading retention from the RuleSet. [Pre-merge checks](https://github.com/B-A-D-R-SL/iris/pull/832#issuecomment-7685818548) · [Retention review](https://github.com/B-A-D-R-SL/iris/pull/832#pullrequestreview-6324170815)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/queries.py`
- `backend/modules/listings/services.py`
- `backend/modules/reservations/services.py`
- `backend/modules/reservations/tasks.py`
- `backend/modules/reservations/tests/test_expiry.py`

</details>