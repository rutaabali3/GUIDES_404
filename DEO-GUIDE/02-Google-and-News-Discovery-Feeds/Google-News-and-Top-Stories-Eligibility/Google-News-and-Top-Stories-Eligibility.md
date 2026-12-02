# Google News & Top Stories Eligibility

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 02 · Google & News Discovery Feeds

## Overview

Google News and the Top Stories carousel surface timely, authoritative reporting directly at the top of Google Search and across Google News apps. Eligibility is entirely algorithmic—requiring strict compliance with Google News content policies, rapid crawlability, transparent journalism signals, and clean `NewsArticle` structured data.

## How It Works & Why It Matters

Since Google retired manual Publisher Center publication approvals in favor of fully automated algorithmic inclusion, any site that adheres to Google News content policies and technical standards can surface in Top Stories and Google News. Google evaluates timeliness, original reporting, transparent mastheads (about page, editorial policy, named authors, physical or organizational accountability), and clean separation between editorial content and ads. Technically, Top Stories prioritizes pages that Googlebot can crawl and render within minutes of publication via dedicated News XML Sitemaps (covering articles published in the last 48 hours) and fast server response times. When a breaking event occurs, Top Stories clusters competing articles by entity, freshness, and topical authority—rewarding publishers who deliver verified facts, primary quotes, and rapid live updates first.

## Core Concepts

- **Algorithmic News Eligibility:** Google no longer requires manual application approval to appear in Google News or Top Stories. Inclusion is continuously determined by automated quality, E-E-A-T, and policy-compliance systems.
- **News XML Sitemap (48-Hour Window):** A specialized XML sitemap containing only articles published within the past two days, including `<news:publication_date>` and `<news:title>`. It accelerates crawl discovery for breaking stories.
- **Editorial Transparency Signals:** Clear author bios, visible publication and update timestamps, corrections policies, and an accessible contact/about page establish newsroom accountability. Anonymous or opaque AI-spun sites fail these trust checks.
- **LiveBlogPosting Markup:** Structured data used for unfolding events (earnings calls, product launches, sports, policy rulings) that displays a prominent red 'LIVE' badge in Top Stories. Frequent, substantive updates keep the story pinned at the top of the carousel.

## Step-by-Step Playbook

1. Publish dedicated About, Editorial Standards, Fact-Checking/Corrections, and Contact pages linked in the global footer.
2. Generate a dynamic Google News XML Sitemap containing strictly articles from the last 48 hours and submit it in Google Search Console.
3. Implement valid `NewsArticle` JSON-LD (and `LiveBlogPosting` for breaking live coverage) with accurate ISO-8601 `datePublished` and `dateModified` timestamps.
4. Ensure permanent, descriptive URLs and fast HTML rendering (<300ms TTFB) without requiring client-side JavaScript to display headlines or body copy.
5. Separate sponsored posts, affiliate disclosures, and ads cleanly from editorial copy to stay compliant with Google News transparency policies.
6. Deploy rapid breaking-news workflows: publish verified core facts first, then append timestamped updates as primary sources confirm details.

## Google News vs. Top Stories vs. Google Discover

| Surface | Primary Trigger | Key Eligibility Driver |
| --- | --- | --- |
| Top Stories Carousel | Timely/breaking Search query | Freshness, News Sitemap speed, topical authority |
| Google News Tab/App | News browsing & topic follows | Editorial transparency, original reporting, policy compliance |
| Google Discover | Queryless mobile interest feed | Visual CTR, evergreen + timely entity affinity |

## Real-World Example: Industry Trade Publication Captures Top Stories for Regulatory Announcements

A B2B energy-policy site covered major grid regulations but rarely appeared in Top Stories because its articles took 4–6 hours to index and lacked author bios and a News Sitemap. After launching a 48-hour News Sitemap, switching to server-rendered `NewsArticle` markup, and publishing reporter credentials with transparent sourcing, average indexing latency fell to under 6 minutes. Within 90 days, the site earned Top Stories placements on 34 high-volume policy queries, adding 82,000 incremental monthly search clicks.

```text
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:news="http://www.google.com/schemas/sitemap-news/0.9">
  <url>
    <loc>https://example.com/news/2026-grid-tariff-ruling</loc>
    <news:news>
      <news:publication>
        <news:name>GridPulse Daily</news:name>
        <news:language>en</news:language>
      </news:publication>
      <news:publication_date>2026-06-18T14:05:00Z</news:publication_date>
      <news:title>FERC Approves 2026 Regional Transmission Cost-Sharing Rule</news:title>
    </news:news>
  </url>
</urlset>
```

## Common Mistakes to Avoid

- Including evergreen guides or articles older than 48 hours inside the Google News XML Sitemap.
- Displaying conflicting publication dates between the visible byline, HTML `<time>` tag, and JSON-LD `datePublished`.
- Publishing unedited wire-service syndication without adding original reporting or blocking syndicated duplicates with `noindex`.
- Hiding authorship behind generic 'Admin' or 'Staff' labels on sensitive news and analysis topics.

## Action Checklist

- [ ] News XML Sitemap lists only articles published within the last 48 hours and returns HTTP 200.
- [ ] `NewsArticle` JSON-LD validates with zero errors in Rich Results Test.
- [ ] Visible timestamps match ISO-8601 structured data dates and time zones exactly.
- [ ] Author pages, editorial guidelines, and corrections policy are live and footer-linked.
- [ ] Primary headline and article body render directly in initial server HTML.

## Key Metrics to Track

- Time-to-Index After Publish (Minutes)
- Top Stories Share of Voice on Target News Entities
- Google News Clicks & Impressions (GSC News Report)
- Original-Reporting Citations & Backlinks per Story
