# Automated Product Feed Rules & Stock Sync

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 08 · DEO Automation & Repurposing

## Overview

Manual spreadsheet edits cannot keep product titles, promotional prices, margin labels, and multi-warehouse inventory accurate across Google Merchant Center, Pinterest, and social shops. Automated feed rules and event-driven stock sync eliminate disapproval spikes, stop wasted clicks on sold-out variants, and dynamically prioritize high-margin inventory.

## How It Works & Why It Matters

Every out-of-stock click or price mismatch between a product feed and checkout page damages both conversion rate and Merchant Center account trust. Modern e-commerce stacks replace brittle daily CSV uploads with event-driven inventory webhooks (Shopify/ERP -> Merchant API / Channable / Feedonomics) paired with deterministic rule engines. Automated rules run continuously on every sync cycle: applying safety-stock thresholds (marking local or online SKUs out-of-stock at <=1–2 units), appending dynamic `sale_price` windows during flash sales, injecting seasonal or margin-tier `custom_label` tags (`hero_high_margin`, `clearance`, `low_stock`), and quarantining any SKU missing a valid image or GTIN before submission. This turns catalog maintenance from a reactive firefighting chore into a self-healing commerce infrastructure.

## Core Concepts

- **Event-Driven Delta Sync:** Pushing only changed SKUs (price drop, restock, sell-out) via Merchant API webhooks within 2–5 minutes rather than waiting 24 hours to re-upload the entire catalog file.
- **Safety-Stock Thresholding:** Automatically flipping a SKU's feed availability to `out_of_stock` when available inventory drops below a configurable buffer (e.g., 1–2 units), preventing oversells and Merchant Center mismatches.
- **Dynamic Margin & Velocity Labeling:** Joining live ERP gross-margin and 30-day return-rate data into `custom_label_0..4` daily so both Paid Shopping and merchandising dashboards focus spend and visibility on profitable winners.
- **Pre-Flight Quarantine Rules:** Automated validation checks that automatically exclude incomplete draft SKUs, placeholder images, or $0.00 pricing bugs before they can trigger account-level Merchant Center warnings.

## Step-by-Step Playbook

1. Audit your current feed sync latency and disapproval logs in Merchant Center Next to pinpoint whether stock lag, price mismatches, or missing attributes cause the most errors.
2. Switch from daily scheduled file fetches to event-driven API delta updates for price and availability changes across Google, Pinterest, and Meta.
3. Implement automated safety-stock rules (`available_qty <= 1` -> `out_of_stock` for fast-moving or single-size variants) and pre-flight quarantine rules (`price <= 0` or `image_link == default_placeholder` -> exclude).
4. Automate nightly joins from your BI/ERP system to populate `custom_label_0` (margin tier), `custom_label_1` (30d velocity tier), and `custom_label_2` (return-rate risk).
5. Configure automated `sale_price` and `sale_price_effective_date` rules tied directly to your store's promo calendar so badges activate and expire cleanly with zero manual edits.
6. Route automated anomaly alerts (e.g., >5% sudden drop in active SKU count or sync job failure) straight to Slack/PagerDuty with an owner SLA.

## Manual Feed Operations vs. Automated Self-Healing Feed Pipeline

| Process | Manual CSV / Basic Sync | Automated Rules & Delta API |
| --- | --- | --- |
| Stock Updates | Every 24 hours (high oversell risk) | 2–10 minute event-driven delta sync |
| Promo Pricing | Manual spreadsheet edits before/after sale | Scheduled `sale_price_effective_date` rules |
| Bad SKU Handling | Published live -> triggers GMC warnings | Auto-quarantined pre-flight with Slack alert |
| Margin Steering | Flat catalog; unprofitable SKUs burn clicks | Nightly ERP margin + velocity custom labels |

## Real-World Example: Apparel Marketplace Cuts Stock Disapprovals 94% With Event-Driven API & Quarantine Rules

A fast-fashion retailer running 28,000 size/color variants suffered 1,900+ weekly Merchant Center availability mismatches during weekend drops because its XML feed refreshed only once at 3 AM. They deployed an automated Merchant API delta pipeline with a 2-unit safety buffer, pre-flight placeholder-image quarantine, and nightly gross-margin custom labels. Availability disapprovals fell 94% within two weeks, weekend Free Listing conversion rose 22%, and automated margin segmentation lifted Shopping profit contribution by 18%.

```text
# Automated Feed Rule Spec (YAML / Middleware Rule Logic)
rules:
  - name: quarantine_broken_skus
    if: "price <= 0 OR image_link CONTAINS 'placeholder' OR title == ''"
    action: EXCLUDE_FROM_FEED
  - name: safety_stock_buffer
    if: "inventory_qty <= 1 AND velocity_7d >= 3"
    set: { availability: "out_of_stock" }
  - name: margin_tier_label
    if: "gross_margin_pct >= 50"
    set: { custom_label_0: "tier_1_high_margin" }
  - name: alert_on_catalog_drop
    trigger: "active_sku_count < prev_day_count * 0.95"
    notify: "#ecom-feed-ops" 
```

## Common Mistakes to Avoid

- Pushing draft or pre-launch $0.00 test SKUs into live Merchant Center feeds because no quarantine filter exists.
- Running aggressive automated title-rewriting regex rules without testing edge cases (accidentally duplicating brand names twice in titles).
- Ignoring nightly ERP join failures, leaving stale margin labels driving ad spend for weeks.
- Syncing raw warehouse stock without accounting for reserved BOPIS orders or damaged returns.

## Action Checklist

- [ ] Event-driven API delta sync updates price and stock within minutes of store changes.
- [ ] Pre-flight quarantine rules block $0 prices, missing images, and draft SKUs automatically.
- [ ] Safety-stock buffers prevent overselling fast-moving single-unit variants.
- [ ] Nightly margin and velocity custom labels sync cleanly without manual spreadsheets.
- [ ] Automated Slack/email alerts fire immediately on sync failures or >5% SKU drops.

## Key Metrics to Track

- Price & Availability Mismatch Disapproval Rate (<0.5% target)
- Mean Time From Inventory Change to Live Feed Update (Minutes)
- Percentage of Feed Clicks Going to High-Margin Tier-1 SKUs (%)
- Manual Feed Maintenance Hours per Week
