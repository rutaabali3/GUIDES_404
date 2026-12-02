# A/B & Split Testing Fundamentals for SEO Pages

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 09 · Experimentation & Continuous CRO

## Overview

Running statistically valid A/B and split-URL tests on organic landing pages requires disciplined sample-size calculation, clean business-cycle durations, and dual SEO + CRO guardrails. Rigorous experimentation separates genuine conversion breakthroughs from random traffic noise and prevents false winners from eroding revenue.

## How It Works & Why It Matters

Most failed CRO programs suffer from two statistical sins: underpowered tests (testing minor button tweaks on pages with 20 monthly conversions) and early peeking (stopping a test on Day 4 the moment p-value dips below 0.05). On SEO landing pages, traffic exhibits strong weekday-vs-weekend patterns and multi-session return lag, requiring a minimum runtime of 2 full business cycles (14-28 days) plus pre-computed Minimum Detectable Effect (MDE) sample sizes at 80% statistical power and 95% confidence. Teams running tests across high-ranking SEO templates also distinguish user-split CRO A/B tests (splitting visitors 50/50 on the same URL) from SEO split tests (splitting clusters of similar URLs—like 500 product pages vs. 500 control product pages—to measure organic click impact).

## Core Concepts

- **Minimum Detectable Effect (MDE):** The smallest relative conversion lift (e.g., +10% or +15%) an experiment can reliably detect given your baseline conversion rate and weekly traffic volume. Calculating MDE upfront prevents wasting weeks on unwinnable low-traffic tests.
- **Statistical Power (80%) & Alpha (0.05):** Standard rigor thresholds ensuring at most a 5% false-positive rate (alpha) and an 80% probability of detecting a true effect (power). Skipping power calculations causes teams to ship random noise.
- **Peeking Penalty (Optional Stopping):** The dramatic inflation of false positives (from 5% to 25%+) caused by repeatedly checking p-values daily and halting a test the first time it looks significant. Sequential testing engines or fixed-horizon horizons eliminate peeking bias.
- **User-Split CRO Test vs. URL-Cluster SEO Test:** User-split tests divide visitors on the same URL to measure conversion rate lift. URL-cluster split tests (using tools like SearchPilot or causal-impact models) divide homogeneous groups of URLs to measure organic ranking and traffic lift.

## Step-by-Step Playbook

1. Write a falsifiable one-sentence hypothesis before building any test: 'Because [diagnostic evidence], changing [specific element] for [organic segment] will increase [primary KPI] by >= [MDE]% without harming [SEO/speed guardrail].'
2. Calculate required sample size per variant using baseline CVR, target MDE (typically 10%-20% for meaningful wins), 95% confidence, and 80% power before launching.
3. Run every experiment for a minimum of 14 full days (2 complete weekday/weekend cycles) and never stop early purely because Day 3 looks significant.
4. Check Sample Ratio Mismatch (SRM) on Day 2 and at test conclusion; invalidate and debug any test with SRM p < 0.001.
5. Evaluate both the primary conversion metric (e.g., Qualified Trial Starts / RPOS) and secondary guardrails (LCP/INP, Quick-Back Rate, Refund/SQL Quality).
6. Log every outcome—Win, Loss, or Inconclusive—in a searchable Experiment Repository so institutional learning compounds over time.

## Sample Size & Runtime Guide (80% Power, 95% Confidence)

| Baseline CVR | Target Relative Lift (MDE) | Required Visitors per Variant |
| --- | --- | --- |
| 2.0% | +15% relative (2.0% -> 2.3%) | ~36,000 visitors / variant |
| 2.0% | +25% relative (2.0% -> 2.5%) | ~13,400 visitors / variant |
| 5.0% | +15% relative (5.0% -> 5.75%) | ~14,000 visitors / variant |
| 5.0% | +25% relative (5.0% -> 6.25%) | ~5,200 visitors / variant |

## Real-World Example: Right-Sizing an Underpowered Test via Template Pooling

A B2B software site tried testing a new hero layout on a single solution page getting only 1,800 monthly visits (needing 7 months to reach significance). By pooling the exact same hero hypothesis across all 14 identically structured solution pages (26,000 monthly organic visits combined) with a 15% MDE target, they reached 95% statistical confidence in 21 days and validated a +21.3% demo conversion lift across the entire template.

```text
# Python: Two-Proportion Sample Size Calculator (95% Conf, 80% Power)
import math
def sample_size_per_variant(p1: float, rel_mde: float) -> int:
    p2 = p1 * (1 + rel_mde)
    z_alpha, z_beta = 1.96, 0.84
    p_bar = (p1 + p2) / 2
    num = (z_alpha * math.sqrt(2 * p_bar * (1 - p_bar)) + z_beta * math.sqrt(p1*(1-p1) + p2*(1-p2))) ** 2
    return math.ceil(num / ((p2 - p1) ** 2))
# Example: sample_size_per_variant(0.03, 0.15) -> 23,803 visitors/variant
```

## Common Mistakes to Avoid

- Stopping an A/B test after 4 days with 45 conversions because the dashboard flashed '96% confidence.'
- Testing tiny micro-changes (such as button hue) on low-traffic pages where MDE would require 6+ months to detect.
- Celebrating a micro-CTA click lift without checking whether downstream macro revenue or SQL quality actually improved.
- Running multiple overlapping tests on the same hero/form simultaneously without interaction controls or traffic isolation.

## Action Checklist

- [ ] Formal evidence-backed hypothesis, primary KPI, and SEO/speed guardrails are documented before launch.
- [ ] Required sample size and MDE are calculated upfront for 80% power and 95% confidence.
- [ ] Test runs for at least 14 full days covering complete weekly seasonality cycles.
- [ ] SRM check passes (p >= 0.001) and zero cross-variant contamination exists.
- [ ] Results (win, loss, or flat) and Clarity learnings are archived in the central Experiment Log.

## Key Metrics to Track

- Statistical Power & MDE Compliance Rate
- Experiment Win Rate (Typical Benchmark: 20%-35%)
- SRM-Clean Experiment Percentage
- Verified Annualized Revenue Lift from Winners
