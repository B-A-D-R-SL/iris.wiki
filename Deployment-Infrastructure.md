Where Iris will run for Release 1. This is the intended deployment; nothing is hosted yet ([SET-17](https://github.com/B-A-D-R-SL/iris/issues/408)). Source: [architecture.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#5-release-1-deployment).

```mermaid
flowchart LR
    Dev["Developer laptop<br/>Docker Compose: backend, frontend,<br/>PostgreSQL, Azurite and Mailpit"]
    Git["GitHub<br/>feature branch and pull request"]
    CI["CI checks<br/>review and merge to main"]

    subgraph Stage["iris-staging — Azure Canada East"]
        App["Azure App Service<br/>Iris release image: web application and worker"]
        DB[("PostgreSQL Flexible Server")]
        Blob[("Private Blob Storage")]
        Mail["Communication Services email"]
        Vault["Key Vault"]
        Telemetry["Application Insights<br/>operational telemetry"]
    end

    Users["Release 1 testers and users"]

    Dev --> Git
    Git --> CI
    CI -->|"Deploy after successful checks and merge"| App
    Users -->|"HTTPS"| App
    App --> DB
    App --> Blob
    App --> Mail
    App --> Vault
    App --> Telemetry
```

| Component | Runs |
| --- | --- |
| App Service | One release image: the Django web application (which also serves the built React app) and the background worker |
| PostgreSQL Flexible Server | Application data and the background job queue |
| Private Blob Storage | Notices of assessment and listing photos |
| Communication Services | Email |
| Key Vault | Runtime secrets |
| Application Insights | Operational telemetry |

Everything is in Azure Canada East, so data stays in Canada. Costs are on [[Cloud Cost Estimation]]; how and when we deploy is on [[Deployment Plan]].
