# AI Crawlers & llms.txt

> **Pillar:** 10 · AI SEO & GEO  
> **Phase:** Specialized & Modern Search

## Overview

Managing AI crawlers lets you choose which bots can fetch your site for live search citations versus model training, while llms.txt is an emerging Markdown index file (/llms.txt) that helps AI tools read your most important documentation cleanly. Knowing the difference prevents accidental traffic blocks.

## Core Concepts

- **Search Bots vs. Training Bots:** Search bots (OAI-SearchBot, Claude-SearchBot, PerplexityBot) bring live citations and traffic; training bots (GPTBot, ClaudeBot, Google-Extended) ingest data for training.
- **CDN / WAF Bot Blocking:** Cloudflare and security firewalls often silently block AI search bots with 403 errors even when robots.txt says Allow.
- **llms.txt Standard:** A lightweight Markdown file at /llms.txt listing curated links and short descriptions of your core docs, guides, and pricing—popular among dev/SaaS sites.
- **HTML Simplicity:** AI crawlers rarely execute heavy JavaScript—clean semantic HTML guarantees they read your actual content.

## Step-by-Step Playbook

1. Decide your policy clearly: most businesses allow AI Search bots (for citations/traffic) and decide separately on Training bots.
2. Add explicit User-agent rules in robots.txt and inspect server/CDN logs to verify AI Search bots receive 200 OK (not 403).
3. For SaaS, API, or documentation sites, publish a clean /llms.txt file linking to your core docs, pricing, and product overview.
4. Keep core pages fast and server-rendered so lightweight AI fetchers never hit empty JS shells.
5. Review bot hit trends quarterly in your CDN or server logs.

## Real-World Example: Clean /llms.txt File Structure

A developer platform published a concise /llms.txt linking to its 15 core API guides and verified OAI-SearchBot and PerplexityBot received 200 OK—making its docs far easier for AI coding and search tools to parse.

```text
# Acme Cloud
> Managed PostgreSQL hosting for production apps.

## Core Documentation
- [Quickstart Guide](https://acme.dev/docs/quickstart): Deploy in 2 minutes
- [Pricing](https://acme.dev/pricing): Transparent compute & storage tiers
```

## Common Mistakes to Avoid

- Turning on 'Block All AI Bots' in Cloudflare and accidentally killing ChatGPT and Perplexity referral traffic.
- Assuming /llms.txt alone replaces real SEO or forces Google AI Overviews to cite you (it's a helpful supplement, not a magic switch).
- Dumping 5,000 raw URLs into /llms.txt instead of curating the top 20–50 essential pages.

## Action Checklist

- [ ] Clear policy set separating AI Search bots from AI Training bots.
- [ ] robots.txt and WAF verified to return 200 OK for allowed search bots.
- [ ] Optional curated /llms.txt published for docs/SaaS sites.
- [ ] Server logs checked for accidental 403 bot blocks.

## Key Metrics to Track

- AI Search Bot 200-OK Rate
- AI Bot Crawl Volume
- Combined AI Search Referral Traffic
