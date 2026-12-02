# Schema Markup & Structured Data

> **Pillar:** 03 · On-Page SEO  
> **Phase:** Core Foundations

## Overview

Schema markup (usually written in JSON-LD) is standardized code that explicitly tells search engines what your page represents—such as an Article, Product, FAQ, LocalBusiness, or Event. It reduces ambiguity and unlocks eye-catching rich results like star ratings, prices, and breadcrumbs.

## Core Concepts

- **JSON-LD Format:** Google's preferred structured data format—placed cleanly inside a <script type='application/ld+json'> tag.
- **Rich Results:** Enhanced SERP displays (review stars, product pricing, availability, recipe times, breadcrumbs) that improve CTR.
- **Entity Linking (@id & sameAs):** Connecting your Organization, Author, and Article schemas using @id and sameAs links builds a clear entity graph.
- **Strict Eligibility Rules:** Schema must match visible content on the page; marking up hidden or fake reviews violates Google's guidelines.

## Step-by-Step Playbook

1. Implement foundational sitewide schemas first: Organization (or LocalBusiness), WebSite, and BreadcrumbList.
2. Add page-specific schema matching each template: Article/BlogPosting, Product/Offer, HowTo, VideoObject, or Event.
3. Link schemas together cleanly (e.g., Article -> author -> Person -> sameAs LinkedIn URL).
4. Validate every template using Google's Rich Results Test and the Schema Markup Validator before deploying.
5. Monitor the Enhancements reports in Google Search Console for invalid items or missing required fields.

## Real-World Example: Clean JSON-LD Article Schema

Adding valid Product + AggregateRating + BreadcrumbList JSON-LD to an e-commerce catalog enabled price, stock, and star-rating rich snippets across 1,200 SKUs, increasing organic CTR by 19%.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Technical SEO Checklist",
  "author": { "@type": "Person", "name": "Ayesha Khan" },
  "datePublished": "2026-03-10"
}
</script>
```

## Common Mistakes to Avoid

- Marking up content or 5-star ratings that are not actually visible to users on the page.
- Pasting broken JSON syntax (missing commas or quotes) without testing.
- Applying Product or FAQ schema sitewide to pages where it doesn't belong.

## Action Checklist

- [ ] JSON-LD syntax passes Google Rich Results Test with zero errors.
- [ ] All marked-up values match visible on-page text.
- [ ] Organization, BreadcrumbList, and core template schemas deployed.
- [ ] GSC Enhancements tab checked regularly for warnings.

## Key Metrics to Track

- Valid Rich Result Items (GSC)
- Rich Result Impressions & CTR
- Structured Data Error Count
