What happens to the repository, the wiki, the issues, container images, CI logs and any data when the course ends on April 13, 2027. Release 3 includes user acceptance testing with B.A.D.R. followed by handover ([[Release Strategy]]).

This plan was approved by B.A.D.R., recorded by the team on November 17, 2026. Handover is at Release 3 (April 13, 2027); B.A.D.R. names the person who receives admin rights before then.

## Handover to B.A.D.R.

The repository already belongs to the GitHub organization B.A.D.R-SL, not to a student account. Handover means giving B.A.D.R. control of that organization, not moving the code.

| Step | What | When |
| --- | --- | --- |
| 1 | B.A.D.R. names at least two people (or a contractor it trusts) as organization owners | Before Release 3 acceptance testing |
| 2 | They are made owners of B.A.D.R-SL and admins of the repository | At handover |
| 3 | Student admin and write access is removed, unless B.A.D.R. asks a student to stay on | After the final release, April 2027 |
| 4 | Ownership of the Azure subscription(s), Key Vault and email service moves to B.A.D.R.'s own Azure account; secrets are rotated after the move | At handover. Production is planned on an account held by B.A.D.R. ([[Notice Reading – Law 25 Evidence]]). |
| 5 | B.A.D.R. receives the French admin guide and a third-party notices file ([[Copyright & IP]]) | Release 3 |

If B.A.D.R. would rather not run a GitHub organization, the alternative is a transfer of the repository to an account it owns. GitHub keeps issues, pull requests, the wiki and redirects with a transfer. Students may keep personal forks; the code is MIT either way.

## Retention by item

| Item | Kept | Then |
| --- | --- | --- |
| Repository, history, tags and releases | Indefinitely, as B.A.D.R.'s | B.A.D.R. may archive it (read-only) if it stops development. It stays public unless B.A.D.R. decides otherwise. |
| Wiki | With the repository | Archived with it |
| Issues and pull requests | With the repository | They hold no personal data ([[Private Repository Policy]]), so nothing needs deleting |
| Container images (GHCR, `ghcr.io/b-a-d-r-sl/iris`) | Only images still deployed, plus the release tags | Untagged and old images deleted. Staging has never been deployed, so the deploy workflow has never pushed an image. |
| CI logs and artifacts | 90 days (the repository's Actions setting) | Deleted automatically by GitHub |
| Staging data (fictional only) | Until handover | Staging database and storage deleted, or handed over empty |
| Mock notices and seed data | In the repository | Fictional, kept as test data |
| Real personal data (pilot and production, tentatively from Release 3) | B.A.D.R.'s retention periods (below) | Deleted or anonymized |

## Personal data under Law 25

Real data enters Iris only for the pilot with real households (tentatively Release 3), after B.A.D.R. signs the privacy impact assessment. From then on:

- B.A.D.R. is responsible for it, and its retention periods apply: for example notice files 30 days after the decision, audit events 2 years, unrenewed household files anonymized 12 months after expiry. The full table is on [[Privacy & Data Protection]]; [US-74 (#567)](https://github.com/B-A-D-R-SL/iris/issues/567) applies them automatically (planned, Release 3, tentative).
- Law 25 requires personal information to be destroyed or anonymized once its purpose is achieved. Ending the course is not a reason to keep it: if B.A.D.R. stops using Iris, the production database, file storage and backups are deleted or anonymized according to its retention schedule.
- At handover, every team member deletes any real data they may hold outside Iris (exports, downloads, screenshots) and confirms it in writing to B.A.D.R., as the confidentiality agreement will require ([[NDA]]).
- Database backups follow the same periods; Azure point-in-time backups expire on their own (seven days on staging today, [azure-staging-operations.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging-operations.md)).

## Needs a decision

| Question | Who decides |
| --- | --- |
| Organization handover or repository transfer | B.A.D.R. |
| Whether the repository stays public after the course | B.A.D.R. |
| Who maintains Iris and reviews outside contributions after April 2027 ([[External Developer Policy]]) | B.A.D.R. |
| Any course requirement to keep a copy for grading | The instructor |
