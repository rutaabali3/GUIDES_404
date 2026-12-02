# ClaimReview, Fact-Check & Dataset Schema

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 03 · Structured Data for Answers

## Overview

High-trust answers rely on verifiable evidence, and Schema.org provides specialized markup for fact-checking (`ClaimReview`) and structured public data (`Dataset`). Used strictly where eligible, these schemas signal journalistic rigor and make proprietary research discoverable in Google Fact Check Explorer, Dataset Search, and answer-verification pipelines.

## How It Works & Why It Matters

Answer engines face severe reputational risk when surfacing false statistics or viral myths, so they weight corroborated evidence and structured primary data heavily. `ClaimReview` schema allows dedicated fact-checking organizations to annotate a specific public claim, who made it, and a transparent verdict (`ratingValue` / `alternateName`), feeding Google's Fact Check Explorer and eligible SERP callouts. Separately, `Dataset` schema exposes original surveys, benchmark CSVs, and research repositories to Google Dataset Search and data-aware answer engines, turning proprietary studies into canonical citation sources. Naive misuse—such as slapping `ClaimReview` onto a brand's marketing 'myth vs. fact' blog post about its own product—violates policy and gets ignored; strict editorial independence and downloadable, well-documented data are mandatory.

## Core Concepts

- **ClaimReview Schema:** Structured markup for independent fact-check articles evaluating a specific public claim made by a named third party. Requires `claimReviewed`, `itemReviewed` (claim author/appearance), and `reviewRating`.
- **Fact-Check Eligibility Policy:** Google's requirement that `ClaimReview` publishers maintain transparent sourcing, non-partisan correction policies, and never use `ClaimReview` to fact-check their own brand or run promotional 'myth-busting' ads.
- **Dataset Schema:** JSON-LD describing a downloadable or accessible body of structured data—including `name`, `description`, `creator`, `temporalCoverage`, `license`, and `distribution` (`DataDownload`). Indexes original research in Google Dataset Search.
- **Primary-Source Grounding:** Publishing original, dated statistics with explicit methodology and downloadable CSV/JSON tables so answer engines cite your study as the canonical source rather than secondary aggregators.

## Step-by-Step Playbook

1. Determine eligibility first: apply `ClaimReview` only to genuinely independent, non-promotional fact-check pages that cite primary evidence.
2. For every eligible fact check, ensure one single claim is evaluated per `ClaimReview` block with concise `claimReviewed` text (under 75 characters) and a clear `alternateName` rating ('False', 'Mostly True').
3. For original industry benchmarks, pricing indices, or public research studies, publish the underlying anonymized data table as a clean CSV/JSON download on a dedicated landing page.
4. Add complete `Dataset` JSON-LD specifying `name`, `description` (50–5,000 chars), `creator`, `datePublished`, `license` URL, `variableMeasured`, and `distribution` (`contentUrl` + `encodingFormat`).
5. Validate both `ClaimReview` and `Dataset` markup in Google's Rich Results Test and verify indexing in Google Dataset Search (`datasetsearch.research.google.com`).
6. Update `dateModified` and `temporalCoverage` whenever new annual or quarterly benchmark waves are released so answer engines prioritize your freshest numbers.

## ClaimReview vs. Dataset Schema Use Cases

| Dimension | ClaimReview Schema | Dataset Schema |
| --- | --- | --- |
| Eligible content | Independent third-party fact checks | Original research, CSV/JSON benchmarks |
| Discovery surface | Fact Check Explorer & SERP badges | Google Dataset Search & citation engines |
| Disqualifying misuse | Brand 'myth vs fact' sales copy | Empty blog post with no actual data file |
| Key trust fields | claimReviewed, itemReviewed, reviewRating | creator, license, temporalCoverage, distribution |

## Real-World Example: HR Research Firm Indexes Annual Salary Benchmark via Dataset Schema

A compensation analytics company published an annual remote-engineering salary report solely as a gated PDF, earning almost zero direct-answer citations while aggregators quoted outdated 2023 numbers. They released a public summary page with an interactive HTML table, a downloadable CC-BY-4.0 CSV summary, and valid `Dataset` JSON-LD detailing sample size (14,200 roles) and 2026 coverage. Within 60 days, the dataset indexed in Google Dataset Search, won 9 Featured Snippets for role-salary queries, and earned 41 editorial backlinks from tech journalists.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "2026 Global Remote Software Engineer Compensation Benchmark",
  "description": "Anonymized median base salary and equity ranges across 14,200 verified remote software engineering roles segmented by seniority and region.",
  "creator": {
    "@type": "Organization",
    "name": "Acme Compensation Research",
    "url": "https://example.com"
  },
  "temporalCoverage": "2026-01-01/2026-12-31",
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "variableMeasured": ["Median Base Salary USD", "Seniority Level", "Region"],
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "text/csv",
      "contentUrl": "https://example.com/data/2026-remote-eng-salaries.csv"
    }
  ]
}
</script>
```

## Common Mistakes to Avoid

- Applying `ClaimReview` to self-serving product comparison pages or marketing 'myths about our industry' posts.
- Adding `Dataset` JSON-LD to a page that only contains a prose article and no actual structured data table or downloadable file.
- Omitting `license` or `temporalCoverage` in `Dataset` schema, which lowers reuse confidence for researchers and answer engines.
- Using ambiguous rating scales in `ClaimReview` without a clear human-readable `alternateName` verdict.

## Action Checklist

- [ ] `ClaimReview` is restricted exclusively to independent fact checks with transparent primary citations.
- [ ] `Dataset` pages include real downloadable data (`CSV`, `JSON`, or `XML`) or a public structured table.
- [ ] All `Dataset` JSON-LD includes `creator`, `license`, `temporalCoverage`, and `distribution`.
- [ ] Markup passes Google Rich Results Test with zero critical errors.
- [ ] Published datasets are verified live in Google Dataset Search within 2–4 weeks.

## Key Metrics to Track

- Datasets Indexed in Google Dataset Search
- Direct-Answer Citations for Original Statistics
- Editorial Backlinks Earned by Data Landing Pages
- Fact Check Explorer Inclusion Rate (Eligible Publishers)
