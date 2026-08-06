# Plugins

Herb Caudill's plugin marketplace for Codex and Claude.

## Installation

### Codex

In the Codex app:

1. Open **Settings → Plugins**.
2. Click **Add marketplace** and enter `HerbCaudill/plugins`.
3. Install **Beads** from the marketplace.

Or install it with the Codex CLI:

```bash
codex plugin marketplace add HerbCaudill/plugins
codex plugin add beads@herbcaudill
```

Start a new task after installing or updating a plugin.

### Claude

In the Claude Desktop app:

1. Open **Customize → Plugins**.
2. Under **Personal plugins**, click **+ → Add marketplace**.
3. Choose **Add from a repository** and enter `HerbCaudill/plugins`.
4. Install **Beads** from the marketplace.

Or install it with the Claude Code CLI:

```bash
claude plugin marketplace add HerbCaudill/plugins
claude plugin install beads@herbcaudill
```

Start a new conversation after installing or updating a plugin.

## Available plugins

### Beads

Adds the read-only Beads MCP server and teaches supported assistants to use its inline list and detail views for one or more issues.

Codex renders both views inline. Claude Code can query the same tools but currently uses a concise text fallback because it does not render MCP App widgets.

The MCP server is distributed by [`@herbcaudill/beads-ui`](https://www.npmjs.com/package/@herbcaudill/beads-ui).
