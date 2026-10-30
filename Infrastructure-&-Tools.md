Where Iris runs and the tooling around it. Frameworks and libraries are on [[External Libraries]]; quality tools on [[Continuous Integration]] and [[Code Quality]].

## Environments

| Environment | Where | Status |
| --- | --- | --- |
| Local | Docker Compose on each laptop: backend, frontend, PostgreSQL 17, Azurite (file storage emulator) and Mailpit (email catcher) | In use ([README](https://github.com/B-A-D-R-SL/iris#getting-started-windowsmacoslinux)) |
| Staging | Azure, Canada East | Release 1; not set up yet ([SET-17](https://github.com/B-A-D-R-SL/iris/issues/408)) |
| Production | Azure, Canada East | A later release |

Hosting details: [[Deployment Infrastructure]].

## Outside services

Reached only through adapters ([[Component Diagram]]):

| Need | Staging | Locally and in tests |
| --- | --- | --- |
| File storage | Private Azure Blob Storage | Azurite, test fake |
| Email | Azure Communication Services | Mailpit, test fake |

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
