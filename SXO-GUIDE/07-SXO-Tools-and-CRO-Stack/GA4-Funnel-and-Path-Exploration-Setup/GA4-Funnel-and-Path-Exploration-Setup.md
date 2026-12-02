# GA4 Funnel & Path Exploration Setup

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 07 · SXO Tools & CRO Stack

## Overview

Out-of-the-box GA4 tracking only records page views and basic scrolls, leaving conversion mechanics largely opaque. A disciplined GA4 event schema—paired with custom dimensions, clean Key Events, and saved Funnel and Path Explorations—gives SXO teams exact visibility into every organic user journey.

## How It Works & Why It Matters

GA4's event-driven data model is powerful only when events and parameters are named consistently and registered as Custom Dimensions. For SXO, every commercial flow should emit standardized micro- and macro-events (`cta_click`, `tool_interact`, `form_start`, `form_step_complete`, `form_error`, `generate_lead`, or full e-commerce events `view_item` -> `add_to_cart` -> `begin_checkout` -> `purchase`) enriched with `page_template`, `search_intent`, and `cta_placement`. Linking Google Search Console to GA4 and enabling BigQuery Daily Export prevents GA4 Explore sampling limits on high-traffic sites while allowing exact query-to-revenue attribution.

## Core Concepts

- **Structured SXO Event Taxonomy:** A documented naming convention (snake_case events and consistent parameters like `cta_placement` and `form_id`) ensuring every page template reports comparable funnel stages.
- **Event-Scoped Custom Dimensions:** Registering custom event parameters inside GA4 Admin so they become filterable and breakable inside Funnel and Path Explorations. Unregistered parameters cannot be queried in the GA4 UI.
- **Reverse Path Exploration:** Starting a GA4 Path Exploration from the final Key Event (`generate_lead` or `purchase`) and working backward 3-5 steps. This reveals which organic articles, tools, and comparison pages actually assist revenue.
- **BigQuery Unsampled Export:** Streaming raw GA4 event rows to BigQuery daily (free tier covers generous storage/queries) to eliminate GA4 Explore data thresholding and enable SQL joins with Search Console and CRM revenue.

## Step-by-Step Playbook

1. Document a concise 10-event SXO Tracking Plan covering `cta_click`, `tool_interact`, `form_start`, `form_step_complete`, `form_error`, `click_to_call`, `generate_lead`, and standard e-commerce steps.
2. Implement events via Google Tag Manager (GTM) or server-side GTM using a clean `dataLayer.push()` contract maintained in version control.
3. Register key parameters (`page_template`, `search_intent`, `cta_placement`, `form_step_name`, `ab_variant`) as Custom Dimensions in GA4 Admin.
4. Link Google Search Console to GA4 and enable the free BigQuery Daily Export inside GA4 Product Links.
5. Build and save three core GA4 Explorations: (1) Closed Organic Conversion Funnel by Device, (2) Reverse Path from Key Event, and (3) Landing Page Template Performance Matrix.
6. Verify zero duplicate conversion firing using GA4 DebugView and Tag Assistant across Chrome, iOS Safari, and Firefox before baselining SXO KPIs.

## Essential GA4 SXO Events & Required Parameters

| GA4 Event Name | Trigger Condition | Key Custom Parameters |
| --- | --- | --- |
| `cta_click` | Click on any primary/secondary CTA | `cta_text`, `cta_placement`, `cta_tier` |
| `form_step_complete` | Advancing a multi-step form stage | `form_id`, `step_number`, `step_name` |
| `form_error` | Client or server validation failure | `form_id`, `field_name`, `error_type` |
| `generate_lead` / `purchase` | Verified server-confirmed submission | `lead_type`, `value`, `currency`, `transaction_id` |

## Real-World Example: Clean GA4 Reverse Path Uncovering Assisted Blog Pipeline

A B2B HR software team implemented a standardized `dataLayer` schema with `page_template` and `cta_placement` dimensions and ran a Reverse Path Exploration from `demo_booked`. They discovered that 34% of organic demo bookings visited a specific 'PTO Policy Template' guide before clicking to Pricing—an assisted contribution invisible in last-click reports—leading them to scale 12 similar template hubs that added $420k in organic pipeline over two quarters.

```text
// Clean dataLayer Push for SXO Funnel & Placement Attribution
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'cta_click',
  page_template: 'comparison_page',
  search_intent: 'commercial',
  cta_placement: 'hero_primary',
  cta_tier: 'micro_tour'
});
```

## Common Mistakes to Avoid

- Firing `generate_lead` on button click instead of verified server success, inflating conversions with failed submissions.
- Pushing custom parameters into `gtag` without registering them as Custom Dimensions in GA4 Admin.
- Leaving GA4 data retention at the default 2 months instead of switching immediately to 14 months for Exploration reports.
- Tracking unstandardized, ad-hoc event names (`clickBtn1`, `Hero_CTA_New`) that make cross-page funnel comparisons impossible.

## Action Checklist

- [ ] GA4 Event Data Retention is set to 14 months and BigQuery Daily Export is enabled.
- [ ] All core SXO micro- and macro-events fire via a documented `dataLayer` schema.
- [ ] Key parameters (`page_template`, `cta_placement`, `ab_variant`) are registered as Custom Dimensions.
- [ ] Google Search Console property is linked to GA4.
- [ ] Saved Organic Funnel and Reverse Path Explorations are verified against DebugView.

## Key Metrics to Track

- Tracking Audit Accuracy (Zero Duplicate Key Events)
- Organic Funnel Step-to-Step Conversion Rate
- Assisted Organic Conversion Share (Reverse Path)
- CTA Click-to-Conversion Rate by Placement
