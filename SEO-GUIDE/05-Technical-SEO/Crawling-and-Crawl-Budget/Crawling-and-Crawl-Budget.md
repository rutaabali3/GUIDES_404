# Crawling & Crawl Budget

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Crawl budget is the number of pages a search engine bot will crawl on your site within a given timeframe, shaped by crawl capacity (server speed) and crawl demand (page popularity). While small sites under a few thousand URLs rarely hit crawl limits, large e-commerce, news, or programmatic sites can suffer serious ranking delays if bots waste time on junk URLs.

## Core Concepts

- **Crawl Capacity Limit:** How fast Googlebot can crawl without overloading your server—slow TTFB or 5xx errors immediately throttle crawling.
- **Crawl Demand:** How often Google wants to revisit a page based on popularity, links, and update frequency.
- **Crawl Traps:** Infinite calendar links, endless faceted filter combinations, or session IDs that generate millions of useless URLs.
- **GSC Crawl Stats:** The Google Search Console report showing daily crawl requests, response codes, and average response time.

## Step-by-Step Playbook

1. Check Google Search Console > Settings > Crawl Stats for spikes in 5xx errors, 404s, or slow response times (> 500ms).
2. Block low-value parameter combinations, internal search results, and infinite calendars in robots.txt.
3. Fix redirect chains and broken internal links so bots spend requests on live 200-OK pages.
4. Keep XML sitemaps clean—list only canonical, indexable URLs and update <lastmod> accurately.
5. Improve server response time (TTFB) via CDN caching and database query optimization.

## Real-World Example: Stopping a Faceted-Filter Crawl Trap

An online apparel store had 8,000 products, but Googlebot was crawling 420,000 URLs/week because multi-color/size/sort filters created endless parameter combinations. Blocking sort/filter parameters in robots.txt cut wasted crawls by 84% and sped up new-product indexing from 3 weeks to 2 days.

```text
# Block low-value crawl traps in robots.txt
User-agent: *
Disallow: /*?sort=
Disallow: /*?price_min=
Disallow: /search/
```

## Common Mistakes to Avoid

- Worrying about crawl budget on a 50-page brochure website.
- Blocking pages with robots.txt when they are already indexed and actually need a noindex tag first.
- Leaving slow 5xx server timeouts unresolved.

## Action Checklist

- [ ] GSC Crawl Stats average response time stays under 300–500ms.
- [ ] Server 5xx error rate is near 0%.
- [ ] Internal search and infinite filter parameters blocked cleanly.
- [ ] Sitemap contains only live, canonical 200-OK URLs.

## Key Metrics to Track

- Average Crawl Response Time (ms)
- Percentage of Crawls on 200-OK Canonical URLs
- New Page Discovery Time
