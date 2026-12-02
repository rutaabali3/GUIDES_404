# AI Citations & Entity SEO

> **Pillar:** 10 · AI SEO & GEO  
> **Phase:** Specialized & Modern Search

## Overview

Entity SEO focuses on clearly defining who you are, what you offer, and how you connect to known concepts in Google's Knowledge Graph and LLM knowledge bases—rather than just matching keyword strings. Strong entity clarity boosts both traditional authority and AI citation accuracy.

## Core Concepts

- **Entity:** A distinct, uniquely identifiable person, brand, product, place, or concept (e.g., 'Stripe' the payment company vs. 'stripe' the pattern).
- **Entity Home:** Your official About page or homepage acting as the single canonical source of truth for your brand facts.
- **Structured Entity Graph:** Linking Organization, Person (founders/authors), and Product schemas via @id and sameAs links to Wikidata, LinkedIn, Crunchbase, and social profiles.
- **Semantic Triples:** Writing crisp Subject–Predicate–Object facts ('Brand X integrates natively with Shopify') that machines extract cleanly.

## Step-by-Step Playbook

1. Establish a clear 'Entity Home' (About page) stating exact founding year, founders, headquarters, core products, and official links.
2. Deploy connected Organization + Person + Product JSON-LD schema with accurate @id and sameAs links.
3. Ensure identical brand facts (name, tagline, category, founders) across LinkedIn, Crunchbase, GitHub, Wikidata (if eligible), and press bios.
4. Write clear, unambiguous definitions and factual claims on key pages so machines never confuse your brand with similarly named entities.
5. Build topical clusters that reinforce your brand's core entity associations.

## Real-World Example: Connecting Your Brand Entity via sameAs

A fintech startup shared its name with a common English word. Adding clean Organization JSON-LD with sameAs links to Crunchbase, LinkedIn, and press profiles helped Google build a Knowledge Panel and stopped AI assistants from confusing it with other brands.

```text
"@type": "Organization",
"name": "Acme Analytics",
"url": "https://acmeanalytics.com",
"sameAs": [
  "https://www.linkedin.com/company/acme-analytics",
  "https://www.crunchbase.com/organization/acme-analytics"
]
```

## Common Mistakes to Avoid

- Leaving conflicting descriptions, old company names, or broken social links across Crunchbase and LinkedIn.
- Creating promotional Wikipedia pages that violate notability rules and get deleted.
- Using vague marketing slogans instead of plain factual statements on the About page.

## Action Checklist

- [ ] Clear factual About page (Entity Home) published.
- [ ] Organization & Author JSON-LD connected with valid sameAs links.
- [ ] Brand facts consistent across Crunchbase, LinkedIn, and directories.
- [ ] Knowledge Panel and AI brand descriptions audited quarterly.

## Key Metrics to Track

- Knowledge Panel Ownership
- AI Brand Fact Accuracy (%)
- Branded Search Impressions
