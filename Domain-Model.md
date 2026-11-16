The business concepts in Iris and how they relate. Stored fields and database relationships are on [[ER Diagram]]. Source: [domain-model.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/domain-model.md).

## Concepts

| Concept | Model | Owner module | Meaning |
| --- | --- | --- | --- |
| User account | User | accounts | A person who can sign in and act according to their role |
| Account invitation | Invitation | accounts | An invitation to create or activate an account with an assigned role and optional store |
| Partner store | Store | stores | An approved business offering goods, including the B.A.D.R. store |
| Partner application | PartnerApplication | stores | A business request to become a partner |
| Household | Household | households | A household registration and approval file |
| Household member | Member | households | A person belonging to a household |
| Draft history | HouseholdDraftEvent | households | Who created, edited or submitted a walk-in draft, and when |
| Income evidence | IncomeNotice | documents | Income evidence for an adult member, or their required non-filing explanation |
| Eligibility decision | EligibilityDecision | eligibility | A preserved assessment of household eligibility, with the inputs and rules used |
| Rule version | RuleSetVersion | rules | A preserved version of configurable business rules |
| Goods category | Category | categories | Organizes goods and applies category-specific rules |
| Goods listing | Listing | listings | Goods offered by a store, with quantities and a pickup window |
| Reservation | Reservation | reservations | A household's claim on goods from a listing |
| Audit event | AuditEvent | audit | An accountable record of an action, its actor, target and time |
| Email delivery record | EmailLog | notifications | A record of email delivery without the email's content |

## Relationships

Lines are business associations, not database cardinality.

```mermaid
flowchart LR
    subgraph Partners["Accounts and partners"]
        User["User account<br/>User"]
        Invitation["Account invitation<br/>Invitation"]
        Store["Partner store<br/>Store"]
        PartnerApplication["Partner application<br/>PartnerApplication"]
    end

    subgraph Households["Households and evidence"]
        Household["Household<br/>Household"]
        Member["Household member<br/>Member"]
        IncomeNotice["Income evidence<br/>IncomeNotice"]
        HouseholdDraftEvent["Draft history<br/>HouseholdDraftEvent"]
    end

    subgraph Eligibility["Eligibility and rules"]
        EligibilityDecision["Eligibility decision<br/>EligibilityDecision"]
        RuleSetVersion["Rule version<br/>RuleSetVersion"]
    end

    subgraph Goods["Goods and reservations"]
        Category["Goods category<br/>Category"]
        Listing["Goods listing<br/>Listing"]
        Reservation["Reservation<br/>Reservation"]
    end

    subgraph Support["Supporting records"]
        AuditEvent["Audit event<br/>AuditEvent"]
        EmailLog["Email delivery record<br/>EmailLog"]
    end

    User ---|"Optional store assignment"| Store
    Invitation ---|"Optional store assignment"| Store
    Household ---|"Contains members"| Member
    Member ---|"Has income evidence"| IncomeNotice
    Household ---|"Keeps draft history"| HouseholdDraftEvent
    Household ---|"Has eligibility assessments"| EligibilityDecision
    RuleSetVersion ---|"Supplies applied rules"| EligibilityDecision
    Store ---|"Offers goods through"| Listing
    Category ---|"Categorizes"| Listing
    Household ---|"Makes reservations"| Reservation
    Reservation ---|"Claims goods from"| Listing
```

## Partner onboarding

Approval creates the store and the invitation, updates the application and records the audit event in one transaction. The invitation email is sent after the transaction commits. Accepting the invitation creates or activates the user with the invited role and optional store.

```mermaid
flowchart LR
    PartnerApplication["Partner application"]
    Store["Partner store"]
    Invitation["Account invitation"]
    User["User account"]

    PartnerApplication -->|"Approval creates"| Store
    PartnerApplication -->|"Approval creates"| Invitation
    Invitation -->|"Acceptance creates or activates"| User
```

## Confirmed rules

**Accounts and partners**
- A store can have several managers and staff; a user has at most one store.
- A partner application collects business and contact details, an address, at least one goods category, expected donation frequency, opening hours and contact consent.

**Households and income evidence**
- Registration collects the main contact, a structured address and member details.
- Walk-in registration records that identity was checked in person, without storing identity-document details.
- Each adult needs accepted income evidence or a non-filing explanation, recorded for that member.

**Eligibility**
- Uses the accepted assessed income of members aged 18 or more and the threshold for the household size; at or below the threshold is eligible.
- Each decision keeps its inputs, result and rule version, and is never updated afterwards.

**Goods and reservations**
- Stock allocation and reservation creation happen atomically, after checking the household's eligibility and reservation limits.
- Pickup confirmation records who confirmed it and when.

**Supporting records**
- Audit events never copy sensitive information; email records never keep the email's content.

## Lifecycles

State diagrams for the [household file](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#9-state--household-file) and the [reservation](https://github.com/B-A-D-R-SL/iris/blob/main/docs/04-architecture/architecture.md#10-state--reservation) are in the architecture document.

## Revisions

| Date | Change | Why |
| --- | --- | --- |
| 2026-11-16 | Added `HouseholdDraftEvent` (draft history) to the concepts and the relationships diagram | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the code has 15 models and this page listed 14 |
