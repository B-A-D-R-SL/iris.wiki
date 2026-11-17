Every user story ([[User Stories]]) lists its acceptance criteria: the conditions it must meet to be done. They're the checklist under **Acceptance criteria** in each `[US-xx]` issue.

## How we write them

- One behaviour per line, specific enough to test: numbers, limits, who sees what.
- From the user's or B.A.D.R.'s point of view, not about how it's coded.
- Ticked in the issue as each one is met.

## How we use them

- **Tests:** every criterion gets at least one test; see [[Testing Plan]].
- **Done:** a story is done only when every criterion is met, along with the rest of the definition of done below.
- **Sign-off:** B.A.D.R. confirms the story works, recorded with the `signed-off` label on the issue.

## Definition of done

Each story issue ends with this checklist. [[Rules]] repeats the same list.

- Every acceptance criterion is met
- The unit-tests task and every build task are closed
- Screens in French and English
- CI green (this includes backend coverage of at least 70%), CodeRabbit comments answered, one teammate's substantive review
- Pull requests and tests linked in the issue; B.A.D.R.'s sign-off recorded with the `signed-off` label

`signed-off` means B.A.D.R. confirmed the story works. CodeRabbit's approval does not count as the teammate's review.

## Example

[US-16 Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues/457):

- Household income = sum of total income (line 199) of every member aged 18 or more, from accepted notices of assessment
- Eligible when household income is at or below the threshold for the household size (7 = 7 or more)
- Inputs, threshold, rule version and result stored for every decision
- One unit test per household size at, just below and just above the threshold
