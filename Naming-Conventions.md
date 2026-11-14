| What | Convention | Example | Source |
| --- | --- | --- | --- |
| Backend modules | Lowercase business area | `stores`, `households`, `reservations` | [Architecture](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#module-ownership) |
| Files inside a module | `api/`, `services.py` (writes), `queries.py` (reads), `domain/` (pure rules), `models.py`, `tasks.py` (background jobs) | `stores/services.py` | [[Component Diagram]] |
| Models | Singular, PascalCase | `Household`, `IncomeNotice` | [Schema](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/database-schema.md) |
| Fields | snake_case, the same name in the API, the database and the Figma layer | `street_number`, `postal_code` | [Forms and fields](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md) |
| Money fields | Integer cents, name ends in `_cents` | `default_value_cents` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions), review rule 6 |
| Domain terms in code | The glossary's code name | `household`, `holder` | [Glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md) |
| API paths | Plural nouns, kebab-case, trailing slash; `/api/store/` for store staff, `/api/staff/` for intake workers and admins | `/api/partner-applications/` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions) |
| API actions | A verb only for state changes that aren't plain updates | `POST /api/staff/partner-applications/{id}/approve/` | [API](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md#conventions) |
| Translation keys | Three segments, `area.screen.element`, camelCase within a segment; four only for the listed option groups | `store.newListing.title` | [Glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md#translation-keys) |
| Frontend folders | `app/`, `areas/`, `features/`, `shared/` | `shared/i18n/` | [[Component Diagram]] |
| Tests | `test_*.py` and `*.test.ts(x)`; test names state the rule they check | `test_database_allows_only_one_badr_store` | [[Testing Plan]] |
| Branches, commits, pull requests | See [[Pull Request & Code Review Process]] | `T-00.08.3 chore(git): add commit policy hooks` | |

## Documented exceptions

### Listing quantity

The listing API uses `quantity` in requests, responses and validation errors. It maps to `Listing.quantity_total` in the database.

This is an intentional exception to the Fields convention above. The API name is retained for compatibility with existing clients and generated TypeScript types. The database name distinguishes the total offered quantity from `quantity_reserved`.

Tracked in [FIX-01 (#627)](https://github.com/B-A-D-R-SL/iris/issues/627).

Python and TypeScript style is enforced by Ruff, ESLint and Prettier in CI ([[Continuous Integration]]).

## Coding styles we follow
- **Python:** [PEP 8](https://peps.python.org/pep-0008/), checked by Ruff. The project rules are in [`backend/pyproject.toml`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml).
- **Django:** the [Django coding style](https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/coding-style/). One business area per module. The finished example is [`backend/modules/categories/`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/modules/categories).
- **React:** ESLint and Prettier, configured in [`frontend/eslint.config.js`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js).

