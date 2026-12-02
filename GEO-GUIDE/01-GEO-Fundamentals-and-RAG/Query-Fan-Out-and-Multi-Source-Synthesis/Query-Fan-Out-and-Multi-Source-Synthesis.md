# Query Fan-Out & Multi-Source Synthesis

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 01 · GEO Fundamentals & RAG

## Overview

Modern AI search engines rarely run a single search for a complex user prompt; they decompose it into multiple parallel sub-queries via query fan-out. Winning visibility requires covering the adjacent comparison, pricing, integration, and edge-case sub-questions that fan-out retrievers fetch simultaneously.

## How It Works & Why It Matters

When a buyer asks Google AI Mode, ChatGPT Search, or Perplexity a compound question like 'What is the best HIPAA-compliant CRM for a 50-person clinic with Epic integration under $100/seat?', the planner model expands that single prompt into 4 to 12 targeted sub-queries. Those sub-queries probe vendor lists, HIPAA BAA availability, Epic EHR integration docs, per-seat pricing pages, and independent user reviews on G2 or Reddit. The engine then merges passages from multiple distinct domains into a single synthesized recommendation, rewarding pages that cleanly answer specific facets of the decision tree. Pages optimized only for one broad head keyword frequently miss the long-tail facet queries where citation slots are actually decided. Mapping and publishing dedicated, structured answers for every recurring fan-out facet lets a brand earn multiple corroborating citations inside the same synthesized response.

## Core Concepts

- **Query Fan-Out:** The automated decomposition of one user prompt into several parallel synthetic search queries targeting distinct sub-intents. It allows generative engines to assemble multi-faceted answers that no single webpage covers alone.
- **Facet Coverage:** The degree to which your content addresses every sub-question a buyer's prompt implies, such as pricing, compliance, integrations, limits, and alternatives. Higher facet coverage increases the odds of winning at least one retrieval slot.
- **Multi-Source Corroboration:** The synthesis step where an LLM cross-checks facts across first-party pages and third-party sources before presenting them as consensus. Uncorroborated single-source claims are often hedged or omitted.
- **Synthetic Sub-Query Mapping:** The practice of predicting and testing the hidden search queries an AI engine generates behind a commercial prompt. It replaces traditional single-keyword targeting with sub-intent cluster planning.

## Step-by-Step Playbook

1. Select 15 revenue-critical commercial prompts and run them in Perplexity, ChatGPT Search (inspecting search queries shown in the UI), and Google AI Mode.
2. Extract every visible sub-query and cited URL to catalog the exact facets the engine investigates (pricing, security, integrations, pros/cons, alternatives).
3. Group recurring sub-queries into a facet matrix and audit whether your site has dedicated, crawlable sections answering each one.
4. Publish or expand modular pages—such as `/pricing`, `/security`, `/integrations/<partner>`, and `/compare/<competitor>`—with explicit factual tables.
5. Align off-site profiles (G2, Capterra, partner marketplaces, docs) so third-party sources corroborate the exact specs stated on your site.
6. Re-test the prompt set after 30 days to measure whether your domain captures additional facet citations per synthesized answer.

## Single-Query SEO vs. Query Fan-Out GEO

| Dimension | Traditional Single-Query SEO | Query Fan-Out GEO |
| --- | --- | --- |
| Query Unit | 1 exact or close-variant keyword | 1 prompt expanded into 4–12 synthetic sub-queries |
| Winning Asset | One comprehensive pillar page | Modular first-party pages + third-party corroboration |
| Citation Trigger | Top-3 organic rank for head term | Best passage for any individual sub-query facet |
| Gap Risk | Missing secondary keywords | Unanswered pricing, integration, or compliance facets |

## Real-World Example: HR Software Vendor Capturing Fan-Out Facet Slots

A mid-market payroll platform was invisible in ChatGPT Search for 'best global payroll software for remote engineering teams' despite ranking #6 organically. Inspecting Perplexity and ChatGPT Search sub-queries revealed the engines consistently fanned out into 'contractor vs EOR pricing', 'SOC 2 Type II payroll', and 'Deel vs Rippling vs [Brand] integrations'. The team launched transparent per-country EOR pricing tables and 12 dedicated integration spec pages; within 6 weeks, the brand appeared in 46% of multi-constraint payroll prompts, often cited specifically for its pricing and GitHub/Slack workflow integrations.

```text
# Prompt template to simulate query fan-out facets for content planning
TARGET_PROMPT = 'Best SOC 2 compliant observability platform for Kubernetes under $2k/mo'
SIMULATION_INSTRUCTIONS = '''
Decompose TARGET_PROMPT into 8 realistic web search sub-queries an AI search engine
would execute in parallel. Group them by facet: (1) Category shortlists, (2) Pricing/limits,
(3) Compliance/security, (4) Architecture/integrations, (5) Independent user reviews.
For each sub-query, state the exact evidence format (table, spec sheet, review) needed to win citation.
'''
```

## Common Mistakes to Avoid

- Cramming every product detail onto one massive homepage instead of creating clear, indexable facet pages.
- Gating pricing, integration lists, or security certifications behind 'Book a Demo' forms, causing fan-out sub-queries to cite competitors.
- Optimizing only for broad informational prompts while ignoring multi-constraint buyer prompts that drive pipeline.
- Ignoring third-party review and comparison facets when first-party claims need external corroboration.

## Action Checklist

- [ ] Top 15 commercial prompts have been decomposed into their underlying fan-out sub-queries.
- [ ] Dedicated crawlable URLs exist for pricing, integrations, security/compliance, and key comparisons.
- [ ] Each facet page contains concise, scannable specs that answer one sub-intent cleanly.
- [ ] Third-party partner directories and review sites echo the same capabilities and limits.
- [ ] Facet-level citation wins are tracked separately from broad brand-mention rates.

## Key Metrics to Track

- Facet Coverage Score (% of recurring sub-queries answered on-site)
- Multi-Citation Rate (answers citing >1 page or corroborating source)
- Commercial Prompt Inclusion Rate
- Sub-Query Citation Share by Intent Type (Pricing, Docs, Reviews)
