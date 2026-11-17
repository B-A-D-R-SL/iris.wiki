Iris is a **modular monolith**: one Django application and one React application. Each business module owns its tables and exposes public services and queries to the others.

This is the Release 1 design. The detailed version, with every diagram and the open decisions, is [architecture.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md), which module owners keep up to date. What Release 1 includes is on [[Release 1 Overview]].

## Why a modular monolith

From [ADR 0001](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md): ten part-time students build Iris in one year for B.A.D.R., a nonprofit with no developers that must run it cheaply afterwards. The main risks are wrong eligibility or priority decisions, privacy, cost and handover, not scale.

| Need | How the decision answers it |
| --- | --- |
| Ten people in parallel without breaking each other | One module per pair, walls checked in CI |
| Never two households for the last unit | One database, one atomic update |
| Fair, explainable decisions | Rules in plain Python, tested exhaustively, with versioned settings |
| B.A.D.R. changes its policy | Thresholds and weights in admin settings |
| Data in Quebec, low cost | Azure Canada East, one container |
| Simple handover | One application to run |

Canada East is the production region. Staging could not be created there: the student subscription allows only West US 2 and West US, and the staging region is still pending ([[Deployment Plan]]).

| Alternative considered | Better at | Why not |
| --- | --- | --- |
| Microservices | Isolation, scaling one part | Cost, complexity, harder reservations, hard handover |
| Serverless functions | Pay per use | Cold starts, hard local testing, transactions |
| Supabase (backend-as-a-service) | Less back-end code | Rules in SQL, hard to test and version; vendor dependence |
| Power Apps (low-code) | Maintenance by B.A.D.R. | Licences for households, cannot express our rules, little software engineering |
| Spring Boot, ASP.NET, NestJS | Teams stronger in Java, C# or TypeScript | Django gives admin, security and migrations built in; Python suits the AI work |

## System context

Households show their Revenu Québec notices of assessment to staff at the walk-in counter. Intake workers and admins upload those files and enter the notice values in Iris; households don't upload notices themselves in Release 1. The household arrow to Iris is dashed: the browse and reserve API is built and tested, but nothing yet links a household to a user account, so no household can sign in until US-93 ([#704](https://github.com/B-A-D-R-SL/iris/issues/704), Release 2). The notice and threshold arrows are supplied documents and reference data, not live connections to government systems.

```mermaid
flowchart LR
    HH["Households<br/>notices shown to staff at the walk-in counter"]
    ST["Partner-store staff and managers<br/>including the B.A.D.R. store"]
    IW["B.A.D.R. intake workers and admins"]
    B["Businesses applying to become partners"]
    I["Iris — Release 1"]
    RQ["Revenu Québec notice of assessment<br/>provided by the household"]
    SC["Statistics Canada<br/>income-threshold reference table"]
    AZ["Azure staging target — activation pending<br/>private files; email data in Canada"]

    HH -.->|"Browse and reserve: API built;<br/>account not linked to the household until US-93 (Release 2)"| I
    HH -->|"Show notices at the counter"| IW
    ST -->|"Post goods and confirm pickup"| I
    IW -->|"Register households; upload notices;<br/>enter values, decide, search and audit"| I
    B -->|"Submit partner application"| I
    RQ -. "Document the household provides" .-> HH
    SC -. "Reference thresholds" .-> I
    I -->|"Uses platform services"| AZ
```

## Containers

The API and the background worker run from the same release image, and [release.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/release.py) supervises both: if one stops, the container stops. Locally, Docker Compose runs the worker as its own service. Azure hosting isn't active yet; see [[Deployment Infrastructure]].

The worker is built: it sends email with retries, cleans up finished email jobs and recovers stalled ones. Scheduled lifecycle jobs (file expiry, no-shows) are planned; no task runs them yet.

```mermaid
flowchart TB
    subgraph Browser["Phone or computer browser"]
        React["React 19 + TypeScript<br/>public, household, store and staff areas"]
    end

    subgraph Azure["Azure staging target — activation pending; fictional data only"]
        subgraph Iris["Iris deployment — common release image"]
            API["Django 6.1 + Django REST Framework<br/>serves the built React application"]
            Worker["Procrastinate worker<br/>email delivery, email-job cleanup<br/>and stalled-job recovery"]
        end

        DB[("PostgreSQL 17<br/>application data and job queue")]
        Blob[("Private Blob Storage<br/>notices and listing photos")]
        Mail["Communication Services<br/>email"]
        Vault["Key Vault<br/>runtime secrets"]
    end

    React -->|"HTTPS /api"| API
    React -->|"Short-lived photo links"| Blob
    API --> DB
    API --> Blob
    API -->|"Runtime configuration"| Vault
    Worker --> DB
    Worker --> Mail
```

