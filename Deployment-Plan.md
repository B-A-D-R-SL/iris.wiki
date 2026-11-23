Reviewed: November 23, 2026.

## Release 1: staging

Release 1 targets a fictional-data Azure staging environment. The deployment implementation was merged in [PR #700](https://github.com/B-A-D-R-SL/iris/pull/700), and [SET-17 #408](https://github.com/B-A-D-R-SL/iris/issues/408) is closed.

**Staging was not deployed for Release 1.** The `STAGING_DEPLOY_ENABLED` variable is not set, every `deploy-staging` run so far was skipped, and GitHub records no deployment. Release 1 runs locally (Docker Compose) and in CI, where the release image is booted, migrated and smoke-tested on every pull request. The [owner activation update](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431) explains why: the student subscription's region policies and PostgreSQL capacity left no region where the database could be created. On November 17, 2026, staging is still waiting for a subscription that can create its database (see Hosting below).

### Deployment architecture

The staging target uses one Linux Azure App Service instance running a single release container:

- Django/Gunicorn serves the API and built React application.
- A Procrastinate worker runs alongside the web process.
- PostgreSQL 17 stores application data and background jobs.
- Private Azure Blob Storage holds notice files and listing photos through separate storage adapters.
- Azure Communication Services sends email, with email data kept in Canada.
- Azure Key Vault supplies runtime secrets.

The release image comes from the root `Dockerfile`. Local Docker Compose remains a separate development setup.

### Hosting: status on November 17, 2026

**The end goal is to run staging on the sponsor's account:** B.A.D.R.'s own Azure subscription, in Canada East, the production region, funded by B.A.D.R.'s Microsoft nonprofit grant (USD 2,000 a year of Azure credit).

**The grant itself is not in question.** B.A.D.R. qualifies for it. What holds it up is a validation issue on Microsoft's side, outside B.A.D.R.'s control. Microsoft refused B.A.D.R.'s nonprofit validation four times without giving a reason. On November 14, 2026, B.A.D.R., with the help of @ammarranko, opened a second case with Microsoft nonprofit support (enrollment) to resolve it. Microsoft rated the case severity C, its lowest level, and has not replied yet. The case has been escalated.

| Route | Status on November 17, 2026 |
| --- | --- |
| **B.A.D.R.'s subscription with the nonprofit grant** (the goal) | Waiting for Microsoft to resolve the validation case. |
| **Azure for Students**, owned by @ammarranko, on its free 100 USD credit | Still blocked. The student offer and Concordia's policy together allow only West US 2 and West US, and PostgreSQL B1ms could not be created in either on November 14, 2026, nor since. |
| **Worst case: a larger database on Azure for Students** (the fallback) | Not needed unless there is still no answer by Iteration 6. The student plan was designed to make the 100 USD credit last six months by paying only for the minimum services staging needs, with the database on the free B1ms size. That size is not available, but a larger paid size (for example B2s) should be. It costs more, so the 100 USD credit would last much less than six months. The larger size has not been tried yet. |

What happens next:

- **When the grant comes through:** staging is created on B.A.D.R.'s subscription in Canada East. Production (SET-24) later uses the same subscription.
- **Worst case, if the grant is delayed much longer:** the team discusses the larger paid database on the student subscription. If it agrees, staging runs there in the meantime, with fictional data only, and moves to B.A.D.R.'s subscription once the grant comes through. The deployment workflow has no region in it, so the move changes only the Azure setup and the documentation.
- Either way, the database, storage and App Service go together in one region.
- **There is no rush.** The code and scripts for the staging deployment are already ready. Deploying is a matter of purchasing and setting up the subscription, with no code changes, or only a few small ones. Staging also holds fictional data only, so the team is choosing the most efficient route to the goal rather than the fastest. @ammarranko and @DaniK1001 follow up on the Microsoft case during Iteration 5 ([[Iteration 5 – Plan]]). If there is still no answer at the start of Iteration 6 (December 2, 2026), the team discusses the worst-case fallback and records its decision on this page.

Costs per service: [[Cloud Cost Estimation]]. Who pays: [[Budget]].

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

## Release 2: private staging (tentative)

Release 2 tentatively ends with Iris deployed on Azure staging, privately: fictional data only, accounts only for the team and B.A.D.R. staff, and access limited to them. The team confirms this with B.A.D.R. at the Iteration 5 stakeholder review, by December 1, 2026 ([[Release 2 – Plan]]).

- December 2, 2026: choose the subscription (see Hosting above) and record the decision and its cost here.
- Iteration 7 (target January 9, 2027): first deployment. Provision, limit access (App Service access restrictions or a sign-in in front of the site, decided then and recorded here), enable the workflow, run the live checks and add the first row to [[Deployment Records]].
- Iteration 8: deploy the `Release2` commit, then run the load test and the [[Pilot Usability Testing]] sessions on it, and record the deployment in the GitHub Release and on [[Deployment Records]].

## Release 3: production (tentative)

Production belongs to SET-24, tentatively in Release 3 with the pilot with real households, and retains the Canada East target.

Real personal data enters Iris only after B.A.D.R. signs the privacy impact assessment. Staging provisioning does not establish production readiness.

## Remaining activation work

- Get a subscription that can create the database (see Hosting above), then confirm its region, capacity and cost.
- Provision and configure the database, storage and App Service.
- Configure identities, Key Vault access and both private-file storage paths.
- Enable deployment and perform live startup, shutdown, HTTPS, storage and email checks.
- Record the deployed commit, actual deployment date and outcome on [[Deployment Records]] and in the matching GitHub release.

Follow the [staging operations guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging-operations.md) for activation and rollback.
