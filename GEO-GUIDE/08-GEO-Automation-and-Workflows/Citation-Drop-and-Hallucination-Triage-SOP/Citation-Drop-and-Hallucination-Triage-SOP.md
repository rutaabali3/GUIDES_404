# Citation-Drop & Hallucination Triage SOP

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 08 · GEO Automation & Workflows

## Overview

When a core citation vanishes or an AI assistant starts quoting wrong pricing, security flaws, or retired features, teams need a repeatable root-cause triage workflow instead of guessing. A clear 4-step SOP isolates whether the fault lies in technical crawling, stale on-site facts, third-party sources, or parametric training lag.

## How It Works & Why It Matters

Reacting blindly to a dropped citation or brand hallucination—such as rewriting a healthy landing page when the real culprit is a Cloudflare 403 block or an outdated 2023 G2 listing—wastes weeks. A disciplined triage SOP follows a strict diagnostic order: (1) **Verify reproducibility** across 3 runs to rule out single-run stochastic noise; (2) **Inspect cited sources** in the erroneous answer to see *which exact URL* fed the wrong claim (your own legacy page, a third-party roundup, or ungrounded parametric memory); (3) **Check technical access** (HTTP 200 for search bots, SSR HTML completeness, Bing/Google indexation); and (4) **Execute targeted remediation** (fix WAF/SSR, update or redirect stale on-site pages + ping IndexNow, pitch third-party corrections, or publish a canonical FAQ/Entity Home clarification) followed by a 14-day verification re-test.

## Core Concepts

- **Root-Cause Source Attribution:** Tracing every hallucinated claim back to its exact origin: (A) stale first-party URL, (B) inaccurate third-party roundup/review, (C) blocked/unindexed canonical page, or (D) ungrounded parametric weights. Each origin requires a different fix.
- **Severity Tiering (P1 vs. P2):** Classifying harmful factual errors (wrong pricing, false security/compliance claims, legal misstatements) as P1 urgent incidents (<48h fix) while treating normal ranking fluctuations as P2 monthly sprint items.
- **IndexNow & Crawl Acceleration Loop:** Pushing remediated canonical URLs immediately via IndexNow (for Bing/Copilot/ChatGPT Search) and GSC URL Inspection (for Google AIO/Gemini) so live RAG engines replace bad cached passages quickly.
- **Closed-Loop Verification Re-Test:** Re-running the exact triggering prompts 7, 14, and 30 days after remediation to confirm the hallucination or citation drop is actually resolved before closing the incident ticket.

## Step-by-Step Playbook

1. Confirm the incident: run the triggering prompt 3 times in the affected AI engine(s) and archive the exact response text and every cited source URL.
2. Diagnose Technical Access first: verify your canonical target page returns HTTP 200 to `Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, and `PerplexityBot` with full SSR HTML.
3. Inspect Cited Sources for Contradictions: check whether the AI cited an old blog post on your own site (fix/redirect it) or an outdated third-party guide/review (log for outreach).
4. Publish or sharpen a canonical clarification block on your primary `/pricing`, `/security`, or `/about` page using an explicit dated semantic triple that directly refutes the stale claim.
5. Trigger immediate re-indexing via IndexNow API, updated XML sitemap `lastmod`, and Google Search Console URL Inspection.
6. Re-run the 3-pass prompt test at Day 7, Day 14, and Day 30, documenting resolution time and root cause in your GEO incident log.

## Hallucination & Citation-Drop Root-Cause Matrix

| Observed Symptom | Most Likely Root Cause | Immediate Remediation |
| --- | --- | --- |
| Domain vanished across all prompts on 1 engine | WAF 403/429 block or robots.txt error | Inspect edge logs & restore verified bot access |
| AI quotes retired price or old feature | Forgotten legacy blog/help post still indexed | Update/301 legacy URL + ping IndexNow |
| AI cites wrong competitor spec or negative con | Outdated G2/roundup or unanswered forum thread | Update G2, reply publicly, pitch editor correction |
| Competitor replaced your citation on 1 topic | Rival published fresher data or cleaner table | Upgrade info gain, 2026 benchmarks & HTML tables |

## Real-World Example: 48-Hour Triage Fixing a False 'No SOC 2' AI Claim

A sales rep flagged that Perplexity and ChatGPT Search told a healthcare prospect the vendor 'did not hold SOC 2 Type II certification'. Following the triage SOP, the GEO lead traced the claim to a forgotten 2023 changelog post stating 'SOC 2 Type II in progress' while the new `/security` page was accidentally blocked by a misconfigured `noindex` tag after a redesign. Removing `noindex`, updating the 2023 post with a dated completion note linking to `/security`, and pinging IndexNow flipped 100% of compliance prompts to the accurate SOC 2 Type II status within 9 days.

```text
# Standardized GEO Incident Triage Ticket Template (Markdown)
## GEO Incident: [P1/P2] [Short Title]
- **Affected Engines:** ChatGPT Search / Perplexity / Google AIO / Claude
- **Trigger Prompt(s):** "..."
- **3-Pass Reproducibility:** [X/3 runs]
- **Cited Source(s) Causing Issue:** [URL 1, URL 2, or None (Parametric)]
- **Technical Check:** [HTTP 200? SSR OK? Indexed in Google/Bing?]
- **Fix Executed:** [WAF / On-Site Update / 301 / IndexNow / 3P Outreach]
- **Verification Re-Test (Day 7 / 14 / 30):** [Pending / Resolved]
```

## Common Mistakes to Avoid

- Panicking and rewriting a canonical page before checking server logs for a WAF 403 block or `noindex` regression.
- Trying to 'report a bug' to OpenAI or Google instead of fixing the stale indexed webpage feeding the RAG pipeline.
- Closing a triage ticket the day the page is edited without verifying 14 days later that AI answers actually updated.
- Ignoring sales and customer-support teams, who are usually the first to hear real buyer-facing AI hallucinations.

## Action Checklist

- [ ] Clear Slack channel or intake form lets sales and support report AI hallucinations.
- [ ] Every reported issue is verified across 3 runs with cited URLs archived.
- [ ] Technical crawlability (HTTP 200, SSR, indexation) is checked before any copy rewrite.
- [ ] Remediated URLs are pushed immediately via IndexNow and sitemap updates.
- [ ] Day 7, 14, and 30 verification re-tests confirm resolution before ticket closure.

## Key Metrics to Track

- Mean Time to Resolve (MTTR) P1 Brand Hallucinations (days)
- Percentage of Incidents Root-Caused to First-Party vs. Third-Party Sources
- Citation Recovery Rate within 30 Days (%)
- Sales-Reported AI Misinformation Ticket Volume
