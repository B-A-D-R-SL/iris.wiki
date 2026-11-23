Every deployment of Iris to a hosted environment, newest first. How deployments are done: [[Deployment Plan]].

Reviewed: November 17, 2026.

**No deployment has happened yet.** Release 1 ran locally (Docker Compose) and in CI only. The `STAGING_DEPLOY_ENABLED` variable is not set, every `deploy-staging` run was skipped, and GitHub records no deployment. Staging is waiting for an Azure subscription that can create its database. The goal is B.A.D.R.'s own subscription, which waits on Microsoft validating B.A.D.R. for its nonprofit grant; if there is still no answer by Iteration 6, the fallback is a larger paid database on the student subscription ([[Deployment Plan]]). The first deployment is planned for Iteration 7, privately, with fictional data (tentative, [[Release 2 – Plan]]).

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

## Releases

Each tagged release and whether it was deployed. The full record is in the release notes.

| Release | Tag and commit | Date | Environment | Outcome |
| --- | --- | --- | --- | --- |
| [Release 1](https://github.com/B-A-D-R-SL/iris/releases/tag/Release1) | `Release1`, [`96ecb2e`](https://github.com/B-A-D-R-SL/iris/commit/96ecb2ea67d5b98e628062fd6df56bd5ac0777b4) | November 17, 2026 | Azure staging | Not deployed: the deployment workflow is not enabled, so its run for this commit was skipped ([run 44182631323](https://github.com/B-A-D-R-SL/iris/actions/runs/44182631323)). The release image was built and booted in CI ([run 44180239445](https://github.com/B-A-D-R-SL/iris/actions/runs/44180239445)), and the stack runs locally with Docker Compose. |
