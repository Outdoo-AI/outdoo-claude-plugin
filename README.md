# Outdoo AI plugin for Claude Code and Claude Desktop (one connector)

One plugin, `claude-code/outdoo/`, serves both. Anthropic's plugin format is shared by Claude Code and Claude Desktop (Cowork); plugins added in Desktop are saved to the account and sync to Claude Code (needs Claude Code 2.1.273+), per Anthropic's plugin docs.
It bundles the Outdoo MCP server (`https://mcp.outdoo.ai/v1/mcp`) and 7 skills covering all 61 tools. The API key and workspace ID are prompted at install via `userConfig` (key stored as sensitive); nothing is written to files.

Create the key under Company Settings > Ecosystem > API & MCP (Read-Only Access (MCP) is enough).

## Install
Claude Code:

    claude plugin marketplace add /path/to/outdoo-claude-plugin/claude-code
    claude plugin install outdoo@outdoo

Claude Desktop: Plugins > add the same marketplace (push `claude-code/` to a git repo first so it has a URL). Not yet tested in Desktop.

## Fallback: `claude-desktop/outdoo.mcpb`
Only if a Desktop version has no plugin support. A Desktop Extension (tools only, no skills) that bundles `mcp-remote@0.16.6` to add the headers. Rebuild: `(cd outdoo-mcpb && npm ci) && npx @anthropic-ai/mcpb pack outdoo-mcpb outdoo.mcpb` (run in `claude-desktop/`). `npm ci` installs `mcp-remote` into `outdoo-mcpb/node_modules`, which the manifest's `entry_point` runs; packing without it produces an extension that cannot start.

## Status
Validated only (`claude plugin validate`, `mcpb validate`). No real key used; install and run "summarize my last 2 meetings" before sharing.
