# Faceted Navigation & Filters

> **Pillar:** 08 · E-commerce SEO  
> **Phase:** Specialized & Modern Search

## Overview

Faceted navigation lets shoppers filter products by brand, size, color, price, or rating—great for UX, but dangerous for SEO if every filter combination generates an indexable URL. Smart facet control indexes only high-demand combinations while blocking infinite crawl traps.

## Core Concepts

- **Combinatorial Explosion:** Just 5 filter types with 10 options each can create 100,000+ useless near-duplicate URLs.
- **Demand-Backed Static Facets:** Allowing indexing only for clean, high-search-volume single or dual facets (e.g., '/mens-jackets/black/').
- **Blocked Utility Parameters:** Disallowing sort orders (?sort=price), pagination+filter combos, and arbitrary price ranges.
- **Noindex vs. Robots.txt:** Blocking via robots.txt stops crawl waste upfront; canonical/noindex cleans up already-indexed filter URLs.

## Step-by-Step Playbook

1. Audit keyword demand to decide which 1–2 filter types (typically Brand, Color, or Material) deserve indexable landing pages.
2. Give indexable facets clean static URLs, unique H1s, and unique title tags.
3. Block non-indexable parameters (sort, price, size, multi-select combinations) from crawling and indexing.
4. Ensure filter links for non-indexable facets don't create thousands of wasted crawlable <a href> paths.
5. Monitor GSC Indexing > Pages monthly to verify filter URLs aren't leaking into the index.

## Real-World Example: Selective Facet Indexing

A shoe retailer indexed Brand + Category pages ('/running-shoes/asics/') while blocking Size, Width, Price, and Sort parameters—slashing indexed junk from 190,000 URLs to 4,200 clean pages and boosting category traffic 55%.

```text
Allow Index:  /dresses/summer/   &   /dresses/linen/
Block Crawl:  /dresses/?size=M&price=0-50&sort=newest
```

## Common Mistakes to Avoid

- Letting every checkbox filter combination generate a unique indexable URL.
- Blocking ALL filters indiscriminately and missing huge 'Brand + Category' search demand.
- Relying solely on canonical tags when Googlebot is still wasting 80% of crawl budget on filter URLs.

## Action Checklist

- [ ] High-demand facets mapped to clean, indexable static URLs.
- [ ] Sort, price, and multi-filter combos blocked from crawl waste.
- [ ] Indexed page count matches target catalog + category count.
- [ ] Zero parameter bloat in XML sitemaps.

## Key Metrics to Track

- Indexed URLs vs. Real Catalog Size
- Crawl Budget Efficiency
- Faceted Landing Page Revenue
