# Team Meeting Minutes

## Table of Contents

- [October 5, 2026](#october-5-2026)
- [October 13, 2026](#october-13-2026)
- [October 20, 2026](#october-20-2026)
- [November 3, 2026](#november-3-2026)
- [November 10, 2026](#november-10-2026)
- [November 11, 2026](#november-11-2026)


---

## October 5, 2026

**Duration:** 75 minutes

### Meeting Discussion

- **Coding Practices**

  - **@Leon K.** discussed Git naming conventions and workflow with a tool (`githooks`).
  - Proposed branch hierarchy: `Main` $\leftarrow$ `Release` $\leftarrow$ `Epic` $\leftarrow$ `User Story`
  - Task-specific branches are not required, but commits should remain tightly scoped to a single task.
  - Since we will all be using AI-assisted coding tools, we should define shared coding practices and instructions in a `.codex` or `.claude` folder within the project workspace.

- **Weekly Meetings**

  - Set up recurring weekly meeting times.

- **Software Architecture**

  - Defined and discussed the overall software architecture.

- **GitHub Project Structure**

  - Discussed how the GitHub project will be organized and how development iterations will work.

- **Next Steps**

  - Establish pair-programming assignments.
  - Set up Azure subscriptions and accounts.
  - Determine whether an NDA is required.

---

## October 13, 2026

**Duration:** 30 minutes

### Meeting Discussion

- **Task Review**

  - Reviewed current tasks and overall progress.
  - Discussed current blockers and task dependencies.

- **Task Blockers and Priorities**

  - Identified a potential risk with layered blocked tasks, where one task may depend on another task that is itself blocked.
  - For example, Task C could be blocked by Task B, while Task B could be blocked by Task A.
  - To reduce this risk, blocked and dependent tasks were given higher priority, especially with the deadline in 5 days.

- **User Personas (UX)**

  - Reviewed and discussed the user personas that have already been created.

- **UI/UX Design**

  - Presented the current UI mockups and user flows in Figma.

- **SonarQube Setup**

  - Discussed the SonarQube setup.
  - **Vlad** requires admin approval before the setup can be completed.

---

## October 20, 2026

### Meeting Discussion

- **Pull Requests**

  - **Vlad** is closing the pull requests for `set-15` and `set-32`.
  - **Leon** plans to submit a pull request tonight. **Reuven** will review it.

- **Sprint Planning and GitHub Issues**

  - Discussed how to plan future sprints based on the work completed in prior sprints.
  - Discussed how often new issues should be posted on GitHub.

- **Story Naming**

  - Discussed naming policies for epic stories and user stories.

- **AI Usage**

  - The team will ask the professor to clarify what counts as “AI-generated” work. The discussion distinguished delegating entire GitHub user stories to an AI tool from understanding the requirements, designing a solution, requesting a specific output, and reviewing the result.
  - The team’s policy is to give AI tools bounded tasks and review everything they generate to ensure it meets the requirements and aligns with user intent.

---

## November 3, 2026

### Meeting Discussion

- **Iteration 3 Status**

  - Reviewed the current status of Iteration 3 and worked on closing open pull requests.
  - Discussed `SET-31`. It will remain in the backlog for Iteration 4 pending stakeholder discussion and review.

- **Iteration 4 Planning**

  - Discussed plans for Iteration 4 and the team's practices going forward.

- **Retrospective**

  - Discussed the Reetro board.

- **Stakeholder Meeting**

  - Arrange a meeting with the stakeholder.

- **Wiki Documentation**

  - Continue filling out the wiki, including the testing documentation.

---

## November 10, 2026

### Meeting Discussion

- **Development Deadline**

  - Complete all coding tasks by **Saturday, November 14**.
  - Focus on documentation and end-to-end (E2E) testing from Saturday through **Tuesday, November 17**.

- **Sponsor Sign-Off**

  - **Dani** and **Firas** will prepare a document containing all user stories (US) for the sponsor to review and sign.

- **Project Tracker**

  - Everyone must keep the tracker updated to reflect current task progress.
  - Do not mark a task as **Closed** until its corresponding pull request has been closed.

- **Pull Request Reviews and Communication**

  - Use **CodeRabbit** for the initial PR review. For the second pass, use its approval option rather than requesting another full review.
  - Keep the team updated on the server about PR progress and blockers.

- **E2E Testing**

  - **Ammar** and **Vlad** will work on E2E testing.

- **Wiki Documentation**

  - **Dani, Ammar, Massimo, Ryan, Reuven**, and the remaining team members will contribute to the wiki.
  - Wiki sections will be distributed to ensure everyone contributes.

- **Final Presentation**

  - Prepare the project presentation as part of the upcoming deliverables.


## November 11, 2026

**Duration:** 30 minutes

### BADR Meeting Discussion
### 🎨 Design & Feature Feedback
* **Positive Reception:** Badr praised the application’s visual design, noting that the color scheme is calm, non-aggressive, and visually pleasant.
* **Improvement suggestion:** Badr suggested adding SMS notifications (mentionned mailchimp).

### ⚙️ App Capabilities & Features
* **No Capacity Limits:** There are no hard limits in the app regarding the number of merchants versus users; it is open and scales based on storage capacity.
* **Merchant Controls:** Merchants have the ability to modify reservations.
* **"Forbidden List" (Liste Interdite):** A feature is already in place allowing BADR to block specific products or categories (e.g., following Ministry of Health regulations) so that no merchant can list them.
* **Admin & User Management (BADR Side):** The platform allows reviewing user files, tracking creation/update dates, managing registrations, validating statuses, and sending automated annual renewal reminder emails. Automated SMS notifications are also programmed.

### 📅 Timeline & Phase 2
* **Current Focus:** Building the core foundational modules to establish the basic workflow.
* **Phase 2 Rollout:** Advanced rules, automated messaging, and finalizing visuals are targeted for **February**. Another meeting will be scheduled then to review and validate these elements with BADR.

### 🏙️ Branding & Partnerships
* **Municipal Acknowledgments:** Badr requested space for a mention/logo acknowledging financial support from the **City of Montreal** and the **City of Saint-Léonard**.
* **Partner Section:** Ammar confirmed that a dedicated partners/sponsors section can easily display these logos, along with participating stores.

### 🚀 Next Steps
* **Future Meeting:** The team will coordinate a follow-up meeting with BADR once further advancements or visual components are ready for validation.
* **Community Support:** Badr expressed strong appreciation for the team's "excellent work" and reiterated that BADR remains fully available to support the team however needed.
