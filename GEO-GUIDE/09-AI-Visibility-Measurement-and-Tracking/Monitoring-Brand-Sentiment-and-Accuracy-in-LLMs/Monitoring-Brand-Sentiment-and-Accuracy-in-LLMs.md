# Monitoring Brand Sentiment & Accuracy in LLMs

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 09 · AI Visibility Measurement & Tracking

## Overview

Being mentioned in an AI answer hurts rather than helps if the model describes your pricing inaccurately, lists resolved bugs as current weaknesses, or frames your product negatively. Structured sentiment and factual-accuracy auditing ensures high visibility translates into buyer trust.

## How It Works & Why It Matters

High Share of Model paired with negative sentiment or factual errors is a silent conversion killer: buyers researching a vendor in ChatGPT or Perplexity rarely click through to fact-check a warning like 'Known for hidden enterprise fees and lack of SOC 2'. A rigorous LLM reputation audit evaluates two distinct dimensions across brand-due-diligence prompts ('Is [Brand] good?', '[Brand] pros and cons', '[Brand] pricing and limits', '[Brand] vs [Competitor]'): (1) **Factual Accuracy**—checked deterministically against a canonical Brand Fact Sheet (current price, supported integrations, compliance certs, HQ, product scope); and (2) **Sentiment & Framing**—classified as Positive, Balanced/Objective, Cautious, or Negative, alongside the exact cited sources fueling any criticism. Tracking accuracy and sentiment quarterly reveals exactly which stale pages, review themes, or forum threads need remediation.

## Core Concepts

- **Canonical Brand Fact Sheet:** A master checklist of 15 to 25 verifiable ground-truth facts (pricing tiers, SLAs, certifications, core differentiators, retired plans) used to grade LLM responses objectively as Pass, Partial, or Hallucinated.
- **Sentiment Polarity & Framing:** Measuring whether AI answers recommend your brand enthusiastically, present balanced trade-offs, or emphasize warnings and limitations. Balanced-positive framing converts best with skeptical B2B buyers.
- **Hallucination Severity Taxonomy:** Categorizing errors into Critical (wrong compliance/security, false pricing, brand conflation), Moderate (missing new flagship feature), and Minor (old employee count or founding detail) to prioritize fixes.
- **Source-to-Sentiment Attribution:** Mapping every recurring negative bullet point in AI answers back to the exact G2 review, Reddit thread, or outdated blog post that originated it so teams fix the source rather than guessing.

## Step-by-Step Playbook

1. Compile a 20-item Canonical Brand Fact Sheet approved by Product Marketing, Legal, and Security.
2. Run 20 brand-due-diligence prompts ('Is [Brand] reliable?', '[Brand] pricing', '[Brand] pros and cons', '[Brand] security compliance', '[Brand] vs [Top 3 Rivals]') across ChatGPT Search, Perplexity, Google AI Mode, Gemini, and Claude.
3. Score every response against your Fact Sheet (Accurate / Outdated / Hallucinated) and tag overall sentiment (Positive / Balanced / Negative).
4. Extract the exact cited URL behind every inaccurate or negative claim and classify it as First-Party Stale, Third-Party Outdated, or Genuine Product Criticism.
5. Remediate first-party stale pages immediately, pitch corrections to outdated third-party guides, and route genuine recurring product complaints to Product & Customer Success.
6. Re-audit quarterly and track Accuracy Rate and Net Positive Sentiment alongside Share of Model.

## LLM Brand Accuracy & Sentiment Grading Rubric

| Audit Dimension | Target Benchmark | Action Trigger |
| --- | --- | --- |
| Critical Fact Accuracy (Price, Security, Scope) | >= 95% pass across 4 engines | Any failure triggers P1 Triage SOP |
| Brand Sentiment Polarity | >= 75% Positive or Balanced-Positive | Negative framing >15% triggers review/PR sprint |
| Entity Disambiguation | 100% zero namesake conflation | Any conflation triggers Entity Home & `sameAs` audit |
| Feature Freshness | Major launches reflected within 30 days | Lag >30 days triggers IndexNow & roundup outreach |

## Real-World Example: Quarterly Accuracy Audit Uncovering Outdated Compliance Warnings

A European HR-tech platform scored 51% Share of Model in its category, yet sales conversion from AI referrals lagged. A structured accuracy and sentiment audit revealed that 3 of 4 AI engines still claimed the product lacked EU data residency and HIPAA support—pulled from a 2023 blog post and an outdated Capterra profile—pushing sentiment to 42% cautious/negative. Updating the Capterra profile, publishing a clean `/security` data-residency table, and redirecting the 2023 post lifted factual accuracy from 64% to 96% and positive/balanced sentiment to 88% in 6 weeks.

```text
# LLM-as-a-judge evaluation prompt for automated factual accuracy & sentiment scoring
JUDGE_PROMPT = '''
Compare the AI_RESPONSE below against the CANONICAL_FACTS.
Return strict JSON with:
- fact_accuracy_score (0-100)
- factual_errors: list of {claim, canonical_truth, severity: critical|moderate|minor}
- sentiment: positive | balanced | cautious | negative
- recurring_cons: list of negative themes mentioned
CANONICAL_FACTS: {facts}
AI_RESPONSE: {response}
'''
```

## Common Mistakes to Avoid

- Celebrating rising Share of Model while ignoring that AI assistants are citing your brand as an example of 'expensive or outdated legacy software'.
- Trying to suppress legitimate product weaknesses with marketing fluff instead of addressing real customer feedback and replying transparently on review sites.
- Auditing sentiment subjectively ('looks okay to me') rather than scoring against a documented Canonical Fact Sheet.
- Running brand-accuracy audits only once a year instead of after every major pricing, packaging, or rebrand change.

## Action Checklist

- [ ] 20-item Canonical Brand Fact Sheet is documented and kept current.
- [ ] Brand due-diligence prompts are audited quarterly across all 4 major AI engines.
- [ ] Every factual error is traced to its exact cited source URL and severity tier.
- [ ] Sentiment polarity is tracked alongside Share of Model on executive dashboards.
- [ ] Product and support teams receive quarterly digests of recurring AI-cited cons.

## Key Metrics to Track

- Canonical Brand Fact Accuracy Rate (%)
- Critical Hallucination Count (target 0)
- Positive & Balanced Brand Sentiment Share (%)
- Resolution Rate of Outdated Negative Claims (%)
