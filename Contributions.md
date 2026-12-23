Add your work under your GitHub handle, grouped by release and iteration. Link the issues and PRs.

## Release 1

### @MassPaol

#### Iteration 1

- Took part in the team kickoff and planning ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)).
- Wrote up the planning outcomes: [architecture overview](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md), [tech stack ADR](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0001-tech-stack.md) with an [ADR template](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0000-template.md), and the [Iteration 2 plan](https://github.com/B-A-D-R-SL/iris/blob/main/docs/06-planning/iteration-2.md).

#### Iteration 2

- SET-09 Mock notices of assessment ([#397](https://github.com/B-A-D-R-SL/iris/issues/397), PR [#592](https://github.com/B-A-D-R-SL/iris/pull/592)):
  - Notice PDF layout generator ([#398](https://github.com/B-A-D-R-SL/iris/issues/398))
  - Phone-photo variants ([#399](https://github.com/B-A-D-R-SL/iris/issues/399))
  - Truth file and edge cases ([#400](https://github.com/B-A-D-R-SL/iris/issues/400))
- Wrote the team [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md) and set up CodeRabbit to check them ([`.coderabbit.yaml`](https://github.com/B-A-D-R-SL/iris/blob/main/.coderabbit.yaml)), with Ruff rules for what CodeRabbit can't cover.
- Reviewed PRs [#593](https://github.com/B-A-D-R-SL/iris/pull/593), [#604](https://github.com/B-A-D-R-SL/iris/pull/604) and [#605](https://github.com/B-A-D-R-SL/iris/pull/605).

#### Iteration 3

- SET-19 AI reading spike: notice of assessment ([#410](https://github.com/B-A-D-R-SL/iris/issues/410), PR [#612](https://github.com/B-A-D-R-SL/iris/pull/612)):
  - Compared Azure AI Document Intelligence and Gemini on Vertex AI (Montréal) on the 50 mock notices ([results](https://github.com/B-A-D-R-SL/iris/wiki/Notice-Reading-%E2%80%93-Results)).
  - Defined the `DocumentReader` interface for US-22 and recorded the recommendation in [ADR 0005](https://github.com/B-A-D-R-SL/iris/blob/main/docs/adr/0005-notice-reading.md).
  - Wrote the [Notice Reading](https://github.com/B-A-D-R-SL/iris/wiki/Notice-Reading) wiki pages, including the [Law 25 evidence](https://github.com/B-A-D-R-SL/iris/wiki/Notice-Reading-%E2%80%93-Law-25-Evidence) for both providers.
- Opened follow-up issues for the security alerts and SonarCloud findings: [#613](https://github.com/B-A-D-R-SL/iris/issues/613), [#614](https://github.com/B-A-D-R-SL/iris/issues/614), [#615](https://github.com/B-A-D-R-SL/iris/issues/615) and [#616](https://github.com/B-A-D-R-SL/iris/issues/616).
- Reviewed PRs [#610](https://github.com/B-A-D-R-SL/iris/pull/610) and [#622](https://github.com/B-A-D-R-SL/iris/pull/622).

#### Iteration 4

- US-18 Walk-in registration: notices and approval ([#466](https://github.com/B-A-D-R-SL/iris/issues/466)), with @VladShteren and @ammarranko:
  - Notice upload and storage ([#467](https://github.com/B-A-D-R-SL/iris/issues/467), [#468](https://github.com/B-A-D-R-SL/iris/issues/468), merged PR [#661](https://github.com/B-A-D-R-SL/iris/pull/661)): the file-store adapter (private Azure Blob container, in-memory fake for tests), the `IncomeNotice` model and the endpoint that records each adult's notice of assessment or a "did not file" reason. Staff open a stored notice only through a link signed for them that expires after 5 minutes.
  - Tests: `test_notice_rules.py`, `test_record_notice.py`, `test_income_notice_model.py`, `test_file_link_api.py`, `test_walk_in_notices.py` and `test_file_store.py`.
- FIX-26 Enforce the pull request format ([#648](https://github.com/B-A-D-R-SL/iris/issues/648), merged PR [#650](https://github.com/B-A-D-R-SL/iris/pull/650)): a check on every pull request (`.github/scripts/pr_policy.py`) for the title format, the `Closes #N` line, the AI contribution section and file headers, and a test change. Tests in `test_pr_policy.py`.
- FIX-21 Split the mock notice page-drawing functions ([#647](https://github.com/B-A-D-R-SL/iris/issues/647), merged PR [#667](https://github.com/B-A-D-R-SL/iris/pull/667)) and FIX-22 Update Pillow in the mock notice generator ([#613](https://github.com/B-A-D-R-SL/iris/issues/613), merged PR [#672](https://github.com/B-A-D-R-SL/iris/pull/672)): the page layout is tested in `tools/mock_notices/tests/test_layout.py`, and the 50 committed notices stay byte-identical; the Pillow update clears 41 Dependabot alerts.
- FIX-29 Audit the walk-in notice and decision summary screens ([#713](https://github.com/B-A-D-R-SL/iris/issues/713), merged PR [#715](https://github.com/B-A-D-R-SL/iris/pull/715)) and FIX-30 Require consent before recording a walk-in notice ([#714](https://github.com/B-A-D-R-SL/iris/issues/714), merged PR [#716](https://github.com/B-A-D-R-SL/iris/pull/716)): two gaps found while documenting security and privacy status. Tests in `test_walk_in_audit.py` and `test_record_notice.py`.
- FIX-19 Performance and naming pages; naming and complexity in Ruff ([#645](https://github.com/B-A-D-R-SL/iris/issues/645), merged PR [#720](https://github.com/B-A-D-R-SL/iris/pull/720)): Ruff naming and complexity (15) rules, two indexes and a date-range filter for the audit search, and the [[Performance]] and [[Naming Conventions]] wiki pages. Tests in `test_search_performance.py` (timed audit search) and `test_lint_rules.py`.
- FIX-31 Clear the last SonarCloud issues and Dependabot alerts ([#717](https://github.com/B-A-D-R-SL/iris/issues/717), merged PR [#721](https://github.com/B-A-D-R-SL/iris/pull/721)) and SET-36 Move the AI usage record to the wiki ([#718](https://github.com/B-A-D-R-SL/iris/issues/718), merged PR [#719](https://github.com/B-A-D-R-SL/iris/pull/719)): the second added a pull request check that refuses AI usage files in the repository, tested in `test_pr_policy.py`.
- FIX-18 Bring the wiki architecture, ER and component diagrams in line with the code ([#644](https://github.com/B-A-D-R-SL/iris/issues/644)) and FIX-20 Security and privacy pages: status, release and code link for every requirement ([#646](https://github.com/B-A-D-R-SL/iris/issues/646)): edited directly on the wiki on November 15 and 16, 2026 (see the wiki page history).
- FIX-32 Bring the repository documents in line with the code for Release 1 ([#739](https://github.com/B-A-D-R-SL/iris/issues/739), merged PR [#742](https://github.com/B-A-D-R-SL/iris/pull/742)) and FIX-33 List the AI tools in AI_USAGE.md ([#740](https://github.com/B-A-D-R-SL/iris/issues/740), merged PR [#741](https://github.com/B-A-D-R-SL/iris/pull/741)): corrected the README, architecture docs, guides and requirements where they disagreed with the code, added the permission matrix to `business-rules.md`, removed empty files, and listed the AI tools in `AI_USAGE.md`. FIX-34 ([#743](https://github.com/B-A-D-R-SL/iris/issues/743), merged PR [#744](https://github.com/B-A-D-R-SL/iris/pull/744)) updated the contributor docs for the admin merge bypass and the commit scope rule. Led the Release 1 audit of the wiki: new Iteration 4, sign-off, governance and legal pages and corrections across the QA, security, architecture and cost pages (wiki history, November 17).
- Release 1 ([release notes](https://github.com/B-A-D-R-SL/iris/releases/tag/Release1)): tagged `Release1` on `96ecb2e` and wrote the release notes with the deployment record; closed SET-31 ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)) with its references; opened B.A.D.R.'s November 11 requests as [US-94 #747](https://github.com/B-A-D-R-SL/iris/issues/747) and [US-95 #748](https://github.com/B-A-D-R-SL/iris/issues/748).
- Reviewed teammates' PRs, with changes requested on all but the first:
  - [#657](https://github.com/B-A-D-R-SL/iris/pull/657): approved after checking the fixes for the review points raised earlier.
  - [#658](https://github.com/B-A-D-R-SL/iris/pull/658): the AI declarations in the PR body, `AI_USAGE.md` and the file headers disagreed, and files had no declaration line; approved after the fixes.
  - [#660](https://github.com/B-A-D-R-SL/iris/pull/660): story and task links in the PR, and code changes inline; approved after they were made.
  - [#663](https://github.com/B-A-D-R-SL/iris/pull/663): changes to the original code, the missing seed exception in the component diagram and the AI file list; approved after the fixes.
  - [#673](https://github.com/B-A-D-R-SL/iris/pull/673): inline code comments, links to the PR and test file in [#633](https://github.com/B-A-D-R-SL/iris/issues/633) and unresolved CodeRabbit threads; approved after the fixes.
  - [#693](https://github.com/B-A-D-R-SL/iris/pull/693): a pointer from `contributing.md` that [#692](https://github.com/B-A-D-R-SL/iris/issues/692) asks for was missing, plus other small cleanups.
  - [#698](https://github.com/B-A-D-R-SL/iris/pull/698): CodeRabbit's size and complexity finding on `Notices.tsx` and disagreeing AI declarations; approved after the fixes.
  - [#701](https://github.com/B-A-D-R-SL/iris/pull/701): unaddressed CodeRabbit findings and AI declarations that disagreed; approved after the fixes.



### @markantoun0

#### Iteration 1
- Discussed Release 1 requirements with team members to clarify the scope and agree on the database and architecture design.

#### Iteration 2

- SET-05 Database schema review and ERD ([#384](https://github.com/B-A-D-R-SL/iris/issues/384)):
  - Worked on the Release 1 database schema, identified missing fields and clarified user and address storage ([#385](https://github.com/B-A-D-R-SL/iris/issues/385)).
  - Updated the ERD and domain model diagrams, clarified relationships and documented the migration order ([#386](https://github.com/B-A-D-R-SL/iris/issues/386)).
- SET-06 Architecture diagrams ([#387](https://github.com/B-A-D-R-SL/iris/issues/387)):
  - Designed the system context, architecture and module dependency diagrams for Release 1 ([#388](https://github.com/B-A-D-R-SL/iris/issues/388)).
  - Refined sequence diagrams for registration, partner onboarding and reserve-and-pickup flows, including approval and rejection notifications ([#389](https://github.com/B-A-D-R-SL/iris/issues/389)).
- Reviewed and approved PR [#594](https://github.com/B-A-D-R-SL/iris/pull/594), covering the glossary, French/English translations and validation tests.



#### Iteration 3

- **US-33 Post a listing** ([#491](https://github.com/B-A-D-R-SL/iris/issues/491), merged PR [#611](https://github.com/B-A-D-R-SL/iris/pull/611)), paired with @Anthony4044:
  - Built the posting service and API ([#494](https://github.com/B-A-D-R-SL/iris/issues/494)), including validation, store permissions, and French/English errors.
  - Added unit and integration tests ([#492](https://github.com/B-A-D-R-SL/iris/issues/492)) for valid requests, invalid inputs, permissions, and failure cases.
  - Wrote a guide explaining the implementation, testing commands, and remaining integrations.

- **Fixed review issues in PR #611:**
  - Protected private photo references, checked uploaded image bytes, and handled invalid rule settings.
  - Made missing-safety tests reliable and moved posting-limit decisions from the frontend to the API.
  - Fixed preview attempt tracking after restarts and updated the documentation.

- **Validation:** the full branch passed 255 backend tests with 90.38% coverage and 227 frontend tests. Lint, formatting, type checks, import checks, and the frontend build also passed.

- **Reviewed teammates’ PRs:**
  - [#607](https://github.com/B-A-D-R-SL/iris/pull/607): requested a fix for the failing dependency audit, then approved after it was resolved.
  - [#608](https://github.com/B-A-D-R-SL/iris/pull/608): reviewed the module architecture and Categories reference implementation.

#### Iteration 4

- US-63 Find a household ([#551](https://github.com/B-A-D-R-SL/iris/issues/551), merged PR [#662](https://github.com/B-A-D-R-SL/iris/pull/662)):
  - Built the search API ([#553](https://github.com/B-A-D-R-SL/iris/issues/553)) and French/English search screen ([#554](https://github.com/B-A-D-R-SL/iris/issues/554)).
  - Staff can search by name, email, phone, member number or address.
  - Added access controls, audit logging and tests, including performance checks with 5,000 households ([#552](https://github.com/B-A-D-R-SL/iris/issues/552)).
- FIX-02 Private listing photos ([#628](https://github.com/B-A-D-R-SL/iris/issues/628), merged PR [#678](https://github.com/B-A-D-R-SL/iris/pull/678)):
  - Added private photo storage with links that expire after five minutes.
  - Added image validation, resizing, rotation correction and removal of private photo metadata.
  - Tested uploads, cleanup and link expiry, and documented the setup.
- FIX-01 Listing posting cleanup and logging ([#627](https://github.com/B-A-D-R-SL/iris/issues/627), merged PR [#699](https://github.com/B-A-D-R-SL/iris/pull/699)):
  - Split large posting functions into smaller, clearer functions.
  - Improved French/English error messages and added logs without personal information.
  - Added tests for posting failures, permissions and photo cleanup.
- SET-21 Release 1 documentation update ([#412](https://github.com/B-A-D-R-SL/iris/issues/412), merged PR [#722](https://github.com/B-A-D-R-SL/iris/pull/722)):
  - Updated the architecture, database schema, ERD and API documents to match the Release 1 code.
  - Fixed diagrams and links, and clarified unfinished features and deployment status.
- Reviewed teammates’ PRs:
  - [#684](https://github.com/B-A-D-R-SL/iris/pull/684): checked pickup permissions and confirmation rules, ran tests and approved.
  - [#685](https://github.com/B-A-D-R-SL/iris/pull/685): tested listing browsing, reported a cropped-photo issue and verified the fix.
  - [#686](https://github.com/B-A-D-R-SL/iris/pull/686): requested fixes for pickup error messages and code entry, then checked the fixes.
  - [#687](https://github.com/B-A-D-R-SL/iris/pull/687): reviewed eligibility cleanup, logging and tests, and approved.
  - [#688](https://github.com/B-A-D-R-SL/iris/pull/688): requested clearer request and email failure logs, then approved.
  - [#689](https://github.com/B-A-D-R-SL/iris/pull/689): requested fixes for missing posting errors and incorrect logging, then approved.

### @Lemonada10

#### Iteration 1

- No repository activity is recorded for this iteration: the first commit is dated October 12, 2026. Assigned to the kickoff and planning issue ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)). The team's planning work is on [[Iteration 1 – Summary]]; the October 5 minutes in [[Meeting Minutes]] don't list attendees.

#### Iteration 2

- SET-10 Wireframes: registration and staff screens ([#401](https://github.com/B-A-D-R-SL/iris/issues/401), PR [#597](https://github.com/B-A-D-R-SL/iris/pull/597)):
  - Wrote the user personas ([personas.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/personas.md)).
  - Added the registration and staff wireframes: registration, staff review of a household application, staff review of a partnership application, the staff household page, and walk-in registration.


#### Iteration 3

- **SET-30 Project wiki: structure and engineering pages** ([#589](https://github.com/B-A-D-R-SL/iris/issues/589), merged PR [#609](https://github.com/B-A-D-R-SL/iris/pull/609)):
  - Organized and updated the project wiki with engineering documentation covering naming conventions, CI pipeline, testing strategy and coverage, logging configuration, and framework best practices.
  - Updated the README with links to the project wiki and GitHub project board.

- **SET-18 Seed data generator** ([#409](https://github.com/B-A-D-R-SL/iris/issues/409), merged PR [#617](https://github.com/B-A-D-R-SL/iris/pull/617)):
  - Implemented `python manage.py seed` to generate a consistent fictional dataset using fixed random seed 18: 1 admin, 2 intake workers, B.A.D.R. and 4 partner stores with staff, 50 households, 30 listings, and 40 reservations.
  - Added household and reservation models, database migrations, validation, and French translations to support the seeded data.
  - Added tests for repeatable seeding, preventing duplicate records, and preserving existing edits.
  - Documented the dataset and setup instructions in [seed-data.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-data/seed-data.md), using no real personal data.

#### Iteration 4

- **FIX-15 Seed command boundary and household expiry** ([#641](https://github.com/B-A-D-R-SL/iris/issues/641), merged PR [#663](https://github.com/B-A-D-R-SL/iris/pull/663)):
  - Documented why `seed` may write other modules' tables, and added an import-linter contract so only the seed command can import `modules.*.models`.
  - Moved household file expiry into `households/domain/expiry.py` (calendar months in Montreal time, per status) so US-18 can reuse it.
  - Fixed approved demo files to expire from the approval date (not the seed date), with domain/seed tests for month-end, leap year, and invalid rule settings.

- **SET-33 Colour prototypes and design docs** ([#651](https://github.com/B-A-D-R-SL/iris/issues/651), merged PR [#668](https://github.com/B-A-D-R-SL/iris/pull/668)):
  - Updated the Release 1 mockup exports under `docs/03-design/mockups` to the Step 4 file names, and restored later-release grayscale exports where needed.
  - Replaced the Theme section in the [design system guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/design-system.md) with the Foundations token table and status colour map.

- **US-44 Confirm pickup by scan or code** ([#520](https://github.com/B-A-D-R-SL/iris/issues/520)):
  - Pickup service and API ([#522](https://github.com/B-A-D-R-SL/iris/issues/522), [#521](https://github.com/B-A-D-R-SL/iris/issues/521), merged PR [#684](https://github.com/B-A-D-R-SL/iris/pull/684)): `POST /api/store/pickups/lookup/` and `…/confirm/` for the signed-in staff member's store; first name + last initial; refusals for wrong store, unknown/cancelled/already picked up, and outside the window; row-lock timing; French messages and BR-RES-001–005; role, concurrency, and API/DB tests.
  - Confirm scan screen ([#523](https://github.com/B-A-D-R-SL/iris/issues/523), merged PR [#686](https://github.com/B-A-D-R-SL/iris/pull/686)): `/store/confirm` with `@zxing/browser` camera QR scan and typed 6-character code fallback; review then one-tap confirm; French/English error paths; local Cloudflare/ngrok tunnel helpers for phone testing; Sonar coverage and FIX-13 size/route repair after merging `main`.

- Reviewed PRs [#662](https://github.com/B-A-D-R-SL/iris/pull/662), [#669](https://github.com/B-A-D-R-SL/iris/pull/669), [#685](https://github.com/B-A-D-R-SL/iris/pull/685), [#687](https://github.com/B-A-D-R-SL/iris/pull/687) and [#699](https://github.com/B-A-D-R-SL/iris/pull/699).

### @leonlolleonlol

#### Iteration 1
- Proposed using Githooks during team meatings to enforce commit naming standards and reviewed online how to implement this tool in codebase.

#### Iteration 2

- SET-08 Low-income thresholds and Git hooks ([#394](https://github.com/B-A-D-R-SL/iris/issues/394), PR [#603](https://github.com/B-A-D-R-SL/iris/pull/603)):
  - Documented the seven official 2024 Statistics Canada thresholds and their source ([#395](https://github.com/B-A-D-R-SL/iris/issues/395)).
  - Added the CSV, validation tests, and version 1 rule seed ([#396](https://github.com/B-A-D-R-SL/iris/issues/396)).
  - Added local Git hooks and a pull-request commit-policy check ([#596](https://github.com/B-A-D-R-SL/iris/issues/596)).
- US-11 B.A.D.R. as the first store ([#439](https://github.com/B-A-D-R-SL/iris/issues/439), PR [#606](https://github.com/B-A-D-R-SL/iris/pull/606)):
  - Added Store model, seed, and Django admin tests ([#440](https://github.com/B-A-D-R-SL/iris/issues/440)).
  - Implemented the Store model, migration, validation, and admin registration ([#441](https://github.com/B-A-D-R-SL/iris/issues/441)).
  - Added a repeatable seed for the B.A.D.R. store that preserves later edits ([#442](https://github.com/B-A-D-R-SL/iris/issues/442)).

#### Iteration 3

- US-01 Sign in and sign out ([#422](https://github.com/B-A-D-R-SL/iris/issues/422), merged PR [#610](https://github.com/B-A-D-R-SL/iris/pull/610)):
  - Added authentication, lockout, role, and sign-out tests ([#423](https://github.com/B-A-D-R-SL/iris/issues/423)).
  - Built the French and English sign-in screen, role redirects, and sign-out controls ([#425](https://github.com/B-A-D-R-SL/iris/issues/425)).
  - Addressed review findings on admin lockout, cache SQL, profile retry, test data, and API language types.
- Reviewed PRs [#618](https://github.com/B-A-D-R-SL/iris/pull/618) and [#624](https://github.com/B-A-D-R-SL/iris/pull/624).

#### Iteration 4
- US-04 Accept an invitation and set a password ([#428](https://github.com/B-A-D-R-SL/iris/issues/428), merged PR [#657](https://github.com/B-A-D-R-SL/iris/pull/657)):
  - Implemented the invitation model and services, with hashed tokens, configurable expiry, single-use acceptance and atomic account creation ([#430](https://github.com/B-A-D-R-SL/iris/issues/430)).
  - Built the French/English invitation page with password confirmation, accessible validation, expired-link guidance and retry handling ([#431](https://github.com/B-A-D-R-SL/iris/issues/431)).
  - Added backend, API and frontend tests covering permissions, expired or reused tokens, weak passwords, rollback and privacy-safe logging ([#429](https://github.com/B-A-D-R-SL/iris/issues/429)). Updated the API, schema and business-rule documentation.
- US-57 Email system and core emails ([#538](https://github.com/B-A-D-R-SL/iris/issues/538), merged PR [#697](https://github.com/B-A-D-R-SL/iris/pull/697)), with @DaniK1001 on the mailer adapters:
  - Implemented French/English core email templates and the background send job, with queueing after transaction commit, scheduled retries and retention cleanup ([#541](https://github.com/B-A-D-R-SL/iris/issues/541)).
  - Added email delivery records that exclude message bodies, tokens and sensitive reasons, and connected notifications to partner decisions, invitations and household suspension/reactivation.
  - Added tests for rendering, retries, transaction failures and privacy, and verified local delivery through Mailpit ([#539](https://github.com/B-A-D-R-SL/iris/issues/539)).
- FIX-04 Harden production configuration and API access ([#630](https://github.com/B-A-D-R-SL/iris/issues/630), merged PR [#683](https://github.com/B-A-D-R-SL/iris/pull/683)):
  - Made production settings reject unsafe secrets, hosts and non-delivery mailers, and configured production entry points, HTTPS safeguards and trusted-proxy handling.
  - Restricted production API documentation to active Iris administrators and added configurable request throttling with French/English errors.
  - Added security and permissions regression tests, production deployment checks and configuration guidance.
- FIX-14 Shared phone and postal-code rules ([#640](https://github.com/B-A-D-R-SL/iris/issues/640), merged PR [#702](https://github.com/B-A-D-R-SL/iris/pull/702)):
  - Centralized Canadian phone and postal-code normalization and validation across households, stores and partner applications, with matching frontend helpers.
  - Preserved incomplete walk-in drafts and invalid pasted input, and added shared fixtures and regression tests for frontend/backend consistency.
  - Removed dormant MFA scaffolding, simplified oversized authentication and test code, and updated the validation documentation.
- FIX-24 Dockerfile hardening ([#615](https://github.com/B-A-D-R-SL/iris/issues/615), merged PR [#711](https://github.com/B-A-D-R-SL/iris/pull/711)):
  - Hardened backend and frontend images with non-root users, restricted file copies, credential exclusions and safer dependency installation.
  - Separated development and runtime backend images, keeping development tools and tests out of the runtime image and protecting packaged source files and dependencies.
  - Added container smoke checks to CI covering service startup, permissions, excluded credentials and Compose Watch synchronization/rebuild, with container-hardening documentation.
- Reviewed PRs [#679](https://github.com/B-A-D-R-SL/iris/pull/679), [#691](https://github.com/B-A-D-R-SL/iris/pull/691), [#700](https://github.com/B-A-D-R-SL/iris/pull/700), [#701](https://github.com/B-A-D-R-SL/iris/pull/701) and [#710](https://github.com/B-A-D-R-SL/iris/pull/710).


### @VladShteren

#### Iteration 1

- **Project kickoff and planning** ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)):
  - Participated in the whole-team project kickoff, requirements discussion, backlog planning, release planning, and technology decisions.

- **SET-13 Glossary and French/English terminology** ([#404](https://github.com/B-A-D-R-SL/iris/issues/404), PR [#594](https://github.com/B-A-D-R-SL/iris/pull/594)):
  - Established consistent French and English terminology for the application.
  - Created the bilingual glossary and added terminology validation tests.

#### Iteration 2

- **SET-15 API conventions, OpenAPI and TypeScript client** ([#406](https://github.com/B-A-D-R-SL/iris/issues/406), PR [#604](https://github.com/B-A-D-R-SL/iris/pull/604)):
  - Documented API conventions and published the OpenAPI specification.
  - Implemented automated TypeScript type generation from the backend OpenAPI schema.
  - Added schema validation, API generation tests, and CI checks to detect outdated generated types.
  - Documented the API generation workflow.

- **Independent learning — OpenAPI contract and TypeScript generation** ([#623](https://github.com/B-A-D-R-SL/iris/issues/623), completed through PR [#604](https://github.com/B-A-D-R-SL/iris/pull/604)):
  - Studied OpenAPI, `drf-spectacular`, `openapi-typescript`, and GitHub Actions.
  - Applied this learning to build and verify the automated API contract generation pipeline.

- **SET-32 SonarQube Cloud quality gate** ([#595](https://github.com/B-A-D-R-SL/iris/issues/595), PR [#605](https://github.com/B-A-D-R-SL/iris/pull/605)):
  - Integrated SonarQube Cloud with GitHub Actions.
  - Configured backend and frontend test coverage reporting.
  - Implemented automated quality-gate checks for pull requests.
  - Improved CI workflows to reuse coverage artifacts and avoid duplicate test execution.

#### Iteration 3

- **US-01 User model and sign-in API** ([#422](https://github.com/B-A-D-R-SL/iris/issues/422), task [#424](https://github.com/B-A-D-R-SL/iris/issues/424), merged in PR [#610](https://github.com/B-A-D-R-SL/iris/pull/610)):
  - Implemented the custom `accounts.User` model and database migration.
  - Added session-based authentication and the `/api/me/` endpoint.
  - Configured Argon2 password hashing and the required dependencies.

- **US-16 Eligibility engine** ([#457](https://github.com/B-A-D-R-SL/iris/issues/457), task [#458](https://github.com/B-A-D-R-SL/iris/issues/458), merged in PR [#621](https://github.com/B-A-D-R-SL/iris/pull/621)):
  - Implemented unit tests for household income calculations and eligibility decisions.
  - Tested income thresholds for different household sizes, including boundary conditions.
  - Verified eligibility rules and calculation consistency.

- **US-62 Audit log** ([#547](https://github.com/B-A-D-R-SL/iris/issues/547), tasks [#548](https://github.com/B-A-D-R-SL/iris/issues/548) and [#549](https://github.com/B-A-D-R-SL/iris/issues/549), merged in PR [#619](https://github.com/B-A-D-R-SL/iris/pull/619)):
  - Implemented the audit model and service for recording system actions.
  - Added audit records containing the actor, action, affected record, and timestamp.
  - Implemented append-only database protection to prevent audit records from being changed or deleted.
  - Added tests covering audit logging, transactions, privacy, and data integrity.

- **Reviewed the audit-log PR** ([#619](https://github.com/B-A-D-R-SL/iris/pull/619)):
  - Found that the audit page could crash when the API returned an invalid `results` value.
  - Requested an `Array.isArray()` guard and a regression test; the change was implemented before merge.

#### Iteration 4

- **US-25 Catch duplicate households** ([#477](https://github.com/B-A-D-R-SL/iris/issues/477), tasks [#478](https://github.com/B-A-D-R-SL/iris/issues/478) and [#479](https://github.com/B-A-D-R-SL/iris/issues/479), PR [#660](https://github.com/B-A-D-R-SL/iris/pull/660)):
  - Implemented duplicate-household searching and the household submission service.
  - Counted suspended files as possible duplicates while excluding expired files.
  - Added ordered PostgreSQL advisory locks and a bounded lock timeout to prevent concurrent duplicate submissions.
  - Added the staff API, database migration, concurrency tests, load tests, and query-plan tests.
  - Added tests in `test_duplicates.py`, `test_api.py`, `test_locked_duplicate_check.py`, `test_duplicate_lock_timeout.py`, and `test_migrations.py`.

- **US-32 Suspend or reactivate a file** ([#487](https://github.com/B-A-D-R-SL/iris/issues/487), tasks [#488](https://github.com/B-A-D-R-SL/iris/issues/488) and [#489](https://github.com/B-A-D-R-SL/iris/issues/489), PR [#669](https://github.com/B-A-D-R-SL/iris/pull/669)):
  - Implemented administrator-only suspend and reactivate endpoints.
  - Cancelled reserved reservations and released stock in one transaction when a household was suspended.
  - Added audit actions with reasons and sent the household-holder email after the transaction committed.
  - Added the staff household actions screen.
  - Added tests in `test_suspension_api.py`, `test_tasks.py`, `test_audit.py`, and `Household.test.tsx`.

- **US-18 Walk-in registration: notices and approval** ([#466](https://github.com/B-A-D-R-SL/iris/issues/466), task [#469](https://github.com/B-A-D-R-SL/iris/issues/469), commits [`c787737`](https://github.com/B-A-D-R-SL/iris/commit/c787737) and [`2202415`](https://github.com/B-A-D-R-SL/iris/commit/2202415), merged in PR [#698](https://github.com/B-A-D-R-SL/iris/pull/698)):
  - Implemented the walk-in approval service and eligibility-decision integration.
  - Checked each adult's notice against the current household-member information.
  - Added calendar-month household expiry and the password-setup email sent after approval.
  - Added approval outcome, side-effect, API, and email tests in `test_outcomes.py`, `test_side_effects.py`, `test_walk_in_approve_api.py`, and `test_set_password_email.py`.

- **FIX-10 Split translation files** ([#636](https://github.com/B-A-D-R-SL/iris/issues/636), PR [#679](https://github.com/B-A-D-R-SL/iris/pull/679)):
  - Split translation files to keep them below the 500-line limit.
  - Updated translation loading and tests in `i18n.test.ts`.

- **FIX-11 Shared role groups and authentication logging** ([#637](https://github.com/B-A-D-R-SL/iris/issues/637), PR [#681](https://github.com/B-A-D-R-SL/iris/pull/681)):
  - Added one shared source for role groups.
  - Added sign-in and sign-out audit logging.
  - Restricted the authentication API to browser use.
  - Added tests in `test_auth_events.py`, `test_role_groups.py`, `test_headless_routes.py`, and `test_observability.py`.

- **FIX-23 Frontend dependency security updates** ([#614](https://github.com/B-A-D-R-SL/iris/issues/614), PR [#680](https://github.com/B-A-D-R-SL/iris/pull/680)):
  - Updated `undici` and `@fastify/busboy` in the frontend development dependencies.
  - Resolved the related dependency security alerts and verified the frontend checks.

- **Reviewed teammates' PRs:**
  - [#661](https://github.com/B-A-D-R-SL/iris/pull/661): asked whether notice protection should also apply when the household holder's name or date of birth changes and requested a regression test.
  - [#675](https://github.com/B-A-D-R-SL/iris/pull/675): requested that approval be disabled while a notice was being edited or saved and that existing notices load when the page opens; approved after review.

### @RyanCheung03

#### Iteration 1

- No repository activity is recorded for this iteration. Assigned to the kickoff and planning issue ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)). The team's planning work is on [[Iteration 1 – Summary]]; the October 5 minutes in [[Meeting Minutes]] don't list attendees.

#### Iteration 2

- SET-12 Listing categories and safety lists ([#403](https://github.com/B-A-D-R-SL/iris/issues/403), merged PR [#600](https://github.com/B-A-D-R-SL/iris/pull/600)):
  - Published the 16 listing categories (10 food, 6 non-food) and the 8 prohibited items in [`business-rules.md`](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md), with the seed file [`categories.yaml`](https://github.com/B-A-D-R-SL/iris/blob/main/backend/modules/categories/data/categories.yaml) that the categories module loads.
  - Removed `sort_order` from the seed to match the SET-05 schema ([#384](https://github.com/B-A-D-R-SL/iris/issues/384)), after the column names turned out to conflict with the ones in [#599](https://github.com/B-A-D-R-SL/iris/pull/599).
- Reviewed PR [#599](https://github.com/B-A-D-R-SL/iris/pull/599) (SET-05 and SET-06): requested changes on the database column names, which conflicted with the ones used for SET-12, and approved on October 18 after the fix.

#### Iteration 3

- US-12 Business applies to become a partner ([#443](https://github.com/B-A-D-R-SL/iris/issues/443), merged PR [#618](https://github.com/B-A-D-R-SL/iris/pull/618)):
  - Built the `PartnerApplication` model and migration, with database rules for one open application per email, consent, at least one category and a reason on rejection, plus the `Store.application` link for US-13 ([#445](https://github.com/B-A-D-R-SL/iris/issues/445)).
  - Added the public `POST /api/partner-applications/` endpoint, limited to 5 requests per hour per IP, with French and English field errors, a confirmation email sent after the save, and a read-only Django admin list ([#445](https://github.com/B-A-D-R-SL/iris/issues/445)).
  - Added model, service, API and admin tests for each acceptance criterion, including a concurrent duplicate-submission test ([#444](https://github.com/B-A-D-R-SL/iris/issues/444)).
- US-34 Listing safety checks ([#497](https://github.com/B-A-D-R-SL/iris/issues/497), merged PR [#624](https://github.com/B-A-D-R-SL/iris/pull/624)):
  - Built the safety rule in `listings/domain/safety.py`: a listing is refused when the "safe and allowed" box is not ticked, when its category is on the prohibited list, or when a food item has no best-before date or one before the end of pickup plus the margin from the `listing_safety` rule settings ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Connected the rule to posting with French and English error messages under each field. If the safety settings are missing or damaged, posting is blocked with "Listing safety rules need configuration." instead of letting the listing through ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Added `GET /api/store/listings/categories/` for store staff and managers, so the form only offers categories that are not prohibited ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Updated the posting form to hide prohibited categories and added a placeholder "See the list of prohibited items" link matching the wireframe ([#500](https://github.com/B-A-D-R-SL/iris/issues/500)).

#### Iteration 4

- US-14 Admin edits or deactivates a store ([#452](https://github.com/B-A-D-R-SL/iris/issues/452), merged PR [#710](https://github.com/B-A-D-R-SL/iris/pull/710)):
  - Added admin-only endpoints to list, search and filter stores, edit a store's details, and deactivate or reactivate it with a required reason. The B.A.D.R. store can't be deactivated, and repeating an action is refused ([#454](https://github.com/B-A-D-R-SL/iris/issues/454)).
  - Deactivation runs in one transaction: the store can no longer post, its listings whose pickup hasn't ended are cancelled, and their reservations become "cancelled by store" with no strike. Each household gets an email naming the quantity, listing and store. Ended pickups are left for the no-show process (US-45) ([#454](https://github.com/B-A-D-R-SL/iris/issues/454)).
  - Added the `update` and `deactivate` audit actions, plus store reactivation, so every edit, deactivation and reactivation is recorded with only the changed field names, the reason and the cancelled counts ([#454](https://github.com/B-A-D-R-SL/iris/issues/454)).
  - Built the Stores list and edit screens from Figma W7 in French and English: a weekly opening-hours grid typed in 24-hour time, "*" markers and a notice for changes not yet saved, and confirmation dialogs that show what will be cancelled ([#454](https://github.com/B-A-D-R-SL/iris/issues/454)).
  - Added service, API, role and database tests for each acceptance criterion, including that a deactivated store can't post, plus frontend tests for both screens and dialogs ([#453](https://github.com/B-A-D-R-SL/iris/issues/453)).

- US-41 Reserve a unit ([#513](https://github.com/B-A-D-R-SL/iris/issues/513), merged PR [#691](https://github.com/B-A-D-R-SL/iris/pull/691)):
  - Added the reserve endpoint for households. In one transaction it locks the household row, checks the household is approved and not expired, applies the rule limits, takes the units with a single conditional `UPDATE` so the last units can't be over-booked, and saves the reservation with a 6-character pickup code. Refusals have French and English messages ([#516](https://github.com/B-A-D-R-SL/iris/issues/516)).
  - The per-listing maximum counts everything the household already holds on that listing, and a household can have at most 3 active reservations; both limits come from the rule settings. Removed the unused pickup code length setting, since the code is always 6 characters ([#516](https://github.com/B-A-D-R-SL/iris/issues/516)).
  - Added timestamps and indexes to the `Reservation` model (migration `0002`) ([#515](https://github.com/B-A-D-R-SL/iris/issues/515)).
  - Built the Reserve button with a quantity picker, a refusal notice and a confirmation screen showing the pickup code, in French and English. Listing cards and the listing page show the per-household maximum ([#517](https://github.com/B-A-D-R-SL/iris/issues/517)).
  - Added domain, service, API and role tests for each acceptance criterion, including a concurrency test with simultaneous requests for the last units, plus frontend tests for the button, refusal messages, quantity limits and reserving from the listing page ([#514](https://github.com/B-A-D-R-SL/iris/issues/514)).

- FIX-06 Remove TODO-only scaffolding and unused code ([#632](https://github.com/B-A-D-R-SL/iris/issues/632), merged PR [#712](https://github.com/B-A-D-R-SL/iris/pull/712)):
  - Deleted 47 backend files that held only a TODO docstring, and the empty `api/`, `domain/` and `tests/` packages they left behind. Each module keeps `__init__.py`, `apps.py` and a README listing the stories that will add its files.
  - Removed unused code: the frontend health client, the unattributed create-vite icon sprite, the `@emotion/react` dependency, and two categories helpers that only tests called.
  - Split `CategoriesPage` into a hook, a table and a confirmation dialog so no function is over 50 lines, and fixed a bug where one category's reactivation finishing closed another category's open deactivation confirmation.
  - Made vulture report nothing, using an ignore list in `backend/pyproject.toml` that explains each name, and updated the reference-module guide to say a module adds its files when its story starts.
  - Added a guard test that fails on any new TODO-only file or TODO comment, plus frontend tests for refusal messages and the confirmation fix.

- FIX-16 One best-before rule for listings ([#642](https://github.com/B-A-D-R-SL/iris/issues/642), PR [#696](https://github.com/B-A-D-R-SL/iris/pull/696), merged):
  - Removed the unused copy of the food best-before rule from `categories/domain/rules.py`, so the rule now lives only in `listings/domain/safety.py`, which posting uses.
  - Moved the deleted tests into the listing safety tests and named each case (same day, exact margin, one day short, non-food), adding a case for a date before the end of pickup with a margin.
  - Updated the reference-module guide to point at the listing safety rule.

- SET-35 create-pr skill for opening pull requests ([#692](https://github.com/B-A-D-R-SL/iris/issues/692), merged PR [#693](https://github.com/B-A-D-R-SL/iris/pull/693)):
  - Built the `create-pr` agent skill (`.claude/skills/create-pr/SKILL.md`), which takes a branch to an open pull request that passes `pr-policy`. It asks every question up front (target branch, uncommitted changes, which tests, whether to confirm before pushing, tasks finished, AI level), then merges the target branch in with a merge commit, runs the chosen checks in Docker, writes the description from the PR template, and opens the PR with the assignee, milestone and Project Iris. It never rebases, force-pushes, skips hooks or merges the PR, and it stops to ask about conflicts that need a decision and about test failures.
  - Added `scripts/check_pr.py`, which runs the same `pr_policy` rules on the local branch before the pull request exists.
  - Wrote the [create-pr guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/create-pr.md) (what it asks, how it behaves, `gh` setup and the `project` scope) and added a pointer to it in `CONTRIBUTING.md`.
  - Tried it end to end on real pull requests: [#691](https://github.com/B-A-D-R-SL/iris/pull/691) (US-41) and [#696](https://github.com/B-A-D-R-SL/iris/pull/696) (FIX-16).
  - Addressed @MassPaol's and CodeRabbit's reviews: the full test run now lists what is left to CI instead of claiming to match it, lock-only dependency upgrades are no longer dropped in a merge conflict, dependency-only changes now run the backend checks, and `check_pr.py` warns when it falls back to `main`.

- Reviewed and approved [#742](https://github.com/B-A-D-R-SL/iris/pull/742) (FIX-32: README, permission matrix, workflow 6 and deleted files checked) [#741](https://github.com/B-A-D-R-SL/iris/pull/741) (FIX-33: tools table compared with the wiki, links and the `AGENTS.md` change checked) and [#744](https://github.com/B-A-D-R-SL/iris/pull/744) (FIX-34: `CONTRIBUTING.md` against the PR template and commit hook, ruleset settings; re-approved after the scope-rule fix) on November 17.

### @Reuven01

#### Iteration 1

- Participated in team discussions to clarify project requirements, covering both the software and how the team would organize the project on GitHub.
- Helped set up the project on GitHub as part of the team's initial planning and coordination ([kickoff context #591](https://github.com/B-A-D-R-SL/iris/issues/591)).

#### Iteration 2

- **SET-07 Rule settings module** ([#390](https://github.com/B-A-D-R-SL/iris/issues/390), merged PR [#601](https://github.com/B-A-D-R-SL/iris/pull/601)):
  - Implemented versioned `RuleSetVersion` records, the publication service, and effective-date lookup ([#391](https://github.com/B-A-D-R-SL/iris/issues/391)).
  - Added JSON Schema validation for the supported business-rule types ([#392](https://github.com/B-A-D-R-SL/iris/issues/392)).
  - Added repeatable default-rule seeding and tests for schemas, publication, historical lookup, and seeding ([#393](https://github.com/B-A-D-R-SL/iris/issues/393)). The PR records 40 passing tests at submission.
- Reviewed PRs [#603](https://github.com/B-A-D-R-SL/iris/pull/603) and [#606](https://github.com/B-A-D-R-SL/iris/pull/606). For US-11, contributed fixes for E.164 phone validation and read-only B.A.D.R. identity fields in Django admin ([commit 40496d7](https://github.com/B-A-D-R-SL/iris/commit/40496d7), [commit 9b4bad5](https://github.com/B-A-D-R-SL/iris/commit/9b4bad5)).

#### Iteration 3

- **US-62 Audit search API and screen** ([#550](https://github.com/B-A-D-R-SL/iris/issues/550), merged PR [#619](https://github.com/B-A-D-R-SL/iris/pull/619)):
  - Built administrator-only search by household UUID, staff UUID, and date range, with pagination.
  - Added the French/English audit screen, filter validation, loading/error/empty states, backend search tests, frontend tests, and API documentation ([commit 03ec1a0](https://github.com/B-A-D-R-SL/iris/commit/03ec1a0)).
  - Addressed integration and review findings, including store-role tests and audit migration/test-cleanup behavior. The audit model and recording service were shared work; Vladimir's contribution is documented separately.
- **US-12 Become a partner page** ([#446](https://github.com/B-A-D-R-SL/iris/issues/446), merged PR [#618](https://github.com/B-A-D-R-SL/iris/pull/618)):
  - Built the public French/English partner application form, client validation, server-error handling, and thank-you screen, integrating with Ryan's backend.
  - Added frontend tests and addressed review feedback; documented partner application rule IDs `BR-PARTNER-01/02` ([commit 61c5f76](https://github.com/B-A-D-R-SL/iris/commit/61c5f76), [commit 3a39f72](https://github.com/B-A-D-R-SL/iris/commit/3a39f72), [commit 5c5175c](https://github.com/B-A-D-R-SL/iris/commit/5c5175c)).
- **SET-31 Professional and project context documentation** ([#590](https://github.com/B-A-D-R-SL/iris/issues/590), open PR [#620](https://github.com/B-A-D-R-SL/iris/pull/620), status checked November 3, 2026):
  - Prepared five wiki-ready drafts covering risks and mitigations, societal impact, equity and diversity, economics, and legal/ethical issues.
  - Added a review/publishing guide and documented outstanding teammate reviews and stakeholder confirmations. These are drafts submitted for review; the PR does not itself publish the wiki pages.

#### Iteration 4

- US-13 Admin reviews partner applications ([#447](https://github.com/B-A-D-R-SL/iris/issues/447), [#448](https://github.com/B-A-D-R-SL/iris/issues/448), [#449](https://github.com/B-A-D-R-SL/iris/issues/449), [#451](https://github.com/B-A-D-R-SL/iris/issues/451), merged PR [#665](https://github.com/B-A-D-R-SL/iris/pull/665)), with the applications API ([#450](https://github.com/B-A-D-R-SL/iris/issues/450)) from @ammarranko's [#674](https://github.com/B-A-D-R-SL/iris/pull/674): the approval and rejection services (locked decisions, store and invitation creation, audit records, emails after commit), the review screen and a command that reissues invitation links. Tests in `test_application_decisions.py`, `test_application_recovery.py`, `test_staff_application_api.py`, `test_smtp_timeout.py` and `PartnerApplications.test.tsx`.
- FIX-09 Split the LICO loader and the Audit page; audit rule publishing ([#635](https://github.com/B-A-D-R-SL/iris/issues/635), merged PR [#658](https://github.com/B-A-D-R-SL/iris/pull/658)): an append-only `rule_published` audit record written with each rule publication. Tests in `test_rule_publication.py`, `test_seed_rules.py`, `test_audit.py` and `Audit.test.tsx`. Documented the audit log and rule publication on the wiki on November 10, 2026.
- SET-34 Apply the colour palette in the app ([#652](https://github.com/B-A-D-R-SL/iris/issues/652), [#653](https://github.com/B-A-D-R-SL/iris/issues/653), [#654](https://github.com/B-A-D-R-SL/iris/issues/654), merged PR [#671](https://github.com/B-A-D-R-SL/iris/pull/671)): colour tokens, shared status badges and contrast checks. Tests in `contrast.test.ts`, `theme.test.tsx` and `StatusBadge.test.tsx`.
- Reviewed teammates' PRs:
  - [#669](https://github.com/B-A-D-R-SL/iris/pull/669): requested changes with two inline comments (sort the listing IDs before releasing units so two concurrent suspensions can't lock rows in opposite orders; whether French words are filtered like the English ones).
  - [#657](https://github.com/B-A-D-R-SL/iris/pull/657) and [#674](https://github.com/B-A-D-R-SL/iris/pull/674): reviewed, no technical comment recorded.

### @Anthony4044

Some of Anthony's commits are authored as "Anthony Monaco" with a mistyped email address (a comma instead of the dot before "com"), so GitHub does not link them to his account. They are his; [search the repository's commits by author name](https://github.com/search?q=repo%3AB-A-D-R-SL%2Firis+author-name%3A%22Anthony+Monaco%22&type=commits) to see them.

#### Iteration 1

- Took part in the team kickoff and planning ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)).

#### Iteration 2

- SET-11 Wireframes: store, listing, reservation and partner screens ([#402](https://github.com/B-A-D-R-SL/iris/issues/402), PR [#597](https://github.com/B-A-D-R-SL/iris/pull/597)):
  - Designed the phone-first low-fidelity wireframes for the partner application, the store screens (post, edit, cancel and repost a listing, confirm a pickup) and the household reservation screens (find and reserve, cancel a reservation, pick up with the code), and exported them as PNGs to [`docs/03-design/mockups`](https://github.com/B-A-D-R-SL/iris/tree/main/docs/03-design/mockups).
  - Wrote [forms-and-fields.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md): the shared field rules, address fields, and the partner application, store and listing forms.
- Reviewed PRs [#598](https://github.com/B-A-D-R-SL/iris/pull/598) and [#600](https://github.com/B-A-D-R-SL/iris/pull/600).

#### Iteration 3

- SET-16 Design system, translations and app shell ([#407](https://github.com/B-A-D-R-SL/iris/issues/407), merged PR [#607](https://github.com/B-A-D-R-SL/iris/pull/607)):
  - Built the Iris theme from the SET-11 wireframes: grayscale look, touch-friendly 48 px buttons and 44 px inputs, and Tabler icons.
  - Added layouts for the public, household, store and staff areas with role-based navigation and redirects, plus a welcome page, a "page not found" screen and a crash screen.
  - Added the shared form fields `TextField`, `DateField`, `PostalCodeField`, `PhoneField`, `MoneyField` and `FileUpload`, with validation messages in French and English that switch language instantly.
  - Added loading, empty and error states, and made the app installable on a phone with a web app manifest and icons.
  - Wrote the [design system guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/design-system.md) and added 158 Vitest tests (94.3% coverage), including axe accessibility checks and tests of every role's menu and redirects.
  - Fixed the CodeRabbit review findings and upgraded `filelock` so `pip-audit` passes.
- US-33 Post a listing ([#491](https://github.com/B-A-D-R-SL/iris/issues/491), merged PR [#611](https://github.com/B-A-D-R-SL/iris/pull/611)), paired with @markantoun0, who built the posting service and API ([#494](https://github.com/B-A-D-R-SL/iris/issues/494)):
  - Listing model ([#493](https://github.com/B-A-D-R-SL/iris/issues/493)): built the `Listing` model with database rules for quantity and the pickup window, the migration, and factories and tests for listings and categories.
  - Posting form ([#495](https://github.com/B-A-D-R-SL/iris/issues/495)): built the one-screen, phone-first form at `/store/listings/new` from the SET-11 wireframe, with sensible defaults, a bottom-sheet category picker, − / + quantity buttons, day chips, a best-before date only for food, and an error summary. It works in French and English and has component and form-rule tests.
  - Time-to-post check ([#496](https://github.com/B-A-D-R-SL/iris/issues/496)): wrote the [study protocol](https://github.com/B-A-D-R-SL/iris/blob/main/docs/usability/time-to-post.md) and built a preview API and timing scripts in `frontend/scripts/usability/` with unit tests. Ran the study with three participants and recorded their times on the issue.
  - Opened the US-33 pull request and answered the review comments.
- Reviewed PRs [#608](https://github.com/B-A-D-R-SL/iris/pull/608) and [#617](https://github.com/B-A-D-R-SL/iris/pull/617).

#### Iteration 4

- US-36 Browse listings ([#504](https://github.com/B-A-D-R-SL/iris/issues/504)):
  - Browse API ([#506](https://github.com/B-A-D-R-SL/iris/issues/506), merged PR [#659](https://github.com/B-A-D-R-SL/iris/pull/659)): added `GET /api/listings/` with today, category and store filters. One query decides what an approved household can see (published, units left, pickup not ended), sorted by pickup start, 20 per page. Signed-out visitors get 401; other roles and households that aren't approved get 403. Tests cover "today" in Montréal time across both daylight-saving changes, sold-out and just-ended listings, and every filter.
  - Browse and detail screens ([#507](https://github.com/B-A-D-R-SL/iris/issues/507)) and their unit tests ([#505](https://github.com/B-A-D-R-SL/iris/issues/505)), merged PR [#685](https://github.com/B-A-D-R-SL/iris/pull/685): built `/listings` with « Aujourd'hui », « Catégorie » and « Commerce » filter chips kept in the page address, listing cards (photo, store, pickup window, units left, best-before) and « Afficher plus d'offres ». Built `/listings/:id`, which also works from a direct link. Added 33 tests with axe accessibility checks on each state.
  - Fixed the CodeRabbit findings and the reviewer's note on the detail photo's size.
- FIX-12 Split the listing posting screen and log posting failures ([#638](https://github.com/B-A-D-R-SL/iris/issues/638), merged PR [#689](https://github.com/B-A-D-R-SL/iris/pull/689)):
  - Split the 244-line posting form into a `useNewListingMutation` hook and section components, and split `CategoryPicker`, `FileUpload`, `IntegerField` and `TextField`, so every component is 50 lines or fewer. The existing tests, axe checks included, pass unchanged.
  - Added the `listing_post_failed` log event, which records the status code only (no personal data), with tests.
  - Fixed two review findings: a refused post that names no field now shows a message, and a 201 whose answer can't be read keeps its status code in the log.
- FIX-13 App shell: routes per area, frontend layer rule, no placeholder routes ([#639](https://github.com/B-A-D-R-SL/iris/issues/639), merged PR [#695](https://github.com/B-A-D-R-SL/iris/pull/695)):
  - Moved the routes into one module per area, removed the placeholder routes and their tabs, and moved the signed-in user, roles and `AppBar` into `shared`.
  - Wrote the layer rule (app, then areas, then features, then shared; never upward) in the [design system guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/design-system.md) and enforced it with ESLint, dynamic `import()` included.
  - Turned on ESLint's 50-line and complexity-15 limits for `frontend/src`, holding files already over the limit at their current size until they're split.
  - Built the role groups from the generated API `Role` type, and made the phone and postal-code checks ignore case and spacing, like the backend.
  - Added tests that run ESLint on sample code to prove the rules fire.
- Release 1 presentation: prepared the UX and mockups slide and the economics evaluation slide, with their speaker scripts.
- Reviewed PRs [#676](https://github.com/B-A-D-R-SL/iris/pull/676), [#678](https://github.com/B-A-D-R-SL/iris/pull/678), [#681](https://github.com/B-A-D-R-SL/iris/pull/681), [#684](https://github.com/B-A-D-R-SL/iris/pull/684), [#696](https://github.com/B-A-D-R-SL/iris/pull/696) and [#724](https://github.com/B-A-D-R-SL/iris/pull/724).



---
### @DaniK1001

#### Iteration 1

- Contributed to the project kickoff and foundational planning, collaborating with stakeholders and teammates to clarify requirements, establish technical direction, organize the initial backlog, and align development priorities for Release 1 ([#591](https://github.com/B-A-D-R-SL/iris/issues/591)).
- Helped establish consistent GitHub project management practices by creating and refining issue templates for bug reports, feature requests, and user stories, making requirements and follow-up work easier to track ([commit e400991](https://github.com/B-A-D-R-SL/iris/commit/e40099164beea8e93680eb0f9f01999fdeb3d493), [commit 014ab97](https://github.com/B-A-D-R-SL/iris/commit/014ab97a4de26943a9edba47427d9a73fb61d710)).
- Added the project's MIT license to clarify terms for reuse and distribution ([commit 95444f1](https://github.com/B-A-D-R-SL/iris/commit/95444f187da172cfd2f61c4887d78fba22c8ff01)).

#### Iteration 2

- **SET-01 — Full-stack project foundation and local development environment** ([#373](https://github.com/B-A-D-R-SL/iris/issues/373), merged PR [#593](https://github.com/B-A-D-R-SL/iris/pull/593)):
  - Established the Django 6.1 / Python 3.13 backend with PostgreSQL, REST API tooling, authentication configuration, environment-specific settings, health checks, and automated linting, typing, and testing ([#374](https://github.com/B-A-D-R-SL/iris/issues/374)).
  - Bootstrapped the React 19 / TypeScript frontend using Vite, Mantine, React Router, and TanStack Query; implemented French-first internationalization, English switching, and a working backend-connectivity page ([#375](https://github.com/B-A-D-R-SL/iris/issues/375)).
  - Delivered a reproducible Docker-based development stack integrating the frontend, backend, PostgreSQL 17, Azurite, and Mailpit, with administrator provisioning, email-testing support, and setup/troubleshooting documentation ([#376](https://github.com/B-A-D-R-SL/iris/issues/376)).
  - Introduced structured JSON logging and request IDs to support consistent observability and troubleshooting as the application grows.
  - Verified the foundation with backend and frontend tests, type checks, formatting/lint checks, service startup, database migrations, and local integration checks. **Impact:** Provided the common development baseline that enabled feature teams to build on a consistent stack rather than independently configuring their own environments.
- **Code review and quality assurance:** Reviewed PRs [#592](https://github.com/B-A-D-R-SL/iris/pull/592), [#594](https://github.com/B-A-D-R-SL/iris/pull/594), and [#605](https://github.com/B-A-D-R-SL/iris/pull/605). Raised actionable concerns around mock-data acceptance criteria and AI-source declarations, and approved changes after review as appropriate.

#### Iteration 3

- **SET-14 — Modular architecture and enforceable dependency boundaries** ([#405](https://github.com/B-A-D-R-SL/iris/issues/405), merged PR [#608](https://github.com/B-A-D-R-SL/iris/pull/608)):
  - Established a consistent structure across **15 Django modules**, separating APIs, domain rules, services, queries, models, background tasks, and tests.
  - Introduced Import Linter contracts enforcing adapter isolation, explicitly allowed inter-module dependencies, and framework-independent domain logic; integrated these checks with the existing CI workflow.
  - Documented module ownership, public interfaces, dependency rules, and integration expectations to give contributors a clear implementation pattern.
  - **Impact:** Turned architectural conventions into automatically checked rules, reducing the risk of tightly coupled features and regressions as parallel development accelerates.
- **SET-01 — End-to-end Categories reference module** ([#377](https://github.com/B-A-D-R-SL/iris/issues/377), merged PR [#608](https://github.com/B-A-D-R-SL/iris/pull/608)):
  - Implemented the Categories model, pure domain validation, transactional services, read queries, and public `GET /api/categories/` endpoint.
  - Built a bilingual React categories page with loading, empty, and error states; implemented repeatable seeding of **16 approved categories**, preserving existing records and administrator changes.
  - Added layer-specific tests and a detailed [reference-module guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/reference-module.md) to help other teams follow the same architecture. PR #608 reported **91 passing backend tests**, **86.86% overall coverage**, and **three enforced import contracts with zero violations** at verification.
  - **Impact:** Delivered both a functional feature and a reusable full-stack example for subsequent modules.
- **US-16 — Explainable and auditable eligibility engine** ([#457](https://github.com/B-A-D-R-SL/iris/issues/457), merged PR [#621](https://github.com/B-A-D-R-SL/iris/pull/621)):
  - Designed and implemented deterministic eligibility calculations based on official Statistics Canada LICO thresholds, using integer-cent arithmetic, adult income totals, and correct household-size handling ([#459](https://github.com/B-A-D-R-SL/iris/issues/459)).
  - Built the transactional decision service and **immutable eligibility decision records**, retaining the decision inputs, threshold, rule version, outcome, and authorization context for accountability and later review ([#460](https://github.com/B-A-D-R-SL/iris/issues/460)).
  - Covered income-threshold boundaries, historical rule versions, evidence validation, persistence, and access control through automated tests. PR #621 reported **75 eligibility tests**, **100% domain coverage**, and passing checks for all **21 mandatory threshold-boundary cases**.
  - Identified and documented integration dependencies with the shared audit log and the later income-notice/household approval workflows, without claiming those follow-up integrations were complete.
  - **Impact:** Established a repeatable, testable basis for eligibility decisions in a sensitive workflow where calculation mistakes could directly affect access to assistance.
- **Cross-team reviews and integration coordination:**
  - Reviewed PRs [#611](https://github.com/B-A-D-R-SL/iris/pull/611), [#612](https://github.com/B-A-D-R-SL/iris/pull/612), and [#617](https://github.com/B-A-D-R-SL/iris/pull/617), examining listing permissions and validation, AI document-reading safeguards and Canadian data-residency considerations, and seed-data reliability.
  - Raised concrete questions on provider-region restrictions and extraction confidence in PR [#612](https://github.com/B-A-D-R-SL/iris/pull/612), helping surface privacy and accuracy considerations before integration.
  - Coordinated the eligibility-to-audit handoff through PR [#619](https://github.com/B-A-D-R-SL/iris/pull/619), calling attention to audit-event requirements and the representation of automatic decisions without exposing sensitive income information.


#### Iteration 4

- **FIX-03 — Eligibility service refactoring and safe decision logging** ([#629](https://github.com/B-A-D-R-SL/iris/issues/629), merged PR [#687](https://github.com/B-A-D-R-SL/iris/pull/687)):
  - Split evidence validation and authorization checks into focused helpers, reducing the main decision function to 37 lines while preserving the eligibility rules and immutable decision history.
  - Added structured logging after a decision's transaction commits. Events contain only decision and household identifiers, the outcome and the LICO rule version; personal information and income values stay out of logs.
  - Added tests for successful decisions, invalid evidence, failed saves, transaction rollback and privacy filtering. The focused suite passed 114 tests.
  - Updated the eligibility and observability documentation and recorded the AI-assisted work.

- **FIX-05 — Request and email failure diagnostics** ([#631](https://github.com/B-A-D-R-SL/iris/issues/631), merged PR [#688](https://github.com/B-A-D-R-SL/iris/pull/688)):
  - Added sanitized exception types and registered reason codes to failure logs, making HTTP and email failures easier to diagnose without recording exception messages, tracebacks or personal data.
  - Made SMTP transport failures produce a structured event and a consistent `MailerError`, keeping recipients, subjects and message bodies out of logs.
  - Changed expected signed-out session checks to INFO while retaining WARNING and ERROR for other failures.
  - Added regression tests for Django errors, session logging, SMTP failures and privacy filtering. The focused suite passed 97 tests with 98.77% observability/mailer coverage.

- **FIX-08 — Household access and eligibility audit integration** ([#634](https://github.com/B-A-D-R-SL/iris/issues/634), merged PR [#701](https://github.com/B-A-D-R-SL/iris/pull/701)):
  - Connected walk-in creation, detail reads, edits and submission to the central audit log. Mutations and audit writes share a transaction, and detail reads refuse disclosure if auditing fails.
  - Added audit events for eligibility decisions, retaining only the decision identifier, outcome and rule version. Automatic decisions use a system actor; staff decisions retain the actual staff actor.
  - Added database constraints and reversible migrations that preserve existing audit history, plus French/English audit labels.
  - Disabled caching and automatic retries/refetches for household detail reads while retaining manual retry. Added backend and frontend tests for rollback, actor consistency, migrations and audit display.

- **SET-17 — Staging release packaging and Azure deployment workflow** ([#408](https://github.com/B-A-D-R-SL/iris/issues/408), merged PR [#700](https://github.com/B-A-D-R-SL/iris/pull/700)):
  - Built a release Docker image containing the React application, Django/Gunicorn and a supervised background worker, with pinned dependencies and a non-root runtime user.
  - Added release-image CI checks, database preparation, readiness checks and deployment smoke checks that verify the expected revision, frontend routes and static assets.
  - Implemented a CI-gated GitHub Actions deployment workflow using Azure OIDC and exact image digests, with explicit activation and budget checks.
  - Wrote staging setup, cost-control, operations and rollback guidance, and addressed review findings on deployment security, startup recovery and smoke-check deadlines.
  - **Status:** Release packaging and deployment automation are merged and locally verified. Live Azure provisioning, activation and operational verification remain pending.

- **Cross-team reviews and integration coordination:**
  - Reviewed mock-notice refactoring, design exports and dependency fixes in PRs [#667](https://github.com/B-A-D-R-SL/iris/pull/667), [#668](https://github.com/B-A-D-R-SL/iris/pull/668) and [#672](https://github.com/B-A-D-R-SL/iris/pull/672).
  - Reviewed production configuration and API access in PR [#683](https://github.com/B-A-D-R-SL/iris/pull/683), requesting changes before approving.
  - Reviewed shared contact validation in PR [#702](https://github.com/B-A-D-R-SL/iris/pull/702) and independently ran all 42 normalization cases successfully.
  - Reviewed household notice auditing and consent enforcement in PRs [#715](https://github.com/B-A-D-R-SL/iris/pull/715) and [#716](https://github.com/B-A-D-R-SL/iris/pull/716).
  - Reviewed Release 1 documentation in PR [#722](https://github.com/B-A-D-R-SL/iris/pull/722), highlighting the required release record and outstanding pre-merge checks.

### @ammarranko

#### Commits under another git identity

Three commits show the author **AIEM Kiosk** (`gsuite@aiemont.com`) instead of @ammarranko. They are mine, made under an old git identity:

| Where | Commit | Date | What it did |
| --- | --- | --- | --- |
| Repository | [`de778f9`](https://github.com/B-A-D-R-SL/iris/commit/de778f900b64cded6d335e6b4300302ee1326f4a) "initial setup" | October 7, 2026 | Created the first documentation structure: the project overview (`docs/01-project/overview.md`), how we work (`docs/05-process/how-we-work.md`) and the meeting notes template, with empty starting files for the contributing guide, the AI usage record and the pull request and issue templates |
| Wiki | [`1bff9da`](https://github.com/B-A-D-R-SL/iris/wiki/Iteration-4-%E2%80%93-AI-Usage/1bff9da8b367a77df334dfa778d2084bfb814182) | November 15, 2026 | Added the FIX-25 entry to [[Iteration 4 – AI Usage]] |
| Wiki | [`cde9e09`](https://github.com/B-A-D-R-SL/iris/wiki/Iteration-4-%E2%80%93-AI-Usage/cde9e09ee8597daf3f5206b3c8a26e4fa7c53fca) | November 15, 2026 | Added the CodeRabbit correction to the same FIX-25 entry |

#### Iteration 1

- **Stakeholder relationship with B.A.D.R.** ([kickoff #591](https://github.com/B-A-D-R-SL/iris/issues/591)):
  - Made the first contact with B.A.D.R. and was the team's main point of contact with the nonprofit and its General Coordinator, Nadia Misraoui, who became the project's Product Owner (see [[Stakeholder]]).
  - Secured B.A.D.R. as the project's stakeholder and sponsor.
  - Led the requirements gathering with B.A.D.R. and analysed their needs with the team to define the project scope.
  - Handled the paperwork: the Stakeholder Responsibilities and Liability Limitation form and the Sponsorship Acknowledgement form, signed and submitted to Dr. Morales, who approved the project on September 28, 2026.
- **Team organization and planning:**
  - Ran the team meetings in which we discussed the requirements, the project structure and the project goals.
  - Defined the team rules, the roles and the way of working with the team (see [[Rules]] and [how we work](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/how-we-work.md)). The first version of how we work and the project overview is in commit [`de778f9`](https://github.com/B-A-D-R-SL/iris/commit/de778f900b64cded6d335e6b4300302ee1326f4a), authored as AIEM Kiosk (see [Commits under another git identity](#commits-under-another-git-identity)).
  - Planned the releases and iterations with the team (see [[Release Strategy]]).
- **Project organization and setup:**
  - SET-03 Project board and repository settings ([#382](https://github.com/B-A-D-R-SL/iris/issues/382)): set up the [Project Iris board](https://github.com/orgs/B-A-D-R-SL/projects/1), the epic, user-story and task labels, and one milestone per iteration.
  - Organized the backlog into epics, user stories and tasks, and wrote the scripts that created the project on GitHub.
  - Managed the GitHub organization and gave every team member access to the repository and the board (see [[Repository Access]]).
  - SET-04 Planning documents and Iteration 1 submission ([#383](https://github.com/B-A-D-R-SL/iris/issues/383)).

#### Iteration 2

- **SET-02 CI workflow and branch protection** ([#378](https://github.com/B-A-D-R-SL/iris/issues/378), merged PR [#598](https://github.com/B-A-D-R-SL/iris/pull/598)):
  - Back-end CI job ([#379](https://github.com/B-A-D-R-SL/iris/issues/379)): Ruff, mypy, import-linter, missing-migration check, pytest on PostgreSQL 17 with a 70% coverage minimum, and pip-audit.
  - Front-end CI job ([#380](https://github.com/B-A-D-R-SL/iris/issues/380)): ESLint, Prettier, TypeScript, Vitest with coverage, production build, and an audit that fails on high and critical vulnerabilities.
  - Fixed the first CI run and hardened the workflow, including not keeping the checkout token in CI.
  - Branch protection on `main` ([#381](https://github.com/B-A-D-R-SL/iris/issues/381)): pull request, green CI and one approval required; force pushes blocked. Opened a test pull request ([#602](https://github.com/B-A-D-R-SL/iris/pull/602)) with a deliberate lint error to check that a red CI blocks the merge.
  - Ran every step locally and checked that each one fails when it should (lint error, failing test, coverage under the minimum, TypeScript error).
- Took part in the architecture and design discussions for Release 1.
- **Pull requests and reviews:**
  - Opened [#598](https://github.com/B-A-D-R-SL/iris/pull/598) (CI workflow) and answered CodeRabbit's requested changes until it approved; @Anthony4044 approved it, and I merged it.
  - Opened the test pull request [#602](https://github.com/B-A-D-R-SL/iris/pull/602) for branch protection, closed once the merge block was confirmed.
  - On [#605](https://github.com/B-A-D-R-SL/iris/pull/605) (SonarQube Cloud, @VladShteren), found why the new check was failing and fixed it as a repository admin: added the SonarQube organization, project key and token, switched SonarQube Cloud to CI-based analysis, and re-ran CI to confirm the coverage reached SonarQube so the pull request could be merged.

#### Iteration 3

- **US-17 Walk-in registration: household and members** ([#461](https://github.com/B-A-D-R-SL/iris/issues/461), merged PR [#622](https://github.com/B-A-D-R-SL/iris/pull/622)), with Danial, who built the backend models and API:
  - Built the four-step walk-in screens (holder, address, members, review) in French and English, with the draft saved at every step and resumed at the first step still missing information ([#465](https://github.com/B-A-D-R-SL/iris/issues/465)).
  - Wrote the tests ([#462](https://github.com/B-A-D-R-SL/iris/issues/462)): one or more per acceptance criterion, role checks on the API and the screen, an accessibility check, and the migration upgrade and rollback; 49 frontend tests for walk-in.
  - Added the data-processing consent, stored with its time and text version.
  - Resolved the households migration conflict with the SET-18 seed data, as agreed on [#461](https://github.com/B-A-D-R-SL/iris/issues/461) with @DaniK1001 and @Lemonada10, and fixed a PostgreSQL error the migration test found.
  - Updated the schema, ERD, API and architecture documentation.
- **US-35 Admin manages categories** ([#501](https://github.com/B-A-D-R-SL/iris/issues/501), merged PR [#649](https://github.com/B-A-D-R-SL/iris/pull/649)):
  - Built the admin category API and the management screen ([#503](https://github.com/B-A-D-R-SL/iris/issues/503)): add, rename, change the food flag and default value, deactivate and reactivate, with no delete so listings keep their history.
  - Wrote the tests ([#502](https://github.com/B-A-D-R-SL/iris/issues/502)), taken over from Ryan: 37 API tests, 3 listing tests and 31 frontend tests.
  - Fixed the four issues found by CodeRabbit, each with a regression test, and added the category rule IDs BR-CAT-001 to BR-CAT-003 to the business rules.
- **Stakeholder check-in** on November 2, 2026, in person with Nadia Misraoui ([[Iteration 3 – Stakeholder Review]]):
  - Presented the team's progress and the main user flows, and collected her feedback.
  - Received $1,000 in gift cards from B.A.D.R. ($100 per team member) to help fund the team's AI tools (see [[Budget]]).
  - Planned the official review and sign-off with the whole team for the following week.
- Wrote the [[Iteration 3 – Unit Testing]] and [[Iteration 3 – Test Code Coverage]] wiki pages.
- **Pull requests and reviews:**
  - Opened [#622](https://github.com/B-A-D-R-SL/iris/pull/622) (US-17) and answered CodeRabbit's review (27 comments, with 13 replies explaining the fixes or the decisions); approved by @MassPaol and CodeRabbit, and merged.
  - Opened [#649](https://github.com/B-A-D-R-SL/iris/pull/649) (US-35), checked each CodeRabbit finding against the code, fixed the four that were valid, and asked for a new review.
  - Reviewed [#621](https://github.com/B-A-D-R-SL/iris/pull/621) (US-16 eligibility engine, @DaniK1001): requested a change to the test data so it matches the new walk-in channel value from US-17, then approved.
  - Reviewed [#612](https://github.com/B-A-D-R-SL/iris/pull/612) (SET-19 AI reading spike, @MassPaol): approved, and suggested keeping ADR 0005 as Proposed until B.A.D.R.'s privacy officer answers the open Law 25 questions.

#### Iteration 4

- **Team coordination:**
  - Created the [Iteration 4 tracker #656](https://github.com/B-A-D-R-SL/iris/issues/656) on November 6: every member's tasks with a merge date, the order in which tasks block each other (⛔), and the PR links, with the iteration deadlines (features by November 13, all code by November 14, documentation by November 15). Kept it up to date through the iteration (18 of its 89 edits) and followed up with members whose tasks blocked others.
  - Co-organized the team meetings of the iteration, including [November 10](Meeting-Minutes#november-10-2026), where the coding deadline, the documentation phase and the sponsor sign-off were planned; took the end-to-end testing with @VladShteren.
- **Point of contact with B.A.D.R.:**
  - Organized and attended the [November 11 review meeting](Meeting-Minutes#november-11-2026) with B.A.D.R.: showed the application and brought back its feedback (visual design, SMS notifications, the City of Montréal and City of Saint-Léonard acknowledgements) ([[Iteration 4 – Stakeholder Review]]).
  - Helped B.A.D.R. with its Microsoft nonprofit Azure grant: after Microsoft refused the validation four times, opened a second support case with B.A.D.R. on November 14 ([[Deployment Plan]]).
  - On November 17, collected B.A.D.R.'s answers for the professional and context pages (privacy officer, food safety, languages, newcomers without a notice of assessment, jobs, outage fallback, maintenance after the course) and its approval of the draft pages (SET-31 below).
- US-18 Walk-in registration: notices and approval ([#466](https://github.com/B-A-D-R-SL/iris/issues/466), [#470](https://github.com/B-A-D-R-SL/iris/issues/470), merged PRs [#675](https://github.com/B-A-D-R-SL/iris/pull/675) and [#698](https://github.com/B-A-D-R-SL/iris/pull/698)), with @MassPaol and @VladShteren: the Notices screen and the approve endpoint, then the merge into `main` with submission before approval. Tests in `Notices.test.tsx`, `noticeForm.test.ts` and `test_walk_in_approve_api.py`.
- US-13 Admin reviews partner applications: the applications API ([#450](https://github.com/B-A-D-R-SL/iris/issues/450), merged PR [#674](https://github.com/B-A-D-R-SL/iris/pull/674)). Tests in `test_staff_application_api.py`.
- FIX-07 Test that every endpoint denies access by default ([#633](https://github.com/B-A-D-R-SL/iris/issues/633), merged PR [#673](https://github.com/B-A-D-R-SL/iris/pull/673)): `backend/tests/test_endpoint_access.py` walks the URL resolver and checks anonymous and per-role access.
- FIX-17 CI security gates: deploy check, secret scanning and a ZAP baseline ([#643](https://github.com/B-A-D-R-SL/iris/issues/643), merged PR [#676](https://github.com/B-A-D-R-SL/iris/pull/676)). Tests in `test_zap_gate.py` and `test_ci_scan_settings.py`.
- FIX-25 Keep dependency alerts from piling up: Dependabot and audits for every project ([#616](https://github.com/B-A-D-R-SL/iris/issues/616), merged PR [#724](https://github.com/B-A-D-R-SL/iris/pull/724)). Test in `test_dependency_coverage.py`. Wrote its entry in [[Iteration 4 – AI Usage]] in wiki commits [`1bff9da`](https://github.com/B-A-D-R-SL/iris/wiki/Iteration-4-%E2%80%93-AI-Usage/1bff9da8b367a77df334dfa778d2084bfb814182) and [`cde9e09`](https://github.com/B-A-D-R-SL/iris/wiki/Iteration-4-%E2%80%93-AI-Usage/cde9e09ee8597daf3f5206b3c8a26e4fa7c53fca), authored as AIEM Kiosk (see [Commits under another git identity](#commits-under-another-git-identity)).
- **SET-17 Azure staging environment and deploy workflow** ([#408](https://github.com/B-A-D-R-SL/iris/issues/408), merged PR [#700](https://github.com/B-A-D-R-SL/iris/pull/700), with @DaniK1001, who wrote the deploy workflow):
  - Set up the staging subscription (Azure for Students, as owner): the `iris-staging` resource group, the Key Vault (RBAC model) holding the email connection string, the email service with its data in Canada and a verified Azure-managed domain, and a 60 USD monthly budget with alerts at 50, 80 and 100%.
  - Gave @DaniK1001 and @leonlolleonlol least-privilege access (Contributor on the resource group, read-only on secrets).
  - Tried to create the PostgreSQL server in both regions the student and Concordia policies allow, and recorded why it failed.
  - Three commits on #700 documenting the setup, the region policies and the remaining steps ([azure-staging.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md)); posted the [activation status](https://github.com/B-A-D-R-SL/iris/pull/700#issuecomment-6887009431) and approved the PR once the documentation matched.
  - Updated the deployment status on the wiki on November 17 ([[Deployment Plan]], new [[Deployment Records]] page, [[Budget]], [[Cloud Cost Estimation]]).
- **SET-31 Professional and context wiki pages** ([#590](https://github.com/B-A-D-R-SL/iris/issues/590)), building on @Reuven01's drafts in PR [#620](https://github.com/B-A-D-R-SL/iris/pull/620):
  - Found why #620 could not be merged: it conflicted with `main` on `AI_USAGE.md` and `docs/README.md` and would fail the pull request policy check. Published the pages directly in the wiki instead, where the team keeps them.
  - Merged the two versions: kept the newer facts from the live wiki pages (risk evidence, the category values, the [[Budget]] cost estimate) and the drafts' extra content (concurrent-reservation, hosting-cost and handover risks, the societal impact table, the equity commitments and the Law 25 sections).
  - Expanded them to cover what the course asks: the risk that would kill Iris and how we attacked it first, with links to the code and tests; jobs, environment and discrimination; how Iris creates value without making money; the outage fallback; and the real status of priority tiers and strikes. Checked each claim against the code.
  - Prepared the questions for B.A.D.R., went through them with the sponsor on November 17 and wrote the answers into the pages: the privacy officer, shared food-safety responsibility and pickup instructions, category values reviewed each year for inflation, the most spoken languages, newcomers without a notice of assessment, jobs, the outage fallback and maintenance after the course. B.A.D.R. (Nadia Misraoui) approved the draft pages.
  - Published [[Risks]], [[Societal Impact]] (new), [[Diversity Statement]] (new; the sidebar linked to a missing page), [[Economic Impact]] and [[Legal & Ethical Issues]], and added Societal Impact to the sidebar (wiki history, November 17).
- Opened the Release 1 learning issue [#682](https://github.com/B-A-D-R-SL/iris/issues/682): `[LLL] [Architecture: Staging deployment - Key Vault runtime secrets] Spike - Keyless secret access with Azure Managed Identity and Key Vault references`.
- Reviewed teammates' PRs:
  - [#671](https://github.com/B-A-D-R-SL/iris/pull/671): hover states broken in places, a list of the screens the global theme touches, and the household status labels now duplicated; approved after the fixes.
  - [#697](https://github.com/B-A-D-R-SL/iris/pull/697): three inline comments (transaction rollback, household reason, allauth templates) and a check of the email templates and mail settings; approved after the fixes.
  - [#712](https://github.com/B-A-D-R-SL/iris/pull/712): checked against the Code Quality Rubric: ran vulture with and without the ignore list (20 findings against 0), confirmed the guard test and the TODO search; approved after the changes.
  - [#659](https://github.com/B-A-D-R-SL/iris/pull/659): approved after checking the access controls, filtering, pagination and tests.
  - [#650](https://github.com/B-A-D-R-SL/iris/pull/650), [#660](https://github.com/B-A-D-R-SL/iris/pull/660), [#700](https://github.com/B-A-D-R-SL/iris/pull/700), [#715](https://github.com/B-A-D-R-SL/iris/pull/715) and [#716](https://github.com/B-A-D-R-SL/iris/pull/716): also reviewed.


## Release 2

### @VladShteren

#### Iteration 5

- **FIX-27 Correct walk-in member details after recording a notice** ([#666](https://github.com/B-A-D-R-SL/iris/issues/666), merged PR [#799](https://github.com/B-A-D-R-SL/iris/pull/799))
  - Enabled staff to correct another adult household member’s name or date of birth while keeping the original notice attached.
  - Fixed repeated draft saves so the form keeps member IDs, and added tests for member edits and notice preservation.
  - Verified the edit flow in Chrome, split the walk-in form after CodeRabbit’s review, and clarified the English and French error messages after Anthony’s review.

#### Iteration 6

- **US-27 Status and expiry on the home screen** ([#482](https://github.com/B-A-D-R-SL/iris/issues/482), tests [#761](https://github.com/B-A-D-R-SL/iris/issues/761), merged PR [#827](https://github.com/B-A-D-R-SL/iris/pull/827))
  - Added a bilingual household Home screen showing file status, expiry date, and days left.
  - Added a renewal banner and automatic refresh at Montréal midnight or file expiry. After Reuven’s review, added refresh when a scheduled renewal rule takes effect.
  - Added the file status API and tested file ownership, account changes, the renewal threshold, and French and English display.

### @Lemonada10

#### Iteration 5

- **T-08.59.1 Email privacy regression tests** (US-59 [#543](https://github.com/B-A-D-R-SL/iris/issues/543), task [#757](https://github.com/B-A-D-R-SL/iris/issues/757), merged PR [#802](https://github.com/B-A-D-R-SL/iris/pull/802)):
  - Added regression tests checking that notification templates reject sensitive context fields, including income, score, tier, notice values and date of birth.
  - Checked sign-in guidance and corrected the French digest wording.
  - Verified the privacy and rendering tests: 385 passed. Existing staff-written reasons remain outside the sensitive-field guarantee.

#### Iteration 6

- **T-04.28.1 Household expiry reservation tests** (US-28 [#483](https://github.com/B-A-D-R-SL/iris/issues/483), task [#762](https://github.com/B-A-D-R-SL/iris/issues/762), merged PR [#835](https://github.com/B-A-D-R-SL/iris/pull/835)):
  - Added 16 API/database regression cases for expiry boundaries, missing expiry dates, and renewal-needed or suspended households.
  - Verified that refused reservations preserve existing records, stock counts and household history, while keeping other households’ records private.
  - Ran backend and frontend validation, including coverage, lint, type checks and the frontend build.
  - This contribution covers the existing reservation guards and history behavior; it does not implement the nightly 02:00 status-update job.


### @Anthony4044

#### Iteration 5

- **US-48 Pickup history** ([#527](https://github.com/B-A-D-R-SL/iris/issues/527), tests [#754](https://github.com/B-A-D-R-SL/iris/issues/754), merged PR [#801](https://github.com/B-A-D-R-SL/iris/pull/801)):
  - Added `GET /api/reservations/me/`: a household sees only its own reservations, 20 a page, with upcoming ones first and their pickup codes.
  - Built the « Mes réservations » screen and its tab, in French and English: upcoming reservations, then the history with date, store, item, quantity and status, plus an empty state and "show more".
  - Tested every role, every file and reservation status, paging, the end of the pickup window, and accessibility with axe.
  - Fixed problems found during review: pages stay stable, all upcoming reservations are counted, and loaded reservations stay on screen when the next page fails.
- Reviewed PRs [#799](https://github.com/B-A-D-R-SL/iris/pull/799), [#802](https://github.com/B-A-D-R-SL/iris/pull/802) and [#805](https://github.com/B-A-D-R-SL/iris/pull/805).

#### Iteration 6

- **US-42 QR code and confirmation email** ([#518](https://github.com/B-A-D-R-SL/iris/issues/518), tests [#763](https://github.com/B-A-D-R-SL/iris/issues/763), merged PR [#829](https://github.com/B-A-D-R-SL/iris/pull/829)):
  - Added « Afficher le code QR » to the « C'est réservé! » screen and to each upcoming reservation in « Mes réservations ». The QR encodes `IRIS:<reservation id>:<code>`, and the store's scan screen reads the code from it.
  - Added a bilingual confirmation email after each reservation: item and quantity, store name and address, pickup window in Montréal time, and pickup code, with no personal details. It is sent only if the reservation is saved.
  - Tested the full path from the reservation API to the delivered email, every role that can't reserve, and the QR by decoding the drawn image.
  - After CodeRabbit's review, made pickup times clear on the night the clocks go back, when 1 h to 2 h happens twice (« 1 h 30 HAE » or « 1 h 30 HNE »).

### @markantoun0

#### Iteration 5

- **US-73 Plain-language privacy page** ([#566](https://github.com/B-A-D-R-SL/iris/issues/566), PR [#805](https://github.com/B-A-D-R-SL/iris/pull/805))
  - Implemented the bilingual privacy page in French and English and made it accessible from both public entry points.
  - Added tests covering language switching, contact links, public access, and session verification failures.
  - Clarified the French wording regarding AI notice processing and updated the privacy contact information after confirming it with Ammar.
  - Verified that all 1,100 frontend tests passed, achieving 100% line coverage for the privacy page and its route.

#### Iteration 6

- **US-46 Close reservations when the window ends** ([#525](https://github.com/B-A-D-R-SL/iris/issues/525), merged PR [#832](https://github.com/B-A-D-R-SL/iris/pull/832))
  - Implemented a background job that runs every 15 minutes to mark overdue reservations as no-shows and close expired listings.
  - Added unit and integration tests ([#765](https://github.com/B-A-D-R-SL/iris/issues/765)) covering pickup deadlines, concurrent confirmations, rollback, retries, and queue cleanup.
  - Improved job processing after review by limiting batch sizes, handling locked rows, and removing completed jobs older than seven days.
  - Verified that 1,194 tests passed and achieved 90.2% coverage on new code, passing the SonarQube quality gate.

- Reviewed and approved PR [#839](https://github.com/B-A-D-R-SL/iris/pull/839), covering automatic household file expiry, reservation restrictions, and history preservation.

### @MassPaol

#### Iteration 5

- US-93 Link a walk-in household to its Iris account ([#704](https://github.com/B-A-D-R-SL/iris/issues/704), merged PR [#798](https://github.com/B-A-D-R-SL/iris/pull/798)), so that an approved walk-in household can browse and reserve by itself:
  - Link on acceptance ([#706](https://github.com/B-A-D-R-SL/iris/issues/706)): accepting the set-password invitation makes the new account the holder of the household's file. If the file already has a holder, no account is created.
  - Link at the counter ([#707](https://github.com/B-A-D-R-SL/iris/issues/707)): staff link an existing account that uses the file's email, after comparing the name on the account with the person's ID. The link is recorded in the audit log.
  - New invitation ([#709](https://github.com/B-A-D-R-SL/iris/issues/709)): staff can send the set-password email again, and the earlier link stops working.
  - Screens, emails and docs ([#708](https://github.com/B-A-D-R-SL/iris/issues/708)): an account section on the staff household page and under the walk-in decision, French and English wording that no longer promises online access before the account is linked, and the rules BR-HH-ACCOUNT-001 to 005.
  - Tests ([#705](https://github.com/B-A-D-R-SL/iris/issues/705)): `test_invitation_link.py`, `test_link_existing.py`, `test_account_state.py`, `test_account_api.py`, `test_resend.py` and `test_resend_api.py`; `test_link_concurrency.py` and `test_resend_concurrency.py` for two actions at the same moment; `test_linked_holder.py` from the linked account to a reservation; `HouseholdAccount.test.tsx` for the staff screen.
- FIX-36 Align the repository docs with the tentative Release 2 deployment target ([#759](https://github.com/B-A-D-R-SL/iris/issues/759), merged PR [#774](https://github.com/B-A-D-R-SL/iris/pull/774)): the README and the project overview now describe Release 2 as a private Azure deployment with fictional data. Also linked the Release 1 presentation from the README (merged PR [#749](https://github.com/B-A-D-R-SL/iris/pull/749)).
- Planned Release 2 on November 23, 2026: wrote [[Release 2 – Plan]], updated [[Iteration 5 – Plan]], and brought the release, deployment, privacy and risk pages in line with a private Azure deployment (wiki history, November 23). Opened 46 issues, from [#751](https://github.com/B-A-D-R-SL/iris/issues/751) to [#797](https://github.com/B-A-D-R-SL/iris/issues/797): a unit-test task for 41 stories of Iterations 5 to 8, FIX-35 ([#758](https://github.com/B-A-D-R-SL/iris/issues/758)), FIX-36, the deployments SET-37 ([#795](https://github.com/B-A-D-R-SL/iris/issues/795)) and SET-38 ([#796](https://github.com/B-A-D-R-SL/iris/issues/796)), and the usability pilot ([#797](https://github.com/B-A-D-R-SL/iris/issues/797)).
- Reviewed PR [#800](https://github.com/B-A-D-R-SL/iris/pull/800) (US-08), with changes requested on seven points: for example, a language chosen while the account was still loading was not saved, and a refused save and a server error were logged the same way. Approved after checking each fix.

#### Iteration 6

- US-02 Create a household account ([#426](https://github.com/B-A-D-R-SL/iris/issues/426), tests [#760](https://github.com/B-A-D-R-SL/iris/issues/760), merged PR [#811](https://github.com/B-A-D-R-SL/iris/pull/811)):
  - Sign-up page: email, password, preferred language and acceptance of the terms, all checked by the server. It creates a beneficiary account with no household yet.
  - Email confirmation: the account can't sign in until the person confirms the email, with a link valid for 24 hours. The page asks for a click, so a mail scanner that opens the link confirms nothing.
  - An email that already has an account gets the same answer, in about the same time, as a new one. Only its owner is told, by email.
  - Existing accounts and invitations: a migration confirms the accounts that existed before, and accepting an invitation replaces an online account that nobody confirmed.
  - Tests: `test_fields.py`, `test_confirmation.py`, `test_access.py`, `test_journey.py`, `test_invitation_after_signup.py`, `test_trusted_emails.py` and `test_unconfirmed_account.py`; `SignUp.test.tsx`, `VerifyEmail.test.tsx`, `SignIn.unconfirmed.test.tsx` and `signup.test.ts`.
- Recorded the decision on what the reservation confirmation email of US-42 contains ([comment on #518](https://github.com/B-A-D-R-SL/iris/issues/518#issuecomment-7398035192), December 3, 2026), and opened T-08.61.2 ([#810](https://github.com/B-A-D-R-SL/iris/issues/810)) so that staff also see emails that bounce.
- Reviewed PR [#817](https://github.com/B-A-D-R-SL/iris/pull/817) (FIX-28), with changes requested: the walk-in screen had its own copy of the household-size limit, one kind of refusal had no test, "(QC)" was not translated, the AI usage entry was missing, and `WalkIn.test.tsx` had grown to 523 lines. Approved after the fixes.

#### Iteration 7

- Prepared the iteration on GitHub on December 23, 2026: split the stories and set-up items into 44 tasks ([#843](https://github.com/B-A-D-R-SL/iris/issues/843) to [#886](https://github.com/B-A-D-R-SL/iris/issues/886)), each with its files, tests and definition of done; opened FIX-38 to FIX-42 ([#887](https://github.com/B-A-D-R-SL/iris/issues/887) to [#891](https://github.com/B-A-D-R-SL/iris/issues/891)), SET-39 ([#892](https://github.com/B-A-D-R-SL/iris/issues/892)) and SET-40 ([#893](https://github.com/B-A-D-R-SL/iris/issues/893)); set the owners, dates and dependencies; and opened the tracker ([#894](https://github.com/B-A-D-R-SL/iris/issues/894)).
- Wrote the wiki pages of Iterations 5 and 6: summary, stakeholder review, sign-off, retrospective, unit testing, coverage, bugs, refactoring and code reviews ([[Iteration 5 – Summary]], [[Iteration 6 – Summary]]). Updated [[Code Quality]] to match `main` (wiki history, December 23, 2026).
