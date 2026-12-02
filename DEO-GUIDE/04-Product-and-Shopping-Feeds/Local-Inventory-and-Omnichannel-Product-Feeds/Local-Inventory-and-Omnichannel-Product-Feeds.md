# Local Inventory & Omnichannel Product Feeds

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 04 · Product & Shopping Feeds

## Overview

Local Inventory Feeds connect physical brick-and-mortar store stock directly to Google Search, Google Maps, Shopping, and 'near me' discovery surfaces—capturing high-urgency shoppers ready to pick up today. Syncing real-time store-level availability turns nearby retail locations into an unbeatable speed advantage over online-only marketplaces.

## How It Works & Why It Matters

When shoppers search '[product] near me', 'buy [item] today', or browse a retailer's Google Business Profile, Google displays live 'In stock' badges, store distance, aisle/pickup availability, and 'Pick up today' annotations powered by Merchant Center Local Inventory Feeds (and Pointy / automated POS integrations). A complete omnichannel setup links three components: your primary Merchant Center product feed (SKU details), your Google Business Profile store locations (matched via unique `store_code` identifiers), and a Local Product Inventory feed updated hourly or daily with store-level `quantity`, `availability`, and `pickup_method` / `pickup_sla`. Shoppers who see verified local stock convert at dramatically higher rates both via Buy Online, Pick Up In Store (BOPIS) and unattributed walk-in store visits—making Local Inventory Ads (LIAs) and Free Local Listings one of the highest-ROI omnichannel DEO channels in 2026.

## Core Concepts

- **Free Local Product Listings:** Zero-cost organic product cards displaying live physical store inventory across Google Search, Shopping, Maps, and your Google Business Profile 'Products' tab.
- **Store Code & POS Sync:** A unique `store_code` linking each physical location in Google Business Profile to store-level inventory rows in Merchant Center. Automated POS connectors (Shopify POS, Square, Lightspeed, ERP APIs) keep stock accurate within minutes.
- **Pickup Today & Curbside Annotations:** High-visibility badges (`same_day`, `next_day`, `buy`, `reserve`) that signal immediate fulfillment speed—directly capturing urgent buyers who cannot wait 2–5 days for shipping.
- **Omnichannel Landing Experience:** Google supports either Merchant Hosted Local Storefronts (your own PDP dynamically displaying local store stock and pickup) or Google Hosted Local Storefronts for smaller retailers without multi-store web UX.

## Step-by-Step Playbook

1. Link your Google Business Profile Location Group to Google Merchant Center Next and verify every physical retail store has a clean, unique `store_code`.
2. Enable the 'Free local listings' add-on in Merchant Center Next and select your storefront experience (Merchant Hosted Local Storefront is best when your PDP shows store stock).
3. Connect your POS or ERP system to push a Local Product Inventory feed updating store-level `availability`, `price`, `quantity`, and `pickup_sla` at least daily (hourly for fast-moving SKUs).
4. Apply a safety-stock buffer rule (e.g., mark SKUs `out_of_stock` in the local feed when physical shelf count drops to <= 1 unit) to prevent disappointed walk-ins.
5. Configure Merchant Hosted Local Storefront URLs (`link_template` with `{store_code}`) so clicking a local listing pre-selects the shopper's nearest store on your product page.
6. Track both online BOPIS orders and Google Business Profile direction requests / Store Visits conversions to measure true omnichannel revenue impact.

## Online-Only Feed vs. Omnichannel Local Inventory Feed

| Feature | Standard Online Feed | Local Inventory Feed (Omnichannel) |
| --- | --- | --- |
| Google Maps Visibility | None | Live 'In stock' product search on Maps & GBP |
| Fulfillment Badges | Shipping speed only | 'In store', 'Pick up today', 'Curbside pickup' |
| Query Capture | General product queries | 'Near me', 'open now', urgent same-day intent |
| Data Requirement | Primary SKU catalog feed | Primary feed + GBP `store_code` + store inventory feed |

## Real-World Example: 14-Store Cycling Retailer Drives 38% More BOPIS Orders With Hourly POS Sync

A regional bicycle and outdoor retailer with 14 stores ran online Shopping feeds but had zero store-level inventory connected to Google Maps or Free Local Listings. After linking their Lightspeed POS to Merchant Center Next with hourly `store_code` inventory updates and a 2-unit safety buffer on high-velocity accessories, 'In stock nearby' badges went live across 11,000 local SKUs. Within 90 days, Free Local Listing impressions reached 620,000/month, Google Maps direction requests rose 27%, and BOPIS checkout revenue grew 38%.

```text
<!-- Local Product Inventory Feed Row (XML / Merchant API) -->
<item>
  <g:store_code>STORE-NYC-04</g:store_code>
  <g:id>SKU-HELMET-MIPS-M</g:id>
  <g:availability>in_stock</g:availability>
  <g:quantity>6</g:quantity>
  <g:price>129.99 USD</g:price>
  <g:pickup_method>buy</g:pickup_method>
  <g:pickup_sla>same_day</g:pickup_sla>
</item>
```

## Common Mistakes to Avoid

- Syncing raw POS inventory without a safety buffer, causing customers to drive to the store for a single damaged or misplaced display unit.
- Mismatched `store_code` values between Google Business Profile and the Local Inventory Feed, silently breaking store-level matching.
- Failing Google's inventory verification checks (in-store or automated spot audits) due to outdated shelf prices or stale daily feeds.
- Sending local clicks to a generic homepage instead of a store-aware PDP showing exact local stock and pickup hours.

## Action Checklist

- [ ] All retail locations are verified in GBP with unique `store_code` IDs linked to Merchant Center.
- [ ] Local Inventory Feed syncs automatically from POS/ERP at least once daily (hourly for top SKUs).
- [ ] Safety-stock buffer excludes single-unit or display-only items from showing 'In stock'.
- [ ] Pickup method and SLA (`same_day` / `next_day`) accurately match real store operations.
- [ ] BOPIS conversions and GBP store-direction lifts are tracked alongside online revenue.

## Key Metrics to Track

- Free Local Listings Impressions & Clicks by Store
- BOPIS (Buy Online, Pick Up In Store) Order Volume & Revenue
- Google Business Profile Direction Requests & Store Calls
- Local Inventory Feed Match & Verification Pass Rate (%)
