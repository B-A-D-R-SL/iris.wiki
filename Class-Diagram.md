The classes inside each built backend module, and how they use each other. It matches `main`. Module boundaries are on [[Component Diagram]] and the tables on [[ER Diagram]].

## How to read it

The backend follows Django's style: **services and queries are module-level functions, not classes**. Each `services.py`, `queries.py` or `policies.py` file is drawn as one box named after its file (`households_services` is `backend/modules/households/services.py`) and lists its main public functions. Each module's `domain/` folder is one box (`households_domain`; the stores box is `store_rules`, its only domain file).

| Label | Meaning |
| --- | --- |
| `<<model>>` | Django model (a table); only key fields are shown, all fields are on [[ER Diagram]] |
| `<<service>>` | Writes and transactions (`services.py` and other service files) |
| `<<query>>` | Read-only access (`queries.py`) |
| `<<domain>>` | Pure business rules (`domain/`), with no Django or database code |
| `<<policy>>` | Who may do what (`policies.py`), built on the role checks in `accounts.queries` |
| `<<dataclass>>` | Value object passed between layers |
| `<<Protocol>>` | Interface; the classes that implement it are swappable (real provider, local emulator, test fake) |
| `<<enumeration>>` | Fixed set of values |
| `<<queryset>>` | Custom Django queryset; here it refuses updates and deletes |
| `<<task>>` | Background jobs run by the Procrastinate worker (`tasks.py`) |
| No label | Ordinary class (adapters, retry strategy) or helper file (`notifications_rendering`) |

| Arrow | Meaning |
| --- | --- |
| `"*" --> "1"` | Foreign key, from the table that holds it |
| `*--` | Composition: members are deleted with their household |
| `..>` | Calls or uses |
| `..|>` | Implements an interface |

API views and serializers aren't shown; the generated OpenAPI schema at `/api/docs/` documents them. The planned modules (priority, review, reporting) have no classes yet.

## Accounts and stores

```mermaid
classDiagram
    class User {
        <<model>>
        +uuid id
        +string email
        +UserRole role
        +string preferred_language
    }
    class UserRole {
        <<enumeration>>
        BENEFICIARY
        STORE_STAFF
        STORE_MANAGER
        INTAKE_WORKER
        ADMIN
    }
    class Invitation {
        <<model>>
        +string email
        +UserRole role
        +string token_hash
        +datetime expires_at
        +datetime accepted_at
    }
    class accounts_services {
        <<service>>
        +create_invitation()
        +reissue_store_manager_invitation()
        +accept_invitation()
    }
    class accounts_queries {
        <<query>>
        +is_admin()
        +is_intake_staff()
        +invitation_is_usable()
    }
    class Store {
        <<model>>
        +string name
        +json opening_hours
        +bool is_badr
        +bool is_active
        +clean_fields()
    }
    class PartnerApplication {
        <<model>>
        +string business_name
        +string contact_email
        +list goods_categories
        +string status
        +clean_fields()
    }
    class stores_services {
        <<service>>
        +submit_application()
        +approve_application()
        +reject_application()
        +resend_approval_invitation()
        +update_store()
        +deactivate_store()
        +reactivate_store()
        +ensure_badr_store()
    }
    class stores_queries {
        <<query>>
        +partner_applications()
        +staff_stores()
        +staff_store()
        +deactivation_preview()
        +for_listing_post()
    }
    class store_rules {
        <<domain>>
        +weekly_hours_errors()
        +schedule_with_notes()
        +clean_reason()
        +changed_fields()
    }
    class DeactivationResult {
        <<dataclass>>
        +Store store
        +int listings_cancelled
        +int reservations_cancelled
    }

    User "*" --> "0..1" Store : store
    Invitation "*" --> "0..1" Store : store
    Store "0..1" --> "0..1" PartnerApplication : application
    User ..> UserRole
    Invitation ..> UserRole
    accounts_services ..> Invitation : creates and accepts
    accounts_services ..> User : creates
    stores_services ..> PartnerApplication : decides
    stores_services ..> Store : creates and updates
    stores_services ..> accounts_services : invites the store manager
    stores_services ..> store_rules
    stores_services ..> DeactivationResult : returns
    stores_queries ..> Store
```

