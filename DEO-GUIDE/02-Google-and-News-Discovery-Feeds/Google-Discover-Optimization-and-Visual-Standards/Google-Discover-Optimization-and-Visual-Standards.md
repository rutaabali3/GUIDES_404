# Google Discover Optimization & Visual Standards

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 02 · Google & News Discovery Feeds

## Overview

Google Discover is a queryless mobile feed on Android, the Google app, and Chrome New Tab that delivers massive bursts of traffic to publishers and brands matching user interest graphs. Eligibility and click-through rate depend heavily on technical image compliance—specifically `max-image-preview:large` and high-resolution imagery at least 1,200 pixels wide.

## How It Works & Why It Matters

Google's official Discover documentation specifies that large, compelling images significantly outperform small thumbnails in CTR, time on page, and user satisfaction. To qualify for full-bleed large image cards, pages must serve images at least 1,200px wide (ideally 16:9 aspect ratio such as 1600x900px) and enable the `<meta name="robots" content="max-image-preview:large">` directive—without blocking image crawlers or relying on site logos as featured images. Beyond visuals, Discover evaluates E-E-A-T signals, mobile Core Web Vitals (especially LCP and CLS), clear author attribution, accurate publication dates, and strong entity alignment with trending or evergreen user interests. Once a page is indexed, Google tests it with high-affinity users; strong initial CTR combined with low bounce rates unlocks multi-day distribution waves across millions of mobile screens.

## Core Concepts

- **max-image-preview:large:** A mandatory robots meta directive (or HTTP `X-Robots-Tag`) instructing Google that it may display large, full-width image previews in Discover cards. Without it, pages default to small right-aligned thumbnails that suffer 40–60% lower CTR.
- **1200px Minimum Width Rule:** Discover requires featured images to be at least 1,200px wide (recommended 1600x900px in WebP or JPEG) to render crisply on high-DPI mobile screens. Upscaled low-resolution photos or watermarked stock images are frequently downgraded.
- **Visual Stopping Power:** Discover cards compete inside a fast-scrolling mobile feed where focal clarity, natural lighting, expressive subjects, and clean composition drive clicks. Overcrowded text overlays or generic corporate stock photos depress CTR.
- **Entity-First Indexing:** Discover surfaces articles by matching page entities (people, products, teams, technologies, locations) to a user's Topic Layer interests. Clear H1s, structured data (`Article`/`NewsArticle`), and crisp topical focus improve entity extraction.

## Step-by-Step Playbook

1. Verify every article template outputs `<meta name="robots" content="max-image-preview:large">` in the HTML `<head>` or HTTP header.
2. Standardize all featured hero images to 1600x900px (16:9) in WebP/JPEG under 200KB, using original photography, product shots, or clean editorial illustrations.
3. Explicitly declare the high-resolution image in `NewsArticle` or `Article` JSON-LD (`image` array with 16:9, 4:3, and 1:1 crops) and `og:image`.
4. Eliminate intrusive mobile pop-ups, heavy ad shifts (CLS > 0.1), and slow LCP (>2.5s) that cause Discover visitors to bounce immediately.
5. Maintain an accurate XML sitemap with `<lastmod>` timestamps and clean RSS/Atom feeds so Google discovers fresh updates within minutes.
6. Test 2–3 distinct original visual treatments across recurring topic series and monitor Discover CTR in Google Search Console's Discover performance report.

## Google Discover Image Specification Checklist (2026)

| Requirement | Compliant Standard | Common Disqualifier |
| --- | --- | --- |
| Robots Meta | max-image-preview:large enabled | Missing directive or max-image-preview:standard |
| Resolution | >= 1200px wide (1600x900px ideal) | Images < 1200px wide or stretched thumbnails |
| Visual Subject | Original photo, clear focal point, high contrast | Site logo, generic stock, heavy text overlays |
| Schema Markup | Article/NewsArticle JSON-LD image URL matches hero | Missing schema or broken/blocked CDN image URL |

## Real-World Example: Tech Review Publisher Lifts Discover Clicks 3.1x After Image & Meta Overhaul

An independent consumer electronics site had strong Search rankings but averaged only 14,000 monthly Discover clicks because its CMS served 800px thumbnails without `max-image-preview:large`. After enabling the robots directive, upgrading featured images to original 1600x900px hands-on product photos, and improving mobile LCP from 3.8s to 1.7s, large-card impressions surged within 10 days. Over the next 60 days, Discover CTR jumped from 3.4% to 9.8% and monthly Discover clicks climbed to 44,500.

```text
<!-- Mandatory Discover Meta & Structured Data Snippet -->
<meta name="robots" content="index, follow, max-image-preview:large">
<meta property="og:image" content="https://example.com/images/hero-1600x900.webp">
<meta property="og:image:width" content="1600">
<meta property="og:image:height" content="900">
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "2026 Battery Benchmark: 7 Flagship Phones Tested Under Real 5G Load",
  "image": ["https://example.com/images/hero-1600x900.webp"],
  "datePublished": "2026-05-14T08:00:00Z",
  "dateModified": "2026-05-14T08:00:00Z",
  "author": {"@type": "Person", "name": "Elena Vance", "url": "https://example.com/authors/elena"}
}
</script>
```

## Common Mistakes to Avoid

- Using a company logo or plain solid-color banner as the featured image, which Google explicitly warns against for Discover.
- Blocking image assets via `robots.txt`, hotlink protection, or aggressive WAF rules so Googlebot-Image cannot fetch the hero.
- Publishing 1200px images that are visually cluttered with tiny text, badges, or clickbait red arrows.
- Updating `<lastmod>` dates cosmetically without meaningful content changes, which erodes freshness trust.

## Action Checklist

- [ ] `max-image-preview:large` is verified in rendered HTML across all article and guide templates.
- [ ] Every featured image is >=1200px wide (16:9 preferred) and passes mobile visual clarity review.
- [ ] `og:image` and JSON-LD `image` point to the exact crawlable high-res hero file.
- [ ] Mobile Core Web Vitals pass 'Good' thresholds (LCP <= 2.5s, CLS <= 0.1, INP <= 200ms).
- [ ] Author bylines link to real author bio pages with clear editorial accountability.

## Key Metrics to Track

- Discover Impressions & Clicks (GSC Discover Report)
- Discover Average CTR (% by topic cluster)
- Mobile LCP & CLS on Top Discover Landing Pages
- Engaged Time & Scroll Depth for Discover Cohort
