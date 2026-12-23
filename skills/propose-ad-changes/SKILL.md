---
name: propose-ad-changes
description: Submit Amazon, eBay and Walmart (US) changes through WisePPC. Use when analysis points at pause/enable, bid, budget, negatives, bid strategy, creating or deleting campaigns, ad groups, ads, targets or portfolios, Amazon Ads rules, Brand Store page ASINs, A+ content, creative assets, eBay Promoted Listings, eBay listings or replies to eBay buyers, Walmart items, prices, inventory, orders or returns, seller listing edits (title, bullets, price, quantity, create, delete) or a Multi-Channel Fulfillment cancel, or when a submitted change failed and needs fixing. By default every change waits for a person's approval in WisePPC; the connection's permissions decide whether one is sent directly instead.
---

# Propose Ad Changes

## When to use

- User asks what to change, or analysis points at a concrete ads action
- Pause/enable campaigns, ad groups, keywords, or product targets
- Adjust bids (campaign, ad group, keyword, product target, placement)
- Change budgets (daily campaign budgets)
- Add negative keywords or negative product targets
- Update bid strategies or placement adjustments
- Create, update, attach or detach Amazon Ads rules (`ads.rules.*`)
- Create or delete campaigns, ad groups, ads, targets, or create and update portfolios
- Edit the ASINs on a Brand Store page draft, or upload a creative asset
- Edit a seller listing (title, bullets, description, price, quantity), create or delete a listing
- Create, update or submit A+ content
- Change eBay Promoted Listings or eBay listings, or reply to an eBay buyer message
- Change Walmart items, prices, inventory or lag times, or act on Walmart orders or returns
- Cancel a Multi-Channel Fulfillment order
- Fix a change that failed (see "Fix a Failed Change")

## How writes work

Changes follow the connection's permissions, for a sign-in (OAuth) connection and an API key alike. Each write operation is one of:

- **gated** (the default for every write on what the connection reads) — a person approves it in the WisePPC webapp; nothing is sent to Amazon, eBay or Walmart until then,
- **direct** — queued and sent **without review**, only where an owner or admin set that operation to direct, or
- **off** — refused.

Owners and admins set these per operation in **AI Integration → Connections & Permissions**; a change applies on the next call. `submit_mutation` cannot ask for a mode, and a request that names a `mode` is refused (`mode_not_accepted`). If operations in one call resolve to different modes, the call answers `split_request` — send them in separate calls. Approving is human-only; you cannot approve.

Explain the actual path to the user without promising that every change waits for approval. **Treat a direct grant as live:** double-check the numbers before submitting, because no one reviews it first. A permission is not an instruction: submit only the changes the user asked for.

## Critical Rules

1. **Read `key_grants` first** (from `get_session_context`) to see how writes are handled. Do not discover your limits by being refused. `write_default` is `gated` (every write on what the connection reads waits for a person) or `off` (only the operations listed are allowed); the `write_for_*` lists hold the exceptions (direct or off). `get_session_context(section="grants")` shows each profile's and marketplace's operations and modes; an empty list for one kind says nothing about another.

2. **Read the entity first** with `get_entities` and the profile's `target` (`entity`: campaigns, ad_groups, ads, targets, portfolios; `brand_store_page` for a Brand Store page; `assets` for creative assets). It returns Amazon Ads API objects from WisePPC's synced copy, the shape `submit_mutation` takes (drop the `wiseppc*` keys, such as `wiseppcRules`, before sending an entity back), so you change what exists today and not what you remember. Archived entities are left out unless you pass `ids` or `states`. Assets come back compact; pass `ids` with `format="json"` for one asset in full.

3. **Call `describe(kind="operations")`** for the live operations and request schemas. Pass `id` (e.g., `ads.campaigns.update`) to inspect one operation's `request_schema` and examples. Without `id` it also returns guides for rules, failures, Brand Store and assets.