Approving an application creates the store and the manager's invitation in one transaction. Deactivating a store also cancels its open listings and their reservations through the listings and reservations services (see [[Component Diagram]]).

## Households, income evidence and eligibility

```mermaid
classDiagram
    class Household {
        <<model>>
        +string status
        +string channel
        +string member_number
        +datetime expires_at
        +bool has_data_processing_consent
        +clean()
    }
    class Member {
        <<model>>
        +string first_name
        +string last_name
        +date date_of_birth
        +string relation
        +clean()
    }
    class HouseholdDraftEvent {
        <<model>>
        +string action
        +string actor_role
        +datetime created_at
    }
    class households_services {
        <<service>>
        +create_walk_in()
        +update_draft()
        +submit_walk_in()
        +locked_duplicate_check()
        +change_suspension()
        +lock_approved_household()
    }
    class households_approval_services {
        <<service>>
        +decision_summary()
        +approve_walk_in()
    }
    class households_notice_services {
        <<service>>
        +record_walk_in_notice()
    }
    class households_queries {
        <<query>>
        +eligibility_inputs()
        +decision_evidence()
        +search_for_staff()
        +find_possible_duplicates()
        +household_for_staff()
        +approved_household_id()
    }
    class households_policies {
        <<policy>>
        +can_manage_walk_ins()
        +can_suspend_households()
        +is_editable_walk_in()
        +can_open_household()
    }
    class households_domain {
        <<domain>>
        +normalize_person()
        +validate_birth_date()
        +is_adult()
        +approved_expiry()
        +expiry_for_status()
        +normalize_address()
        +notice_name_matches()
    }
    class DecisionSummary {
        <<dataclass>>
        +int household_size
        +int total_income_cents
        +int threshold_cents
        +bool eligible
        +bool will_go_to_review
        +date valid_until
    }
    class EligibilityInputs {
        <<dataclass>>
        +Household household
        +int household_size
        +int adult_count
        +list adult_incomes_cents
    }
    class IncomeNotice {
        <<model>>
        +string status
        +string source
        +string file_ref
        +int tax_year
        +int total_income_cents
        +datetime superseded_at
        +has_file()
    }
    class documents_services {
        <<service>>
        +notice_limits()
        +prepare_staff_notice()
        +save_prepared_notice()
        +discard_prepared_notice()
        +record_staff_notice()
        +issue_file_link()
        +open_file()
    }
    class documents_queries {
        <<query>>
        +current_notices()
    }
    class documents_domain {
        <<domain>>
        +parse_entry()
        +detect_file_type()
    }
    class FiledNotice {
        <<dataclass>>
        +int tax_year
        +int total_income_cents
        +string name_on_notice
        +date notice_date
        +bool seen_in_person
    }
    class DidNotFile {
        <<dataclass>>
        +string reason
    }
    class EligibilityDecision {
        <<model>>
        +int household_size
        +list adult_incomes_cents
        +int household_income_cents
        +int threshold_cents
        +bool eligible
        +string decided_by_type
        +save()
        +delete()
    }
    class ImmutableDecisionQuerySet {
        <<queryset>>
        +update()
        +delete()
    }
    class eligibility_services {
        <<service>>
        +preview_for_household()
        +decide_for_household()
    }
    class eligibility_queries {
        <<query>>
        +automatic_decision_matches_audit()
    }
    class eligibility_domain {
        <<domain>>
        +decide()
    }
    class Decision {
        <<dataclass>>
        +bool eligible
        +int household_income_cents
        +int threshold_cents
        +int family_size_used
    }
    class privacy_services {
        <<service>>
        +household_reason_contains_sensitive_data()
    }

    Household "1" *-- "*" Member
    HouseholdDraftEvent "*" --> "1" Household
    IncomeNotice "*" --> "1" Member
    EligibilityDecision "*" --> "1" Household
    ImmutableDecisionQuerySet ..> EligibilityDecision : refuses update and delete
    households_services ..> Household : writes
    households_services ..> HouseholdDraftEvent : records
    Household ..> households_domain : validates
    Member ..> households_domain : validates
    households_approval_services ..> households_domain
    households_notice_services ..> households_domain
    households_services ..> households_policies
    households_services ..> privacy_services : checks reasons
    households_approval_services ..> eligibility_services : decide_for_household
    households_approval_services ..> DecisionSummary : returns
    households_notice_services ..> documents_services : records notices
    households_queries ..> documents_queries : current notices
    households_queries ..> EligibilityInputs : returns
    documents_services ..> IncomeNotice : writes
    documents_services ..> documents_domain : parse_entry
    documents_domain ..> FiledNotice
    documents_domain ..> DidNotFile
    eligibility_services ..> households_queries : eligibility_inputs
    eligibility_services ..> eligibility_domain : decide
    eligibility_services ..> EligibilityDecision : saves
    eligibility_domain ..> Decision : returns
```

