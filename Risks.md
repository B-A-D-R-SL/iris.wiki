# Risks

The risks below focus on issues that could prevent **Iris** from being safely deployed, make its core decisions unreliable, or prevent the team from completing the committed end-to-end workflow.

- **Privacy and handling of sensitive beneficiary data — Critical**  
  Iris processes financial and personal information, including Revenu Québec Notices of Assessment. A privacy failure or inability to satisfy **Quebec Law 25** requirements could prevent the system from being piloted with real beneficiaries.  
  **Mitigation:** The project uses synthetic data during development, minimizes the information collected, stores data in Canada, and requires the privacy requirements and Privacy Impact Assessment to be addressed before real beneficiary data is introduced.  
  **Evidence:** [US-20 – Consent before any upload](https://github.com/B-A-D-R-SL/iris/issues?q=US-20), [US-07 – Role-based access](https://github.com/B-A-D-R-SL/iris/issues?q=US-07), [US-09 – Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues?q=US-09)

- **Incorrect AI extraction from Notices of Assessment — High**  
  Online eligibility depends partly on extracting information such as names, addresses, tax years, and income from uploaded documents. Incorrect extraction could produce an incorrect eligibility result if it is trusted without validation.  
  **Mitigation:** AI is used only to extract information, not to define eligibility. Extracted values include confidence levels and are shown to the applicant for confirmation. Low-confidence, edited, or inconsistent values are sent for human review instead of being automatically approved.  
  **Evidence:** [SET-19 – AI document-reading spike](https://github.com/B-A-D-R-SL/iris/issues?q=SET-19), [US-22 – AI reads the notice](https://github.com/B-A-D-R-SL/iris/issues?q=US-22), [US-23 – Check and correct read values](https://github.com/B-A-D-R-SL/iris/issues?q=US-23), [[Notice Reading]] (spike results)

- **Incorrect or unfair eligibility and prioritization decisions — Critical**  
  Iris helps determine whether a household qualifies for assistance and when households gain access to scarce goods. Errors or poorly designed rules could unfairly disadvantage vulnerable users and undermine trust in the platform.  
  **Mitigation:** Eligibility and priority decisions are implemented using deterministic, versioned rules rather than AI-generated decisions. The inputs, thresholds, rule versions, and results are recorded so decisions can be reproduced and audited. Exceptional or uncertain cases can be reviewed by authorized B.A.D.R. staff.  
  **Evidence:** [SET-07 – Rule settings module](https://github.com/B-A-D-R-SL/iris/issues?q=SET-07), [SET-08 – Low-income thresholds](https://github.com/B-A-D-R-SL/iris/issues?q=SET-08), [US-16 – Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues?q=US-16), [US-24 – Automatic approval](https://github.com/B-A-D-R-SL/iris/issues?q=US-24)

- **Unclear or changing stakeholder business rules — High**  
  Several important behaviours, including eligibility, prioritization, acceptable goods, review procedures, and operational workflows, depend on B.A.D.R.'s policies. If these rules remain unclear or change significantly late in development, completed functionality may need substantial redesign.  
  **Mitigation:** B.A.D.R.'s Product Owner is involved throughout development, and important business rules are documented explicitly rather than hard-coded. Configurable rules are versioned so approved policy changes can be introduced without invalidating previous decisions.

- **Project scope and integration complexity — High**  
  Iris contains several interconnected workflows: household registration, document processing, eligibility, partner stores, listings, reservations, pickups, prioritization, notifications, staff review, privacy, and reporting. Attempting to implement every possible feature could prevent the team from completing a reliable core system.  
  **Mitigation:** The project uses a prioritized **Must / Should / Could / Won't** scope and incremental releases. Core functionality is implemented first, while needs matching, the community-resource assistant, and furniture redistribution can be deferred without breaking the main workflow. The architecture is also divided into modules with defined responsibilities to reduce integration risk.

## Risk-First Development

The team is intentionally addressing the highest-risk parts of Iris early rather than postponing them until the end of the project. Early work includes defining the eligibility rules and official thresholds, creating synthetic Notices of Assessment, validating the feasibility of AI document extraction, establishing the rule-settings architecture, and implementing the audit trail and core household workflow.

This approach allows uncertain technical and policy decisions to be tested before later features depend on them. In particular, [SET-19 – AI document-reading spike](https://github.com/B-A-D-R-SL/iris/issues?q=SET-19), [US-16 – Eligibility engine](https://github.com/B-A-D-R-SL/iris/issues?q=US-16), and [US-18 – Walk-in notices and approval](https://github.com/B-A-D-R-SL/iris/issues?q=US-18) provide early engineering evidence against some of the project's most significant risks.