# Canonical Tags & Duplicates

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

A canonical tag (<link rel='canonical'>) tells search engines which URL is the master version when identical or near-identical content exists across multiple URLs. Proper canonicals consolidate ranking signals and prevent duplicate parameter pages from splitting your authority.

## Core Concepts

- **Self-Referencing Canonical:** Every unique, indexable page should point its canonical tag to itself to guard against UTM or tracking parameter duplicates.
- **Cross-Page Canonical:** Pointing a duplicate or syndicated copy to the original master URL so link equity consolidates.
- **Hint, Not Directive:** Google treats canonical tags as strong hints—conflicting internal links, redirects, or sitemaps can cause Google to override yours.
- **HTTP Header Canonical:** Using Link: <URL>; rel='canonical' in HTTP headers for PDFs or non-HTML assets.

## Step-by-Step Playbook

1. Add a clean, absolute (https://...) self-referencing canonical tag to every indexable page.
2. Ensure tracking parameters (?utm_source=, ?fbclid=) canonicalize cleanly back to the base URL.
3. Check GSC's 'Duplicate, Google chose different canonical than user' report to find conflicting signals.
4. Verify that canonical target URLs always return 200 OK (never 404 or 301) and are not noindexed.
5. Avoid pointing paginated pages (/page/2/, /page/3/) to page 1—each paginated page should self-canonicalize.

## Real-World Example: Correct Absolute Canonical Tag

An e-commerce store had products accessible under 3 category URLs each, splitting link equity three ways. Enforcing one consistent canonical product URL (/products/blue-hoodie/) consolidated rankings and lifted product traffic 26%.

```text
<link rel="canonical" href="https://example.com/products/blue-hoodie/" />
```

## Common Mistakes to Avoid

- Using relative paths (/page/) instead of full absolute URLs (https://example.com/page/).
- Pointing every page on the site accidentally to the homepage.
- Canonicalizing paginated archive pages (/page/2/) back to /page/1/, hiding deeper products.

## Action Checklist

- [ ] Every indexable page has one valid absolute canonical tag in <head>.
- [ ] Canonical targets return 200 OK and match XML sitemap URLs.
- [ ] No canonical chains or loops exist.
- [ ] GSC 'Google chose different canonical' report audited and clean.

## Key Metrics to Track

- Google-Selected vs. User-Selected Canonical Match Rate
- Duplicate URLs Excluded
- Canonical Error Count
