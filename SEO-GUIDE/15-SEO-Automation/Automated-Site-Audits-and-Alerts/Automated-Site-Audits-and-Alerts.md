# Automated Site Audits & Alerts

> **Pillar:** 15 · SEO Automation  
> **Phase:** Measurement, Automation & Growth

## Overview

Automated SEO monitoring watches your site 24/7 for catastrophic technical accidents—like a developer accidentally pushing 'noindex', breaking robots.txt, dropping canonicals, or spiking 5xx errors—so you fix them in minutes instead of discovering a 60% traffic crash three weeks later.

## Core Concepts

- **Change Detection Monitors:** Tools like ContentKing, Little Warden, Visualping, or custom scripts checking robots.txt, meta robots, titles, and canonicals continuously.
- **Critical vs. Noise Alerts:** Triggering instant Slack/SMS alerts ONLY for P0 emergencies (Disallow: /, noindex on money pages, 5xx spikes, SSL expiry).
- **Scheduled Weekly Crawls:** Running automated Screaming Frog CLI or cloud crawls every Sunday to catch creeping 404s and redirect chains.
- **CI/CD SEO Checks:** Adding automated checks in GitHub Actions so code deploys fail if a developer breaks canonicals or adds accidental noindex.

## Step-by-Step Playbook

1. Monitor your top 20–50 revenue pages plus /robots.txt and /sitemap.xml daily for status code, noindex, canonical, and title changes.
2. Configure instant Slack/email P0 alerts for: robots.txt changes, accidental noindex, 5xx errors, SSL expiration, and homepage downtime.
3. Schedule a weekly full crawl (Screaming Frog CLI, Ahrefs Site Audit, or Sitebulb) to catch creeping 404s and broken links.
4. Add a lightweight pre-deploy SEO check to your engineering CI/CD pipeline for major site updates.
5. Keep alert channels clean—if alerts fire constantly for trivial warnings, teams start ignoring them.

## Real-World Example: Catching a Staging Noindex in 12 Minutes

A Friday afternoon deploy accidentally pushed a staging 'noindex' header to production. An automated ContentKing/script alert pinged Slack within 12 minutes, allowing devs to roll it back before Googlebot even recrawled.

```text
P0 Instant Alerts:
- robots.txt modified
- noindex added to money URL
- Status != 200 on core templates
- SSL cert < 14 days to expiry
```

## Common Mistakes to Avoid

- Setting up 50 noisy low-priority alerts that train the team to mute the channel.
- Monitoring only uptime (200 OK) while missing a live 200-OK page carrying a fatal 'noindex' tag.
- Running technical audits only once a year.

## Action Checklist

- [ ] 24/7 monitoring active on robots.txt, sitemap, and top 20 money pages.
- [ ] Instant P0 alerts routed to Slack/email.
- [ ] Scheduled weekly/monthly full-site crawls active.
- [ ] Pre-deploy QA checks integrated with dev releases.

## Key Metrics to Track

- Mean Time to Detect (MTTD) SEO Regressions
- Prevented De-indexing Incidents
- Crawl Health Trend
