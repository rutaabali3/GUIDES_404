# Indexing & Index Management

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Indexing is the process of storing your pages in Google's database so they can appear in search results. Good index management ensures every valuable page is indexed quickly while keeping low-value, duplicate, or private pages out of the index.

## Core Concepts

- **Discovered – Currently Not Indexed:** Google knows the URL exists but hasn't crawled it yet (often crawl budget or low internal-link priority).
- **Crawled – Currently Not Indexed:** Google crawled the page and chose not to index it—usually a content quality, uniqueness, or thin-page signal.
- **Meta Robots Noindex:** The reliable way to remove or exclude a page from Google's index (the page must remain crawlable so Google sees the tag).
- **Index Bloat:** Thousands of thin tag, author, attachment, or parameter pages diluting overall domain quality.

## Step-by-Step Playbook

1. Review Google Search Console > Indexing > Pages monthly to track indexed vs. excluded URLs.
2. Investigate 'Crawled – currently not indexed' URLs: improve thin content, strengthen internal links, or prune them.
3. Apply <meta name='robots' content='noindex, follow'> to thank-you pages, internal search results, and thin archive pages.
4. Never pair noindex with a robots.txt Disallow on the same URL—bots can't read the noindex tag if blocked.
5. Use the URL Inspection tool for high-priority new or updated pages to confirm live indexability.

## Real-World Example: Clearing Index Bloat on WordPress

A small business site had 120 real pages but 2,400 indexed URLs due to thin tag archives and media attachment pages. Setting tags and attachments to noindex reduced the index to 120 high-quality URLs and lifted organic traffic 29% in two months.

```text
<!-- Reliable exclusion from search index -->
<meta name="robots" content="noindex, follow">
```

## Common Mistakes to Avoid

- Blocking a page in robots.txt and expecting it to disappear from Google's index.
- Leaving staging or test subdomains indexable without password protection or noindex.
- Ignoring rising 'Crawled – currently not indexed' counts.

## Action Checklist

- [ ] GSC Pages report audited for unexpected exclusions.
- [ ] Staging environments protected with HTTP auth or noindex.
- [ ] Thin utility pages (cart, login, search, thank-you) set to noindex.
- [ ] No conflict between robots.txt Disallow and meta noindex.

## Key Metrics to Track

- Valid Indexed Pages vs. Target Count
- Crawled-Not-Indexed Ratio
- Time from Publish to Index
