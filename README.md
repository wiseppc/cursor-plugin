# WisePPC for Grok Build (formerly Cursor)

Connect Grok Build (formerly Cursor) to **[WisePPC analytics for Amazon Ads, Amazon Seller Central, eBay and Walmart (US)](https://wiseppc.com/mcp/)** through the WisePPC MCP server (`https://mcp.wiseppc.com/mcp`).

---

## What it does

- **HTTP MCP** to production WisePPC: sign in with your WisePPC account from Grok Build, no key to copy (an API key is the alternative)
- **Skills:** connect, analyze Amazon Ads, Seller Central, eBay and Walmart (US) data, submit Amazon ad and listing changes, eBay changes and Walmart changes (each waits for a person's approval in WisePPC unless your connection's permissions send it directly)
- **Rule:** no secrets in chat, prefer structured `query`, session context once at start, changes via `submit_mutation` (a whole-listing replacement via the REST listings route)
- **Data:** Ads campaigns and performance, search terms, impression share, seller reports (sales & traffic, economics, inventory, fees, brand analytics), Brand Store, A+ content, Amazon Attribution links, catalog health checks, eBay Promoted Listings, listings, traffic, orders and finances, and Walmart (US) items, listing quality, item performance, inventory, orders and returns

## Who it's for

- A **WisePPC account** (free 30-day trial, no card needed; MCP included) with at least one account connected: Amazon Ads, Amazon Seller Central, eBay or Walmart (US)
- **Seller:** Amazon Ads **and** Seller Central connected to WisePPC (full analytics)
- **Vendor:** Amazon Ads only (1P, no Seller Central — seller datasets, A+ content, listings and product type definitions do not apply)
- **Agency:** Amazon Ads profiles; seller datasets only where Seller Central is connected
- **KDP:** Amazon Ads only (no Seller Central — ads datasets only)
- **eBay seller:** an eBay account connected to WisePPC (eBay datasets and eBay changes)
- **Walmart seller:** a Walmart (US) seller account connected to WisePPC (Walmart datasets and Walmart changes)

---

## New to WisePPC?

If you don't have a WisePPC account yet, follow this setup flow:

1. **Sign up for WisePPC:**
   - Visit **[wiseppc.com](https://wiseppc.com)** to create an account (free 30-day trial, no card needed; MCP included)
   - Learn about the WisePPC MCP server at **[wiseppc.com/mcp](https://wiseppc.com/mcp/)**; the technical overview is at **[wiseppc.com/docs/mcp](https://wiseppc.com/docs/mcp/)**

2. **Connect Amazon Ads** (for advertising data):
   - Sign in to **[app.wiseppc.com](https://app.wiseppc.com)**
   - Connect your Amazon Ads account in settings
   - This enables ads analytics

3. **Connect Seller Central, eBay or Walmart (US)** (for sellers; each also works without Amazon Ads):
   - Connect Amazon Seller Central in **[app.wiseppc.com](https://app.wiseppc.com)** for seller analytics (sales, traffic, economics, brand analytics)
   - Connect eBay there for Promoted Listings, listings, orders and finances
   - Connect Walmart there for items, inventory, orders, returns and seller performance
   - **KDP authors** and **Vendors** (ads-only) can skip this step

4. **Install the plugin and sign in** (see below): Grok Build opens WisePPC in your browser, you choose the business and connect. No API key is needed

Without a WisePPC account and at least one connected account, the MCP tools cannot return your data.

---

## Installation

### From the Grok Build Directory

Open **[WisePPC on grok-build.directory](https://grok-build.directory/plugins/wiseppc)** (formerly cursor.directory) and follow its install steps.

### From GitHub (local plugin)

1. **Clone this repository** into the local plugins folder (it is still named `.cursor`):
   ```bash
   git clone https://github.com/wiseppc/cursor-plugin ~/.cursor/plugins/local/wiseppc
   ```
2. **Restart Grok Build**, or run **Developer: Reload Window**
3. **Open Customize** and check that the WisePPC skills, rule and MCP server appear
4. **Sign in** (next section)

To update later, run `git pull` in that folder and reload the window.

**Teams and Enterprise:** local plugins need the admin setting **Allow Local Plugin Imports**. An admin can instead add this repository to a team marketplace (**Dashboard → Plugins & MCPs → Import from Repo**) so developers install it from **Customize**.

### Sign in

1. Open **Customize → MCPs**. The plugin's `wiseppc` server shows "Needs Authentication". Select **Sign In** next to it.
2. Your browser opens WisePPC's approval page, which shows which app is asking. Sign in to WisePPC if asked, choose the business and select **Connect and return**. Let the browser open the app when it asks.
3. Grok Build now shows the WisePPC tools as enabled. Ask the agent to call `get_session_context` (or use the **connect-wiseppc** skill) to check the connection.

From the command line with the older `cursor-agent` CLI, the same sign-in is:

```bash
cursor-agent mcp enable wiseppc
cursor-agent mcp login wiseppc
```

- **One connection is bound to one business.** To use another business, sign in again and choose it.
- **Changes are gated by default:** on what the connection can read, the agent can queue a change, and a person approves it in WisePPC before anything reaches Amazon, eBay or Walmart. Owners and admins can set an operation to direct (sent without review) or off in WisePPC (**AI Integration → Connections & Permissions**). Permission changes apply on the next call; you do not need to reconnect.
- Only a signed-in person can approve a connection, and Grok Build never sees your WisePPC password.
- The plugin itself holds no key.

### Use an API key instead

WisePPC API keys (`wpp_ak_*`) still work, for Grok Build and for the WisePPC REST API. Create one in the WisePPC webapp under **AI Integration → Connections & Permissions**. A key follows the same permissions as a sign-in connection.

The plugin does not take a key. To connect with one, add your own server entry to `~/.cursor/mcp.json` with the key as a Bearer header:

```json
{
  "mcpServers": {
    "wiseppc-key": {
      "url": "https://mcp.wiseppc.com/mcp",
      "headers": {
        "Authorization": "Bearer wpp_ak_..."
      }
    }
  }
}
```

Replace `wpp_ak_...` with your key, then **turn off the plugin's `wiseppc` server** (**Customize → MCPs**, select `wiseppc`, then use the switch) so only one connection is active. The plugin's skills and rule work the same with either server.

**Security:** that file is the only place the key belongs. Never paste a key in chat, commits or logs, and never commit `~/.cursor/mcp.json`.

---

## First Steps

Once installed and signed in:

1. **Get session context** (once, before any analysis):
   ```
   get_session_context
   ```
   With no arguments it returns your business, your connected accounts (names, marketplaces, currencies), saved preferences, and what your connection may read and change (`key_grants`). Each account comes with a `target`, such as `amazon_ads:<ads account>:<profile id>` for an Ads profile, `amazon_sp:<seller id>:<marketplace id>` for a seller marketplace, `ebay:<account id>:<marketplace id>` for eBay or `walmart:<account id>` for Walmart. The other tools take that `target`.

2. **Open a profile's primer** (optional, before working on one Ads profile):
   ```
   get_session_context with target
   ```
   Pending changes, recent changes, benchmarks, runbooks and data notes for that profile. `section="accounts"` lists every account (paged), `section="preferences"` refreshes preferences, and `section="grants"` shows each account's write permissions.

3. **Explore datasets:**
   ```
   describe (kind="datasets") → describe (kind="datasets", category=<domain>) → describe (kind="datasets", id=<dataset>) → query
   ```
   The first call lists the domains (`ads`, `seller`, `ebay`, `walmart` and so on). Ads datasets take an `amazon_ads` target, seller datasets an `amazon_sp` target, eBay datasets an `ebay` target and Walmart datasets a `walmart` target. Customer search terms are in the `searchterm` dataset. For a quick "what should I focus on?", start with `get_report` (`report="health_check"`).

4. **Analyze & submit changes:**
   - Use the **analyze-amazon-ads** skill for performance questions
   - Use the **propose-ad-changes** skill when analysis suggests an action

---

## What's included

This covers what is live on **production MCP today** (`https://mcp.wiseppc.com/mcp`):

- ✅ **Ads analytics:** campaigns, search terms, products, targets, placements, conversions, impression share, change history
- ✅ **Seller analytics:** sales & traffic, economics, transactions, inventory, storage fees, returns, reimbursements, Brand Analytics, listing content (requires Seller Central connection)
- ✅ **eBay analytics:** Promoted Listings (campaigns, ads, keywords, search queries), listings, traffic, orders, returns, finances and payouts (requires an eBay connection)
- ✅ **Walmart (US) analytics:** items and listing quality, item performance, inventory, orders, returns, cancellations, seller performance, search insights and pricing incentives (requires a Walmart connection). Walmart advertising, WFS inbound shipments and shipping labels are not included
- ✅ **Structured query:** `describe` (`kind="datasets"`: the domains, one domain, then one dataset) and `query` are preferred. Raw SQL via `run_sql` is an escape hatch for what `query` cannot express
- ✅ **Current settings:** `get_entities` (campaigns, ad groups, ads, targets, portfolios, creative assets, campaign settings and details, Brand Store pages), the read that pairs with `submit_mutation`
- ✅ **Reports:** `get_report` for the health check, product performance, unadvertised products and Amazon Attribution links
- ✅ **Brand Store, A+ content, Attribution:** Brand Store pages through `get_entities`, A+ content through `get_marketplace_data` (changes through `submit_mutation`), Attribution links through `get_report`, plus Brand Store and Attribution datasets where your account has them
- ✅ **Catalog history and category schemas:** `get_history` (observed changes to a listing or catalog item) and `get_marketplace_data` (`resource="product_type_definitions"`)
- ✅ **Whole listing and catalog records:** the WisePPC REST API (`https://mcp.wiseppc.com/api/v1`) returns complete Amazon-shaped listing (`/sp/listings/2021-08-01/items/...`) and catalog item (`/sp/catalog/2022-04-01/items/...`) records from WisePPC's stored copy, one marketplace per request. In a sign-in connection, use a short-lived REST token from `issue_rest_token` with the same permissions as the connection; with an API key, use the key. MCP tool results are size-capped, so use REST when you need the whole record
- ✅ **Changes:** `submit_mutation` / `get_mutations` / `update_mutation`. See "Changes follow your connection's permissions" below
- ✅ **Create and delete in Ads:** campaigns, ad groups, ads and targets (`ads.*.create` / `ads.*.delete`, built in that order; deletes cannot be undone and always wait for a person's approval) and portfolios (create and update)
- ✅ **Seller listing writes:** edit or delete a listing (`sp.listings.patch` / `delete`) through `submit_mutation`, one SKU or a batch; create or replace a whole listing (`sp.listings.put`) through the REST listings route. Permissions are per field group (title, bullet points, description, price, quantity, Item Highlight, other, create, delete); a delete cannot be undone
- ✅ **A+ content changes:** create, update, assign ASINs, submit for Amazon review or suspend (`sp.aplus.*`), for Brand Registry brand owners
- ✅ **eBay changes:** Promoted Listings campaigns, ads, bids, budgets and keywords; listing create, revise, end and relist; replies to buyer messages
- ✅ **Walmart (US) changes:** items, prices, inventory, lag times, orders and returns
- ✅ **Multi-Channel Fulfillment:** cancel an order (`sp.fulfillment.cancel`). It stops a real shipment and cannot be undone, so confirm with the user first. Orders and shipments are in the `mcf_orders` and `mcf_shipments` datasets; the buyer's name and address need personal data turned on
- ✅ **Account types:** Seller, Vendor, Agency and KDP accounts. Vendors have no Seller Central, so seller datasets, A+ content, listings and product type definitions do not apply to them
- ✅ **Personal data has its own switch:** buyer and customer names, emails, phones and addresses. It starts on when a business owner or admin signs in, and off for other members and for new API keys. An owner or admin can turn it on or off in **AI Integration → Connections & Permissions**; `key_grants.personal_data` shows it
- ✅ **Fixing failed changes:** a change Amazon rejects stays on the WisePPC Queue with Amazon's response until a person dismisses it; the agent can submit a corrected revision linked to it
- ✅ **Preferences & runbooks:** persistent account settings (`set_bp_data`, `section="preferences"`) and guided workflows (`describe`, `kind="runbooks"`: search-term negation and harvesting, bid right-sizing, budget caps, out-of-stock spend, and more); read the runbook before writing its queries
- ✅ **Session context:** `get_session_context` once per session for your accounts, their `target` ids and your permissions (`key_grants`)

### Not included

- ❌ **Whole listing and catalog records over MCP:** MCP tool results are size-capped, so complete Amazon-shaped listing and catalog item payloads come from the REST API (above), not from a tool. Catalog **health** (`get_report`, `report="health_check"`), observed changes (`get_history`) and listing content in the `listing_item` dataset are available over MCP.
- ❌ **Brand Store text, images and layout:** only a page's ASINs can be changed. Submitting the draft to Amazon for publishing is available. By default it waits for a person's approval; an owner or admin can change that. It cannot be withdrawn.

---

## Changes follow your connection's permissions

This is the same for a sign-in connection and an API key. By default, every change on an account your connection can read is **gated**: it waits on the WisePPC Queue until a person approves it, and nothing is sent to Amazon, eBay or Walmart before then. A business owner or admin can set one operation to **direct** (queued and sent without review) or **off** in **AI Integration → Connections & Permissions**; a permission change applies on the next call. The permission decides, not the request, and only a person can approve.

A completed change means it was accepted for sending; confirm the resulting state with a read when it matters. When a change fails, the agent reads the reason and can submit a corrected revision. A refusal names the missing permission; widening it is up to a business owner or admin.

---

## Skills Reference

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **connect-wiseppc** | Sign in (or use an API key), start the session, find account `target` ids; account types, permissions, REST API for whole records | First-time setup, session start, full listing or catalog records |
| **analyze-amazon-ads** | Query Amazon Ads, seller, eBay and Walmart (US) data via structured datasets; reports, Brand Store, A+ content, Attribution; runbook list | Performance questions, seller analytics, health checks, guided runbooks |
| **propose-ad-changes** | Submit changes (approved by a person by default, or direct where permitted) and fix failed ones | Pause/enable, bids, budgets, negatives, create/delete campaigns and ads, rules, Brand Store page ASINs, A+ content, listing edits, eBay Promoted Listings and listings, Walmart changes, MCF cancel |

---

## Rules & Best Practices

The plugin enforces these best practices:

- **No secrets in chat:** Never echo API keys, tokens, or `wpp_ak_*` strings
- **Prefer structured query:** Use `describe` → `query` over raw `run_sql` SQL
- **Writes follow your permissions:** Ads changes and seller listing edits and deletes go through `submit_mutation` (only a whole-listing replacement goes through the WisePPC REST listings route); each one waits for a person's approval unless your connection sends that operation directly. Read `key_grants` instead of probing, and read the entity with `get_entities` before changing it
- **Session context once:** `get_session_context` at session start, not repeated mid-session (`section="preferences"` refreshes preferences)
- **Currency is native:** Money values are in the profile's native currency (no FX conversion)

---

## Production Environment

This plugin connects to **production MCP only:** `https://mcp.wiseppc.com/mcp`

---

## License

MIT. Copyright (c) 2026 Crystal Logistics Corp / WisePPC. See [LICENSE](LICENSE).
