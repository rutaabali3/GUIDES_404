# Speakable Schema & Audio Readiness

> **Layer:** 02 · AEO (Answer Engine Optimization — Direct Answer)  
> **Folder:** 03 · Structured Data for Answers

## Overview

Audio readiness ensures your direct answers sound clear, natural, and trustworthy when read aloud by smart speakers, mobile voice assistants, or screen readers. While Google's `speakable` JSON-LD specification remains narrowly scoped to eligible news publishers, writing 20-to-30-second spoken-ready summaries benefits every voice and multimodal answer surface.

## How It Works & Why It Matters

Text that scans well visually often fails catastrophically when synthesized into speech: parenthetical citations, nested acronyms, bare URLs, and 4-column tables become unlistenable when read verbatim by TTS engines. Google's `speakable` schema (`cssSelector` or `xpath` targeting concise summary paragraphs) was built primarily for English-language Google Assistant news briefings and does not act as a general ranking boost for non-news websites. However, voice assistants across Google Assistant, Siri, and Alexa routinely read Featured Snippets and concise answer blocks aloud regardless of `speakable` markup. Optimizing for audio readiness means crafting a self-contained 35-to-45-word answer (roughly 15–22 seconds of speech) with short sentences, spelled-out acronyms on first mention, and clear punctuation—and adding `speakable` JSON-LD specifically when you operate a Google News-eligible publication.

## Core Concepts

- **Speakable Specification (News Scope):** A Schema.org `WebPage`/`Article` property using `cssSelector` or `xpath` to flag 20–30 second headline/summary sections suitable for TTS playback. On Google, active support remains focused on news publishers.
- **20-Second Audio Window:** The practical ceiling for voice-assistant readouts—roughly 35 to 50 words at ~145 words per minute. Longer passages get cut off or skipped in favor of tighter competitor snippets.
- **TTS-Friendly Syntax:** Writing direct answers free of visual crutches like 'see the chart below', raw slashes ('w/o', 'and/or'), unexplained abbreviations, or parenthetical URLs that disrupt text-to-speech cadence.
- **Prosodic Punctuation & Attribution:** Using clean commas, periods, and natural transitions so TTS voices pause accurately and state the brand attribution cleanly ('According to [Brand], ...').

## Step-by-Step Playbook

1. Identify your top 30 high-intent voice queries (local hours, quick definitions, dosage/cooking conversions, troubleshooting steps).
2. Read your target 40-word answer block aloud—or pass it through a browser TTS preview—and time it to stay under 22 seconds.
3. Strip visual-only phrasing ('as shown below', 'click here', 'in the table above') and expand ambiguous abbreviations ('est.', 'approx.', 'w/') inside the top answer block.
4. Ensure every sentence in the answer block stays under 20 words with clear subject-verb-object order for smooth TTS pronunciation.
5. If you publish eligible news content, add `speakable` JSON-LD targeting only the headline and lead summary CSS class (2–3 sentences max), never the full article body.
6. Validate `speakable` selectors in Chrome DevTools (`document.querySelectorAll(...)`) and Schema Markup Validator to ensure they resolve to visible text.

## Visual-Only Copy vs. Audio-Ready Answer Copy

| Copy Element | Breaks Voice Readout | Audio-Ready Standard |
| --- | --- | --- |
| Abbreviations | 'Approx. 2–3 hrs w/o prep' | 'About two to three hours without prep' |
| Visual pointers | 'See the table below for rates' | 'Standard rates start at $29 per month' |
| Sentence length | One 48-word clause with 3 semicolons | Two crisp 18-to-22-word sentences |
| Speakable JSON-LD | Applied to entire 2,000-word article | Targeted to 2-sentence lead (news sites) |

## Real-World Example: Regional News Outlet Tightens Lead Summaries for Assistant Playback

A metropolitan weather and transit news site had `speakable` JSON-LD pointing to entire 600-word articles filled with datelines and photo credits, causing awkward assistant readouts. Editors added a dedicated `.lead-summary` 2-sentence block (38 words) at the top of each breaking report and updated `speakable.cssSelector` to target only `h1` and `.lead-summary`. Within 30 days, clean Assistant news-briefing attribution rose across 14 recurring transit-status queries and Featured Snippet capture on mobile voice searches improved 16%.

```text
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Metro Line 4 Weekend Maintenance Schedule",
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": [".article-headline", ".audio-summary"]
  },
  "url": "https://example.com/transit/line-4-weekend-schedule"
}
</script>
<h1 class="article-headline">Metro Line 4 Weekend Maintenance Schedule</h1>
<p class="audio-summary">Metro Line 4 trains will suspend service between Central Station and North Park from 11 PM Friday through 5 AM Monday. Free shuttle buses will run every 10 minutes between all closed stops.</p>
```

## Common Mistakes to Avoid

- Pointing `speakable` CSS selectors at entire article bodies instead of 2–3 concise summary sentences.
- Expecting `speakable` schema alone to make a non-news SaaS or e-commerce page rank in voice search when the page lacks a clean Featured Snippet.
- Including raw URLs, hashtag strings, or ASCII arrows (`->`) inside the primary answer paragraph.
- Using broken CSS selectors after a site redesign, leaving `speakable` pointing to non-existent classes.

## Action Checklist

- [ ] Primary answer block reads cleanly aloud in 15–22 seconds (35–50 words).
- [ ] Zero visual-only references ('below', 'above', 'chart') appear in the answer capsule.
- [ ] Acronyms are expanded on first mention unless universally spoken as words (e.g., NASA, DNS).
- [ ] For news sites, `speakable` targets only headline + concise summary and resolves cleanly in DOM.
- [ ] Answer has been tested aloud using TTS or a live mobile voice assistant.

## Key Metrics to Track

- Spoken Duration of Top Answer Blocks (Target: 15–22s)
- Readability Grade Level (Flesch-Kincaid Grade 7–9)
- Mobile Voice-Pattern Featured Snippet Wins
- Zero Invalid `speakable` Selector Errors
