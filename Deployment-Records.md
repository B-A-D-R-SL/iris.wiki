Every deployment of Iris to a hosted environment, newest first. How deployments are done: [[Deployment Plan]].

Reviewed: November 17, 2026.

**No deployment has happened yet.** Release 1 ran locally (Docker Compose) and in CI only. The `STAGING_DEPLOY_ENABLED` variable is not set, every `deploy-staging` run was skipped, and GitHub records no deployment. Staging is waiting for an Azure subscription that can create its database. The goal is B.A.D.R.'s own subscription, which waits on Microsoft validating B.A.D.R. for its nonprofit grant; if there is still no answer by Iteration 6, the fallback is a larger paid database on the student subscription ([[Deployment Plan]]).

## What each record holds

| Field | What to write |
| --- | --- |
| Date | Date and time of the deployment, with the timezone |
| Environment | Staging or production, the subscription and the region |
| Version | The `main` commit and the image digest (`ghcr.io/b-a-d-r-sl/iris@sha256:…`) |
| Previous version | The digest that was running before, needed for a rollback |
| Run | Link to the `Deploy staging` workflow run |
| By | Who enabled or approved the deployment |
| Outcome | Succeeded, failed or rolled back |
| Checks | Results of the live checks in [section 6 of the operations guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging-operations.md#6-live-verification-before-closing-408): `/api/ready/` shows the new commit, the frontend loads, sign-in works, photos stay private, one real email arrives, actual cost after day one |
| Limits | Known limitations and anything not verified |

A merged pull request, a closed issue or a delivery date does not count as a deployment. Only a workflow run that reached Azure and passed its checks does ([[Release Strategy]]).

## Records

| Date | Environment | Version | Run | By | Outcome | Checks |
| --- | --- | --- | --- | --- | --- | --- |
| None yet | | | | | | |
