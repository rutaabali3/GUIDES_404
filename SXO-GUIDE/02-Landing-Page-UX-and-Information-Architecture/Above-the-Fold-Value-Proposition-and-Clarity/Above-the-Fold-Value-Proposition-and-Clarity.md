# Above-the-Fold Value Proposition & Clarity

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 02 · Landing Page UX & Information Architecture

## Overview

The above-the-fold area is the highest-leverage real estate on any organic landing page, responsible for answering what you offer, who it is for, and what to do next within five seconds. High-clarity heroes pair a specific outcome-oriented headline with concrete visual proof and a single dominant call to action.

## How It Works & Why It Matters

Eye-tracking and scroll-depth telemetry consistently show that 100% of visitors view the initial viewport, while fewer than half reach the lower third of long landing pages. When the hero wastes vertical space on oversized stock imagery, vague metaphors, or bloated announcement bars, searchers cannot confirm relevance and exit. Effective above-the-fold architecture uses a four-part hierarchy: a query-aligned H1, a 1-2 line value subheadline naming the target user and concrete outcome, one high-contrast primary CTA (with an optional low-friction secondary link), and an authentic product visual or trust indicator. Clarity is validated using 5-second comprehension tests and Clarity scroll maps.

## Core Concepts

- **Five-Second Clarity Test:** A rapid usability test where first-time users view a landing page hero for five seconds and state what the product does and who it serves. If fewer than 80% answer accurately, the copy is too vague.
- **Hero Viewport Budget:** The strict vertical pixel budget (roughly 660-760px on mobile, 700-820px on laptop) within which navigation, H1, subheadline, CTA, and visual proof must fit cleanly. Exceeding this budget pushes conversion controls off-screen.
- **Specificity Over Cleverness:** Writing concrete, literal headlines that state the exact category, audience, and measurable outcome instead of abstract slogans. Literal clarity consistently outperforms witty brand copy in organic search.
- **Visual Product Context:** Showing the actual software interface, physical product in use, or interactive preview beside the headline rather than generic stock photography. Authentic visuals speed comprehension and establish credibility.

## Step-by-Step Playbook

1. Audit your top 20 organic landing pages at both 1366x768 desktop and 390x844 mobile viewports to inspect exact fold cutoff lines.
2. Compress header height to <= 72px on desktop and <= 56px on mobile, removing stacked promo bars that steal hero real estate.
3. Structure the H1 + subheadline using the formula: [Exact Category/Solution] + [Primary Outcome] + [Target Audience or Constraint].
4. Limit hero actions to one primary high-contrast CTA button and at most one secondary text/ghost CTA to avoid choice paralysis.
5. Place one compact trust strip (e.g., '4.8/5 across 1,240 verified reviews' or 4 recognizable customer logos) directly beneath the CTA.
6. Run a 15-participant 5-second test on any redesigned commercial hero before shipping site-wide.

## Hero Element Allocation by Viewport

| Hero Component | Mobile (390px) Standard | Desktop (1366px) Standard |
| --- | --- | --- |
| Navigation Bar | Single row, <= 56px height | Single row, <= 72px height |
| H1 Headline | 28-34px, max 2-3 lines | 40-52px, max 2 lines |
| Primary CTA | Full-width, >= 48px tall, above fold | Auto-width, >= 44px tall, high contrast |
| Visual / Proof | Compact product crop or trust line | Right-column UI/product visual + proof strip |

## Real-World Example: B2B Logistics Hero Clarity Redesign

A freight visibility SaaS page opened with 'Reimagining Global Supply Chains' above a full-bleed cargo ship photo, pushing the CTA below the laptop fold and converting organic visitors at 0.9%. Rewriting the H1 to 'Real-Time Container Tracking for Mid-Market Freight Teams', showing a live dashboard screenshot, and adding a 'Try Interactive Demo' CTA plus a 'SOC 2 Type II · 450+ Freight Brokers' line above the fold lifted organic demo requests to 2.3% (+155%) in 30 days.

```text
<header class="hero-grid">
  <div class="hero-copy">
    <h1>Real-Time Container Tracking for Freight Brokers</h1>
    <p>Predict port delays 72 hours earlier with automated carrier EDI and AIS alerts.</p>
    <div class="cta-row">
      <a href="/demo" class="btn-primary">Launch Interactive Demo</a>
      <a href="/pricing" class="btn-secondary">See Transparent Pricing</a>
    </div>
    <p class="proof-line">4.8/5 on G2 (320 reviews) · SOC 2 Type II Certified</p>
  </div>
  <img src="/img/dashboard-hero.avif" alt="Live container ETA tracking dashboard" width="640" height="420" fetchpriority="high">
</header>
```

## Common Mistakes to Avoid

- Using vague, category-less headlines like 'Unlock Tomorrow's Potential' that fail to confirm what the product actually is.
- Stacking cookie banners, announcement ribbons, and tall navbars that push the H1 and CTA below the mobile fold.
- Competing with three or more equally styled buttons in the hero, splitting user attention and lowering total clicks.
- Using generic stock photos of smiling office workers instead of showing the real product or outcome.

## Action Checklist

- [ ] H1 clearly names the product category or exact solution within 8-12 words.
- [ ] Primary CTA is visible without scrolling on both 390x844 mobile and 1366x768 desktop.
- [ ] Hero image uses `fetchpriority="high"` and explicit width/height attributes to protect LCP and CLS.
- [ ] At least one verifiable proof signal sits adjacent to the primary CTA.
- [ ] Five-second comprehension test confirms >= 80% of target users understand the offer.

## Key Metrics to Track

- Hero CTA Click-Through Rate
- 5-Second Comprehension Score
- Above-the-Fold Bounce Rate
- Hero LCP (Mobile Field p75)
