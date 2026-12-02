# Manual Actions

> **Pillar:** 16 · SEO Penalties & Recovery  
> **Phase:** Measurement, Automation & Growth

## Overview

A Manual Action is an explicit penalty issued by a human Google reviewer when a site violates Google's Spam Policies—causing partial or complete removal from search results. Unlike algorithm updates, Manual Actions appear directly in Google Search Console with a clear explanation and a Reconsideration Request button.

## Core Concepts

- **Sitewide vs. Partial Match:** Sitewide actions affect your entire domain (e.g., Pure Spam); partial actions target a specific subfolder or issue (e.g., Unnatural Links to a section).
- **Common Triggers:** Unnatural paid links, hacked site injections, cloaking, spammy structured data, or scaled pure spam.
- **Reconsideration Request:** A formal review submission in GSC documenting the exact root cause, every cleanup step taken, and how you'll prevent recurrence.
- **Clean Proof Requirement:** Google reviewers expect full cleanup—not half-measures—plus transparent documentation (e.g., disavow + outreach logs).

## Step-by-Step Playbook

1. Check Google Search Console > Security & Manual Actions > Manual Actions immediately whenever traffic collapses overnight.
2. Read the exact violation notice and scope (affected URLs or sitewide) carefully.
3. Fix 100% of the underlying violation across the entire affected scope (remove spam, clean hacked code, fix schema, or remove/disavow paid links).
4. Submit a clear, honest Reconsideration Request detailing what happened, exact fixes completed, and links to supporting evidence.
5. Wait patiently for Google's review response (typically 1–4 weeks) and monitor recovery once revoked.

## Real-World Example: Revoking a Structured Data Manual Action

An e-commerce site received a Manual Action for marking up fake 5-star reviews on category pages. Removing the invalid schema sitewide, validating all templates, and submitting a transparent Reconsideration Request lifted the penalty in 11 days.

```text
Manual Action Flow:
Detect in GSC -> Fix 100% of Issue -> Document Proof -> Submit Reconsideration Request -> Revocation
```

## Common Mistakes to Avoid

- Submitting a Reconsideration Request before actually fixing the problem.
- Blaming 'competitors' or lying about paid-link campaigns (reviewers see the data).
- Confusing an algorithmic traffic drop with a Manual Action when GSC says 'No issues detected'.

## Action Checklist

- [ ] GSC Manual Actions & Security Issues checked.
- [ ] 100% of violating pages, links, or code cleaned up.
- [ ] Honest, well-documented Reconsideration Request submitted.
- [ ] Preventative editorial/dev guardrails put in place.

## Key Metrics to Track

- Manual Action Status (Revoked)
- Post-Revocation Index Recovery
- Organic Clicks Restored
