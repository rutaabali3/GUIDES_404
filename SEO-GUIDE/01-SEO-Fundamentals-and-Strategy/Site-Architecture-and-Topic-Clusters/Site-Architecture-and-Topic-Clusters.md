# Site Architecture & Topic Clusters

> **Pillar:** 01 · SEO Fundamentals & Strategy  
> **Phase:** Core Foundations

## Overview

Site architecture is how your pages are organized and connected through URLs and internal links. A clean flat hierarchy paired with topic clusters helps both users and crawlers understand your topical authority and find every page effortlessly.

## Core Concepts

- **Flat Hierarchy:** Keeping every important page within 3–4 clicks of the homepage so link equity flows efficiently.
- **Pillar Page:** A comprehensive hub page covering a broad core topic and linking out to every supporting subtopic.
- **Cluster Pages:** Focused articles covering specific subtopics in detail, each linking back up to the pillar and sideways to related siblings.
- **Breadcrumb Navigation:** Clickable path trails (Home > Category > Subcategory) that clarify hierarchy for users and search engines.

## Step-by-Step Playbook

1. Group your site's core themes into 4–8 main categories before creating URLs.
2. Map one pillar page per core topic and list 8–20 supporting cluster articles underneath it.
3. Ensure every cluster article links to its parent pillar using natural descriptive anchor text.
4. Add HTML breadcrumbs with BreadcrumbList JSON-LD schema across all interior pages.
5. Audit click depth with Screaming Frog to rescue any deep or orphaned pages.

## Real-World Example: Building a Fitness Nutrition Topic Cluster

A fitness site organized scattered blog posts into a pillar page ('/nutrition-guide/') linked to 12 cluster guides ('/nutrition-guide/protein-intake/', '/nutrition-guide/meal-prep/', etc.). Each cluster linked back to the hub and two sibling articles. Within 90 days, the pillar jumped from #14 to #2 for its head term.

```text
/seo-guide/ (Pillar Hub)
 ├── /seo-guide/keyword-research/ (Cluster)
 ├── /seo-guide/technical-seo/ (Cluster)
 └── /seo-guide/link-building/ (Cluster)
```

## Common Mistakes to Avoid

- Burying key pages 6+ clicks deep inside paginated blog archives.
- Creating overlapping categories that split topical relevance.
- Leaving newly published articles with zero incoming internal links (orphan pages).

## Action Checklist

- [ ] All key commercial and pillar pages are within 3 clicks of the homepage.
- [ ] Every cluster page links back to its pillar hub.
- [ ] Zero orphan pages exist in the latest site crawl.
- [ ] Breadcrumbs are visible and marked up with schema.

## Key Metrics to Track

- Average Click Depth
- Orphan Page Count
- Cluster-Wide Non-Branded Traffic
