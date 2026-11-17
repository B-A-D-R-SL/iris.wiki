The team's working agreements. What GitHub enforces is on [[Pull Request & Code Review Process]] and [[Continuous Integration]]; where this page and the ruleset differ, the ruleset wins.

Reviewed: November 17, 2026.

## Definition of Done

A story is done when every item below is true. It is the same checklist as on [[Acceptance Criteria]] and at the end of each `[US-xx]` issue.

- Every acceptance criterion is met.
- The unit-tests task and every build task are closed.
- Screens are in French and English.
- CI is green (this includes backend coverage of at least 70%), CodeRabbit's comments are answered, and one teammate has given a substantive review.
- Pull requests and tests are linked in the issue, and B.A.D.R.'s sign-off is recorded with the `signed-off` label. `signed-off` means B.A.D.R. confirmed the story works.

Task issues are done when their code is merged with its tests. Team members move their own issues to "In Progress" and close them when done. Board columns: Backlog → Ready → In Progress → In Review → Done ([how we work](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/how-we-work.md)).

## Pull request rules

- Open a pull request for every change; nothing is pushed to `main` directly.
- **At least one teammate approves before merge.** This is required by the `main` ruleset. The admin bypass is never used to skip it ([[Continuous Integration]]), and there is no time-out after which a pull request may be merged without approval. The reviewer is usually the other person on the story's pair; ask more teammates for large or cross-module changes.
- CodeRabbit's approval does not replace the teammate's review.
- The reviewer leaves technical evidence: what they checked, a question or a requested change. A requested change is made, or answered with a technical reason, before merge.
- The four required checks pass and every conversation is resolved. Merge with a merge commit only.
- SonarQube Cloud findings are read and addressed, or explained in the pull request.
- Bugs and refactoring work found in a review become issues (templates below).
- The pull request description covers every task it includes.

## SonarQube

- Install the SonarQube for IDE plugin and review its feedback before pushing.
- Reduce duplication where you can.
- SonarQube Cloud scans every pull request and `main`, and its quality gate must pass ([[Code Quality]]).

## Unit testing standards

### Responsibility

- You test the code you write. No feature or fix is complete without tests.
- If you change existing code, update or add its tests.

### Test files and names

- Backend: pytest files named `test_*.py`, in the module's `tests/` folder (for example `backend/modules/listings/tests/test_post_listing_api.py`) or in `backend/tests/` for cross-module tests.
- Frontend: Vitest files named `*.test.ts` or `*.test.tsx`, next to the file they test (for example `frontend/src/app/App.test.tsx`).
- Test names state the rule or behaviour they check.

### What to test

- Business logic, validation, utility functions, conditional branches.
- For each feature: the expected behaviour, at least one boundary case, and at least one failure case (invalid input, refused permission, outside service failing).
- Each acceptance criterion gets at least one test.
- Where components interact (API and database, outside services, sign-in), add integration tests; see [[Testing Plan]].

### Coverage

- Backend: at least 70% total coverage; CI fails below it (`fail_under = 70` in [backend/pyproject.toml](https://github.com/B-A-D-R-SL/iris/blob/main/backend/pyproject.toml)).
- Frontend: coverage is measured and sent to SonarQube Cloud, but [vite.config.ts](https://github.com/B-A-D-R-SL/iris/blob/main/frontend/vite.config.ts) sets no minimum.

### Structure

Each test follows Arrange → Act → Assert:

```js
it("returns true for a valid email", () => {
  // Arrange
  const email = "test@example.com";

  // Act
  const result = isValidEmail(email);

  // Assert
  expect(result).toBe(true);
});
```

## Bug template

**Bug:** one-line summary.

**Location:** screen, page or module where it happens.

**Current behaviour:** what happens now.

**Expected behaviour:** what should happen.

**Notes:** anything that helps reproduce or fix it.

**Reference:** where it was found, for example a pull request comment.

When the bug is fixed, comment the commit or pull request on the bug issue.

## Refactoring task template

| Field | Description |
| --- | --- |
| **Refactoring type** | For example Extract Method, Remove Duplicate Code, Replace Magic Number with Constant, Clean Up Dead Code |
| **Reason** | Why it's needed (SonarQube finding, review comment, maintainability, readability) |
| **Related PR** | # |
| **Commit** | Commit hash |
| **Affected area** | File, module or user story (optional) |
