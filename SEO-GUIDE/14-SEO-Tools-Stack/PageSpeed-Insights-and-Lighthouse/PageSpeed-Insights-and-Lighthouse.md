# PageSpeed Insights & Lighthouse

> **Pillar:** 14 · SEO Tools Stack  
> **Phase:** Measurement, Automation & Growth

## Overview

Google PageSpeed Insights (PSI) and Chrome Lighthouse are free performance diagnostic tools measuring both real-user Core Web Vitals (CrUX field data) and simulated lab audits. They pinpoint the exact oversized images, render-blocking scripts, and layout shifts slowing your site down.

## Core Concepts

- **Field Data (Top Panel):** Real 28-day Chrome user data (CrUX) for LCP, INP, CLS, and TTFB—this is what actually affects Google's page experience signals.
- **Lab Data (Lighthouse):** A simulated single test run on throttled mobile hardware—great for debugging specific fixes before deploying.
- **LCP Element Identifier:** PSI explicitly highlights the exact image or heading causing slow LCP so you know what to compress or preload.
- **Diagnostics & Filmstrip:** Shows render-blocking CSS/JS, unused bytes, and frame-by-frame visual loading to spot CLS shifts.

## Step-by-Step Playbook

1. Test your homepage plus 1 representative URL from each key template (blog, category, product) in PageSpeed Insights.
2. Check Mobile first—always prioritize real-user CrUX Field Data at the top over the synthetic 0–100 Lighthouse score.
3. Inspect the 'Largest Contentful Paint element' diagnostic to optimize and preload your exact hero element.
4. Inspect 'Avoid large layout shifts' to find elements lacking explicit width/height dimensions.
5. Use Chrome DevTools Lighthouse + Performance tab locally to verify fixes before pushing to production.

## Real-World Example: Diagnosing a Failing Template in 3 Minutes

PSI immediately flagged that an un-preloaded 1.4 MB hero banner and a chat widget script were causing a 4.6s LCP and 310ms INP. Preloading a 110 KB WebP hero and delaying the chat widget by 4 seconds brought both into green.

```text
PSI Priority Order:
1. Real-User CrUX (Mobile) -> 2. LCP Element -> 3. INP Long Tasks -> 4. CLS Shifting Elements
```

## Common Mistakes to Avoid

- Chasing a '100/100' Lighthouse score while breaking useful analytics or UX features.
- Testing only Desktop instead of Mobile.
- Testing only the homepage while ignoring slow product or article templates.

## Action Checklist

- [ ] All major page templates tested on Mobile in PSI.
- [ ] Real-user CrUX metrics prioritized over synthetic score.
- [ ] Exact LCP, INP, and CLS bottlenecks handed to devs with screenshots.
- [ ] 28-day post-deploy CrUX trend verified in GSC.

## Key Metrics to Track

- Mobile CrUX Pass Rate (%)
- LCP (<= 2.5s) / INP (<= 200ms) / CLS (<= 0.1)
- Server TTFB (<= 800ms)
