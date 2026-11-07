How Iris is split into modules, and how each module is built inside. Source: [architecture.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md).

## Modules

| Module | Business models | Responsibility |
| --- | --- | --- |
| accounts | User, Invitation | Sign-in, roles, store assignments and invitations |
| stores | Store, PartnerApplication | Partner applications, decisions and store administration |
| households | Household, Member | Walk-in files, membership, status and validity |
| documents | IncomeNotice | Staff-entered income evidence and private file references |
| eligibility | EligibilityDecision | Eligibility calculation and preserved decision inputs and results |
| rules | RuleSetVersion | Versioned thresholds, limits and timing settings |
| categories | Category | Goods categories and category-specific safety information |
| listings | Listing | Store offers, quantities and collection windows |
| reservations | Reservation | Reservations, cancellation and pickup confirmation |
| audit | AuditEvent | Action records without personal data in event metadata |
| notifications | EmailLog | Queued email delivery and delivery outcomes |

Built so far: `rules` and `stores`; `categories` and `eligibility` hold their seed data.

## Module dependencies

Arrows are the allowed Python service and query calls between modules. They aren't foreign keys or network calls. import-linter checks module boundaries in CI.

```mermaid
flowchart LR
    subgraph Core["Release 1 business modules"]
        accounts
        stores
        households
        documents
        eligibility
        categories
        listings
        reservations

        stores --> accounts
        households --> accounts
        households --> documents
        households --> eligibility

        listings --> categories
        listings --> stores
        reservations --> listings
        reservations --> households
    end

    subgraph Shared["Shared public interfaces available to the business modules"]
        rules
        audit
        notifications
    end

    Core -. "May call documented services and queries" .-> Shared
```

## Layers inside a module

- `domain/` holds pure business rules: no Django, database, network code or adapters.
- Each module writes only its own tables; other modules go through its public services and queries.
- One exception: `manage.py seed` writes demo rows into every module's tables, because the workflows cannot create them yet (approved files, picked-up reservations). The import-linter contract "Only the seed command imports module models" stops any other file in `iris` or `adapters` from doing the same. The reason is at the top of `backend/iris/management/commands/seed.py`.
- Eligibility, limits and time windows come from versioned rules, never from the frontend.

```mermaid
flowchart TB
    HTTP["React application<br/>HTTP request"]
    API["api/<br/>authenticate, authorize and validate input"]
    SVC["services.py<br/>use cases and transactions"]
    QRY["queries.py<br/>read-only access"]
    DOM["domain/<br/>pure business rules"]
    ORM["models.py<br/>own module tables"]
    OTHER["Other modules<br/>public services and queries"]
    RULES["rules module<br/>versioned settings"]
    TASK["tasks.py<br/>background jobs"]
    ADP["Adapters<br/>file storage and email"]

    HTTP --> API
    API --> SVC
    API --> QRY
    SVC -->|"Inputs and rule values"| DOM
    SVC --> ORM
    QRY --> ORM
    SVC --> OTHER
    SVC -->|"Read rule settings"| RULES
    SVC -->|"Queue after commit"| TASK
    SVC --> ADP
    TASK --> ADP
```

## Adapters

Outside services are reached only through adapters, so tests and local development use replacements.

| Adapter | Staging provider | Development and tests |
| --- | --- | --- |
| file_store | Private Azure Blob Storage | Azurite and a test fake |
| mailer | Azure Communication Services | Mailpit and a test fake |

Built so far: the mailer (SMTP).

## Frontend

| Folder | Holds |
| --- | --- |
| `app/` | Routing and providers |
| `areas/` | Public, household, store and staff layouts |
| `features/` | Module-specific code |
| `shared/` | Reusable components and French and English translations |

Built so far: `app/`, `shared/` and a `pages/` folder for the home page.
