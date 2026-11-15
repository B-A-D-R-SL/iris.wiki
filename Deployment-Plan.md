Reviewed: 15 November 2026.

## Release 1: staging

Release 1 targets a fictional-data Azure staging environment. The deployment implementation was merged in [PR #700](https://github.com/B-A-D-R-SL/iris/pull/700), and [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed.

Repository completion does not confirm a live deployment. The latest [owner activation update](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431) reports unresolved subscription, region and PostgreSQL capacity constraints. Azure activation and live verification remain pending confirmation.

### Deployment architecture

The staging target uses one Linux Azure App Service instance running a single release container:

- Django/Gunicorn serves the API and built React application.
- A Procrastinate worker runs alongside the web process.
- PostgreSQL 17 stores application data and background jobs.
- Private Azure Blob Storage holds notice files and listing photos through separate storage adapters.
- Azure Communication Services sends email, with email data kept in Canada.
- Azure Key Vault supplies runtime secrets.

The release image comes from the root `Dockerfile`. Local Docker Compose remains a separate development setup.

### Hosting location

The staging hosting region and subscription are pending a team decision. Canada East remains the eventual production target; it is not a confirmed staging location.

The existing resource group and Key Vault are in West US 2. Database, storage and App Service provisioning should wait for the hosting decision and remain together in the selected region.

See the [temporary staging ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/adr-set17-student-staging.md).

### Deployment flow

1. A feature branch goes through a pull request, CI and review before merging into `main`.
2. Deployment remains disabled unless explicitly enabled and configured. Activation requires `STAGING_DEPLOY_ENABLED=true` and cost confirmation.
3. The deployment gate verifies the current `main` revision and successful push CI.
4. GitHub Actions builds the release image, publishes it to GHCR and deploys its immutable digest through Azure OIDC.
5. Container startup runs migrations and optional fictional-data seeding under a PostgreSQL advisory lock. Failed setup prevents the application from starting.
6. Post-deployment smoke checks verify the expected revision, readiness and frontend assets.

A manual publish-only run builds and publishes the image without contacting Azure.

Implementation: [deployment workflow](https://github.com/B-A-D-R-SL/iris/blob/main/.github/workflows/deploy-staging.yml).

### Worker supervision and readiness

Worker startup and supervision are implemented in [release.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/release.py).

The supervisor starts Gunicorn and Procrastinate together. If either process exits unexpectedly, it stops both and fails the container. Shutdown signals reach both process groups.

- `/api/health/` reports process health without checking the database.
- The staging-only `/api/ready/` checks database connectivity, worker process existence and the release revision.
- Readiness does not prove that jobs are progressing or that email reached its recipient.

The current plan uses one App Service instance. Independent worker scaling is outside this staging topology.

### Data

Staging uses generated fictional data only. Notices and photos remain private.

## Later releases: production

Production belongs to SET-24 and retains the Canada East target.

Real personal data enters Iris only after B.A.D.R. signs the privacy impact assessment. Staging provisioning does not establish production readiness.

## Remaining activation work

- Confirm the hosting subscription, region, capacity and cost.
- Provision and configure the database, storage and App Service.
- Configure identities, Key Vault access and both private-file storage paths.
- Enable deployment and perform live startup, shutdown, HTTPS, storage and email checks.
- Record the deployed commit, actual deployment date and outcome in the `Release1` GitHub release.

Follow the [staging operations guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging-operations.md) for activation and rollback.
