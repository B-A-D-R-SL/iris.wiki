The Iris repository ([B-A-D-R-SL/iris](https://github.com/B-A-D-R-SL/iris)) belongs to the GitHub organization B.A.D.R-SL. It's public: anyone can read and fork it.

## Who has access

| Access | Who | Can |
| --- | --- | --- |
| Admin | @ammarranko, @DaniK1001, @MassPaol | Change repository settings, branch protection, secrets and variables |
| Write | The other seven team members | Push branches, open and review pull requests, manage issues |
| Read | One account | View only |

Every team member has write access to the repository and the Project Iris board ([SET-03](https://github.com/B-A-D-R-SL/iris/issues/382)).

## Protected main branch

Nobody can push straight to `main` or bypass its rules, admins included. Every change goes through a pull request; see [[Pull Request & Code Review Process]].

## Secrets

Tokens used by CI, such as SonarQube's, are stored as GitHub Actions secrets and variables, which admins manage. They never go in the code; see [[Private Repository Policy]].
