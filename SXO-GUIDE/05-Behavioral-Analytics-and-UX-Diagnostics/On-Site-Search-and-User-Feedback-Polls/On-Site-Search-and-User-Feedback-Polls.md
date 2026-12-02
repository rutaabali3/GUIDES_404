# On-Site Search & User Feedback Polls

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 05 · Behavioral Analytics & UX Diagnostics

## Overview

On-site search logs and targeted one-question feedback polls capture the exact words and unmet needs of visitors who are actively trying to convert. Visitors who use internal site search routinely convert 2x-3x higher than average—unless they hit zero-result dead ends or unanswered objections.

## How It Works & Why It Matters

Analytics and heatmaps show *where* users struggle, but internal search queries and micro-polls tell you *in their own words* what is missing from your page. When an organic visitor lands on a category or pricing page and immediately types 'HIPAA', 'return policy', or 'size chart' into your search bar, that query is a direct alarm that essential conversion information is buried or missing. Likewise, a non-intrusive bottom-corner one-question poll ('What is stopping you from starting today?' or 'Did you find what you needed?') triggered after 30-45 seconds on high-exit commercial pages gathers raw Voice-of-Customer objections you can fix within days.

## Core Concepts

- **Zero-Result Search Audit:** Tracking internal site-search queries that return zero products or articles. Fixing synonym gaps, typos, and missing SKUs or docs immediately captures high-intent demand.
- **On-Site Search Conversion Multiplier:** The consistently observed benchmark that visitors who execute an internal search convert 1.8x-3x higher than non-searchers because they hold explicit purchase intent.
- **Single-Question Exit/Hesitation Poll:** A lightweight, non-blocking corner micro-survey asking one targeted question on high-exit pricing, checkout, or product pages. Open-text responses uncover objections invisible in quantitative data.
- **Voice-of-Customer (VoC) Taxonomy:** Categorizing 100+ raw poll and search responses into structured buckets (Pricing Clarity, Missing Feature, Trust/Security, Stock/Sizing, UX Bug) to prioritize SXO backlog items by frequency.

## Step-by-Step Playbook

1. Enable Enhanced Measurement `view_search_results` in GA4 and pass a custom `search_result_count` parameter so you can filter directly to `search_result_count == 0`.
2. Export the top 100 internal search terms monthly along with their Search Exit Rate and Post-Search Conversion Rate.
3. Configure synonyms, typo tolerance, and direct query redirects in your site search engine (Algolia, Elasticsearch, Shopify Search & Discovery) for the top 30 zero-result or high-exit terms.
4. Deploy a non-intrusive bottom-right 1-question micro-poll on your top 3 highest-exit commercial pages (Pricing, Cart, or Key Solution Page) triggered after 30 seconds or 50% scroll.
5. Ask an actionable, low-friction question: 'Is anything holding you back from [starting/buying] today?' with 3 quick-tap options plus an optional 'Other' text box.
6. Tag and tally responses once you collect 100-150 answers, turn off the poll to avoid permanent UI clutter, and ship copy/UX fixes for the top 3 objections.

## Internal Search & Poll Signals to SXO Actions

| Diagnostic Signal | What Visitors Are Telling You | Immediate SXO Fix |
| --- | --- | --- |
| High searches for 'pricing' / 'shipping' | Cost info is hidden or unclear | Surface pricing & shipping upfront on hero/PDP |
| Zero-result synonym searches | Catalog terminology differs from buyer words | Add search synonyms & update page H2/copy |
| Poll: 'Not sure if it integrates with X' | Compatibility proof is missing | Add integration badge strip & setup docs link |
| Poll: 'Too expensive / need approval' | Champion needs ROI justification | Add ROI calculator & shareable executive PDF |

## Real-World Example: Pricing-Page Micro-Poll Objection Breakthrough

A B2B webinar platform ran a 1-question bottom-corner poll on its pricing page ('What almost stopped you from signing up today?') for 21 days, gathering 184 responses. 39% of respondents wrote they were unsure whether attendees had to download desktop software to join. Adding a bold callout directly above the pricing tiers—'100% Browser-Based: Your Attendees Join in 1 Click With Zero Downloads'—lifted pricing-to-trial conversion by 19.6% in the subsequent A/B test.

```text
// Track Internal Site Search + Zero-Result Count in GA4
function trackInternalSearch(query, resultCount) {
  gtag('event', 'view_search_results', {
    search_term: query.trim().toLowerCase(),
    search_result_count: resultCount,
    is_zero_result: resultCount === 0 ? 'yes' : 'no'
  });
}
```

## Common Mistakes to Avoid

- Leaving feedback polls running permanently across every page, creating visual clutter and hurting mobile UX.
- Asking vague 8-question surveys ('How satisfied are you with our brand?') that get <0.5% completion instead of one sharp behavioral question.
- Tracking site search terms without capturing `search_result_count`, leaving zero-result queries invisible.
- Collecting hundreds of poll responses and never coding them into a quantified backlog of page fixes.

## Action Checklist

- [ ] GA4 tracks internal `view_search_results` along with `search_result_count`.
- [ ] Top 30 zero-result and high-exit internal search queries are reviewed and mapped monthly.
- [ ] Micro-polls are limited to 1 focused question, triggered after engagement, and capped once >= 100 responses arrive.
- [ ] Poll responses are tagged by objection category and linked to specific copy or UX fixes.
- [ ] On-site search bar is prominent, keyboard-accessible, and supports autocomplete with synonyms.

## Key Metrics to Track

- Zero-Result Search Rate (%)
- Post-Site-Search Conversion Rate
- Poll Response Volume & Top Objection Share
- Conversion Lift After Addressing #1 Poll Objection
