Where Iris is intended to run for Release 1.

**Staging is the Release 1 deployment target, and it was not deployed.** Packaging and the deployment workflow are merged and [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed, but the database could not be created on the student subscription, so deployment stays disabled. On November 17, 2026 Release 1 runs locally and in CI only.

Source: [Release 1 deployment architecture](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#5-release-1-deployment).

```mermaid
flowchart LR
    Dev["Developer laptop<br/>Compose: backend, frontend, worker,<br/>PostgreSQL, Azurite and Mailpit"]
    Git["GitHub<br/>feature branch and pull request"]
    CI["GitHub Actions<br/>CI checks, review and merge to main"]
    GHCR[("GitHub Container Registry<br/>public release image, by digest")]
    OIDC["GitHub OIDC token<br/>no stored Azure password"]

    subgraph Stage["iris-staging target — activation pending; fictional data only"]
        App["Azure App Service<br/>Iris release image: web application and worker"]
        DB[("PostgreSQL Flexible Server")]
        Blob[("Private Blob Storage")]
        Mail["Communication Services email<br/>data in Canada"]
        Vault["Existing Key Vault<br/>West US 2"]
        Logs["Structured container logs<br/>no paid telemetry workspace for SET-17"]
        DeployId["Deploy identity<br/>Website Contributor on the web app only"]
    end

    Users["Release 1 testers and users"]

    Dev --> Git
    Git --> CI
    CI -->|"Build and push release image"| GHCR
    CI -->|"Requests token"| OIDC
    OIDC -->|"Signs in as"| DeployId
    DeployId -->|"Opt-in: set image digest and restart, after current-main push CI"| App
    App -->|"Pulls image"| GHCR
    Users -->|"HTTPS"| App
    App --> DB
    App --> Blob
    App --> Mail
    App --> Vault
    App --> Logs
```

| Component | Responsibility |
| --- | --- |
| GitHub Container Registry | Holds the public release image `ghcr.io/b-a-d-r-sl/iris`; the app runs it by immutable digest. No Azure Container Registry. |
| GitHub OIDC and deploy identity | The deploy job signs in to Azure with a short-lived GitHub OIDC token, scoped to the staging environment. The identity can only change the one web app (Website Contributor). The app itself reads secrets with its own managed identity. |
| App Service | One release container running Django/Gunicorn, the built React application and a supervised Procrastinate worker. |
| PostgreSQL Flexible Server | PostgreSQL 17 application data and background job queue. |
| Private Blob Storage | Staff-uploaded notices and listing photos through separate storage adapters. |
| Communication Services | Email delivery; email data remains in Canada. |
| Key Vault | Runtime secrets; the existing vault is in West US 2. |
| Structured container logs | Operational logging. No paid telemetry workspace is included in SET-17. |

## Hosting region and activation

The hosting subscription and region are pending. The end goal is staging on B.A.D.R.'s own subscription in Canada East, which waits on Microsoft resolving a validation case for B.A.D.R.'s nonprofit grant. Azure for Students still cannot create the database in either region its policies allow. If the grant is delayed much longer, the worst-case fallback, to be discussed, is a larger paid database on the student subscription ([[Deployment Plan]]).

On the student subscription, Azure for Students (100 USD credit), the resource group, Key Vault and ACS email resources have been provisioned. Database, storage, App Service, OIDC configuration and live verification remain owner activation steps.

Keep the database, storage and App Service together in the selected region. The existing resource group and Key Vault remain in West US 2. Canada East remains the eventual production target under SET-24.

See the [owner’s activation update](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431) and [temporary staging ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md).

## Runtime and deployment

Local Compose runs six services: PostgreSQL, Azurite, Mailpit, Django development server, Vite and a separate Procrastinate worker.

Staging uses the root release `Dockerfile`. Built React, Django/Gunicorn and Procrastinate run together in one container. The supervisor stops both web and worker processes if either exits and forwards shutdown signals to both process groups.

Deployment is disabled by default. Once activated, the workflow requires successful push CI for current `main` and deploys an image pinned by digest. Startup serializes migrations and optional fictional-data seeding.

The staging readiness endpoint checks database connectivity, worker process existence and release revision. It does not verify queue progress or email delivery.

Notice storage requires explicit configuration in addition to listing-photo storage. Live storage and email checks remain pending.

Staging uses generated fictional data only. Costs are discussed in [[Cloud Cost Estimation]]; deployment timing and activation are described in [[Deployment Plan]].