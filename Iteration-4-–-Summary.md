**Release 1** · November 4 to 17, 2026 · Whole team

**Goal:** finish the Release 1 flows on top of Iteration 3: invitations, partner review and store administration, walk-in notices and approval, duplicate checks, suspension, browsing, reserving, pickup confirmation, email and household search. Fix what the code-quality audit of November 3 found (the FIX tasks), and prepare the Azure staging deployment ([Iteration 4 milestone](https://github.com/B-A-D-R-SL/iris/milestone/34)).

## Delivered

Points come from each issue. Owners are the issue's assignees. Sub-tasks (`T-xx`) are counted in their story, as on [[Iteration 3 – Summary]].

### User stories

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [US-04 Accept an invitation and set a password](https://github.com/B-A-D-R-SL/iris/issues/428) | 3 | @leonlolleonlol | [#657](https://github.com/B-A-D-R-SL/iris/pull/657) |
| [US-13 Admin reviews partner applications](https://github.com/B-A-D-R-SL/iris/issues/447) | 5 | @ammarranko, @Reuven01 | [#665](https://github.com/B-A-D-R-SL/iris/pull/665), [#674](https://github.com/B-A-D-R-SL/iris/pull/674) |
| [US-14 Admin edits or deactivates a store](https://github.com/B-A-D-R-SL/iris/issues/452) | 2 | @RyanCheung03 | [#710](https://github.com/B-A-D-R-SL/iris/pull/710) |
| [US-18 Walk-in registration: notices and approval](https://github.com/B-A-D-R-SL/iris/issues/466) | 5 | @ammarranko, @VladShteren, @MassPaol | [#661](https://github.com/B-A-D-R-SL/iris/pull/661), [#675](https://github.com/B-A-D-R-SL/iris/pull/675), [#698](https://github.com/B-A-D-R-SL/iris/pull/698) |
| [US-25 Catch duplicate households](https://github.com/B-A-D-R-SL/iris/issues/477) | 3 | @VladShteren | [#660](https://github.com/B-A-D-R-SL/iris/pull/660) |
| [US-32 Suspend or reactivate a file](https://github.com/B-A-D-R-SL/iris/issues/487) | 2 | @VladShteren | [#669](https://github.com/B-A-D-R-SL/iris/pull/669) |
| [US-36 Browse listings](https://github.com/B-A-D-R-SL/iris/issues/504) | 5 | @Anthony4044 | [#659](https://github.com/B-A-D-R-SL/iris/pull/659), [#685](https://github.com/B-A-D-R-SL/iris/pull/685) |
| [US-41 Reserve a unit](https://github.com/B-A-D-R-SL/iris/issues/513) | 5 | @RyanCheung03 | [#691](https://github.com/B-A-D-R-SL/iris/pull/691) |
| [US-44 Confirm pickup by scan or code](https://github.com/B-A-D-R-SL/iris/issues/520) | 5 | @Lemonada10 | [#684](https://github.com/B-A-D-R-SL/iris/pull/684), [#686](https://github.com/B-A-D-R-SL/iris/pull/686) |
| [US-57 Email system and core emails](https://github.com/B-A-D-R-SL/iris/issues/538) | 5 | @leonlolleonlol, @DaniK1001 | [#697](https://github.com/B-A-D-R-SL/iris/pull/697) |
| [US-63 Find a household](https://github.com/B-A-D-R-SL/iris/issues/551) | 3 | @markantoun0 | [#662](https://github.com/B-A-D-R-SL/iris/pull/662) |
| **Stories** | **43** | | |

### Setup tasks

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [SET-17 Azure staging environment and deploy workflow](https://github.com/B-A-D-R-SL/iris/issues/408) | 5 | @ammarranko, @DaniK1001 | [#700](https://github.com/B-A-D-R-SL/iris/pull/700) |
| [SET-21 Release 1 documentation update](https://github.com/B-A-D-R-SL/iris/issues/412) | 2 | @markantoun0 | [#722](https://github.com/B-A-D-R-SL/iris/pull/722) |
| [SET-31 Project wiki: professional and context pages](https://github.com/B-A-D-R-SL/iris/issues/590) | 2 | @Reuven01, @ammarranko | Wiki only (revisions `8b71daa`, `f81bc88`; #620 closed without merging) |
| [SET-33 Colour prototypes for every Release 1 screen](https://github.com/B-A-D-R-SL/iris/issues/651) | 8 | @Anthony4044, @Lemonada10 | [#668](https://github.com/B-A-D-R-SL/iris/pull/668) |
| [SET-34 Apply the colour palette in the app](https://github.com/B-A-D-R-SL/iris/issues/652) | 3 | @Reuven01 | [#671](https://github.com/B-A-D-R-SL/iris/pull/671) |
| [SET-35 create-pr skill for opening pull requests](https://github.com/B-A-D-R-SL/iris/issues/692) | 2 | @MassPaol, @RyanCheung03 | [#693](https://github.com/B-A-D-R-SL/iris/pull/693) |
| [SET-36 Move the AI usage record to the wiki](https://github.com/B-A-D-R-SL/iris/issues/718) | 2 | @MassPaol | [#719](https://github.com/B-A-D-R-SL/iris/pull/719) |
| **Setup** | **24** | | |

SET-17 merged the deployment workflow and infrastructure code, but staging is not deployed: the Azure subscription could not create the database in an allowed region. See [[Deployment Plan]].

### Fixes from the November 3 audit

| Item | Points | Owner | Pull request |
| --- | --- | --- | --- |
| [FIX-01 Split post_listing and check_posting; harden posting failures and logs](https://github.com/B-A-D-R-SL/iris/issues/627) | 3 | @markantoun0 | [#699](https://github.com/B-A-D-R-SL/iris/pull/699) |
| [FIX-02 Private listing photo store (SEC-06)](https://github.com/B-A-D-R-SL/iris/issues/628) | 3 | @markantoun0 | [#678](https://github.com/B-A-D-R-SL/iris/pull/678) |
| [FIX-03 Split decide_for_household and log each eligibility decision](https://github.com/B-A-D-R-SL/iris/issues/629) | 2 | @DaniK1001 | [#687](https://github.com/B-A-D-R-SL/iris/pull/687) |
| [FIX-04 Harden the production settings and the WSGI/ASGI entry points](https://github.com/B-A-D-R-SL/iris/issues/630) | 3 | @leonlolleonlol | [#683](https://github.com/B-A-D-R-SL/iris/pull/683) |
| [FIX-05 Make request and email failures diagnosable in the logs](https://github.com/B-A-D-R-SL/iris/issues/631) | 2 | @DaniK1001 | [#688](https://github.com/B-A-D-R-SL/iris/pull/688) |
| [FIX-06 Remove TODO-only scaffolding and unused code](https://github.com/B-A-D-R-SL/iris/issues/632) | 2 | @RyanCheung03 | [#712](https://github.com/B-A-D-R-SL/iris/pull/712) |
| [FIX-07 Test that every endpoint denies access by default (SEC-05)](https://github.com/B-A-D-R-SL/iris/issues/633) | 2 | @ammarranko | [#673](https://github.com/B-A-D-R-SL/iris/pull/673) |
| [FIX-08 Write household file access and eligibility decisions to the audit log (SEC-08)](https://github.com/B-A-D-R-SL/iris/issues/634) | 2 | @DaniK1001 | [#701](https://github.com/B-A-D-R-SL/iris/pull/701) |
| [FIX-09 Split the LICO loader and the Audit page; audit rule publishing](https://github.com/B-A-D-R-SL/iris/issues/635) | 3 | @Reuven01 | [#658](https://github.com/B-A-D-R-SL/iris/pull/658) |
| [FIX-10 Split the translation files under 500 lines](https://github.com/B-A-D-R-SL/iris/issues/636) | 2 | @VladShteren | [#679](https://github.com/B-A-D-R-SL/iris/pull/679) |
| [FIX-11 One source for role groups; log sign-in and sign-out](https://github.com/B-A-D-R-SL/iris/issues/637) | 2 | @VladShteren | [#681](https://github.com/B-A-D-R-SL/iris/pull/681) |
| [FIX-12 Split the listing posting screen and log posting failures](https://github.com/B-A-D-R-SL/iris/issues/638) | 3 | @Anthony4044 | [#689](https://github.com/B-A-D-R-SL/iris/pull/689) |
| [FIX-13 App shell: routes per area, frontend layer rule, no placeholder routes](https://github.com/B-A-D-R-SL/iris/issues/639) | 3 | @Anthony4044 | [#695](https://github.com/B-A-D-R-SL/iris/pull/695) |
| [FIX-14 One phone and postal-code rule; auth and store leftovers](https://github.com/B-A-D-R-SL/iris/issues/640) | 2 | @leonlolleonlol | [#702](https://github.com/B-A-D-R-SL/iris/pull/702) |
| [FIX-15 Seed command: cross-module exception and household expiry rule](https://github.com/B-A-D-R-SL/iris/issues/641) | 2 | @Lemonada10 | [#663](https://github.com/B-A-D-R-SL/iris/pull/663) |
| [FIX-16 One best-before rule for listings](https://github.com/B-A-D-R-SL/iris/issues/642) | 1 | @RyanCheung03 | [#696](https://github.com/B-A-D-R-SL/iris/pull/696) |
| [FIX-17 CI security gates: deploy check, secret scanning and a ZAP baseline](https://github.com/B-A-D-R-SL/iris/issues/643) | 3 | @ammarranko | [#676](https://github.com/B-A-D-R-SL/iris/pull/676) |
| [FIX-18 Wiki architecture, ER and component diagrams match the code; class diagram](https://github.com/B-A-D-R-SL/iris/issues/644) | 3 | @MassPaol | Wiki only ([revision](https://github.com/B-A-D-R-SL/iris/wiki/_compare/cde9e09...085a024)) |
| [FIX-19 Performance and naming pages; naming and complexity in Ruff](https://github.com/B-A-D-R-SL/iris/issues/645) | 2 | @MassPaol | [#720](https://github.com/B-A-D-R-SL/iris/pull/720) |
| [FIX-20 Security and privacy pages: status, release and code link per requirement](https://github.com/B-A-D-R-SL/iris/issues/646) | 2 | @MassPaol | Wiki only (revision `602e2c2`) |
| [FIX-21 Split the mock notice page-drawing functions](https://github.com/B-A-D-R-SL/iris/issues/647) | 1 | @MassPaol | [#667](https://github.com/B-A-D-R-SL/iris/pull/667) |
| [FIX-22 Update Pillow in the mock notice generator](https://github.com/B-A-D-R-SL/iris/issues/613) | 2 | @MassPaol | [#672](https://github.com/B-A-D-R-SL/iris/pull/672) |
| [FIX-23 Update undici and @fastify/busboy in frontend dev dependencies](https://github.com/B-A-D-R-SL/iris/issues/614) | 2 | @VladShteren | [#680](https://github.com/B-A-D-R-SL/iris/pull/680) |
| [FIX-24 Harden the backend and frontend Dockerfiles](https://github.com/B-A-D-R-SL/iris/issues/615) | 3 | @leonlolleonlol | [#711](https://github.com/B-A-D-R-SL/iris/pull/711) |
| [FIX-25 Dependabot and dependency audits for tools](https://github.com/B-A-D-R-SL/iris/issues/616) | 2 | @ammarranko | [#724](https://github.com/B-A-D-R-SL/iris/pull/724) |
| [FIX-26 Enforce the pull request format](https://github.com/B-A-D-R-SL/iris/issues/648) | 3 | @MassPaol | [#650](https://github.com/B-A-D-R-SL/iris/pull/650) |
| [FIX-29 Audit the walk-in notice and decision summary screens (SEC-08)](https://github.com/B-A-D-R-SL/iris/issues/713) | 2 | @MassPaol | [#715](https://github.com/B-A-D-R-SL/iris/pull/715) |
| [FIX-30 Require consent before recording a walk-in notice (PRV-02)](https://github.com/B-A-D-R-SL/iris/issues/714) | 1 | @MassPaol | [#716](https://github.com/B-A-D-R-SL/iris/pull/716) |
| [FIX-31 Clear the last SonarCloud issues and Dependabot alerts](https://github.com/B-A-D-R-SL/iris/issues/717) | 2 | @MassPaol | [#721](https://github.com/B-A-D-R-SL/iris/pull/721) |
| [FIX-32 Bring the repository documents in line with the code for Release 1](https://github.com/B-A-D-R-SL/iris/issues/739) | 3 | @MassPaol | [#742](https://github.com/B-A-D-R-SL/iris/pull/742) |
| [FIX-33 List the AI tools in AI_USAGE.md](https://github.com/B-A-D-R-SL/iris/issues/740) | 1 | @MassPaol | [#741](https://github.com/B-A-D-R-SL/iris/pull/741) |
| [FIX-34 Describe the admin merge bypass and the AI_USAGE.md tools list in the contributor docs](https://github.com/B-A-D-R-SL/iris/issues/743) | 1 | @MassPaol | [#744](https://github.com/B-A-D-R-SL/iris/pull/744) |
| **Fixes** | **70** | | |

**Total closed: 50 items, 137 points.**

Every item with points in the milestone is closed. The `[LLL]` learning issues in the milestone carry no points. FIX-27 is planned for Iteration 5 and FIX-28 for Iteration 7 ([[Iteration 5 – Plan]]).

## In numbers

- 54 pull requests merged between November 4 and 17, 2026. Two of them, [#622](https://github.com/B-A-D-R-SL/iris/pull/622) and [#649](https://github.com/B-A-D-R-SL/iris/pull/649), closed Iteration 3 items on November 4; the other 52 belong to this iteration.
- 137 of 137 planned points closed (100%). All 11 user stories closed with code on `main` (43 of 43 story points).
- 4,405 automated tests passing in [CI run 43783513530](https://github.com/B-A-D-R-SL/iris/actions/runs/43783513530) on `main` (commit [`c13fc04`](https://github.com/B-A-D-R-SL/iris/commit/c13fc0482d48aa13e17c4f97455cf3207e09b905), November 16, 2026, 00:58 UTC): 3,415 backend, 981 frontend and 9 API generation ([[Iteration 4 – Unit Testing]]).
- Coverage in that run: backend 96.71% (minimum 70%), frontend statements 94.93% ([[Iteration 4 – Test Code Coverage]] has the November 15 snapshot and SonarQube figures).
- Velocity: 36 points in Iteration 2, 49 in Iteration 3, 135 in Iteration 4. Most of the increase is the 32 small FIX tasks (70 points).

## Release 1 status

- All 20 Release 1 user stories are closed with code on `main` and carry the `signed-off` label ([[Iteration 4 – Sign-Off]]).
- Staging is not deployed. The release image is built and booted in CI (migrations, seed, `/api/ready/`), and the full stack runs locally with Docker Compose ([[Release 1 Overview]]).
- Browse (US-36) and reserve (US-41) are implemented and tested, but an approved walk-in household's account is not yet linked to its file, so no household can browse or reserve in a running instance until [US-93](https://github.com/B-A-D-R-SL/iris/issues/704) in Iteration 5.

## More on this iteration

- [[Iteration 4 – Stakeholder Review]]
- [[Iteration 4 – Sign-Off]]
- [[Iteration 4 – Retrospective]]
- [[Iteration 4 – Unit Testing]]
- [[Iteration 4 – Test Code Coverage]]
- [[Iteration 4 – AI Usage]]
- [[Iteration 5 – Plan]]
