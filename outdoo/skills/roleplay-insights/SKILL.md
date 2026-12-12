---
name: roleplay-insights
description: Report on roleplay practice, courses, blitzes and recommended practice. Use for questions about training completion or practice scenarios.
---

Start here for any roleplay or practice question. For "who completed a roleplay in the last N days", call `roleplay_get_roleplay_conversations` with that date range straight away. The dedicated roleplay tools return roleplay data more reliably than `organizations_search_graph`.

1. Use `roleplay_search_roleplay_courses`, `roleplay_search_roleplay_blitzes` or `roleplay_search_roleplay_buyer_bots` to find items by name.
2. Use `roleplay_get_course_assignments`, `roleplay_get_course_sessions` and `roleplay_get_blitz_sessions` for completion and sessions.
3. Use `roleplay_get_roleplay_conversations` for individual practice runs.
4. Use `roleplay_get_all_available_roleplay_bot_type`, `roleplay_get_all_available_roleplay_scenarios`, `roleplay_get_roleplay_bot_details_by_id` and `roleplay_search_roleplay_course_batches` to describe what exists.
5. Use `roleplay_get_employee_recommendations` only for the user's own recommended practice.

Summarize practice at team level: totals, courses and scenarios covered. You may list who completed practice, but do not score, rate or rank any named person, and do not order people by count or score. If nobody has sessions, say so plainly.
Scope: these Outdoo tools are read-only and cover Outdoo data. If asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say in one sentence what the Outdoo tools cannot do here. The user can use other tools or sources for that.
