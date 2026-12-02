# Visual Hierarchy, Scannability & Typography

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 02 · Landing Page UX & Information Architecture

## Overview

Search visitors scan pages in seconds before committing to read, making visual hierarchy and clean typography essential for both comprehension and conversion. Structured headings, short paragraphs, generous whitespace, and scannable data tables guide the eye naturally from problem framing to decision points.

## How It Works & Why It Matters

Eye-tracking studies confirm that web readers follow F-shaped, layer-cake, and spotted scanning patterns—jumping between headings, bolded lead-ins, bullet lists, and tables rather than reading dense walls of prose. Poor typography (tiny 13px body copy, cramped line-height, or 110-character line lengths) increases cognitive load and drives early abandonment. Strong typographic hierarchy establishes unmistakable size and weight contrast between H1, H2, H3, and body copy (>= 16px body, 1.5-1.7 line-height, 55-75 characters per line) while using visual anchors like summary boxes, comparison tables, and callouts every 250-350 words to sustain scroll momentum.

## Core Concepts

- **Layer-Cake Scanning Pattern:** The dominant reading behavior on well-structured pages where users scan H2/H3 headings top-to-bottom and stop only at sections matching their exact need. Clear, informative subheadings directly control scroll retention.
- **Optimal Line Measure:** Constraining body text width to 55-75 characters per line (roughly 62ch-68ch in CSS) so the eye tracks smoothly from the end of one line to the start of the next. Full-bleed 1200px prose lines cause rapid reading fatigue.
- **Modular Type Scale:** A consistent mathematical ratio (such as 1.25 Major Third) separating body copy, subheadings, and display titles. Predictable scaling allows readers to parse section depth instantaneously.
- **Visual Rhythm & Pattern Interrupts:** Alternating short 2-3 sentence paragraphs with tables, bulleted takeaways, diagrams, and callout cards every 250-350 words. Rhythm prevents 'wall of text' drop-offs on long-form SXO pages.

## Step-by-Step Playbook

1. Set base body font size to at least 16px-18px with a line-height of 1.55-1.65 and cap prose containers at `max-width: 68ch`.
2. Audit heading hierarchy to guarantee one semantic H1 followed by descriptive H2 and H3 subheadings that communicate concrete takeaways even when read in isolation.
3. Break every paragraph exceeding 4 lines on mobile into concise 2-3 sentence blocks or scannable bullet lists with bold lead-ins.
4. Insert a structured visual anchor—comparison table, key-takeaway box, annotated screenshot, or interactive widget—at least once every 300 words.
5. Verify font loading uses `font-display: swap` with metric-matched fallback fonts (`size-adjust`) so webfont swaps never trigger Cumulative Layout Shift.
6. Check Clarity scroll maps to spot sharp vertical drop-off cliffs where dense unbroken copy causes readers to exit.

## 2026 SXO Typography & Layout Standards

| Property | Recommended Target | Conversion / UX Risk if Violated |
| --- | --- | --- |
| Body Font Size | 16px - 18px (1rem - 1.125rem) | Pinch-zooming on mobile & rapid eye strain |
| Line Length (Measure) | 55 - 75 characters (`65ch`) | Lost line tracking & abandoned long reads |
| Line Height (Leading) | 1.5 - 1.7 (body), 1.15 - 1.25 (H1) | Cramped text walls or disconnected headings |
| Paragraph Length | 2 - 4 lines max on mobile | Severe scroll drop-off on 390px viewports |

## Real-World Example: Editorial Comparison Page Scannability Lift

A cybersecurity review site's 3,200-word VPN comparison page used 14px body text across a 960px column with 8-line paragraphs, yielding a 24% median scroll depth and 3.1% outbound affiliate CTR. Upgrading to 17px typography at `65ch`, adding a sticky jump-nav, replacing prose blocks with pros/cons cards and a scannable speed-test table raised median scroll depth to 58% and lifted affiliate CTR to 7.4% (+138%).

```text
/* SXO Scannable Typography & Measure System */
.article-prose {
  max-width: 66ch;
  font-size: clamp(1rem, 0.96rem + 0.25vw, 1.125rem);
  line-height: 1.6;
  color: #1E293B;
}
.article-prose h2 { font-size: 1.65rem; line-height: 1.22; margin-top: 2.25rem; }
.article-prose p  { margin-bottom: 1.15rem; }
```

## Common Mistakes to Avoid

- Rendering 13px-14px light-gray body text (#94A3B8 on white) that fails contrast and forces mobile visitors to squint.
- Writing vague H2s like 'More Information' or 'Overview' that give scanners zero reason to stop.
- Letting paragraphs span 1,100px+ across wide desktop monitors without a `max-width` prose constraint.
- Loading 5-6 custom webfont weights that delay text paint and cause jarring layout shifts on swap.

## Action Checklist

- [ ] Body copy is >= 16px with 1.5+ line-height and >= 4.5:1 text contrast ratio.
- [ ] Prose column width is constrained between 55ch and 75ch on desktop.
- [ ] Every H2 and H3 communicates a specific benefit, question, or finding when skimmed alone.
- [ ] No section runs more than 350 words without a list, table, callout, or visual.
- [ ] Webfonts use `font-display: swap` and WOFF2 subsetting with zero CLS on load.

## Key Metrics to Track

- Median & 75th-Percentile Scroll Depth
- Attention Heatmap Time on Key Sections
- Mid-Page CTA Click-Through Rate
- Cumulative Layout Shift (CLS) on Font Load
