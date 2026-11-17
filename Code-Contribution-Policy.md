How team members contribute code to Iris. Who has access is on [[Repository Access]].

1. **Take an issue** assigned to you on the [Project Iris board](https://github.com/orgs/B-A-D-R-SL/projects/1), and move it to "In Progress" and then "closed" yourself ([[Rules]]).
2. **Branch** from `main` with the issue ID in the name: `<ID>-short-description`, for example `US-44-confirm-pickup`.
3. **Commit** with subjects in the form `<ID> <type>(<scope>): <summary>`, checked by the [commit-msg hook](https://github.com/B-A-D-R-SL/iris/blob/main/.githooks/commit-msg).
4. **Open a pull request** titled `[PR] <ID>: <summary>` from the [template](https://github.com/B-A-D-R-SL/iris/blob/main/.github/pull_request_template.md), with `Closes #<issue>` and its tests. Details are on [[Pull Request & Code Review Process]].
5. **Declare AI use** at the top of every file you write or change and in the pull request, and record AI-assisted features ([[AI Usage]]).
6. **Follow the [eleven review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md).** CodeRabbit runs 11 pre-merge checks on them and on the course rubric (8 errors, 3 warnings).
7. **Get it merged:** one approving review from a teammate (CodeRabbit's approval does not count), all conversations resolved, the four required checks (`backend`, `frontend`, `pr-policy`, `commit-policy`) passing, and a merge commit, never squash or rebase. Admins may bypass a check only when it fails by design or for a cause outside the pull request, with the reason posted on the pull request, never to skip the review.
8. **Finish the story** when it meets the Definition of Done ([[Acceptance Criteria]]).