4. **Changes go through `submit_mutation`**, including seller listing edits and deletes. Only a whole-listing PUT goes through the WisePPC REST listings route (see "Seller Listing Writes"), which queues it the same way. Never call Amazon's, eBay's or Walmart's write APIs directly.

5. **Required fields:**
   - `operation` — from `describe(kind="operations")` (e.g., `ads.campaigns.update`, `ads.targets.update`)
   - `request` — the operation's request body per its schema (profile, entities, or entity ids)
   - `idempotencyKey` — a unique string per intended change (reuse it only to retry the same submission)
   - `metadata.rationale` — 1–3 sentences explaining **why** this change makes sense (reference specific metrics)
   - `metadata.contextSnapshot` — the numbers you used (e.g., `{ "acos": 0.45, "target_acos": 0.30, "spend_last_30d": 1200 }`)

   The older `actionType` / `entityType` / `entityId` / `params` form is still accepted; prefer `operation` and `request`.

6. **Refusals lead with a reason code and a sentence.** None are retryable and none are your error: name the missing permission and let the user decide whether to widen the connection (an owner or admin does it in WisePPC under **AI Integration → Connections & Permissions**). Do not retry or work around it.

7. **After submitting**, track it with `get_mutations`:
   - `mutationId` — one change in full (status, phase, reason, reviewer thread)
   - no id — list the queue (pass `mineOnly=true` for your own changes)
   - `waitSeconds` (with an Ads `target`) — long-poll until one changes; `{event: 'timeout'}` means call again

8. **If a reviewer requests revision or declines** (gated changes):
   - `update_mutation` with `action=cancel` on the pending row (do not leave stale submissions)
   - Submit a replacement with an updated rationale if appropriate
   - `update_mutation` with `action=comment` on the original mutation, naming the new id
   - **Do not argue a decline.** Reviewers have context you may not.

9. **Never put secrets in submissions:**
   - Do not include API keys, tokens, or `wpp_ak_*` strings in `rationale`, `contextSnapshot`, or comments

## Submission Workflow

### 1. Analyze First

Before submitting, ensure you have:

- Called `get_session_context` (once per session) and read `key_grants`
- Queried relevant datasets to understand current performance
- Identified a specific, measurable opportunity or issue

### 2. Read the Entity, Then Check Operations

```
get_entities with target, entity, ids (or campaign_ids / ad_group_ids)
describe with kind="operations"
```

`get_entities` shows what exists today, as Amazon Ads API objects. `describe(kind="operations")` returns the live list of write operations.
Pass `id` to get one operation's request schema and examples.

### 3. Build the Submission

```
submit_mutation with:
  - operation (from describe(kind="operations"))
  - request (per that operation's schema)
  - idempotencyKey (unique per change)
  - metadata: { rationale, contextSnapshot }
```

**Example `rationale`:**
> "Campaign 'Brand Defense' has ACOS 0.52 vs. target 0.30, with $1,200 spend in the last 30 days. Pausing to stop bleed while we investigate targeting issues."

**Example `contextSnapshot`:**
```json
{
  "campaign_name": "Brand Defense",
  "acos": 0.52,
  "target_acos": 0.30,
  "spend_last_30d": 1200,
  "clicks": 450,
  "orders": 12
}
```

### 4. Track the Result

```
get_mutations with mutationId (or waitSeconds to long-poll)
```

