# Prompt Testing & Share of Model (SoM)

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 09 · AI Visibility Measurement & Tracking

## Overview

Share of Model (SoM) measures how frequently your brand is recommended, mentioned, or cited across a representative set of category prompts compared to your direct competitors. When designed with unbiased buyer prompts and multi-run averaging, SoM serves as the north-star visibility KPI for GEO.

## How It Works & Why It Matters

In traditional SEO, Share of Voice was estimated from keyword rankings and search volume; in generative search, there are no fixed 'positions 1 through 10' and no public prompt-volume databases. Share of Model (SoM) solves this by testing a fixed, intent-weighted benchmark panel of real buyer prompts (e.g., 80 prompts spanning discovery, constrained ICP selection, alternatives, and pricing) across major AI engines on a regular cadence. A rigorous SoM framework separates three nested layers: **Brand Mention SoM** (was your brand named at all?), **Recommendation / Primary-Pick SoM** (was your brand placed in the top 3 or recommended positively?), and **Domain Citation SoM** (was your website actually linked as a source?). Tracking your score alongside your top 4 competitors normalizes away platform UI changes and reveals true competitive momentum.

## Core Concepts

- **Share of Model (SoM):** The percentage of target category prompts in which your brand is mentioned or recommended relative to total brand mentions across your competitive set. It is the generative-search equivalent of Share of Voice.
- **Unbiased Prompt Design:** Writing benchmark prompts the way real buyers speak—including constraints, budgets, and use cases—without leading the model toward your brand name. Leading prompts inflate SoM artificially and hide real gaps.
- **Primary-Pick vs. Passing-Mention Weighting:** Distinguishing a top-3 explicit recommendation from a brief footnote mention in a 15-tool list. Weighted SoM reflects actual commercial influence far more accurately than binary mention counts.
- **Intent-Bucket Segmentation:** Breaking SoM down by funnel stage (Informational, Category Shortlist, Competitor Alternatives, Technical/Compliance, Brand Due Diligence) so teams see exactly which commercial moments need work.

## Step-by-Step Playbook

1. Interview sales engineers, customer success, and recent buyers to collect 60 to 100 authentic questions prospects actually ask before shortlisting vendors.
2. Organize prompts into 4 balanced buckets (Category Discovery, Constrained ICP, Competitor Alternatives, Brand/Pricing Due Diligence) and lock the corpus for 6 months.
3. Define a clear scoring rubric: 0 = absent, 1 = passing mention, 2 = top-3 recommended option, plus a separate binary flag for clickable first-party domain citation.
4. Run the full panel 3 times per month (or weekly via automation) across ChatGPT Search, Perplexity, Google AI Overviews/AI Mode, Gemini, and Claude.
5. Calculate both absolute Inclusion Rate (% of prompts mentioning you) and Competitive Share of Model (your mentions divided by sum of all tracked rivals' mentions).
6. Report rolling 30-day SoM trends by intent bucket to smooth stochastic run-to-run variance.

## Share of Model Metric Layers

| SoM Metric Layer | Definition | Strategic Signal |
| --- | --- | --- |
| Brand Mention Rate | % of prompts naming your brand anywhere | Baseline awareness & category eligibility |
| Top-3 Recommendation Rate | % of prompts ranking you among top 3 picks | Commercial shortlist competitiveness |
| First-Party Citation Rate | % of prompts linking directly to your domain | Content engineering & technical crawl strength |
| Competitive Share of Model | Your mentions / total mentions of top 5 rivals | Relative market-share momentum in AI |

## Real-World Example: Cybersecurity Vendor Using Weighted SoM to Prioritize Q2 Sprints

An identity-governance vendor built an 80-prompt panel across 4 AI engines and found its overall Brand Mention Rate was 44%, yet its Top-3 Recommendation Rate on constrained mid-market prompts was only 14% because rivals dominated pricing and Okta-integration facets. Focusing Q2 sprints strictly on transparent mid-market pricing tables, Okta integration docs, and 8 cited roundups lifted Top-3 Recommendation Rate from 14% to 39% in 90 days—even though raw informational mentions barely moved.

```text
# Compute Brand Inclusion Rate & Competitive Share of Model from benchmark runs
def compute_som(runs, brand, competitors):
    all_brands = [brand] + competitors
    counts = {b: 0 for b in all_brands}
    for r in runs:
        txt = r['response_text'].lower()
        for b in all_brands:
            if b.lower() in txt: counts[b] += 1
    total_mentions = sum(counts.values()) or 1
    return {
        'inclusion_rate_pct': round(100 * counts[brand] / len(runs), 1),
        'competitive_som_pct': round(100 * counts[brand] / total_mentions, 1),
        'competitor_counts': counts,
    }
```

## Common Mistakes to Avoid

- Testing only 5 to 10 cherry-picked prompts and extrapolating company-wide AI visibility from tiny samples.
- Including your own brand name inside category-discovery prompts, which forces artificial 100% visibility.
- Reporting single-run spikes or dips to executives without multi-pass averaging.
- Tracking only one AI engine (e.g., ChatGPT) while ignoring Google AI Mode, Perplexity, and Claude where your specific ICP researches.

## Action Checklist

- [ ] Locked corpus of 60–100 unbiased buyer prompts spans all key funnel stages.
- [ ] Scoring distinguishes mention, top-3 recommendation, and direct domain citation.
- [ ] Top 3–4 competitors are measured on the exact same prompt runs.
- [ ] Multi-pass averaging or 30-day rolling windows smooth probabilistic noise.
- [ ] SoM trends are segmented by engine and intent bucket in monthly reports.

## Key Metrics to Track

- Competitive Share of Model (% vs. Top 4 Rivals)
- Top-3 Commercial Recommendation Rate (%)
- First-Party Domain Citation Rate (%)
- SoM by Platform (ChatGPT, Perplexity, Google AI Mode, Claude)
