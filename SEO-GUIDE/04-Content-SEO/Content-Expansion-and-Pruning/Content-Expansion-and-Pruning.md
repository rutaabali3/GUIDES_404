# Content Expansion & Pruning

> **Pillar:** 04 · Content SEO  
> **Phase:** Core Foundations

## Overview

As websites grow over years, they accumulate thin, outdated, or zero-traffic pages that dilute sitewide quality and waste crawl budget. Content pruning decides whether each underperforming URL should be expanded, merged into a stronger page, or removed cleanly.

## Core Concepts

- **Keep & Expand:** Pages targeting valuable keywords with weak coverage that deserve a full rewrite or deeper detail.
- **Consolidate & 301 Redirect:** Merging two or more overlapping, thin posts into one authoritative guide and 301-redirecting the old URLs.
- **Prune (410 / Noindex):** Removing truly obsolete, off-topic, zero-traffic pages with no backlinks or business value.
- **Index Bloat:** Thousands of low-value tag pages, empty search results, or old announcements dragging down overall site quality.

## Step-by-Step Playbook

1. Export every indexable URL with 12-month GSC clicks/impressions, GA4 conversions, and Ahrefs referring domains.
2. Flag pages with < 10 organic clicks in 12 months, zero conversions, and zero quality backlinks.
3. Sort flagged URLs into four buckets: Keep (business-critical), Expand, Merge + 301, or Delete (410).
4. Before deleting or merging, update all internal links pointing to retired URLs.
5. Submit an updated XML sitemap and monitor crawl stats and sitewide traffic over 60–90 days.

## Real-World Example: Pruning 40% of a Bloated Blog

A 7-year-old SaaS blog had 650 posts, 260 of which were outdated company news and 200-word filler posts generating zero traffic. Pruning 190 dead posts (410) and merging 70 overlapping posts into 20 strong guides lifted overall organic traffic by 41% in four months.

```text
Decision Tree:
Valuable topic + thin?      -> Expand
Overlaps another URL?       -> Merge + 301 Redirect
Zero traffic/links/value?   -> Delete (410) or Noindex
```

## Common Mistakes to Avoid

- Deleting pages with strong backlinks without 301-redirecting them to a relevant replacement.
- Pruning pages that have low search traffic but high direct/referral conversions (like pricing or case studies).
- Leaving internal links pointing to deleted 410 pages.

## Action Checklist

- [ ] 12-month traffic, conversions, and backlinks checked before touching any URL.
- [ ] Merged URLs have 1-to-1 301 redirects to the surviving guide.
- [ ] Internal links updated to remove dead/redirected paths.
- [ ] XML sitemap cleaned after pruning.

## Key Metrics to Track

- Average Traffic per Indexed URL
- Crawl Efficiency
- Sitewide Organic Traffic Post-Prune
