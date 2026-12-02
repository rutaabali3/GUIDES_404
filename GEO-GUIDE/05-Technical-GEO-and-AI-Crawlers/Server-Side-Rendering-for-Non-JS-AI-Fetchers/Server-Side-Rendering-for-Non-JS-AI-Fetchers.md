# Server-Side Rendering for Non-JS AI Fetchers

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 05 · Technical GEO & AI Crawlers

## Overview

Unlike Googlebot's Chromium-based Web Rendering Service, most AI search crawlers and live user fetchers do not execute client-side JavaScript reliably—or at all. Delivering complete content, tables, and JSON-LD in initial server-rendered HTML (SSR or SSG) is essential so AI fetchers see your actual page instead of an empty root div.

## How It Works & Why It Matters

While Googlebot renders JavaScript in a secondary rendering queue, fetchers such as `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, and many agentic HTTP clients prioritize fast, low-cost raw HTML retrieval. When a Single-Page Application (React CSR, Angular, Vue SPA) returns `<div id='root'></div>` plus a 2 MB JS bundle—or hydrates pricing tables, reviews, and tabbed specifications via asynchronous `fetch()` calls after page load—non-JS AI fetchers capture blank shells or partial navigation chrome. Migrating public marketing, product, pricing, and documentation routes to Server-Side Rendering (Next.js App Router SSR/ISR, Astro, Nuxt SSR, Remix) or Static Site Generation (SSG) guarantees that every heading, claim, table, and JSON-LD script ships inside the initial HTTP 200 HTML payload. For legacy SPAs that cannot immediately rewrite, dynamic pre-rendering at the edge (serving identical pre-rendered HTML without cloaking) provides an effective interim bridge.

## Core Concepts

- **Non-JS Fetcher Reality:** The operational fact that most AI search bots and live LLM browsing tools parse raw HTTP HTML responses without spinning up a headless browser. Content requiring client-side JS execution is routinely missed.
- **SSR / SSG / ISR Delivery:** Server-Side Rendering, Static Site Generation, and Incremental Static Regeneration patterns that compile full HTML on the server or at build time. They deliver fast TTFB and 100% content visibility to both humans and bots.
- **Hydration Gap:** The difference between the raw HTML returned on initial HTTP response and the final DOM after client-side JavaScript runs. Any text, table, or schema existing only in the post-hydration DOM is a GEO blind spot.
- **Progressive Enhancement for Tabs & Accordions:** Rendering tabbed specs, FAQs, and comparison matrices directly inside the initial HTML DOM and using CSS/JS only for visual toggling. Bots read all hidden-but-present semantic HTML effortlessly.

## Step-by-Step Playbook

1. Audit your top 25 commercial, pricing, product, and documentation URLs by comparing raw `curl` HTML word count and tables against the fully rendered Chromium DOM.
2. Flag every hydration gap where pricing tiers, customer reviews, spec tables, or JSON-LD scripts are injected only via client-side XHR/fetch.
3. Convert public marketing, product, and doc routes to SSR, SSG, or ISR so initial HTML contains 100% of primary body copy and structured markup.
4. Refactor interactive tabs and accordions so all panel content exists natively in initial HTML rather than lazy-fetching on click.
5. Ensure canonical tags, meta descriptions, and JSON-LD `<script type='application/ld+json'>` blocks are rendered server-side in `<head>` or initial HTML.
6. Add a CI/CD regression test that curls staging URLs with JS disabled and fails the build if critical text or JSON-LD is missing.

## Rendering Architectures & AI Fetcher Compatibility

| Rendering Strategy | Raw HTML Completeness | GEO Suitability |
| --- | --- | --- |
| SSG / ISR (Astro, Next.js) | 100% complete HTML at edge cache | Optimal (fastest TTFB + full visibility) |
| SSR (Next.js, Nuxt, Django, Rails) | 100% complete HTML per request | Excellent (ensure edge caching for speed) |
| Client-Side SPA (CSR React/Vue) | Empty `<div id='root'>` shell | Severe risk (invisible to non-JS AI bots) |
| Hybrid CSR with Lazy-Loaded Specs | Hero text visible; tables/reviews missing | Partial risk (misses commercial comparison data) |

## Real-World Example: Next.js SSR Migration Unlocking 400 Product Pages for AI Search

A B2B hardware-as-a-service catalog rendered its 400 product spec pages via client-side React API calls, leaving raw HTML with only 42 words of header/footer chrome. Perplexity and ChatGPT Search cited third-party distributors instead of the manufacturer for every single SKU. Moving the catalog to Next.js Incremental Static Regeneration (ISR) put full HTML spec tables, pricing, and `Product` JSON-LD into the initial payload; within 30 days, manufacturer-domain citations jumped from 3% to 44% across tracked SKU prompts.

```text
# CI/CD hydration-gap check: verify raw HTML contains minimum words & JSON-LD without JS
python3 - << 'EOF'
import urllib.request, re
from bs4 import BeautifulSoup
url = 'https://example.com/pricing'
raw = urllib.request.urlopen(url, timeout=10).read().decode('utf-8', 'ignore')
soup = BeautifulSoup(raw, 'html.parser')
words = len(soup.get_text(' ', strip=True).split())
has_table = bool(soup.find('table'))
has_ld = bool(soup.find('script', type='application/ld+json'))
assert words >= 250 and has_table and has_ld, f'Hydration gap: words={words}, table={has_table}, ld={has_ld}'
print(f'PASS: {words} raw words, table={has_table}, jsonld={has_ld}')
EOF
```

## Common Mistakes to Avoid

- Testing page visibility only in Google's Mobile-Friendly/Rich Results Test (which runs Chromium) and assuming AI fetchers see the same DOM.
- Rendering pricing or review widgets through third-party client-side iframes/scripts that bots ignore.
- Using 'cloaking' (serving different marketing copy to bots than to humans) instead of true SSR/pre-rendering parity.
- Streaming SSR shells where main content loads inside delayed React Suspense fallbacks not flushed in the initial response.

## Action Checklist

- [ ] Raw `curl` HTML on all priority pages contains 100% of core copy, specs, and pricing.
- [ ] Tables, FAQ accordions, and tabbed specs exist in initial HTML without click-triggered fetches.
- [ ] JSON-LD structured data is emitted server-side rather than injected via Google Tag Manager.
- [ ] HTML response TTFB stays under 600 ms for cached public pages.
- [ ] Automated CI test guards against accidental client-side rendering regressions.

## Key Metrics to Track

- Raw-to-Rendered Word Count Parity Ratio (target >= 95%)
- Percentage of Priority URLs Passing Non-JS Spec/Table Checks
- Server Response TTFB for Bot User-Agents (ms)
- Post-SSR Citation Share Lift on Product/Doc Pages (%)
