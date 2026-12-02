# Automated Conversion-Drop Alerting

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 08 · SXO Personalization & Automation

## Overview

Silent conversion breakages—a broken form webhook, expired payment certificate, accidental `noindex`, or Safari layout regression—can drain tens of thousands in organic revenue before anyone notices in a monthly report. Automated anomaly alerting and synthetic checkout monitoring catch conversion drops within hours.

## How It Works & Why It Matters

Organic traffic often stays completely flat when a conversion mechanism breaks, making traditional SEO rank trackers blind to revenue outages. Automated SXO alerting pairs three monitoring signals: (1) GA4 Custom Insights and BigQuery Z-score / rolling-baseline anomaly queries watching daily Organic CVR, Key Event volume, and Mobile vs. Desktop parity; (2) Synthetic End-to-End Flow Checks (Playwright / Checkly / Pingdom) that actually submit a test lead form or reach the payment step every 15-30 minutes; and (3) Real-User JS Error & Speed Alerts (Sentry + RUM) flagging sudden spikes in form submission exceptions or INP regressions. Fast detection turns multi-week revenue leaks into 30-minute incident fixes.

## Core Concepts

- **Day-of-Week Seasonality Baseline:** Comparing today's organic conversion volume against the trailing 4-week same-weekday average (e.g., Tuesday vs. prior 4 Tuesdays) rather than yesterday. Prevents false weekend alarms on B2B sites.
- **Synthetic Conversion Probes:** Automated headless browser checks (such as Playwright scripts via Checkly) that navigate your core landing page, fill out a staging/tagged lead form, and verify a 200 OK confirmation every 15 minutes.
- **Device-Segmented Parity Alert:** Monitoring the ratio of Mobile Organic CVR to Desktop Organic CVR. A sudden divergence immediately catches mobile-only CSS overlaps, Safari autofill bugs, or sticky-bar collisions.
- **Zero-Conversion Deadman Switch:** An immediate high-severity alert whenever a core Key Event (`generate_lead`, `purchase`, `trial_start`) drops to zero for > 2 consecutive business hours.

## Step-by-Step Playbook

1. Configure GA4 Custom Insights for Organic Search: alert immediately if daily `generate_lead` or `purchase` events drop > 30% vs. same day prior week, or if Organic Mobile CVR drops > 25%.
2. Write a scheduled BigQuery SQL check comparing the last 24h conversion rate per top-10 landing template against its 28-day rolling weekday mean, routing anomalies to a dedicated `#sxo-alerts` Slack channel.
3. Deploy synthetic Playwright probes (Checkly, Datadog Synthetics, or GitHub Actions cron) testing your #1 lead form, #1 trial signup, and #1 add-to-cart-to-checkout path every 30 minutes.
4. Configure Sentry frontend alerting on conversion URLs (`/pricing`, `/signup`, `/checkout`) to page engineering on any new JavaScript exception affecting > 1% of sessions.
5. Pair every alert with a 3-step runbook (1. Verify live flow on mobile Safari/Chrome; 2. Check recent GTM & code deploys; 3. Roll back or hotfix) and an assigned owner.
6. Review false positives monthly and tune thresholds so `#sxo-alerts` remains high-signal and never ignored.

## SXO Anomaly Alerting Stack & Detection Speed

| Monitoring Layer | What It Catches | Detection Latency |
| --- | --- | --- |
| Synthetic Playwright Probe | Broken form submit, 500 error, dead CTA | 5 - 30 minutes |
| Sentry Frontend JS Alert | Safari/Chrome script crash on checkout/form | 5 - 15 minutes |
| BigQuery / GA4 Hourly Anomaly | CVR cliff, tracking drop, mobile parity break | 2 - 24 hours |
| RUM Speed Alert | LCP > 2.5s or INP > 200ms after tag deploy | 1 - 4 hours |

## Real-World Example: Synthetic Probe Saving a Weekend Promo Checkout

A direct-to-consumer electronics brand updated its shipping-rate API on a Thursday evening, inadvertently breaking ZIP-code validation for all non-US addresses (22% of organic buyers). Their Checkly Playwright synthetic checkout probe failed 18 minutes later and alerted Slack with a screenshot of the stuck spinner—allowing engineering to roll back in 25 minutes instead of discovering the loss in Monday's revenue report.

```text
-- BigQuery Scheduled Alert: Organic CVR Drop vs. 28-Day Same-Weekday Baseline
WITH daily AS (
  SELECT date, EXTRACT(DAYOFWEEK FROM date) AS dow,
         SAFE_DIVIDE(conversions, organic_sessions) AS cvr
  FROM analytics.organic_daily_kpi
  WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 29 DAY)
),
baseline AS (
  SELECT dow, AVG(cvr) AS avg_cvr, STDDEV(cvr) AS sd_cvr
  FROM daily WHERE date < DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY) GROUP BY dow
)
SELECT d.date, d.cvr, b.avg_cvr,
       SAFE_DIVIDE(d.cvr - b.avg_cvr, b.sd_cvr) AS z_score
FROM daily d JOIN baseline b USING (dow)
WHERE d.date = DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
  AND SAFE_DIVIDE(d.cvr - b.avg_cvr, b.sd_cvr) < -2.0;
```

## Common Mistakes to Avoid

- Setting naive day-over-day alerts without weekday seasonality, causing noisy weekend false alarms that teams mute.
- Relying solely on uptime pingers (HTTP 200 OK) that stay green even when the submit button or Stripe webhook is completely broken.
- Sending alerts to an unmonitored email inbox instead of an active Slack/PagerDuty channel with a clear owner.
- Forgetting to exclude synthetic probe test submissions from GA4 conversion counts via a dedicated test flag.

## Action Checklist

- [ ] GA4 Custom Insights and BigQuery weekday-baseline anomaly alerts monitor Organic CVR daily.
- [ ] Synthetic browser probes verify live lead-form and checkout submission paths every 15-30 minutes.
- [ ] Mobile vs. Desktop conversion parity is monitored separately to catch device-specific breaks.
- [ ] Frontend JS error monitoring (Sentry) alerts on exceptions across conversion URLs.
- [ ] Synthetic probe traffic is cleanly excluded from production GA4/CRM conversion metrics.

## Key Metrics to Track

- Mean Time to Detect (MTTD) Conversion Outages
- Mean Time to Recover (MTTR) Flow Breakages
- Synthetic Conversion Flow Uptime (%)
- Alert Signal-to-Noise Ratio (% Actionable)
