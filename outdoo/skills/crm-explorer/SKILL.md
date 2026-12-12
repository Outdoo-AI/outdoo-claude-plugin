---
name: crm-explorer
description: Browse CRM accounts, contacts, deals, pipelines, stages, owners and custom fields. Use for lookups and lists that are not a pipeline-health review.
---

- Accounts: `crms_get_all_accounts`, `crms_get_accounts_by_ids`, `crms_get_accounts_with_related_data`, `crms_search_accounts_by_name`.
- Contacts: `crms_get_all_contacts`, `crms_get_contacts_by_ids`, `crms_get_contacts_by_account_ids`, `crms_get_contacts_with_related_data`, `crms_search_contacts_by_name_email`.
- Deals: `crms_get_all_deals`, `crms_get_deals_by_ids`, `crms_get_deals_by_owner_ids`, `crms_get_deals_by_pipeline_ids`, `crms_get_deals_by_stage_ids`, `crms_get_deals_by_close_date_range`, `crms_get_deals_with_related_data`, `crms_get_high_value_deals`, `crms_get_future_meetings_of_deals`, `crms_search_deals_by_name`.
- Metadata: `crms_get_all_pipelines`, `crms_get_all_stages`, `crms_get_all_owners`, `crms_get_crm_summary_statistics`, `crms_get_available_crm_custom_fields_and_enums`.

Search by name first, then fetch by ID. Use small limits. All CRM tools are read-only; never say a record was changed.
Scope: these Outdoo tools are read-only and cover Outdoo data. If asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say in one sentence what the Outdoo tools cannot do here. The user can use other tools or sources for that.
