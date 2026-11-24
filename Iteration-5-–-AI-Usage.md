**Release 2** · November 18 to December 1, 2026 · [Iteration 5 milestone](https://github.com/B-A-D-R-SL/iris/milestone/35)

Part of the [[AI Usage]] record, which lists the tools, the declaration rules and how to add an entry.
Each entry gives what AI did, how we verified it and what we corrected.

## Summary

| Feature | Directed by | AI tool | Level | Pull request |
| --- | --- | --- | --- | --- |
| [US-93 Link a walk-in household to its Iris account](#us-93-link-a-walk-in-household-to-its-iris-account) | @MassPaol | Claude Code (Anthropic) | 50% or more | [#798](https://github.com/B-A-D-R-SL/iris/pull/798) |

## User stories

### US-93 Link a walk-in household to its Iris account

**Story** [#704](https://github.com/B-A-D-R-SL/iris/issues/704) (tasks [#705](https://github.com/B-A-D-R-SL/iris/issues/705), [#706](https://github.com/B-A-D-R-SL/iris/issues/706), [#707](https://github.com/B-A-D-R-SL/iris/issues/707), [#708](https://github.com/B-A-D-R-SL/iris/issues/708), [#709](https://github.com/B-A-D-R-SL/iris/issues/709)) · **Pull request** [#798](https://github.com/B-A-D-R-SL/iris/pull/798) · **Directed by** @MassPaol · **AI tool** Claude Code (Anthropic) · **Level** 50% or more AI-generated

**What AI helped with.** Claude Code wrote, under Massimo's direction, the plan, then the code, tests and docs for all five tasks. That covered the invitation's household and acceptance link ([#706](https://github.com/B-A-D-R-SL/iris/issues/706)), the counter link and staff account card ([#707](https://github.com/B-A-D-R-SL/iris/issues/707)), resending the invitation ([#709](https://github.com/B-A-D-R-SL/iris/issues/709)), and the wording, email and docs ([#708](https://github.com/B-A-D-R-SL/iris/issues/708)). Tests were written alongside ([#705](https://github.com/B-A-D-R-SL/iris/issues/705)). Massimo chose the identity check: staff compare the account's name with the person's ID and must tick a confirmation.

**How we verified it**

- `backend/modules/households/tests/linking/` (7 files) covers linking on acceptance, every counter-link refusal (role, deactivated, already linked, no email, unapproved), both endpoints through the API and the database, resending, and a real two-transaction race between a resend and an acceptance.
- `reservations/tests/browse/test_linked_holder.py` shows that a linked walk-in holder can browse and reserve. With the link receiver disabled, both requests got 403.
- `tests/test_endpoint_access.py` checks that both new endpoints refuse every role except intake workers and admins.
- The full backend suite passed 3505 tests at 96.14% coverage (the changed services are 96–99%). Its one failure, a search p95 latency check, fails the same way on `main` on the same machine.
- On the frontend, `HouseholdAccount.test.tsx` has 11 cases, and the Link button stays disabled until the ID check is ticked. ESLint, tsc, Prettier and the build passed.
- Before the PR, a separate Claude Code session reviewed the whole branch. Its findings are listed below. Links to the teammates' review comments on [#798](https://github.com/B-A-D-R-SL/iris/pull/798) will be added before the merge.

**Problems found and corrections**

- The review found that the set-password page said "temporarily unavailable" when the household already had an account, because the page didn't know the error code. The code now has its own message, and a test that failed first covers it.
- The review found that resending while the old link was being accepted took database locks in the opposite order and could deadlock. A test reproduced the deadlock, then resend was changed to take the locks in the same order as acceptance.
- The first version of that race test waited with a fixed sleep, which the repository bans. It now waits until PostgreSQL reports a blocked lock.
- The "linked" card promised that the household could browse and reserve, even when its file is suspended. It now says that online access follows the file's status.
- Tests didn't name the BR-HH-ACCOUNT rule IDs, and the endpoint access sweep missed the two new routes. Both were added.
- Before opening the PR, the reserve half of the fourth acceptance criterion turned out to have no test, so one was added.
- Functions over the 50-line ESLint limit were split, and four-part translation keys were flattened to the three parts the repository's key test requires.

<details>
<summary>Files with substantial AI help</summary>

- `backend/iris/observability.py`
- `backend/iris/settings/base.py`
- `backend/modules/accounts/{models,queries,services}.py`
- `backend/modules/accounts/api/views.py`
- `backend/modules/accounts/tests/test_{account_for_email,invitation_household}.py`
- `backend/modules/audit/{models,services}.py`
- `backend/modules/audit/tests/test_account_events.py`
- `backend/modules/households/{_approval,account_link_queries,account_link_services,apps,models}.py`
- `backend/modules/households/api/{account_views,serializers,urls}.py`
- `backend/modules/households/tests/linking/{conftest,helpers}.py`
- `backend/modules/households/tests/linking/test_{account_api,account_state,invitation_link,link_existing,resend,resend_api,resend_concurrency}.py`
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

## Setup and tooling

## Fixes
