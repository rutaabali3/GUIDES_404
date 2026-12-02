# ChatGPT Search Optimization

> **Pillar:** 10 · AI SEO & GEO  
> **Phase:** Specialized & Modern Search

## Overview

ChatGPT Search answers user prompts by running live web searches (heavily powered by Bing and OpenAI's OAI-SearchBot) and citing authoritative sources inline. Optimizing for ChatGPT means keeping your site accessible to OAI-SearchBot, ranking cleanly in Bing, and earning strong third-party consensus.

## Core Concepts

- **OAI-SearchBot vs. GPTBot:** OAI-SearchBot powers live ChatGPT Search citations; GPTBot crawls for model training. You can allow OAI-SearchBot even if you block GPTBot.
- **Bing Index Dependency:** Strong indexing and rankings in Bing Webmaster Tools directly improve live retrieval in ChatGPT Search.
- **Commercial Consensus:** For 'best [tool] for [use case]' prompts, ChatGPT heavily weighs independent listicles, G2/Capterra reviews, and Reddit.
- **UTM Referral Tracking:** ChatGPT automatically appends '?utm_source=chatgpt.com' to outbound links, making GA4 tracking straightforward.

## Step-by-Step Playbook

1. Verify robots.txt explicitly allows OAI-SearchBot (and check CDN/WAF rules so Cloudflare doesn't accidentally block it).
2. Verify your site in Bing Webmaster Tools, submit XML sitemaps, and enable IndexNow for fast updates.
3. Publish clear, factual pricing, feature tables, and comparison pages in plain server-rendered HTML.
4. Earn placements in authoritative 'best of' roundups and maintain strong, recent customer reviews.
5. Create a GA4 exploration segment filtering for 'chatgpt.com' referrals to measure traffic and conversions.

## Real-World Example: Allowing ChatGPT Search Without Training Crawls

A publisher had accidentally blocked all OpenAI bots in Cloudflare. Whitelisting OAI-SearchBot and fixing Bing sitemap errors grew ChatGPT referral traffic from 120 to 3,400 monthly visits in 60 days.

```text
# Allow ChatGPT Search citations while optionally blocking training
User-agent: OAI-SearchBot
Allow: /

User-agent: GPTBot
Disallow: /
```

## Common Mistakes to Avoid

- Blocking OAI-SearchBot in robots.txt or WAF while trying to get cited in ChatGPT.
- Ignoring Bing Webmaster Tools completely.
- Leaving pricing and specs hidden behind 'Contact Sales' with zero public context.

## Action Checklist

- [ ] OAI-SearchBot allowed in robots.txt and CDN/WAF.
- [ ] Bing Webmaster Tools verified with clean XML sitemap & IndexNow.
- [ ] Clear server-rendered pricing, specs, and comparisons live.
- [ ] GA4 tracking segment set up for chatgpt.com referrals.

## Key Metrics to Track

- ChatGPT Referral Sessions & Conversions (GA4)
- Prompt Citation Share
- Bing Indexed Pages
