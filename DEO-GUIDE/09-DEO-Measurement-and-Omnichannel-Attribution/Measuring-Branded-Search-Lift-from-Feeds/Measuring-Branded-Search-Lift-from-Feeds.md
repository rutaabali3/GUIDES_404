# Measuring Branded Search Lift from Feeds

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 09 · DEO Measurement & Omnichannel Attribution

## Overview

When push feeds—Google Discover, YouTube, TikTok, LinkedIn, or creator seeding—work properly, buyers rarely click immediately; instead, they search your brand name on Google 1 to 14 days later. Measuring branded search lift isolates that delayed demand signal and proves how top-of-funnel feed exposure expands high-converting capture volume.

## How It Works & Why It Matters

Branded search impressions and clicks in Google Search Console (GSC) represent the purest behavioral proxy for mental availability and active buyer recall. To measure branded lift rigorously, teams separate exact brand + product-name queries (using GSC regex filters) from non-branded queries, track 28-day rolling trends to smooth weekly noise, and correlate inflection points directly against major feed milestones—such as a 500k-view TikTok/YouTube creator drop, a viral Discover wave, or a LinkedIn Thought Leader Ad flight. For larger budgets, pairing branded search tracking with geo-holdout tests (running push-feed or creator campaigns in selected regions while holding matched control regions flat) establishes true statistical incrementality rather than mere correlation.

## Core Concepts

- **Branded Query Regex Segmentation:** Filtering Google Search Console queries via regex (`brand|brnd|product_model`) to track pure brand-recall demand independently of generic SEO ranking fluctuations.
- **Lag-Window Correlation (1–14 Days):** Measuring the delayed rise in branded impressions and direct visits 1 to 14 days after a major feed impression spike, accounting for buyers who research later on another device.
- **Share of Search (SoS):** Your brand's monthly search volume divided by the sum of search volumes for your brand and top 4–5 category competitors. Long-term marketing research shows Share of Search is a reliable leading indicator of market share.
- **Geo-Holdout Incrementality:** Launching a regional push-feed or creator campaign in test metros while holding comparable control metros constant, then measuring the net percentage lift in branded search and revenue.

## Step-by-Step Playbook

1. Build a dedicated Branded Search view in Looker Studio or BigQuery using Google Search Console API data filtered by a clean regex capturing your brand name, common misspellings, and flagship product names.
2. Track both Branded Impressions (pure recall demand) and Branded Clicks + Branded Navigation Conversion Rate on a 7-day and 28-day rolling basis.
3. Annotate your Branded Search trend chart with every major DEO event: viral Discover articles, YouTube creator launches, TikTok breakout videos, PR hits, and LinkedIn ad flights.
4. Calculate monthly Share of Search against your top 4–5 direct competitors using Google Keyword Planner or Google Trends normalized indices.
5. Run a 4- to 6-week geo-holdout test before scaling major paid social/creator budgets to quantify the exact incremental branded search and revenue lift per $10k spent.
6. Audit your branded SERP quarterly (Sitelinks, Shopping cards, reviews, Reddit results) so 100% of the incremental branded demand you generate converts cleanly without leaking to competitors.

## Branded Search Lift Diagnostic Signals

| Metric | What It Measures | Healthy DEO Signal |
| --- | --- | --- |
| Branded Impressions (GSC) | Total brand recall & curiosity volume | Sustained upward baseline after feed spikes |
| Branded + 'Review/Vs' Queries | Active mid-funnel shortlist evaluation | Rising share signals buyers entering decision stage |
| Share of Search (SoS %) | Brand demand relative to category rivals | Growing SoS predicts future market-share gains |
| Branded Direct-Visit Ratio | Returning users typing URL directly | Compounds alongside branded search over 30–90d |

## Real-World Example: Home Fitness Brand Proves 3.8x Incremental Return on YouTube & TikTok Creator Push

A connected-rowing brand paused its $25,000/month YouTube creator program after last-click GA4 showed only a 0.9x ROAS—and immediately watched branded Google Search impressions fall 28% over the next 45 days. They relaunched the program across 6 test US states while holding 6 matched control states flat, tracking GSC branded queries and direct checkouts. Test states delivered a +34% statistically significant lift in branded search and a +22% lift in net new orders, proving a true 3.8x incremental ROI.

```text
# GSC API Branded Search Regex + 28-Day Lift Calculation
BRAND_REGEX = r"(?i)(acme\s?labs|acmelabs|acme\s?pro|acma\s?labs)"

# 1. Pull daily impressions & clicks where query matches BRAND_REGEX
# 2. Compute Baseline = avg daily branded impressions (28d prior to campaign)
# 3. Compute Lift (%) = ((Post_28d_Avg - Baseline) / Baseline) * 100
# 4. Separate commercial modifiers: "(?i)(review|price|vs|alternative|coupon|login)"
#    -> Exclude existing-customer "login/support" queries so lift reflects net-new demand!
```

## Common Mistakes to Avoid

- Including existing-customer navigational queries ('[Brand] login', '[Brand] support', '[Brand] careers') inside net-new branded demand metrics.
- Evaluating branded search lift over a single 48-hour window instead of 14- to 28-day rolling baselines.
- Confusing seasonal category spikes (e.g., Black Friday) with feed-driven lift without benchmarking against competitors via Share of Search.
- Generating strong branded search lift while competitors outbid you on your own brand name or dominate your '[Brand] review' results.

## Action Checklist

- [ ] GSC Branded Search regex excludes existing-customer login/support queries.
- [ ] 28-day rolling branded impressions and clicks are charted with campaign annotations.
- [ ] Monthly Share of Search benchmarks your brand against top 4–5 category rivals.
- [ ] High-intent branded evaluation queries ('review', 'pricing', 'vs') are tracked separately.
- [ ] Branded SERP audit confirms clean Shopping cards, sitelinks, and positive review proof.

## Key Metrics to Track

- Net-New Branded Search Impressions & Clicks (Excluding Login/Support)
- Share of Search (% vs. Top 5 Competitors)
- Incremental Branded Lift in Geo-Holdout Tests (%)
- Branded-Search Conversion Rate & Revenue ($)
