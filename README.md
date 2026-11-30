# Liqvity plugin for Claude

Connects Claude to Liqvity (https://app.liqvity.com) through its MCP server, with skills and commands for buyers and sellers of private-equity secondaries.

## Contents

- `.mcp.json` — the `liqvity` MCP server (`https://app.liqvity.com/api/mcp`, OAuth sign-in).
- `skills/liqvity-deals` — action queue, deals, data room, bids, seller decisions, with confirm-before-write rules.
- `skills/liqvity-sell` — sale setup: drafts, PDF uploads, submission, live data-room documents.
- `commands/` — `/liqvity:queue`, `/liqvity:deal <deal>`, `/liqvity:ask <deal> <question>`.

## Install (Claude Code)

```
/plugin marketplace add /path/to/claude-plugin
/plugin install liqvity@liqvity
```

Then run `/mcp`, choose `liqvity` and sign in to Liqvity in the browser. For a local or staging server, change the `url` in `.mcp.json`.

## What it runs and sends

The plugin contains no code. It connects Claude to one remote server, `https://app.liqvity.com/api/mcp`, which the user signs in to with their own Liqvity account (OAuth). Tool calls and their results travel between Claude and that server only, under the user's account and permissions. The `liqvity-sell` skill may upload a PDF the user chooses with an HTTP PUT to a short-lived upload link that the server returns.

Privacy policy: https://liqvity.com/legal/privacy/
Support: https://liqvity.com
