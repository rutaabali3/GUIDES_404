# Avoiding AI Slop & Scaled Content Demotions

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 10 · GEO Governance & Risks

## Overview

Mass-generating thin, generic AI blog posts to chase prompt coverage backfires across both Google Search and generative answer engines. Quality classifiers demote scaled content abuse, while RAG rerankers ignore zero-information-gain prose in favor of authoritative primary sources.

## How It Works & Why It Matters

One of the most damaging GEO traps is using LLMs to crank out hundreds of lightly differentiated 'Best X for [City/Industry]' or glossary pages in hopes of flooding RAG retrieval. Google's Scaled Content Abuse spam policy and core quality classifiers actively demote domains publishing unoriginal, mass-produced pages regardless of whether humans or AI wrote them—and because Google Search and Bing indexes feed AI Overviews, Gemini, Copilot, and ChatGPT Search, a sitewide quality demotion destroys both organic and AI citation visibility simultaneously. Even worse, generic LLM-written copy inherently has near-zero information gain (it merely echoes existing training-data averages), meaning cross-encoder rerankers pass over it every time. AI tools belong in *accelerating* research synthesis, schema generation, and editorial QA—while human expertise, proprietary data, hands-on testing, and original point of view supply the substance that earns citations.

## Core Concepts

- **Scaled Content Abuse:** Google's spam policy targeting the mass production of unoriginal, low-value pages primarily to manipulate search rankings rather than help users. Triggering sitewide demotions wipes out both SEO and AI Overview eligibility.
- **Model Collapse / Zero-Info-Gain Loop:** The phenomenon where AI-generated articles summarizing existing web consensus add zero novel facts, making them redundant to RAG synthesizers. LLMs strongly prefer primary sources over synthetic paraphrases.
- **Human-in-the-Loop Editorial Bar:** Requiring verified domain experts to contribute original data, real screenshots, concrete code/test results, and factual review before any page is published—even when AI assists with outlining or formatting.
- **Content Pruning & Consolidation:** Auditing and removing, noindexing, or consolidating hundreds of thin, zero-traffic, zero-citation pages so sitewide quality signals concentrate on high-authority, high-information-gain assets.

## Step-by-Step Playbook

1. Audit your domain for thin, templated, or AI-generated pages with near-zero organic impressions, zero backlinks, and zero unique data points.
2. Establish a strict publication gate: no new page ships unless it includes at least one primary-source asset (original benchmark, hands-on test, real customer example, transparent spec table, or expert methodology).
3. Prune, consolidate, or 301-redirect redundant programmatic doorway pages into fewer, deeply authoritative hub pages.
4. Restrict AI writing tools to approved workflow stages (transcript cleanup, table formatting, schema generation, citation-readiness QA) rather than one-click article drafting.
5. Require named expert bylines and documented fact-checking sign-off on all commercial, technical, and YMYL content.
6. Monitor sitewide Google Search Console indexation health, 'Crawled - currently not indexed' ratios, and core-update volatility as early warnings of quality drag.

## Scaled AI Slop vs. High-Information-Gain Publishing

| Dimension | Scaled AI Slop | High-Information-Gain GEO |
| --- | --- | --- |
| Content Origin | Prompted summaries of top-10 SERPs | Original data, hands-on testing, SME insights |
| Information Gain | Near zero (repeats model averages) | High (unique numbers, tables, edge-case rules) |
| Search Risk | High risk of sitewide spam/core demotion | Compounding authority across core updates |
| Citation Outcome | Ignored by RAG rerankers | Cited repeatedly as primary evidence |

## Real-World Example: Pruning 320 Thin AI Glossary Posts to Recover AI Overview Citations

A B2B HR software site published 320 auto-generated glossary articles in 2025, only to suffer a 41% drop in organic traffic and a near-total loss of Google AI Overview citations across its core product pages during a core quality update. After pruning 290 zero-value glossary URLs (410/301 to core hubs) and reinvesting editorial hours into 15 original, attorney-reviewed state labor-law compliance tables, core product organic traffic recovered 118% and AI Overview citation share doubled within two quarters.

```text
# Editorial pre-publish Information Gain gate (fail if < 2 primary-value items)
INFO_GAIN_CHECKS = [
    'Contains original proprietary data, benchmark, or reproducible test log',
    'Includes concrete product/pricing specs absent from generic summaries',
    'Reviewed & bylined by a named subject-matter expert with verifiable bio',
    'Includes original screenshots, diagrams, or copy-paste verified code',
]
# Policy: Require >= 2 checked items before any URL is approved for publication.
```

## Common Mistakes to Avoid

- Publishing 500 programmatic '[Tool] for [Micro-Niche]' pages that swap only one noun while repeating identical paragraphs.
- Believing that 'humanizing' AI-generated fluff with synonym spinners creates genuine information gain.
- Measuring content team productivity by raw monthly article count instead of citation share, rankings, and assisted pipeline.
- Leaving hundreds of dead, uncited legacy blog posts indexed when they drag down overall domain quality.

## Action Checklist

- [ ] Written editorial standard prohibits publishing zero-information-gain AI summaries.
- [ ] Every new commercial or research page passes a documented Information Gain checklist.
- [ ] Thin, zero-traffic templated pages are audited and pruned or consolidated semi-annually.
- [ ] GSC 'Crawled - currently not indexed' ratio is monitored for quality-signal warnings.
- [ ] Content KPIs reward citation share and pipeline impact over raw post volume.

## Key Metrics to Track

- GSC 'Crawled - Currently Not Indexed' Ratio (lower is healthier)
- Percentage of Published Pages Earning Citations or Organic Clicks within 90 Days
- Core Update Traffic & Citation Resilience (%)
- Average Information Gain Score per Published Asset
