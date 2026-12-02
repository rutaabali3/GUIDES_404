# Page Speed, Core Web Vitals & Perceived Speed

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 02 · Landing Page UX & Information Architecture

## Overview

Page speed is simultaneously a Google Page Experience signal and one of the strongest drivers of conversion rate. Meeting 2026 Core Web Vitals thresholds—LCP <= 2.5s, INP <= 200ms, and CLS <= 0.1—at the 75th percentile of real mobile users directly reduces abandonment and lifts revenue per visit.

## How It Works & Why It Matters

Every 100ms delay in visual rendering or interaction feedback erodes user confidence and increases form and checkout drop-off. Since Interaction to Next Paint (INP) replaced FID as a Core Web Vital, heavy client-side JavaScript bundles, unthrottled analytics tags, and bloated hydration now penalize both responsiveness and conversion mechanics like filter clicks and cart updates. Beyond lab scores, SXO relies on real-user field data (CrUX and RUM) paired with perceived-speed engineering—such as skeleton loaders, optimistic UI state updates, Speculation Rules prerendering, and prioritized hero loading—so pages feel instantaneous even on mid-tier 4G devices.

## Core Concepts

- **Largest Contentful Paint (LCP <= 2.5s):** Measures when the largest above-the-fold image or text block becomes visible to the user. Optimizing TTFB, preloading the hero asset with `fetchpriority="high"`, and eliminating render-blocking CSS are the primary levers.
- **Interaction to Next Paint (INP <= 200ms):** Measures the latency of all taps, clicks, and key presses throughout a page's entire lifecycle. Breaking up long main-thread JavaScript tasks (> 50ms) and minimizing DOM size keep interactions crisp.
- **Cumulative Layout Shift (CLS <= 0.1):** Quantifies unexpected visual movement of page elements during loading or interaction. Reserving explicit dimensions for images, ads, and dynamic banners prevents users from mis-clicking shifting buttons.
- **Perceived Speed & Optimistic UI:** Design and engineering techniques—such as instant button feedback, skeleton placeholders, and Speculation Rules prefetching—that make transitions feel immediate even while background requests finish.

## Step-by-Step Playbook

1. Pull real-user 28-day field metrics (CrUX / Search Console Core Web Vitals report) segmented by template (PDP, Category, Blog, Pricing) rather than relying solely on Lighthouse lab tests.
2. Diagnose LCP into its four sub-parts (TTFB, resource load delay, resource load duration, element render delay) and fix the dominant bottleneck first.
3. Serve hero images in AVIF/WebP with explicit `width`, `height`, and `fetchpriority="high"`, and never apply `loading="lazy"` to above-the-fold images.
4. Audit third-party scripts (chat, heatmaps, tag managers, A/B scripts) in Chrome DevTools Performance panel and defer, self-host, or move heavy trackers server-side to bring INP <= 200ms.
5. Reserve fixed CSS `aspect-ratio` or `min-height` containers for dynamic review widgets, promo banners, and embeds to hold CLS <= 0.1.
6. Implement Speculation Rules API (`prefetch` or `prerender` with `eagerness: "moderate"`) on high-probability next-step links like Category -> PDP or Pricing -> Signup.

## 2026 Core Web Vitals Thresholds (p75 Field Data)

| Metric | Good Threshold | Primary Conversion Impact |
| --- | --- | --- |
| LCP (Loading) | <= 2.5 seconds | Directly governs initial bounce & quick-back rate |
| INP (Interactivity) | <= 200 milliseconds | Controls filter, cart, and form responsiveness |
| CLS (Visual Stability) | <= 0.10 | Prevents accidental mis-clicks on shifting CTAs |
| TTFB (Server Speed) | <= 800 milliseconds | Sets the hard floor for LCP & perceived snappiness |

## Real-World Example: E-Commerce INP & LCP Conversion Lift

An apparel e-commerce store had a mobile CrUX LCP of 3.9s and INP of 340ms on product pages due to a lazy-loaded hero image and synchronous review/analytics scripts blocking size-selector taps. Switching hero imagery to preloaded AVIF, deferring non-critical tags, and yielding long JS tasks dropped LCP to 1.8s and INP to 135ms—lifting mobile Add-to-Cart rate by 18.4% and organic checkout revenue by 12.6% over 60 days.

```text
<!-- Hero Priority + Speculation Rules for Instant Next-Page Transitions -->
<link rel="preload" as="image" href="/cdn/hero-product.avif" fetchpriority="high">
<script type="speculationrules">
{
  "prefetch": [{
    "where": { "href_matches": "/(products|pricing|checkout)/*" },
    "eagerness": "moderate"
  }]
}
</script>
```

## Common Mistakes to Avoid

- Adding `loading="lazy"` to the above-the-fold hero image, artificially delaying LCP by 500ms-1,500ms.
- Chasing a 100/100 desktop Lighthouse lab score while ignoring failing mobile CrUX INP and LCP field data.
- Allowing marketing teams to inject unvetted third-party pixels directly into GTM without a performance budget.
- Injecting dynamic announcement banners above the header after page load, spiking CLS and causing users to mis-tap navigation.

## Action Checklist

- [ ] Mobile field data (CrUX p75) passes LCP <= 2.5s, INP <= 200ms, and CLS <= 0.1 across key templates.
- [ ] Hero LCP image is never lazy-loaded and carries `fetchpriority="high"` plus explicit dimensions.
- [ ] All interactive controls (filters, size pickers, form validation) respond visibly within 200ms.
- [ ] Third-party tag budget is enforced via CI/CD or RUM alerting.
- [ ] Web-vitals JS telemetry is piped into GA4 to correlate speed buckets directly with conversion rate.

## Key Metrics to Track

- CrUX Mobile p75 LCP / INP / CLS
- Conversion Rate by LCP Bucket (<2.5s vs >4s)
- Time to First Byte (TTFB p75)
- Long Animation Frame (LoAF) Count
