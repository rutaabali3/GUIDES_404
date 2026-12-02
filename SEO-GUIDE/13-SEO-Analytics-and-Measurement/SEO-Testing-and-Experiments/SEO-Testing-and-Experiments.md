# SEO Testing & Experiments

> **Pillar:** 13 · SEO Analytics & Measurement  
> **Phase:** Measurement, Automation & Growth

## Overview

SEO testing applies scientific experiments—comparing a test group of pages against a similar control group—to prove whether a change (like new title templates, schema, or internal link blocks) actually improves clicks and rankings before rolling it out sitewide.

## Core Concepts

- **Split Testing (Control vs. Variant):** Splitting similar template pages (e.g., 500 product pages) into two statistically matched groups and modifying only the variant group.
- **Time-Based (Before/After) Testing:** For smaller sites, measuring 28 days before vs. 28 days after while checking an unmodified control group for seasonality.
- **Hypothesis-First Design:** Writing 'If we [change X], then [metric Y] will improve because [reason Z]' before touching anything.
- **Clean Isolation:** Testing one meaningful change at a time so you know what actually caused the lift.

## Step-by-Step Playbook

1. Pick a high-leverage template with enough traffic (typically 20+ similar pages or >= 10,000 monthly clicks for clean signal).
2. Write a clear hypothesis (e.g., 'Adding price + free shipping to category titles will lift CTR by 10%').
3. Split pages into matched Control and Variant groups (using tools like SearchPilot, SEOTesting.com, or a Python/Sheets script).
4. Run the test for at least 3–6 weeks after Google recrawls all variant URLs.
5. Roll out winners sitewide, revert losers immediately, and log every result in a shared SEO Playbook.

## Real-World Example: Title Template Split Test on 400 Job Pages

A job board tested adding salary ranges to title tags on 200 variant pages against 200 control pages. After 4 weeks, variant pages earned +14.2% more organic clicks—justifying an instant sitewide rollout across 25,000 URLs.

```text
Test Log:
Hypothesis -> Control vs. Variant Split -> Wait for Recrawl (3-6 wks) -> Measure Delta -> Roll Out or Revert
```

## Common Mistakes to Avoid

- Running a split test on tiny-traffic pages where 5 random clicks look like a '+40% win'.
- Ending a test after 4 days before Google has even recrawled half the pages.
- Changing titles, copy, and internal links all at once.

## Action Checklist

- [ ] Written hypothesis with target metric defined.
- [ ] Matched control group tracks seasonality and algorithm shifts.
- [ ] Recrawl confirmed before measuring test window.
- [ ] Outcome documented in an internal SEO experiment log.

## Key Metrics to Track

- Clicks Delta (Variant vs. Control)
- CTR Lift (%)
- Win Rate of Tested Hypotheses
