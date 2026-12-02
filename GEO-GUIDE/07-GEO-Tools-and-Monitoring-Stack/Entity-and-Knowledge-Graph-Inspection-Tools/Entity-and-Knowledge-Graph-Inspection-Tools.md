# Entity & Knowledge Graph Inspection Tools

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 07 · GEO Tools & Monitoring Stack

## Overview

Entity inspection tools reveal how search engines and LLMs classify your brand, products, executives, and topical relevance inside structured Knowledge Graphs. Auditing these signals uncovers disambiguation gaps, missing `sameAs` links, and weak entity salience before they limit AI citations.

## How It Works & Why It Matters

Because Google's Knowledge Graph, Wikidata, and NLP entity extractors underpin entity disambiguation across Google AI Overviews, Gemini, and RAG pipelines, inspecting your brand's machine-readable identity is a high-leverage diagnostic step. Using Google's Knowledge Graph Search API, Kalicube Pro, InLinks, Google Cloud Natural Language API (entity salience analysis), Wikidata Query Service, and Schema.org validators, teams can verify whether their brand holds a recognized Knowledge Graph Machine ID (`kgmid`), which category label Google assigns to it, and how strongly key pages score for target entities. When an audit shows no `kgmid`, a wrong industry label, or low entity salience on core commercial pages, you gain an exact roadmap for Entity Home cleanup, `sameAs` reconciliation, and targeted off-site authority building.

## Core Concepts

- **Knowledge Graph Machine ID (`kgmid`):** Google's persistent unique identifier (e.g., `/g/11abc...`) for a recognized real-world entity. Holding an accurate, well-typed `kgmid` strengthens brand disambiguation across Google Search, AI Overviews, and Gemini.
- **Entity Salience Score:** An NLP metric (0.0 to 1.0) measuring how central a specific entity is to a webpage's text. Ensuring your brand and target category rank as the top salient entities prevents topical dilution.
- **Wikidata & Linked Open Data Nodes:** Structured, multilingual entity items (`Q-IDs`) hosted on Wikidata that search engines and AI pipelines frequently ingest as neutral ground truth. Accurate, notable Wikidata entries anchor global entity resolution.
- **Schema Graph Validation:** Automated testing of JSON-LD `@graph` syntax, `@id` linkages, and required/recommended Schema.org properties using Rich Results Test and Schema Markup Validator. Broken JSON-LD silently drops entity declarations.

## Step-by-Step Playbook

1. Query Google's Knowledge Graph Search API for your exact brand name, flagship products, and founder/executive names to check `kgmid` status and confidence scores.
2. Inspect your Wikidata item (if notable and eligible) and Wikipedia references for accurate descriptions, official website URLs, and current corporate ownership.
3. Run your top 15 landing pages through an NLP entity-salience analyzer (Google Cloud NL API or InLinks) to verify your target category and product entities rank at the top.
4. Audit your site's JSON-LD `@graph` via Schema Markup Validator and Screaming Frog structured-data extraction to catch broken `@id` links or duplicate Organization nodes.
5. Cross-check top 15 external entity profiles (LinkedIn, Crunchbase, G2, GitHub, YouTube, Apple/Google Business) for 100% alignment with your Entity Home.
6. Re-run entity confidence checks quarterly to track `kgmid` stability and confidence score growth.

## Core Entity & Knowledge Graph Inspection Stack

| Tool / API | What It Inspects | Actionable Output |
| --- | --- | --- |
| Google Knowledge Graph Search API | `kgmid`, entity types, confidence score, description | Verifies Google entity recognition & disambiguation |
| Google Cloud NL API / InLinks | Page-level entity extraction & salience scores | Pinpoints weak topical/entity focus on landing pages |
| Wikidata Query Service (SPARQL) | Structured Q-ID attributes, aliases, external IDs | Checks open-graph entity accuracy & linked profiles |
| Schema Validator + Screaming Frog | Sitewide JSON-LD `@graph` syntax & `@id` integrity | Catches broken or conflicting structured data |

## Real-World Example: Knowledge Graph Audit Fixing Misclassified Fintech Entity

A B2B treasury platform queried Google's Knowledge Graph Search API and discovered its `kgmid` still listed its 2021 description ('Consumer budgeting app') with a low confidence score of 42. By unifying its `/about` Entity Home, fixing duplicate Organization JSON-LD across 200 pages, updating Crunchbase/LinkedIn/Wikidata references, and earning 6 fintech trade mentions, its Knowledge Graph description updated within 8 weeks and confidence score climbed to 310, coinciding with a 29% lift in Gemini brand-accuracy prompts.

```text
# Query Google Knowledge Graph Search API for brand entity status
import json, urllib.parse, urllib.request
query = urllib.parse.quote('Your Brand Name')
api_key = 'YOUR_GOOGLE_API_KEY'
url = f'https://kgsearch.googleapis.com/v1/entities:search?query={query}&key={api_key}&limit=3'
data = json.loads(urllib.request.urlopen(url, timeout=10).read())
for item in data.get('itemListElement', []):
    r = item['result']
    print(r.get('@id'), r.get('name'), r.get('@type'), 'Score:', item.get('resultScore'))
```

## Common Mistakes to Avoid

- Attempting to spam Wikipedia or Wikidata for a non-notable startup, which violates editorial policy and triggers permanent deletion.
- Checking JSON-LD only on the homepage while ignoring broken or conflicting schema on product and blog templates.
- Obsessing over entity density percentages instead of writing clear, natural prose with explicit subject clarity.
- Forgetting to audit executive and author entities alongside the core corporate Organization entity.

## Action Checklist

- [ ] Brand and flagship products checked in Google Knowledge Graph Search API.
- [ ] Sitewide JSON-LD `@graph` audited with zero syntax errors or duplicate Organization nodes.
- [ ] Top 15 commercial pages verified for strong target-entity salience.
- [ ] Wikidata, LinkedIn, Crunchbase, GitHub, and G2 descriptions match the Entity Home.
- [ ] Quarterly entity-confidence log tracks improvements over time.

## Key Metrics to Track

- Knowledge Graph Confidence Score (`resultScore`)
- Entity Classification Accuracy (correct `@type` & description)
- Sitewide Valid JSON-LD `@graph` Coverage (%)
- Top-3 Entity Salience Alignment on Priority Pages (%)
