# Training Data vs. Live Web Retrieval

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 01 · GEO Fundamentals & RAG

## Overview

AI visibility operates across two distinct memory layers: parametric knowledge baked into model weights during pre-training and live web retrieval fetched at query time. Understanding which layer governs a prompt determines whether you need long-term brand consensus or fast technical indexing.

## How It Works & Why It Matters

Parametric memory reflects the statistical patterns learned during pre-training and periodic fine-tuning from crawlers like GPTBot, ClaudeBot, Google-Extended, and Common Crawl snapshots. It governs ungrounded answers, default category associations ('name top CRM tools'), and baseline brand familiarity—and it updates slowly on multi-month training cycles. Live web retrieval (RAG), by contrast, is powered by search crawlers such as Googlebot, Bingbot, OAI-SearchBot, PerplexityBot, and Claude-SearchBot, plus on-demand user fetchers like ChatGPT-User and Claude-User. Live retrieval dominates whenever prompts involve current pricing, recent releases, local availability, product comparisons, or explicit web search—and it reflects page updates within hours or days. A resilient 2026 GEO strategy manages both layers intentionally: building enduring category co-citations for parametric recall while maintaining fast, crawlable, fresh pages for live RAG grounding.

## Core Concepts

- **Parametric Knowledge:** Facts and entity associations encoded directly in an LLM's neural weights during pre-training and post-training. It shapes which brands a model recalls automatically before any web search runs.
- **Non-Parametric Retrieval (Live RAG):** External web documents fetched dynamically at inference time and injected into the prompt context. It overrides stale training weights when fresh, authoritative evidence is retrieved.
- **Knowledge Cutoff Lag:** The multi-month delay between when a webpage is published and when its content influences a model's base weights. Brands relying solely on training data suffer from outdated pricing and deprecated feature descriptions.
- **Dual-Layer Crawler Strategy:** The technical policy of separately governing training crawlers (GPTBot, ClaudeBot, Google-Extended) and search/retrieval crawlers (OAI-SearchBot, Claude-SearchBot, Googlebot). This lets teams protect IP while preserving search citations.

## Step-by-Step Playbook

1. Test your brand across both non-search (parametric-only) prompts and web-grounded search prompts to diagnose where visibility gaps originate.
2. Document any outdated facts (old pricing, former product names, acquired competitors) surfaced in parametric-only answers.
3. Ensure live search crawlers (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot, Bingbot) have full crawl access so RAG overrides stale weights.
4. Publish clear, dated canonical pages (pricing, changelog, press releases, entity home) that live retrieval engines can easily prefer over older cached mentions.
5. Build enduring off-site category consensus (Wikipedia/Wikidata where notable, major trade publications, GitHub, G2) to strengthen future training cycles.
6. Establish an explicit legal and marketing policy on training bots vs. search bots rather than applying a blanket Disallow across all AI user agents.

## Parametric Training Memory vs. Live Web Retrieval

| Attribute | Parametric Training Data | Live Web Retrieval (RAG) |
| --- | --- | --- |
| Primary Crawlers | GPTBot, ClaudeBot, Google-Extended, CCBot | OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot, Bingbot |
| Update Velocity | Months (next model training/refresh cycle) | Minutes to days (index crawl + IndexNow) |
| Controls What | Default brand recall & category associations | Inline citations, live prices, specs, recent news |
| Opt-Out Impact | Reduces future training inclusion | Eliminates live AI search citations and referral traffic |

## Real-World Example: SaaS Rebrand Overriding Stale Parametric Weights via Live RAG

A fintech API company rebranded and shifted from consumer invoicing to enterprise treasury automation, but non-search LLM prompts kept describing its legacy product for months. Because its robots.txt had previously blocked OAI-SearchBot alongside GPTBot, ChatGPT Search could not fetch the new positioning pages either. After unblocking OAI-SearchBot and Claude-SearchBot, publishing a canonical 'Former Name -> New Name' entity page, and submitting updates via IndexNow, live grounded answers reflected the new product accurately in 92% of test prompts within 14 days.

```text
# robots.txt separating live AI search citations from model training
User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

# Optional: opt out of base model training while keeping search visibility
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /
```

## Common Mistakes to Avoid

- Blocking all AI user agents indiscriminately and accidentally wiping out live citations in ChatGPT Search and Claude Search.
- Expecting an on-site copy edit to immediately fix ungrounded parametric answers when search retrieval is turned off.
- Ignoring IndexNow and XML sitemap lastmod signals, leaving live RAG engines citing months-old cached pricing.
- Confusing Google-Extended with Googlebot—blocking Google-Extended does not opt a site out of Google Search or AI Overviews.

## Action Checklist

- [ ] Brand accuracy is benchmarked separately in search-off (parametric) and search-on (RAG) modes.
- [ ] robots.txt explicitly distinguishes AI search/user bots from AI training bots.
- [ ] Canonical brand and pricing pages include visible 'Last updated' dates and schema dateModified.
- [ ] IndexNow and Google Search Console sitemaps push rapid updates after major product changes.
- [ ] Off-site authoritative directories are updated quarterly to reinforce future training corpora.

## Key Metrics to Track

- Parametric Brand Recall Rate (search-off prompts)
- Live Grounded Citation Rate (search-on prompts)
- Factual Freshness Lag (days from page update to updated AI answer)
- Stale-Fact Hallucination Rate (% of prompts citing deprecated info)
