# Claude Visibility

> **Pillar:** 10 · AI SEO & GEO  
> **Phase:** Specialized & Modern Search

## Overview

Claude visibility ensures Anthropic's Claude assistant accurately knows your brand and cites your pages when web search is enabled. Claude favors well-reasoned, primary-source documentation, clean technical clarity, and un-bloated HTML pages that ClaudeBot/Claude-SearchBot can parse cleanly.

## Core Concepts

- **Anthropic Crawler Controls:** Claude-SearchBot powers live search citations, Claude-User handles user-triggered fetches, and ClaudeBot crawls for training.
- **High-Signal Documentation:** Claude strongly prefers clear, non-promotional technical docs, transparent pricing, and well-structured Markdown/HTML.
- **Primary-Source Authority:** Original benchmarks, honest comparisons, and clear methodology earn higher citation trust than SEO fluff.
- **Zero-JS Readability:** Like most LLM fetchers, Claude's web fetchers read raw server-rendered HTML cleanly—client-side JS walls hide your content.

## Step-by-Step Playbook

1. Allow Claude-SearchBot and Claude-User in robots.txt (and WAF rules) so live searches can cite your pages.
2. Serve all core documentation, guides, pricing, and comparison pages as clean server-rendered HTML.
3. Write with crisp, objective clarity—avoid hype, keyword stuffing, and buried answers.
4. Consider offering a clean /llms.txt index for technical docs and API references.
5. Track referrals from claude.ai in GA4 and periodically test category prompts in Claude.

## Real-World Example: Winning Developer Citations in Claude

An API startup replaced its heavy client-rendered docs with static HTML pages and a clean /llms.txt index. Within a month, Claude began accurately citing its SDK examples and driving high-converting developer signups.

```text
# Allow live Claude search & user fetches
User-agent: Claude-SearchBot
Allow: /
User-agent: Claude-User
Allow: /
```

## Common Mistakes to Avoid

- Blocking all Anthropic user-agents blindly in Cloudflare.
- Rendering technical documentation strictly via client-side JavaScript.
- Writing overly salesy copy with no concrete specs or facts.

## Action Checklist

- [ ] Claude-SearchBot and Claude-User permitted in robots.txt and CDN.
- [ ] Core docs and product pages render in plain server HTML.
- [ ] Content is objective, factual, and cleanly structured.
- [ ] claude.ai referral traffic monitored in GA4.

## Key Metrics to Track

- Claude Referral Sessions (GA4)
- Category Prompt Mention Rate
- Technical Doc Citation Share
