# AI Search Bots vs. AI Training Bots

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 05 · Technical GEO & AI Crawlers

## Overview

AI companies operate separate crawlers for live search/citation indexing, on-demand user fetching, and base model training. Distinguishing these user-agent classes lets you protect proprietary training rights while keeping full citation visibility across ChatGPT Search, Claude Search, Perplexity, and Google.

## How It Works & Why It Matters

One of the costliest technical GEO errors is treating all AI bots as a single bucket. In 2026, every major AI platform publishes distinct user-agent tokens with separate operational roles: OpenAI splits `OAI-SearchBot` (ChatGPT Search index) and `ChatGPT-User` (live user browsing) from `GPTBot` (model training); Anthropic splits `Claude-SearchBot` (Claude Search index) and `Claude-User` (live user browsing) from `ClaudeBot` (model training); Google separates `Googlebot` (Search, AI Overviews, AI Mode, Search grounding) from `Google-Extended` (Gemini/Vertex training opt-out); and Perplexity uses `PerplexityBot` and `Perplexity-User` for search and live answers. Blocking training bots (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`, `Bytespider`) prevents future pre-training ingestion while leaving your pages fully eligible for live AI search citations and referral clicks. Conversely, blocking search bots (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Bingbot`, `Googlebot`) removes your brand from real-time grounded answers altogether.

## Core Concepts

- **AI Search Index Crawlers:** Automated bots (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`) that continuously crawl and index webpages to power live citations and links. Allowing them is mandatory for real-time GEO visibility.
- **On-Demand User Fetchers:** Real-time agents (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) triggered when a human user asks an assistant to inspect a URL or verify current details. They are low-volume, high-intent fetches that should rarely be blocked.
- **AI Training Data Crawlers:** High-volume scrapers (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Meta-ExternalAgent`, `CCBot`) that harvest web corpora for model pre-training or fine-tuning. Organizations can allow or disallow these independently of search bots.
- **Google-Extended Scope Boundary:** A standalone robots.txt product token governing Gemini and Vertex AI training/grounding opt-outs, completely separate from `Googlebot`. Disallowing `Google-Extended` does NOT remove a site from Google Search or AI Overviews.

## Step-by-Step Playbook

1. Inventory all AI user agents currently hitting your origin and CDN logs over the past 30 days.
2. Classify every observed bot into three explicit policy tiers: Search Indexers, User-Triggered Fetchers, and Training Scrapers.
3. Align legal, security, and marketing stakeholders on a written crawler policy (e.g., Allow Search + User Fetchers; selectively Allow or Disallow Training Scrapers).
4. Implement explicit per-agent `robots.txt` directives rather than vague wildcard blocks.
5. Verify bot authenticity using published vendor IP ranges or reverse DNS lookups before granting WAF bypasses.
6. Review vendor crawler documentation quarterly, as platforms introduce new user agents or IP ranges.

## 2026 Major AI Bot Taxonomy & Recommended Default Policy

| Bot Token | Platform & Role | Default GEO Policy |
| --- | --- | --- |
| OAI-SearchBot / ChatGPT-User | OpenAI ChatGPT Search & live fetch | Allow (required for citations) |
| GPTBot | OpenAI base model training | Policy-dependent (Allow or Disallow) |
| Claude-SearchBot / Claude-User | Anthropic Claude Search & live fetch | Allow (required for citations) |
| ClaudeBot / Google-Extended | Anthropic & Google training opt-out tokens | Policy-dependent; does not block Search |

## Real-World Example: B2B Publisher Recovering 100% of Lost AI Search Referrals

A financial news and SaaS review publisher added a blanket block against all AI bots in early 2025 to protect its archives from unauthorized model training, unintentionally blocking `OAI-SearchBot`, `Claude-SearchBot`, and `PerplexityBot`. AI referral traffic dropped 88% in three weeks. After splitting its policy—disallowing `GPTBot`, `ClaudeBot`, `Google-Extended`, and `CCBot` while explicitly allowing `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, and `PerplexityBot`—live citation referrals rebounded 115% above baseline within 30 days without exposing archives to training crawlers.

```text
# Clean 2026 robots.txt: Allow AI Search & User Fetchers, opt out of Training
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: Claude-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /
```

## Common Mistakes to Avoid

- Assuming `Disallow: /` for `Google-Extended` opts your pages out of Google AI Overviews or AI Mode.
- Using substring WAF rules like `contains 'Claude'` or `contains 'OpenAI'` that silently block search bots along with training bots.
- Ignoring on-demand user fetchers (`ChatGPT-User`, `Claude-User`), which causes live user prompts about your URLs to fail.
- Failing to validate bot IPs, allowing spoofed scrapers to abuse allowlisted user-agent strings.

## Action Checklist

- [ ] All three bot classes (Search, User-Triggered, Training) are documented in site policy.
- [ ] `robots.txt` explicitly configures `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, and `Bingbot`.
- [ ] Training opt-outs (`GPTBot`, `ClaudeBot`, `Google-Extended`) are separated cleanly from search rules.
- [ ] WAF and CDN rules match `robots.txt` intent with zero accidental blocks.
- [ ] Server logs confirm verified AI search bots receive HTTP 200 responses.

## Key Metrics to Track

- AI Search Bot HTTP 200 Success Rate (%)
- Training Bot Compliance Rate (post-Disallow crawl drop)
- Verified vs. Spoofed Bot Request Ratio
- AI Search Referral Sessions by Platform
