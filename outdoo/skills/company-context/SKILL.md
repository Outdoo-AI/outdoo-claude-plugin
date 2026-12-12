---
name: company-context
description: Look up who someone is, who they report to, what the company sells and to whom, find entities in the knowledge graph, search uploaded documents, or answer how-to questions about Outdoo.
---

- People: `organizations_search_users` (name or email to user ID), `organizations_get_person_manager` (reporting line).
- Company: `organizations_get_company_description`, `organizations_get_company_model`, `organizations_get_company_sources`, `organizations_get_company_target`.
- Entities and history: `organizations_search_graph` for accounts, contacts, deals, leads, participants and their recent calls.
- Documents: `organizations_query_inside_attachment` for questions about uploaded files.
- Saved filters and stages: `organizations_list_categories`, `organizations_list_deal_stages`.
- Product help: `organizations_answer_query_related_to_outdoo_helpdoc` for how-to questions only, never for data questions.

Resolve names to IDs before calling other tools. If a search returns nothing, say so; do not guess an ID.
`organizations_search_graph` is best for finding people, accounts and other entities. For roleplay, performance or deal-list questions, the dedicated tools return better results.
