**Release 2** · December 2 to 15, 2026 · [Iteration 6 milestone](https://github.com/B-A-D-R-SL/iris/milestone/36)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-02 Create a household account](#us-02-create-a-household-account) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#811](https://github.com/B-A-D-R-SL/iris/pull/811) |

## User stories

### US-02 Create a household account

**Story** [#426](https://github.com/B-A-D-R-SL/iris/issues/426) (task [#760](https://github.com/B-A-D-R-SL/iris/issues/760)) · **Pull request** [#811](https://github.com/B-A-D-R-SL/iris/pull/811) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote the online sign-up and the mandatory email confirmation: the allauth signup form and settings, the receiver and migration that keep existing accounts signing in, the US-93 refusal for unconfirmed accounts, the `/sign-up` and `/verify-email` pages, sign-in's unconfirmed message, tests and docs. I chose mandatory confirmation that blocks sign-in, refusing staff links to unconfirmed accounts, and a confirm button instead of confirming on load.

**How we verified it**

- `modules/accounts/tests/signup/`: every field rule, the 24-hour boundary (24 h confirms, 24 h + 1 s is refused), same and other browser, a key used twice, each signed-in role, the same answer for an existing email, and a PostgreSQL journey from sign-up to `GET /api/me/` with a mixed-case email.
- `test_trusted_emails.py` (no existing account path is locked out) and `households/tests/linking/test_unconfirmed_account.py` (staff cannot link an unconfirmed account, in both languages).
- Frontend `SignUp.test.tsx`, `VerifyEmail.test.tsx`, `SignIn.unconfirmed.test.tsx`, `signup.test.ts`, with axe checks; the flow was walked once in the running app with Mailpit.
- A fresh AI reviewer read the whole branch before the PR; its findings are below. Teammate review: requested from @ammarranko on [#811](https://github.com/B-A-D-R-SL/iris/pull/811); its comments and the corrections are added here before merge.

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
- Deferred: CodeRabbit [asked](https://github.com/B-A-D-R-SL/iris/pull/811#discussion_r4808955993) for the terms link to open the terms of use, not only the privacy policy. The terms exist only as an English draft ([[End-User License Agreement]]), and Iris must show an approved French version first (Charter of the French language, s. 55).

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/observability.py`
- `backend/iris/settings/base.py`
- `backend/modules/accounts/README.md`
- `backend/modules/accounts/adapter.py`
- `backend/modules/accounts/forms.py`
- `backend/modules/accounts/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/accounts/migrations/0007_confirm_existing_emails.py`
- `backend/modules/accounts/models.py`
- `backend/modules/accounts/queries.py`
- `backend/modules/accounts/signals.py`
- `backend/modules/accounts/tests/signup/__init__.py`
- `backend/modules/accounts/tests/signup/conftest.py`
- `backend/modules/accounts/tests/signup/helpers.py`
- `backend/modules/accounts/tests/signup/test_access.py`
- `backend/modules/accounts/tests/signup/test_confirmation.py`
- `backend/modules/accounts/tests/signup/test_fields.py`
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
- `backend/modules/notifications/templates/notifications/en/account_confirmation_body.txt`
- `backend/modules/notifications/templates/notifications/fr/account_confirmation_body.txt`
- `backend/pyproject.toml`
- `backend/tests/test_observability.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`
- `docs/03-design/database-schema.md`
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
