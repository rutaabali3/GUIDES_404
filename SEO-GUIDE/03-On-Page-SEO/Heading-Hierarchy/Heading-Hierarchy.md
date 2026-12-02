# Heading Hierarchy

> **Pillar:** 03 · On-Page SEO  
> **Phase:** Core Foundations

## Overview

HTML headings (H1 through H6) create a logical outline of your page for both readers and search engines. Proper heading hierarchy makes content easy to scan, improves accessibility for screen readers, and helps Google extract passages for Featured Snippets and AI Overviews.

## Core Concepts

- **H1 Tag:** The main visible title of the page—use one clear H1 that describes the page's primary topic.
- **H2 & H3 Nesting:** H2s divide major sections; H3s break down sub-points inside an H2 without skipping levels (e.g., H1 -> H4).
- **Passage Indexing:** Google can rank specific sections of a long page; descriptive H2/H3 headings label each passage clearly.
- **Styling vs. Semantics:** Never use heading tags just to make text bigger—use CSS classes for decorative text like sidebar widgets.

## Step-by-Step Playbook

1. Use a single descriptive H1 per page that includes your primary topic naturally.
2. Outline every article with clear H2s covering the major subtopics and user questions.
3. Nest H3s cleanly under H2s for steps, examples, or sub-categories.
4. Remove heading tags from non-content UI elements like navbar logos, cookie banners, or footer links.
5. Read just your H1–H3 outline from top to bottom—if it tells the whole story clearly, your structure works.

## Real-World Example: Clean Semantic Outline for a Guide

Structuring a technical guide with question- and action-based H2s instead of vague labels like 'More Info' made it scannable and helped it capture three People Also Ask answers.

```text
<h1>How to Optimize Robots.txt for SEO</h1>
  <h2>What Robots.txt Does (and Does Not Do)</h2>
  <h2>Essential Robots.txt Directives</h2>
    <h3>Allow and Disallow Rules</h3>
    <h3>Linking Your XML Sitemap</h3>
  <h2>Common Robots.txt Mistakes to Avoid</h2>
```

## Common Mistakes to Avoid

- Wrapping the site logo in an H1 on every page.
- Skipping heading levels randomly (H1 directly to H4) for visual sizing.
- Writing vague headings like 'Introduction', 'Details', or 'Things to Know'.

## Action Checklist

- [ ] Exactly one descriptive H1 appears on the page.
- [ ] Heading levels follow strict H1 -> H2 -> H3 order.
- [ ] Secondary keywords and user questions appear naturally in H2/H3s.
- [ ] No decorative UI elements misuse heading tags.

## Key Metrics to Track

- Featured Snippet / PAA Captures
- Scroll Depth & Engagement Time
- Accessibility Heading Audit
