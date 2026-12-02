# AI Crawler 403 & WAF Block Alerting

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 08 · GEO Automation & Workflows

## Overview

A single security team WAF update, CDN managed-rule rollout, or accidental robots.txt deploy can silently block AI search crawlers overnight and erase weeks of GEO gains. Automated 403/429 alerting catches crawler blocks in minutes instead of discovering them a month later in traffic drops.

## How It Works & Why It Matters

Security and DevOps teams routinely tighten bot protection during DDoS mitigation, credential-stuffing spikes, or CDN upgrades—rarely realizing a rule change also tripped `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, or `Bingbot`. Because AI search indexes re-crawl high-priority pages continuously, even 48 hours of HTTP 403, 429, or 5xx errors on `/pricing` or `/docs` can drop URLs from live citation pools. Setting up dual-layer alerting—combining real-time edge-log monitors (Cloudflare Logpush / Datadog / AWS CloudWatch) with hourly synthetic `robots.txt` and `curl` probes—gives both SRE and GEO teams immediate visibility the moment a verified search crawler hits a block or challenge.

## Core Concepts

- **Edge Status-Code Anomaly Alerting:** Automated monitors watching CDN logs for spikes in HTTP 403, 429, or 5xx responses returned specifically to verified search bots (`Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`).
- **Robots.txt Change-Detection Diff:** A lightweight synthetic check that fetches `https://yourdomain.com/robots.txt` hourly, compares its SHA-256 hash against the approved baseline, and alerts immediately if any critical `Allow` or `Disallow` rule changes.
- **Soft-Block Challenge Detection:** Checking response body signatures (e.g., 'Just a moment...', 'Enable JavaScript', 'Access Denied') in addition to HTTP status codes, because some WAF interstitials return HTTP 200 or 403 with HTML challenge pages.
- **Cross-Team SRE + GEO Escalation:** Routing verified bot-block alerts to a shared `#web-edge-alerts` channel with clear runbook steps so security engineers know which bots are revenue-critical search crawlers vs. disposable scrapers.

## Step-by-Step Playbook

1. Define the exact list of revenue-critical search crawlers to monitor (`Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`).
2. Create a real-time log alert in Datadog, Cloudflare Notifications, Grafana, or CloudWatch triggering whenever HTTP 403 or 429 exceeds 2% of requests (minimum 20 hits) in a 15-minute window for any monitored search bot.
3. Deploy an hourly synthetic monitor checking `robots.txt` for unexpected diffs and testing priority URLs (`/`, `/pricing`, `/docs`) for HTTP 200 and absence of CAPTCHA interstitial strings.
4. Document a 1-page WAF Triage Runbook linking each monitored bot to its official vendor IP verification feed so on-call engineers can safely create targeted Skip rules.
5. Add a pre-merge CI check on your repository's `robots.txt` and Terraform/Cloudflare WAF config requiring GEO sign-off for changes affecting search bots.
6. Test the alerting pipeline quarterly by simulating a staging 403 rule to confirm notifications fire properly.

## Crawler Alerting Layers & Detection Speed

| Monitoring Layer | What It Catches | Detection Latency |
| --- | --- | --- |
| CDN Edge Log Alert (403/429/5xx) | Live WAF blocks, rate limits, origin crashes on real bot traffic | 1–15 minutes |
| Synthetic `robots.txt` Hash Diff | Accidental `Disallow: /` deploys or staging robots leaks | 15–60 minutes |
| Synthetic HTML Body Check | Soft-block CAPTCHA pages & accidental CSR blank shells | 15–60 minutes |
| Terraform / Git CI Policy Gate | Dangerous WAF or robots changes before they hit production | Pre-deploy (0 downtime) |

## Real-World Example: 15-Minute WAF Alert Saving a Peak-Season Product Launch

During a Q4 e-commerce sale, an automated CDN managed-rule update began issuing HTTP 403 Managed Challenges to `OAI-SearchBot` and `PerplexityBot` across all `/collections/` routes. Because the team had a Datadog edge-log alert wired to Slack, the on-call engineer received a warning within 11 minutes, verified OpenAI's official IP ranges, and scoped a WAF Skip rule in under 25 minutes—preventing any loss of holiday AI shopping citations.

```text
# Hourly synthetic check for robots.txt drift & HTTP 200 / soft-block detection
import hashlib, urllib.request
EXPECTED_ROBOTS_SHA = 'a1b2c3d4e5f6...'  # Approved production robots.txt hash
robots = urllib.request.urlopen('https://example.com/robots.txt', timeout=10).read()
assert hashlib.sha256(robots).hexdigest() == EXPECTED_ROBOTS_SHA, 'ALERT: robots.txt changed!'
req = urllib.request.Request('https://example.com/pricing', headers={'User-Agent': 'OAI-SearchBot/1.0'})
resp = urllib.request.urlopen(req, timeout=10)
body = resp.read().decode('utf-8', 'ignore')
assert resp.status == 200 and 'Just a moment' not in body and 'Access Denied' not in body
```

## Common Mistakes to Avoid

- Monitoring only `Googlebot` and forgetting `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, and `PerplexityBot`.
- Alerting on raw 1-hit spikes instead of percentage + minimum-volume thresholds, causing alert fatigue.
- Checking only HTTP status codes and missing HTTP 200 soft-block CAPTCHA or empty SPA shells.
- Failing to align with Infosec ahead of time so engineers know verified AI search bots are approved business traffic.

## Action Checklist

- [ ] Edge-log alerts cover HTTP 403, 429, and 5xx for all verified AI search crawlers.
- [ ] Synthetic `robots.txt` diff alert runs at least hourly.
- [ ] Soft-block challenge string checks run on priority URLs.
- [ ] CI/CD policy gate reviews `robots.txt` and WAF rule edits before production deploy.
- [ ] Shared SRE/GEO triage runbook lists verified bot IP sources and escalation owners.

## Key Metrics to Track

- Mean Time to Detect (MTTD) AI Crawler Blocks (minutes)
- Mean Time to Resolve (MTTR) Edge 403/429 Incidents (minutes)
- Monthly AI Search Bot Uptime (HTTP 200 %)
- Pre-Deploy Catch Rate of Invalid `robots.txt`/WAF Changes (%)
