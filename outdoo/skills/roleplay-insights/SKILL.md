---
name: roleplay-insights
description: Report on roleplay practice, courses, blitzes and recommended practice for reps. Use for questions about training completion or practice scenarios.
---

Start here for any roleplay or practice question. For "who completed a roleplay in the last N days", call `roleplay_get_roleplay_conversations` with that date range straight away. Do not use `organizations_search_graph` for roleplay data.

1. Use `roleplay_search_roleplay_courses`, `roleplay_search_roleplay_blitzes` or `roleplay_search_roleplay_buyer_bots` to find items by name.
2. Use `roleplay_get_course_assignments`, `roleplay_get_course_sessions` and `roleplay_get_blitz_sessions` for completion and sessions.
3. Use `roleplay_get_roleplay_conversations` for individual practice runs.
4. Use `roleplay_get_all_available_roleplay_bot_type`, `roleplay_get_all_available_roleplay_scenarios`, `roleplay_get_roleplay_bot_details_by_id` and `roleplay_search_roleplay_course_batches` to describe what exists.
5. Use `roleplay_get_employee_recommendations` for what a rep should practise next.

Summarize who practised, what, and how it scored. If a rep has no sessions, say so plainly.
Out of scope: if asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say so in one sentence and do not call any tool.
