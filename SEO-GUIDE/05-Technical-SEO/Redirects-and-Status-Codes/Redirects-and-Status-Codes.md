# Redirects & Status Codes

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

HTTP status codes tell browsers and search bots whether a page loaded cleanly (200), moved permanently (301), moved temporarily (302), or is gone (404/410). Clean redirect management preserves backlink equity during URL changes and prevents wasted crawls.

## Core Concepts

- **301 Permanent Redirect:** Passes full ranking and link equity to the new URL—use for permanent URL changes, domain moves, and consolidations.
- **302 / 307 Temporary Redirect:** Signals a short-term move (e.g., temporary promo or geo-test) while keeping the original URL indexed.
- **404 vs. 410:** 404 means 'not found'; 410 means 'permanently gone' and triggers slightly faster removal from Google's index.
- **Redirect Chains & Loops:** Multiple hops (A -> B -> C) slow users down and waste crawl budget; loops (A -> B -> A) break the page entirely.

## Step-by-Step Playbook

1. Always map 1-to-1 301 redirects from old URLs to the closest relevant new URL—never bulk-redirect everything to the homepage (Google treats that as a soft 404).
2. Crawl your site regularly to flatten redirect chains (update A -> B -> C directly to A -> C).
3. Update all internal links so they point directly to final 200-OK destination URLs, not through redirects.
4. Fix any 5xx server errors immediately—prolonged 5xx responses cause rapid de-indexing.
5. Keep important legacy 301 redirects active for at least 12 months (ideally permanently).

## Real-World Example: Flattening a 3-Hop Redirect Chain

A site had accumulated HTTP -> HTTPS -> www -> new-slug chains over 5 years. Flattening 1,800 internal links and server rules to single-hop redirects improved average mobile load time by 340ms.

```text
200 OK   -> Live indexable page
301      -> Permanent move (passes equity)
302/307  -> Temporary move
404/410  -> Missing / permanently removed
500/503  -> Server error (fix urgently)
```

## Common Mistakes to Avoid

- Redirecting all deleted product or blog URLs blindly to the homepage (soft 404).
- Using 302 redirects permanently during a site migration.
- Leaving internal navigation links pointing to redirected URLs.

## Action Checklist

- [ ] Zero redirect loops and zero chains > 1 hop.
- [ ] All permanent URL moves use 301 (or 308) redirects.
- [ ] Internal links point directly to 200-OK URLs.
- [ ] Custom 404 page returns a real HTTP 404 status code (not 200).

## Key Metrics to Track

- Redirect Chain Count
- Internal 404 Count
- 5xx Server Error Rate
