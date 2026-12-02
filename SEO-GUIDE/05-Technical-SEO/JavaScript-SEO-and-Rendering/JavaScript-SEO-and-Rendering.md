# JavaScript SEO & Rendering

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

JavaScript SEO ensures search engines can reliably crawl, render, and index sites built with React, Next.js, Vue, or Angular. While Googlebot can execute JavaScript, client-side rendering introduces delays, resource limits, and risks—especially for AI crawlers that often don't execute JS at all.

## Core Concepts

- **SSR & SSG:** Server-Side Rendering and Static Site Generation deliver complete HTML immediately—ideal for both Google and AI bots.
- **CSR (Client-Side Rendering):** Sending an empty <div id='root'> shell that relies on browser JS to fetch content—risky for SEO and slow for LCP.
- **Crawlable Links:** Search bots follow <a href='/url'> tags, NOT <div onClick='navigate()'> JavaScript handlers.
- **Hydration & Dynamic Metadata:** Ensuring unique <title>, meta descriptions, canonicals, and status codes render cleanly in initial HTML.

## Step-by-Step Playbook

1. Use SSR, SSG, or Hybrid Rendering (e.g., Next.js, Nuxt, Astro) for all public, indexable pages.
2. Compare 'View Page Source' (raw HTML) vs. 'Inspect Element' (rendered DOM) to verify key text and links exist in raw HTML.
3. Replace all JS-only click handlers (<span onClick=...>) with standard <a href='...'> anchor tags.
4. Ensure missing routes return a real HTTP 404 status code rather than a 200-OK 'Not Found' React component (soft 404).
5. Test rendered output in GSC URL Inspection and Rich Results Test.

## Real-World Example: Fixing Invisible Client-Side Links

A React marketplace built product cards using onClick handlers without <a href> tags. Googlebot couldn't discover 90% of product pages. Switching cards to real <a> tags and enabling Next.js SSR tripled indexed pages and organic traffic in 60 days.

```text
Bad:  <div onClick={() => router.push('/shoes')}>Shoes</div>
Good: <a href="/shoes">Shoes</a>
```

## Common Mistakes to Avoid

- Relying purely on client-side rendering for SEO landing pages (especially bad for AI crawlers like GPTBot/ClaudeBot).
- Using hash URLs (#/products) instead of clean History API paths (/products).
- Returning HTTP 200 OK on client-rendered error pages.

## Action Checklist

- [ ] Critical text, headings, metadata, and links appear in initial server HTML.
- [ ] All internal links use standard <a href> tags.
- [ ] Missing pages return real HTTP 404 status codes.
- [ ] GSC URL Inspection rendered screenshot matches user view.

## Key Metrics to Track

- Raw vs. Rendered HTML Parity
- JS Rendering Errors (GSC)
- Indexed Pages on JS Templates
