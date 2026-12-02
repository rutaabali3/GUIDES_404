# Google Search Console

> **Pillar:** 13 · SEO Analytics & Measurement  
> **Phase:** Measurement, Automation & Growth

## Overview

Google Search Console (GSC) is Google's free, first-party diagnostic and reporting platform showing exact search queries, impressions, clicks, indexing status, Core Web Vitals, and manual actions. It is the single most accurate source of organic Google performance data.

## Core Concepts

- **Domain vs. URL-Prefix Property:** Domain properties track all protocols and subdomains (http/https/www) in one unified view via DNS verification.
- **Regex Query Filtering:** Using regular expressions in GSC Performance to isolate question queries, branded vs. non-branded terms, or specific clusters.
- **URL Inspection Tool:** Live-testing any URL to inspect crawl status, rendered HTML, canonical selection, and request indexing.
- **16-Month Data Window:** GSC stores only 16 months of data—connect BigQuery bulk export early so you never lose historical trends.

## Step-by-Step Playbook

1. Verify a Domain Property via DNS TXT record and submit your clean XML sitemap index.
2. Enable GSC BigQuery Bulk Data Export (free tier covers most sites) to preserve unlimited historical query data.
3. Use regex filters weekly to separate Branded vs. Non-Branded clicks and find high-impression, low-CTR opportunities.
4. Check Indexing > Pages, Experience > Core Web Vitals, and Enhancements monthly for new errors.
5. Compare 3-month vs. previous 3-month (and YoY) periods to spot decaying pages early.

## Real-World Example: Useful GSC Regex Filters

Filtering GSC queries with a question regex immediately surfaced 85 unanswered long-tail questions that a site turned into FAQ sections, adding 14,000 monthly clicks.

```text
# Question queries regex:
^(who|what|where|when|why|how|can|does|is)\b

# Commercial intent regex:
\b(best|vs|versus|alternative|pricing|review|buy)\b
```

## Common Mistakes to Avoid

- Evaluating overall SEO growth without separating branded searches from non-branded searches.
- Never backing up GSC data before the 16-month rolling window expires.
- Ignoring 'Crawled – currently not indexed' spikes in the Pages report.

## Action Checklist

- [ ] Domain property verified via DNS.
- [ ] XML sitemap submitted and BigQuery export enabled.
- [ ] Branded vs. non-branded regex views saved.
- [ ] Monthly checks scheduled for Indexing, CWV, and Manual Actions.

## Key Metrics to Track

- Non-Branded Clicks & Impressions
- Average CTR & Position
- Valid Indexed URLs
