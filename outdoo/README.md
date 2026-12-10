# Outdoo AI plugin for Claude

Outdoo AI is an AI roleplay and training platform for customer-facing teams. This plugin connects Claude to your Outdoo AI workspace so you can ask about AI roleplay practice, team coaching, customer calls and your CRM pipeline. It is read-only: it reads data your Outdoo account can already view and never changes it.

## What you can ask
- How many roleplay practice sessions did the team complete in the past 14 days?
- How is my team performing so far this month?
- Summarize the two most recent customer calls from the last 30 days.
- What follow-ups am I responsible for from calls this week?
- Which deals are scheduled to close in the next 30 days?

It bundles 7 skills (roleplay insights, team coaching, call recap, conversation search, CRM explorer, pipeline review, company context).

## Sign in
When you first use it, Claude asks you to sign in to Outdoo AI. You pick a workspace and approve read-only access. No key is copied or stored in the plugin, and you can disconnect at any time from the connected apps list in your Outdoo AI settings.

## What it sends
The plugin connects to one remote Outdoo AI server and includes 7 skills written in markdown. It has no hooks, no commands and runs no local code. Your questions are answered by calls to that server, using the access you approved at sign in.

## Limits
Read-only. It reports team-level results and call-level coaching, and does not score or rank named people. It cannot create, update or delete CRM data, send email, or use sources Outdoo cannot filter on.

## License
MIT