Possible statuses (each row also has a `phase`, a `reason` and the reviewer's comments):

- `pending` — waiting for a person (gated), or on its way
- `executed` — applied
- `failed` — not applied; read the reason and details, and revise it if the row says `can_revise` (see "Fix a Failed Change")
- `canceled` — withdrawn or declined before it was sent; read the reason

Entries are immutable; follow replacement links rather than expecting a row to change.

### 5. Handle Feedback

If a reviewer declines or requests revision:

1. **Cancel the pending submission:**
   ```
   update_mutation with mutationId, action=cancel, expectedVersion
   ```
   Cancel works only on pending rows that have not been sent. Once a change is executed, submit a compensating change instead.

2. **Submit a replacement** (if appropriate):
   ```
   submit_mutation with updated rationale and request
   ```

3. **Link the conversation:**
   ```
   update_mutation with the original mutationId, action=comment, body naming the new mutation id
   ```

Do not argue with reviewers. They have business context, risk tolerance, and strategic goals you may not be aware of.

### 6. Fix a Failed Change

When a change failed (for example Amazon rejected it) and the row has `can_revise: true`, revise it instead of submitting an unrelated new change. The failure stays as history, linked to the fix, so the same mistake is not repeated.

1. **Read why it failed:** `get_mutations` with the `mutationId`. Look at `error_message`, `error_detail.amazon_response` and, for a partly applied change, which items already went through. `get_mutations` with `status: "failed"` lists failures; `open_failure` marks the ones still open.

2. **Submit the revision:**
   ```
   submit_mutation with:
     - operation and the corrected request
     - a new idempotencyKey
     - metadata: { rationale, revises: <failed mutationId>, revision_comment: <what changed and why it should work now> }
   ```
   The failed row's `revise_with` shows the shape. A revision holds one change for the same operation family, account and profile, and follows the connection's permissions like any other change.

3. **Follow the chain:** reading one mutation by id returns `revision_chain` (every earlier attempt with its error). A revision that was rejected, withdrawn or expired before it was sent can itself be revised. Cancelling a revision does not clear the failure; only a person can dismiss it. On `already_revised`, stop and tell the user.

## Other Kinds of Change

All go through the same `submit_mutation` flow and the same permissions. Ask `describe(kind="operations")` for the exact request shape; its guides explain each.

- **Amazon Ads rules** (`ads.rules.create`, `update`, `set_state`, `attach`, `detach`, `delete`): the request names a rule `family`, the `rule`, and `entity_ids` as strings. The response shows a `rule_impact` summary (which entities the rule affects); a rule attached to several campaigns changes all of them. A bid that a rule controls is refused with `bid_controlled_by_rule`: change the rule or detach it instead of the bid.
- **Brand Store page ASINs** (`ads.brand_store.update_page_asins`): read the page with `get_entities(entity="brand_store_page")`, copy each edit's `path` and `widgetTag` from `wiseppc.asinLists`, and send the **full** new ASIN list for that field (replace, not patch), one page per change. It edits the page **draft**; shoppers see nothing until the draft is published. `ads.brand_store.submit_publish` sends the **whole** draft to Amazon for review, including changes made outside WisePPC. By default it waits for a person's approval; an owner or admin can change that. It cannot be withdrawn, so confirm with the user first. If the page changed since you read it (`page_changed`, `widget_moved`), re-read and resubmit.
- **A+ content** (`sp.aplus.create`, `update`, `set_asins`, `submit`, `suspend`, plus image and video uploads), for Brand Registry brand owners: read the document with `get_marketplace_data(resource="aplus_content")` first. Send the next step only after the previous one shows `executed`. Documents cannot be deleted.
- **eBay:** see "eBay Changes".
- **Walmart:** see "Walmart Changes".
- **Creative assets** (`ads.assets.create`, `ads.assets.version`): read the library with `get_entities(entity="assets")` first; an existing asset is a `version`, not a new `create`. They wait for a person's approval unless the connection holds them as direct. An asset is visible to every profile of the advertiser and cannot be edited or deleted afterwards, so only upload what the user asked for. The source is a plain public https URL, or a small JPEG/PNG as base64 (never a presigned URL).
- **Create and delete** (`ads.campaigns`, `ads.ad_groups`, `ads.ads`, `ads.targets` with `.create` / `.delete`; `ads.portfolios.create` and `.update`): see "Creating and Deleting Ads Entities".
- **Seller listings** (`sp.listings.patch` and `delete` through `submit_mutation`; `put` over REST only) and **Multi-Channel Fulfillment** (`sp.fulfillment.cancel`): see the two sections below. Their permissions are per seller and marketplace.

## Creating and Deleting Ads Entities

Creates and deletes use the same `submit_mutation` flow and permissions as updates: `ads.campaigns.create`, `ads.ad_groups.create`, `ads.ads.create`, `ads.targets.create`, the matching `.delete` operations, and `ads.portfolios.create` / `ads.portfolios.update` (portfolios have no delete). Call `describe(kind="operations", id=<operation>)` for the exact request schema.

- **Build order for a new campaign:** campaign, then ad group, then ads, then targets. Create the parent first and use the id Amazon returns for the next step; check the result with `get_mutations` between steps.
- **Deletes cannot be undone.** A delete archives the entity, and it always waits for a person's approval, whatever the rest of the connection allows. To stop spend you can reverse, pause it instead (`.update` with `state: PAUSED`). Only delete when the user asked for it, and name what will be archived in the `rationale`.
- A create is undone by archiving what it made, so double-check names, budgets and bids before you submit.

## Seller Listing Writes

Listing writes are `sp.listings.patch`, `sp.listings.delete` and `sp.listings.put`. Call `describe(kind="operations", id=<operation>)` for the body, the attribute-to-permission table and an example. Every write is queued like any other: the connection's permissions decide whether it is **gated** or **direct**; track it with `get_mutations`.

- **Patch and delete go through `submit_mutation`.** The request names the `seller_id`, exactly one `marketplace_id`, and either one `sku` (with a `body` of `{productType, patches: [{op, path, value}]}` for a patch) or `items`: 1 to 100 of `{sku, body}` for a patch, or `{sku}` for a delete, queued as one batch. WisePPC works out the permissions each change needs; a request that sends `ops` or `query` is refused. Add `request.preview: true` to a patch to run Amazon's own dry run first: nothing is queued.
- **PUT is REST-only.** `sp.listings.put` creates a SKU or replaces a whole listing (`{productType, attributes, requirements?}`). `submit_mutation` refuses it with `use_the_listings_route`, and the refusal names the route: `PUT /sp/listings/2021-08-01/items/{sellerId}/{sku}?marketplaceIds=<id>` on the WisePPC REST API (base `https://mcp.wiseppc.com/api/v1`), in a sign-in connection with a short-lived token from `issue_rest_token` or with the API key on a key connection (see **connect-wiseppc**). It answers **202** with a mutation id. The same REST route also takes `PATCH` and `DELETE`, if you are already working over REST.
- **Read the listing first**: the `listing_item` dataset, or `GET /sp/listings/2021-08-01/items/{sellerId}/{sku}` for the whole record. Change what exists today.
- **Permissions are per field group**, on the seller and marketplace: title, features (bullet points), description, price, quantity, highlight (Item Highlight), other (every attribute not listed), create (new SKU) and delete. A PATCH needs the group of each attribute path it touches (`/attributes/item_name` is title, `/attributes/purchasable_offer` is price, anything unlisted is other).
- **A PUT on an existing SKU replaces everything**, so it needs *every* update group, not one. On a SKU that does not exist it is a create and needs the create group. Prefer PATCH for a targeted edit.
- **A delete cannot be undone.** It waits for a person unless the connection holds it as direct. Confirm with the user first.
- On REST, add `mode=VALIDATION_PREVIEW` to a PUT or PATCH to run Amazon's own dry run: nothing is queued, and it is authorized like the real write.
- On `submit_mutation`, send the usual `idempotencyKey` and `metadata.rationale`. On REST, send an `Idempotency-Key` header (unique per intended change) and a `x-wiseppc-reason` header. Either way, 1-3 sentences on **why**, with the numbers, for the person reviewing it. No secrets in it.
- A mix of gated and direct items in one batch is refused (`split_request`): send them separately.

## eBay Changes

eBay changes use the same `submit_mutation` flow and permissions. The request is `{ebay_account_id, marketplace_id, items}`, and each item names an `entityType`, `entityId`, `operation` and `fields`. Call `describe(kind="operations", id=<operation>)` for what each one accepts.

- **`ebay.ads.mutation`** — Promoted Listings: campaigns, ad groups, ads, keywords and negative keywords, bids and budgets. Ending a campaign and archiving are final.
- **`ebay.listings.mutation`** — create, revise, end or relist a listing, and change its price or quantity. `request.preview: true` shows what eBay would change, with nothing queued. Read the listing first (`ebay_listings`). A new listing can cost a fee, and a relisted item gets a new Item ID, so tell the user before you submit.
- **`ebay.messages.mutation`** — reply to a buyer in an existing conversation, one reply per change.

## Walmart Changes

Walmart changes use the same `submit_mutation` flow and permissions. The request is `{walmart_account_id, items}`, and each item names an `entityType`, `entityId`, `operation` and `fields`. Call `describe(kind="operations", category="walmart")` for the operations and `describe(kind="operations", id=<operation>)` for what each one accepts.

- **`walmart.items.feed`** — edit item content and attributes, set up new items, or add your offer to an existing item. Do not mix these kinds in one change.
- **`walmart.items.mutation`** — retire one SKU. It cannot be undone, so confirm with the user first.
- **`walmart.prices.mutation`** — set prices or promotions. To set base prices on more than 20 SKUs, use **`walmart.prices.feed`**; it does not take promotions.
- **`walmart.inventory.mutation`** and **`walmart.inventory.feed`** — set stock quantities, for a few SKUs or in bulk.
- **`walmart.lagtime.feed`** — set fulfillment lag time.
- **`walmart.orders.mutation`** — acknowledge, ship, cancel or refund, one purchase order per change. Acknowledging, cancelling and refunding cannot be undone, and a refund moves money, so confirm the order and lines with the user first.
- **`walmart.returns.mutation`** — refund a return, one return per change. It cannot be undone.

If a Walmart cancel or refund ends with an unknown outcome, do not send it again: the money may have moved, so a person checks the order first. Walmart advertising, WFS inbound shipments and shipping labels are not included.

## Multi-Channel Fulfillment Cancel

`sp.fulfillment.cancel` (with `submit_mutation`: the request names the seller, a `region` of `na`, `eu` or `fe`, and the `order_id`, and `describe(kind="operations", id="sp.fulfillment.cancel")` gives the exact shape; or `PUT /sp/fulfillment/outbound/2026-07-04/orders/{orderId}/cancel` on the REST API) cancels a Multi-Channel Fulfillment order.

- It stops a real shipment and cannot be undone. It waits for a person's approval unless the connection holds the cancel as direct; a direct cancel reaches Amazon immediately.
- **Confirm with the user first**, naming the order, before you submit.
- Read the order first in the `mcf_orders` dataset. Cancelling is a separate write permission for that seller.
- On a timeout, do not retry blindly: the cancel may have gone through. Check the order first.

## User Preferences

`get_session_context` loads any saved preferences (target ACOS, settling period, bid caps, etc.). Apply these **silently** when building submissions; refresh them with `get_session_context(section="preferences")`. Do not announce preferences unless the user asks.

If a reviewer's feedback suggests a new preference (e.g., "Never change campaigns modified within the last 7 days"), save it:

```
set_bp_data with section="preferences", key, value, category
```

Example:
- `key: "settling_period_days"`
- `value: "7"`
- `category: "defaults"`

To remove one, call `set_bp_data(section="preferences")` with that `key` and `value: null` (JSON null, not the string).

## Runbooks

`describe(kind="runbooks")` lists the runbook catalog (guided workflows for common scenarios); read one with its `id`. Reference these for well-known patterns (e.g., "wasted spend on auto campaigns", "underperforming exact keywords").

## Security Reminders

- **Never** include API keys, tokens, or `wpp_ak_*` secrets in `rationale`, `contextSnapshot`, or comments
- Keep customer personal data (emails, phone numbers) out of submissions: the people who approve them may not have access to personal data
- Submissions are logged and visible to the account owner in the WisePPC webapp

## Production Environment

This plugin connects to **production MCP:** `https://mcp.wiseppc.com/mcp`
