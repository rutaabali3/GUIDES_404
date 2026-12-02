# Video Schema & Key Moments

> **Pillar:** 12 · Video & Multi-Platform SEO  
> **Phase:** Specialized & Modern Search

## Overview

VideoObject structured data tells Google your page's video title, thumbnail, duration, upload date, and chapter segments so it can appear in Google Video tabs, rich video previews, and 'Key Moments' jump-to clips.

## Core Concepts

- **VideoObject Schema:** Required fields include name, description, thumbnailUrl, uploadDate, and contentUrl or embedUrl.
- **Watch Page Requirement:** Google now shows video thumbnails in main search primarily on dedicated 'watch pages' where the video is the main focal content.
- **Clip & SeekToAction Markup:** Explicitly tells Google the exact start/end timestamps of each segment for self-hosted videos.
- **Video Sitemap:** An XML sitemap extension helping Google discover embedded or self-hosted videos quickly.

## Step-by-Step Playbook

1. Place important videos prominently above the fold on dedicated watch/tutorial pages (not buried at the bottom of a blog post).
2. Add valid VideoObject JSON-LD with accessible, high-res thumbnail URLs (minimum 160x90px, ideally 1280x720px).
3. Add hasPart (Clip) timestamps for self-hosted videos, or clean YouTube description chapters for YouTube embeds.
4. Ensure the video file and thumbnail are crawlable (not blocked by robots.txt or auth walls).
5. Monitor Google Search Console > Video Pages to confirm videos are indexed properly.

## Real-World Example: Clean VideoObject JSON-LD

Moving product demo videos to prominent top-of-page slots with valid VideoObject + Clip schema resolved 'Video isn't on a watch page' warnings in GSC and unlocked rich video previews.

```text
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How to Set Up Google Search Console",
  "thumbnailUrl": "https://example.com/thumbs/gsc.jpg",
  "uploadDate": "2026-03-15",
  "duration": "PT4M30S"
}
```

## Common Mistakes to Avoid

- Burying a tiny video embed at the bottom of a 3,000-word post and expecting a rich video thumbnail.
- Using broken or blocked thumbnail URLs in VideoObject schema.
- Omitting uploadDate or using invalid ISO 8601 duration format (must be PT4M30S).

## Action Checklist

- [ ] Video placed prominently on dedicated watch/tutorial pages.
- [ ] VideoObject JSON-LD passes Rich Results Test.
- [ ] High-resolution crawlable thumbnail provided.
- [ ] GSC Video Pages report checked for indexing status.

## Key Metrics to Track

- Indexed Video Pages (GSC)
- Google Video Tab Clicks
- Key Moments Rich Impressions
