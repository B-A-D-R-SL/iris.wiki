# ✅ Definition of Done (DoD)

A task is considered **Done** when:
* 🎯 All acceptance criteria are fully met  
* 🌿 Developer worked on the right branch following our branching strategy  
* 🛠️ Required functionality is implemented  
* 🧪 Unit tests have been written and executed for the task  
* 📊 Unit test code coverage is 80% or higher unless justified  
* ✅ All tests pass successfully  
* Team members are responsible for putting their tasks to "In Progress" and "closed" when it's done

---

# 🔁 PR Rules:

* 👨‍💻 Developers must open a PR when they finish their task and there’s another person assigned to the same user story  
* 👥 Only the people assigned to that user story are reviewers (unless they decide additional input is needed)  
* 🧪 SonarQube comments must be considered and addressed  
* 🐞 Bugs and refactoring tasks should emerge from PRs and be documented
* 📦 Big PR: when merging from a US branch to an ES branch, everyone must be assigned as reviewers  
* ⏱️ Big PRs: After 24h with no response from a reviewer, the PR may be merged without their approval  
* PR summary should be big enough to reflect all the tasks that were worked on

---
## SonarQube

- All team members must install and use the SonarQube plugin in their IDE before pushing code.
- Before each push, developers should:
  - Review SonarQube feedback
  - Minimize code duplication where possible
- SonarQube findings should be considered and addressed when feasible.
- Due to time constraints, not all reported issues may be resolved before pushing, but efforts should be made to improve overall code quality.

---
# Unit Testing Standards

## Purpose

This document defines the **unit testing standards** for our project. The goal is to ensure **high code quality, reliability, maintainability, and team accountability**. Unit tests help us detect bugs early, prevent regressions, and enable confident refactoring.


## Core Principles

### 1. Developer Responsibility

- **You are fully responsible for testing the code you write.**
- No feature or bug fix is considered **complete** until it includes appropriate unit tests.
- If you modify existing code, you are responsible for **updating or adding tests** accordingly.


### 2. Mandatory Test File Creation

- Whenever you create a **new source file**, you **must create a corresponding test file**.

**Naming Convention:**
{file_name}-Test

**Examples:**
- UserService.ts → UserService-Test.ts
- authController.js → authController-Test.js
- bookingUtils.py → bookingUtils-Test.py


This ensures:
- Easy test discovery
- Consistent project structure
- Clear ownership and traceability


## What Should Be Unit Tested?

Unit tests should focus on **small, isolated pieces of logic**, including:

- Utility functions  
- Business logic  
- Data validation  
- Edge cases  
- Error handling  
- Conditional branches  

Avoid:
- UI rendering tests  
- Database integration  
- API integration  

These belong to **integration or end-to-end testing**, not unit testing.


## Test Coverage Expectations

Each test file should include:

- ✅ **Happy path tests** – expected correct behavior  
- ⚠️ **Edge case tests** – boundary inputs  
- ❌ **Failure case tests** – invalid inputs, exceptions, and error handling  

Minimum expectation:
> Every public function or method must have **at least one unit test**.


## Test Structure Guidelines

Each unit test should follow the **AAA Pattern**:
Arrange → Act → Assert

Example:

```js
it("should return true for valid email", () => {
  // Arrange
  const email = "test@example.com";

  // Act
  const result = isValidEmail(email);

  // Assert
  expect(result).toBe(true);
});
```



---
# Bug template

## 🐛 Bug
Destination field becomes locked after selecting a room in indoor navigation.

## 📍 Location
Indoor navigation – destination selection.

## ❌ Current Behavior
User cannot change the destination unless they restart the navigation process.

## ✅ Expected Behavior
User should be able to change the destination freely after selecting a room.

## 📝 Notes
Might require enabling map tap listeners for both start and destination fields.

## 🔗 Reference
Originally reported in PR #259 comment.

when the bug is fixed and committed. Please comment the commit number on the bug issue itself

---

# 🔧 Refactoring Task

| Field | Description |
|------|-------------|
| **Refactoring Type** | (e.g., Extract Method, Remove Duplicate Code, Replace Magic Number with Constant, Cleanup Dead Code) |
| **Reason** | Why this refactor is needed (SonarQube warning, code review feedback, maintainability, readability, etc.) |
| **Related PR** | # |
| **Commit** | commit hash |
| **Affected Area** | File/module/user story (optional) |