Approval reads the household's confirmed income through `households_queries.eligibility_inputs`, asks eligibility for a decision, and saves the decision, the household's new status and the audit event in one transaction. A decision can't be changed afterwards: `EligibilityDecision.save()` and `delete()` refuse it, and so does a database trigger.

## Goods and reservations

```mermaid
classDiagram
    class Category {
        <<model>>
        +string code
        +string name_fr
        +string name_en
        +bool is_food
        +int default_value_cents
        +bool is_active
    }
    class categories_services {
        <<service>>
        +create_category()
        +update_category()
        +save_category()
        +get_or_create_category()
    }
    class categories_queries {
        <<query>>
        +list_active_categories()
        +list_all_categories()
        +for_listing_post()
        +get_category()
    }
    class categories_domain {
        <<domain>>
        +validate_default_value()
    }
    class Listing {
        <<model>>
        +string title
        +int quantity_total
        +int quantity_reserved
        +int max_per_household
        +datetime pickup_start
        +datetime pickup_end
        +string photo_ref
        +string status
    }
    class listings_services {
        <<service>>
        +post_listing()
        +take_units()
        +release_units()
        +lock_listings()
        +cancel_all_for_store()
    }
    class listings_queries {
        <<query>>
        +browse_listings()
        +reservable_listing()
        +pickup_listings()
        +open_listing_counts()
        +cancellation_details()
        +photo_read_urls()
    }
    class listings_domain {
        <<domain>>
        +check_posting()
        +check()
        +read_settings()
        +end_of_local_day()
    }
    class ListingInput {
        <<dataclass>>
        +string title
        +int quantity
        +datetime pickup_start
        +datetime pickup_end
        +bool safe_and_allowed
    }
    class PostingLimits {
        <<dataclass>>
        +int quantity_max
        +int max_per_household
        +int pickup_max_minutes
        +int photo_max_bytes
    }
    class Refusal {
        <<dataclass>>
        +string field
        +string code
        +dict params
    }
    class SafetySettings {
        <<dataclass>>
        +list prohibited_codes
        +int best_before_margin_days
    }
    class SafetyChecker {
        <<Protocol>>
    }
    class ListingPhotoStore {
        <<Protocol>>
        +put_image()
        +delete()
        +read_link()
        +read_links()
    }
    class Reservation {
        <<model>>
        +int quantity
        +string pickup_code
        +string status
        +string made_by_type
        +datetime picked_up_at
    }
    class reservations_services {
        <<service>>
        +reserve()
        +confirm_pickup()
        +cancel_open_for_household()
        +cancel_for_cancelled_listings()
    }
    class reservations_queries {
        <<query>>
        +lookup_pickup()
        +confirmable_pickup()
        +describe_pickup()
        +household_count_for_listings()
    }
    class reservations_domain {
        <<domain>>
        +new_pickup_code()
        +read_max_active()
        +refusals()
        +normalize_code()
        +window_refusal()
    }
    class Holding {
        <<dataclass>>
        +int active_reservations
        +int quantity_on_listing
    }
    class Pickup {
        <<dataclass>>
        +string title
        +int quantity
        +string pickup_code
        +datetime pickup_start
        +datetime pickup_end
    }

    Listing "*" --> "1" Category
    Reservation "*" --> "1" Listing
    categories_services ..> Category : writes
    categories_services ..> categories_domain
    listings_services ..> Listing : writes
    listings_services ..> listings_domain : check_posting
    listings_services ..> categories_queries
    listings_services ..> SafetyChecker : checks goods
    listings_services ..> ListingPhotoStore : stores photos
    listings_domain ..> ListingInput
    listings_domain ..> PostingLimits
    listings_domain ..> Refusal : returns
    listings_domain ..> SafetySettings
    reservations_services ..> Reservation : writes
    reservations_services ..> listings_services : take_units
    reservations_services ..> reservations_domain
    reservations_domain ..> Holding
    reservations_queries ..> Pickup : returns
```

