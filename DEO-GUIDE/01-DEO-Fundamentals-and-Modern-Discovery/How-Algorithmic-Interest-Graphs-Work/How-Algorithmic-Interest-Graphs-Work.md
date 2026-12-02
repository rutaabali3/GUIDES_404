# How Algorithmic Interest Graphs Work

> **Layer:** 04 · DEO (Discovery & Decision Engine Optimization — Feeds & Buyer Decisions)  
> **Folder:** 01 · DEO Fundamentals & Modern Discovery

## Overview

Algorithmic interest graphs map users, content assets, and brands into shared multi-dimensional vector spaces based on real-time interaction signals rather than static follower counts. Understanding how platforms cluster entities and score engagement quality allows teams to earn repeatable distribution across Google Discover, TikTok, YouTube, and LinkedIn.

## How It Works & Why It Matters

Modern recommendation engines—from Google's Topic Layer and Knowledge Graph embeddings to TikTok's Monolith and YouTube's two-tower candidate generation—separate retrieval from ranking. During candidate generation, the system retrieves thousands of recent items whose semantic entities, visual features, and creator embeddings sit close to a user's active interest vectors. During ranking, deep neural models predict multi-objective probabilities: click likelihood, long-click dwell, completion rate, saves, shares, and negative feedback (dismissals or 'Not interested' taps). Negative signals carry disproportionate weight; a single wave of quick bounces or 'Hide content from this site' actions can depress a domain's topic-level distribution for weeks.

## Core Concepts

- **Two-Tower Retrieval:** A recommendation architecture that encodes user history in one neural tower and content attributes in another to match candidates at millisecond scale. Clear topical focus keeps your content tower vector tightly aligned with high-value buyer embeddings.
- **Entity Affinity Clusters:** Co-occurring topics, brands, and creators that users repeatedly consume together within short sessions. Aligning your brand with adjacent high-intent entities exposes your content to buyers before they know your name.
- **Multi-Objective Scoring:** Ranking models optimize a weighted blend of predicted watch time, scroll depth, shares, comments, and return visits rather than raw clicks. Optimizing for saves and full reads outperforms clickbait that triggers short dwells.
- **Negative Feedback Penalty:** Explicit dismissals, fast back-button exits, and 'Don't show content from this source' taps act as strong suppressors in interest-graph models. Consistent promise-to-delivery alignment protects long-term account trust.

## Step-by-Step Playbook

1. Define 3–5 tight topical pillars per domain or channel so platform embeddings form a crisp, unambiguous entity profile.
2. Use consistent named entities, schema markup, and visual motifs across articles, videos, and social posts to strengthen cross-format clustering.
3. Analyze your top 10% highest-retention posts to identify which specific sub-topics and formats generate saves, shares, and repeat sessions.
4. Eliminate 'audience-polluting' viral stunts or unrelated lifestyle posts that attract low-intent followers who ignore core product content.
5. Monitor early 1-hour and 24-hour engagement ratios (CTR × average engaged time) to spot packaging vs. content-delivery gaps.
6. Build recurring series around high-affinity entities so returning viewers train the algorithm to surface every new installment automatically.

## Interest-Graph Ranking Signals Across Major Feeds (2026)

| Platform | Primary Positive Signals | Primary Suppression Signals |
| --- | --- | --- |
| Google Discover | Topic affinity match, high CTR + long dwell, repeat visits | Clickbait mismatch, fast bounce, 'Hide source' taps |
| YouTube Browse | Thumbnail CTR, AVD (Average View Duration), session continuation | Early 30s drop-off, 'Not interested' clicks |
| TikTok / Reels | Completion rate, rewatches, DM shares, saves | Immediate swipe-away (<2s), low audio/visual retention |
| LinkedIn Feed | Dwell time on expand/carousel, substantive comments, saves | Engagement bait, outbound link drop-off, low niche relevance |

## Real-World Example: Niche Hardware Channel Doubles Browse Reach by Narrowing Entity Focus

A mechanical keyboard and ergonomic desk creator previously mixed general tech news, gaming vlogs, and switch reviews, keeping YouTube Browse impressions flat around 85,000 per video. After pruning off-topic uploads and focusing strictly on ergonomic desk setups and tactile switch acoustics with consistent entity titles, viewer overlap across consecutive uploads rose from 18% to 44%. Within 60 days, average Browse CTR improved from 4.6% to 7.1% and median 7-day views grew 2.3x to 196,000.

```text
# Simplified Multi-Objective Feed Ranking Score (Conceptual Model)
Feed_Score = (
    w1 * P(Click | User_Vector, Packaging_Vector)
  + w2 * E[Dwell_Time_or_Completion]
  + w3 * P(Save_or_Share)
  + w4 * P(Return_Visit_7d)
  - w5 * P(Quick_Bounce_or_Dismiss)
)
# Takeaway: Maximizing P(Click) while increasing P(Quick_Bounce) yields a net negative score.
```

## Common Mistakes to Avoid

- Publishing across too many unrelated topics on one channel, diluting the account's interest-graph vector.
- Buying followers or running giveaway pods that inflate follower count with users who never engage with real posts.
- Optimizing headlines purely for clicks while burying the promised answer beneath slow intros or pop-ups.
- Ignoring dark-social shares (copy-link, DM sends), which are among the highest-weighted positive signals in 2026 feeds.

## Action Checklist

- [ ] Channel and site content stays 85%+ within defined core entity pillars.
- [ ] Structured data (Article, VideoObject, Organization, sameAs) reinforces entity disambiguation.
- [ ] Opening 3 seconds (video) or 100 words (article) directly fulfill the headline promise.
- [ ] Mobile UX avoids intrusive interstitials that inflate quick-bounce rates.
- [ ] Recurring series formats are scheduled to compound returning-viewer signals.

## Key Metrics to Track

- Returning Viewer / Reader Ratio (%)
- Save-to-Impression & Share-to-Impression Rate
- Average Engaged Time / Completion Rate
- Dismissal / Hide-Source Feedback Rate (where visible)
