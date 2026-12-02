# URL Structure & Slugs

> **Pillar:** 03 · On-Page SEO  
> **Phase:** Core Foundations

## Overview

Clean, readable URLs tell users and search engines what a page is about before it even loads. Good URL structure stays short, descriptive, consistent, and evergreen so you never have to break links with unnecessary redirects later.

## Core Concepts

- **URL Slug:** The final identifying part of a web address (e.g., /technical-seo-checklist/).
- **Hyphens vs. Underscores:** Always separate words with hyphens (-), never underscores (_) or spaces (%20).
- **Evergreen URLs:** Omitting years or item counts (/best-crm-tools/ instead of /top-10-crm-tools-2024/) lets you update content without changing the URL.
- **Trailing Slash & Case Consistency:** Pick one standard—lowercase only, with or without a trailing slash—and 301-redirect variations.

## Step-by-Step Playbook

1. Keep slugs concise (3–5 words) containing your primary keyword.
2. Use lowercase letters and hyphens only; strip stop words ('and', 'the', 'of') when unnecessary.
3. Avoid putting dates, numbers, or deep multi-level category folders in URLs if articles may move or expand.
4. Enforce a single canonical version (HTTPS + www/non-www + lowercase) via server-level 301 redirects.
5. Never change an already-ranking URL unless necessary—and if you do, always map a 1-to-1 301 redirect.

## Real-World Example: Cleaning Up a Messy URL Slug

Standardizing product and blog URLs during a platform migration eliminated thousands of duplicate uppercase/parameter variants and simplified analytics reporting.

```text
Messy: https://example.com/blog/2024/03/15/10_Best_SEO_Tools_For_Beginners_2024?ref=home
Clean: https://example.com/blog/best-seo-tools/
```

## Common Mistakes to Avoid

- Including the year or list count in the URL slug, forcing awkward mismatches or redirects later.
- Allowing both /SEO-Guide and /seo-guide to return 200 OK as duplicate pages.
- Changing live URLs casually without setting up 301 redirects.

## Action Checklist

- [ ] All new URLs are lowercase, hyphenated, and 3–5 words.
- [ ] No dates or mutable counts baked into evergreen slugs.
- [ ] Server enforces consistent HTTPS, host, and trailing-slash format.
- [ ] Any legacy URL changes have verified 301 redirects.

## Key Metrics to Track

- Duplicate URL Count
- Redirect Chain Count
- Clean Analytics Grouping
