# Robots.txt & Meta Robots

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Robots.txt controls where search engine bots are allowed to crawl, while meta robots tags (and X-Robots-Tag headers) control whether a crawled page is indexed or its links are followed. Mixing up these two directives is one of the most common—and costly—technical SEO mistakes.

## Core Concepts

- **robots.txt:** A plain-text file at /robots.txt giving crawl permissions (Allow / Disallow) per user-agent.
- **Meta Robots Tag:** An HTML <meta name='robots'> tag controlling page-level indexing (index/noindex) and link following (follow/nofollow).
- **X-Robots-Tag:** An HTTP response header applying indexing rules to non-HTML files like PDFs, images, or downloads.
- **Crawl vs. Index Rule:** Blocking a URL in robots.txt stops crawling, NOT indexing—URLs with external links can still appear in Google without snippets.

## Step-by-Step Playbook

1. Place a clean robots.txt file at the root of every subdomain (https://domain.com/robots.txt).
2. Allow all essential CSS, JS, and image directories so Google can render pages properly.
3. Use Disallow only for crawl-waste areas (admin panels, internal search, cart, infinite filter parameters).
4. Use meta robots 'noindex' (or X-Robots-Tag for PDFs) whenever you want a page removed from search results.
5. Test every robots.txt edit in Google Search Console's robots.txt report before deploying to production.

## Real-World Example: Production-Ready robots.txt

A developer accidentally pushed 'Disallow: /' from staging to production, wiping out 90% of organic traffic in 5 days. Adding an automated robots.txt change alert prevented it from ever happening again.

```text
User-agent: *
Disallow: /wp-admin/
Disallow: /cart/
Disallow: /search/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://example.com/sitemap_index.xml
```

## Common Mistakes to Avoid

- Accidentally deploying 'Disallow: /' from a staging environment to live production.
- Using robots.txt Disallow to hide sensitive private files (anyone can read robots.txt; use authentication instead).
- Blocking a page in robots.txt while trying to de-index it with a noindex tag.

## Action Checklist

- [ ] robots.txt returns 200 OK at root domain.
- [ ] No accidental Disallow blocking key pages, CSS, or JS.
- [ ] Sitemap URL declared at the bottom of robots.txt.
- [ ] De-indexing handled via meta noindex or X-Robots-Tag, not Disallow.

## Key Metrics to Track

- Blocked-by-Robots.txt Count (GSC)
- Robots.txt Fetch Status
- Unintended De-indexing Incidents (0)