## Key decisions

- Backend APIs check role and ownership before calling services; business rules run only on the backend.
- Thresholds, limits and timing settings come from versioned rules (`RuleSetVersion`).
- Emails are queued after the database commit and delivered by background jobs through an adapter.
- Money is integer cents; dates and times are time-zone aware.
- Notices and listing photos are private files; the database stores only references to them.
- Logs and audit records never contain document contents or income values.
- Staging uses generated test data; real personal data waits for the signed privacy impact assessment.

## API

React talks to Django through REST and JSON under `/api/`. drf-spectacular generates the OpenAPI schema at `/api/schema/` (browsable docs at `/api/docs/`), and the frontend's TypeScript types are generated from it; CI fails when they're out of date. Conventions and the status of every endpoint: [api.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md). Implemented: the endpoints behind every screen under "Built so far" below, including sign-in and the current account, invitations, partner applications, listing posting and pickup for stores, browsing and reserving for households (built and tested at API level; households can't sign in until US-93), and the staff endpoints for households, walk-ins, notices, decisions, partners, stores, categories and the audit log.

## Where the architecture lives in the repository

| Folder | What it holds |
| --- | --- |
| [`backend/iris`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/iris) | The Django project: settings per environment, URLs, the API error handler, logging (`observability.py`), throttling, the staging readiness check and the release supervisor (`release.py`) |
| [`backend/modules/*`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/modules) | One Django app per business module. Inside each: `api/` (views and serializers), `services.py` (writes), `queries.py` (reads), `domain/` (pure rules), `models.py`, `migrations/`, `tests/` |
| [`backend/adapters`](https://github.com/B-A-D-R-SL/iris/tree/main/backend/adapters) | Outside services behind interfaces: file storage, listing photos and email, each with a fake for tests |
| [`frontend/src/app`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/src/app) | App shell: providers, theme, routes per area, role guards, navigation |
| [`frontend/src/areas`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/src/areas) | Screens per user area: `public`, `household`, `store`, `staff` |
| [`frontend/src/features`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/src/features) | Data hooks and components per business module, shared between areas |
| [`frontend/src/shared`](https://github.com/B-A-D-R-SL/iris/tree/main/frontend/src/shared) | API client and generated types, auth, form fields and validators, translations, UI parts, the logger |
| [`tools/`](https://github.com/B-A-D-R-SL/iris/tree/main/tools) | Not part of the app: the mock notice generator, the SET-19 notice-reading spike and the container smoke test |

The module layers and allowed dependencies are on [[Component Diagram]]; import-linter enforces them in CI (contracts in [`backend/pyproject.toml`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml)).

## Non-CRUD flows in the code

The flows with real business logic, beyond saving and showing records:

| Flow | What it does | Code |
| --- | --- | --- |
| Eligibility engine | Compares household size and adult incomes with the versioned low-income thresholds (LICO) and returns the decision with the income, threshold and family size it used | [`eligibility/domain/eligibility.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/domain/eligibility.py) `decide`; [`eligibility/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/eligibility/services.py) `decide_for_household` |
| Walk-in approval with notices | Refuses a notice until consent is recorded and audits each notice; approval re-checks the file under a lock, sets its validity and queues a set-password invitation (the account is not yet linked to the household: US-93) | [`households/notice_services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/notice_services.py) `record_walk_in_notice`; [`households/approval_services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/approval_services.py) `approve_walk_in`; [`households/_approval.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/_approval.py) |
| Duplicate detection | Finds open files that share a person or an address, rechecked under a lock so two intake workers can't submit the same one at once | [`households/queries.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/queries.py) `find_possible_duplicates`; [`households/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py) `locked_duplicate_check` |
| Suspension and reactivation | Changes the file status with a reason, cancels open reservations, writes an audit event and queues an email | [`households/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/services.py) `change_suspension` |
| Reservation with concurrency | Checks the household is approved and under its limits, then takes stock with one conditional update so two households never get the last unit | [`reservations/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/services.py) `reserve`; [`listings/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/services.py) `take_units` |
| Pickup confirmation | Store staff scan or type the code; the pickup window is checked and the reservation is locked while it is confirmed | [`reservations/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/services.py) `confirm_pickup`; [`reservations/domain/pickup.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/reservations/domain/pickup.py); [`PickupScanner.tsx`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/areas/store/components/PickupScanner.tsx) |
| Listing posting | Checks the limits and the safety lists, processes the photo and stores it privately | [`listings/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/services.py) `post_listing`; [`listings/domain/safety.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/listings/domain/safety.py); [`adapters/photos.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/adapters/photos.py) |
| Partner onboarding and store deactivation | Application, decision and manager invitation; deactivating a store cancels its listings and their reservations | [`stores/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/stores/services.py) `approve_application`, `deactivate_store`; [`accounts/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/accounts/services.py) `create_invitation` |
| Email delivery with retries | Emails are queued after the transaction commits; the worker sends them, retries temporary failures and cleans up old jobs | [`notifications/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/services.py) `send`; [`notifications/tasks.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/notifications/tasks.py) `EmailRetryStrategy`, `cleanup_email_jobs` |
| Audit log | Validates each event's metadata before saving it, and records which staff member viewed which household | [`audit/services.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/audit/services.py) `record`, `record_household_views` |
| Staff household search | Case- and accent-insensitive search matching the PostgreSQL indexes, limited to what the staff role may see | [`households/queries.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/queries.py) `search_for_staff`; [`households/search_expressions.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/households/search_expressions.py) |

## Key flows

Sequence and state diagrams in the architecture document:

- [Walk-in registration](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#6-sequence--walk-in-registration)
- [Partner onboarding](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#7-sequence--partner-onboarding)
- [Reserve and pickup](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#8-sequence--reserve-and-pickup)
- [Household file states](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#9-state--household-file) and [reservation states](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#10-state--reservation)

## Open decisions

Pickup-code lookup, partner-form storage and worker deployment are now decided and built. Still open: linking a walk-in household to its account (US-93, Release 2), the review queue, no-show and late-pickup handling, and checking the live Azure deployment. See [Review points](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture-workflows.md#review-points) and the [Release 1 review](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#release-1-review).

## Built so far

- **Backend:** 11 modules with tables (accounts, stores, households, documents, eligibility, rules, categories, listings, reservations, audit, notifications) and the privacy module's reason check. Workflows: sign-in, invitations, partner applications and decisions, store and category administration, walk-in registration with notices and the eligibility decision, staff search, suspension and reactivation, listing posting with photos and safety checks, browsing, reserving, pickup confirmation, the audit log and queued email. Adapters: notice files, listing photos and email.
- **Worker:** email delivery, email-job cleanup and stalled-job recovery, in Compose and in the release image.
- **Frontend:** the app shell with routes per area, the public, household, store and staff screens listed on [[UI Design Overview]], French and English translations, the logger and the generated API types.
- **Planned:** priority, review and reporting modules, privacy-rights workflows, scheduled lifecycle jobs and AI notice reading.

## More

- [[Component Diagram]]: modules, layers and dependencies
- [[Domain Model]], [[ER Diagram]] and [[Class Diagram]]
- [[Design Patterns]]
- [[Infrastructure & Tools]] and [[External Libraries]]
- [[Naming Conventions]]
- [[Notice Reading]]: which service reads notices of assessment (SET-19, proposed in ADR 0005)

## Revisions

| Date | Change | Why |
| --- | --- | --- |
| 2026-11-17 | Household arrow dashed (no household can browse or reserve until US-93 #704 links its account); production and staging regions; added the repository map and the non-CRUD flows with code links | Release 1 audit: the page implied households could browse and reserve, and the rubric asks for code links |
| 2026-11-16 | System context: staff upload the notices households show at the counter, and Azure is a staging target. Containers: the worker is built (email, cleanup, stalled-job recovery) and the browser reads photos through short-lived links; staging is a target, not yet active. API, open decisions and "Built so far" brought up to date; linked the new [[Class Diagram]] | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the page still described the state of early October (two modules built, health check only) |
