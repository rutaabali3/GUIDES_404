# Google Spam Policies

> **Pillar:** 16 · SEO Penalties & Recovery  
> **Phase:** Measurement, Automation & Growth

## Overview

Google's Spam Policies define the exact manipulative tactics that lead to algorithmic demotions (Spam Updates) or Manual Actions. Knowing these boundaries keeps your SEO strategy durable and safe from sudden overnight wipeouts.

## Core Concepts

- **Scaled Content Abuse:** Generating large volumes of low-value, unoriginal pages—whether by AI or humans—primarily to manipulate search rankings.
- **Expired Domain Abuse:** Buying expired domains solely to host unrelated low-quality content piggybacking on the old domain's reputation.
- **Site Reputation Abuse:** Hosting third-party commercial/affiliate content on an authoritative domain with little first-party editorial oversight ('parasite SEO').
- **Link Spam & Cloaking:** Buying/selling links to pass PageRank, excessive link exchanges, hidden text, doorway pages, or showing bots different content than users.

## Step-by-Step Playbook

1. Audit your site annually against Google's official Spam Policies checklist.
2. Use AI strictly as an assistant for research, outlining, and editing—never publish unreviewed mass-generated articles.
3. Mark all sponsored posts, paid placements, and affiliate links properly with rel='sponsored' (and user-generated links with rel='ugc').
4. Avoid doorway city-swap pages, link-exchange schemes, and expired-domain shortcuts.
5. Protect your site against hacked spam injections with updated CMS plugins, strong 2FA, and uptime/security alerts.

## Real-World Example: Correct Link Attributes for Commercial Links

Auditing an editorial site's affiliate and sponsored posts to apply rel='sponsored' properly prevented link-spam demotions during a Google Spam Update.

```text
Paid / Affiliate Link: <a href="..." rel="sponsored">Partner</a>
Forum / Comment Link:  <a href="..." rel="ugc nofollow">User Link</a>
Standard Editorial:    <a href="...">Trusted Source</a>
```

## Common Mistakes to Avoid

- Thinking 'AI content is banned' (it isn't—low-value SCALED content abuse is what gets penalized).
- Leaving paid guest posts or affiliate banners as clean dofollow links.
- Buying cheap backlink packages promising '500 DR-70 links for $50'.

## Action Checklist

- [ ] Zero scaled thin content, doorway pages, or hidden cloaking.
- [ ] All paid/affiliate links tagged with rel='sponsored'.
- [ ] Site security hardened against hacked spam injections.
- [ ] Editorial guidelines aligned with current Google Spam Policies.

## Key Metrics to Track

- Spam Update Resilience
- Security & Manual Action Status (Clean)
- Editorial Quality Pass Rate
