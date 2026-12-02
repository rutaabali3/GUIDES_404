# Conversion Tracking

> **Pillar:** 13 · SEO Analytics & Measurement  
> **Phase:** Measurement, Automation & Growth

## Overview

Conversion tracking records when organic visitors complete meaningful actions—purchases, demo bookings, form submissions, phone calls, or signups. Without accurate conversion tracking, SEO looks like a vanity traffic channel instead of a measurable revenue driver.

## Core Concepts

- **Macro vs. Micro Conversions:** Macro conversions directly drive revenue (checkout, demo booked); micro conversions show intent (pricing view, template download).
- **Google Tag Manager (GTM):** A central container for deploying clean event triggers (form submits, tel: clicks, thank-you pages) without editing site code repeatedly.
- **CRM First-Touch Capture:** Passing hidden UTM/landing-page fields into HubSpot, Salesforce, or Pipedrive so closed deals trace back to the exact SEO article.
- **Call Tracking:** Using Dynamic Number Insertion (DNI) on local/service sites to attribute phone calls to Organic Search without breaking NAP.

## Step-by-Step Playbook

1. Define 2–3 clear macro conversions and 2–3 micro conversions aligned with your business model.
2. Implement tracking cleanly via Google Tag Manager (e.g., dedicated thank-you URLs or verified form_submit events).
3. Test every trigger live in GTM Preview mode and GA4 DebugView before publishing.
4. Capture 'First Landing Page' and 'First Traffic Source' as hidden fields on lead forms so your CRM tracks closed revenue.
5. Audit conversion tags quarterly—site redesigns and form plugin updates frequently break tracking silently.

## Real-World Example: Capturing SEO Landing Pages in Your CRM

A B2B agency added two hidden fields ('initial_source' and 'initial_landing_page') to its contact form. Within 6 months, they proved 42% of closed retainers originated from just 8 bottom-of-funnel SEO guides.

```text
Macro Conversions: Purchase | Demo Booked | Qualified Lead Form | Phone Call
Micro Conversions: Free Tool Used | Pricing Viewed | Newsletter Signup
```

## Common Mistakes to Avoid

- Firing a 'Lead' conversion on button click instead of verified form submission (counts failed empty forms).
- Double-counting conversions by firing both a plugin tag and a GTM tag simultaneously.
- Never testing tracking after a theme or checkout update.

## Action Checklist

- [ ] Macro and micro conversions clearly defined.
- [ ] Events verified in GTM Preview and GA4 DebugView.
- [ ] Zero duplicate conversion firing.
- [ ] First landing page and source passed into CRM lead records.

## Key Metrics to Track

- Organic Conversion Rate (%)
- Qualified Leads / Orders from SEO
- Cost per Organic Acquisition
