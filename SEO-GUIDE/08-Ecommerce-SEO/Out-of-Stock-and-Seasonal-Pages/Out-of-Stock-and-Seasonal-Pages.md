# Out-of-Stock & Seasonal Pages

> **Pillar:** 08 · E-commerce SEO  
> **Phase:** Specialized & Modern Search

## Overview

Deleting products the moment they sell out destroys hard-earned rankings and backlinks—especially for seasonal items like Black Friday deals or winter jackets. Handling temporary vs. permanent stockouts correctly preserves SEO equity year after year.

## Core Concepts

- **Temporarily Out of Stock:** Keep the URL live (200 OK), update Offer schema to OutOfStock, add a 'Notify Me' signup, and show in-stock alternatives.
- **Permanently Discontinued (With Backlinks/Demand):** 301-redirect to the closest direct replacement model or parent category.
- **Permanently Discontinued (Zero Links/Demand):** Return a clean 404 or 410 status code and remove from internal links and XML sitemaps.
- **Evergreen Seasonal URLs:** Reuse the exact same URL every year (/black-friday-deals/) instead of creating /black-friday-2025/, /2026/.

## Step-by-Step Playbook

1. Define a clear 3-tier stockout policy with your dev and merchandising teams before peak season.
2. For temporary stockouts, keep the page 200 OK, display restock ETA + email alert, and suggest 3 similar in-stock items.
3. For retired products with backlinks or search volume, 301-redirect to the successor model (or parent category if none exists).
4. For seasonal promos, keep one evergreen URL live year-round and refresh its offers each season.
5. Remove permanently retired URLs from XML sitemaps and internal category grids.

## Real-World Example: Compounding Black Friday Rankings

Instead of launching a brand-new '/black-friday-2026/' URL every October, a retailer kept '/black-friday/' live year-round with an off-season VIP signup. By year 3, accumulated backlinks kept it #2 nationwide before November even started.

```text
Temp OOS:     Keep 200 OK + 'Notify Me' + Related In-Stock Items
Retired+Links: 301 Redirect -> Successor Product / Parent Category
Retired+Dead:  Return 410 Gone + Remove from Sitemap
```

## Common Mistakes to Avoid

- Auto-deleting sold-out products into 404s every week, wiping out rankings.
- Creating new dated URLs every year for recurring seasonal sales.
- Leaving permanently dead products indexed for years with zero alternatives.

## Action Checklist

- [ ] Temporary OOS pages stay 200 OK with OutOfStock schema and alternatives.
- [ ] Discontinued SKUs with backlinks 301-redirect cleanly.
- [ ] Seasonal promo URLs remain evergreen year after year.
- [ ] XML sitemaps exclude permanently retired SKUs.

## Key Metrics to Track

- Retained Traffic on Seasonal URLs
- OOS-to-Alternative Click Rate
- 404 Rate on Active Backlinks
