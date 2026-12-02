# Product Feed Title, GTIN & Attribute Optimization

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 04 · Product & Shopping Feeds

## Overview

In Shopping feeds, your structured product title, Global Trade Item Number (GTIN), and granular attributes act as the equivalent of on-page SEO and entity disambiguation. Front-loading high-intent buyer modifiers and supplying verified GTINs lets Google's Shopping Graph match your SKUs to exact commercial queries and comparison cards.

## How It Works & Why It Matters

Google Shopping does not use traditional keyword bidding; instead, it matches user search queries directly against your feed's `title`, `product_type`, `google_product_category`, `brand`, `gtin`, and variant attributes (`color`, `size`, `material`, `gender`, `age_group`). While feeds allow up to 150 characters for `title`, mobile shopping cards often truncate after 35–70 characters—meaning the exact attribute order (Brand + Product Type + Key Differentiator + Color/Size/Material) directly dictates both query matching and visual CTR. Supplying valid manufacturer GTINs (UPC, EAN, ISBN) ties your SKU directly into Google's canonical Shopping Graph product cluster, unlocking aggregated star ratings, multi-merchant price-comparison tables, and up to 20–40% higher impression volume. Enriching optional attributes like `product_detail`, `product_highlight`, `lifestyle_image_link`, and `item_group_id` further improves facet filtering on Shopping and AI shopping assistants.

## Core Concepts

- **Category-Specific Title Formulas:** Tailored attribute ordering based on how shoppers search each vertical (e.g., Brand + Gender + Product + Material + Color + Size for apparel vs. Brand + Model + Spec/Capacity + Compatibility for electronics).
- **GTIN Canonical Matching:** Manufacturer-issued barcodes (UPC-12, EAN-13, GTIN-14) that link your offer to Google's universal product entity. Without valid GTINs on branded goods, offers are excluded from canonical product comparison cards.
- **Variant Grouping (item_group_id):** A shared parent identifier linking color, size, or capacity variants of the same product so Google displays swatch selectors cleanly rather than competing duplicate cards.
- **Structured Highlights & Lifestyle Imagery:** Populating `product_highlight` (2–6 crisp bullet specs), `product_detail` (technical key-value pairs), and `lifestyle_image_link` enriches AI shopping cards and improves filter visibility.

## Step-by-Step Playbook

1. Export your top converting Search Terms and GSC commercial queries to identify the exact modifiers (material, compatibility, size, use case) buyers actually type.
2. Build category-specific title templates in your feed rules (e.g., Electronics vs. Apparel vs. Home Goods), keeping the highest-impact terms inside the first 65 characters.
3. Audit every SKU for valid GS1-compliant GTINs; populate `identifier_exists=no` *only* for genuinely custom, handmade, or private-label goods without barcodes.
4. Standardize `color`, `size`, `material`, `pattern`, `gender`, and `age_group` using clean buyer-friendly terms ('Navy Blue' instead of internal ERP code 'NVY-04').
5. Populate `product_type` with a deep 3–4 level breadcrumb hierarchy (`Furniture > Office > Standing Desks > Dual-Motor`) and map the exact numeric `google_product_category` ID.
6. Add at least 3–5 `additional_image_link` angles and a clean `lifestyle_image_link` so Google can dynamically serve contextual visuals in visual grids and Discover shopping units.

## Category-Specific Shopping Feed Title Formulas

| Vertical | Optimal Title Attribute Order | Example Optimized Title |
| --- | --- | --- |
| Apparel | Brand + Gender + Product + Material + Color + Size | Patagonia Men's Better Sweater Fleece Jacket - Stonewash - Large |
| Electronics | Brand + Model + Product Type + Key Spec + Color | Sony WH-1000XM6 Wireless Noise-Canceling Headphones - 40h - Black |
| Home & Furniture | Brand + Style/Material + Product Type + Dimensions + Color | Article Sven Tufted Leather Sofa - 88-Inch - Charme Tan |
| Consumables | Brand + Product + Flavor/Variant + Count/Weight | Oatly Barista Edition Oat Milk - Unsweetened - 32 fl oz (6-Pack) |

## Real-World Example: Apparel Store Increases Free & Paid Shopping Impressions 64% via Title Restructuring

A footwear retailer imported raw Shopify titles like 'The Strider — Limited' directly into Merchant Center, missing category keywords, gender, and shoe type entirely. Using supplemental feed rules, they rewrote 1,800 SKU titles to '[Brand] [Gender] [Model] [Waterproof Trail Running Shoe] - [Color] - [Size]' and backfilled missing GS1 UPCs on 94% of catalog items. Within 45 days, non-branded Shopping impressions rose 64%, Free Listing clicks jumped 52%, and Shopping ROAS improved from 3.1x to 4.4x.

```text
# Feed Rule Transformation Logic (Supplemental Title & Attribute Cleanup)
IF category == "Footwear":
  feed.title = CONCAT(
    brand, " ", gender, " ", model_name, " ",
    subcategory_keyword, " - ", clean_color, " - Size ", size
  )
# Normalize ERP color codes before submission
MAP color: {"BLK_01": "Black", "SLV_MT": "Metallic Silver", "OLV_DRB": "Olive Green"}
# Enforce 150-char hard limit & strip ALL CAPS / promotional noise ("Sale", "Best", "Free Shipping")
```

## Common Mistakes to Avoid

- Pushing poetic internal product names ('Luna', 'Aura', 'Vanguard') into the feed title without stating what the product actually is.
- Setting `identifier_exists=no` on branded reseller products that actually have manufacturer UPC/EAN barcodes.
- Leaving internal SKU codes, ALL CAPS, or promotional text ('20% OFF!') inside product titles.
- Mapping only a single top-level `google_product_category` and omitting `product_highlight` and `additional_image_link`.

## Action Checklist

- [ ] Feed titles follow category-specific formulas with core product type inside the first 65 characters.
- [ ] Valid GS1 GTINs are populated for all branded manufactured SKUs.
- [ ] All variant SKUs share a consistent `item_group_id` and human-readable color/size values.
- [ ] Every top-selling SKU includes `product_highlight`, `product_detail`, and `lifestyle_image_link`.
- [ ] Zero promotional copy, emojis, or ALL CAPS appear in feed titles.

## Key Metrics to Track

- Non-Branded Shopping Impression Share (%)
- Product Card CTR by Category Template
- GTIN Match & Canonical Product Inclusion Rate (%)
- Revenue per Active SKU (Free + Paid Shopping)
