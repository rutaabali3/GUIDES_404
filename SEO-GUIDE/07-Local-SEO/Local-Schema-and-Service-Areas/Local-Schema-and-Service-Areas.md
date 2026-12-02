# Local Schema & Service Areas

> **Pillar:** 07 · Local SEO  
> **Phase:** Specialized & Modern Search

## Overview

LocalBusiness JSON-LD schema gives search engines exact, structured details about your business type, address, coordinates, hours, and service areas. Selecting the most specific schema subtype (like Dentist, Restaurant, or Plumber) strengthens local entity clarity.

## Core Concepts

- **Specific Subtypes:** Using '@type': 'AutoRepair' or 'LegalService' instead of the generic 'LocalBusiness' type.
- **Service Area Businesses (SABs):** Plumbers, cleaners, or mobile services that visit customers should define areaServed without publishing a fake storefront address.
- **GeoCoordinates & OpeningHours:** Explicit latitude/longitude and structured openingHoursSpecification eliminate ambiguity.
- **sameAs Entity Links:** Linking your LocalBusiness schema to your GBP, Facebook, Instagram, and Yelp URLs ties your local identity together.

## Step-by-Step Playbook

1. Pick the most specific Schema.org LocalBusiness subtype matching your primary GBP category.
2. Populate name, url, telephone, address (for storefronts), openingHoursSpecification, and geo coordinates.
3. For service-area businesses, use areaServed (City or GeoCircle) to clearly define coverage.
4. Add sameAs links pointing to your official social profiles and trusted directory listings.
5. Validate the JSON-LD on every location page using Google's Rich Results Test.

## Real-World Example: Clean LocalBusiness JSON-LD

Deploying specific subtype schema across a 6-location clinic chain aligned their website entities directly with their Google Business Profiles and improved rich-snippet accuracy.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Dentist",
  "name": "Clifton Dental Studio",
  "telephone": "+92-21-555-0194",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Suite 402, Clifton Block 4",
    "addressLocality": "Karachi",
    "addressCountry": "PK"
  }
}
</script>
```

## Common Mistakes to Avoid

- Putting identical homepage LocalBusiness schema on all 10 branch pages with the wrong address.
- Marking up a home address in schema when your GBP hides the address as a Service Area Business.
- Using invalid 24-hour time formatting in openingHoursSpecification.

## Action Checklist

- [ ] Most specific LocalBusiness subtype used.
- [ ] Schema NAP and hours match visible page text and GBP 100%.
- [ ] areaServed configured cleanly for Service Area Businesses.
- [ ] Zero errors in Google Rich Results Test.

## Key Metrics to Track

- Valid LocalBusiness Schema Items
- Entity Disambiguation
- Local Organic Impressions
