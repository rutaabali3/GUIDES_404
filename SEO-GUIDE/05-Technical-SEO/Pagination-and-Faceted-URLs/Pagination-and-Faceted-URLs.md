# Pagination & Faceted URLs

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Pagination splits long lists of products or posts across numbered pages (/page/2/), while faceted navigation lets users filter by color, size, price, or brand. Without clear SEO rules, filters and pagination create thousands of duplicate URLs that drain crawl budget.

## Core Concepts

- **Self-Canonical Pagination:** Each paginated page (/page/2/, /page/3/) should have a self-referencing canonical and remain indexable so Google can reach deeper items.
- **Crawlable Pagination Links:** Use real <a href='?page=2'> links rather than JS-only 'Load More' buttons with no fallback URLs.
- **Indexable vs. Non-Indexable Facets:** Allow indexing only for high-demand single-attribute filters (e.g., 'red running shoes'); block multi-filter combinations and sort orders.
- **Consistent Parameter Ordering:** Ensuring ?color=red&size=10 and ?size=10&color=red don't create duplicate URLs.

## Step-by-Step Playbook

1. Make every paginated page self-canonicalize and link sequentially with clean <a href> links.
2. Audit your site's filter parameters and list the few high-search-demand facets worth indexing as clean static URLs.
3. Prevent indexing and crawling of low-value facets (price ranges, sort=newest, multi-select combinations) via robots.txt or noindex.
4. Avoid rel='prev'/rel='next' reliance alone—Google no longer uses them as indexing signals.
5. Monitor GSC 'Alternate page with proper canonical' and 'Crawled – not indexed' for parameter leaks.

## Real-World Example: Controlling Facet Index Bloat

A job board allowed every combination of city + salary + experience + date-posted to be indexed, creating 1.4 million near-empty pages. Indexing only clean '/jobs/city/' and '/jobs/role/' pages and blocking multi-filter parameters grew organic traffic 68%.

```text
Indexable:     /shoes/running/          (High demand)
Indexable:     /shoes/running/nike/     (High demand)
Non-Indexable: /shoes/?sort=price_asc&size=10&color=blue
```

## Common Mistakes to Avoid

- Canonicalizing /page/2/ and /page/3/ back to /page/1/.
- Using infinite scroll without paginated <a href> fallback links.
- Letting sort, currency, or multi-filter URLs get indexed freely.

## Action Checklist

- [ ] Paginated pages self-canonicalize and use real <a href> links.
- [ ] High-value facets use clean, static, indexable URLs.
- [ ] Sort orders and multi-filter combinations blocked from index bloat.
- [ ] GSC index coverage stays clean of parameter duplicates.

## Key Metrics to Track

- Indexed Parameter URLs
- Crawl Budget on Core Categories
- Category Organic Traffic
