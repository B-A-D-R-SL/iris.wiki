## How every story is tested

- Each scheduled story has a unit-tests task, for example [T-03.16.1 Unit tests: Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues/458). Release 1 has 20.
- At least one test per acceptance criterion ([[Acceptance Criteria]]).
- A story isn't done until its unit-tests task is closed and CI is green.

## Test rules

- Test names say the rule they check.
- Generated data only (factories); no real names, addresses or documents.
- Outside services use fake adapters.
- No fixed sleeps.

The team's unit testing standards are on [[Rules]].

## Set up today

| Part | Tools | Where the tests live |
| --- | --- | --- |
| Backend | pytest, pytest-django, factory_boy, coverage (70% minimum) | `backend/tests` and `backend/modules/<module>/tests` |
| Frontend | Vitest, Testing Library, jsdom, coverage | Next to the code (`*.test.ts`, `*.test.tsx`) and `frontend/src/test` |
| API types | Node's test runner | `frontend/scripts/test-api-generation.mjs` |

All of these run in [[Continuous Integration]].

## Planned

From the team's testing plan; not set up yet.

| Layer | What it covers | Tool |
| --- | --- | --- |
| Business rules | Eligibility, approval, priority, strikes, safety, visibility; 90% coverage | pytest, table-driven tests |
| API permissions | Allowed and refused for every role | pytest |
| Concurrency | No over-booking; duplicate detection under parallel requests | pytest with threads and a real PostgreSQL |
| Accessibility | No accessibility violations on screens | axe |
| End to end | 3 Release 1 flows in a browser on seeded data, more each release | Playwright |
| Load | A popular listing drop ([[Performance]]) | Locust |
