---
name: team-coaching
description: Show how a team is performing and where to coach, using team totals, scorecard criteria, win/loss patterns and evidence from individual calls. Use for team-level performance and coaching questions.
---

1. Use `organizations_search_users` and `organizations_get_person_manager` only to identify a team or reporting line.
2. Use `performance_get_team_performance` for team totals and `performance_get_scorecard_performance` for scorecard criteria across the team. Use `performance_get_crm_win_loss_analytics` for win/loss patterns.
3. For coaching on a specific call, find it with the call tools, then cite its key points or customer insights.

Output: team strengths, two or three coaching focus areas for the team, and call evidence for each.

Scope rules:
- Report team totals and averages only. Do not produce a score, rating, grade or ranking for any named person, and do not order people by a metric.
- Coaching notes about one call or one piece of work are fine. Do not turn them into a score for the person.
- If asked to score, rank or compare named people, say Outdoo reports team-level results and call-level coaching, and offer the team view instead.
- Do not call `performance_get_employee_performance` or `performance_get_performance_trend` for a named person.
Scope: these Outdoo tools are read-only and cover Outdoo data. If asked to delete, update, create or send anything (CRM changes, emails), or for data from a source Outdoo cannot filter on (such as Gong), say in one sentence what the Outdoo tools cannot do here. The user can use other tools or sources for that.
