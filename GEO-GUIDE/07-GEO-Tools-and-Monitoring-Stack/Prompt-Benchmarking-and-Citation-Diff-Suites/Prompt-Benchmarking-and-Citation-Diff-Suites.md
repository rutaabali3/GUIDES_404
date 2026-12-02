# Prompt Benchmarking & Citation Diff Suites

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 07 · GEO Tools & Monitoring Stack

## Overview

A prompt benchmarking and citation diff suite runs a versioned set of real buyer prompts on a fixed schedule, archiving full AI responses and cited URLs to detect gains, drops, and factual regressions over time. Diffing snapshots turns vague impressions of AI visibility into rigorous, reproducible evaluation data.

## How It Works & Why It Matters

Because generative search engines constantly update their underlying models, rerankers, and web indexes, ad-hoc spot-checking cannot tell you whether a visibility drop came from your latest site deploy, a competitor's new benchmark study, or a platform algorithm shift. A structured benchmarking suite treats GEO like software QA: you maintain a locked JSON/CSV corpus of 50 to 150 buyer prompts (tagged by intent, persona, and expected canonical facts), execute scheduled runs across target engines, store raw answers + extracted citation URLs in a database, and compute automated diffs between week N and week N-1. When a citation drops or a factual claim flips (e.g., wrong price, missing certification, competitor overtaking slot #1), the diff suite surfaces the exact prompt, engine, lost URL, and replacement competitor URL so your team can diagnose and remediate systematically.

## Core Concepts

- **Versioned Prompt Corpus:** A locked, tagged library of representative customer prompts (informational, shortlist, comparison, pricing, due diligence) kept stable across months so trend lines remain apples-to-apples comparable.
- **Citation Diffing:** Comparing the exact list of cited domains and URLs for each prompt between two time periods to highlight newly won citations, lost citations, and emerging competitor sources.
- **Factual Assertion Checks:** Automated LLM-as-a-judge or regex assertions verifying that generated answers state your current price, key compliance specs, and accurate product category without hallucinations.
- **Variance Smoothing (Multi-Pass Runs):** Running each prompt 3 times per evaluation cycle and recording majority inclusion (e.g., cited in >= 2 of 3 runs) to separate true visibility shifts from random sampling noise.

## Step-by-Step Playbook

1. Build a versioned `prompts.json` corpus with 60–100 prompts pulled from real sales calls, support tickets, Search Console long-tail queries, and competitor comparison patterns.
2. Tag every prompt with `intent_type`, `product_line`, `target_url`, and `expected_facts` (e.g., current starting price, SOC 2 status).
3. Schedule weekly multi-pass runs across your priority platforms (either via a dedicated GEO tracker's API or a custom search-grounded evaluation harness).
4. Store structured run snapshots (`run_date`, `engine`, `prompt_id`, `brand_mentioned`, `cited_urls`, `sentiment`, `fact_pass`) in Postgres, BigQuery, or SQLite.
5. Run an automated weekly diff script flagging any prompt where your citation disappeared, a competitor gained a slot, or a factual assertion failed.
6. Review the weekly diff digest in your growth/SEO standup and link regressions directly to content, technical, or PR tickets.

## Ad-Hoc Prompt Checking vs. Versioned Citation Diff Suite

| Dimension | Ad-Hoc Manual Spot Checks | Versioned Citation Diff Suite |
| --- | --- | --- |
| Reproducibility | Low (prompts change every week) | High (locked corpus + timestamped archives) |
| Noise Handling | Fooled by single-run randomness | Smoothed via multi-pass sampling |
| Root-Cause Speed | Slow guesswork on why visibility fell | Exact diff shows lost URL & replacement rival |
| Fact Governance | Misses subtle pricing/spec drift | Automated pass/fail checks on canonical brand facts |

## Real-World Example: Weekly Diff Suite Catching a Documentation Migration Drop in 72 Hours

After migrating its help center to a new subdomain, a cloud storage vendor's automated 80-prompt citation diff suite flagged a 42% drop in Perplexity and ChatGPT Search documentation citations within 72 hours—long before monthly traffic reports would have noticed. Inspecting the diff revealed 302 temporary redirects instead of 301s and a missing canonical tag on the new subdomain. Fixing the redirects restored full citation share inside 10 days.

```text
# Python citation diff utility comparing two weekly benchmark JSON snapshots
def diff_citations(prev_runs, curr_runs, brand_domain):
    changes = []
    for pid, curr in curr_runs.items():
        prev_urls = set(prev_runs.get(pid, {}).get('cited_urls', []))
        curr_urls = set(curr.get('cited_urls', []))
        had_brand = any(brand_domain in u for u in prev_urls)
        has_brand = any(brand_domain in u for u in curr_urls)
        if had_brand != has_brand:
            changes.append({'prompt_id': pid, 'status': 'GAINED' if has_brand else 'LOST',
                            'added': list(curr_urls - prev_urls), 'removed': list(prev_urls - curr_urls)})
    return changes
```

## Common Mistakes to Avoid

- Editing prompt wording every month, which breaks historical trend comparisons.
- Evaluating only branded prompts ('What is Acme?') instead of non-branded commercial discovery prompts.
- Logging screenshots instead of structured JSON/CSV data, making automated diffing impossible.
- Ignoring which competitor URL replaced you when a citation drops.

## Action Checklist

- [ ] Versioned prompt corpus covers discovery, comparison, pricing, and brand accuracy intents.
- [ ] Snapshots store full text, cited URLs, engine, date, and factual assertion pass/fail.
- [ ] Automated weekly diffs highlight gained citations, lost citations, and new rival URLs.
- [ ] Multi-pass sampling or rolling 4-week averages prevent overreacting to noise.
- [ ] Diff alerts route cleanly into weekly SEO/content/engineering workflows.

## Key Metrics to Track

- Net Weekly Citation Gains vs. Losses
- Factual Assertion Pass Rate across Canonical Brand Facts (%)
- Mean Time to Detect (MTTD) Citation Regressions (days)
- Rolling 4-Week Share of Model Trend (%)
