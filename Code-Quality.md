## Automated checks

These run on every pull request ([[Continuous Integration]]).

| Code | Tools |
| --- | --- |
| Python | Ruff (lint and format), mypy, import-linter (module boundaries), missing-migration check |
| TypeScript and React | ESLint, Prettier, TypeScript with strict checking |

Ruff also enforces some of the [review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md):

- no dates or times without a time zone (rule 6)
- money never stored as a float or decimal (rule 6)
- outside services called only through adapters (rule 9)
- no magic numbers in business-rule code (rule 2)
- no fixed sleeps

## Coverage

| Where | Minimum |
| --- | --- |
| Backend, in CI | 70% total; CI fails below |
| Frontend, in CI | Measured, no minimum yet |
| SonarQube quality gate | 80% on new code |

The team's target for each task is in [[Rules]].

## SonarQube Cloud

Pull requests and `main` are scanned after CI passes ([dashboard](https://sonarcloud.io/project/overview?id=B-A-D-R-SL_iris), [setup guide](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/sonarqube-cloud.md)). The whole repository is analysed; tests and generated folders are excluded, and `tools/` is left out of coverage.

The quality gate checks new code:

- reliability, security and maintainability rated A
- coverage at least 80%
- duplication at most 3%
- every security hotspot reviewed

## Code review

Pull requests are checked against the ten review rules by a teammate and by CodeRabbit. See [[Pull Request & Code Review Process]].
