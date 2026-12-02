# Entity Homes & Canonical Brand Facts

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 04 · Entity Authority & Off-Site Consensus

## Overview

An Entity Home is the single authoritative page on your own domain (typically `/about` or your homepage) that definitively states who you are, what you do, and links out to every verified external profile. A clear Entity Home anchors both search Knowledge Graphs and LLM entity disambiguation.

## How It Works & Why It Matters

Search engines and LLMs resolve brand identity by reconciling fragments of information from across the web into a unified entity node—a process called entity resolution. When your homepage, `/about` page, LinkedIn, Crunchbase, GitHub, Wikidata, and press boilerplate describe your company differently, retrieval models lose confidence and either conflate you with a similarly named company or hedge their description. Establishing one unmistakable Entity Home with a crisp factual summary (founding year, headquarters, core category, flagship products, leadership, and customer segment) paired with `Organization` JSON-LD and bidirectional `sameAs` links gives Google's Knowledge Graph, Bing's Satori, and LLM grounding engines a canonical anchor. When external directories point back to that exact Entity Home URL, entity confidence rises sharply across every generative platform.

## Core Concepts

- **Entity Home:** The designated canonical webpage on your own domain that serves as the primary authoritative reference for your brand entity. Search engines use it as the reconciliation hub for all off-site mentions.
- **Entity Disambiguation:** The algorithmic process of distinguishing your brand from identically or similarly named companies, people, or common dictionary words. Explicit category labels and `sameAs` links prevent identity conflation.
- **Bidirectional Reconciliation:** Linking from your Entity Home's `sameAs` schema to trusted external profiles (Wikidata, LinkedIn, Crunchbase, GitHub, G2) while ensuring those profiles link back to your canonical domain. Mutual links validate identity ownership.
- **Canonical Brand Boilerplate:** A concise, consistent 2-to-3-sentence factual description used uniformly across your site, press releases, social bios, and partner directories. Consistency reinforces clear category positioning in both training weights and RAG.

## Step-by-Step Playbook

1. Designate your `/about` page (or homepage with dedicated `#organization` schema) as your official Entity Home.
2. Write a crisp, factual 50-word canonical description at the top of the Entity Home stating exact brand name, category, founding year, headquarters, and core product.
3. Add a structured 'Company Facts' HTML table (Legal Name, Founded, HQ, Category, Flagship Products, Key Certifications, Official Profiles).
4. Implement a comprehensive `Organization` JSON-LD block with a persistent `@id` (`https://example.com/#organization`), `logo`, `founder`, and verified `sameAs` URLs.
5. Audit and synchronize your top 15 external profiles (LinkedIn, Crunchbase, G2, GitHub, YouTube, Wikipedia/Wikidata if notable, Apple/Google Business) so descriptions and URLs match verbatim.
6. Verify entity recognition using Google's Knowledge Graph Search API and brand-identity prompts across ChatGPT, Perplexity, Gemini, and Claude.

## Fragmented Brand Footprint vs. Anchored Entity Home

| Dimension | Fragmented Footprint | Anchored Entity Home |
| --- | --- | --- |
| Brand Description | Different slogans on every directory | Consistent factual category definition everywhere |
| Disambiguation | Confused with namesake brands | Explicit category, HQ, `@id`, and `sameAs` graph |
| Schema Link | Generic or missing Organization JSON-LD | Persistent `@id` referenced across all site pages |
| LLM Confidence | Hedged or inaccurate brand summaries | Accurate, direct brand summaries & category recall |

## Real-World Example: Namesake B2B Startup Resolving Entity Conflation

A logistics API company named 'PulseRoute' was repeatedly confused by LLMs with a consumer fitness app of a similar name. The team built a dedicated `/about` Entity Home with a clear 'Company Facts' table, persistent `Organization` `@id` JSON-LD, and synchronized `sameAs` profiles across LinkedIn, Crunchbase, GitHub, G2, and a newly verified Wikidata item. Within 6 weeks, brand-disambiguation accuracy across ChatGPT, Claude, Gemini, and Perplexity climbed from 35% to 96%.

```text
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://pulseroute.example.com/#organization",
  "name": "PulseRoute",
  "legalName": "PulseRoute Technologies Inc.",
  "url": "https://pulseroute.example.com",
  "foundingDate": "2022",
  "description": "PulseRoute is a B2B freight telemetry and cold-chain routing API platform for enterprise logistics fleets.",
  "sameAs": [
    "https://www.linkedin.com/company/pulseroute",
    "https://github.com/pulseroute",
    "https://www.crunchbase.com/organization/pulseroute",
    "https://www.g2.com/products/pulseroute"
  ]
}
```

## Common Mistakes to Avoid

- Writing poetic taglines ('Empowering tomorrow's velocity') on `/about` instead of plainly stating what your company sells.
- Leaving outdated descriptions on Crunchbase, G2, or LinkedIn after a product pivot or acquisition.
- Creating a Wikidata or Wikipedia page without meeting notability guidelines, which results in swift deletion.
- Using inconsistent brand name variations (with/without 'Inc.', hyphens, or old acronyms) across major profiles.

## Action Checklist

- [ ] One canonical Entity Home URL is designated and linked from the site footer.
- [ ] Canonical 50-word factual description clearly states category and core product.
- [ ] `Organization` JSON-LD uses a stable `@id` and verified `sameAs` links.
- [ ] Top 15 external business, developer, and review profiles match the Entity Home.
- [ ] Brand identity prompts across all major LLMs return accurate, non-conflated summaries.

## Key Metrics to Track

- Brand Identity Accuracy Rate across Major LLMs (%)
- External Profile Consistency Score (top 15 directories)
- Google Knowledge Graph Entity Confidence Score
- Entity Conflation Error Rate (%)
