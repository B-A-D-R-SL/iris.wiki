How Iris is split into modules, which modules may call which, and how each module and the React application are built inside. It matches `main` and the import-linter contracts in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml), which CI checks. More detail: [architecture.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md). The classes inside each module are on [[Class Diagram]].

## Modules

The backend has 15 business modules in `backend/modules/`, each a Django app.

| Module | Business models | Responsibility | State |
| --- | --- | --- | --- |
| accounts | User, Invitation | Sign-in, roles, store assignments and invitations | Built |
| stores | Store, PartnerApplication | Partner applications, decisions and store administration | Built |
| households | Household, Member, HouseholdDraftEvent | Walk-in files, members, draft history, status, validity and staff search | Built |
| documents | IncomeNotice | Staff-entered income evidence and private notice files | Built |
| eligibility | EligibilityDecision | Eligibility calculation, with its inputs and result kept unchanged | Built |
| rules | RuleSetVersion | Versioned thresholds, limits and timing settings | Built |
| categories | Category | Bilingual goods categories, food flag and default value | Built |
| listings | Listing | Store offers, quantities, pickup windows, photos and safety checks | Built |
| reservations | Reservation | Reserving, pickup confirmation, and cancellation when a file is suspended or a store deactivated (a household can't cancel yet: US-43) | Built |
| audit | AuditEvent | Action records without personal data, and the audit search | Built |
| notifications | EmailLog | Queued email delivery and its outcomes | Built |
| privacy | None | Shared check for sensitive details in free-text reasons; privacy-rights workflows later | Started |
| priority | None | Household tiers, early access and strikes (US-50 to US-56) | Planned |
| review | None | Staff review of files that automatic approval didn't settle (US-64 to US-68) | Planned |
| reporting | None | Staff dashboards and exports (US-70 to US-72, US-83) | Planned |

The three planned modules are registered in `INSTALLED_APPS` but contain only `apps.py` and a README: no models, services or endpoints.

`backend/modules/common` isn't a business module: it holds the postal-code and phone-number clean-up that stores and households share. It has no tables and isn't registered as a Django app.

## Module dependencies

An arrow means the module at its tail may call the public `services.py` or `queries.py` of the module at its head. Arrows aren't foreign keys or network calls.

- **Solid arrow:** the code makes this call today.
- **Dashed arrow:** import-linter allows it, but no code uses it yet. These belong to the planned modules.
- **Thick arrow:** any module, built or planned, may call the shared interfaces: rules, audit, notifications and the role checks in `accounts.queries`. Calls between the shared interfaces themselves aren't drawn; they're in the table below.

```mermaid
flowchart LR
    subgraph Built["Built business modules"]
        accounts
        stores
        households
        documents
        eligibility
        categories
        listings
        reservations
        privacy["privacy<br/>reason check only"]
    end

    subgraph Planned["Planned modules: no code yet"]
        priority
        review
        reporting
    end

    subgraph Shared["Shared interfaces"]
        rules
        audit
        notifications
        roles["accounts.queries<br/>role checks"]
    end

    stores --> accounts
    stores --> categories
    stores --> listings
    stores --> reservations
    stores --> privacy
    households --> accounts
    households --> documents
    households --> eligibility
    households --> reservations
    households --> privacy
    eligibility --> households
    listings --> categories
    listings --> stores
    reservations --> listings
    reservations --> households
    audit --> eligibility
    audit --> privacy

    households -.-> priority
    households -.-> review
    listings -.-> priority
    reservations -.-> priority
    priority -.-> households
    priority -.-> eligibility
    priority -.-> review
    review -.-> households
    privacy -.-> accounts
    privacy -.-> households
    reporting -.-> households
    reporting -.-> listings
    reporting -.-> reservations
    reporting -.-> stores

    Built ==> Shared
```

Six pairs of modules call each other. import-linter allows all of them. The first three are business workflows, explained in [architecture.md section 4](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#4-release-1-module-dependencies) and its [Release 1 review](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#changes-and-reasons). The other three go through the shared interfaces.

| Pair | Why both ways |
| --- | --- |
| households and eligibility | Approval asks eligibility for a decision; eligibility reads the household's confirmed income through `households.queries` |
| households and reservations | Suspending a household cancels its reservations; reserving locks the household row |
| stores and listings | Deactivating a store cancels its open listings; posting a listing reads the store |
| audit and rules | Publishing a rule version records an audit event; audit reads the maximum length of a suspension reason from rules |
| audit and eligibility | A decision records an audit event; audit checks that an automatic-decision event matches a saved decision (`eligibility.queries`) |
| accounts and notifications | Account emails from the sign-in library (allauth) go through notifications; the email task checks that an invitation is still usable (`accounts.queries`) |

Other contracts checked in CI:

- `adapters/` never imports the Django project (`iris`).
- `domain/` code imports no Django, DRF, models, services, queries or tasks.
- Only the `seed` command, outside the modules, imports module models (reason at the top of `backend/iris/management/commands/seed.py`).

## Layers inside a module

- `domain/` holds pure business rules: no Django, database, network code or adapters.
- Each module writes only its own tables; other modules go through its public services and queries.
- One exception: `manage.py seed` writes demo rows into every module's tables, because the workflows can't create some of them yet (for example no-show reservations). The import-linter contract "Only the seed command imports module models" stops any other file in `iris` or `adapters` from doing the same.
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
    ADP["Adapters<br/>file storage, photos and email"]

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

Only `notifications` has a `tasks.py` so far. A module adds the files it needs when its first story starts; the empty placeholder files inside built modules were removed in FIX-06.

## Adapters

Outside services are reached only through `backend/adapters/`, so tests and local development use replacements.

| Adapter | Used for | Staging provider | Development and tests |
| --- | --- | --- | --- |
| `file_store` | Notices of assessment | Private Azure Blob Storage; Iris proxies staff downloads | Azurite and an in-memory fake |
| `blob_photos` and `photos` | Listing photos: checked, resized, stripped of metadata | Private Azure Blob Storage; read links last at most 5 minutes | Azurite and injected test stores |
| `mailer` | Email | Azure Communication Services | Mailpit (SMTP) and a fake |

Planned: a `document_reader` adapter for reading notices automatically ([ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md), [[Notice Reading]]).

## Frontend

The React application in `frontend/src/` has four layers. A layer imports only from the layers below it, and may skip layers (routes in `app/` import `features/` and `shared/` directly). ESLint's `no-restricted-imports` rule in [frontend/eslint.config.js](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/eslint.config.js) fails CI on an upward import (FIX-13). Tests are exempt so they can render the whole app.

```mermaid
flowchart LR
    app["app/<br/>routes, layouts, providers, theme"]
    areas["areas/<br/>public, household, store and staff screens"]
    features["features/<br/>code for one backend module"]
    shared["shared/<br/>API types, auth, forms, translations, UI"]

    app --> areas
    areas --> features
    features --> shared
```

| Folder | Holds |
| --- | --- |
| `app/` | Routes per area (`app/routes/`), layouts (`app/layouts/`), providers, theme, role guards and the error boundary |
| `areas/` | One folder per area (`public`, `household`, `store`, `staff`), each with its `pages/` and, for household and store, `components/` |
| `features/` | `accounts`, `categories`, `households`, `listings`, `reservations` and `stores`, each with its own API calls (`api.ts`) |
| `shared/` | Generated API types and the CSRF helper (`shared/api`), auth, forms, French and English translations, UI components and the logger |

## Revisions

| Date | Change | Why |
| --- | --- | --- |
| 2026-11-16 | 15 modules with their state; dependency arrows taken from import-linter, solid where the code calls and dashed where only allowed; the pairs that call each other; adapters for notices, photos and email; frontend layers from FIX-13 | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the page showed 11 modules, an arrow that wasn't allowed at the time, none of the edges to priority, review, privacy or reporting, and a `pages/` folder the frontend no longer has |
