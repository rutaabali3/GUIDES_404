# Chunk-Friendly Headings & Semantic Triples

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 03 · Content Engineering for LLMs

## Overview

RAG systems split webpages into small token windows before ranking them, meaning structure directly determines retrieval accuracy. Writing descriptive, hierarchy-clean headings and explicit Subject-Predicate-Object semantic triples ensures every extracted chunk stays accurate and self-contained.

## How It Works & Why It Matters

Most modern retrieval pipelines segment HTML documents using DOM-aware chunkers (splitting at H2/H3 boundaries) or fixed token windows (typically 256 to 512 tokens with slight overlap). If a heading is clever but vague ('The Secret Sauce') or if the paragraph underneath opens with ambiguous pronouns ('It solves this by doing that'), the isolated chunk loses both its topic anchor and its entity reference, tanking its vector similarity and reranker score. By contrast, pairing explicit headings ('How Stripe Radar Prevents Card Testing Attacks') with clean Subject-Predicate-Object triples ('Stripe Radar uses machine learning models trained on global network data to block card-testing bursts in under 100 milliseconds') gives embeddings and cross-encoders unmistakable semantic clarity. Strict H1 -> H2 -> H3 nesting, short 2-to-4-sentence paragraphs, and explicit entity repetition at section boundaries make pages dramatically easier for LLMs to retrieve and cite.

## Core Concepts

- **DOM-Aware Chunking:** Splitting webpages along semantic HTML landmarks (`<h1>`–`<h3>`, `<section>`, `<table>`, `<ul>`) so each chunk represents one coherent subtopic. Clean heading hierarchy prevents unrelated ideas from bleeding into the same vector.
- **Semantic Triple (Subject-Predicate-Object):** A clear grammatical statement linking a named entity (Subject), a relationship or action (Predicate), and a concrete value or entity (Object). LLMs extract and verify triples with far higher precision than metaphorical prose.
- **Context Independence:** The quality of a paragraph or bullet being completely understandable if read in isolation without the rest of the page. Context-independent chunks win far more retrieval slots.
- **Heading-to-Lead Alignment:** Placing the direct answer to an H2/H3 heading in the very first sentence beneath it. This maximizes relevance scoring when chunkers prepend the heading to its opening paragraph.

## Step-by-Step Playbook

1. Audit heading hierarchy across priority templates to enforce one H1 per page and logical H2 -> H3 nesting with zero skipped levels.
2. Replace clever, metaphorical, or one-word headings ('Overview', 'Benefits', 'The Magic') with explicit entity-and-topic headings ('Acme CRM Salesforce Sync Limits').
3. Start every major section with a 1-to-2-sentence semantic triple that directly answers or defines the heading.
4. Keep paragraphs under 75 words (2 to 4 sentences) so each fits cleanly inside a single 256-token retrieval chunk.
5. Restate the primary product or concept name in the opening sentence of each new H2 section instead of relying on pronouns carried over from earlier sections.
6. Test your page through an HTML-to-Markdown chunking script to verify that every resulting 300-token chunk makes complete sense on its own.

## Poorly Chunked Copy vs. Chunk-Friendly Architecture

| Structural Element | Breaks During Chunking | Survives Chunking Cleanly |
| --- | --- | --- |
| H2 Heading | 'Why It Matters' | 'How PostgreSQL pgvector Indexes HNSW Embeddings' |
| First Sentence | 'As mentioned above, this speeds things up.' | 'pgvector HNSW indexes accelerate approximate nearest-neighbor queries with sub-10 ms latency.' |
| Paragraph Length | 280-word multi-topic wall of text | 55-word focused paragraph covering one sub-fact |
| List Items | 1-word fragments without context | Bold lead-in + complete factual explanation |

## Real-World Example: Technical Knowledge Base Doubling Passage Retrieval Rate

A cloud identity provider had 140 help-center articles written with generic headings like 'Setup', 'Notes', and 'Troubleshooting', causing RAG chunkers to confuse SAML, OIDC, and SCIM instructions. The docs team renamed headings to include the exact protocol and product name (e.g., 'Configure Okta SAML 2.0 Assertion Attributes in VaultID') and rewrote section leads as explicit semantic triples. Within 35 days, Claude Search and Perplexity citations on identity-configuration prompts rose 2.1x, and hallucinated cross-protocol steps dropped from 34% to 6%.

```text
# Python check: preview how a webpage splits into ~300-word H2/H3 chunks
from bs4 import BeautifulSoup
def preview_chunks(html_str):
    soup = BeautifulSoup(html_str, 'html.parser')
    chunks = []
    for h in soup.find_all(['h2', 'h3']):
        body = []
        for sib in h.find_next_siblings():
            if sib.name in ['h2', 'h3']: break
            body.append(sib.get_text(' ', strip=True))
        text = f"{h.get_text(strip=True)}: {' '.join(body)}"
        chunks.append((h.name, len(text.split()), text[:180]))
    return chunks
```

## Common Mistakes to Avoid

- Using `<div>` or `<p class='big-title'>` styling instead of native `<h2>` and `<h3>` tags, breaking DOM-aware chunking.
- Starting sections with backward references ('As we saw earlier...', 'This approach...') that become meaningless in isolation.
- Packing four distinct subtopics into a single 500-word paragraph with no subheadings.
- Stuffing awkward repetitive brand names into every sentence instead of natural subject clarity once per section.

## Action Checklist

- [ ] Every page has a clean H1 -> H2 -> H3 hierarchy with no decorative heading tags.
- [ ] H2 and H3 headings explicitly name the entity and subtopic.
- [ ] Opening sentences beneath headings state clear Subject-Predicate-Object facts.
- [ ] Paragraphs stay concise (typically 40–75 words) and cover one distinct idea.
- [ ] No critical section relies on ambiguous pronouns to identify the product or subject.

## Key Metrics to Track

- Chunk Self-Containment QA Pass Rate (%)
- Citation Share on Specific Feature/How-To Prompts
- Answer Accuracy Rate (absence of merged/confused features)
- Organic & AI-Referred Time on Page / Engagement Rate