Reserving locks the household row (`households_services.lock_approved_household`), takes the units with one conditional update (`listings_services.take_units`) and saves the reservation in the same transaction, so two households can never get the last unit.

## Shared modules and adapters

```mermaid
classDiagram
    class RuleSetVersion {
        <<model>>
        +string rule_type
        +int version
        +json values
        +datetime effective_from
        +save()
        +delete()
    }
    class ImmutableRuleSetVersionQuerySet {
        <<queryset>>
        +update()
        +delete()
    }
    class rules_services {
        <<service>>
        +publish()
    }
    class rules_queries {
        <<query>>
        +active()
        +household_suspension_reason_max_length()
        +notification_policy()
    }
    class rules_domain {
        <<domain>>
        +validate_rule_values()
    }
    class AuditEvent {
        <<model>>
        +string actor_role
        +string action
        +string target_type
        +string target_id
        +json metadata
        +datetime created_at
    }
    class audit_services {
        <<service>>
        +record()
        +record_household_views()
    }
    class audit_queries {
        <<query>>
        +search_events()
    }
    class EmailLog {
        <<model>>
        +string to_email
        +string template_key
        +string status
        +int attempts
        +datetime sent_at
    }
    class notifications_services {
        <<service>>
        +send()
        +queue_set_password_email()
        +queue_household_status_email()
        +fail_interrupted_delivery()
    }
    class notifications_tasks {
        <<task>>
        +send_email()
        +send_household_status_email()
        +deliver_household_status_email()
        +cleanup_email_jobs()
    }
    class EmailRetryStrategy {
        +get_retry_decision()
    }
    class notifications_rendering {
        +render()
        +validate_context()
    }
    class Mailer {
        <<Protocol>>
        +send()
    }
    class SmtpMailer
    class AzureMailer
    class FakeMailer
    class FileStore {
        <<Protocol>>
        +put()
        +read()
        +delete()
    }
    class AzureBlobFileStore
    class InMemoryFileStore
    class ListingPhotoStore {
        <<Protocol>>
    }
    class BlobPhotoStore {
        +put_image()
        +delete()
        +read_link()
        +read_links()
    }

    ImmutableRuleSetVersionQuerySet ..> RuleSetVersion : refuses update and delete
    rules_services ..> rules_domain : validate_rule_values
    rules_services ..> RuleSetVersion : publishes
    rules_services ..> audit_services : record
    rules_queries ..> RuleSetVersion : reads the active version
    audit_services ..> AuditEvent : appends
    audit_queries ..> AuditEvent
    notifications_services ..> EmailLog : writes
    notifications_services ..> notifications_tasks : queues after commit
    notifications_tasks ..> notifications_rendering
    notifications_tasks ..> EmailRetryStrategy
    notifications_tasks ..> Mailer : sends
    SmtpMailer ..|> Mailer
    AzureMailer ..|> Mailer
    FakeMailer ..|> Mailer
    AzureBlobFileStore ..|> FileStore
    InMemoryFileStore ..|> FileStore
    BlobPhotoStore ..|> ListingPhotoStore
```

`documents_services` stores notices through `FileStore`. Listing photos use their own interface, `ListingPhotoStore`, because they're shown to households through short-lived links while notices are only downloaded by staff through Iris. The Procrastinate worker runs `notifications_tasks`; settings choose each adapter (`MAILER_ADAPTER`, `FILE_STORE_BACKEND`).

## Revisions

| Date | Change | Why |
| --- | --- | --- |
| 2026-11-16 | New page: classes, services, queries, domain rules and adapters of every built module | [FIX-18 (#644)](https://github.com/B-A-D-R-SL/iris/issues/644): the sidebar linked to a Class Diagram page that didn't exist, and the rubric asks for class diagrams consistent with the code |
