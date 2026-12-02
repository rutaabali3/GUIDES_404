# Page Speed & Core Web Vitals

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Core Web Vitals (CWV) are Google's real-user performance metrics measuring loading speed (LCP), responsiveness (INP), and visual stability (CLS). Fast, stable pages keep visitors engaged, improve conversions, and serve as a tie-breaker in competitive search results.

## Core Concepts

- **LCP (Largest Contentful Paint):** Measures how fast the main hero image or headline appears. Target: <= 2.5 seconds.
- **INP (Interaction to Next Paint):** Measures responsiveness to user clicks, taps, and keystrokes. Target: <= 200 milliseconds.
- **CLS (Cumulative Layout Shift):** Measures unexpected visual jumping while a page loads. Target: <= 0.1.
- **Field Data (CrUX) vs. Lab Data:** Google ranks using 28-day real-user Chrome UX Report (CrUX) data, not a single Lighthouse lab score.

## Step-by-Step Playbook

1. Check real-user CWV status in Google Search Console > Experience > Core Web Vitals (Mobile first).
2. Fix LCP: compress and preload the hero image (fetchpriority='high'), never lazy-load it, and improve server TTFB via CDN.
3. Fix INP: reduce heavy third-party JavaScript (chat widgets, trackers), break up long JS tasks, and defer non-critical scripts.
4. Fix CLS: set explicit width/height on all images, videos, and ad slots, and use font-display: swap.
5. Re-verify improvements in PageSpeed Insights and monitor the 28-day CrUX trend.

## Real-World Example: Cutting LCP from 4.4s to 1.8s

A content site had failing mobile LCP due to a 1.9 MB unoptimized hero banner and 4 render-blocking fonts. Switching the hero to a 95 KB preloaded WebP image and subsetting to 2 local font weights moved 92% of URLs into the green 'Good' bucket.

```text
Core Web Vitals 'Good' Thresholds:
LCP <= 2.5s   |   INP <= 200ms   |   CLS <= 0.1
```

## Common Mistakes to Avoid

- Obsessing over a '100/100' Lighthouse lab score while ignoring real-user CrUX field data.
- Lazy-loading the above-the-fold hero image.
- Loading 15 marketing pixels and popups synchronously on initial page load.

## Action Checklist

- [ ] Mobile LCP <= 2.5s, INP <= 200ms, CLS <= 0.1 in CrUX data.
- [ ] Hero image compressed, WebP/AVIF, and preloaded.
- [ ] Explicit dimensions set on all media and embeds.
- [ ] Unused third-party scripts deferred or removed.

## Key Metrics to Track

- Good URLs % (GSC CWV Report)
- Real-User LCP / INP / CLS (75th Percentile)
- Mobile Bounce & Conversion Rate
