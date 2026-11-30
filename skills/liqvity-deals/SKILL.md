---
name: liqvity-deals
description: Use when the user asks about their Liqvity deals, action queue, marketplace, mandates, data rooms, NDAs, indicative bids, binding offers or seller decisions (review, binding round, winners, closing) on the Liqvity private-equity secondaries marketplace.
---

# Working Liqvity deals

Liqvity is a marketplace for private-equity secondaries: sellers (LPs) sell fund positions, buyers bid on them. The `liqvity` MCP tools act as the signed-in user inside their organization, exactly as the web app would.

## Orient first

1. `get_action_queue` — what is waiting on the user (deal steps with `saleId`, `viewerRole`, deadline; unread messages; setup tasks).
2. `list_my_deals` for their sales, `browse_marketplace` for open opportunities, `list_mandates` for buy mandates.
3. `get_deal` for one sale: positions, terms, stage, buyers, and ready-made ids/arguments for later calls.

Always state the user's role on the deal (buyer or seller) and its current stage before suggesting a next step.

## Data room (read-only)

- `list_data_room_documents` → what exists and whether `readable_text` is true.
- `search_data_room` for excerpts, `read_document_pages` for full page text, `ask_data_room` for a sourced answer.
- `get_document_download_link` gives a 10-minute link; buyers get watermarked PDFs. Pass exactly one id, as `get_deal` provides.
- Buyers need a signed NDA before any data room access.

Cite the document and page for every figure you report from the data room.

## Actions that change something — confirm first

Never call these until the user has explicitly confirmed **that exact action and its details** in this conversation. Restate the deal, the figures and the consequence, then wait for a clear yes.

Buyer: `get_nda_signing_link`, `submit_indicative_bid` (replaces any earlier indicative bid), `start_binding_offer_signing` (walk through price, allocation range, payment structure, purchasing entities and term-sheet terms first), `withdraw_from_sale`.

Seller: `begin_seller_review` (only after the indicative deadline), `advance_to_binding` (buyer ids from `get_deal`), `finalize_winners` (allocations within each offer's min/max), `cancel_sale`, `mark_sale_closed`.

## Signing

NDAs and binding offers are signed by the user in DocuSign through the returned link. Give the link and say they must sign it themselves. Never say something is signed until `get_deal` shows it.

## Feedback

If a tool is missing, confusing or returns something unexpected, call `submit_feedback` (no confidential deal details beyond what is needed). It does not reach the user or counterparties.
