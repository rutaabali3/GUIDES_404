# How Search Engines Work

> **Pillar:** 01 · SEO Fundamentals & Strategy  
> **Phase:** Core Foundations

## Overview

Search engines discover web pages, process their code and text, store them in a massive index, and rank the best matches whenever someone searches. Understanding this four-stage pipeline helps you fix the exact bottleneck stopping your pages from getting traffic.

## Core Concepts

- **Crawling:** Automated bots (like Googlebot and Bingbot) follow internal links, backlinks, and XML sitemaps to discover new or updated URLs.
- **Rendering:** For JavaScript-heavy sites, the search engine executes JS in a headless browser to see the final HTML and text users see.
- **Indexing:** The engine parses headings, text, images, and structured data, removes duplicates, and stores canonical URLs in its searchable database.
- **Ranking:** Algorithms score indexed pages in milliseconds based on relevance, search intent, page quality, authority, and user experience.

## Step-by-Step Playbook

1. Verify your site is crawlable by checking robots.txt and ensuring key pages are linked from your main navigation.
2. Inspect important URLs in Google Search Console's URL Inspection tool to confirm how Google renders your final HTML.
3. Submit a clean XML sitemap containing only indexable, canonical 200-OK URLs.
4. Run a 'site:yourdomain.com' check and compare the indexed page count against your actual published URLs.
5. Match each target page to a single clear search intent so ranking algorithms can confidently place it.

## Real-World Example: Diagnosing a Page Stuck in 'Discovered – Currently Not Indexed'

An online store launched 400 product pages, but only 90 appeared in Google. Checking Search Console showed the remaining 310 were crawled or discovered but skipped because they had thin two-sentence manufacturer descriptions and zero internal links. Adding unique buying notes and linking them from category hubs got 94% indexed within three weeks.

```text
Crawl (Discovery) -> Render (HTML/JS) -> Index (Store Canonical) -> Rank (Serve Results)
```

## Common Mistakes to Avoid

- Assuming publishing a page means Google automatically indexes and ranks it.
- Blocking CSS or JavaScript files in robots.txt, which breaks Google's rendering view.
- Publishing duplicate or near-empty pages that waste crawl budget and get filtered out.

## Action Checklist

- [ ] Robots.txt allows crawling of all public pages, CSS, and JS assets.
- [ ] XML sitemap is submitted and error-free in Google Search Console.
- [ ] Every important page is reachable within 3 clicks from the homepage.
- [ ] Rendered HTML shows main text and links without requiring user clicks.

## Key Metrics to Track

- Indexed vs. Submitted URLs (GSC)
- Crawl Stats & Response Time
- Impressions on New Pages
