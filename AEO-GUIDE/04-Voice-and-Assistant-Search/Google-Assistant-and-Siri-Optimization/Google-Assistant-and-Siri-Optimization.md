# Google Assistant & Siri Optimization

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 04 · Voice & Assistant Search

## Overview

Google Assistant (now increasingly powered by Gemini) and Apple Siri rely on distinct underlying data ecosystems—Google Search/GBP vs. Apple Maps/Apple Business Connect, Wikipedia, and web answers. Optimizing for both means aligning Featured Snippets, structured entity profiles, and platform-specific local listings rather than assuming Google alone covers iOS users.

## How It Works & Why It Matters

A major blind spot in AEO programs is optimizing exclusively for Google while ignoring Siri, which handles billions of iOS, CarPlay, HomePod, and Apple Watch queries every week. Google Assistant and Gemini-backed mobile voice answers pull directly from Google's Featured Snippets, Knowledge Graph, Google Business Profile, and real-time web grounding. Siri pulls local business facts from Apple Business Connect (Apple Maps), reviews from Yelp/TripAdvisor/Foursquare depending on category, entity facts from Wikidata/Wikipedia, and web answers from Applebot-indexed pages and partner search engines. If your robots.txt blocks `Applebot` or your Apple Business Connect listing is unclaimed with stale hours, you disappear from iPhone and CarPlay voice answers even if you rank #1 on Google.

## Core Concepts

- **Google Assistant / Gemini Grounding:** Google's unified voice-and-AI assistant layer on Android and Nest devices that synthesizes answers from Featured Snippets, Google Knowledge Graph, and live Google Business Profile data.
- **Apple Business Connect:** Apple's official platform for managing Place Cards across Apple Maps, Siri, Wallet, and Spotlight. Claiming and updating hours, categories, photos, and Showcase actions directly controls Siri local answers.
- **Applebot Crawlability:** Apple's web crawler (`Applebot`) that powers Siri Suggestions, Spotlight web answers, and Safari search intelligence. Blocking or rate-limiting `Applebot` prevents your answer blocks from surfacing on iOS.
- **Cross-Ecosystem Entity Parity:** Maintaining identical brand name, address, phone (NAP), hours, and canonical facts across Google Business Profile, Apple Business Connect, Bing Places, and Wikidata so both ecosystems return the same accurate answer.

## Step-by-Step Playbook

1. Check your `robots.txt` and WAF/CDN rules (Cloudflare, Akamai) to verify that `Googlebot` and `Applebot` are both explicitly allowed and receiving HTTP 200 responses.
2. Claim and fully complete your Google Business Profile AND Apple Business Connect Place Card with identical primary categories, service attributes, holiday hours, and website URLs.
3. Audit secondary review sources Siri displays on Apple Maps (Yelp, TripAdvisor, Booking, Foursquare depending on vertical) and keep ratings and listings accurate.
4. Structure your core informational pages with 40-word BLUF answers and clean Schema.org markup (`LocalBusiness`, `Organization`, `Article`) so both Google and Applebot extract identical facts.
5. Implement Apple App Clips or structured call-to-action links in Apple Business Connect (booking, ordering, menu) to capture high-intent Siri voice actions.
6. Run a quarterly dual-device voice audit: ask your top 10 brand, local, and informational queries on both an Android/Google device and an iPhone/Siri device and log any discrepancies.

## Google Assistant (Gemini) vs. Apple Siri Data Sources

| Query Type | Google Assistant / Gemini | Apple Siri / Spotlight |
| --- | --- | --- |
| Local business info | Google Business Profile & Maps | Apple Business Connect & Apple Maps |
| Local ratings | Google Reviews | Yelp, TripAdvisor, Apple Maps ratings |
| General web answers | Google Featured Snippets & AI | Applebot index + partner search engines |
| Entity facts | Google Knowledge Graph | Wikipedia, Wikidata, Apple Knowledge |

## Real-World Example: Multi-Location Cafe Brand Fixes Unclaimed Siri Listings

A 9-location specialty coffee chain had optimized Google Business Profiles driving strong Android traffic, yet iPhone users asking Siri 'is [Brand] open right now?' heard outdated 2023 closing times. They claimed all 9 Place Cards in Apple Business Connect, synced seasonal hours, updated Yelp categories, and verified `Applebot` crawl access in Cloudflare. Within 45 days, Apple Maps direction taps increased 41% and off-hours customer complaints dropped to near zero.

```text
# robots.txt verification — allow both Google and Apple answer crawlers
User-agent: Googlebot
Allow: /

User-agent: Applebot
Allow: /

# Verify Applebot access via curl header check
# curl -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_5) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.1.1 Safari/605.1.15 (Applebot/0.1)" -I https://example.com/
```

## Common Mistakes to Avoid

- Optimizing Google Business Profile thoroughly while leaving Apple Business Connect unclaimed or outdated.
- Accidentally blocking `Applebot` in aggressive bot-management rules on Cloudflare or AWS WAF.
- Ignoring Yelp or TripAdvisor profile accuracy in hospitality/local verticals where Siri pulls ratings from those partners.
- Using inconsistent brand names or phone numbers between Google and Apple ecosystems, causing entity-matching fragmentation.

## Action Checklist

- [ ] `Googlebot` and `Applebot` both crawl core answer pages cleanly without WAF blocks.
- [ ] Google Business Profile and Apple Business Connect listings are claimed and 100% synchronized.
- [ ] Primary category, hours, holiday closures, and website links match across both platforms.
- [ ] Partner review sources surfaced by Siri (e.g., Yelp) are claimed and up to date.
- [ ] Dual-device (iOS + Android) voice audit has been completed for top 10 brand/local queries.

## Key Metrics to Track

- Apple Maps / Siri Place Card Views & Direction Taps
- Google Business Profile Call & Direction Actions
- Applebot Crawl Frequency & 200 OK Rate (Server Logs)
- Cross-Assistant Answer Accuracy Score (% of 10 Test Queries)
