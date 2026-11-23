Where Iris runs and the tooling around it. Frameworks and libraries are on [[External Libraries]]; quality tools on [[Continuous Integration]] and [[Code Quality]].

## Environments

| Environment | Where | Status |
| --- | --- | --- |
| Local | Docker Compose on each laptop: backend, frontend, PostgreSQL 17, Azurite (file storage emulator) and Mailpit (email catcher) | In use ([README](https://github.com/B-A-D-R-SL/iris#getting-started-windowsmacoslinux)) |
| CI | GitHub Actions runners | In use: tests, lint, type checks, audits and a boot test of the release image on every pull request and push to `main` ([[Continuous Integration]]) |
| Staging | Goal: B.A.D.R.'s subscription in Canada East, once its Microsoft grant comes through. Azure for Students is blocked; if there is still no answer by Iteration 6, the fallback is a larger paid database on it; region pending (the student subscription allows only West US 2 and West US, and neither could create the database on November 14, 2026) | Code merged and [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) closed; **not deployed** for Release 1. Deployment stays disabled until the database can be created ([[Deployment Plan]]). Release 2 target: private, fictional data, first deployment in Iteration 7 (tentative) |
| Production | Azure, Canada East, on B.A.D.R.'s subscription | Release 3 target, tentative (SET-24, [#415](https://github.com/B-A-D-R-SL/iris/issues/415)) |

Hosting details: [[Deployment Infrastructure]]. Costs: [[Cloud Cost Estimation]].

## Outside services

Reached only through adapters ([[Component Diagram]]):

| Need | Staging (designed) | Locally and in tests |
| --- | --- | --- |
| File storage | Private Azure Blob Storage | Azurite, test fake |
| Email | Azure Communication Services, data stored in Canada | Mailpit, test fake |
| Secrets | Azure Key Vault (exists, West US 2) | Git-ignored `backend/.env` |
| Release image | GitHub Container Registry, `ghcr.io/b-a-d-r-sl/iris` | Built locally with Docker |
| Deploy sign-in | GitHub OIDC to an Azure identity scoped to the web app | Not used |

## Logging

Source: [observability guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/observability.md).

- Backend logs are JSON lines with a fixed set of fields: time, level, logger, event, request ID, method, route pattern, status code and duration.
- Every HTTP response carries a server-generated `X-Request-ID`, which also appears in the matching log event.
- Status codes set the level: 2xx and 3xx are `INFO`, 4xx `WARNING`, 5xx `ERROR`.
- Message text, exception details, bodies, query strings, raw URLs, headers and personal information are never logged.
- The frontend has one logger with fixed event names and no user-supplied values.

The code:

- [`backend/iris/observability.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/observability.py) writes the JSON log line and the request id.
- The `LOGGING` setting is in [`backend/iris/settings/base.py`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/base.py).
- [`frontend/src/shared/logger.ts`](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/src/shared/logger.ts) is the only frontend logger.

## API contract

drf-spectacular publishes the OpenAPI schema at `/api/schema/` (docs at `/api/docs/`). `pnpm gen:api` turns it into TypeScript types, and CI fails if the committed types are out of date ([generation guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/api-generation.md)).

## Project tools

| Tool | Used for |
| --- | --- |
| GitHub | Code, pull requests, issues, the [Project Iris board](https://github.com/orgs/B-A-D-R-SL/projects/1) and this wiki |
| GitHub Actions | CI and the commit policy check |
| CodeRabbit | Automated pull request reviews |
| SonarQube Cloud | Code quality and the quality gate |
| Figma | [Wireframes](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes) |
