# Google Analytics 4 for SEO

> **Pillar:** 13 · SEO Analytics & Measurement  
> **Phase:** Measurement, Automation & Growth

## Overview

Google Analytics 4 (GA4) measures what organic visitors actually do AFTER they click from Google—which landing pages keep them engaged, where they drop off, and which pages generate leads or purchases. Pairing GA4 with GSC connects rankings directly to business results.

## Core Concepts

- **Organic Search Channel:** Filtering Reports > Acquisition > Traffic Acquisition by 'Session default channel group = Organic Search'.
- **Engagement Rate:** The percentage of sessions lasting >10 seconds, viewing 2+ pages, or triggering a key event—much cleaner than old Bounce Rate.
- **Landing Page Report:** Showing which exact SEO entry URLs drive engaged sessions and conversions.
- **GSC Integration:** Linking Google Search Console inside GA4 Admin to view Search queries alongside on-site engagement.

## Step-by-Step Playbook

1. Link GA4 to Google Search Console in Admin > Product Links so Search reports appear inside GA4.
2. Mark your real business outcomes (purchases, demo requests, signups, click-to-call) as Key Events.
3. Build a saved 'SEO Landing Pages' Exploration filtered to Organic Search showing Sessions, Engagement Rate, Key Events, and Revenue.
4. Set up a custom channel group or regex filter to track AI Search referrals (chatgpt.com, perplexity.ai, claude.ai, gemini.google.com).
5. Exclude internal team IP addresses and extend GA4 event data retention from 2 months to 14 months.

## Real-World Example: Spotting High-Traffic, Low-Conversion Pages

A GA4 SEO Landing Page report showed a guide earning 12,000 organic visits/month had a 0.08% conversion rate because its CTA was broken on mobile. Fixing the CTA generated 95 new leads/month immediately.

```text
GA4 Essential Setup:
Data Retention -> 14 Months | Link GSC | Mark Key Events | Save Organic Landing Page Exploration
```

## Common Mistakes to Avoid

- Leaving GA4 data retention at the default 2 months (breaks custom Exploration reports).
- Counting pageviews or scrolls as 'Key Events' and inflating conversion numbers.
- Judging SEO performance purely by sessions without tracking conversions.

## Action Checklist

- [ ] GA4 linked to GSC and data retention set to 14 months.
- [ ] Real business conversions configured as Key Events.
- [ ] Internal IPs filtered out.
- [ ] Saved Organic Search + AI Referral explorations active.

## Key Metrics to Track

- Organic Engaged Sessions
- Organic Key Events (Conversions)
- Revenue by SEO Landing Page
