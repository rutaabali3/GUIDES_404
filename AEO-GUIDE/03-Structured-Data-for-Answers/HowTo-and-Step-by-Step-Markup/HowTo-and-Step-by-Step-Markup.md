# HowTo & Step-by-Step Markup

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 03 · Structured Data for Answers

## Overview

Google deprecated visual `HowTo` rich results on desktop and mobile Search, ending the era of expandable step carousels from JSON-LD alone. Even so, cleanly structured step-by-step HTML—optionally paired with valid `HowTo` schema for Bing, voice assistants, and AI parsers—remains the primary way to win ordered-list Featured Snippets and procedural answers.

## How It Works & Why It Matters

When Google sunsetted `HowTo` rich results, many teams stripped step formatting from their tutorials altogether—accidentally destroying their ordered-list Featured Snippets and PAA rankings in the process. Procedural queries ('how to bleed a radiator', 'how to configure DMARC') still trigger numbered list snippets, video key moments, and voice-assistant step readouts at massive scale. Modern answer engines extract procedural steps primarily from clean DOM structure: an explicit 'How to...' H2 followed by an `<ol>` list or uniform numbered H3 subheadings where each step starts with a clear imperative verb. Maintaining accurate `HowTo` JSON-LD (`HowToStep`, `totalTime`, `supply`, `tool`) alongside semantic HTML costs little engineering effort and provides explicit step boundaries for non-Google engines, RAG pipelines, and multimodal assistants.

## Core Concepts

- **Post-Deprecation HowTo Reality (2026):** Google no longer displays visual `HowTo` rich-result cards in Search, so `HowTo` JSON-LD will not create special SERP widgets on Google. Procedural visibility now depends on semantic HTML step structure winning ordered-list snippets and PAA.
- **Semantic Step Hierarchy:** Encoding procedures using either a clean `<ol><li><strong>Step title:</strong> instruction</li></ol>` for short tasks or sequential `<h3>Step 1: Action Verb...</h3>` blocks for multi-paragraph tutorials. Consistent tags let extractors pull all steps in order.
- **HowToStep & HowToSection JSON-LD:** Schema.org vocabulary that maps prerequisites (`supply`, `tool`), duration (`totalTime`), and individual step names/URLs (`#step-1`). Useful for Bing, AI agents, and internal knowledge graphs even without Google rich cards.
- **Jump-Link Step Anchors:** Assigning clean `id` attributes (`#step-1-create-record`) to each step heading so search engines can generate sitelinks or direct scroll-to-step links from SERP listings.

## Step-by-Step Playbook

1. Audit your top procedural guides ('how to', 'setup', 'install', 'fix') and check whether Google serves an ordered-list Featured Snippet or step-based PAA.
2. Add a crisp 1-sentence overview and prerequisite callout (time required, tools needed) right under the primary 'How to...' H2.
3. Format concise tasks (4–8 steps) as a clean `<ol>` with bold 3-to-6-word verb-first lead-ins; format complex tutorials as sequential H3s (`Step 1: ...`, `Step 2: ...`).
4. Add stable anchor IDs (`id='step-1'`) to every step so both browsers and crawlers can deep-link individual instructions.
5. Include concise, valid `HowTo` JSON-LD only where it mirrors visible step text verbatim, supporting Bing and AI extraction without risking parity mismatches.
6. Pair complex physical or UI workflows with annotated step images (`alt` text describing the exact action) or a chaptered YouTube walkthrough for multimodal answers.

## Deprecated HowTo Rich Cards vs. 2026 Procedural AEO

| Element | Legacy HowTo Approach | 2026 Procedural AEO Standard |
| --- | --- | --- |
| Primary target | Google HowTo rich-result carousel | Ordered-list Featured Snippet, PAA, voice |
| Core signal | JSON-LD markup alone | Semantic <ol> or numbered H3 DOM hierarchy |
| Step phrasing | Long multi-sentence narratives | Verb-first 3–6 word lead-in + concise detail |
| Schema role | Required for visual SERP card | Optional semantic layer for AI/Bing parsers |

## Real-World Example: Home Improvement Site Recovers 22 List Snippets After Format Cleanup

A DIY hardware publisher saw procedural traffic drop 17% after Google deprecated `HowTo` rich results because their tutorials hid steps inside custom `<div>` cards rather than semantic headings. They migrated 40 core DIY guides to uniform `<h3>Step N: [Verb]</h3>` blocks with a compact 6-item `<ol>` quick-summary at the top of each page. Within 42 days, 22 of the 40 guides captured ordered-list Featured Snippets, recovering 29% more organic clicks than before the deprecation.

```text
<section aria-labelledby="how-to-dmarc">
  <h2 id="how-to-dmarc">How to Set Up a DMARC Record in 5 Steps</h2>
  <p>Configure DMARC in under 15 minutes by verifying SPF and DKIM first, then publishing a TXT record at <code>_dmarc.yourdomain.com</code>.</p>
  <ol>
    <li id="step-1"><strong>Verify SPF and DKIM:</strong> Confirm both authentication records pass for all active sending services.</li>
    <li id="step-2"><strong>Choose a monitoring policy:</strong> Start with <code>p=none</code> so you collect reports without blocking mail.</li>
    <li id="step-3"><strong>Create the TXT record:</strong> Add host <code>_dmarc</code> with value <code>v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com</code>.</li>
    <li id="step-4"><strong>Validate DNS propagation:</strong> Run a DMARC lookup tool after 15 minutes to confirm syntax validity.</li>
    <li id="step-5"><strong>Enforce gradually:</strong> Review aggregate reports for 14 days before moving to <code>p=quarantine</code> or <code>p=reject</code>.</li>
  </ol>
</section>
```

## Common Mistakes to Avoid

- Assuming `HowTo` JSON-LD still produces visual rich cards on Google Search and wasting sprint time debugging why they do not render.
- Nesting step instructions inside non-semantic `<div>` or `<p>` tags with fake CSS numbers instead of real `<ol>` or numbered `<h3>` elements.
- Writing 15+ micro-steps for a simple task, causing list snippets to truncate awkwardly before the key action.
- Mixing promotional product pitches into step 2 or step 3, which breaks procedural neutrality and reduces extraction likelihood.

## Action Checklist

- [ ] Every procedural guide uses semantic `<ol>` or uniform numbered `<h3>` headings.
- [ ] Each step begins with an imperative action verb and stays concise.
- [ ] Key prerequisites (time, tools, permissions) are stated before Step 1.
- [ ] If `HowTo` JSON-LD is included, step names and text match visible HTML verbatim.
- [ ] Stable `#step-n` anchor IDs are present on every major procedural step.

## Key Metrics to Track

- Ordered-List Featured Snippet Ownership Count
- Procedural PAA Capture Rate ('How to...' Queries)
- Organic Clicks to Tutorial & Setup Documentation
- Task-Completion Engagement (Scroll Depth to Final Step)
