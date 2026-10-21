The Release 1 database design: 14 business models in PostgreSQL. Every model's fields, types, keys and constraints are in [database-schema.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/database-schema.md); this page shows how they connect. The business meaning is on [[Domain Model]].

```mermaid
erDiagram
    Store o|--o{ User : "optional store assignment"
    Store o|--o{ Invitation : "optional store assignment"
    Household ||--o{ Member : "contains"
    Member ||--o{ IncomeNotice : "provides"
    Household ||--o{ EligibilityDecision : "has decisions"
    RuleSetVersion ||--o{ EligibilityDecision : "used by"
    Store ||--o{ Listing : "posts"
    Category ||--o{ Listing : "categorizes"
    Household ||--o{ Reservation : "makes"
    Listing ||--o{ Reservation : "reserved through"
```

| First model | Relationship | Second model | Meaning |
| --- | --- | --- | --- |
| Store | One-to-many | User | Each User has zero or one Store; a Store has zero or many Users |
| Store | One-to-many | Invitation | Each Invitation has zero or one Store; a Store has zero or many Invitations |
| Household | One-to-many | Member | Each Member belongs to one Household; a draft household may have no members yet |
| Member | One-to-many | IncomeNotice | Each IncomeNotice belongs to one Member, who may have notices from several tax years |
| Household | One-to-many | EligibilityDecision | Each decision belongs to one Household; a Household may have many decisions |
| RuleSetVersion | One-to-many | EligibilityDecision | Each decision uses one rule version; a version may be used by many decisions |
| Store | One-to-many | Listing | Each Listing belongs to one Store |
| Category | One-to-many | Listing | Each Listing uses one Category |
| Household | One-to-many | Reservation | Each Reservation belongs to one Household |
| Listing | One-to-many | Reservation | Each Reservation belongs to one Listing |

The other three models record people rather than connect business data: PartnerApplication keeps the administrator who decided it, AuditEvent the person who acted, and EmailLog the user it was sent to, when there is one.

## Notes

- Each module owns its models and migrations; other modules use its services and queries ([[Component Diagram]]).
- Staff search will use PostgreSQL `pg_trgm` and `unaccent` for partial, accent-insensitive matching.
- Django, allauth, sessions and background jobs manage their own supporting tables.
- Built so far: `RuleSetVersion` and `Store`.
