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

| Alternative considered | Better at | Why not |
| --- | --- | --- |
| Microservices | Isolation, scaling one part | Cost, complexity, harder reservations, hard handover |
| Serverless functions | Pay per use | Cold starts, hard local testing, transactions |
| Supabase (backend-as-a-service) | Less back-end code | Rules in SQL, hard to test and version; vendor dependence |
| Power Apps (low-code) | Maintenance by B.A.D.R. | Licences for households, cannot express our rules, little software engineering |
| Spring Boot, ASP.NET, NestJS | Teams stronger in Java, C# or TypeScript | Django gives admin, security and migrations built in; Python suits the AI work |

## System context

Households show their Revenu Québec notices of assessment to staff at the walk-in counter. Intake workers and admins upload those files and enter the notice values in Iris; households don't upload notices themselves in Release 1. The notice and threshold arrows are supplied documents and reference data, not live connections to government systems.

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

    HH -->|"Sign in, browse and reserve"| I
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

React talks to Django through REST and JSON under `/api/`. drf-spectacular generates the OpenAPI schema at `/api/schema/` (browsable docs at `/api/docs/`), and the frontend's TypeScript types are generated from it; CI fails when they're out of date. Conventions and the status of every endpoint: [api.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md). Implemented: the endpoints behind every screen under "Built so far" below, including sign-in and the current account, invitations, partner applications, listing posting and pickup for stores, browsing and reserving for households, and the staff endpoints for households, walk-ins, notices, decisions, partners, stores, categories and the audit log.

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
| 2026-11-16 | System context: staff upload the notices households show at the counter, and Azure is a staging target. Containers: the worker is built (email, cleanup, stalled-job recovery) and the browser reads photos through short-lived links; staging is a target, not yet active. API, open decisions and "Built so far" brought up to date; linked the new [[Class Diagram]] | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the page still described the state of early October (two modules built, health check only) |
