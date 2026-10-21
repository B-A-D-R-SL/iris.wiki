Iteration 2 delivered one user story: [US-11 B.A.D.R. set up as the first store](https://github.com/B-A-D-R-SL/iris/issues/439) ([#606](https://github.com/B-A-D-R-SL/iris/pull/606)). The rest of the iteration was setup and design work.

> As B.A.D.R., I want to exist as a store in Iris so that I can post my own surplus like any partner.

| Acceptance criterion | Checked by |
| --- | --- |
| Store with name, address (street number, street, unit, city, postal code), phone, email, opening hours, pickup instructions, `is_badr` and `is_active` | `test_store_persists_every_us11_field`, `test_store_defaults_and_optional_address_fields`, `test_store_rejects_invalid_required_details` |
| B.A.D.R. store created by the seed with `is_badr` = true | `test_seed_creates_one_active_badr_store_and_is_idempotent`, `test_seed_leaves_partner_store_unchanged`, `test_database_allows_only_one_badr_store` |
| Admin can see and edit it in the Django admin site | `test_local_admin_can_see_and_edit_store_in_django_admin`, `test_non_admins_have_no_store_admin_permissions` |

All of these pass in CI. B.A.D.R.'s sign-off isn't recorded on the issue yet.
