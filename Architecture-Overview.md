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

Households provide their notices of assessment as income evidence; the notice and threshold arrows are supplied documents and reference data, not live connections to government systems.

```mermaid
flowchart LR
    HH["Households"]
    ST["Partner-store staff and managers<br/>including the B.A.D.R. store"]
    IW["B.A.D.R. intake workers and admins"]
    B["Businesses applying to become partners"]
    I["Iris — Release 1"]
    RQ["Revenu Québec notice of assessment<br/>provided by the household"]
    SC["Statistics Canada<br/>income-threshold reference table"]
    AZ["Azure Canada East<br/>hosting, private files and email"]

    HH -->|"Sign in, browse and reserve"| I
    ST -->|"Post goods and confirm pickup"| I
    IW -->|"Register households, review evidence,<br/>search and audit"| I
    B -->|"Submit partner application"| I
    RQ -. "Uploaded document used as income evidence" .-> I
    SC -. "Reference thresholds" .-> I
    I -->|"Uses platform services"| AZ
```

## Containers

The API and the background worker run from the same release image. Hosting isn't set up yet; see [[Deployment Infrastructure]].

```mermaid
flowchart TB
    subgraph Browser["Phone or computer browser"]
        React["React 19 + TypeScript<br/>public, household, store and staff areas"]
    end

    subgraph Azure["Azure Canada East — Release 1 staging"]
        subgraph Iris["Iris deployment — common release image"]
            API["Django 6.1 + Django REST Framework<br/>serves the built React application"]
            Worker["Procrastinate worker<br/>email and scheduled lifecycle jobs"]
        end

        DB[("PostgreSQL 17<br/>application data and job queue")]
        Blob[("Private Blob Storage<br/>notices and listing photos")]
        Mail["Communication Services<br/>email"]
        Vault["Key Vault<br/>runtime secrets"]
    end

    React -->|"HTTPS /api"| API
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

React talks to Django through REST and JSON under `/api/`. drf-spectacular generates the OpenAPI schema at `/api/schema/` (browsable docs at `/api/docs/`), and the frontend's TypeScript types are generated from it; CI fails when they're out of date. Conventions and the status of every endpoint: [api.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/api.md). Implemented so far: the health check, the schema and the docs.

## Key flows

Sequence and state diagrams in the architecture document:

- [Walk-in registration](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#6-sequence--walk-in-registration)
- [Partner onboarding](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#7-sequence--partner-onboarding)
- [Reserve and pickup](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#8-sequence--reserve-and-pickup)
- [Household file states](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#9-state--household-file) and [reservation states](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#10-state--reservation)

## Open decisions

Eight points still need team agreement, including how pickup codes are looked up, when reserved stock is released after a no-show, and how the background worker is deployed. See [Review points](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#review-points).

## Built so far

- **Backend:** the `rules` and `stores` modules (with the `RuleSetVersion` and `Store` models), the category and low-income threshold data, and the email adapter.
- **Frontend:** the app shell, the home page, French and English translations, the logger and the generated API types.

## More

- [[Component Diagram]]: modules, layers and dependencies
- [[Domain Model]] and [[ER Diagram]]
- [[Design Patterns]]
- [[Infrastructure & Tools]] and [[External Libraries]]
- [[Naming Conventions]]
- [[Notice Reading]]: which service reads notices of assessment (SET-19, proposed in ADR 0005)
