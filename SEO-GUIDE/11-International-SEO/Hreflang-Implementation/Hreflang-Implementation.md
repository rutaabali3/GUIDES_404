# Hreflang Implementation

> **Pillar:** 11 · International SEO  
> **Phase:** Specialized & Modern Search

## Overview

Hreflang annotations tell search engines which language and regional version of a page to show to users in each country—preventing UK shoppers from landing on your US dollar checkout page. It is powerful but notoriously easy to misconfigure if return tags or ISO codes are wrong.

## Core Concepts

- **Reciprocal (Return) Tags:** If Page A links to Page B via hreflang, Page B MUST link back to Page A—otherwise Google ignores the annotation.
- **Self-Referencing Hreflang:** Every page in an hreflang cluster must also include an hreflang entry pointing to itself.
- **ISO Code Standards:** Language uses ISO 639-1 ('en', 'es', 'ar') and optional region uses ISO 3166-1 Alpha-2 ('GB' for UK, NOT 'UK'!).
- **x-default Fallback:** Designates the default global page or country-selector page for users whose locale doesn't match any listed tag.

## Step-by-Step Playbook

1. Choose ONE implementation method: HTML <link rel='alternate' hreflang='...'> tags (small sites) OR XML Sitemap hreflang (large 1,000+ URL sites).
2. Verify every ISO language and country code (e.g., en-GB, not en-UK; es-MX, not es-LA).
3. Ensure every URL in the cluster includes itself, every sibling equivalent, and an x-default fallback.
4. Confirm every URL referenced in hreflang is 200 OK, indexable, and self-canonical (never canonicalize /uk/ to /us/).
5. Audit hreflang clusters after launch with Screaming Frog's Hreflang tab to catch missing return links.

## Real-World Example: Valid HTML Hreflang Cluster

Fixing invalid 'en-UK' codes to 'en-GB' and restoring missing reciprocal tags stopped US pages from outranking UK pages in London, lifting UK checkout conversions by 18%.

```text
<link rel="alternate" hreflang="en-US" href="https://example.com/us/pricing/" />
<link rel="alternate" hreflang="en-GB" href="https://example.com/uk/pricing/" />
<link rel="alternate" hreflang="es-ES" href="https://example.com/es/precios/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/us/pricing/" />
```

## Common Mistakes to Avoid

- Using 'en-UK' instead of the valid ISO code 'en-GB'.
- Pointing /uk/ canonical tag to /us/ while also using hreflang (contradicts hreflang completely).
- Forgetting reciprocal return links or including 301/404 URLs in hreflang.

## Action Checklist

- [ ] Valid ISO 639-1 language and ISO 3166-1 country codes verified.
- [ ] 100% reciprocal return tags and self-references confirmed.
- [ ] x-default fallback specified.
- [ ] All hreflang URLs return 200 OK and self-canonicalize.

## Key Metrics to Track

- Hreflang Validation Error Count (Target: 0)
- Wrong-Country URL Impressions
- Regional Bounce Rate
