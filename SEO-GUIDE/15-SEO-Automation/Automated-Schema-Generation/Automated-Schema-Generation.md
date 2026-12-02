# Automated Schema Generation

> **Pillar:** 15 · SEO Automation  
> **Phase:** Measurement, Automation & Growth

## Overview

On sites with hundreds or thousands of pages, manually writing JSON-LD is impossible and error-prone. Automated schema generation dynamically injects accurate, template-driven JSON-LD directly from your CMS or database fields so every new page launches with valid structured data.

## Core Concepts

- **Template-Driven JSON-LD:** Mapping CMS fields (headline, author, datePublished, price, stock) into dynamic JSON-LD templates.
- **Single Connected Graph (@graph):** Outputting Organization, WebSite, BreadcrumbList, and Article/Product in one unified JSON-LD block linked via @id.
- **CMS & Plugin Automation:** Using Yoast/RankMath (WordPress), Liquid templates (Shopify), or Next.js metadata/JSON-LD components.
- **Automated Schema Validation:** Running schema checks in staging/CI and monitoring GSC Enhancements for template-wide regressions.

## Step-by-Step Playbook

1. Map every page template (Homepage, Blog Post, Category, Product, Location) to its required Schema.org types.
2. Connect dynamic CMS/database variables (price, availability, author URL, publish/modified dates) so schema never goes stale.
3. Use a clean unified @graph structure with stable @id references to tie entities together cleanly.
4. Validate 2–3 sample URLs per template in Google's Rich Results Test before deploying sitewide.
5. Monitor GSC Enhancements reports weekly—a single template bug can invalidate thousands of pages overnight.

## Real-World Example: Dynamic Next.js / CMS JSON-LD Component

Building one reusable JSON-LD component mapped to CMS fields gave a 3,000-page directory 100% valid BreadcrumbList, Article, and Product schema with zero manual per-page work.

```text
// Dynamic template injects live CMS variables cleanly
const schema = {
  "@context": "https://schema.org",
  "@type": "Article",
  headline: post.title,
  datePublished: post.publishedAt,
  dateModified: post.updatedAt
};
```

## Common Mistakes to Avoid

- Hardcoding static values (like a fixed price or one author name) across every page in a template.
- Running two conflicting SEO plugins that output duplicate, contradictory JSON-LD blocks.
- Injecting schema via fragile third-party Tag Manager scripts instead of clean server HTML.

## Action Checklist

- [ ] Every core page template outputs dynamic, database-backed JSON-LD.
- [ ] Zero duplicate/conflicting schema blocks from overlapping plugins.
- [ ] All templates pass Google Rich Results Test.
- [ ] GSC Enhancements tab monitored for template-wide errors.

## Key Metrics to Track

- Valid Structured Data Items (GSC)
- Template Error Rate (Target: 0%)
- Rich Result Impressions
