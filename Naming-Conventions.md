| What | Convention | Example | Source |
| --- | --- | --- | --- |
| Backend modules | Lowercase business area | `stores`, `households`, `reservations` | [Architecture](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#module-ownership) |
| Files inside a module | `api/`, `services.py` (writes), `queries.py` (reads), `domain/` (pure rules), `models.py`, `tasks.py` (background jobs) | `stores/services.py` | [[Component Diagram]] |
| Models | Singular, PascalCase | `Household`, `IncomeNotice` | [Schema](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/database-schema.md) |
| Python names | Functions, variables and modules in snake_case; classes in PascalCase; constants in UPPER_SNAKE_CASE. Exceptions are named for the condition they report (see exceptions below). Checked by Ruff's `N` rules | `take_units`, `ReservationRefused`, `CODE_ATTEMPTS` | [PEP 8](https://peps.python.org/pep-0008/#naming-conventions) |
| Fields | snake_case, the same name in the API, the database and the Figma layer | `street_number`, `postal_code` | [Forms and fields](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md) |
| Money fields | Integer cents, name ends in `_cents` | `default_value_cents` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions), review rule 6 |
| Domain terms in code | The glossary's code name | `household`, `holder` | [Glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md) |
| API paths | Plural nouns, kebab-case, trailing slash; `/api/store/` for store staff, `/api/staff/` for intake workers and admins. Singular only for the exceptions below | `/api/partner-applications/` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions) |
| API actions | A verb only for state changes that aren't plain updates | `POST /api/staff/partner-applications/{id}/approve/` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions) |
| Translation keys | Three segments, `area.screen.element`, camelCase within a segment; four only for the listed option groups | `store.newListing.title` | [Glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md#translation-keys) |
| Frontend folders | `app/`, `areas/`, `features/`, `shared/` | `shared/i18n/` | [[Component Diagram]] |
| Frontend test helpers | `src/test/`: the shared test setup and render helper, fictional API responses reused by several tests (named for the feature, camelCase), checks that cover the whole app, and `*.typecheck.ts` files that the TypeScript build checks instead of Vitest | `test/render.tsx`, `test/householdSearch.ts`, `test/i18n.test.ts`, `test/api-types.typecheck.ts` | [[Testing Plan]] |
| Tests | `test_*.py` and `*.test.ts(x)`; test names state the rule they check | `test_database_allows_only_one_badr_store` | [[Testing Plan]] |
| Branches, commits, pull requests | See [[Pull Request & Code Review Process]] | `T-00.08.3 chore(git): add commit policy hooks` | |

## Documented exceptions

### Listing quantity

The listing API uses `quantity` in requests, responses and validation errors. It maps to `Listing.quantity_total` in the database.

This is an intentional exception to the Fields convention above. The API name is retained for compatibility with existing clients and generated TypeScript types. The database name distinguishes the total offered quantity from `quantity_reserved`.

Tracked in [FIX-01 (#627)](https://github.com/B-A-D-R-SL/iris/issues/627).

### Singular API paths

Collections use plural nouns. A few paths name one thing that is not a collection, so they are singular:

- `/api/me/`: the signed-in user's own account.
- `/api/staff/audit/`: the audit log, searched as a whole.
- `/api/health/` and `/api/schema/`: the health check and the API description.

`/api/auth/` belongs to django-allauth and keeps its names.

### `language` on `/api/me/`

`GET /api/me/` returns the signed-in user's language as `language`, while the model field is `User.preferred_language`. The serializer maps one to the other with `source="preferred_language"` ([accounts/api/serializers.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/api/serializers.py#L14-L18)).

This is an exception to the Fields convention (same name in the API and the database). The API name is the one in the [API design](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md) ("id, name, role, store, and language") and in the frontend's generated types (`frontend/src/shared/api/generated.d.ts`); renaming either side would break the other. In the database, `preferred_language` separates the user's saved choice from the language of a single request. The field is read-only in the API.

### `shared.status.*` translation keys

Status labels use four segments, `shared.status.<record>.<status>`, for example `shared.status.household.review_required`. Two things differ from the Translation keys convention:

- They have four segments but are not one of the four option groups listed in the [glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md#translation-keys).
- The last segment is snake_case, not camelCase.

The reason: the last segment is the status value exactly as the API sends it (for example `review_required`), and `<record>` is the kind of record (`household`, `category` and so on). [StatusBadge.tsx](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/ui/StatusBadge.tsx#L38) builds the key from those two values, so no separate table maps server values to label keys; an unknown status is shown as is and logged. All status wording lives in this one catalogue in `common.json`. [i18n.test.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/test/i18n.test.ts#L110-L135) allows exactly this pattern: four segments and a snake_case last segment only under `shared.status`.

### Exception names

Python exceptions are named for the condition they report, such as `HolderTooYoung`, `ReservationRefused` or `PickupRefused`. The `Error` suffix is optional: PEP 8 asks for it only when the exception is an error, and many of ours are refusals the caller expects. Ruff's N818 rule, which requires the suffix, is turned off for this reason in [`backend/pyproject.toml`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml).

## Coding styles we follow
- **Python:** [PEP 8](https://peps.python.org/pep-0008/), checked by Ruff in CI ([[Continuous Integration]]). Ruff also checks PEP 8 names (`N` rules) and keeps each function's cyclomatic complexity at 15 or less (`C901`). The project rules are in [`backend/pyproject.toml`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml), and [`test_lint_rules.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/tests/test_lint_rules.py) fails if they are removed.
- **Django:** the [Django coding style](https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/coding-style/). One business area per module. The finished example is [`backend/modules/categories/`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/modules/categories).
- **React:** ESLint and Prettier, checked in CI and configured in [`frontend/eslint.config.js`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js).

