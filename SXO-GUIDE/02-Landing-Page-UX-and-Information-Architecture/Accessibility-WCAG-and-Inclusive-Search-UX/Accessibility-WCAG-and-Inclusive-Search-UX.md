# Accessibility (WCAG) & Inclusive Search UX

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 02 · Landing Page UX & Information Architecture

## Overview

Accessibility under WCAG 2.2 AA ensures every searcher—including users with visual, motor, cognitive, or auditory impairments—can navigate, understand, and convert on your site. Accessible HTML semantics, high color contrast, and keyboard-operable forms simultaneously improve search crawlability, usability on mobile glare, and conversion rates.

## How It Works & Why It Matters

Over 15% of the global population experiences some form of disability, and situational impairments (bright sunlight on a phone screen, one-handed commuting, muted audio) affect nearly every mobile searcher daily. WCAG 2.2 AA introduces critical conversion criteria—including Focus Not Obscured (SC 2.4.11), Target Size Minimum 24x24px (SC 2.5.8), Redundant Entry prevention (SC 3.3.7), and Accessible Authentication (SC 3.3.8) banning cognitive puzzle gates without alternatives. Clean semantic landmarks (`<main>`, `<nav>`, `<button>`), programmatic form `<label>` associations, and >= 4.5:1 contrast ratios eliminate silent conversion drop-offs while reducing legal risk under the ADA and European Accessibility Act (EAA).

## Core Concepts

- **WCAG 2.2 AA Contrast Floors:** Requiring at least a 4.5:1 luminance contrast ratio for normal text and 3:1 for large text (>= 18pt / 14pt bold) and UI components like input borders and button outlines. Adequate contrast keeps CTAs legible on every screen.
- **Keyboard & Focus Visibility:** Ensuring every interactive control (menus, accordions, modals, checkout fields) is operable via Tab/Enter/Escape with a clearly visible focus ring that is never hidden behind sticky headers (WCAG 2.2 SC 2.4.11).
- **Accessible Authentication & Forms:** Allowing password managers, paste functionality, and passkeys/magic links (WCAG 2.2 SC 3.3.8) alongside explicit `<label>` elements and `aria-describedby` error messages. Removing cognitive barriers directly lifts signup completion.
- **Semantic HTML & Screen Reader Landmarks:** Using native `<header>`, `<main>`, `<nav>`, `<button>`, and ordered headings (`H1`-`H3`) instead of clickable `<div>` elements. Native semantics benefit both assistive technologies and search engine parsers.

## Step-by-Step Playbook

1. Run automated accessibility audits (axe-core, Lighthouse Accessibility) across every core page template to catch missing labels, contrast failures, and invalid ARIA.
2. Perform a manual keyboard-only conversion walkthrough (Tab, Shift+Tab, Enter, Space, Escape) from landing page through form submission or checkout.
3. Verify color contrast on all body copy, placeholder text, button labels, and input borders meets >= 4.5:1 (text) and >= 3:1 (UI elements).
4. Audit forms for WCAG 2.2 compliance: explicit visible `<label>` tags (never placeholder-only labels), inline error text linked via `aria-describedby`, and `autocomplete` tokens enabled.
5. Add `scroll-margin-top` to focusable elements and anchor targets so sticky headers never obscure keyboard focus indicators.
6. Avoid third-party 'accessibility overlay' widgets—fix underlying DOM semantics, contrast, and keyboard traps directly in the codebase.

## WCAG 2.2 AA Criteria with Direct SXO Impact

| WCAG 2.2 Criterion | Requirement | Conversion & UX Benefit |
| --- | --- | --- |
| 1.4.3 / 1.4.11 Contrast | 4.5:1 text; 3:1 UI borders & icons | Clear readability in outdoor mobile glare |
| 2.4.11 Focus Not Obscured | Focused element not hidden by sticky bars | Unblocked keyboard & assistive checkout |
| 2.5.8 Target Size (Min) | At least 24x24 CSS px (44px ideal) | Fewer mobile mis-taps & rage clicks |
| 3.3.8 Accessible Auth | Allow paste/password managers/passkeys | Higher login & checkout completion rate |

## Real-World Example: Insurance Quote Form Accessibility Lift

An auto insurance lead-gen site used light-gray placeholder-only inputs (2.3:1 contrast) and custom `<div>` radio buttons that could not be tabbed or announced by screen readers, contributing to a 46% step-2 abandonment rate. Refactoring to native `<label>` elements, high-contrast borders (4.8:1), keyboard-accessible radio cards, and `aria-live="polite"` validation errors increased overall quote completion by 14.2% across all users.

```text
<div class="field">
  <label for="work-email">Work Email <span aria-hidden="true">*</span></label>
  <input id="work-email" name="email" type="email" autocomplete="email"
         required aria-describedby="email-hint email-err">
  <p id="email-hint" class="hint">We send your PDF report here—no spam.</p>
  <p id="email-err" class="error" role="alert" hidden>Enter a valid email address.</p>
</div>
```

## Common Mistakes to Avoid

- Relying on placeholder text as the only field label, which disappears as soon as the user starts typing and fails WCAG.
- Removing browser `:focus` outlines (`outline: none`) without providing a high-contrast `:focus-visible` replacement.
- Installing a JavaScript accessibility overlay widget instead of fixing broken DOM semantics and form labels.
- Blocking password paste or forcing complex visual CAPTCHAs on login and lead forms without accessible alternatives.

## Action Checklist

- [ ] Zero critical or serious axe-core violations on top landing, pricing, form, and checkout templates.
- [ ] All text meets >= 4.5:1 contrast and interactive borders/icons meet >= 3:1 contrast.
- [ ] Complete conversion flow is operable via keyboard alone with visible, unobstructed focus rings.
- [ ] Every form field has a persistent `<label>`, `autocomplete` attribute, and programmatic error association.
- [ ] All informative images carry concise, accurate `alt` text and decorative icons use `aria-hidden="true"`.

## Key Metrics to Track

- Automated Accessibility Defect Count (axe-core)
- Form Error Recovery Completion Rate
- Keyboard-Only Checkout Pass Rate
- Overall Form Completion Rate (Post-Remediation)
