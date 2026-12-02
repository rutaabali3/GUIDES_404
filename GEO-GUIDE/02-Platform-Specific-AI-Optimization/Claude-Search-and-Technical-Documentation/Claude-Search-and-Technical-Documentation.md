# Claude Search & Technical Documentation

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 02 · Platform-Specific AI Optimization

## Overview

Anthropic's Claude Search and Claude Code workflows are disproportionately used by software engineers, technical buyers, and enterprise researchers. Winning citations in Claude requires allowing Claude-SearchBot and Claude-User, publishing clean server-rendered technical documentation, and providing concise Markdown/llms.txt indexes.

## How It Works & Why It Matters

Anthropic separates its web crawlers into three distinct user agents: `ClaudeBot` (model training), `Claude-SearchBot` (indexing web pages for Claude Search results and citations), and `Claude-User` (fetching live pages on demand when a user asks Claude to inspect or verify a URL). Because Claude's user base skews heavily toward developers, architects, analysts, and enterprise decision-makers, Claude Search prompts frequently demand exact API syntax, SDK version compatibility, security compliance documentation, and architectural trade-offs. Claude is also widely paired with MCP servers, coding IDEs, and clean Markdown doc fetchers—making well-structured `/docs`, OpenAPI specs, and curated `/llms.txt` indexes uniquely high-leverage here. Pages bloated with marketing popups, heavy client-side JS doc frameworks, or outdated code samples lose out immediately to crisp, copy-paste-ready documentation.

## Core Concepts

- **Claude-SearchBot vs. Claude-User vs. ClaudeBot:** Anthropic's three-bot architecture separating search indexing (`Claude-SearchBot`), real-time user-requested fetching (`Claude-User`), and model training (`ClaudeBot`). Separating these rules preserves developer search visibility even if training is blocked.
- **Developer-Grade Documentation Clarity:** Writing docs with explicit version tags, minimal reproducible code snippets, clear parameter tables, and error-code explanations. Claude strongly favors authoritative technical references over SEO-fluff tutorials.
- **Markdown & llms.txt Doc Indexes:** Providing a curated `/llms.txt` index and clean `.md` mirrors of technical documentation pages. While not a ranking switch, it significantly improves accuracy when Claude-User, Claude Code, or MCP fetchers ingest your docs.
- **Technical Precision Over Hype:** Claude's grounding behavior penalizes vague marketing claims and rewards explicit architectural constraints, rate limits, SLA numbers, and security specifications. Objective trade-off documentation earns higher trust.

## Step-by-Step Playbook

1. Explicitly allow `Claude-SearchBot` and `Claude-User` in robots.txt and verify your WAF/CDN does not challenge them.
2. Ensure your documentation portal (Mintlify, Docusaurus, ReadMe, VitePress, or custom) serves full SSR HTML and clean `<pre><code>` blocks.
3. Publish a curated `/llms.txt` at your docs root linking to core quickstarts, API references, authentication guides, and changelog pages in clean Markdown.
4. Add explicit SDK/API version numbers, rate limits, pricing tiers, and security certifications (SOC 2, ISO 27001, HIPAA) in structured HTML tables.
5. Keep OpenAPI/Swagger specs and GitHub README files synchronized with your main documentation site.
6. Test 20 developer and technical-buyer prompts in Claude with web search enabled to verify whether your official docs outrank outdated third-party blogs.

## Anthropic Crawler Roles & Documentation Impact

| Anthropic Bot | Purpose | Impact of Blocking |
| --- | --- | --- |
| Claude-SearchBot | Indexes pages for Claude Search citations | Removes your site from Claude Search index |
| Claude-User | Fetches live URLs requested during a chat | Breaks live doc lookups and URL verification |
| ClaudeBot | Gathers training data for future Claude models | Opts out of future pre-training; keeps live search |
| MCP / IDE Fetchers | Reads `/llms.txt` and `.md` docs in coding tools | Reduces code-generation accuracy for your SDK |

## Real-World Example: Payments API Increasing Claude Search Doc Citations by 2.8x

A developer payments API found that Claude Search frequently cited an outdated 2023 Stack Overflow thread instead of its official webhook verification guide, causing developers to implement broken signatures. The docs team unblocked `Claude-SearchBot` and `Claude-User`, migrated its API reference from client-side Swagger UI to static SSR pages, and added a `/llms.txt` index pointing to clean `.md` endpoints. Within 30 days, official documentation citations in Claude Search jumped 2.8x, and developer support tickets for webhook signature errors dropped 41%.

```text
# robots.txt configuration for Anthropic's 2026 crawler split
User-agent: Claude-SearchBot
Allow: /

User-agent: Claude-User
Allow: /

# Opt out of training only if required by corporate IP policy
User-agent: ClaudeBot
Disallow: /
```

## Common Mistakes to Avoid

- Blocking `ClaudeBot` with a wildcard `Claude*` WAF rule that accidentally blocks `Claude-SearchBot` and `Claude-User` too.
- Serving API references exclusively inside client-side JS viewers that return empty HTML to search fetchers.
- Treating `/llms.txt` as a substitute for fixing SSR HTML and crawlability on your main documentation pages.
- Omitting version numbers and deprecation notices from code examples, causing Claude to synthesize broken snippets.

## Action Checklist

- [ ] `Claude-SearchBot` and `Claude-User` return HTTP 200 on docs, pricing, and security pages.
- [ ] Documentation code examples include explicit language tags and current version numbers.
- [ ] `/llms.txt` lists core docs with concise descriptions and resolves cleanly.
- [ ] API rate limits, auth methods, and compliance specs appear in static HTML tables.
- [ ] GA4 monitors `claude.ai` referral traffic and developer signup conversions.

## Key Metrics to Track

- Claude Search Documentation Citation Share
- Claude-SearchBot & Claude-User HTTP 200 Rate
- GA4 Referral Sessions from `claude.ai`
- Code-Accuracy Pass Rate on SDK Integration Prompts
