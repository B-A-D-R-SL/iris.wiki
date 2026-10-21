How team members contribute code to Iris. Access is described on [[Repository Access]].

1. **Take an issue.** Work from an issue assigned to you on the [Project Iris board](https://github.com/orgs/B-A-D-R-SL/projects/1), and move it to "In Progress" and then "closed" yourself ([[Rules]]).
2. **Branch.** Work moves from task branches into user story branches, then epic branches, then `main`.
3. **Commit.** Use `<ID> <type>(<scope>): <summary>`, for example `T-00.08.3 chore(git): add commit policy hooks`. Enable the hooks once per clone with `git config --local core.hooksPath .githooks`.
4. **Declare AI use.** The first lines of every file you write or change state how much AI generated: *No substantial AI-generated code*, *Below 50% AI-generated* or *50% or more AI-generated*. Record AI-assisted features in [AI_USAGE.md](https://github.com/B-A-D-R-SL/iris/blob/main/AI_USAGE.md). See [[AI Usage Policy]].
5. **Follow the review rules.** Every change must respect the [ten review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md).
6. **Open a pull request.** CI must pass, a teammate must approve, and every conversation must be resolved. Merge with a merge commit, never squash. See [[Pull Request & Code Review Process]].
7. **Finish the story.** A story is done when it meets its definition of done; see [[Acceptance Criteria]].
