# Wikidata, Wikipedia & Authoritative Profiles

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 05 · Knowledge Panels & Instant Answers

## Overview

Wikidata, Wikipedia, Crunchbase, LinkedIn, ORCID, and industry registries act as high-trust consensus nodes that answer engines and LLMs consult to verify entity facts. Navigating these platforms ethically—respecting notability rules, conflict-of-interest policies, and verifiable third-party citations—builds durable entity authority without risking account bans or deletion.

## How It Works & Why It Matters

Search engines and AI answer engines treat Wikimedia projects (Wikipedia and Wikidata) and structured registries (Crunchbase, SEC EDGAR, OpenCorporates, ORCID, MusicBrainz, IMDb) as foundational entity reconciliation tables. Naive marketers repeatedly burn their brands by hiring undisclosed paid editors to create promotional Wikipedia articles—resulting in rapid deletion, salted titles, and public COI tags that actually harm brand trust. In 2026, smart entity management recognizes that Wikipedia requires strict independent notability (multiple reliable, secondary, non-press-release news/trade sources), whereas Wikidata has broader structured-data criteria for entities with verifiable external identifiers or public relevance—and vertical registries (G2, Crunchbase, GitHub, Google Scholar, NPI) often provide equally strong machine-readable corroboration. Building genuine third-party press coverage first and maintaining clean, cited external profiles creates an unshakeable corroboration footprint.

## Core Concepts

- **Wikipedia Notability & COI Policy:** Wikipedia's strict requirement that subjects have significant coverage in multiple independent, reliable secondary sources, and that employees or paid editors must disclose conflicts of interest and use Articles for Creation / Talk-page edit requests rather than editing directly.
- **Wikidata Q-ID & Structured Claims:** The machine-readable linked-data sister project to Wikipedia where every entity receives a unique Q-identifier (e.g., `Q95` for Google) storing structured triples (instance of, inception, official website, external IDs) backed by references.
- **Vertical Authority Registries:** Domain-specific databases trusted by search engines for specific entity classes: Crunchbase & SEC EDGAR for companies, ORCID & Google Scholar for researchers, NPI/Healthgrades for doctors, GitHub/npm for software, and IMDb/MusicBrainz for creators.
- **Reference-Backed Statements:** Ensuring every factual claim on Wikidata or third-party databases cites a live, independent URL (official filing, news article, or registry page) so automated bots and editors do not revert the entry.

## Step-by-Step Playbook

1. Audit whether your brand, founders, or flagship products already have entries on Wikipedia, Wikidata, Crunchbase, OpenCorporates, and key vertical registries.
2. Assess Wikipedia notability honestly: do you have 3+ independent, in-depth articles in recognized third-party publications (not paid PR wires or company blogs)? If not, focus on earning press first.
3. Where a legitimate, notable Wikidata item exists (or meets Wikidata's structural-need policy), ensure core properties (`official website` P856, `inception` P571, `headquarters location` P159, `Crunchbase ID` P2088) are accurate and properly referenced.
4. Never edit your own brand's Wikipedia article directly; instead, disclose your affiliation on the article's Talk page using `{{edit COI}}` with neutral wording and secondary citations.
5. Build complete, identical, verified profiles across the 5–8 highest-authority vertical registries in your niche and link them all inside your Entity Home's `sameAs` array.
6. Set up Google Alerts and Wikidata watchlists on your brand's Q-ID and Wikipedia page (if present) to catch vandalism or stale executive/acquisition details immediately.

## Wikipedia vs. Wikidata vs. Vertical Registries

| Platform | Inclusion Threshold | Best AEO Role |
| --- | --- | --- |
| Wikipedia | Strict independent secondary notability | Highest-trust narrative & Knowledge Panel bio |
| Wikidata | Notable entity or structural link need | Machine-readable Q-ID & cross-registry ID hub |
| Crunchbase / Registries | Verified company, author, or product | Fast, controllable structured corroboration |
| Press & Trade Media | Earned editorial coverage | Primary citation proof enabling all three above |

## Real-World Example: Biotech Founder Establishes Author Entity Without Violating COI Rules

A clinical diagnostics company wanted stronger author-entity recognition for its Chief Scientific Officer but lacked enough independent press for a standalone Wikipedia biography. Instead of risking a deleted Wikipedia draft, they completed her ORCID, Google Scholar, PubMed author profile, LinkedIn, and university alumni directory, then linked all five in her on-site `Person` JSON-LD `sameAs` array. Within 90 days, Google assigned her a verified Knowledge Graph ID and began attributing the company's diagnostic explainers to her entity across YMYL Featured Snippets.

```text
// Linking authoritative external entity IDs cleanly in your Entity Home JSON-LD
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Acme Diagnostics Inc.",
  "url": "https://example.com",
  "sameAs": [
    "https://www.wikidata.org/wiki/Q12345678",
    "https://www.crunchbase.com/organization/acme-diagnostics",
    "https://www.linkedin.com/company/acme-diagnostics",
    "https://github.com/acme-diagnostics"
  ]
}
```

## Common Mistakes to Avoid

- Paying black-hat agencies to create undisclosed Wikipedia pages, which routinely results in deletion and permanently blacklisted domains.
- Creating a Wikidata item for a brand-new, non-notable local business with zero third-party references (which Wikidata admins quickly delete).
- Leaving legacy M&A, founder, or headquarters facts outdated on Crunchbase and OpenCorporates while updating only your own website.
- Treating Wikipedia as the only entity signal while ignoring ORCID, GitHub, G2, SEC filings, and official government registries.

## Action Checklist

- [ ] Wikipedia notability was evaluated objectively before considering any submission.
- [ ] Any Wikipedia edits follow full Conflict of Interest disclosure via Talk-page requests.
- [ ] Existing Wikidata statements (if eligible) cite verifiable, live reference URLs.
- [ ] Top 5–8 vertical authority registries are claimed, accurate, and consistent with your Entity Home.
- [ ] All verified external profile URLs are declared in your site's `sameAs` JSON-LD.

## Key Metrics to Track

- Verified Authoritative External Profiles Synced (%)
- Wikidata / Knowledge Graph Attribute Accuracy
- Earned Independent Secondary Press Citations (Quarterly)
- Entity Recognition Rate Across Brand & Executive Queries
