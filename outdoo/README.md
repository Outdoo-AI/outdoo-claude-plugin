# Outdoo AI plugin for Claude

Outdoo AI is an AI roleplay and training platform for customer-facing teams. This plugin connects Claude Code and Claude Desktop to your Outdoo AI workspace so you can ask about AI roleplay practice, team coaching, customer calls and your CRM pipeline. It is read-only: it reads data your Outdoo account can already view and never changes it.

## What you can ask
- How many roleplay practice sessions did the team complete in the past 14 days?
- How is my team performing so far this month?
- Summarize the two most recent customer calls from the last 30 days.
- What follow-ups am I responsible for from calls this week?
- Which deals are scheduled to close in the next 30 days?

It bundles 7 skills (roleplay insights, team coaching, call recap, conversation search, CRM explorer, pipeline review, company context) covering all 61 tools of the Outdoo MCP server.

## Install
Claude Code:

    claude plugin marketplace add Outdoo-AI/outdoo-claude-plugin
    claude plugin install outdoo@outdoo

Claude Desktop: open Plugins, add the marketplace `Outdoo-AI/outdoo-claude-plugin`, then install Outdoo AI.

## Setup
In Outdoo AI, open Company Settings > Ecosystem > API & MCP and create an API key with Read-Only Access (MCP). Find your workspace ID under Company Settings > Workspaces. Claude asks for both when you install the plugin. The key is stored as a sensitive value and is never written to files.

## What it does and what it sends
The plugin declares one remote MCP server, `https://mcp.outdoo.ai/v1/mcp`, and 7 skills (markdown). It has no hooks, no commands and runs no local code. Your questions are answered by calls to that server, which receives your API key and workspace ID as request headers (`x-api-key`, `x-workspace-id`).

## Limits
Read-only. It reports team-level results and call-level coaching, and does not score or rank named people. It cannot create, update or delete CRM data, send email, or use sources Outdoo cannot filter on, such as Gong.

## Privacy and support
Privacy policy: https://www.outdoo.ai/privacy-policy
Terms: https://www.outdoo.ai/terms-of-service
Help: https://help.outdoo.ai/en/article/outdoo-mcp
Support: support@outdoo.ai

## License
MIT
