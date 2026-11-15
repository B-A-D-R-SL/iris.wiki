Where Iris is intended to run for Release 1.

**Staging is the Release 1 deployment target, not a confirmed live deployment.** As of the 15 November 2026 architecture review, packaging and deployment workflow code are merged; Azure hosting activation and live verification remain pending.

Source: [Release 1 deployment architecture](https://github.com/B-A-D-R-SL/iris/blob/docs/SET-21-release-1-documentation-update/docs/04-architecture/architecture.md#5-release-1-deployment).

```mermaid
flowchart LR
    Dev["Developer laptop<br/>Compose: backend, frontend, worker,<br/>PostgreSQL, Azurite and Mailpit"]
    Git["GitHub<br/>feature branch and pull request"]
    CI["CI checks<br/>review and merge to main"]

    subgraph Stage["iris-staging target — activation pending; fictional data only"]
        App["Azure App Service<br/>Iris release image: web application and worker"]
        DB[("PostgreSQL Flexible Server")]
        Blob[("Private Blob Storage")]
        Mail["Communication Services email<br/>data in Canada"]
        Vault["Existing Key Vault<br/>West US 2"]
        Logs["Structured container logs<br/>no paid telemetry workspace for SET-17"]
    end

    Users["Release 1 testers and users"]

    Dev --> Git
    Git --> CI
    CI -->|"Opt-in deployment after current-main push CI; image digest"| App
    Users -->|"HTTPS"| App
    App --> DB
    App --> Blob
    App --> Mail
    App --> Vault
    App --> Logs
```

| Component | Responsibility |
| --- | --- |
| App Service | One release container running Django/Gunicorn, the built React application and a supervised Procrastinate worker. |
| PostgreSQL Flexible Server | PostgreSQL 17 application data and background job queue. |
| Private Blob Storage | Staff-uploaded notices and listing photos through separate storage adapters. |
| Communication Services | Email delivery; email data remains in Canada. |
| Key Vault | Runtime secrets; the existing vault is in West US 2. |
| Structured container logs | Operational logging. No paid telemetry workspace is included in SET-17. |

## Hosting region and activation

The hosting region and subscription decision remain pending because of student-subscription region policies and PostgreSQL capacity restrictions.

The resource group, Key Vault and ACS email resources have been provisioned. Database, storage, App Service, OIDC configuration and live verification remain owner activation steps.

Keep the database, storage and App Service together in the selected region. The existing resource group and Key Vault remain in West US 2. Canada East remains the eventual production target under SET-24.

See the [owner’s activation update](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431) and [temporary staging ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md).

## Runtime and deployment

Local Compose runs six services: PostgreSQL, Azurite, Mailpit, Django development server, Vite and a separate Procrastinate worker.

Staging uses the root release `Dockerfile`. Built React, Django/Gunicorn and Procrastinate run together in one container. The supervisor stops both web and worker processes if either exits and forwards shutdown signals to both process groups.

Deployment is disabled by default. Once activated, the workflow requires successful push CI for current `main` and deploys an image pinned by digest. Startup serializes migrations and optional fictional-data seeding.

The staging readiness endpoint checks database connectivity, worker process existence and release revision. It does not verify queue progress or email delivery.

Notice storage requires explicit configuration in addition to listing-photo storage. Live storage and email checks remain pending.

Staging uses generated fictional data only. Costs are discussed in [[Cloud Cost Estimation]]; deployment timing and activation are described in [[Deployment Plan]].