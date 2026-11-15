Iris reaches B.A.D.R. in stages, one per release. Release 2 and Release 3 dates and scope remain tentative.

Reviewed: 15 November 2026.

The dates below are delivery targets, not confirmed deployment dates.

| Stage | Release / target date | Where | Who uses it | Data |
| --- | --- | --- | --- | --- |
| Development | Continuous | Developer laptops using Docker Compose, plus CI | The development team | Generated fictional data |
| Staging | [Release 1](Release-1-Overview), November 17, 2026 | Azure staging target; hosting region, subscription and activation pending confirmation | Release 1 testers and users once staging is activated | Generated fictional data only |
| Production and pilot | [Release 2](Release-2-Overview), February 5, 2027 — tentative | Azure production; Canada East remains the target | B.A.D.R. and pilot households, once the privacy impact assessment is signed | Real data only after privacy approval |
| Acceptance and handover | [Release 3](Release-3-Overview), April 13, 2027 — tentative | Acceptance environment to be confirmed | B.A.D.R.: user acceptance testing, followed by handover and a French admin guide | Acceptance dataset to be agreed under the same privacy requirements |

## Release 1: implementation and staging

Release 1 focuses on:

- Partner applications, approval, invitations and store administration.
- Staff-led walk-in registration, staff-entered income evidence and eligibility decisions.
- Category administration, safe listing publication, browsing, reservations and pickup-code confirmation.
- Staff household search, audit records and shared email delivery.

Households present their notices to staff; authorized staff upload the files and enter the values. Online household uploads, AI notice reading and automatic approval are future work.

Browsing and reserving require an already linked, approved and unexpired household account. Linking newly invited walk-in accounts to their household files remains Release 2 work.

Priority tiers, strikes, the full review queue, privacy-rights workflows and reporting are outside the active Release 1 workflows.

### Deployment status

The release image and deployment workflow are implemented and merged. Live Azure activation and verification remain pending in the reviewed [SET-17 activation status](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431).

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

Release 2 tentatively introduces online registration, AI reading and automatic approval, priority tiers and strikes, the review queue, privacy rights and production pilot use.

Release 3 tentatively adds reporting and, if time allows, needs matching, the resource assistant and furniture functionality. It also includes accessibility and security review, user acceptance testing, the French admin guide and handover.

No real personal data enters Iris before B.A.D.R. signs the privacy impact assessment.

Source: [project overview](https://github.com/B-A-D-R-SL/iris/blob/docs/SET-21-release-1-documentation-update/docs/01-project/overview.md#releases).

How each deployment happens: [[Deployment Plan]].