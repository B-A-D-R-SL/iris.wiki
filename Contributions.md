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
  - Renamed the old project name, Trait d'Union, to Iris in the personas.