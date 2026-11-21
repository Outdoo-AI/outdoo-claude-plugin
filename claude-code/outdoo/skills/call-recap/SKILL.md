---
name: call-recap
description: Recap customer calls, pull action items and follow-ups, or find calls about a topic. Use when the user asks what happened on a call or what they owe someone.
---

1. Use `organizations_search_users` first if the user names a person, to get the user ID.
2. For "my last N calls", use `conversations_get_conversation_summaries_by_fields` with a small `limit` and a date range.
3. For follow-ups, use `conversations_get_next_steps`. For takeaways, use `conversations_get_key_points`.
4. For "calls about X", use `conversations_get_conversations_ids_by_vector_search`, then pass the IDs as `conversation_ids` to the tools above.
5. Use `conversations_get_conversations_by_fields` (full transcripts) only when asked, with `limit` 1 to 5.

Present a short summary per call: who, when, outcome, next steps with owners and due dates.
Stop if no calls match; say so and suggest widening the date range. Read-only: never claim to update the CRM.
