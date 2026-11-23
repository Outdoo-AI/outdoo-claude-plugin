---
name: pipeline-review
description: Review CRM deals, pipeline health and upcoming meetings. Use for questions about deals closing, high-value deals, stages or owners.
---

1. Run `crms_get_all_pipelines` and `crms_get_all_stages` first when the user refers to a pipeline or stage by name, to get IDs.
2. Use `crms_get_deals_by_close_date_range`, `crms_get_high_value_deals`, `crms_get_deals_by_owner_ids` or `crms_search_deals_by_name` for the list.
3. Add context with `crms_get_deals_with_related_data` and `crms_get_future_meetings_of_deals`.
4. For at-risk calls, link deals to conversations via `conversations_get_crm_associations_of_conversations`, then read `conversations_get_call_customer_insights` for pain points, competitors and budget signals.
5. Use `crms_get_crm_summary_statistics` for totals and conversion.

Answer with a table: deal, stage, value, close date, owner, risk note. Only call a deal at risk when a call or CRM field supports it. The CRM tools are read-only.
Out of scope: if asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say so in one sentence and do not call any tool.
