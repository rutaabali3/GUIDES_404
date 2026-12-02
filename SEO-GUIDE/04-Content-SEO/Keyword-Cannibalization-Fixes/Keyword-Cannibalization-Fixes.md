# Keyword Cannibalization Fixes

> **Pillar:** 04 · Content SEO  
> **Phase:** Core Foundations

## Overview

Keyword cannibalization happens when two or more pages on your own site target the same search intent and compete against each other in Google. Instead of one strong page ranking #2, both pages split backlinks, internal links, and relevance—often stranding both on page 2.

## Core Concepts

- **True Cannibalization:** Multiple URLs fighting for the exact same intent and hurting each other's rankings (not simply ranking #1 and #2 simultaneously).
- **URL Flip-Flopping:** A classic symptom where Google alternates between two of your URLs week after week for the same query.
- **Consolidation:** Combining the best sections of competing pages into one master URL and 301-redirecting the duplicate.
- **Intent Differentiation:** Refocusing two similar pages onto distinct angles (e.g., a commercial product page vs. an informational guide).

## Step-by-Step Playbook

1. In Google Search Console, inspect key queries and check the 'Pages' tab to see if multiple URLs split impressions.
2. Confirm whether rankings are stagnating or flip-flopping—if you already hold positions #1 and #2, leave them alone.
3. Choose the winning URL based on backlinks, traffic history, and cleanest slug.
4. Either merge the weaker page into the winner + 301 redirect, OR clearly separate their search intents and titles.
5. Update all internal links so anchors for that keyword point exclusively to the chosen winner.

## Real-World Example: Merging Three Competing Checklist Posts

An agency had three separate posts ('SEO Checklist 2023', 'Complete SEO Checklist', 'On-Page SEO Audit List') all bouncing between positions #11 and #19. Merging them into one evergreen '/seo-checklist/' URL with 301 redirects jumped it to #3 in three weeks.

```text
Symptom: Query 'seo checklist' splits clicks across /checklist-2023/ (Pos 12) & /seo-audit/ (Pos 15)
Fix:     Merge into /seo-checklist/ + 301 redirect + align internal links
```

## Common Mistakes to Avoid

- Fixing 'cannibalization' when two pages serve totally different intents (e.g., blog guide + product page).
- Using canonical tags lazily when a full content merge + 301 redirect is needed.
- Forgetting to update internal anchor links after merging.

## Action Checklist

- [ ] Multi-URL queries verified in GSC Performance > Pages.
- [ ] True ranking harm confirmed before making changes.
- [ ] Strongest URL chosen as canonical survivor.
- [ ] 301 redirects and internal link anchors aligned cleanly.

## Key Metrics to Track

- Consolidated URL Ranking Position
- Combined Clicks Before vs. After
- URL Flip-Flop Elimination
