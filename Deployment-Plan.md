## Release 1: staging

- **Where:** the `iris-staging` environment in Azure Canada East ([[Deployment Infrastructure]]).
- **How:** a change goes from a feature branch to a pull request, passes CI and review, and is merged to `main`; it's deployed after the checks pass and the merge.
- **Data:** generated test data only.
- **Tracked in:** [SET-17 Azure staging environment and deploy workflow](https://github.com/B-A-D-R-SL/iris/issues/408), still open. Nothing has been deployed yet.

## Later releases: production

Production comes in a later release. Real personal data enters Iris only after B.A.D.R. signs the privacy impact assessment ([[Privacy & Data Protection]]). Stages and timing: [[Release Strategy]].

## Still to decide

How the background worker is started, supervised and scaled inside the shared App Service deployment. A running web process doesn't prove the worker is running ([review points](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#review-points)).
