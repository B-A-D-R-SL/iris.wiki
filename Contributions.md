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

### @Lemonada10

#### Iteration 2

- SET-10 Wireframes: registration and staff screens ([#401](https://github.com/B-A-D-R-SL/iris/issues/401), PR [#597](https://github.com/B-A-D-R-SL/iris/pull/597)):
  - Wrote the user personas ([personas.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/personas.md)).
  - Added the registration and staff wireframes: registration, staff review of a household application, staff review of a partnership application, the staff household page, and walk-in registration.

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

- US-01 Sign in and sign out ([#422](https://github.com/B-A-D-R-SL/iris/issues/422), PR [#610](https://github.com/B-A-D-R-SL/iris/pull/610), in review):
  - Added authentication, lockout, role, and sign-out tests ([#423](https://github.com/B-A-D-R-SL/iris/issues/423)).
  - Built the French and English sign-in screen, role redirects, and sign-out controls ([#425](https://github.com/B-A-D-R-SL/iris/issues/425)).
  - Addressed review findings on admin lockout, cache SQL, profile retry, test data, and API language types.

### @VladShteren

#### Iteration 1

- **SET-13 Glossary and French/English terminology** ([#404](https://github.com/B-A-D-R-SL/iris/issues/404), PR [#594](https://github.com/B-A-D-R-SL/iris/pull/594)):
  - Established consistent French and English terminology for the application.
  - Created the bilingual glossary and added terminology validation tests.

#### Iteration 2

- **SET-15 API conventions, OpenAPI and TypeScript client** ([#406](https://github.com/B-A-D-R-SL/iris/issues/406), PR [#604](https://github.com/B-A-D-R-SL/iris/pull/604)):
  - Documented API conventions and published the OpenAPI specification.
  - Implemented automated TypeScript type generation from the backend OpenAPI schema.
  - Added schema validation, API generation tests, and CI checks to detect outdated generated types.
  - Documented the API generation workflow.

- **SET-32 SonarQube Cloud quality gate** ([#595](https://github.com/B-A-D-R-SL/iris/issues/595), PR [#605](https://github.com/B-A-D-R-SL/iris/pull/605)):
  - Integrated SonarQube Cloud with GitHub Actions.
  - Configured backend and frontend test coverage reporting.
  - Implemented automated quality-gate checks for pull requests.
  - Improved CI workflows to reuse coverage artifacts and avoid duplicate test execution.

#### Iteration 3

- **US-01 User model and sign-in API** ([#424](https://github.com/B-A-D-R-SL/iris/issues/424), PR [#610](https://github.com/B-A-D-R-SL/iris/pull/610)):
  - Implemented the custom `accounts.User` model and database migration.
  - Added session-based authentication and the `/api/me/` endpoint.
  - Configured Argon2 password hashing and required dependencies.

- **US-16 Eligibility engine** ([#457](https://github.com/B-A-D-R-SL/iris/issues/457), [#458](https://github.com/B-A-D-R-SL/iris/issues/458)):
  - Implemented unit tests for household income calculations and eligibility decisions.
  - Tested income thresholds for different household sizes, including boundary conditions.
  - Verified eligibility rules and calculation consistency.

- **US-62 Audit log** ([#547](https://github.com/B-A-D-R-SL/iris/issues/547), [#548](https://github.com/B-A-D-R-SL/iris/issues/548) and [#549](https://github.com/B-A-D-R-SL/iris/issues/549)):
  - Implemented the audit model and service for recording system actions.
  - Added audit records containing the actor, action, affected record, and timestamp.
  - Implemented append-only audit behavior to prevent modification or deletion of audit records.
  - Added unit tests covering audit logging and data integrity.

### @RyanCheung03

#### Iteration 3

- US-12 Business applies to become a partner ([#443], PR [#618]):
  - Built the `PartnerApplication` model and migration, with database rules for one open application per email, consent, at least one category and a reason on rejection, plus the `Store.application` link for US-13 ([#445]).
  - Added the public `POST /api/partner-applications/` endpoint, limited to 5 requests per hour per IP, with French and English field errors, a confirmation email sent after the save, and a read-only Django admin list ([#445]).
  - Added model, service, API and admin tests for each acceptance criterion, including a concurrent duplicate-submission test ([#444]).
- US-34 Listing safety checks ([#497](https://github.com/B-A-D-R-SL/iris/issues/497), PR [#624](https://github.com/B-A-D-R-SL/iris/pull/624), in review):
  - Built the safety rule in `listings/domain/safety.py`: a listing is refused when the "safe and allowed" box is not ticked, when its category is on the prohibited list, or when a food item has no best-before date or one before the end of pickup plus the margin from the `listing_safety` rule settings ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Connected the rule to posting with French and English error messages under each field. If the safety settings are missing or damaged, posting is blocked with "Listing safety rules need configuration." instead of letting the listing through ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Added `GET /api/store/listings/categories/` for store staff and managers, so the form only offers categories that are not prohibited ([#499](https://github.com/B-A-D-R-SL/iris/issues/499)).
  - Updated the posting form to hide prohibited categories and added a placeholder "See the list of prohibited items" link matching the wireframe ([#500](https://github.com/B-A-D-R-SL/iris/issues/500)).