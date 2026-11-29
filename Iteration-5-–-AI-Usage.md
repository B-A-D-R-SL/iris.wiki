**Release 2** · November 18 to December 1, 2026 · [Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-93 Link a walk-in household to its Iris account](#us-93-link-a-walk-in-household-to-its-iris-account) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#798](https://github.com/B-A-D-R-SL/iris/pull/798) |
| [US-73 Plain-language privacy page](#us-73-plain-language-privacy-page) | @markantoun0 | OpenAI Codex | 50% or more | [#805](https://github.com/B-A-D-R-SL/iris/pull/805) |

## User stories

### US-93 Link a walk-in household to its Iris account

**Story** [#704](https://github.com/B-A-D-R-SL/iris/issues/704) (tasks [#705](https://github.com/B-A-D-R-SL/iris/issues/705), [#706](https://github.com/B-A-D-R-SL/iris/issues/706), [#707](https://github.com/B-A-D-R-SL/iris/issues/707), [#708](https://github.com/B-A-D-R-SL/iris/issues/708), [#709](https://github.com/B-A-D-R-SL/iris/issues/709)) · **Pull request** [#798](https://github.com/B-A-D-R-SL/iris/pull/798) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote, under Massimo's direction, the plan, then the code, tests and docs for all five tasks. That covered the invitation's household and acceptance link ([#706](https://github.com/B-A-D-R-SL/iris/issues/706)), the counter link and staff account card ([#707](https://github.com/B-A-D-R-SL/iris/issues/707)), resending the invitation ([#709](https://github.com/B-A-D-R-SL/iris/issues/709)), and the wording, email and docs ([#708](https://github.com/B-A-D-R-SL/iris/issues/708)). Tests were written alongside ([#705](https://github.com/B-A-D-R-SL/iris/issues/705)). Massimo chose the identity check: staff compare the account's name with the person's ID and must tick a confirmation.

**How we verified it**

- `backend/modules/households/tests/linking/` (8 files) covers linking on acceptance, every counter-link refusal (role, deactivated, already linked, no email, unapproved), both endpoints through the API and the database, resending, and two real two-transaction races: a resend against an acceptance, and a counter link against the account being deactivated.
- `reservations/tests/browse/test_linked_holder.py` shows that a linked walk-in holder can browse and reserve. With the link receiver disabled, both requests got 403.
- `tests/test_endpoint_access.py` checks that both new endpoints refuse every role except intake workers and admins.
- The full backend suite passed 3505 tests at 96.14% coverage (the changed services are 96–99%). Its one failure, a search p95 latency check, fails the same way on `main` on the same machine.
- On the frontend, `HouseholdAccount.test.tsx` has 13 cases, and the Link button stays disabled until the ID check is ticked. ESLint, tsc, Prettier and the build passed.
- CodeRabbit's [review](https://github.com/B-A-D-R-SL/iris/pull/798#pullrequestreview-6033660460) raised 8 points, all fixed in separate commits (listed below). Each change in behaviour got a test that failed first.
- Before the PR, a separate Claude Code session reviewed the whole branch. Its findings are listed below.
- @ammarranko [reviewed the PR](https://github.com/B-A-D-R-SL/iris/pull/798#pullrequestreview-6051849990): he checked the 11 review rules, role and ownership on both new endpoints, personal data in logs and audit metadata, reversible migrations, the French and English text and the BR-HH-ACCOUNT test IDs. He raised four points: three were fixed (listed below) and the fourth, moving the `.coderabbit.yaml` change to its own pull request, was [answered on the PR](https://github.com/B-A-D-R-SL/iris/pull/798#discussion_r4690721955). He [approved](https://github.com/B-A-D-R-SL/iris/pull/798#pullrequestreview-6052618911) before the merge.
- After the review, CI, SonarCloud and all of CodeRabbit's blocking pre-merge checks passed on the last commit ([95ccc5e](https://github.com/B-A-D-R-SL/iris/commit/95ccc5e)).

**Problems found and corrections**

- The review found that the set-password page said "temporarily unavailable" when the household already had an account, because the page didn't know the error code. The code now has its own message, and a test that failed first covers it.
- The review found that resending while the old link was being accepted took database locks in the opposite order and could deadlock. A test reproduced the deadlock, then resend was changed to take the locks in the same order as acceptance.
- The first version of that race test waited with a fixed sleep, which the repository bans. It now waits until PostgreSQL reports a blocked lock.
- The "linked" card promised that the household could browse and reserve, even when its file is suspended. It now says that online access follows the file's status.
- Tests didn't name the BR-HH-ACCOUNT rule IDs, and the endpoint access sweep missed the two new routes. Both were added.
- Before opening the PR, the reserve half of the fourth acceptance criterion turned out to have no test, so one was added.
- Functions over the 50-line ESLint limit were split, and four-part translation keys were flattened to the three parts the repository's key test requires.
- CodeRabbit found that the counter link checked the account's role and activation without locking it, so an account deactivated during the link was still linked. The account is now locked until the link is saved; the new race test linked the deactivated account before the fix ([c8ac9ae](https://github.com/B-A-D-R-SL/iris/commit/c8ac9ae)).
- CodeRabbit found that the resend race test continued on any lock wait in the database cluster, so it could pass without a race. It now waits for the resend's own connection, and still reproduces the deadlock without the lock-order fix ([d9d27e6](https://github.com/B-A-D-R-SL/iris/commit/d9d27e6)).
- CodeRabbit found that the set-password email, the "invited" card and its docs row promised online access even if the file is suspended or expires before the password is chosen. They now say access lasts while the file is approved ([0e4f5dc](https://github.com/B-A-D-R-SL/iris/commit/0e4f5dc), [10230ee](https://github.com/B-A-D-R-SL/iris/commit/10230ee)).
- CodeRabbit found that the "no email sent" note told staff to link the account below, but staff, store, deactivated and already linked accounts have no Link button. The note now points to the Iris account section, which shows the button or the reason ([f6a408b](https://github.com/B-A-D-R-SL/iris/commit/f6a408b)).
- CodeRabbit found that the browse test only checked for a 200 (it now checks the listing appears, [ea7d78d](https://github.com/B-A-D-R-SL/iris/commit/ea7d78d)), and that the architecture and domain model still called linking deferred (updated with two similar passages, [2158fee](https://github.com/B-A-D-R-SL/iris/commit/2158fee)).
- The first version of the new race test imported the accounts models from households, which the module contract forbids; it now uses Django's `get_user_model()` ([54fe0ff](https://github.com/B-A-D-R-SL/iris/commit/54fe0ff)).
- Ammar found that after a resend worked, a failed second resend showed the green success and the red error together, because the outcome was never cleared. It now clears when a link or resend starts; the new test failed without the fix ([bf74382](https://github.com/B-A-D-R-SL/iris/commit/bf74382)).
- Ammar found that the `invite` audit action was recorded only on a resend, so the first invitation, sent at approval, was missing when staff filtered the log for "Invitation sent". Approval now records it in the same transaction. Tests cover the event, no event when the email already has an account, and a failing audit rolling back the approval, the invitation and the email ([b2ec1ad](https://github.com/B-A-D-R-SL/iris/commit/b2ec1ad)).
- Ammar pointed out that `postHouseholdAction` took any string, so a mistyped endpoint name was not a type error. It now takes only the four staff actions ([a1fe475](https://github.com/B-A-D-R-SL/iris/commit/a1fe475)).
- CodeRabbit's "Meaningful tests" check found a test that called `full_clean()` with no assertion. It now checks the saved holder, and a new test checks that model validation refuses an account that already holds another household ([12fae0b](https://github.com/B-A-D-R-SL/iris/commit/12fae0b)).
- CodeRabbit's size check failed on the `mockApi` test fake (53 lines) and on three `describe` suites it counts as one function each (137 to 361 lines). `mockApi` was split into route handlers ([6cda7d0](https://github.com/B-A-D-R-SL/iris/commit/6cda7d0)), and the suites became top-level tests as in FIX-14 ([427aaf8](https://github.com/B-A-D-R-SL/iris/commit/427aaf8)).
- CI's mypy step failed on the new model test, because mypy reads a factory call as the factory, not a `Household` ([fcf3943](https://github.com/B-A-D-R-SL/iris/commit/fcf3943)). SonarCloud's quality gate then failed on the rollback test's callable `pytest.raises`, which it counts as a bug; the test now uses the context manager and checks that the email's `EmailLog` row was rolled back ([95ccc5e](https://github.com/B-A-D-R-SL/iris/commit/95ccc5e)).

<details>
<summary>Files with substantial AI help</summary>

- `.coderabbit.yaml`
- `backend/iris/observability.py`
- `backend/iris/settings/base.py`
- `backend/modules/accounts/{models,queries,services}.py`
- `backend/modules/accounts/api/views.py`
- `backend/modules/accounts/tests/test_{account_for_email,invitation_household}.py`
- `backend/modules/audit/{models,services}.py`
- `backend/modules/audit/tests/test_account_events.py`
- `backend/modules/households/{_approval,account_link_queries,account_link_services,apps,models}.py`
- `backend/modules/households/api/{account_views,serializers,urls}.py`
- `backend/modules/households/tests/approval/{helpers,test_side_effects}.py`
- `backend/modules/households/tests/linking/{conftest,helpers}.py`
- `backend/modules/households/tests/linking/test_{account_api,account_state,invitation_link,link_concurrency,link_existing,resend,resend_api,resend_concurrency}.py`
- `backend/modules/notifications/tests/test_set_password_email.py`
- `backend/modules/reservations/tests/browse/test_linked_holder.py`
- `backend/tests/test_endpoint_access.py`
- `frontend/src/areas/public/pages/AcceptInvitation{,.test}.tsx`
- `frontend/src/areas/staff/pages/{Household,HouseholdAccount}{,.test}.tsx`
- `frontend/src/areas/staff/pages/WalkIn/Notices.tsx`
- `frontend/src/areas/staff/pages/WalkIn/NoticesDecision.test.tsx`
- `frontend/src/areas/staff/pages/auditHelpers.ts`
- `frontend/src/features/accounts/invitations.ts`
- `frontend/src/features/households/statusApi.ts`
- `frontend/src/test/walkInNotices.tsx`

</details>

### US-73 Plain-language privacy page

**Story** [#566](https://github.com/B-A-D-R-SL/iris/issues/566) · **Pull request** Pending · **Directed by** @markantoun0 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Codex reviewed the repo and wiki, built the bilingual privacy page, and wrote the tests. Mark supplied the final privacy contact.

**How we verified it**

- `PrivacyPage.test.tsx` checks both languages, both public entry points, contact links, and access when the session check fails. All 1,100 frontend tests passed, with 100% line coverage for the page and route.

**Problems found and corrections**

- Clarified the French wording about where AI notice reading happens. Updated the contact information after verifying the correctness with Ammar.

<details>
<summary>Files with substantial AI help</summary>

- `frontend/src/areas/public/pages/PrivacyPage.tsx`
- `frontend/src/areas/public/pages/PrivacyPage.test.tsx`
- `frontend/src/app/routes/publicRoutes.tsx`
- `frontend/src/shared/i18n/en/common.json`
- `frontend/src/shared/i18n/en/public.json`
- `frontend/src/shared/i18n/fr/common.json`
- `frontend/src/shared/i18n/fr/public.json`

</details>

## Setup and tooling

## Fixes
