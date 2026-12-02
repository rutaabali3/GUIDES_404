# Site Migrations & Redesigns

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

A site migration—changing domains, switching CMS platforms, redesigning templates, or restructuring URLs—is the highest-risk event in SEO. Careful pre-launch mapping, staging QA, and post-launch monitoring protect years of accumulated organic traffic.

## Core Concepts

- **1-to-1 Redirect Map:** A complete spreadsheet pairing every old URL (especially top traffic & backlink pages) to its exact new equivalent via 301 redirect.
- **Pre-Launch Benchmark:** Capturing baseline crawls, rankings, GSC clicks, and CWV before touching production.
- **Staging Lockdown:** Keeping the staging site strictly blocked via password authentication so Google never indexes it prematurely.
- **Post-Launch Stabilization:** Expecting 2–6 weeks of normal ranking fluctuation while monitoring logs and 404s daily.

## Step-by-Step Playbook

1. Crawl the live site and export all URLs with traffic (GSC/GA4) and backlinks (Ahrefs) to build a complete 1-to-1 301 redirect map.
2. Verify the staging site preserves titles, H1s, body copy, internal links, canonicals, and schema—and remove any staging noindex before launch.
3. Test the redirect map in staging using Screaming Frog in List Mode to confirm zero chains and zero 404s.
4. On launch day: deploy redirects, update XML sitemaps, verify robots.txt, and submit the Change of Address tool in GSC (for domain moves).
5. Monitor server logs, 404 errors, crawl stats, and top-page rankings daily for the first 30 days.

## Real-World Example: Zero-Drop Domain Rebrand

A SaaS company rebranded to a new .com domain. By mapping 100% of 1,400 legacy URLs with single-hop 301s, updating top backlinks, and keeping page templates identical during the move, organic traffic dipped only 6% in Week 1 and exceeded baseline by Week 5.

```text
Migration Phases: 1. Benchmark -> 2. 1-to-1 301 Map -> 3. Staging QA -> 4. Launch Switch -> 5. 30-Day Daily Monitoring
```

## Common Mistakes to Avoid

- Launching a redesign and changing domains at the exact same time (makes debugging impossible).
- Forgetting to remove 'noindex' or 'Disallow: /' when pushing staging to production.
- Redirecting all old blog/product pages to the new homepage.

## Action Checklist

- [ ] Full baseline crawl, rankings, and traffic exported.
- [ ] 100% of traffic/backlink URLs mapped 1-to-1 with 301 redirects.
- [ ] Staging noindex/robots blocks removed at launch.
- [ ] New XML sitemap submitted and daily 404 monitoring active.

## Key Metrics to Track

- Post-Launch Traffic Retention (%)
- 404 Spike Count
- Redirect Resolution Accuracy (100%)
