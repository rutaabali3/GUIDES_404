# Structured JSON-LD Entity Graphs

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 05 · Technical GEO & AI Crawlers

## Overview

Instead of dropping isolated, disconnected schema snippets onto individual pages, a connected JSON-LD entity graph links your Organization, Products, Authors, Articles, and external `sameAs` identities via persistent `@id` URIs. This machine-readable graph eliminates entity ambiguity for Google, Bing, and AI grounding parsers.

## How It Works & Why It Matters

Basic SEO plugins emit fragmented schema blocks where every page re-declares the company or author as an anonymous, unlinked node. A structured JSON-LD `@graph` solves this by assigning stable, permanent `@id` references—such as `https://example.com/#organization`, `https://example.com/authors/jane-doe/#person`, and `https://example.com/products/cloud-db/#product`—and linking them cleanly with properties like `publisher`, `author`, `brand`, `offers`, `mentions`, and `about`. Both Google's Knowledge Graph and Bing's entity extraction pipeline (which feeds Copilot and search partners) parse JSON-LD directly to verify pricing, ratings, authorship credentials, and corporate ownership. When JSON-LD strictly mirrors visible on-page HTML facts, it acts as a deterministic verification layer that reduces misattribution and strengthens commercial eligibility.

## Core Concepts

- **Connected `@graph` Architecture:** Nesting related Schema.org nodes inside a single `@graph` array linked via `@id` pointers rather than emitting disconnected scripts. It expresses clear relationships between brand, product, author, and webpage.
- **Persistent `@id` Identifiers:** Unique, permanent URI fragments (e.g., `https://domain.com/#organization`) that identify the exact same entity across every page of your website. They allow crawlers to merge facts cleanly across URLs.
- **Semantic `about` & `mentions` Linking:** Using `about` and `mentions` properties pointing to authoritative Wikidata or Wikipedia URIs to tell machines unambiguously which concepts and standards an article covers. This reinforces topical entity alignment.
- **Schema-to-Visible-DOM Parity:** The strict rule that every price, rating, author name, and specification in JSON-LD must also appear visibly in the rendered HTML. Mismatched or hidden schema triggers spam penalties and trust downgrades.

## Step-by-Step Playbook

1. Define a master `@id` registry for your Organization, Website, Flagship Products, Locations, and Key Authors.
2. Implement a unified `@graph` JSON-LD template in server-rendered HTML connecting `WebPage -> Article/Product -> Author -> Organization`.
3. Populate `sameAs` arrays on Organization and Person nodes with verified external authority profiles (Wikidata, LinkedIn, GitHub, G2, Crunchbase).
4. Add `Offer`, `AggregateRating` (only from genuine visible reviews), and `dateModified` fields on commercial and research pages.
5. Validate every template using Google's Rich Results Test and the Schema.org Validator inside your pre-release QA pipeline.
6. Audit schema parity quarterly whenever pricing, leadership, or product names change.

## Disconnected Schema Snippets vs. Connected Entity Graph

| Attribute | Fragmented Default Schema | Connected JSON-LD `@graph` |
| --- | --- | --- |
| Entity Continuity | Anonymous duplicate nodes on every URL | Single persistent `@id` linked sitewide |
| Author Authority | Plain string `'author': 'Jane Doe'` | Full `Person` node with credentials & `sameAs` |
| Topical Clarity | Relies solely on keyword parsing | Explicit `about`/`mentions` links to canonical entities |
| Maintenance | Prone to drift across plugins | Centralized server-side generator tied to CMS data |

## Real-World Example: Medical SaaS Strengthening Entity Confidence with Connected JSON-LD

A clinical-documentation software platform had conflicting schema emitted by three separate CMS plugins, resulting in duplicate Organization blocks and plain-text author names. Engineering consolidated everything into a single server-rendered `@graph` tying every clinical guide to verified MD/RN `Person` nodes (`sameAs` NPI/LinkedIn) and the canonical `SoftwareApplication` product node. Within 45 days, Google Rich Results errors dropped to zero, brand Knowledge Panel accuracy stabilized, and citations in health-tech Google AI Overviews rose 37%.

```text
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Acme Data Cloud",
      "url": "https://example.com",
      "sameAs": ["https://www.linkedin.com/company/acmedatacloud", "https://github.com/acmedatacloud"]
    },
    {
      "@type": "Person",
      "@id": "https://example.com/team/sara-khan/#person",
      "name": "Sara Khan",
      "jobTitle": "Principal Systems Architect",
      "worksFor": {"@id": "https://example.com/#organization"},
      "sameAs": ["https://www.linkedin.com/in/sarakhan-arch"]
    },
    {
      "@type": "TechArticle",
      "headline": "2026 Vector Index Latency Benchmarks",
      "dateModified": "2026-08-10",
      "author": {"@id": "https://example.com/team/sara-khan/#person"},
      "publisher": {"@id": "https://example.com/#organization"}
    }
  ]
}
```

## Common Mistakes to Avoid

- Running multiple SEO plugins that emit competing, contradictory `Organization` or `Product` blocks on the same page.
- Injecting JSON-LD only via client-side Google Tag Manager, which non-JS AI crawlers never execute.
- Putting fake or unverified `AggregateRating` scores in schema without visible on-page reviews.
- Forgetting to update `Offer.price` or `dateModified` in JSON-LD when the visible page updates.

## Action Checklist

- [ ] Every page emits one clean, server-rendered JSON-LD `@graph` with zero syntax errors.
- [ ] Organization, Product, and Author nodes share persistent `@id` URIs sitewide.
- [ ] All `sameAs` links resolve to active, verified external profiles.
- [ ] Schema prices, dates, and ratings match visible HTML text 100%.
- [ ] Automated CI checks validate JSON-LD before production deploys.

## Key Metrics to Track

- Valid JSON-LD Coverage across Priority Templates (%)
- Schema Validation Error & Warning Count (target 0)
- Entity Recognition & Knowledge Graph Confidence Score
- Rich Result & AI Overview Eligibility Rate (%)
