# Updating Stale Facts to Prevent Hallucinations

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 03 · Content Engineering for LLMs

## Overview

Most brand hallucinations in live AI search are not invented out of thin air—they are retrieved verbatim from forgotten blog posts, outdated pricing pages, or old press releases still indexed on your own domain. A disciplined content freshness and deprecation workflow eliminates contradictory facts before RAG engines cite them.

## How It Works & Why It Matters

When a RAG engine retrieves three pages mentioning your brand—a current 2026 pricing page, a forgotten 2023 blog post announcing a retired free tier, and an old help-center article—the synthesis model must reconcile the conflict. If the older post has higher backlink authority or lacks an explicit deprecation notice, the LLM frequently blends old and new claims into a confident, damaging hallucination ('Acme offers a free forever tier and starts at $99/mo'). Preventing stale-fact hallucinations requires treating your own domain as a single source of truth: auditing legacy URLs for deprecated prices, retired features, and old company names, then updating, redirecting, or adding clear deprecation banners with accurate `dateModified` metadata. Pushing updated URLs immediately via IndexNow and XML sitemaps ensures live retrieval indexes replace stale cached snippets quickly.

## Core Concepts

- **Retrieval-Induced Hallucination:** An inaccurate AI answer caused not by model imagination, but by retrieving outdated or contradictory pages still live on the web. Fixing the underlying indexed pages is the fastest cure.
- **Single Source of Truth (SSOT) Hygiene:** Centralizing volatile facts (pricing, limits, supported regions, compliance status) on canonical pages and linking to them rather than hardcoding numbers across dozens of blog posts. It prevents fact drift over time.
- **Explicit Deprecation Signals:** Clear HTML notices ('Deprecated as of Jan 2026 — see current pricing') or 301 redirects on retired feature docs so RAG models immediately know a passage is historical rather than current.
- **Honest Freshness Signals:** Updating both the visible 'Last updated' date and JSON-LD `dateModified` only when substantive facts change. Fake date-bumping without real content updates erodes search trust.

## Step-by-Step Playbook

1. Run a sitewide crawl or `site:yourdomain.com` search for legacy pricing numbers, retired plan names, old brand names, and outdated years (2022–2024).
2. Create a 'Volatile Facts Inventory' spreadsheet tracking every URL that mentions pricing, API limits, headcount, certifications, or partner integrations.
3. Consolidate duplicate or outdated pricing/feature mentions by linking back to canonical `/pricing`, `/security`, and `/docs` pages instead of repeating numbers in old blog posts.
4. Add visible deprecation callouts (or 301 redirect / `noindex`) on obsolete product announcements that no longer reflect current offerings.
5. Update visible 'Last updated' timestamps and `dateModified` JSON-LD on refreshed pages, then push the changed URLs via IndexNow and Google Search Console sitemaps.
6. Schedule a quarterly freshness audit triggered automatically whenever pricing, packaging, or compliance status changes.

## Remediation Actions for Stale Indexed Pages

| Page Condition | Recommended Action | Effect on AI Citations |
| --- | --- | --- |
| Active guide with old stats/prices | Update facts + `dateModified` + IndexNow ping | Restores accurate live RAG citations |
| Retired product or legacy plan page | 301 redirect to current equivalent (or clear deprecation banner) | Stops LLMs from quoting retired tiers |
| Old blog post mentioning old price | Remove hardcoded price & link to `/pricing` | Eliminates cross-page fact contradictions |
| Historical press release | Keep live with clear date & 'Historical archive' context | Prevents mistaking 2022 news for 2026 status |

## Real-World Example: SaaS Pricing Refresh Eliminating Free-Tier Hallucinations

A project-management SaaS discontinued its unlimited free plan in early 2025, yet in 2026 ChatGPT Search and Google AI Overviews still told prospects the tool was 'free forever for unlimited users'. A crawl uncovered 19 old blog posts and 4 help docs still advertising the retired free tier. After removing hardcoded legacy pricing from all 23 URLs, adding a clear 2026 pricing change note on `/pricing`, and pushing updates through IndexNow, free-tier hallucinations dropped from 62% of pricing prompts to 4% within 18 days.

```text
# Quick regex scan across local HTML/Markdown export for stale pricing or legacy terms
grep -rnE '(\$19/mo|free forever|LegacyPlanName|2023 pricing)' ./site_export/ \
  | head -n 40
```

## Common Mistakes to Avoid

- Updating `/pricing` while leaving old prices hardcoded across 30 legacy blog posts and help articles.
- Changing `dateModified` programmatically every week without updating actual facts, which search engines ignore or penalize.
- Deleting old high-authority pages with 404 errors instead of 301 redirecting or cleanly updating them.
- Forgetting to update third-party profiles (G2, Crunchbase, Wikipedia, partner directories) after a pricing or name change.

## Action Checklist

- [ ] Sitewide audit completed for legacy prices, retired plans, and old brand names.
- [ ] Blog posts link to canonical `/pricing` and `/specs` instead of hardcoding volatile numbers.
- [ ] Deprecated docs carry explicit HTML deprecation banners or 301 redirects.
- [ ] Refreshed pages update visible dates, `dateModified` JSON-LD, and trigger IndexNow.
- [ ] Pricing/packaging launch SOP includes a mandatory GEO freshness update step.

## Key Metrics to Track

- Brand Fact Accuracy Score across Tracked Prompts (%)
- Stale-Page Contradiction Count (site audit)
- Days from Fact Update to Corrected AI Answer
- Reduction in Support/Sales Friction from Wrong AI Quotes
