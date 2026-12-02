# Real-User Speed & UX Monitoring Stack

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 07 · SXO Tools & CRO Stack

## Overview

Synthetic lab tests run once on a developer laptop cannot capture real-world mobile network congestion, third-party tag regressions, or INP spikes during live shopping sessions. A Real-User Monitoring (RUM) stack pairs CrUX field trends with live `web-vitals` telemetry so speed regressions are caught before they erode rankings and revenue.

## How It Works & Why It Matters

Page speed decays silently over time as marketing teams add new pixels, CMS editors upload uncompressed hero images, and feature releases expand JavaScript bundles. A 2026 SXO speed stack operates on three complementary layers: (1) Google CrUX (28-day rolling Chrome field data via Search Console, PageSpeed Insights, and CrUX History API) showing exactly what Google evaluates for Page Experience; (2) Real-Time RUM (`web-vitals` npm library piped to GA4/BigQuery, or SpeedCurve / DebugBear / Datadog RUM) capturing instant p75 LCP, INP, CLS, and Long Animation Frames (LoAF) segmented by template and conversion outcome; and (3) CI/CD Synthetic Guardrails (Lighthouse CI / Calibre) blocking slow PRs before deployment.

## Core Concepts

- **CrUX vs. Real-Time RUM:** CrUX reflects a 28-day lagging average of real Chrome users and determines Google Page Experience status. Real-Time RUM detects a speed regression within minutes of a bad deployment rather than waiting weeks.
- **Speed-to-Conversion Correlation:** Joining `web-vitals` buckets (LCP <= 2.5s vs. 2.5-4.0s vs. > 4.0s) with GA4 conversion events in BigQuery to quantify exact revenue lost per second of latency—securing engineering priority.
- **Long Animation Frames (LoAF) Attribution:** Modern browser telemetry built into `web-vitals` v4+ that identifies the exact script URL, function, and UI element responsible for slow INP interactions (>200ms).
- **Template Performance Budgets:** Hard numeric ceilings per page type (e.g., Mobile LCP <= 2.2s, JS <= 180KB gzipped, INP <= 150ms) enforced in CI/CD and monitored via automated Slack alerts.

## Step-by-Step Playbook

1. Install Google's official `web-vitals` attribution build (`web-vitals/attribution`) and send LCP, INP, CLS, and TTFB events to GA4/BigQuery alongside `page_template` and `debug_target` (exact offending DOM selector or script).
2. Connect the CrUX History API (or DebugBear / SpeedCurve) to track weekly mobile p75 trends across your top 5 organic templates (Homepage, Category, PDP, Pricing, Blog).
3. Build a BigQuery / Looker Studio 'Speed vs. Conversion' chart plotting Organic CVR and Bounce Rate across 500ms LCP buckets to prove business ROI.
4. Set automated Slack/email alerts whenever real-user mobile p75 LCP exceeds 2.5s, INP exceeds 200ms, or CLS exceeds 0.10 for > 2 hours.
5. Enforce a third-party tag governance policy: every new marketing script requires an owner, expiration date, and measured INP/LCP impact check.
6. Run Lighthouse CI or WebPageTest automated checks on staging pull requests for core commercial templates.

## Three-Layer SXO Speed Monitoring Stack

| Monitoring Layer | Recommended Tools | Primary Role |
| --- | --- | --- |
| Search Field Baseline | Search Console CWV + CrUX History API | Verify Google's 28-day Page Experience status |
| Real-Time RUM | `web-vitals` -> GA4/BQ, DebugBear, SpeedCurve | Catch live regressions & prove CVR correlation |
| Pre-Release Guardrail | Lighthouse CI + WebPageTest | Block slow images, CSS & JS before deploy |

## Real-World Example: RUM Alert Catching a Third-Party INP Regression in 3 Hours

An e-commerce brand deployed a new loyalty widget via GTM on Friday afternoon that blocked the main thread on mobile filter taps, spiking real-user INP from 140ms to 410ms. Because `web-vitals` attribution was wired to BigQuery with a Slack alert, engineering spotted the exact offending script URL within 3 hours and rolled it back before weekend traffic—preventing an estimated $38,000 in lost mobile checkout revenue and preserving their green CrUX status.

```text
// Send Real-User Core Web Vitals + Attribution Target to GA4
import { onLCP, onINP, onCLS } from 'web-vitals/attribution';
function sendVital({ name, value, rating, attribution }) {
  gtag('event', `cwv_${name.toLowerCase()}`, {
    metric_value: Math.round(name === 'CLS' ? value * 1000 : value),
    metric_rating: rating,
    debug_target: attribution.element || attribution.interactionTarget || 'unknown'
  });
}
onLCP(sendVital); onINP(sendVital); onCLS(sendVital);
```

## Common Mistakes to Avoid

- Checking PageSpeed Insights once per quarter instead of running continuous real-user monitoring.
- Collecting RUM metrics without `debug_target` attribution, knowing INP spiked but having no idea which script or button caused it.
- Optimizing desktop lab scores while mobile 4G real-user p75 LCP and INP remain red.
- Allowing untagged third-party pixels to bypass CI performance budgets via unrestricted GTM publishing.

## Action Checklist

- [ ] Real-user `web-vitals` attribution telemetry (LCP, INP, CLS, TTFB) is active on production templates.
- [ ] CrUX 28-day mobile field data is monitored weekly per core organic template.
- [ ] Automated alerts fire within hours if mobile p75 LCP > 2.5s, INP > 200ms, or CLS > 0.10.
- [ ] Speed-to-conversion correlation report connects latency buckets directly to organic revenue.
- [ ] CI/CD performance budgets and GTM tag governance prevent unvetted regressions.

## Key Metrics to Track

- Mobile RUM p75 LCP / INP / CLS by Template
- Organic Conversion Rate by LCP Bucket
- Mean Time to Detect (MTTD) Speed Regressions
- Percentage of Organic Traffic Passing All 3 CWVs
