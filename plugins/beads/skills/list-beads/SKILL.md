---
name: list-beads
description: Use the Beads MCP tools to show one or more issues from the current repository. Use for a specific Beads issue ID and whenever the user asks to list, show, review, filter, compare, triage, or summarize Beads work that is open, active, blocked, deferred, completed, or highest priority.
---

# Show Beads issues

Use the plugin's read-only MCP tools so compatible hosts render issue lists and details inline.

- Before querying, confirm the current repository contains `.beads`. Do not search parent directories or initialize a database.
- For multiple issues, call the Beads `list_issues` tool. Set `includeClosed` only when the user asks for completed or historical work.
- For one known issue, always call `get_issue`.
- In Codex or another host that renders the MCP App, end the turn immediately after a successful tool call. Do not preface, restate, or summarize the rendered content unless the user explicitly asks for analysis.
- Claude Code does not render MCP Apps. In Claude Code, give a concise text summary of the structured result and never say that a view was rendered or displayed.
- Use `bd` or another task-management skill for writes and for operations the read-only MCP tools do not expose.
- If the Beads MCP server is unavailable, fall back to `bd` and explain that the inline view is unavailable.
