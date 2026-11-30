---
name: liqvity-sell
description: Use when the user wants to set up, edit or submit a new sale (sell fund positions) on Liqvity, upload capital account statements or other PDFs to a draft, or add/replace documents in a live sale's data room.
---

# Setting up a Liqvity sale

All steps use the `liqvity` MCP tools. Writes need the user's explicit confirmation first.

## Flow

1. **Find or start a draft.** `list_sale_drafts`; resume one with `get_sale_draft`, or (after confirming) `create_sale_draft` → returns `sale_id`.
2. **Upload documents.** For each PDF:
   - `request_upload` → `upload_url` + `upload_token`.
   - Upload with an HTTP PUT, e.g. `curl -sS -T "path/to/file.pdf" "<upload_url>"`. Quote the URL. Never echo it to the user or log it elsewhere.
   - `add_sale_draft_file` with the `upload_token` (draft must be on the documents step). Optionally pin fund and document type.
   - Liqvity reads the file and may fill fund figures — re-read with `get_sale_draft` and show the user what changed.
3. **Edit the draft.** `get_sale_draft`, change the returned draft object, send the **whole** object back with its `revision` to `save_sale_draft`. On a revision conflict (edited in the web app meanwhile), fetch again and reapply — never overwrite blindly.
4. **Review with the user.** Summarise sale type, each fund and its figures, document assignments, terms and description. Flag anything missing.
5. **Submit** with `submit_sale_draft` only on an explicit yes. If the fund count differs from the one chosen at the start, ask the user and pass both counts.

`discard_draft_sale` deletes an unsubmitted draft — confirm first.

## Live data room

To add or replace a document in a live sale: `request_upload` → PUT → `add_data_room_document` (confirm first; buyers may see it once published). Uploaded documents are never hard-deleted.
