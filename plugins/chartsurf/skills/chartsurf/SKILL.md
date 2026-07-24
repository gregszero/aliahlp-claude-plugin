---
name: chartsurf
description: >
  Connect a founder's Postgres database (or CSV) to chart.surf, explore it
  with read-only SQL through the remote MCP server, and publish live
  hosted charts and dashboards. Use when asked to analyze a database,
  build charts from one, or set up chart.surf.
---

# Using chart.surf

chart.surf hosts a remote MCP server that gives you tools to explore a
connected Postgres database, run read-only SQL, and publish live charts
at unguessable URLs.

## Setup (once)

This plugin already declares the MCP server, so there is nothing to register —
restart your client if the chart.surf tools aren't listed yet.

1. Authentication. In Claude Code and claude.ai the server signs you in over
   OAuth on the first tool call. Claude in Slack (Claude Tag) instead needs a
   Bearer credential on the Access bundle — see this repository's README.
   Other paths, including a headless RFC 8628 device flow, are at
   https://chart.surf/auth.md
2. Give it data: `create_connection` for live Postgres (walk the
   preflight checklist in https://chart.surf/agents.md section 3 first —
   reachability, TLS, read-only role, RLS policies) or `import_csv`.

Not using a plugin-aware client? https://chart.surf/add-mcp-to has the exact
setup for Cursor, Codex, ChatGPT, VS Code, Gemini CLI, opencode, Antigravity
and Windsurf.

## Working with data

- `list_connections` → `get_schema` → `get_catalog` to orient yourself.
  If `get_catalog` returns a `context_note`, ask your user for business
  context and store it with `set_connection_context` — the catalog
  re-analyzes with it and becomes significantly more accurate.
- `run_query`: one read-only statement per call, 15s timeout, ~2MB cap.
  Aggregate in SQL.
- `create_chart`: SQL + Vega-Lite spec (omit `data`; rows are injected
  server-side, and a platform theme is merged under the spec — do not set
  colors or fonts unless asked). Returns a live `/c/<slug>` URL that
  refreshes on an interval.
- Compose reports with `create_dashboard` / `add_chart_to_dashboard` /
  `add_text_to_dashboard`.
- `duplicate_chart` / `duplicate_dashboard`: spin off a private copy to
  iterate on without touching the original.

Your token acts within one account; if it has **viewer** access the write
tools are blocked (you can still explore and query).

## When something is off

Call `diagnose_connection` whenever a connection errors or queries return
0 rows you did not expect — it checks reachability, TLS, credentials,
read-only status, table access and row-level security in one shot and
tells you the fix. Full guide: https://chart.surf/agents.md
