# Local Business & Service AI Visibility

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 06 · Industry GEO Playbooks

## Overview

When users ask Gemini, ChatGPT, or Perplexity for 'best emergency plumber near me' or 'top pediatric dentist in Austin open Saturday', AI engines blend map databases, customer review themes, and local service pages. Consistent NAP data, complete Google/Apple/Bing business profiles, and detailed local service pages drive local AI recommendations.

## How It Works & Why It Matters

Local AI search relies heavily on structured location ecosystems rather than pure web blogs: Gemini and Google AI Mode pull directly from Google Business Profile (GBP) and Google Maps; Copilot and Bing Generative Search rely on Bing Places and Yelp/TripAdvisor; and ChatGPT Search blends Apple Maps/Bing/Foursquare/Yelp data with local website pages and neighborhood review threads. Crucially, AI assistants read inside review text for specific service attributes—such as 'same-day repair', 'transparent upfront quote', 'speaks Spanish', 'wheelchair accessible', or 'fixed our tankless water heater'. Local businesses that pair synchronized GBP, Apple Business Connect, and Bing Places profiles with dedicated HTML service-and-city pages (listing exact service areas, licensing numbers, emergency hours, and transparent price ranges) consistently win top-3 AI local recommendations.

## Core Concepts

- **Multi-Map Profile Synchronization:** Keeping Name, Address, Phone (NAP), hours, categories, and service menus identical across Google Business Profile, Apple Business Connect, Bing Places, and Yelp. Every major AI engine anchors local grounding in at least one of these registries.
- **Review Attribute Grounding:** AI engines scanning customer reviews for concrete qualifiers like 'honest pricing', 'Saturday appointments', or specific procedures/repairs. Encouraging customers to mention the specific service performed boosts match rates on niche local prompts.
- **LocalBusiness JSON-LD & Service Pages:** Structured website pages for each city/neighborhood and core service backed by `LocalBusiness` (or specialized subtypes like `Dentist`, `Plumber`, `HVACBusiness`) JSON-LD with `areaServed`, `openingHoursSpecification`, and `priceRange`.
- **Local Trust & Credential Signals:** Visible state license numbers, insurance/bonding statements, local association memberships, and neighborhood press mentions. High-trust credentials are decisive for home-service, legal, and medical AI prompts.

## Step-by-Step Playbook

1. Claim, verify, and fully populate Google Business Profile, Apple Business Connect, Bing Places, and primary industry directories (Yelp, Healthgrades, Avvo, TripAdvisor).
2. Audit NAP, business hours, holiday hours, and primary/secondary categories across all directories to eliminate contradictions.
3. Build dedicated, non-templated HTML service pages detailing exact services, neighborhoods served, typical pricing ranges, licensing, and FAQs.
4. Deploy subtype-specific `LocalBusiness` JSON-LD (`HVACBusiness`, `LegalService`, `MedicalClinic`) with exact geo-coordinates, `areaServed`, and `sameAs` profile links.
5. Implement an ethical post-service SMS/email review flow on Google and Yelp, and reply promptly to every review using natural service/location context.
6. Test hyper-local constrained prompts ('best [service] in [city] with [constraint]') across Gemini, ChatGPT Search, and Perplexity quarterly.

## Local AI Grounding Sources by Platform

| AI Platform | Primary Local Registry | Critical Optimization Lever |
| --- | --- | --- |
| Google Gemini & AI Mode | Google Business Profile & Google Maps | Complete GBP services/attributes + recent Google Reviews |
| ChatGPT Search | Bing/Foursquare/Yelp + local web pages | Strong Yelp/web consensus + clear local service HTML |
| Microsoft Copilot | Bing Places + TripAdvisor/Yelp | Verified Bing Places + IndexNow on local site pages |
| Apple Intelligence / Siri | Apple Business Connect + Yelp | Verified Apple Business Connect showcase & hours |

## Real-World Example: Multi-Location HVAC Company Winning Constrained Local AI Prompts

A 3-location HVAC contractor ranked well for generic 'AC repair' in Google Maps but was omitted from ChatGPT and Gemini answers for 'best heat pump installer in Denver offering Xcel Energy rebates'. The team updated GBP, Apple Business Connect, and Bing Places with 'Heat Pump Installation' services, published a dedicated HTML Denver heat-pump rebate and pricing guide, and asked recent heat-pump customers to share honest reviews mentioning the installation. Within 60 days, the contractor appeared in top-3 local AI recommendations for 58% of heat-pump prompts, generating 34 booked high-ticket estimates tracked via call-tracking and intake forms.

```text
{
  "@context": "https://schema.org",
  "@type": "HVACBusiness",
  "name": "Front Range Comfort HVAC",
  "url": "https://frontrangehvac.example.com",
  "telephone": "+1-303-555-0194",
  "priceRange": "$$",
  "areaServed": ["Denver, CO", "Lakewood, CO", "Arvada, CO"],
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"],
    "opens": "07:00",
    "closes": "19:00"
  }
}
```

## Common Mistakes to Avoid

- Optimizing only Google Business Profile while leaving Apple Business Connect, Bing Places, and Yelp unclaimed or outdated.
- Publishing 50 thin, copy-pasted city doorway pages that search quality classifiers demote.
- Hiding service areas, emergency hours, or ballpark pricing behind phone-only inquiries.
- Letting Google Reviews go stagnant for months while competitors collect steady weekly reviews.

## Action Checklist

- [ ] GBP, Apple Business Connect, Bing Places, and Yelp have 100% matching NAP and hours.
- [ ] Core services, specializations, and credentials are explicitly listed on both profiles and website HTML.
- [ ] Subtype-specific `LocalBusiness` JSON-LD validates with accurate `areaServed` and hours.
- [ ] Steady monthly review acquisition and 48-hour owner reply workflows are active.
- [ ] Intake forms and call tracking log AI-assistant discovery ('Found via ChatGPT/Gemini').

## Key Metrics to Track

- Top-3 Local AI Recommendation Rate on Constrained City Prompts (%)
- Multi-Directory NAP & Attribute Consistency Score (%)
- Monthly Review Velocity & Average Star Rating
- Booked Calls / Leads Attributed to AI Assistants & GBP
