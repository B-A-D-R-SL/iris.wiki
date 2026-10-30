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

## Where to see it in the code

The categories module is the copy-this example ([reference guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/reference-module.md)).

- Rules: [`backend/modules/categories/domain/rules.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/domain/rules.py)
- The write action: [`backend/modules/categories/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/services.py)
- The endpoint: [`backend/modules/categories/api/views.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/api/views.py)
- Email behind an adapter: [`backend/adapters/mailer/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/mailer/base.py)
