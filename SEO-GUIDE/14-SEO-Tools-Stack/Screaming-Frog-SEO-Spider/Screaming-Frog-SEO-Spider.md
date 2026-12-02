# Screaming Frog SEO Spider

> **Pillar:** 14 · SEO Tools Stack  
> **Phase:** Measurement, Automation & Growth

## Overview

Screaming Frog SEO Spider is the industry-standard desktop website crawler for technical SEO audits. It crawls your site like a search bot—finding broken links, redirect chains, duplicate titles, canonical conflicts, orphan pages, and JavaScript rendering issues in minutes.

## Core Concepts

- **Spider Mode vs. List Mode:** Spider Mode crawls an entire site via links; List Mode audits a specific uploaded list of URLs (essential for checking 301 redirect maps).
- **JavaScript Rendering Mode:** Switches from raw HTML to headless Chromium rendering so you can audit React/Vue/Next.js sites accurately.
- **API Integrations:** Connects directly to GSC, GA4, and PageSpeed Insights APIs to overlay real traffic and CWV data onto every crawled URL.
- **Custom Extraction (XPath / CSS):** Scrapes custom elements—like author names, product prices, or schema fields—across thousands of pages at once.

## Step-by-Step Playbook

1. Run a baseline crawl of your site (free up to 500 URLs; paid license for unlimited crawls and API integrations).
2. Check key tabs in priority order: Response Codes (4xx/5xx/3xx), Directives (noindex), Canonicals, Page Titles, H1, and Links (Click Depth).
3. Connect GSC + GA4 + XML Sitemap before crawling to automatically uncover Orphan Pages and zero-traffic bloat.
4. Use List Mode ('Always Follow Redirects') before every site migration to validate 100% of your 301 redirect map.
5. Save crawl snapshots monthly and use the 'Compare' feature to spot unintended technical regressions immediately.

## Real-World Example: Catching 300 Broken Internal Links in 2 Minutes

A quick Screaming Frog crawl caught 312 internal links pointing to old 301 redirects and 44 broken 404 links across a 2,000-page store. Bulk Export > All Inlinks gave developers exact source pages and anchor text to fix in one sprint.

```text
Top 5 Screaming Frog Audits:
1. 4xx/5xx & Redirect Chains  2. Canonical Conflicts  3. Orphan Pages (GSC+Sitemap)
4. Duplicate Titles/H1s       5. Pre-Migration List Mode 301 Check
```

## Common Mistakes to Avoid

- Crawling a 500,000-URL site in RAM mode without switching to Database Storage mode (crashes the app).
- Forgetting to enable JavaScript Rendering when auditing a SPA/React site.
- Handing raw CSV dumps to developers without filtering to actual priority issues.

## Action Checklist

- [ ] Database storage enabled for sites > 5,000 URLs.
- [ ] GSC, GA4, and XML Sitemap connected for orphan detection.
- [ ] Critical status codes, canonicals, and redirect chains audited.
- [ ] Crawl snapshots saved to track changes over time.

## Key Metrics to Track

- 4xx/5xx Error Count
- Redirect Chain Count
- Orphan Pages Detected & Fixed
