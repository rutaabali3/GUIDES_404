# Product & Review Schema

> **Pillar:** 08 · E-commerce SEO  
> **Phase:** Specialized & Modern Search

## Overview

Product, Offer, AggregateRating, and Merchant Listing structured data feed Google exact pricing, stock availability, shipping terms, and star ratings. This unlocks rich product snippets in regular search and free listings in the Google Shopping tab.

## Core Concepts

- **Product & Offer Schema:** Declares product name, image, SKU/GTIN, price, priceCurrency, and availability (InStock/OutOfStock).
- **AggregateRating & Review:** Displays visible star ratings and review counts directly in search snippets.
- **ProductGroup (Variants):** Schema.org support for linking product variants (sizes/colors) under one parent ProductGroup.
- **Merchant Center Alignment:** Keeping on-page schema prices and stock 100% synced with Google Merchant Center feeds.

## Step-by-Step Playbook

1. Implement dynamic JSON-LD Product + Offer schema on every PDP pulling live price and inventory status.
2. Add AggregateRating and Review fields only when genuine customer reviews are visibly displayed on the page.
3. Include shippingDetails and hasMerchantReturnPolicy in Offer schema to qualify for full Merchant Listing enhancements.
4. Connect Google Merchant Center for free Shopping tab visibility alongside organic schema.
5. Monitor GSC's 'Product snippets' and 'Merchant listings' reports weekly for price/currency errors.

## Real-World Example: Valid Product + Offer JSON-LD

Fixing missing priceCurrency and return-policy fields in Product JSON-LD unlocked rich price/stock/rating badges across 2,400 products and lifted product-page CTR by 24%.

```text
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "AeroRun Trail Shoe",
  "sku": "AR-2026-BLK",
  "offers": {
    "@type": "Offer",
    "price": "119.00",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  }
}
```

## Common Mistakes to Avoid

- Showing 'InStock' in schema when the product is actually sold out (causes Merchant Center disapproval).
- Adding AggregateRating schema to category pages instead of individual products.
- Marking up fake or unverified star ratings.

## Action Checklist

- [ ] Live price, currency, and stock status synced in Offer schema.
- [ ] GTIN/MPN/SKU included where available.
- [ ] Shipping and return policy fields populated.
- [ ] Zero errors in GSC Product Snippets & Merchant Listings reports.

## Key Metrics to Track

- Valid Product & Merchant Listings (GSC)
- Rich Snippet CTR
- Free Shopping Listings Traffic
