# Entity & Author Attribution Schema

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 03 · Structured Data for Answers

## Overview

Answer engines do not just evaluate what a passage says—they verify who said it and whether that author and organization are recognized entities with domain authority. Connecting `Article`, `Person`, and `Organization` JSON-LD via stable `@id` URIs and `sameAs` links turns anonymous text into verifiable, attributable expertise.

## How It Works & Why It Matters

In 2026, E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness) is operationalized largely through entity resolution: linking the text on a page to a real, corroborated `Person` (author or medical/legal reviewer) and a verified `Organization` (publisher). Naive implementations drop disconnected JSON-LD snippets on a page—one for `Article`, another for `Organization`, and a bare string `'author': 'Admin'`—which forces search engines to guess entity relationships. A connected `@graph` schema binds every node together using persistent `@id` fragments (`#organization`, `#author-jane-doe`, `#article`), declares explicit `knowsAbout`, `jobTitle`, `alumniOf`, and `sameAs` links to authoritative third-party profiles (LinkedIn, ORCID, Wikidata, Google Scholar), and links to dedicated on-site author bio pages. For YMYL topics (health, finance, legal), adding `reviewedBy` referencing a credentialed specialist further strengthens answer-selection confidence.

## Core Concepts

- **Connected `@graph` Architecture:** Combining `WebSite`, `Organization`, `Person`, and `Article` entities into a single unified JSON-LD `@graph` linked via persistent `@id` URIs. Eliminates ambiguity about who authored, reviewed, and published the answer.
- **`sameAs` Entity Disambiguation:** An array of authoritative external profile URLs (Wikidata, LinkedIn, Crunchbase, ORCID, official social profiles) that confirms your on-site `Person` or `Organization` is the exact same entity recognized across the web.
- **`about` and `mentions` Linking:** Explicitly tagging the primary topic (`about`) and secondary concepts (`mentions`) of an article using canonical Wikipedia or Wikidata URLs so answer engines map your passage directly to Knowledge Graph nodes.
- **Reviewer Attribution (`reviewedBy`):** A Schema.org `WebPage`/`MedicalWebPage` property linking a credentialed subject-matter reviewer (e.g., MD, CPA, JD) separate from the writer, critical for YMYL direct-answer trust.

## Step-by-Step Playbook

1. Create a dedicated, indexable Author Bio page (`/authors/jane-doe/`) for every recurring writer and reviewer, listing real credentials, publications, and links to external profiles.
2. Define stable canonical `@id` URIs across your site (e.g., `https://example.com/#organization` and `https://example.com/authors/jane-doe/#person`).
3. Replace bare string author fields (`'author': 'Editorial Team'`) with full `Person` objects referencing `@id`, `url`, `jobTitle`, `knowsAbout`, and `sameAs`.
4. Add `reviewedBy` with credentialed `Person` markup on all financial, medical, tax, and legal answer guides, matching a visible 'Medically/Technically Reviewed by' byline.
5. Include 1–2 primary `about` entities linking to canonical Wikidata/Wikipedia URLs on cornerstone answer hubs to reinforce topical disambiguation.
6. Validate the complete `@graph` output using Schema Markup Validator's node graph viewer to confirm zero orphaned entities.

## Disconnected Schema vs. Connected Entity `@graph`

| Schema Pattern | Disconnected Snippets | Connected `@graph` Architecture |
| --- | --- | --- |
| Author field | Plain string ('Staff Writer') | Linked `Person` node with `@id` & `sameAs` |
| Entity linking | Separate unlinked script tags | Unified `@id` references across all nodes |
| YMYL verification | No reviewer attribution | Explicit `reviewedBy` + visible credential byline |
| Topic clarity | Keyword-only inference | Explicit `about` & `knowsAbout` entity URIs |

## Real-World Example: Medical Publisher Lifts YMYL Answer Share with Connected Reviewer Schema

A women's health publisher published 85 symptom and nutrition guides attributed only to 'Editorial Staff' with no structured `Person` nodes. They built dedicated profile pages for their 6 board-certified OB-GYN reviewers, added visible review dates, and deployed a unified JSON-LD `@graph` linking `MedicalWebPage`, `author`, `reviewedBy`, and `sameAs` links to NPI/LinkedIn profiles. Within 90 days, the site gained 19 new Featured Snippets and 52 PAA placements across competitive YMYL queries.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Acme Health Network",
      "url": "https://example.com",
      "sameAs": [
        "https://www.wikidata.org/wiki/Q000000",
        "https://www.linkedin.com/company/acme-health"
      ]
    },
    {
      "@type": "Person",
      "@id": "https://example.com/authors/dr-sara-khan/#person",
      "name": "Dr. Sara Khan, MD",
      "jobTitle": "Board-Certified Endocrinologist",
      "url": "https://example.com/authors/dr-sara-khan/",
      "knowsAbout": ["Endocrinology", "Thyroid Disorders"],
      "sameAs": ["https://orcid.org/0000-0002-1825-0097"]
    },
    {
      "@type": "Article",
      "@id": "https://example.com/guides/tsh-normal-range/#article",
      "headline": "What Is a Normal TSH Level?",
      "author": { "@id": "https://example.com/authors/dr-sara-khan/#person" },
      "publisher": { "@id": "https://example.com/#organization" },
      "about": {
        "@type": "Thing",
        "name": "Thyroid-stimulating hormone",
        "sameAs": "https://www.wikidata.org/wiki/Q205522"
      },
      "datePublished": "2026-02-10",
      "dateModified": "2026-09-18"
    }
  ]
}
</script>
```

## Common Mistakes to Avoid

- Attributing YMYL answers to generic 'Admin' or brand-name author strings instead of real, verifiable human experts.
- Inventing fake author personas or AI-generated headshots, which destroys trust signals and fails corroboration checks.
- Linking `sameAs` to broken, unverified, or unrelated social URLs.
- Listing `reviewedBy` in JSON-LD without displaying the reviewer's name and credentials visibly on the page.

## Action Checklist

- [ ] Every answer article connects `Article`, `Person`, and `Organization` via persistent `@id` URIs.
- [ ] Author and reviewer `Person` nodes link to live on-site bio pages and verified external `sameAs` profiles.
- [ ] YMYL pages display visible reviewer credentials matching `reviewedBy` schema.
- [ ] `datePublished` and `dateModified` reflect real substantive updates accurately.
- [ ] Schema Markup Validator confirms a single connected graph with zero warnings.

## Key Metrics to Track

- Entity Graph Completeness (% of URLs with Connected `@graph`)
- YMYL Featured Snippet & PAA Win Rate
- Author Entity Knowledge Panel Recognition
- Organic Visibility Stability Through Core Updates
