# Mobile-First Indexing

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

Google predominantly uses the mobile version of your website's content for indexing and ranking—even for desktop searchers. If your mobile site hides content, strips structured data, or loads poorly, your rankings suffer across all devices.

## Core Concepts

- **Content Parity:** Your mobile view must contain the exact same primary text, headings, internal links, and schema as desktop.
- **Responsive Design:** Google's recommended approach: one URL serving the same HTML with CSS adapting cleanly to screen size.
- **Tap Targets & Legibility:** Readable font sizes (>= 16px body), comfortable spacing between buttons, and zero horizontal scrolling.
- **Intrusive Interstitials:** Full-screen popups blocking content immediately on mobile load can hurt both UX and rankings.

## Step-by-Step Playbook

1. Use responsive web design rather than separate m-dot (m.example.com) mobile URLs.
2. Inspect your site using Googlebot Smartphone in GSC's URL Inspection tool to verify rendered mobile HTML.
3. Ensure critical text, comparison tables, and internal links aren't stripped out on smaller viewports.
4. Verify that structured data, title tags, and meta descriptions match 100% between mobile and desktop.
5. Replace aggressive full-screen mobile popups with subtle banners or delayed exit/scroll prompts.

## Real-World Example: Restoring Hidden Mobile Links

A travel site hid its sidebar destination links on mobile to 'save space'. Because Google indexed the mobile version, 300 destination pages lost their internal link equity and dropped. Moving those links into a clean mobile accordion restored rankings in 3 weeks.

```text
Mobile Parity Check: Same Text + Same Headings + Same Internal Links + Same Schema
```

## Common Mistakes to Avoid

- Hiding main text or internal navigation links completely from the mobile DOM.
- Serving tiny 10px text or wide tables that force horizontal scrolling on phones.
- Covering the entire mobile screen with a newsletter popup the second the page loads.

## Action Checklist

- [ ] Responsive design serves identical HTML and schema on mobile and desktop.
- [ ] Rendered mobile screenshot verified in GSC URL Inspection.
- [ ] No horizontal overflow or cramped tap targets on phones.
- [ ] No intrusive full-screen interstitials on entry.

## Key Metrics to Track

- Mobile Organic Traffic & CTR
- Mobile CWV Pass Rate
- Mobile vs. Desktop Conversion Gap
