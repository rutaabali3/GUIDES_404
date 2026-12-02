# Avoiding SEO Cloaking During CRO Experiments

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 09 · Experimentation & Continuous CRO

## Overview

Poorly configured A/B and split-URL tests can accidentally trigger Google's cloaking spam policies, split link equity across duplicate URLs, or get temporary test variants indexed permanently. Following Google's official website-testing guidelines keeps every CRO experiment 100% SEO-safe.

## How It Works & Why It Matters

Google explicitly supports A/B and multivariate testing on organic landing pages, provided experiments follow four strict technical rules. First, never cloak by serving one version exclusively to Googlebot based on User-Agent or IP while forcing all humans onto a completely different variant—let Googlebot be bucketed naturally (or consistently serve the canonical control without deceptive divergence). Second, for split-URL tests (`page-a` redirecting to `page-b`), always use temporary `302` redirects (never `301`) and place a `<link rel="canonical" href="https://domain.com/page-a">` tag on Variant B pointing back to the original Control URL (never `noindex` the original URL). Third, never run an experiment indefinitely—conclude and ship the winning HTML cleanly once significance is reached. Fourth, verify that variants preserve core semantic H1s, structured data, and Core Web Vitals.

## Core Concepts

- **Cloaking Violation Risk:** Serving substantially different content or keywords to search engine crawlers than to human visitors based on User-Agent detection. Cloaking violates Google Spam Policies and can trigger manual actions.
- **Split-URL Canonical & 302 Protocol:** Using a `302 Found` temporary redirect to route traffic to a test URL while tagging the test URL with `rel="canonical"` pointing to the original URL. Preserves accumulated ranking signals cleanly.
- **Permanent-Test Hypertrophy:** Leaving a 'winning' variant running inside a client-side A/B tool for months instead of hardcoding it into the production template. Permanent JS overlays bloat LCP/INP and confuse crawlers.
- **Semantic & Schema Parity:** Ensuring every A/B variant retains core indexable headings, internal links, and valid JSON-LD structured data so a test never accidentally strips rich-snippet eligibility.

## Step-by-Step Playbook

1. Audit your experimentation platform configuration to verify zero User-Agent-based cloaking rules are serving deceptive SEO-only copy to Googlebot.
2. For any split-URL test (`/pricing` -> `/pricing-v2`), enforce `302` temporary redirects (never `301`) and add `<link rel="canonical" href="https://example.com/pricing">` in `<head>` of the variant URL.
3. Exclude variant URLs from `sitemap.xml` and avoid using `robots.txt` Disallow on the variant URL (blocking crawlers prevents Google from seeing the canonical tag).
4. Inspect rendered DOM and JSON-LD structured data across both Control and Variant in Google's Rich Results Test before launch.
5. Set a mandatory experiment end-date (typically 14-45 days): immediately remove the experiment script upon conclusion and hardcode the winning variant into production HTML.
6. Monitor Search Console impressions, average position, and Core Web Vitals on tested URLs throughout the experiment as hard safety guardrails.

## SEO-Safe vs. High-Risk CRO Testing Practices

| Testing Aspect | SEO-Safe Standard | Dangerous Practice (Avoid) |
| --- | --- | --- |
| Redirect Type (Split-URL) | `302` Temporary Redirect | `301` Permanent Redirect (de-indexes Control) |
| Variant URL Indexing | `rel="canonical"` to Control URL | Blocking variant in `robots.txt` or `noindex` on Control |
| Crawler Handling | Consistent natural bucketing / clean parity | Serving keyword-stuffed page only to Googlebot |
| Post-Test Cleanup | Hardcode winner into template within 7 days | Leaving JS A/B overlay running for 6+ months |

## Real-World Example: Recovering Rankings After a 301 Split-URL Mistake

An insurance comparison site launched a split-URL test on its top-ranking #1 page using a `301` redirect to `/auto-quote-b` without a canonical tag, causing Google to drop the original URL and demote the test URL to #9 within two weeks. Switching to an edge-side same-URL test (eliminating redirects entirely) and restoring the canonical URL recovered the #1 position within 18 days while still delivering a +16% form conversion lift.

```text
<!-- Required Head Tags on Split-URL Variant (/pricing-b) -->
<link rel="canonical" href="https://www.example.com/pricing">
<!-- Server Redirect Rule (Nginx / Edge): ALWAYS 302, NEVER 301 -->
# if ($ab_bucket = "variant_b") { return 302 /pricing-b$is_args$args; }
```

## Common Mistakes to Avoid

- Using a `301` permanent redirect in a split-URL test, instructing Google to transfer rankings away from the control URL.
- Blocking the variant URL in `robots.txt` so Googlebot cannot crawl it to read the `rel="canonical"` tag.
- Stripping FAQ sections, internal links, or Product schema from Variant B during a 'minimalist' redesign test and tanking organic visibility.
- Leaving a winning experiment running indefinitely via a client-side A/B tool instead of deploying it natively in production code.

## Action Checklist

- [ ] Zero User-Agent or IP cloaking rules exist in the experimentation platform.
- [ ] Split-URL tests use `302` redirects and `rel="canonical"` pointing to the original URL.
- [ ] Both Control and Variant preserve core H1 intent, internal links, and valid JSON-LD schema.
- [ ] Experiment duration is bounded (<= 45 days) with a scheduled engineering ticket to hardcode the winner.
- [ ] Search Console rankings, indexation, and CrUX CWVs are monitored as experiment guardrails.

## Key Metrics to Track

- Organic Impression & Ranking Stability During Tests
- Rich Result / Schema Validity Across Variants
- Days from Test Conclusion to Native Code Deployment
- Core Web Vitals Parity (Control vs. Variant)
