---
name: rep-coaching
description: Show how a rep or team is performing and where to coach. Use for scorecards, trends, win/loss analysis and manager questions.
---

1. Resolve people with `organizations_search_users`; use `organizations_get_person_manager` for reporting lines.
2. Use `performance_get_employee_performance` for one rep, `performance_get_team_performance` for a team, and `performance_get_performance_trend` for change over time.
3. Use `performance_get_scorecard_performance` for scorecard criteria and `performance_get_crm_win_loss_analytics` for win/loss patterns.
4. Back each coaching point with a call: find it with the call tools, then cite the key points or customer insights.

Output: strengths, two or three coaching focus areas, and the call evidence for each. Do not rank people on a single metric without saying what was measured and over what dates.
Out of scope: if asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say so in one sentence and do not call any tool.
