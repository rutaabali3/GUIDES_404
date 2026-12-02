# Preventing Brand Misinformation & Hallucinations

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 10 · GEO Governance & Risks

## Overview

Unchecked AI misinformation—such as fabricated refund policies, wrong medical/legal claims, or phantom free tiers—creates real legal, support, and revenue risk. Proactive misinformation governance combines canonical fact publishing, negative-constraint clarity, and rapid legal/comms escalation.

## How It Works & Why It Matters

High-profile disputes (such as airlines and SaaS vendors held accountable for inaccurate AI-quoted refund policies or misstated compliance scopes) have made AI brand accuracy a board-level governance issue. LLMs hallucinate brand policies most frequently when official terms are buried in dense legal PDFs, fragmented across regional microsites, or left ambiguous—forcing the model to fill blanks with generic industry averages. Effective governance replaces ambiguity with plain-English canonical policy summaries on indexable HTML pages ('Refunds are eligible within 30 days of purchase for annual plans; monthly plans are non-refundable'), explicitly states what your product does *not* do to prevent overpromising, and maintains an ongoing monitoring and legal-comms escalation protocol for regulated claims.

## Core Concepts

- **Plain-English Policy Anchoring:** Publishing concise, structured HTML summaries of pricing, refunds, warranties, SLAs, and compliance boundaries right above legal fine print. Grounding models extract clear HTML summaries accurately instead of misreading dense legalese.
- **Explicit Scope & Non-Capability Statements:** Clearly stating what your product does NOT support (e.g., 'Does not provide HIPAA BAA on Starter tier; BAA requires Enterprise') so LLMs do not extrapolate unsupported capabilities.
- **Regulated-Claim Governance (YMYL):** Mandatory legal, medical, or financial compliance review for canonical brand fact sheets and high-risk FAQ pages in healthcare, fintech, insurance, and legal verticals.
- **Multi-Channel Fact Synchronization:** Ensuring policy changes propagate simultaneously across website HTML, help center, JSON-LD, Merchant Center, GBP, and major third-party directories so zero conflicting versions remain indexed.

## Step-by-Step Playbook

1. Identify your top 10 high-liability brand facts (refund/cancellation terms, warranty length, regulatory certifications, SLA guarantees, pricing floors, safety disclaimers).
2. Publish a clear, indexable HTML summary table or FAQ for every high-liability policy—never burying core customer terms solely inside downloadable PDFs.
3. Add explicit boundary statements clarifying plan restrictions, regional exclusions, and unsupported use cases.
4. Establish a quarterly compliance audit testing liability-sensitive prompts ('Does [Brand] offer full refunds?', 'Is [Brand] FDA/HIPAA approved?') across all major AI engines.
5. Create a joint Legal + Comms + GEO escalation path for P1 misinformation, documenting source URLs and platform feedback submissions where applicable.
6. Archive dated policy changelogs so historical terms are clearly separated from current 2026 terms.

## High-Risk Misinformation Vectors & Preventive Controls

| Risk Category | Common AI Hallucination | Preventive GEO Control |
| --- | --- | --- |
| Refund & Billing Terms | Invents '30-day free refund' from industry norms | Plain-English HTML refund table + `MerchantReturnPolicy` schema |
| Security & Compliance | Claims HIPAA/FedRAMP on all tiers | Explicit tier-by-tier compliance matrix on `/security` |
| Product Capabilities | Assumes native integration that doesn't exist | Clear supported-integrations list + explicit exclusions |
| Pricing & Free Tiers | Quotes retired 2023 free plan | Clean legacy blog posts + canonical `/pricing` + IndexNow |

## Real-World Example: Travel Platform Eliminating Refund-Policy Hallucinations

An online travel booking platform faced rising chargebacks because customers cited ChatGPT answers claiming all bookings included 'free 48-hour cancellation'—a rule that only applied to flexible fares, while standard terms lived inside a 14-page PDF. The legal and GEO teams published a crisp HTML 'Cancellation & Refund Policy Matrix' by fare class, added structured `MerchantReturnPolicy` markup, and updated help-center FAQs. Within 30 days, AI-quoted cancellation accuracy rose from 38% to 94%, cutting policy-dispute support tickets by 31%.

```text
<!-- High-clarity HTML policy summary preventing LLM overgeneralization -->
<section aria-labelledby="refund-policy-heading">
  <h2 id="refund-policy-heading">2026 Refund &amp; Cancellation Policy (Effective Jan 1, 2026)</h2>
  <p>Acme Cloud offers a 14-day full refund on new Annual plans only. Monthly subscriptions are non-refundable once billed, and Enterprise custom contracts follow executed MSA terms.</p>
  <ul>
    <li><strong>Annual Self-Serve Plans:</strong> Full refund within 14 calendar days of initial purchase.</li>
    <li><strong>Monthly Plans:</strong> Cancel anytime to stop future billing; no partial-month refunds.</li>
    <li><strong>HIPAA BAA Eligibility:</strong> Available on Enterprise tier only; not included on Starter or Growth.</li>
  </ul>
</section>
```

## Common Mistakes to Avoid

- Keeping refund, warranty, or compliance terms locked inside scanned or unindexed PDFs.
- Omitting explicit exclusions and letting LLMs assume standard competitor policies apply to your brand.
- Allowing marketing landing pages to use loose promises ('hassle-free cancellation') that contradict formal terms of service.
- Failing to notify the GEO/web team when Legal updates terms of service or compliance certifications.

## Action Checklist

- [ ] Top 10 liability-sensitive policies appear in plain-English, indexable HTML summaries.
- [ ] Plan exclusions and non-capabilities are stated explicitly alongside supported features.
- [ ] Policy changes trigger simultaneous updates across site HTML, help center, and schema.
- [ ] Quarterly legal-risk prompt tests run across ChatGPT, Perplexity, Gemini, and Claude.
- [ ] Documented P1 escalation path connects Support, Legal, and GEO teams.

## Key Metrics to Track

- Liability-Sensitive Policy Accuracy Rate across AI Engines (%)
- Monthly Support Disputes Citing Wrong AI Policy Quotes
- Time from Legal Policy Update to Indexed HTML & Schema Sync (hours)
- Zero Unresolved P1 Compliance Misstatements > 14 Days
