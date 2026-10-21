## Code quality at the end of the iteration

From SonarQube Cloud on `main` (commit [27a2036](https://github.com/B-A-D-R-SL/iris/commit/27a2036)):

| Measure | Value |
| --- | --- |
| Bugs | 0 |
| Code smells | 0 |
| Duplicated lines | 0.0% |
| Security hotspots | 0 |
| Vulnerabilities | 7, all in the two development Dockerfiles |
| Quality gate | Failing: new-code coverage is 67.6%, below 80% |

## Quality tools added

- **CI** with linting, formatting, type checks, module boundaries, tests and dependency audits ([SET-02](https://github.com/B-A-D-R-SL/iris/issues/378), [#598](https://github.com/B-A-D-R-SL/iris/pull/598))
- **Git hooks and a commit policy check** ([SET-08](https://github.com/B-A-D-R-SL/iris/issues/394), [#603](https://github.com/B-A-D-R-SL/iris/pull/603))
- **SonarQube Cloud** quality gate ([SET-32](https://github.com/B-A-D-R-SL/iris/issues/595), [#605](https://github.com/B-A-D-R-SL/iris/pull/605))
- **CodeRabbit** reviews against the team's [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md)

## Refactoring

- Split the mock notice generator into modules under 500 lines ([769d8ae](https://github.com/B-A-D-R-SL/iris/commit/769d8ae), SET-09)
- Hardened the API type generator's executable and output paths ([3703934](https://github.com/B-A-D-R-SL/iris/commit/3703934), SET-15)
- Fixed the first CI run and hardened the workflow ([0202763](https://github.com/B-A-D-R-SL/iris/commit/0202763), SET-02)

## Code review

10 of the 12 merged pull requests had a teammate's review, and CodeRabbit reviewed 11. [#597](https://github.com/B-A-D-R-SL/iris/pull/597) and [#601](https://github.com/B-A-D-R-SL/iris/pull/601) were merged without a teammate's review; see [[Iteration 2 – Retrospective]].

## Bugs

No issues were labelled `bug` this iteration.
