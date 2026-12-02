# FAQPage & QAPage Schema

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 03 · Structured Data for Answers

## Overview

Structured Q&A markup explicitly maps questions to canonical answers in machine-readable JSON-LD, distinguishing publisher-authored FAQs (`FAQPage`) from community-answered threads (`QAPage`). In 2026, Google restricts `FAQPage` rich-result accordions primarily to authoritative government and health sites, yet clean FAQ HTML and accurate schema still aid passage extraction, Bing parsing, and AI answer grounding.

## How It Works & Why It Matters

Many outdated SEO guides still promise instant SERP real-estate expansion from slapping `FAQPage` JSON-LD onto every commercial landing page. In reality, Google narrowed `FAQPage` rich results to well-known, authoritative government and healthcare domains—meaning commercial sites should never expect visual FAQ dropdowns under blue links from schema alone. However, discarding FAQ architecture altogether is an equally costly mistake: semantic Q&A blocks paired with valid `FAQPage` JSON-LD still give Google, Bing, and AI answer engines unambiguous question-answer boundaries that boost PAA capture and passage retrieval. Meanwhile, `QAPage` schema remains strictly for pages where a single question receives community-submitted answers (support forums, user Q&A boards) with an `acceptedAnswer` or `suggestedAnswer`—using `QAPage` on a brand-written FAQ violates structured data policies and triggers manual or algorithmic suppression.

## Core Concepts

- **FAQPage Schema (2026 Scope):** JSON-LD markup for pages presenting multiple publisher-authored questions and definitive answers. While Google limits visual FAQ rich results to authoritative gov/health sites, valid markup still clarifies Q&A pairs for non-Google engines and LLM parsers.
- **QAPage Schema:** JSON-LD markup reserved exclusively for single-question pages where users submit competing answers, such as help forums or product Q&A communities. Requires a single `Question` entity with `acceptedAnswer` or `suggestedAnswer` arrays.
- **Visible-Content Parity:** Google's strict policy requiring every question and answer inside JSON-LD to appear verbatim in the visible rendered HTML on the page. Hidden or promotional-only schema text violates spam policies.
- **HTML-First Q&A Semantics:** Relying primarily on clean H2/H3 headings and concise `<p>` answer blocks—rather than schema tricks—to win Featured Snippets and People Also Ask slots across commercial domains.

## Step-by-Step Playbook

1. Audit your site's existing `FAQPage` and `QAPage` deployments via Screaming Frog or Sitebulb to ensure `QAPage` is never used on publisher-written FAQ pages.
2. Verify visible-content parity: confirm that 100% of text inside `acceptedAnswer.text` matches visible, server-rendered copy on the page.
3. For commercial sites, prioritize clean semantic HTML (H2/H3 question + 40–50 word direct answer) as the primary driver of PAA and snippet extraction, keeping lightweight `FAQPage` JSON-LD for machine disambiguation.
4. For government, public-health, or accredited medical publishers, validate `FAQPage` JSON-LD in Google's Rich Results Test to maintain eligibility for visual SERP FAQ dropdowns.
5. On community forums or e-commerce Q&A modules, implement `QAPage` schema with `upvoteCount`, `author`, and `dateCreated` on every user-submitted response.
6. Remove promotional CTAs, pricing spam, and repeated site-wide FAQ blocks from `FAQPage` markup so every marked-up question is unique to that URL.

## FAQPage vs. QAPage Schema Rules in 2026

| Criteria | FAQPage Schema | QAPage Schema |
| --- | --- | --- |
| Who writes answers | Site owner / official publisher | Community users or customers |
| Questions per page | Multiple related Q&A pairs | One primary question per URL |
| Google rich results (2026) | Mostly authoritative gov & health sites | Eligible for qualifying forum/Q&A pages |
| Primary AEO benefit | Clean Q&A boundary parsing + PAA support | Surfaces accepted community solutions |

## Real-World Example: SaaS Support Forum Fixes Schema Misclassification

A cloud database vendor had mistakenly applied `FAQPage` schema to 1,200 user-answered community threads while putting `QAPage` on its pricing FAQ, generating 380 Search Console structured-data warnings. Engineering swapped the templates—deploying `QAPage` with `acceptedAnswer` and `upvoteCount` on the community forum and clean H3 + `FAQPage` JSON-LD on documentation FAQs. Within 35 days, all Search Console errors cleared, forum threads gained 19% more troubleshooting impressions, and documentation pages won 11 new PAA slots.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Does FAQPage schema still generate rich results on Google in 2026?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Google restricts visual FAQPage rich results primarily to well-known, authoritative government and health websites. Commercial sites still benefit from clean FAQ HTML and valid schema for passage clarity, Bing parsing, and AI answer extraction."
      }
    }
  ]
}
</script>
```

## Common Mistakes to Avoid

- Expecting commercial `FAQPage` JSON-LD to trigger visual Google rich-result dropdowns in 2026 and mistaking their absence for a technical bug.
- Marking up a brand-written FAQ page as `QAPage` to chase rich results, which violates Google's structured data guidelines.
- Injecting the same boilerplate 5-question `FAQPage` JSON-LD across hundreds of product or location URLs.
- Including links, HTML bloat, or text inside `acceptedAnswer.text` that is hidden from human visitors.

## Action Checklist

- [ ] `FAQPage` is used strictly for publisher-written FAQs; `QAPage` is used strictly for user-answered Q&A threads.
- [ ] All schema question and answer strings match visible, server-rendered HTML verbatim.
- [ ] No promotional spam or boilerplate site-wide FAQs are duplicated across unrelated URLs.
- [ ] JSON-LD passes both Schema Markup Validator and Google Rich Results Test with zero errors.
- [ ] On-page H2/H3 + concise paragraph formatting is optimized independently of schema.

## Key Metrics to Track

- Valid Structured Data Items (GSC Enhancements Report)
- PAA & Forum Q&A Rich Impression Share
- Zero Structured Data Manual Actions or Warnings
- Click-Through Rate on Community Q&A Threads
