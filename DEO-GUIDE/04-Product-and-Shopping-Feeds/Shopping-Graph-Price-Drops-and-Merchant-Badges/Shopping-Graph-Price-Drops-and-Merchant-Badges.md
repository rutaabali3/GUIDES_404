# Shopping Graph, Price Drops & Merchant Badges

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 04 · Product & Shopping Feeds

## Overview

Google's Shopping Graph connects over 45 billion product listings with real-time pricing, reviews, and merchant reliability signals to decide which seller wins the click. Earning Top Quality Store badges, Price Drop annotations, and verified Merchant Promotions dramatically lifts CTR and buyer trust inside crowded product comparison cards.

## How It Works & Why It Matters

When shoppers click a product in Google's Shopping Graph, they are shown a side-by-side merchant comparison panel ranking competing stores on total landed price, shipping speed, return ease, store rating, and special offers. Google rewards high-performing merchants with visual trust differentiators: the 'Top Quality Store' badge (earned via Google's Store Quality scorecard across shipping, returns, browsing experience, and purchase ratings), automated 'Price Drop' badges (triggered when a SKU's price drops meaningfully below its historical baseline), and explicit `sale_price` strikethroughs. Merchants can also push Merchant Promotions (coupon codes, % off, free shipping thresholds) and Product Ratings feeds (syncing verified 1P/3P reviews via Yotpo, Judge.me, Okendo, or Bazaarvoice) directly into Merchant Center. In competitive categories where multiple retailers carry identical GTINs, these badges routinely decide who captures 60%+ of the clicks.

## Core Concepts

- **Google Shopping Graph:** Google's AI-powered, real-time dataset mapping billions of products, prices, inventory levels, reviews, and merchant trust signals across Search, Shopping, Lens, and Gemini shopping experiences.
- **Top Quality Store Badge:** An automated merchant trust badge awarded to stores scoring 'Exceptional' in Merchant Center's Store Quality program across shipping speed/cost, return ease, site UX, and customer reviews.
- **Price Drop & Sale Price Annotations:** Visual green 'Price drop' or strikethrough `sale_price` badges displayed automatically when a product's current price is significantly lower than its stable trailing 30–60 day baseline.
- **Price Competitiveness Reporting:** A Merchant Center Next market-insights report benchmarking your exact SKU prices against the average click-weighted market price of competing merchants carrying the same GTIN.

## Step-by-Step Playbook

1. Open Merchant Center Next > Store Quality and audit your current score across all five pillars: shipping experience, return experience, browsing experience, purchasing experience, and store ratings.
2. Enable Google Customer Reviews (or sync an approved third-party review aggregator feed) so Seller Ratings and Product Star Ratings render directly on Shopping cards.
3. Use both `price` (stable regular MSRP) and `sale_price` + `sale_price_effective_date` during promotions so Google triggers verified strikethrough and Price Drop badges without violating fake-discount rules.
4. Submit active coupon codes and tiered discounts through Merchant Center Promotions (`promotion_id`) so 'Special Offer' tags appear in Shopping grids.
5. Review the Merchant Center Price Competitiveness report weekly to identify high-margin SKUs priced 3–8% above market benchmark where small price adjustments unlock major impression surges.
6. Verify fast shipping cut-offs and clear, frictionless return policies (e.g., 30-day returns, free return shipping on core SKUs) to achieve and maintain Top Quality Store status.

## Shopping Graph Badges & Conversion Impact Levers

| Annotation / Badge | How to Qualify | Buyer Decision Impact |
| --- | --- | --- |
| Top Quality Store | Exceptional Store Quality score (shipping, returns, ratings) | Boosts trust for unfamiliar D2C/retail brands |
| Price Drop / Sale Strikethrough | Genuine drop vs. stable 30–60d baseline + `sale_price` | Triggers urgency & lifts Shopping CTR 15–30% |
| Product Star Ratings | Synced Product Reviews feed (>=3 reviews per SKU/GTIN) | Immediate social proof inside visual grids |
| Special Offer / Promo Tag | Approved Merchant Center Promotion feed | Wins tie-breakers on identical GTIN comparisons |

## Real-World Example: Specialty Appliance Dealer Lifts Shopping CTR 29% After Earning Top Quality Store Badge

An authorized kitchen appliance retailer sold identical GTINs alongside major big-box chains and struggled with a 1.1% Shopping CTR. They integrated their 8,500 verified Okendo product reviews into Merchant Center, reduced handling time from 3 days to same-day dispatch, published clear 30-day return terms, and deployed structured `sale_price` promos on seasonal bundles. Within 75 days, they earned the Top Quality Store badge, star ratings appeared on 88% of SKUs, Shopping CTR rose 29%, and Free Listing checkout volume grew 58%.

```text
<!-- Valid Sale Price & Merchant Promotion Feed Attributes -->
<g:price>199.00 USD</g:price>
<g:sale_price>159.00 USD</g:sale_price>
<g:sale_price_effective_date>2026-11-20T00:00Z/2026-11-30T23:59Z</g:sale_price_effective_date>
<g:promotion_id>FALL_SAVE20</g:promotion_id>

<!-- Merchant Center Shipping Transit Transparency -->
<g:shipping>
  <g:country>US</g:country>
  <g:service>Standard Ground</g:service>
  <g:price>0.00 USD</g:price>
  <g:min_handling_time>0</g:min_handling_time>
  <g:max_handling_time>1</g:max_handling_time>
  <g:min_transit_time>2</g:min_transit_time>
  <g:max_transit_time>4</g:max_transit_time>
</g:shipping>
```

## Common Mistakes to Avoid

- Running permanent 'fake sales' where `sale_price` never reverts to `price`, which disables Price Drop badges and risks misrepresentation penalties.
- Collecting thousands of product reviews on-site without syncing them to Merchant Center via an approved Product Ratings XML feed.
- Ignoring Store Quality score drops caused by slow carrier tracking updates or vague return-window policies.
- Underpricing blindly across the entire catalog instead of using Price Competitiveness data selectively on high-elasticity SKUs.

## Action Checklist

- [ ] Merchant Center Store Quality dashboard is reviewed monthly across all five experience metrics.
- [ ] Product Ratings XML feed and Seller Ratings integration are active with zero schema errors.
- [ ] Promotions use valid `sale_price`, `sale_price_effective_date`, and Merchant Promotions.
- [ ] Price Competitiveness report guides strategic pricing on competitive GTINs.
- [ ] Handling and transit times accurately reflect real fulfillment performance.

## Key Metrics to Track

- Store Quality Composite Rating (Comparable / Great / Exceptional)
- Percentage of Catalog Showing Product Star Ratings (%)
- Shopping CTR on Badged vs. Unbadged SKUs
- Price Competitiveness Benchmark Index (% Below/At/Above Market)
