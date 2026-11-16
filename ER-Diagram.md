The Release 1 database as built on `main`: 15 business models in 11 modules, joined by 27 foreign keys. This page shows the keys and the most important fields of each model. Every field, type, constraint and index is in [database-schema.md](https://github.com/B-A-D-R-SL/iris/blob/main/docs/03-design/database-schema.md). The business meaning is on [[Domain Model]], and the classes that use these tables are on [[Class Diagram]].

## Diagram

Each line is one foreign key, labelled with the field that holds it. `o|` means the field may be empty. `FK, UK` marks a one-to-one link.

```mermaid
erDiagram
    Store o|--o{ User : store
    Store o|--o{ Invitation : store
    User o|--o{ Invitation : invited_by
    PartnerApplication o|--o| Store : application
    User o|--o{ PartnerApplication : decided_by
    User o|--o| Household : holder
    User o|--o{ Household : created_by
    User o|--o{ Household : verified_by
    Household ||--o{ Member : household
    Household ||--o{ HouseholdDraftEvent : household
    User ||--o{ HouseholdDraftEvent : actor
    Member ||--o{ IncomeNotice : member
    User ||--o{ IncomeNotice : recorded_by
    Household ||--o{ EligibilityDecision : household
    RuleSetVersion ||--o{ EligibilityDecision : ruleset_version
    User o|--o{ EligibilityDecision : decided_by
    User ||--o{ RuleSetVersion : created_by
    Store ||--o{ Listing : store
    Category ||--o{ Listing : category
    User ||--o{ Listing : safe_confirmed_by
    User ||--o{ Listing : created_by
    Listing ||--o{ Reservation : listing
    Household ||--o{ Reservation : household
    User ||--o{ Reservation : made_by
    User o|--o{ Reservation : confirmed_by
    User o|--o{ AuditEvent : actor
    User o|--o{ EmailLog : user

    User {
        uuid id PK
        string email UK
        string role
        uuid store FK
        string preferred_language
        boolean is_active
    }
    Invitation {
        uuid id PK
        string email
        string role
        uuid store FK
        uuid invited_by FK
        string token_hash UK
        datetime expires_at
        datetime accepted_at
    }
    Store {
        uuid id PK
        string name
        string email
        json opening_hours
        boolean is_badr
        boolean is_active
        uuid application FK, UK
    }
    PartnerApplication {
        uuid id PK
        string business_name
        string contact_email
        array goods_categories
        string status
        uuid decided_by FK
        datetime decided_at
    }
    Household {
        uuid id PK
        uuid holder FK, UK
        string member_number UK
        string channel
        string status
        string phone
        string postal_code
        datetime consent_data_processing_at
        datetime approved_at
        datetime expires_at
        uuid created_by FK
        uuid verified_by FK
        datetime anonymized_at
    }
    Member {
        uuid id PK
        uuid household FK
        string first_name
        string last_name
        date date_of_birth
        string relation
    }
    HouseholdDraftEvent {
        bigint id PK
        uuid household FK
        uuid actor FK
        string action
        string actor_role
        datetime created_at
    }
    IncomeNotice {
        uuid id PK
        uuid member FK
        string status
        string source
        string file_ref
        int tax_year
        bigint total_income_cents
        boolean seen_in_person
        uuid recorded_by FK
        datetime superseded_at
    }
    EligibilityDecision {
        uuid id PK
        uuid household FK
        int household_size
        bigint household_income_cents
        bigint threshold_cents
        int threshold_year
        bigint ruleset_version FK
        boolean eligible
        string decided_by_type
        uuid decided_by FK
        datetime created_at
    }
    RuleSetVersion {
        bigint id PK
        string rule_type
        int version
        json values
        datetime effective_from
        uuid created_by FK
    }
    Category {
        uuid id PK
        string code UK
        string name_fr
        string name_en
        boolean is_food
        bigint default_value_cents
        boolean is_active
    }
    Listing {
        uuid id PK
        uuid store FK
        uuid category FK
        string title
        int quantity_total
        int quantity_reserved
        int max_per_household
        datetime pickup_start
        datetime pickup_end
        string photo_ref
        bigint estimated_value_cents
        string status
        uuid safe_confirmed_by FK
        uuid created_by FK
    }
    Reservation {
        uuid id PK
        uuid listing FK
        uuid household FK
        int quantity
        string pickup_code
        string status
        string made_by_type
        uuid made_by FK
        datetime picked_up_at
        uuid confirmed_by FK
    }
    AuditEvent {
        bigint id PK
        uuid actor FK
        string actor_role
        string action
        string target_type
        string target_id
        json metadata
        datetime created_at
    }
    EmailLog {
        uuid id PK
        string to_email
        uuid user FK
        string template_key
        string status
        int attempts
        datetime sent_at
    }
```

## Foreign keys

| Parent | Child field | Cardinality | Can be empty | When the parent is deleted |
| --- | --- | --- | --- | --- |
| Store | User.store | One-to-many | Yes | Refused |
| Store | Invitation.store | One-to-many | Yes | Refused |
| User | Invitation.invited_by | One-to-many | Yes | Field set to empty |
| PartnerApplication | Store.application | One-to-one | Yes | Refused |
| User | PartnerApplication.decided_by | One-to-many | Yes | Refused |
| User | Household.holder | One-to-one | Yes | Refused |
| User | Household.created_by | One-to-many | Yes | Refused |
| User | Household.verified_by | One-to-many | Yes | Refused |
| Household | Member.household | One-to-many | No | Members deleted too |
| Household | HouseholdDraftEvent.household | One-to-many | No | Refused |
| User | HouseholdDraftEvent.actor | One-to-many | No | Refused |
| Member | IncomeNotice.member | One-to-many | No | Refused |
| User | IncomeNotice.recorded_by | One-to-many | No | Refused |
| Household | EligibilityDecision.household | One-to-many | No | Refused |
| RuleSetVersion | EligibilityDecision.ruleset_version | One-to-many | No | Refused |
| User | EligibilityDecision.decided_by | One-to-many | Yes | Refused |
| User | RuleSetVersion.created_by | One-to-many | No | Refused |
| Store | Listing.store | One-to-many | No | Refused |
| Category | Listing.category | One-to-many | No | Refused |
| User | Listing.safe_confirmed_by | One-to-many | No | Refused |
| User | Listing.created_by | One-to-many | No | Refused |
| Listing | Reservation.listing | One-to-many | No | Refused |
| Household | Reservation.household | One-to-many | No | Refused |
| User | Reservation.made_by | One-to-many | No | Refused |
| User | Reservation.confirmed_by | One-to-many | Yes | Refused |
| User | AuditEvent.actor | One-to-many | Yes | Refused |
| User | EmailLog.user | One-to-many | Yes | Field set to empty |

"Refused" is Django's `PROTECT`: a row that others point to can't be deleted, so history is never lost by accident.

## Modules without tables yet

| Module | State | Tables |
| --- | --- | --- |
| privacy | Started: one shared check for sensitive details in free-text reasons | None yet; privacy-rights workflows come later |
| priority | Planned (US-50 to US-56) | Designed when the stories start |
| review | Planned (US-64 to US-68) | Designed when the stories start |
| reporting | Planned (US-70 to US-72, US-83) | None expected: reports read the other modules |

## Notes

- Each module owns its tables and migrations; other modules use its services and queries ([[Component Diagram]]).
- IDs are UUIDs, except `RuleSetVersion`, `AuditEvent` and `HouseholdDraftEvent`, which use whole-number IDs.
- Money is stored in whole cents (`*_cents`).
- `EligibilityDecision`, `AuditEvent` and `RuleSetVersion` can't be changed after they're saved.
- A reservation's pickup code is unique within its listing.
- Staff search uses PostgreSQL `pg_trgm` and `unaccent` through generated search columns on `Household` and `Member`.
- Not shown: Django, allauth and session tables, Procrastinate's job tables and the `accounts_auth_cache` table used for sign-in rate limits.

## Revisions

| Date | Change | Why |
| --- | --- | --- |
| 2026-11-16 | Redrew the diagram from the code: 15 models (added `HouseholdDraftEvent`), key fields, all 27 foreign keys including the ones to `User`; added the foreign-key table and the modules without tables | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the page listed 14 planned models with no fields and left out every link to `User`, so it no longer matched the database |
