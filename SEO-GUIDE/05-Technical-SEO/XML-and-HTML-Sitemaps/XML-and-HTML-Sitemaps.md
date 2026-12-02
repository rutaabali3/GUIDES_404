# XML & HTML Sitemaps

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

An XML sitemap is a machine-readable file listing the important URLs you want search engines to crawl and index, while an HTML sitemap helps human visitors navigate large sites. Keeping XML sitemaps clean and dynamic accelerates discovery of new and updated content.

## Core Concepts

- **XML Sitemap Index:** A master index file linking to child sitemaps (e.g., posts, products, categories)—essential when exceeding 50,000 URLs or 50 MB.
- **Canonical-Only Rule:** An XML sitemap should contain ONLY 200-OK, indexable, self-canonical URLs—never 404s, 301s, or noindex pages.
- **Accurate <lastmod>:** Google uses the <lastmod> timestamp only when it reflects real, meaningful page updates (not fake daily timestamps).
- **Image & Video Sitemaps:** Optional extensions helping search engines discover media assets embedded via JavaScript or CDNs.

## Step-by-Step Playbook

1. Generate dynamic XML sitemaps automatically via your CMS or build pipeline so new pages appear instantly.
2. Split large sites into logical child sitemaps (products, categories, blog) to diagnose indexing issues by section in GSC.
3. Audit sitemaps quarterly with Screaming Frog to strip out redirected, non-canonical, noindexed, or 404 URLs.
4. Reference your sitemap index URL in robots.txt and submit it directly in Google Search Console and Bing Webmaster Tools.
5. Ignore deprecated <priority> and <changefreq> tags—Google ignores them.

## Real-World Example: Clean XML Sitemap Entry

Splitting a 45,000-URL marketplace into separate product, category, and blog sitemaps immediately exposed that 60% of blog posts were indexed while only 18% of product pages were—pinpointing where to focus fixes.

```text
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/technical-seo/</loc>
    <lastmod>2026-04-12</lastmod>
  </url>
</urlset>
```

## Common Mistakes to Avoid

- Leaving 404s, 301 redirects, or noindexed URLs inside XML sitemaps.
- Auto-updating <lastmod> to today's date on every page even when nothing changed.
- Forgetting to submit the sitemap in GSC and Bing Webmaster Tools.

## Action Checklist

- [ ] XML sitemap is auto-generated and under 50,000 URLs / 50 MB per file.
- [ ] 100% of listed URLs return 200 OK and are indexable canonicals.
- [ ] <lastmod> reflects genuine content updates.
- [ ] Sitemap declared in robots.txt and submitted in GSC & Bing.

## Key Metrics to Track

- Submitted vs. Indexed Ratio per Sitemap
- Sitemap Errors/Warnings (Target: 0)
- Discovery Speed
