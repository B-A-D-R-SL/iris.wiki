**Release 2** · November 18 to December 1, 2026 · [Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-93 Link a walk-in household to its Iris account](#us-93-link-a-walk-in-household-to-its-iris-account) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#798](https://github.com/B-A-D-R-SL/iris/pull/798) |
| [US-73 Plain-language privacy page](#us-73-plain-language-privacy-page) | @markantoun0 | OpenAI Codex | 50% or more | [#805](https://github.com/B-A-D-R-SL/iris/pull/805) |
| [US-15 Store manager edits store details](#us-15-store-manager-edits-store-details) | @leonlolleonlol | OpenAI Codex | 50% or more | [#804](https://github.com/B-A-D-R-SL/iris/pull/804) |
| [US-40 Estimated value per listing](#us-40-estimated-value-per-listing) | @RyanCheung03 | Claude Code (Anthropic) | 50% or more | [#808](https://github.com/B-A-D-R-SL/iris/pull/808) |
| [FIX-27 Correct walk-in member details after recording a notice](#fix-27-correct-walk-in-member-details-after-recording-a-notice) | @VladShteren | OpenAI Codex | 50% or more | [#799](https://github.com/B-A-D-R-SL/iris/pull/799) |
| [FIX-36 Align the repository docs with the tentative Release 2 deployment target](#fix-36-align-the-repository-docs-with-the-tentative-release-2-deployment-target) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#774](https://github.com/B-A-D-R-SL/iris/pull/774) |
| [US-03 Reset a forgotten password](#us-03-reset-a-forgotten-password) | @DaniK1001 | To confirm | 50% or more | [#803](https://github.com/B-A-D-R-SL/iris/pull/803) |
| [US-08 Choose French or English](#us-08-choose-french-or-english) | @ammarranko | To confirm | 50% or more | [#800](https://github.com/B-A-D-R-SL/iris/pull/800) |
| [US-48 Pickup history](#us-48-pickup-history) | @Anthony4044 | To confirm | 50% or more | [#801](https://github.com/B-A-D-R-SL/iris/pull/801) |
| [US-59 No sensitive details in emails](#us-59-no-sensitive-details-in-emails) | @Lemonada10 | To confirm | 50% or more | [#802](https://github.com/B-A-D-R-SL/iris/pull/802) |
| [FIX-35 Split PartnerApply and PartnerApplications under the size limits](#fix-35-split-partnerapply-and-partnerapplications-under-the-size-limits) | @Reuven01 | OpenAI Codex | 50% or more | [#809](https://github.com/B-A-D-R-SL/iris/pull/809) |

Entries marked "To confirm" were written from their pull requests on December 23, 2026. Their owner still has to confirm the AI tool.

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

**Story** [#566](https://github.com/B-A-D-R-SL/iris/issues/566) · **Pull request** [#805](https://github.com/B-A-D-R-SL/iris/pull/805) · **Directed by** @markantoun0 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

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

### US-15 Store manager edits store details

**Story** [#455](https://github.com/B-A-D-R-SL/iris/issues/455) (unit-tests task [#753](https://github.com/B-A-D-R-SL/iris/issues/753)) · **Pull request** [#804](https://github.com/B-A-D-R-SL/iris/pull/804) · **Directed by** @leonlolleonlol · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** Under Leon’s direction, Codex drafted the plan and built the bilingual store profile page, its GET and PATCH endpoints, the regression tests and the documentation. Leon approved the scope of manager self-service. Managers can change the phone, contact email, weekly opening hours and pickup instructions of their assigned store. Codex incorporated the review fixes Leon accepted.

**How we verified it**

- `test_store_profile_api.py`, `test_store_profile_service.py`, `test_store_profile_preconditions.py` and `test_endpoint_access.py` cover manager-only access, store ownership, protected fields, audit rollback and stale saves.
- `StoreProfile.test.tsx`, `StoreProfileHours.test.tsx`, `profileApi.test.ts` and `profileForm.test.ts` cover the bilingual form, the exact PATCH request, cached access refusals, draft retention, schedule conflicts and request timeouts.
- CodeRabbit reviewed the implementation and tests. @DaniK1001 requested changes for five cases involving stale drafts and requests, then approved the PR after the fixes. [CodeRabbit review](https://github.com/B-A-D-R-SL/iris/pull/804#pullrequestreview-6100122729) · [Danny’s review](https://github.com/B-A-D-R-SL/iris/pull/804#pullrequestreview-6101657166) · [Approval](https://github.com/B-A-D-R-SL/iris/pull/804#pullrequestreview-6104870043)
- Final CI passed 4,038 backend tests at 96.95% coverage and 1,151 frontend tests at 96.75% line coverage. The SonarQube Cloud quality gate passed. [Backend](https://github.com/B-A-D-R-SL/iris/actions/runs/46237000930/job/141265132426) · [Frontend](https://github.com/B-A-D-R-SL/iris/actions/runs/46237000930/job/141265132393) · [Quality gate](https://sonarcloud.io/dashboard?id=B-A-D-R-SL_iris&pullRequest=804)

**Problems found and corrections**

- CodeRabbit found that replacing a legacy schedule could discard its notes and that a save error could linger after the manager corrected a field. The API now preserves legacy notes, and the form clears the stale banner while preserving focus and the other field errors. [Fix](https://github.com/B-A-D-R-SL/iris/commit/0d1b69c)
- Danny found that a draft could write to the wrong store after reassignment and that a full-week save could overwrite someone else’s newer hours. The API now checks the draft’s store and original schedule version before writing. Both conflicts return `409`. The form keeps the draft during a schedule conflict. [Fix](https://github.com/B-A-D-R-SL/iris/commit/7347a13)
- Danny also found that a failed refetch could leave the cached form editable, fresh data could leave pristine fields stale, and query cancellation could bypass the GET timeout. The form now honors access refusals, refreshes pristine values, preserves active drafts and combines cancellation with the 15-second timeout. [Fix](https://github.com/B-A-D-R-SL/iris/commit/7347a13)
- CodeRabbit flagged generic validation assertions, a partial match on the API error fields and long test-suite wrappers. The tests now check specific validation messages and the exact error fields, and the suites were regrouped. [Validation assertions](https://github.com/B-A-D-R-SL/iris/commit/bfd36e6) · [Suite regrouping](https://github.com/B-A-D-R-SL/iris/commit/7347a13) · [Exact error fields](https://github.com/B-A-D-R-SL/iris/commit/b1a0ae5)
- The four-field save test timed out in CI. It now sets each field in one event and still checks the complete PATCH request. It finished in about one second in final CI. [Fix](https://github.com/B-A-D-R-SL/iris/commit/b1a0ae5)
- CodeRabbit suggested removing the frontend role and cache guards. We kept them because the server authorizes reads and writes, and the guards prevent stale profile data from appearing when the session changes or the API refuses a read. [Pre-merge warning](https://github.com/B-A-D-R-SL/iris/pull/804#issuecomment-7245787305)

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/urls.py`
- `backend/modules/accounts/queries.py`
- `backend/modules/stores/README.md`
- `backend/modules/stores/api/profile_{serializers,urls,views}.py`
- `backend/modules/stores/domain/profile_rules.py`
- `backend/modules/stores/locale/fr/LC_MESSAGES/django.{po,mo}`
- `backend/modules/stores/{permissions,queries,services,store_updates}.py`
- `backend/modules/stores/tests/test_{profile_rules,store_profile_api,store_profile_preconditions,store_profile_service}.py`
- `backend/tests/test_endpoint_access.py`
- `docs/02-requirements/{business-rules,forms-and-fields}.md`
- `docs/03-design/{api,database-schema}.md`
- `frontend/src/app/navigation{,.test}.ts`
- `frontend/src/app/routes/storeRoutes.tsx`
- `frontend/src/areas/store/components/StoreProfileForm.tsx`
- `frontend/src/areas/store/pages/StoreProfile{,.test}.tsx`
- `frontend/src/areas/store/pages/StoreProfileHours.test.tsx`
- `frontend/src/features/stores/OpeningHoursField.tsx`
- `frontend/src/features/stores/{profileApi,profileForm}{,.test}.ts`
- `frontend/src/features/stores/{storeForm,useStoreProfileEditor}.ts`
- `frontend/src/shared/api/generated.d.ts`
- `frontend/src/shared/i18n/{en,fr}/{common,store}.json`
- `frontend/src/test/storeProfile.ts`

</details>

### US-40 Estimated value per listing

**Story** [#511](https://github.com/B-A-D-R-SL/iris/issues/511) (task [#755](https://github.com/B-A-D-R-SL/iris/issues/755)) · **Pull request** [#808](https://github.com/B-A-D-R-SL/iris/pull/808) · **Directed by** @RyanCheung03 · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code traced the requirement through the team pack, US-33 and the existing code, then wrote the valuation rule (BR-LIST-006), the `estimated_values` query, the posting-form hint in French and English, the doc updates and the tests. I decided that a typed value is per unit, that the category default is applied when the value is read and never saved, and that the form shows a hint rather than a new label.

**How we verified it**

- `test_valuation_rules.py`: the store's value wins, an empty value uses the category default, a typed $0 stays $0, and the largest value × largest quantity doesn't overflow.
- `test_estimated_values.py`: every listing status; changing a category default re-values only listings without a value of their own; unknown IDs are left out; one query for several listings.
- `test_post_listing_api.py`: posts through the API with and without a value and reads it back from the database.
- `NewListing.test.tsx`: the hint is announced with the field in both languages, and an empty value is still sent as null.
- Manual check: posted a Bakery listing with no value; it was saved as null and read back as $4.00 per unit, $20.00 in total.

**Problems found and corrections**

- The first frontend version passed new props from `NewListingForm` and broke the 50-line ESLint limit; `ConfirmSection` now looks up the chosen category itself.
- The new test file's factory calls failed mypy; they now use typed `cast` helpers like the other listings tests.
- The French hint test failed on the non-breaking space before "$"; it now matches any space there.
- The frontend container ran stale code because it only picks up changes while `docker compose watch` runs; frontend checks were re-run against the real working tree.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/listings/domain/valuation.py`
- `backend/modules/listings/queries.py`
- `backend/modules/listings/api/serializers.py`
- `backend/modules/listings/README.md`
- `backend/modules/listings/tests/test_valuation_rules.py`
- `backend/modules/listings/tests/test_estimated_values.py`
- `backend/modules/listings/tests/test_post_listing_api.py`
- `frontend/src/areas/store/components/NewListingSections.tsx`
- `frontend/src/areas/store/pages/NewListing.tsx`
- `frontend/src/areas/store/pages/NewListing.test.tsx`
- `frontend/src/shared/i18n/en/store.json`
- `frontend/src/shared/i18n/fr/store.json`
- `docs/02-requirements/business-rules.md`
- `docs/02-requirements/forms-and-fields.md`
- `docs/03-design/database-schema.md`
- `docs/guides/listing-posting.md`

</details>

### FIX-27 Correct walk-in member details after recording a notice

**Story** [#666](https://github.com/B-A-D-R-SL/iris/issues/666) · **Pull request** [#799](https://github.com/B-A-D-R-SL/iris/pull/799) (merged Nov 25, 2026) · **Directed by** @VladShteren · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex wrote the draft-edit API changes, walk-in form updates, tests, and documentation. I kept the fix scoped to staff editing a draft. Staff can correct another adult’s name or date of birth while keeping the same member record and attached notice. The notice keeps the name it was originally recorded under.

**How we verified it**

- `test_member_edits_and_list.py` and `test_walk_in.py` cover member corrections, notice preservation, invalid IDs, and the age restriction for members with notices.
- `WalkIn.test.tsx` and `walkInForm.test.ts` cover keeping member IDs across saves and showing errors on the Household members step.
- A Chrome walkthrough confirmed that a corrected member and the original notice stayed linked after reopening the draft.
- 3,517 backend tests and 1,000 frontend tests passed. The backend run had five skips and excluded the slow photo-expiry test. All 1,000 frontend tests passed again after the form refactor.

**Problems found and corrections**

- A newly added member’s ID could be lost before the next edit. The form now retains IDs from the API response, with a regression test for the second save. [Fix](https://github.com/B-A-D-R-SL/iris/commit/3a387bc)
- CodeRabbit flagged the size of `WalkInForm`. I split the draft logic into a hook and smaller functions, then removed the ESLint exception. [Review follow-up](https://github.com/B-A-D-R-SL/iris/pull/799#issuecomment-7166991134)
- Anthony flagged the confusing message for a member who had already been removed. I updated both languages to tell staff to reload and try again. All 15 related tests passed. [Review comment](https://github.com/B-A-D-R-SL/iris/pull/799#discussion_r4700003151) · [Follow-up](https://github.com/B-A-D-R-SL/iris/pull/799#discussion_r4700993613)
- CodeRabbit’s final review also flagged the size of `_plan_member_edits`. The merged version retained that helper. [Final review](https://github.com/B-A-D-R-SL/iris/pull/799#pullrequestreview-6064950451)

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/settings/base.py`
- `backend/modules/documents/queries.py`
- `backend/modules/households/README.md`
- `backend/modules/households/_draft_members.py`
- `backend/modules/households/api/serializers.py`
- `backend/modules/households/api/views.py`
- `backend/modules/households/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/households/services.py`
- `backend/modules/households/tests/notices/test_member_edits_and_list.py`
- `backend/modules/households/tests/test_walk_in.py`
- `frontend/eslint.config.js`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.test.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.tsx`
- `frontend/src/areas/staff/pages/WalkIn/useWalkInDraft.ts`
- `frontend/src/areas/staff/pages/WalkIn/walkInForm.test.ts`
- `frontend/src/areas/staff/pages/WalkIn/walkInForm.ts`
- `frontend/src/features/households/walkInApi.ts`

</details>

### US-03 Reset a forgotten password

**Story** [#427](https://github.com/B-A-D-R-SL/iris/issues/427) (task [#752](https://github.com/B-A-D-R-SL/iris/issues/752)) · **Pull request** [#803](https://github.com/B-A-D-R-SL/iris/pull/803) · **Directed by** @DaniK1001 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the password-reset flow on django-allauth: the checks around the single-use, 60-minute link, the French and English screens to ask for a link and choose a new password, and the tests. The answer is the same for known, unknown and inactive emails. The account is locked before its password changes, so one link can't be used twice at the same time.

**How we verified it**

- `password_reset/test_flow.py`, `test_api.py` and `test_failures.py`: the link works up to 3,600 seconds and is refused at 3,601; used links and inactive accounts are refused; so is the sixth email in an hour.
- `password_reset/test_concurrency.py`: two requests with one link, only one succeeds, and its password is the one saved.
- `PasswordReset.test.tsx` and `passwordReset.test.ts`: both screens, their errors and their requests.
- Reviews by [@ammarranko](https://github.com/B-A-D-R-SL/iris/pull/803#pullrequestreview-6068149942) and [@leonlolleonlol](https://github.com/B-A-D-R-SL/iris/pull/803#issuecomment-7208929090), who found an edge case while testing.

**Problems found and corrections**

- The reset key stayed in the address bar and the browser history. [Review](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703550331) · [`006aa9f`](https://github.com/B-A-D-R-SL/iris/commit/006aa9f)
- Nothing limited reset emails to one address over an hour; the limit is now 5. [Review](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703550336) · [`006aa9f`](https://github.com/B-A-D-R-SL/iris/commit/006aa9f)
- A profile request still running during the reset could keep the ended session on screen. [Review](https://github.com/B-A-D-R-SL/iris/pull/803#issuecomment-7208929090) · [`b2a035b`](https://github.com/B-A-D-R-SL/iris/commit/b2a035b)
- Account data stayed in the browser's cache, and the concurrency test did not check whose password was saved. [Review](https://github.com/B-A-D-R-SL/iris/pull/803#discussion_r4703527251) · [`b2ed759`](https://github.com/B-A-D-R-SL/iris/commit/b2ed759)

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/settings/base.py`
- `backend/iris/urls.py`
- `backend/modules/accounts/README.md`
- `backend/modules/accounts/adapter.py`
- `backend/modules/accounts/password_reset.py`
- `backend/modules/accounts/signals.py`
- `backend/modules/accounts/tests/password_reset/__init__.py`
- `backend/modules/accounts/tests/password_reset/conftest.py`
- `backend/modules/accounts/tests/password_reset/test_api.py`
- `backend/modules/accounts/tests/password_reset/test_concurrency.py`
- `backend/modules/accounts/tests/password_reset/test_failures.py`
- `backend/modules/accounts/tests/password_reset/test_flow.py`
- `backend/pyproject.toml`
- `docs/guides/auth-routing.md`
- `frontend/index.html`
- `frontend/src/app/App.test.tsx`
- `frontend/src/app/routes/publicRoutes.tsx`
- `frontend/src/areas/public/pages/ForgotPassword.tsx`
- `frontend/src/areas/public/pages/PasswordReset.test.tsx`
- `frontend/src/areas/public/pages/ResetPassword.tsx`
- `frontend/src/areas/public/pages/SignIn.test.tsx`
- `frontend/src/areas/public/pages/SignIn.tsx`
- `frontend/src/areas/public/pages/passwordResetUi.tsx`
- `frontend/src/areas/public/pages/useResetSubmission.ts`
- `frontend/src/features/accounts/passwordReset.test.ts`
- `frontend/src/features/accounts/passwordReset.ts`
- `frontend/src/shared/auth/AuthProvider.tsx`
- `frontend/src/shared/auth/api.ts`
- `frontend/src/shared/auth/authContext.ts`
- `frontend/src/shared/i18n/en/public.json`
- `frontend/src/shared/i18n/fr/public.json`
- `frontend/src/shared/logger.ts`

</details>

### US-08 Choose French or English

**Story** [#435](https://github.com/B-A-D-R-SL/iris/issues/435) (task [#751](https://github.com/B-A-D-R-SL/iris/issues/751)) · **Pull request** [#800](https://github.com/B-A-D-R-SL/iris/pull/800) · **Directed by** @ammarranko · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the endpoint that saves the language on the account, the switch on every page, the queue that sends language changes one at a time, and the tests. French is the default. Signed-out visitors keep their choice in the browser; for a signed-in user it is saved on the account, and the emails of a linked household follow it.

**How we verified it**

- `test_language.py`: only French and English are accepted, for every signed-in role; a change meant for another account is refused.
- `test_holder_language.py` and `test_account_for_email.py`: the emails of a household follow the language of its account.
- `language.test.tsx`: quick switches, a choice made while the account loads, a save that fails.
- Review by [@MassPaol](https://github.com/B-A-D-R-SL/iris/pull/800#pullrequestreview-6067119075), with seven points.

**Problems found and corrections**

- Two changes at the same time were compared without locking the account. [Review](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702238296) · [`76f3ae0`](https://github.com/B-A-D-R-SL/iris/commit/76f3ae0)
- Quick switches could save an older choice. [Review](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702238315) · [`557b1e6`](https://github.com/B-A-D-R-SL/iris/commit/557b1e6)
- A save still waiting could reach the account of the next person who signs in. [`c5b8e1c`](https://github.com/B-A-D-R-SL/iris/commit/c5b8e1c), [`8267a35`](https://github.com/B-A-D-R-SL/iris/commit/8267a35)
- A choice made while the account was loading was lost, and every failed save was logged the same way. [Review](https://github.com/B-A-D-R-SL/iris/pull/800#discussion_r4702690599) · [`036fb98`](https://github.com/B-A-D-R-SL/iris/commit/036fb98)
- There were two lists of languages, and the error format was rebuilt by hand. [`7f3e1e8`](https://github.com/B-A-D-R-SL/iris/commit/7f3e1e8)

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/accounts/api/serializers.py`
- `backend/modules/accounts/api/urls.py`
- `backend/modules/accounts/api/views.py`
- `backend/modules/accounts/queries.py`
- `backend/modules/accounts/services.py`
- `backend/modules/accounts/tests/test_account_for_email.py`
- `backend/modules/accounts/tests/test_accounts.py`
- `backend/modules/accounts/tests/test_language.py`
- `backend/modules/households/account_link_services.py`
- `backend/modules/households/apps.py`
- `backend/modules/households/tests/linking/test_holder_language.py`
- `frontend/src/areas/staff/pages/Household.test.tsx`
- `frontend/src/areas/staff/pages/Search.test.tsx`
- `frontend/src/areas/staff/pages/WalkIn/WalkIn.test.tsx`
- `frontend/src/shared/auth/AuthProvider.tsx`
- `frontend/src/shared/auth/currentUser.ts`
- `frontend/src/shared/i18n/index.ts`
- `frontend/src/shared/i18n/language.test.tsx`
- `frontend/src/shared/i18n/languagePreference.ts`
- `frontend/src/shared/i18n/useLanguageSwitch.ts`
- `frontend/src/shared/logger.ts`
- `frontend/src/shared/ui/AppBar.tsx`
- `frontend/src/shared/ui/LanguageSwitch.tsx`
- `frontend/src/test/render.tsx`

</details>

### US-48 Pickup history

**Story** [#527](https://github.com/B-A-D-R-SL/iris/issues/527) (task [#754](https://github.com/B-A-D-R-SL/iris/issues/754)) · **Pull request** [#801](https://github.com/B-A-D-R-SL/iris/pull/801) · **Directed by** @Anthony4044 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write the endpoint and the queries that list a household's reservations, the "Réservations" screen with upcoming pickups and the history, its texts, and the tests. The order is computed in the database, so pages stay stable. The pickup code is shown for upcoming reservations only. The QR code (US-42) and cancelling (US-43) were left to their own stories.

**How we verified it**

- `test_history_api.py` and `test_history_queries.py`: date, store, item, quantity and status; the end of the pickup window; paging.
- `test_held_household.py`: the household is found whatever the status of its file.
- `Reservations.test.tsx` and `history.test.ts`: the screen, incomplete answers and pages that fail to load.
- Review by [@Lemonada10](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702759706), with three comments.

**Problems found and corrections**

- A pickup window ending between two pages showed one reservation twice and hid another. [Review](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702759706) · [`f34afd1`](https://github.com/B-A-D-R-SL/iris/commit/f34afd1)
- An incomplete answer from the API crashed the screen. [Review](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702761831) · [`f34afd1`](https://github.com/B-A-D-R-SL/iris/commit/f34afd1)
- The number of upcoming reservations only counted the loaded pages. [Review](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4702769501) · [`edff383`](https://github.com/B-A-D-R-SL/iris/commit/edff383)
- Loaded reservations disappeared when the next page failed, and "today" did not change after midnight. [Review](https://github.com/B-A-D-R-SL/iris/pull/801#discussion_r4703375234) · [`8cc54c8`](https://github.com/B-A-D-R-SL/iris/commit/8cc54c8), [`882ab47`](https://github.com/B-A-D-R-SL/iris/commit/882ab47)

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/settings/base.py`
- `backend/modules/households/README.md`
- `backend/modules/households/queries.py`
- `backend/modules/households/tests/test_held_household.py`
- `backend/modules/listings/README.md`
- `backend/modules/listings/queries.py`
- `backend/modules/reservations/README.md`
- `backend/modules/reservations/api/history_serializers.py`
- `backend/modules/reservations/api/history_views.py`
- `backend/modules/reservations/api/urls.py`
- `backend/modules/reservations/locale/fr/LC_MESSAGES/django.po`
- `backend/modules/reservations/queries.py`
- `backend/modules/reservations/tests/test_history_api.py`
- `backend/modules/reservations/tests/test_history_queries.py`
- `backend/tests/test_endpoint_access.py`
- `docs/02-requirements/business-rules.md`
- `docs/03-design/api.md`
- `frontend/src/app/App.test.tsx`
- `frontend/src/app/navigation.test.ts`
- `frontend/src/app/navigation.ts`
- `frontend/src/app/routes/householdRoutes.tsx`
- `frontend/src/areas/household/components/ReservationCard.tsx`
- `frontend/src/areas/household/listingFormat.test.ts`
- `frontend/src/areas/household/listingFormat.ts`
- `frontend/src/areas/household/pages/Reservations.module.css`
- `frontend/src/areas/household/pages/Reservations.test.tsx`
- `frontend/src/areas/household/pages/Reservations.tsx`
- `frontend/src/areas/household/pages/testReservations.ts`
- `frontend/src/areas/household/useReservationText.test.ts`
- `frontend/src/areas/household/useReservationText.ts`
- `frontend/src/features/reservations/PickupCode.module.css`
- `frontend/src/features/reservations/PickupCode.tsx`
- `frontend/src/features/reservations/ReservationConfirmation.module.css`
- `frontend/src/features/reservations/ReservationConfirmation.tsx`
- `frontend/src/features/reservations/history.test.ts`
- `frontend/src/features/reservations/history.ts`
- `frontend/src/shared/i18n/en/household.json`
- `frontend/src/shared/i18n/fr/household.json`
- `frontend/src/shared/ui/statusTones.ts`

</details>

### US-59 No sensitive details in emails

**Story** [#543](https://github.com/B-A-D-R-SL/iris/issues/543) (task [#757](https://github.com/B-A-D-R-SL/iris/issues/757)) · **Pull request** [#802](https://github.com/B-A-D-R-SL/iris/pull/802) · **Directed by** @Lemonada10 · **AI tool** To confirm · **Level** 50% or more AI-generated

**What AI helped with.** AI helped write a test that goes through every email template in French and English and fails if one contains income, score, tier, notice values or a date of birth. It also checks that these fields are refused when an email is prepared, and that account notices say to sign in for details. The wording of the French digest was aligned with the other emails.

**How we verified it**

- `test_email_privacy.py`: 212 cases over all templates. With the other notification tests, 385 passed locally.
- [@Anthony4044](https://github.com/B-A-D-R-SL/iris/pull/802#pullrequestreview-6067350048) ran the tests and put a sensitive field in a template to see them fail.

**Problems found and corrections**

- The test missed a sensitive field written with a template filter. [Review](https://github.com/B-A-D-R-SL/iris/pull/802#discussion_r4702720899) · [`95ba444`](https://github.com/B-A-D-R-SL/iris/commit/95ba444)
- Known limit: some emails include a reason typed by staff. The tests can't check what a person writes there.

<details>
<summary>Files with substantial AI help</summary>

- `backend/modules/notifications/tests/test_email_privacy.py`
- `backend/modules/notifications/templates/notifications/fr/digest_body.txt`

</details>

## Setup and tooling

## Fixes

### FIX-35 Split PartnerApply and PartnerApplications under the size limits

**Story** [#758](https://github.com/B-A-D-R-SL/iris/issues/758) · **Pull request** [#809](https://github.com/B-A-D-R-SL/iris/pull/809) · **Directed by** @Reuven01 · **AI tool** OpenAI Codex · **Level** 50% or more AI-generated

**What AI helped with.** OpenAI Codex split the partner application form and the staff review screen into smaller components, hooks, validation groups and API functions, and removed their exceptions to the size limits. The behaviour of both screens stayed the same.

**How we verified it**

- `PartnerApply.test.tsx` and `PartnerApplications.test.tsx`: the tests of both screens pass after the split.
- `partnerApplicationsApi.test.ts`: badly formed refusals, server errors and lists that fail to load.
- ESLint passes without the two exceptions: 50 lines per function, complexity 15.
- Review by [@DaniK1001](https://github.com/B-A-D-R-SL/iris/pull/809#pullrequestreview-6144403096).

**Problems found and corrections**

- Failures had no tests. [Review](https://github.com/B-A-D-R-SL/iris/pull/809#discussion_r4762992636) · [`e04c4e9`](https://github.com/B-A-D-R-SL/iris/commit/e04c4e9)
- The API file was in the wrong folder, and components received more than they needed. [Review](https://github.com/B-A-D-R-SL/iris/pull/809#discussion_r4764430646) · [`26f7d21`](https://github.com/B-A-D-R-SL/iris/commit/26f7d21)
- Dependency updates had been added to repair the audit. They were taken out to keep the pull request to its subject ([`c41b8b7`](https://github.com/B-A-D-R-SL/iris/commit/c41b8b7)) and came back in [FIX-37](https://github.com/B-A-D-R-SL/iris/issues/812).

<details>
<summary>Files with substantial AI help</summary>

- `frontend/eslint.config.js`
- `frontend/src/areas/public/pages/PartnerApply.tsx`
- `frontend/src/areas/staff/pages/PartnerApplications.tsx`
- `frontend/src/features/stores/partnerApplicationsApi.ts`
- `frontend/src/areas/public/pages/PartnerApply.test.tsx`
- `frontend/src/features/stores/partnerApplicationsApi.test.ts`

</details>

### FIX-36 Align the repository docs with the tentative Release 2 deployment target

**Story** [#759](https://github.com/B-A-D-R-SL/iris/issues/759) · **Pull request** [#774](https://github.com/B-A-D-R-SL/iris/pull/774) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code updated `README.md` and `docs/01-project/overview.md` to match the team's decision of November 23, 2026: Release 2 is a private Azure deployment with fictional data (tentative), and production and the pilot with real households move to Release 3.

**How we verified it**

- A search over the repository's Markdown files found no other document that ties the pilot or production to Release 2.
- Review by [@ammarranko](https://github.com/B-A-D-R-SL/iris/pull/774#pullrequestreview-6033635941). There are no tests: documentation only.

**Problems found and corrections**

- The README mentioned the Release 2 plan without a link. [Review](https://github.com/B-A-D-R-SL/iris/pull/774#pullrequestreview-6033635941) · [`e1538bf`](https://github.com/B-A-D-R-SL/iris/commit/e1538bf)
- The README presented the private deployment as decided, while the plan is tentative. [Review](https://github.com/B-A-D-R-SL/iris/pull/774#pullrequestreview-6033635941) · [`e1538bf`](https://github.com/B-A-D-R-SL/iris/commit/e1538bf)

<details>
<summary>Files with substantial AI help</summary>

- `README.md`
- `docs/01-project/overview.md`

</details>
