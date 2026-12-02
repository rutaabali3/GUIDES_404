# Robots.txt, WAF & CDN Rules for AI Crawlers

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 05 · Technical GEO & AI Crawlers

## Overview

Allowing AI search crawlers in robots.txt accomplishes nothing if Cloudflare, Akamai, AWS WAF, or Fastly blocks them at the edge with HTTP 403 or JavaScript challenges. Aligning robots.txt with verified CDN/WAF allowlists and sensible rate limits ensures uninterrupted crawl access without exposing your origin to scraper abuse.

## How It Works & Why It Matters

In 2026, most accidental AI invisibility is caused at the CDN/WAF layer rather than in `robots.txt`. Default toggles such as Cloudflare's 'Block AI Scrapers and Crawlers', Bot Fight Mode, managed JS Managed Challenges, or aggressive per-IP rate limits routinely issue HTTP 403, 429, or Turnstile CAPTCHA walls to `OAI-SearchBot`, `PerplexityBot`, and `Claude-SearchBot`—none of which solve interactive CAPTCHAs. Proper technical GEO configures layered edge access: verify legitimate search bots via the CDN's Verified Bot registry or official vendor IP JSON feeds (such as OpenAI's published `searchbot.json`), skip JS challenges for verified search bots on public content paths, and apply origin caching plus polite rate ceilings so bursty crawls never degrade human user latency.

## Core Concepts

- **Edge WAF Misalignment:** A silent conflict where `robots.txt` allows an AI search bot while the CDN/WAF blocks or JS-challenges its HTTP requests at the edge. Because `robots.txt` looks valid, teams often miss the block for months.
- **Verified Bot Registry & IP Validation:** Authenticating crawlers against official vendor IP ranges or reverse-DNS verification rather than trusting raw `User-Agent` headers. It blocks spoofed scrapers while letting genuine search bots pass cleanly.
- **Managed JS Challenge Failure:** Interactive browser checks (Cloudflare Turnstile, AWS WAF CAPTCHA, Akamai Bot Manager) that return HTTP 403 or an interstitial page to non-browser AI fetchers. Any challenged URL is effectively invisible to RAG.
- **Crawl-Path Scoping:** Allowing AI search bots across high-value public paths (`/docs/`, `/pricing`, `/blog/`, `/products/`) while keeping private, parameterized, or infinite-facet URLs (`/search?`, `/cart`, `/admin`) disallowed to conserve bandwidth.

## Step-by-Step Playbook

1. Export 14 days of CDN edge logs (Cloudflare, CloudFront, Fastly, or Akamai) filtered by AI search user agents and group requests by HTTP status code (200, 301, 403, 429, 5xx).
2. Inspect Cloudflare's 'AI Crawl Control' / 'Block AI Bots' settings to ensure search crawlers (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`) are not lumped into a blanket block.
3. Create a dedicated WAF Skip/Allow rule for verified AI search bots targeting public content paths while keeping `/api/`, `/checkout/`, and `/search` protected.
4. Configure edge caching (CDN `Cache-Control` / `s-maxage`) on static marketing and doc pages so high bot crawl volume is served from edge cache with zero origin strain.
5. Test live responses with `curl -I` and review CDN security event logs after every WAF rule deployment.
6. Set up automated alerts if HTTP 403/429 rates for verified AI search bots exceed 2% over any 1-hour window.

## CDN/WAF Rule Patterns for AI Crawlers

| WAF Action | Effect on AI Search Bots | Recommended Use Case |
| --- | --- | --- |
| Allow / Skip JS Challenge (Verified Bot) | Clean HTTP 200 HTML delivery | Verified search bots on public content paths |
| Managed JS Challenge / CAPTCHA | Fails crawl (bot cannot solve JS challenge) | Suspected unverified scrapers & spoofed UAs |
| Rate Limit (e.g., 60 req/min per IP) | Returns HTTP 429 on aggressive bursts | Protecting origin on uncached dynamic endpoints |
| Hard Block (HTTP 403) | Total exclusion from AI search index | Disallowed training bots or abusive non-compliant bots |

## Real-World Example: Cloudflare Toggle Audit Restoring OAI-SearchBot & PerplexityBot

An enterprise HR software site saw zero ChatGPT Search and Perplexity citations despite having an open `robots.txt`. Inspecting Cloudflare Security Events revealed a one-click 'Block AI Bots' setting enabled during a DDoS incident was returning HTTP 403 to 100% of `OAI-SearchBot` (18,400 blocked hits/week) and `PerplexityBot` (9,200 blocked hits/week). Switching to a granular Cloudflare WAF rule that allowed verified search bots on cached public paths while blocking training scrapers restored 99.6% HTTP 200 responses and lifted AI referral traffic by 310% in 40 days.

```text
# Example Cloudflare WAF custom expression: allow verified AI search bots on public paths
(cf.verified_bot_category in {"Search Engine Crawler" "AI Search"} 
  or http.user_agent contains "OAI-SearchBot"
  or http.user_agent contains "Claude-SearchBot"
  or http.user_agent contains "PerplexityBot")
and not starts_with(http.request.uri.path, "/admin")
and not starts_with(http.request.uri.path, "/checkout")
# Action: Skip -> Super Bot Fight Mode / Managed Challenge (verify IP ranges in production)
```

## Common Mistakes to Avoid

- Enabling one-click 'Block all AI bots' CDN toggles without checking whether search crawlers are included.
- Checking only `robots.txt` and never inspecting actual CDN edge status codes for 403 or 429 blocks.
- Allowlisting bots purely by raw `User-Agent` string on expensive uncached search endpoints without IP verification.
- Returning soft-block HTML ('Please enable cookies to continue') with an HTTP 200 status code, which poisons the search index.

## Action Checklist

- [ ] CDN edge logs confirm HTTP 200 responses for Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, and PerplexityBot.
- [ ] Zero JS/CAPTCHA challenges fire on verified AI search bots on public content routes.
- [ ] Public HTML pages are edge-cached to absorb bot crawl bursts cheaply.
- [ ] Parameterized, private, and infinite-scroll URLs are excluded from crawl paths.
- [ ] Automated 403/429 alerting is configured for verified search crawlers.

## Key Metrics to Track

- Edge HTTP 200 Rate for Verified AI Search Bots (%)
- WAF 403/429 Block Rate on Public Content URLs (%)
- CDN Cache Hit Ratio for Bot Traffic (%)
- Origin TTFB for Bot Requests (ms)
