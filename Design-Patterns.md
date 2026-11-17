The patterns the Iris design relies on, and why. Sources: [architecture.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md), [domain-model.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/domain-model.md) and the [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md).

| Pattern | How Iris uses it | Why |
| --- | --- | --- |
| Modular monolith | One Django application split into modules; each owns its tables and exposes public services and queries | Ten people work in parallel without breaking each other, with one application to run ([[Architecture Overview]]) |
| Layered modules | `api/` → `services.py` / `queries.py` → `domain/` and `models.py` ([[Component Diagram]]) | Business rules in `domain/` stay pure and easy to test (review rule 1) |
| Command–query separation | `services.py` handles writes and transactions; `queries.py` is read-only | Other modules read safely without changing another module's data |
| Adapter | File storage and email are interfaces, with real providers in staging and fakes in tests | Provider-specific calls stay out of `domain/`; tests never call real services (review rule 9) |
| Versioned rules | Thresholds, limits and timing come from `RuleSetVersion`; each eligibility decision stores the version it used | B.A.D.R. can change its policy without a developer, and past decisions stay reproducible (review rule 2) |
| Immutable records | Eligibility decisions are never updated; audit events record each action | Decisions stay explainable and accountable |
| Queue after commit | Emails are queued only after the database transaction commits, then sent by background jobs | No email goes out for a change that was rolled back |
| Atomic conditional update | Stock is taken with one conditional database update, in the same transaction as the reservation | Two households can never get the last unit (review rule 3) |
| Generated API contract | The OpenAPI schema generates the frontend's TypeScript types; CI fails when they drift | Frontend and backend can't silently disagree |

## Framework best practices followed

Each practice links to one place it is implemented (links checked on November 17, 2026 against `main`).

### Django

| Practice | Where |
| --- | --- |
| Custom user model from the first migration, so accounts can change later without a data migration | [`accounts/models.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/models.py) `User`; `AUTH_USER_MODEL` in [`settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py) |
| One settings module per environment; secrets and hosts read from environment variables (django-environ) | [`backend/iris/settings/`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/iris/settings) (`base`, `local`, `test`, `staging`, `production`) |
| Production hardening: `DEBUG = False`, HTTPS redirect, HSTS, secure cookies | [`settings/production.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/production.py) |
| Argon2 password hashing | `PASSWORD_HASHERS` in [`settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py) |
| Writes in `transaction.atomic`, with `select_for_update` row locks where two users can race | [`reservations/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/services.py) `confirm_pickup` |
| Side effects (emails) only after commit with `transaction.on_commit` | [`eligibility/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/services.py), [`accounts/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/services.py) |
| Conditional `F()` updates instead of read-modify-write for stock | [`listings/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/services.py) `take_units` |
| Schema changes only through committed migrations, including SQL the ORM can't express (search indexes) | [`households/migrations/0004_staff_search_indexes.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/migrations/0004_staff_search_indexes.py) |

### Django REST Framework

| Practice | Where |
| --- | --- |
| Deny by default: every view needs an authenticated user unless it opts out | `DEFAULT_PERMISSION_CLASSES` in [`settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py); tested by FIX-07 ([#633](https://github.com/B-A-D-R-SL/iris/issues/633)) |
| Role checks as permission classes on the view | [`audit/api/views.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/api/views.py) `IsAuditAdmin` |
| Serializers validate every input before a service runs | [`households/api/approval_views.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/api/approval_views.py) `WalkInDecisionSerializer` |
| One exception handler gives every error the same JSON shape and hides internals | [`backend/iris/api.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/api.py) `exception_handler` |
| Rate limits through DRF throttles | [`backend/iris/throttling.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/throttling.py) |
| Schema-first contract with drf-spectacular | `SPECTACULAR_SETTINGS` in [`settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py); [generation guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/api-generation.md) |

### Procrastinate

| Practice | Where |
| --- | --- |
| Retry only temporary failures, with a bounded retry strategy; record permanent failures | [`notifications/tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) `EmailRetryStrategy` |
| Periodic cleanup of finished jobs | [`notifications/tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) `cleanup_email_jobs` |

### React, TanStack Query and Mantine

| Practice | Where |
| --- | --- |
| Server state in TanStack Query hooks, one client for the app | [`app/providers.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/providers.tsx); [`features/households/useHouseholdSearch.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/features/households/useHouseholdSearch.ts) |
| An error boundary so a crash shows a friendly page | [`app/AppErrorBoundary.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/AppErrorBoundary.tsx) |
| Routes grouped per area behind a role guard (the backend still decides access) | [`app/routes/staffRoutes.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/routes/staffRoutes.tsx); [`app/RequireRole.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/RequireRole.tsx) |
| One Mantine theme with semantic colour tokens instead of shade numbers | [`app/theme.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/theme.ts), [`app/tokens.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/app/tokens.ts) |
| All visible text through i18next keys, French and English | [`shared/i18n/`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/src/shared/i18n) |
| API types generated from the OpenAPI schema, not written by hand | [`shared/api/generated.d.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/api/generated.d.ts) |

### Tests

| Practice | Where |
| --- | --- |
| Factories for test data instead of fixtures | [`households/tests/factories.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/tests/factories.py) |
| Component tests query by role and label, as a user would | [`areas/store/pages/Confirm.test.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/store/pages/Confirm.test.tsx) |

## Where to see it in the code

The categories module is the copy-this example ([reference guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/reference-module.md)).

- Rules: [`backend/modules/categories/domain/rules.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/domain/rules.py)
- The write action: [`backend/modules/categories/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/services.py)
- The endpoint: [`backend/modules/categories/api/views.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/api/views.py)
- Email behind an adapter: [`backend/adapters/mailer/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/base.py)
