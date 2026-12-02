# Behavioral Triggers & Smart Exit Offers

> **Layer:** 05 · SXO (Search Experience Optimization — Conversion Experience)  
> **Folder:** 08 · SXO Personalization & Automation

## Overview

Rather than interrupting every visitor on arrival, behavioral triggers respond to verified engagement or hesitation signals—such as deep scroll, cart inactivity, or desktop exit intent. Well-timed, value-adding interventions recover 5%-15% of abandoning commercial visitors without harming user experience or SEO.

## How It Works & Why It Matters

Timing determines whether an on-site prompt feels helpful or obnoxious. Behavioral triggers fire only when a visitor demonstrates a clear micro-signal: reading 65% of a long comparison guide, lingering 45 seconds on a pricing table without clicking, starting a cart with >$100 value and moving the cursor toward the browser close bar (desktop exit intent), or scrolling back up rapidly on mobile after viewing shipping costs. Smart exit offers avoid cheap universal discount training ('10% OFF!') by matching the intervention to the exact hesitation—offering to email a saved cart, unlock a 1-page buyer comparison PDF, or answer a quick sizing/compatibility question.

## Core Concepts

- **Hesitation-State Trigger:** Detecting idle dwell (e.g., 45+ seconds on pricing or checkout without advancing) or repeated back-and-forth scrolling to surface a subtle, non-blocking helper rather than an aggressive modal.
- **True Desktop Exit-Intent:** Listening for upward mouse-vector velocity leaving the top viewport boundary (`clientY <= 0`) on commercial or cart pages—never firing on initial load or mid-form typing.
- **Margin-Safe Recovery Offers:** Using non-discount value offers (save cart via email, free shipping threshold reminder, comparison guide, or 15-min expert check) before defaulting to blanket coupon codes that train shoppers to abandon carts.
- **Strict Frequency & Dismissal Capping:** Enforcing a hard cap (maximum 1 behavioral prompt per session and 14-30 day cooldown after dismissal) via first-party storage so visitors are never nagged repeatedly.

## Step-by-Step Playbook

1. Restrict behavioral overlays strictly to engaged or high-intent states—never trigger any promotional prompt within the first 20 seconds of an organic visit.
2. Define three surgical behavioral rules: (1) Cart Exit -> 'Email My Saved Cart' or free-shipping reminder; (2) Pricing Hesitation (45s dwell) -> subtle corner 'Compare Plans in 2 Mins' card; (3) Deep Guide Scroll (>=65%) -> compact corner template slide-in.
3. Implement strict suppression rules: never fire on checkout payment steps, never fire for users who already converted, and enforce a 14-day dismissal cooldown.
4. On mobile, avoid artificial 'back-button hijack' scripts (which trap users and destroy trust); use only non-blocking bottom slide-ups occupying < 18% of screen height.
5. Ensure every behavioral prompt is keyboard-accessible (`Escape` closes, focus returns cleanly) with a visible >= 44x44px close button.
6. Measure incremental lift via a true 50/50 holdout A/B test (Trigger ON vs. Trigger OFF) to confirm net revenue gain rather than cannibalizing organic buyers who would have converted anyway.

## Behavioral Trigger Rules & Safe Execution

| User Signal | Smart Intervention | Hard Guardrail |
| --- | --- | --- |
| Cart Value > $75 + Desktop Exit | Save Cart to Email / Free-Ship Reminder | Max 1x/14d; never hijack browser Back |
| 45s Idle on Pricing Page | Compact corner 'Need help picking a plan?' | Zero full-screen blur; dismissible in 1 tap |
| Scroll >= 65% on Guide | Topic-matched PDF/Checklist corner card | Occupy < 15% viewport; no load-time firing |
| Form Started + 30s Idle | Inline reassurance tooltip near active field | Never clear or interrupt form input state |

## Real-World Example: Holdout-Tested Cart Save vs. Blanket Discount Modal

A specialty coffee equipment retailer replaced its site-wide 10%-off load popup with a desktop exit-intent 'Email My Cart + Free Grind-Size Guide' prompt triggered only on carts >= $100, evaluated against a 20% holdout group. Margin erosion from unnecessary discounts dropped by $14,200/month while recovering 9.4% of abandoning high-value carts via 1-click email restore links—increasing net gross profit per organic session by 11%.

```text
// Frequency-Capped Desktop Exit-Intent Trigger (Commercial Pages Only)
const COOLDOWN_MS = 14 * 24 * 60 * 60 * 1000;
const lastShown = Number(localStorage.getItem('exit_offer_ts') || 0);
document.addEventListener('mouseout', (e) => {
  if (e.clientY <= 0 && !e.relatedTarget && (Date.now() - lastShown) > COOLDOWN_MS) {
    localStorage.setItem('exit_offer_ts', String(Date.now()));
    openSmartExitOffer();
  }
});
```

## Common Mistakes to Avoid

- Using 'back-button hijacking' scripts on mobile that intercept the browser Back button with a popup, causing severe user anger.
- Offering an instant 15% discount code on exit to every shopper, conditioning repeat buyers to deliberately trigger exit intent.
- Evaluating exit-popup ROI solely on raw popup clicks without running a holdout test to measure true incremental conversions.
- Triggering exit modals while a visitor is actively moving their mouse to a password manager extension in the browser toolbar.

## Action Checklist

- [ ] Zero behavioral prompts fire during the first 20 seconds or on initial mobile load.
- [ ] Every trigger enforces a >= 14-day dismissal cooldown and suppresses already-converted users.
- [ ] Browser Back button is never intercepted or hijacked on mobile or desktop.
- [ ] Exit prompts prioritize value-add recovery (save cart, checklist, expert help) over blanket margin-eroding coupons.
- [ ] Incremental net revenue impact is validated via a holdout split test.

## Key Metrics to Track

- Incremental Conversion Lift vs. Holdout Group
- Recovered Cart / Lead Conversion Rate
- Gross Margin Impact (Discount vs. Value Offer)
- Prompt Dismissal Rate & Post-Dismissal Exit Rate
