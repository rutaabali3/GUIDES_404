# Image & Visual SEO

> **Pillar:** 03 · On-Page SEO  
> **Phase:** Core Foundations

## Overview

Image SEO optimizes your visuals so they load fast, stay accessible, and rank in Google Images, Discover, and Visual Search. Heavy, unoptimized images are the #1 cause of slow Largest Contentful Paint (LCP) scores on most websites.

## Core Concepts

- **Next-Gen Formats:** WebP and AVIF deliver 30–60% smaller file sizes than legacy JPEG and PNG at the same visual quality.
- **Descriptive Alt Text:** Concise text describing what the image shows—essential for screen readers and image search relevance.
- **Explicit Dimensions & Srcset:** Setting width/height attributes prevents layout shifts (CLS), while srcset serves appropriately sized images to mobile screens.
- **Lazy vs. Eager Loading:** Use loading='lazy' on below-the-fold images, but NEVER lazy-load the hero LCP image above the fold.

## Step-by-Step Playbook

1. Name image files descriptively before uploading (e.g., core-web-vitals-diagram.webp instead of IMG_4821.jpg).
2. Convert photos to WebP or AVIF and compress them so hero images stay under ~150 KB and inline images under ~80 KB.
3. Write clear, natural alt text describing the visual content without stuffing keywords.
4. Add explicit width and height attributes on every <img> tag and use fetchpriority='high' on the main hero image.
5. Use original photos, diagrams, and charts whenever possible—Google favors unique visuals over reused stock photos.

## Real-World Example: Optimized Responsive Image Markup

Converting 18 oversized PNG screenshots on a tutorial page to compressed WebP with explicit dimensions cut page weight from 6.4 MB to 780 KB and improved LCP from 4.8s to 1.6s.

```text
<img src="/img/core-web-vitals-chart.webp"
     alt="Bar chart comparing LCP, INP, and CLS thresholds"
     width="800" height="450"
     loading="lazy" decoding="async">
```

## Common Mistakes to Avoid

- Uploading 4 MB camera photos straight from a phone or stock site.
- Adding loading='lazy' to the main above-the-fold hero image (hurts LCP).
- Leaving alt attributes blank on informative visuals or stuffing them with spammy keywords.

## Action Checklist

- [ ] Images served in WebP or AVIF format and properly compressed.
- [ ] Descriptive filenames and accurate alt text applied.
- [ ] Explicit width and height attributes prevent CLS.
- [ ] Above-the-fold hero image loads eagerly; below-the-fold images lazy-load.

## Key Metrics to Track

- Google Images Clicks (GSC)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
