---
name: conversation-search
description: Find calls and meetings by title, topic or CRM link, and pull their topics, customer insights and transcripts. Use when the user wants calls about something rather than a date range.
---

1. Title words or names: `conversations_get_conversations_ids_by_title_search`.
2. Topics inside the transcript: `conversations_get_conversations_ids_by_vector_search`.
3. Calls tied to a deal, contact or account: `conversations_get_crm_associations_of_conversations`.
4. With IDs in hand: `conversations_get_conversation_topics` (topic timeline), `conversations_get_call_customer_insights` (pain points, competitors, budget, decision process), `conversations_get_conversations_by_fields` (transcripts, limit 1 to 5).

Prefer the narrow tools over full transcripts. State the date range and filters you used.
Scope: these Outdoo tools are read-only and cover Outdoo data. If asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say in one sentence what the Outdoo tools cannot do here. The user can use other tools or sources for that.
