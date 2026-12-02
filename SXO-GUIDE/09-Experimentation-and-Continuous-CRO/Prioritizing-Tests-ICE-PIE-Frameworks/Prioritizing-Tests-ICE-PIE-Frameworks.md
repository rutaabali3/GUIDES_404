# Prioritizing Tests (ICE / PIE Frameworks)

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 09 · Experimentation & Continuous CRO

## Overview

Traffic and engineering capacity are finite, making test prioritization the biggest determinant of CRO program velocity and ROI. Structured scoring frameworks—ICE, PIE, and evidence-weighted PXL—eliminate HiPPO (Highest Paid Person's Opinion) bias so teams always ship the highest-impact SXO experiments first.

## How It Works & Why It Matters

Without a transparent prioritization model, SXO backlogs quickly fill with subjective redesign requests from executives or tiny low-impact cosmetic tweaks. Traditional ICE (Impact, Confidence, Ease) and PIE (Potential, Importance, Ease) frameworks provide a fast 1-10 scoring baseline, while modern 2026 teams elevate objectivity using an evidence-weighted model (inspired by Speero's PXL): awarding concrete points only when a hypothesis affects above-the-fold high-traffic templates, is backed by Microsoft Clarity replays, GA4 funnel leaks, or Voice-of-Customer poll data, and requires low engineering effort. Scoring every idea weekly keeps the experimentation queue focused on compounding revenue movers.

## Core Concepts

- **ICE Scoring Model:** Scoring every experiment 1-10 across Impact (expected lift x traffic), Confidence (strength of supporting data), and Ease (design/dev speed), then ranking by average or product score. Simple and fast for agile teams.
- **PIE Prioritization Framework:** Evaluating Potential (how much room for improvement exists on the page), Importance (organic traffic volume and commercial value), and Ease (technical and political simplicity). Ideal for choosing *which pages* to test first.
- **Evidence-Weighted Scoring (PXL):** Replacing subjective 1-10 'Confidence' guesses with binary verifiable evidence checks (+2 if above the fold, +2 if supported by Clarity replays, +2 if supported by GA4 funnel drop-off, +1 if validated by user poll).
- **Traffic-Weighted Revenue Upside:** Multiplying page organic sessions by baseline conversion gap and average order/deal value so a 10% lift on a 50,000-visit pricing page always outranks a 30% lift on a 400-visit blog post.

## Step-by-Step Playbook

1. Centralize all SXO ideas—from GA4 funnels, Clarity replays, micro-polls, sales objections, and stakeholder requests—into one shared backlog table.
2. Separate clear Engineering Bugs (broken mobile forms, JS errors, LCP > 3.5s) into a 'Just Fix It' fast lane; never waste A/B testing bandwidth on obvious defects.
3. Score every remaining test hypothesis using Evidence-Weighted ICE: Impact (weighted by monthly page sessions x RPOS), Confidence (anchored to binary data sources), and Ease (dev hours required).
4. Require at least two independent evidence sources (e.g., GA4 drop-off + Clarity replay tally) for any hypothesis to earn a Confidence score >= 8.
5. Review and re-rank the top 10 backlog items in a 30-minute biweekly SXO sprint planning meeting with SEO, UX, and Engineering.
6. Audit past predictions quarterly: compare pre-test Impact scores against actual measured lifts to calibrate team scoring accuracy.

## SXO Prioritization Frameworks Compared

| Framework | Scoring Dimensions | Best Team Maturity Stage |
| --- | --- | --- |
| ICE | Impact · Confidence · Ease (1-10) | Early-stage SXO teams needing fast cadence |
| PIE | Potential · Importance · Ease (1-10) | Selecting which landing templates to optimize |
| Evidence-Weighted PXL | Binary data-backed criteria + Traffic | Mature SXO programs eliminating HiPPO bias |

## Real-World Example: Evidence-Weighted Backlog Lifting Win Rate from 18% to 38%

A fintech lender previously let stakeholders vote on monthly A/B tests, producing an 18% win rate across 16 tests in a year. Adopting an Evidence-Weighted ICE rubric (requiring GA4 funnel leak + Clarity replay evidence + above-the-fold scope for top priority) redirected capacity away from homepage color tweaks toward mobile rate-calculator and 2-step form tests—lifting win rate to 38% and adding $680k in annual originations.

```text
# Evidence-Weighted SXO ICE Priority Formula
def sxo_priority_score(monthly_sessions, above_fold, has_ga4_leak, has_replay_proof, has_voc_poll, dev_days):
    impact = min(10, (monthly_sessions / 5000) * (1.5 if above_fold else 1.0))
    confidence = 2 + (3 if has_ga4_leak else 0) + (3 if has_replay_proof else 0) + (2 if has_voc_poll else 0)
    ease = max(1, 10 - dev_days * 1.5)
    return round((impact * 0.45) + (confidence * 0.35) + (ease * 0.20), 2)
```

## Common Mistakes to Avoid

- Letting subjective HiPPO ('Highest Paid Person's Opinion') ideas bypass backlog scoring and consume sprint capacity.
- Inflating Confidence to 9/10 on pure gut feelings with zero GA4, Clarity, or Voice-of-Customer backing.
- Running formal A/B tests on obvious broken UX bugs (like a broken mobile submit button) instead of fixing them immediately.
- Treating Impact equally on a 500-visit URL and a 50,000-visit commercial landing page.

## Action Checklist

- [ ] All SXO hypotheses live in one central scored backlog rather than scattered Slack threads.
- [ ] Obvious UX bugs and CWV failures route straight to a 'Just Fix It' queue.
- [ ] Confidence scores require documented quantitative (GA4) or qualitative (Clarity/VoC) evidence.
- [ ] Impact scores explicitly weight monthly organic sessions and commercial revenue value.
- [ ] Backlog is re-ranked biweekly with SEO, UX, and Engineering aligned on the top 3 active tests.

## Key Metrics to Track

- Experiment Win Rate (% Statistically Significant Wins)
- Percentage of Shipped Tests Backed by >= 2 Data Sources
- Test Velocity (Completed Valid Tests per Month)
- Revenue Lift per Engineering Sprint Hour
