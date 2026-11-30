---
description: Show what is waiting on you in Liqvity, most urgent first
---

Call the `liqvity` MCP tool `get_action_queue`. Present the items grouped by deal, most urgent deadline first, with the user's role, the stage and the exact next step for each. For deal items, fetch `get_deal` only where needed to explain the next step. Do not take any action; offer the next steps instead.
