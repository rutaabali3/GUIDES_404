# Python & Sheets SEO Scripts

> **Pillar:** 15 · SEO Automation  
> **Phase:** Measurement, Automation & Growth

## Overview

Python scripts and Google Sheets automations eliminate hours of repetitive manual SEO work—pulling thousands of GSC rows via API, bulk-checking HTTP status codes, clustering keywords, and spotting decaying pages automatically.

## Core Concepts

- **GSC & GA4 APIs:** Bypassing the 1,000-row UI export limit in Search Console to pull 100,000+ query-page rows cleanly.
- **Bulk Status & Redirect Checks:** Checking HTTP status codes, redirect chains, and canonical tags across 10,000 URLs in seconds with Python requests/aiohttp.
- **Google Sheets + Apps Script:** Using IMPORTXML, REGEXMATCH, and Apps Script for lightweight team-friendly trackers.
- **Automated Content Decay Detection:** Comparing recent 90-day vs. prior 90-day GSC clicks in pandas to output a prioritized refresh list.

## Step-by-Step Playbook

1. Start by automating your most repetitive weekly task (e.g., GSC reporting, redirect map testing, or decay alerts).
2. Use Google Colab (free browser-based Python) so you don't need complex local setups to run pandas and SEO scripts.
3. Store API credentials securely in environment variables—never hardcode API keys inside shared scripts.
4. Add polite rate limits and timeouts to any script fetching your own site so you never overload your server.
5. Save reusable scripts in a clean GitHub repository with short READMEs for your team.

## Real-World Example: Fast Python Redirect & Status Checker

A 20-line Python script validated 3,500 migration redirects in 18 seconds and flagged 22 broken 404 targets before launch day.

```text
import requests
for url in ['https://example.com/old-1', 'https://example.com/old-2']:
    r = requests.get(url, allow_redirects=True, timeout=10)
    print(url, '->', r.status_code, r.url, f'({len(r.history)} hops)')
```

## Common Mistakes to Avoid

- Hammering a client's server with 100 concurrent unthrottled requests and crashing the site.
- Hardcoding private API keys or OAuth tokens into shared spreadsheets or repos.
- Over-engineering a complex script for a 5-minute one-off task.

## Action Checklist

- [ ] Repetitive manual workflows identified as automation candidates.
- [ ] Scripts include rate limiting, timeouts, and error handling.
- [ ] API keys stored safely outside version control.
- [ ] Outputs validated manually on a sample before acting at scale.

## Key Metrics to Track

- Manual Hours Saved / Month
- Data Coverage (Rows Analyzed)
- QA Error Catch Rate
