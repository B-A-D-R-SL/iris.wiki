The Iris repository ([B-A-D-R-SL/iris](https://github.com/B-A-D-R-SL/iris)) belongs to the GitHub organization B.A.D.R-SL. It's **public** under the [[MIT License]]: anyone can read and fork it, but only the people below can push branches, merge or change settings. What may never be committed is on [[Private Repository Policy]].

## Who has access

From the GitHub API on November 17, 2026.

| Access | Who | Can |
| --- | --- | --- |
| Admin | @ammarranko, @DaniK1001, @MassPaol, @RyanCheung03 | Change repository settings, the `main` ruleset, Actions secrets and variables |
| Write | @Anthony4044, @leonlolleonlol, @Reuven01, @VladShteren, @RyanCheung03, @markantoun0, @Lemonada10 | Push branches, open and review pull requests, manage issues |
| Read | The instructor, @moar82 | View; same as the public, plus being listed as a collaborator |
| Public | Everyone else | Read, fork, open issues and pull requests from a fork ([[External Developer Policy]]) |

Every team member also has write access to the [Project Iris board](https://github.com/orgs/B-A-D-R-SL/projects/1) ([SET-03](https://github.com/B-A-D-R-SL/iris/issues/382)).

## Access outside GitHub

| Resource | Who | Notes |
| --- | --- | --- |
| Azure staging subscription | Owner @ammarranko; Contributors @DaniK1001, @leonlolleonlol | Only the owner can grant access or create secrets ([azure-staging.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/azure-staging.md#who-has-access)) |
| Staging Key Vault secrets | Officer @ammarranko; read-only @DaniK1001, @leonlolleonlol | Secrets never leave the vault |
| GitHub Actions secrets | Admins only | Not passed to workflows started from forks |

Staging has never been deployed (`STAGING_DEPLOY_ENABLED` is unset); see [[Deployment Plan]].

## Protected `main` branch

The `main` ruleset applies to everyone. Its only bypass is for the admin role, when merging a pull request (added November 17, 2026 for [#741](https://github.com/B-A-D-R-SL/iris/pull/741); @RyanCheung03 was made an admin the same day). It may be used only for a check that fails by design or for a cause outside the pull request, never to skip the teammate's review, and the reason is posted on the pull request before merging.

- Changes reach `main` only through a pull request; force pushes and deleting `main` are blocked.
- One approving review is required, the last push must be approved by someone other than its author, stale approvals are dismissed and every review thread must be resolved.
- Required checks: `backend`, `frontend`, `pr-policy` and `commit-policy`, on a branch that is up to date with `main`.
- Merge commits only; squash and rebase merges are turned off.

See [[Pull Request & Code Review Process]].

## Changing access

An admin adds or removes people. Anyone leaving the team loses write access, and their Azure roles are removed by the subscription owner. At the end of the course, access moves to B.A.D.R. as described on [[Repository Retention]].
