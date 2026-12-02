# How LLMs Retrieve, Ground & Cite Sources

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 01 · GEO Fundamentals & RAG

## Overview

Generative search engines combine large language models with real-time web retrieval to produce grounded, cited answers. Instead of ranking ten blue links, they fetch candidate passages, evaluate factual corroboration, and attach inline citations to claims supported by retrieved evidence.

## How It Works & Why It Matters

When a user submits a prompt that requires current or specialized knowledge, the orchestration layer triggers a Retrieval-Augmented Generation (RAG) pipeline rather than relying solely on parametric model weights. First, the system queries one or more search indexes (such as Google Search, Bing, or a proprietary index built by OAI-SearchBot or PerplexityBot) to pull candidate URLs and extract clean text chunks. Next, a hybrid ranker scores those chunks using both lexical matching (BM25) and dense vector similarity, often followed by a cross-encoder reranker that filters for direct answerability and authority. Finally, the LLM synthesizes a response conditioned strictly on the top retrieved context window, attaching citation tokens only to passages that directly substantiate specific claims. If your page is blocked, JS-locked, buried in fluff, or lacks verifiable statements, it is dropped before generation even begins.

## Core Concepts

- **Retrieval-Augmented Generation (RAG):** An architecture that injects externally retrieved web passages into an LLM's context window at inference time. It reduces hallucinations and enables up-to-date citations without retraining the base model.
- **Grounding & Attribution:** The verification step that binds each generated claim to a specific retrieved source passage. Claims that cannot be traced to retrieved chunks are either suppressed or left uncited.
- **Passage Chunking:** The process of splitting a webpage into discrete 150-to-500-token segments for vector indexing and reranking. Self-contained paragraphs under descriptive headings survive chunking far better than sprawling essays.
- **Cross-Encoder Reranking:** A high-precision second-stage model that jointly scores the user query and each candidate chunk to decide which 5 to 15 passages enter the final prompt. Relevance, clarity, and information density determine survival here.

## Step-by-Step Playbook

1. Audit server-side HTML output on priority landing pages to verify that core claims, tables, and specifications render without client-side JavaScript.
2. Confirm robots.txt and WAF rules permit AI search crawlers (Googlebot, Bingbot, OAI-SearchBot, PerplexityBot, Claude-SearchBot) to fetch indexable pages.
3. Structure every major section with a descriptive H2/H3 heading followed immediately by a 40-to-70-word direct, fact-dense answer paragraph.
4. Include explicit entities, numbers, dates, and source attributions inside each chunk so passages remain meaningful when extracted out of context.
5. Test 20 high-intent prompts across ChatGPT Search, Perplexity, Google AI Mode, and Claude Search to log which URLs are retrieved versus cited.
6. Compare cited competitor passages against your uncited pages to identify missing specs, fresher dates, or clearer structural formatting.

## RAG Pipeline Stages & Optimization Levers

| Pipeline Stage | What the Engine Evaluates | Primary GEO Lever |
| --- | --- | --- |
| 1. Crawl & Index | HTTP 200 status, SSR HTML, crawl permissions | Allow search bots, SSR content, XML sitemaps, IndexNow |
| 2. Candidate Retrieval | Lexical + semantic match to sub-queries | Entity-rich headings, complete topical coverage |
| 3. Passage Reranking | Direct answerability, clarity, authority | Self-contained chunks, original data, clean tables |
| 4. Grounded Citation | Claim-to-evidence alignment and consensus | Verifiable stats, canonical brand facts, off-site corroboration |

## Real-World Example: B2B Cloud Security Docs Re-Engineered for RAG Retrieval

A cloud security vendor noticed its SOC 2 compliance guide ranked #4 in Google Search but earned 0% citations across Perplexity and ChatGPT Search. Inspecting the rendered DOM revealed that its pricing tiers and compliance matrix loaded via a React widget, while the body prose buried key facts inside 400-word narrative paragraphs. After moving the matrix into static HTML tables and adding concise, entity-explicit H2 summary blocks, the page appeared as a cited source in 38% of tracked compliance prompts within 28 days, driving a 64% increase in AI-referred demo signups.

```text
# Inspect what a non-JS RAG fetcher actually sees on your page
curl -sL -A 'OAI-SearchBot/1.0' https://example.com/soc2-guide \
  | python3 -c "import sys, bs4; soup=bs4.BeautifulSoup(sys.stdin.read(),'html.parser'); [t.decompose() for t in soup(['script','style','nav','footer'])]; print('\n'.join(l.strip() for l in soup.get_text('\n').splitlines() if l.strip())[:2500])"
```

## Common Mistakes to Avoid

- Assuming high traditional Google rankings automatically guarantee inline citations inside generative answers.
- Hiding product specs, pricing, or comparison tables inside client-side JavaScript tabs, accordions, or unindexed PDFs.
- Writing pronoun-heavy paragraphs ('It helps teams do this faster') that lose all entity context once chunked.
- Blocking OAI-SearchBot or PerplexityBot in Cloudflare WAF rules while intending only to block training crawlers.

## Action Checklist

- [ ] Core answer content and data tables appear in raw curl HTML without JavaScript execution.
- [ ] AI search crawlers receive HTTP 200 responses with low latency (<800 ms TTFB).
- [ ] Every H2 section opens with a self-contained, entity-explicit summary block.
- [ ] Key factual claims include specific figures, timeframes, and verifiable attributions.
- [ ] Priority prompts are logged monthly to separate retrieval presence from inline citation share.

## Key Metrics to Track

- Citation Share (% of tracked prompts citing your domain)
- Retrieval-to-Citation Conversion Rate
- AI Search Bot Crawl Success Rate (HTTP 200 %)
- AI-Referred Assisted Conversions (GA4)
