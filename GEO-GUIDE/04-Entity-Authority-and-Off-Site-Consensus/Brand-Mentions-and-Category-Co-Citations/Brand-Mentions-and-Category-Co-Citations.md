# Brand Mentions & Category Co-Citations

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 04 · Entity Authority & Off-Site Consensus

## Overview

Unlike classic PageRank, which required clickable hyperlinks, LLMs learn brand-to-category authority from unlinked brand mentions and co-citations alongside established market leaders. Building consistent semantic association between your brand and your target category drives both parametric recall and RAG shortlisting.

## How It Works & Why It Matters

In both pre-training corpora and live RAG retrieval, large language models represent concepts as high-dimensional semantic neighborhoods. When your brand name repeatedly co-occurs in authoritative editorial prose, community threads, and documentation alongside target category phrases ('enterprise observability', 'SOC 2 automation') and established category leaders, the model strengthens the statistical association between your entity and that buying intent. Crucially, an unlinked brand mention in a respected trade publication, Reddit expert thread, or analyst briefing still transfers strong semantic weight—even without an HTML `<a href>` backlink. Monitoring share of brand mentions and co-citation proximity against your top 3 category competitors reveals exactly why an LLM defaults to recommending rivals on open-ended 'best tools for X' prompts.

## Core Concepts

- **Unlinked Brand Mentions:** Plain-text references to your brand across news articles, podcasts, forums, and industry reports without a clickable hyperlink. LLMs ingest plain text directly, making unlinked mentions high-value GEO signals.
- **Category Co-Citation:** Your brand appearing in the same sentence, paragraph, or comparison table as a target category keyword and recognized market leaders. Co-citation teaches models which competitive set you belong to.
- **Semantic Neighborhood:** The cluster of problem statements, use cases, and audience descriptors most frequently associated with your brand across the open web. Shaping this neighborhood controls which prompts trigger your recommendation.
- **Share of Voice (SoV) to Share of Model (SoM):** The empirical correlation between a brand's web-wide editorial mention share and its recommendation frequency inside LLMs. Growing earned category mentions consistently lifts Share of Model.

## Step-by-Step Playbook

1. Define your 5 core category phrases (e.g., 'headless CMS for e-commerce', 'automated SOC 2 compliance') and 3 benchmark category leaders.
2. Audit existing web mentions using brand monitoring tools (Ahrefs Brand Radar, Brand24, Mention, or custom search queries) to measure your current category co-citation share.
3. Identify high-trust industry newsletters, podcasts (with published transcripts), trade blogs, and specialist communities where your category leaders are frequently discussed.
4. Contribute expert commentary, original data quotes, and technical guest breakdowns that naturally pair your brand name with your exact category phrase.
5. Engage transparently in developer and buyer communities (Reddit, Hacker News, Stack Exchange, GitHub) by answering technical questions with verifiable evidence rather than spam.
6. Track monthly changes in web-wide category co-citations alongside Share of Model lifts across ChatGPT, Perplexity, Gemini, and Claude.

## Traditional Link Building vs. GEO Co-Citation Building

| Factor | Traditional Link Building | GEO Co-Citation Strategy |
| --- | --- | --- |
| Hyperlink Required? | Yes (dofollow link is primary goal) | No (plain-text mentions carry full semantic weight) |
| Anchor Focus | Exact or branded anchor text | Proximity to category terms + peer leader entities |
| High-Value Channels | Blogs, guest posts, resource pages | Trade press, podcasts/transcripts, Reddit, GitHub, G2 |
| Primary Payoff | Domain authority & organic rank | Parametric recall & RAG shortlist inclusion |

## Real-World Example: Data Observability Startup Winning Category Co-Citations

A Series A data-quality startup had strong product docs but appeared in only 8% of 'best data observability tools' prompts because web articles rarely mentioned it alongside Monte Carlo or Datadog. Over 90 days, the founders published 4 data-engineering podcast interviews (with clean transcripts), contributed benchmarks to 6 data newsletters, and answered 30 technical threads on r/dataengineering. Category co-citations grew 3.4x, lifting the startup's Share of Model in ChatGPT Search and Perplexity from 8% to 31%.

```text
# Google search operator audit to gauge category co-citation footprint vs. a rival
"YourBrand" ("data observability" OR "data quality") -site:yourdomain.com
"CompetitorBrand" ("data observability" OR "data quality") -site:competitor.com
"YourBrand" "CompetitorBrand" ("vs" OR "alternatives" OR "best") -site:yourdomain.com
```

## Common Mistakes to Avoid

- Dismissing podcast transcripts, trade mentions, or nofollow editorial features because they do not pass traditional PageRank.
- Astroturfing Reddit or forums with fake accounts, which triggers community bans and negative sentiment citations.
- Describing your product with an invented buzzword category ('Autonomous Synergy Fabric') that no buyer ever prompts for.
- Focusing solely on brand-name mentions without pairing the brand with the specific problem or category phrase.

## Action Checklist

- [ ] Target category phrases and top 3 benchmark peers are explicitly defined.
- [ ] Baseline co-citation volume is measured against category leaders.
- [ ] PR, podcast, and community outreach consistently uses canonical category terminology.
- [ ] Podcast appearances and webinars publish crawlable full-text transcripts.
- [ ] Co-citation growth is tracked alongside monthly Share of Model benchmarks.

## Key Metrics to Track

- Net New Category Co-Citations per Month
- Brand-to-Leader Co-Occurrence Ratio
- Share of Model on Non-Branded Category Prompts (%)
- Sentiment Ratio of Earned Brand Mentions
