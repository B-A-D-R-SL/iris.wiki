Iris reaches B.A.D.R. in stages, one per release. Release 2 and Release 3 dates and scope remain tentative.

Reviewed: November 23, 2026.

**Release 2 target (tentative, to confirm with B.A.D.R.):** a private Azure deployment with fictional data, used by the team and B.A.D.R. staff, not a public release. The production pilot with real households, planned for Release 2 until November 23, 2026, tentatively moves to Release 3. The team confirms this with B.A.D.R. at the Iteration 5 stakeholder review, by December 1, 2026 ([[Release 2 – Plan]]).

**Where Release 1 got to:** local development and CI only. The staging environment was designed and its deployment workflow merged, but staging was **not deployed** because the database could not be created on the student subscription ([[Deployment Plan]]). No stakeholder, alpha or beta deployment has happened yet.

The dates below are delivery targets, not confirmed deployment dates.

## Stages in the course's terms

| Rubric stage | Iris stage | Where | Who | Reached? |
| --- | --- | --- | --- | --- |
| Test | Development and CI | Laptops with Docker Compose; GitHub Actions boots, migrates and smoke-tests the release image on every pull request | The team | Yes, since Iteration 1 |
| Stakeholder demo | Staging | Azure staging, fictional data | The team showing B.A.D.R. | Not on staging. The team showed B.A.D.R. the application as it stood on November 2 and November 11, 2026 ([[Iteration 3 – Stakeholder Review]], [[Meeting Minutes]]), not a hosted build. Planned on staging from Iteration 7, January 2027 (tentative). |
| Alpha | Staging used by B.A.D.R. staff | Azure staging, fictional data | B.A.D.R. intake workers and partner-store staff trying the workflows | Not yet; Release 2 target (February 5, 2027), tentative |
| Beta | Production pilot | Azure production, Canada East | B.A.D.R. and a small group of pilot households, after the privacy impact assessment is signed | Not yet; tentatively Release 3 (April 13, 2027), moved from Release 2 |
| Production | Acceptance and handover | Azure production, Canada East | B.A.D.R. on its own | Not yet; Release 3 target (April 13, 2027) |

| Stage | Release / target date | Where | Who uses it | Data |
| --- | --- | --- | --- | --- |
| Development | Continuous | Developer laptops using Docker Compose, plus CI | The development team | Generated fictional data |
| Staging | [Release 2](Release-2-Overview), February 5, 2027 — tentative (the Release 1 target; not deployed then) | Azure staging, private: B.A.D.R.'s subscription in Canada East once Microsoft validates its nonprofit grant, otherwise the student-subscription fallback ([[Deployment Plan]]) | The team and B.A.D.R. staff; not public | Generated fictional data only |
| Production and pilot | [Release 3](Release-3-Overview), April 13, 2027 — tentative (moved from Release 2) | Azure production; Canada East remains the target | B.A.D.R. and pilot households, once the privacy impact assessment is signed | Real data only after privacy approval |
| Acceptance and handover | [Release 3](Release-3-Overview), April 13, 2027 — tentative | B.A.D.R.'s Azure subscription (staging or production) | B.A.D.R.: user acceptance testing, followed by handover and a French admin guide | Fictional data in staging; real data only in production, after privacy approval |

## Release 1: implementation and staging

Release 1 focuses on:

- Partner applications, approval, invitations and store administration.
- Staff-led walk-in registration, staff-entered income evidence and eligibility decisions.
- Category administration, safe listing publication, browsing, reservations and pickup-code confirmation.
- Staff household search, audit records and shared email delivery.

Households present their notices to staff; authorized staff upload the files and enter the values. Online household uploads, AI notice reading and automatic approval are future work.

Browsing and reserving require an already linked, approved and unexpired household account. Walk-in approval emails the household a set-password invitation, but nothing outside the tests links that account to the household yet, and the seed data creates no household accounts, so in a running instance no household can browse or reserve. Linking is US-93 ([#704](https://github.com/B-A-D-R-SL/iris/issues/704)), Release 2. There is no "my reservations" view and no cancel yet.

Priority tiers, strikes, the full review queue, privacy-rights workflows and reporting are outside the active Release 1 workflows.

### Deployment status

The release image and deployment workflow are implemented and merged. Staging was not deployed: no deployment run has executed and GitHub records no deployment. The reason is in the [SET-17 activation status](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431).

Staging uses one release container containing Django/Gunicorn, the built React application and a supervised Procrastinate worker. Deployment is disabled by default and requires explicit activation, successful CI for current `main`, and the configured Azure environment.

The staging hosting region is pending. Canada East is the eventual production target and must not be presented as the confirmed staging location.

See [[Deployment Infrastructure]] and [[Deployment Plan]] for the architecture, activation steps and remaining operational checks.

## Documentation and release records

The SET-21 documentation review updates the existing architecture, workflow diagrams, database schema, ERD, domain model and API documents against the reviewed Release 1 implementation.

The review distinguishes:

- Implemented workflows and their permissions, validation and transaction boundaries.
- Existing database models and relationships.
- Active APIs versus future/non-Release-1 endpoints.
- Implemented deployment packaging versus confirmed live deployment.

Before publishing the final release, reconcile these documents with the selected release commit, including changes merged after the review.

The GitHub Release named `Release1` must identify:

- The release tag and exact commit.
- The deployment environment: staging.
- The actual deployment date and timezone.
- The deployment outcome and verification results.
- Known limitations and deferred functionality.

A delivery target, merged pull request or closed setup issue does not by itself confirm a successful deployment.

## Later releases

Release 2 tentatively introduces online registration, AI reading and automatic approval, priority tiers and strikes, the review queue and the first privacy-rights requests, deployed privately on Azure staging with fictional data ([[Release 2 – Plan]]).

Release 3 tentatively adds production and the pilot with real households, once B.A.D.R. signs the privacy impact assessment, then reporting and, if time allows, needs matching, the resource assistant and furniture functionality. It also includes accessibility and security review, user acceptance testing, the French admin guide and handover.

No real personal data enters Iris before B.A.D.R. signs the privacy impact assessment.

Source: [project overview](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/overview.md#releases).

How each deployment happens: [[Deployment Plan]].