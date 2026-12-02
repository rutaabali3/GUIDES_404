# Log File Analysis

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Server log file analysis inspects raw access logs to see the exact URLs search engine bots actually requested, when they visited, and what HTTP status code they received. Unlike crawl tools that simulate a bot, log files show ground-truth Googlebot behavior.

## Core Concepts

- **Raw Access Logs:** Server or CDN records capturing IP, timestamp, user-agent, requested URL, status code, and bytes served.
- **Bot Verification:** Confirming via reverse DNS lookup that a 'Googlebot' hit is genuinely from Google, not a scraper spoofing the user-agent.
- **Crawl Waste Discovery:** Spotting bots burning 50%+ of requests on 404s, parameter URLs, or low-value archives.
- **Crawl Frequency by Section:** Seeing how often Googlebot revisits money pages compared to less important folders.

## Step-by-Step Playbook

1. Export 14–30 days of raw server or CDN logs (Cloudflare, AWS CloudFront, Nginx, or Apache).
2. Load logs into Screaming Frog Log File Analyser or a Python script and filter for verified Googlebot hits.
3. Group hits by HTTP status code (200, 301, 404, 5xx) and URL folder.
4. Identify high-crawl, low-value URL patterns (parameters, dead URLs, non-canonical paths) and block or fix them.
5. Cross-reference logs with your site crawl to find important pages Googlebot hasn't visited in 30+ days.

## Real-World Example: Uncovering Hidden 404 Crawl Drain

A news portal's log analysis revealed Googlebot was hitting 180,000 old calendar URLs per month returning 404s. Removing broken calendar links from the footer and blocking the pattern shifted crawl capacity to breaking articles, speeding up indexing by 3x.

```text
# Typical Nginx log line
66.249.66.1 - [12/Apr/2026:10:15:02] "GET /seo-guide/ HTTP/2.0" 200 18420 "-" "Googlebot/2.1"
```

## Common Mistakes to Avoid

- Trusting spoofed user-agents without verifying Googlebot IP ranges.
- Analyzing only 24 hours of logs instead of at least 2–4 weeks.
- Ignoring CDN-cached hits (check edge logs, not just origin server logs).

## Action Checklist

- [ ] At least 14–30 days of edge/CDN logs collected.
- [ ] Verified Googlebot hits separated from fake scrapers.
- [ ] Top crawl-wasting parameters and 404/5xx URLs identified.
- [ ] Under-crawled money pages boosted with stronger internal links.

## Key Metrics to Track

- Percentage of Googlebot Hits on 200-OK Money Pages
- Crawl Waste Ratio (%)
- Average Days Between Bot Visits
