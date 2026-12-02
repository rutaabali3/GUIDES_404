# Server Log & AI Bot Analyzers

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 07 · GEO Tools & Monitoring Stack

## Overview

Server and CDN edge logs are the only ground-truth record of how AI crawlers actually interact with your website. Analyzing bot logs exposes silent WAF 403 blocks, crawl waste on parameterized URLs, and which pages live AI fetchers retrieve most frequently.

## How It Works & Why It Matters

Because Google Search Console does not report `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, or `PerplexityBot`, your CDN edge logs (Cloudflare Logpush, AWS CloudFront, Fastly, Akamai) and origin access logs are indispensable for technical GEO. Log analysis answers four operational questions immediately: (1) Are verified AI search bots receiving HTTP 200 responses or getting blocked with 403/429? (2) Which specific URLs are on-demand user fetchers (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) hitting right now—a direct proxy for live user interest in your content? (3) Are bots wasting crawl budget on faceted URLs or 404s? (4) Are disallowed training bots (`GPTBot`, `ClaudeBot`) respecting your `robots.txt`? Pairing edge logs with lightweight log analyzers (Screaming Frog Log File Analyser, Cloudflare AI Crawl Control, BigQuery/DuckDB SQL pipelines, or Datadog/ELK) turns invisible bot behavior into clear weekly engineering tickets.

## Core Concepts

- **Live Fetch Demand Signal:** Spikes in `ChatGPT-User`, `Claude-User`, or `Perplexity-User` hits on specific URLs, indicating real users are actively prompting AI assistants about those exact pages or topics in real time.
- **Status-Code Health Matrix:** Cross-tabulating every AI bot user-agent against HTTP status codes (200, 301/302, 403, 404, 429, 5xx) to spot edge blocks, broken redirects, or server timeouts instantly.
- **Bot IP & rDNS Verification:** Validating that requests claiming to be `OAI-SearchBot` or `Googlebot` originate from official vendor CIDR blocks before including them in KPI dashboards. Unverified logs inflate counts with spoofed scrapers.
- **Crawl Budget & Bandwidth Profiling:** Measuring request volume and bytes transferred per AI bot to ensure high-frequency training scrapers do not inflate CDN bills while high-value search bots stay fast and cached.

## Step-by-Step Playbook

1. Enable structured edge log streaming (Cloudflare Logpush to R2/BigQuery, CloudFront logs to S3, or Nginx JSON access logs) retaining `user_agent`, `client_ip`, `status`, `uri`, `cache_status`, and `response_time`.
2. Build a standardized bot classification table mapping exact regexes for Search Bots, User Fetchers, and Training Bots.
3. Run a weekly status-code audit checking for any HTTP 403, 429, or 5xx responses returned to verified AI search bots.
4. Rank your top 50 URLs fetched by `ChatGPT-User`, `Claude-User`, and `Perplexity-User` to identify high-demand pages deserving immediate content upgrades.
5. Identify top 404 or redirect-chain URLs hit by AI crawlers and fix broken internal links or add clean 301 redirects.
6. Verify compliance of disallowed training crawlers (`GPTBot`, `ClaudeBot`, `CCBot`) and block non-compliant scrapers at the WAF.

## AI Bot Log Analysis Tools & Trade-Offs

| Analyzer Option | Strengths | Best Use Case |
| --- | --- | --- |
| Cloudflare AI Crawl Control | Zero-setup edge visibility, built-in bot categories | Sites already proxied through Cloudflare |
| BigQuery / DuckDB + CDN Logs | Full SQL flexibility, IP verification, long retention | Data/engineering teams analyzing millions of rows |
| Screaming Frog Log Analyser | Fast desktop CSV/log auditing, status & URL breakdowns | Monthly technical GEO audits on mid-sized sites |
| Datadog / ELK / Grafana Loki | Real-time dashboards & 403/429 Slack/PagerDuty alerts | Production SRE + GEO operational monitoring |

## Real-World Example: DuckDB Log Audit Uncovering Hidden 429 Throttling on Docs

A developer cloud platform exported 30 days of CloudFront logs (12M rows) into DuckDB and discovered that while `OAI-SearchBot` got HTTP 200 on the marketing site, an old API-gateway rate limiter returned HTTP 429 to 64% of `OAI-SearchBot` and `Claude-SearchBot` requests on `/docs/`. Raising the edge-cached `/docs/` threshold eliminated 429 errors overnight, tripling indexed documentation pages in ChatGPT Search and Claude Search within 3 weeks.

```text
-- DuckDB / BigQuery SQL: summarize AI bot hits & HTTP status codes from edge logs
SELECT
  CASE
    WHEN user_agent LIKE '%OAI-SearchBot%' THEN 'OAI-SearchBot'
    WHEN user_agent LIKE '%ChatGPT-User%' THEN 'ChatGPT-User'
    WHEN user_agent LIKE '%Claude-SearchBot%' THEN 'Claude-SearchBot'
    WHEN user_agent LIKE '%Claude-User%' THEN 'Claude-User'
    WHEN user_agent LIKE '%PerplexityBot%' THEN 'PerplexityBot'
    WHEN user_agent LIKE '%GPTBot%' THEN 'GPTBot'
    ELSE 'Other'
  END AS ai_bot,
  status_code,
  COUNT(*) AS hits,
  ROUND(AVG(ttfb_ms), 1) AS avg_ttfb_ms
FROM edge_logs
WHERE event_date >= CURRENT_DATE - INTERVAL '14 days'
GROUP BY 1, 2
HAVING ai_bot != 'Other'
ORDER BY ai_bot, hits DESC;
```

## Common Mistakes to Avoid

- Relying on Google Analytics to detect AI crawlers—bots do not execute GA4 JavaScript tags.
- Ignoring CDN cache logs and only reading origin logs, which hides 90% of edge-cached bot hits and all edge WAF 403 blocks.
- Treating `GPTBot` crawl volume as a positive visibility metric when `OAI-SearchBot` and `ChatGPT-User` are what drive search citations.
- Failing to filter out spoofed user-agent strings from random residential or cloud scraper IPs.

## Action Checklist

- [ ] CDN edge logs capture user-agent, status code, URI, IP, and response time.
- [ ] Weekly report separates Search Bots, User Fetchers, and Training Bots.
- [ ] HTTP 403/429/5xx errors on verified search bots are tracked and resolved.
- [ ] Top URLs fetched by live user bots (`ChatGPT-User`, `Claude-User`) are reviewed monthly.
- [ ] Bot IP verification is applied before reporting crawl metrics to leadership.

## Key Metrics to Track

- AI Search Bot HTTP 200 Rate (%)
- Weekly Live User-Fetcher Hits (`ChatGPT-User`, `Claude-User`, `Perplexity-User`)
- Crawl Error Rate (4xx/5xx %) on Priority Content Paths
- Average Edge TTFB for AI Bot Requests (ms)
