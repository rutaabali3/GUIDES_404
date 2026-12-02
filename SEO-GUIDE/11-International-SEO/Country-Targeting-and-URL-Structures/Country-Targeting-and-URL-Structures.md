# Country Targeting & URL Structures

> **Pillar:** 11 · International SEO  
> **Phase:** Specialized & Modern Search

## Overview

When targeting specific countries (e.g., UK vs. US vs. Australia, all speaking English), choosing the right URL structure determines how easily domain authority scales and how strongly you signal regional relevance.

## Core Concepts

- **Subfolders (example.com/uk/):** Best default for most businesses: consolidates all backlink authority on one domain with low maintenance cost.
- **ccTLDs (example.co.uk, example.de):** Strongest local trust and country signal, but requires building backlink authority and maintaining infrastructure separately for every country.
- **Subdomains (uk.example.com):** Easier to host on separate servers, though authority can be less unified than subfolders.
- **Regional Localization:** Adapting currency (USD/GBP/PKR), spelling ('color' vs. 'colour'), shipping, phone numbers, and local legal terms.

## Step-by-Step Playbook

1. Choose subfolders (/us/, /uk/, /ae/) unless you have large local teams and budgets to support separate ccTLDs.
2. Localize currency, units, pricing, shipping info, and regional spelling so Google doesn't collapse US/UK pages as duplicates.
3. Implement country+language hreflang tags (en-US, en-GB, en-AU) plus an x-default fallback.
4. Use a global CDN (Cloudflare, Fastly) so every target country gets fast local TTFB regardless of origin server location.
5. Track organic performance by country in GSC Performance > Countries.

## Real-World Example: Comparing the 3 International URL Structures

An e-commerce brand expanded from the UK into the US and Canada using /us/ and /ca/ subfolders on its main .com domain—inheriting existing domain authority immediately and ranking in the US within 6 weeks.

```text
Subfolder: example.com/uk/  -> Shared Authority + Low Cost (Recommended Default)
ccTLD:     example.co.uk    -> Strongest Local Signal + High Cost (Separate SEO)
Subdomain: uk.example.com   -> Easy Server Split + Moderate Authority Sharing
```

## Common Mistakes to Avoid

- Launching 15 separate ccTLDs with a small marketing team and starving all 15 of backlinks.
- Duplicating identical US English pages onto /uk/ and /au/ with zero currency or local adaptation.
- Forgetting to set an x-default page for users outside targeted countries.

## Action Checklist

- [ ] URL structure chosen strategically (subfolders by default).
- [ ] Currency, spelling, and local proof adapted per country.
- [ ] Country-language hreflang pairs configured.
- [ ] Global CDN active for fast regional speed.

## Key Metrics to Track

- Organic Traffic by Target Country
- Regional Conversion Rate
- Correct Regional URL Ranking Rate
