# E-commerce Category & PDP Conversion SXO

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 06 · Industry SXO Playbooks

## Overview

E-commerce organic traffic lands overwhelmingly on Category (PLP) and Product Detail Pages (PDP), where visual clarity, fast faceted filtering, transparent shipping, and verified reviews decide whether shoppers add to cart. Optimizing both templates for mobile speed and zero-friction discovery directly lifts revenue per organic session.

## How It Works & Why It Matters

Category pages (PLPs) are the primary ranking workhorses for non-brand commercial queries ('waterproof hiking boots'), yet many stores sabotage them with giant 500-word SEO intro walls that push products below the fold, sluggish filter reloads (poor INP), and missing quick-glance swatches or ratings. Product Detail Pages (PDPs) capture high-intent specific queries and must immediately answer five buyer questions above the fold: What does it look like in real use? What is the total price? Is my size/variant in stock? When will it arrive? And what happens if it doesn't fit? Clean visual merchandising paired with instant stock/shipping clarity and sticky mobile Add-to-Cart buttons closes the gap between browsing and purchase.

## Core Concepts

- **Above-the-Fold Product Grid (PLP):** Keeping category headers concise (H1 + 1-2 sentence intro + quick-filter chips) so at least the first row of products is visible immediately on mobile, moving long SEO buying copy below the product grid.
- **Faceted Filter Ergonomics & Speed:** Providing fast, URL-clean filters for size, color, price, rating, and availability that update results in under 200ms (INP-safe) while canonicalizing or blocking crawl traps.
- **PDP Buy-Box Completeness:** Consolidating product title, star rating link, price, variant/size selector with live stock indicator, Add-to-Cart button, exact delivery date, and free-return notice into one cohesive scannable block.
- **In-Context & UGC Product Media:** Combining crisp studio shots with scale-reference lifestyle photos, 10-second product clips, and verified buyer photos so shoppers eliminate fit, color, and quality uncertainty.

## Step-by-Step Playbook

1. Move verbose SEO category descriptions below the product grid, retaining only a concise H1, a 1-2 line value summary, and horizontally scrollable quick-filter chips above the fold.
2. Display key decision attributes directly on PLP cards: primary + hover/swatch image, price, star rating with review count, and clear 'Out of Stock' or 'Low Stock' badges.
3. Optimize the PDP Buy Box so title, price, rating anchor, variant picker, primary Add-to-Cart button, and calendar delivery estimate ('Order in 3h for Thu delivery') are scannable without hunting.
4. Add interactive size/fit guides ('True to size — 84% of buyers agree') and filterable verified-buyer reviews with customer photos.
5. Deploy a compact sticky mobile Add-to-Cart bar once the main buy box scrolls out of view, showing selected variant and price.
6. Enforce AVIF/WebP responsive images (`srcset`) and reserve gallery aspect ratios to hold mobile PDP LCP <= 2.5s and CLS <= 0.05.

## PLP vs. PDP SXO Priorities

| Template | Primary Shopper Job | Top 3 Conversion Levers |
| --- | --- | --- |
| Category Page (PLP) | Narrow 50+ options to 2-3 finalists | Fast filters (INP<=200ms), swatches/ratings, products above fold |
| Product Page (PDP) | Validate fit, quality, price & delivery | Complete buy box, real-use media, verified photo reviews |
| Out-of-Stock PDP | Find equivalent or restock date | In-stock similar alternatives + email/SMS restock alert |

## Real-World Example: PLP Header Trim & PDP Buy-Box Overhaul

An outdoor gear retailer placed 350-word SEO paragraphs above its category grids and listed vague 'Ships in 3-5 business days' text on PDPs. Moving SEO copy below the product grid, adding mobile quick-filter chips (Waterproof, Weight, Price), and upgrading the PDP buy box with exact calendar delivery dates plus a sticky mobile Add-to-Cart bar lifted PLP-to-PDP click-through by 24%, PDP Add-to-Cart rate from 6.2% to 8.9% (+43%), and organic revenue per session by 31%.

```text
<!-- High-Converting PDP Buy Box Structure -->
<section class="pdp-buy-box" aria-label="Purchase Options">
  <h1>TrailLite Waterproof Hiking Boot</h1>
  <a href="#reviews" class="rating-link">4.7 / 5 (418 verified reviews)</a>
  <p class="price">$168.00 <span class="ship-note">· Free shipping &amp; 60-day returns</span></p>
  <p class="delivery-eta">Arrives by <strong>Thursday, Dec 10</strong> if ordered within 4 hrs.</p>
  <button type="button" class="btn-atc">Add to Cart — $168.00</button>
</section>
```

## Common Mistakes to Avoid

- Placing 400-word SEO keyword walls above category product grids, forcing mobile shoppers to scroll twice before seeing a single product.
- Letting shoppers select a size/color only to show 'Out of Stock' after clicking Add to Cart instead of graying out unavailable variants upfront.
- Leaving out-of-stock organic PDPs as dead ends with zero similar in-stock alternatives or restock alerts.
- Hiding shipping costs and return windows in a separate footer page instead of stating them inside the buy box.

## Action Checklist

- [ ] Category pages display products above the fold on mobile with long SEO text placed below the grid.
- [ ] Faceted filters update in <= 200ms (INP-safe) and clearly show active filter chips with 1-tap reset.
- [ ] PDP buy box displays price, rating anchor, live variant stock, calendar delivery date, and return policy.
- [ ] Out-of-stock PDPs surface 3-4 similar in-stock products plus a 1-field restock alert.
- [ ] Sticky mobile Add-to-Cart bar activates smoothly when the primary buy box scrolls out of view.

## Key Metrics to Track

- PLP-to-PDP Click-Through Rate
- PDP Add-to-Cart (ATC) Rate
- Revenue Per Organic Session (RPOS)
- Mobile PDP LCP & Filter INP
