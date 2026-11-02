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



### @markantoun0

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

#### Iteration 3

- Implemented the core US-01 user model and sign-in API ([#424](https://github.com/B-A-D-R-SL/iris/issues/424), PR [#610](https://github.com/B-A-D-R-SL/iris/pull/610)), including `accounts.User`, session authentication, `/api/me/`, and the Argon2 dependency.

### @RyanCheung03

#### Iteration 3

- US-12 Business applies to become a partner ([#443], PR [#618]):
  - Built the `PartnerApplication` model and migration, with database rules for one open application per email, consent, at least one category and a reason on rejection, plus the `Store.application` link for US-13 ([#445]).
  - Added the public `POST /api/partner-applications/` endpoint, limited to 5 requests per hour per IP, with French and English field errors, a confirmation email sent after the save, and a read-only Django admin list ([#445]).
  - Added model, service, API and admin tests for each acceptance criterion, including a concurrent duplicate-submission test ([#444]).