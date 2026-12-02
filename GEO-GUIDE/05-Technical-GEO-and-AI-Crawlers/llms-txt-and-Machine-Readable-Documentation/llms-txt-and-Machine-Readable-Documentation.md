# llms.txt & Machine-Readable Documentation

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 05 · Technical GEO & AI Crawlers

## Overview

An `/llms.txt` file is a curated Markdown directory at a domain's root that points AI assistants and developer tools to clean, LLM-friendly documentation pages. In 2026, it is best understood as a practical developer-experience and agent-usability index—not a magic search ranking switch.

## How It Works & Why It Matters

Proposed by Jeremy Howard and adopted widely across developer platforms (Stripe, Cloudflare, Anthropic, Mintlify, Supabase), `/llms.txt` provides a concise Markdown map of a site's most authoritative pages, optionally paired with `/llms-full.txt` or `.md` mirrors of individual doc pages. Realistic expectations matter: major web search crawlers (`Googlebot`, `Bingbot`, `OAI-SearchBot`, `PerplexityBot`) still primarily index standard HTML pages, XML sitemaps, and search signals—publishing `/llms.txt` alone will not make a weak site rank or win AI Overviews. Where `/llms.txt` genuinely shines is in live developer workflows, AI coding IDEs (Cursor, Windsurf, Claude Code), MCP doc fetchers, and on-demand user browsing (`Claude-User`, `ChatGPT-User`), where clean Markdown removes noisy navigation HTML, saves context-window tokens, and dramatically improves accuracy when engineers ask an AI to integrate your API or troubleshoot your product.

## Core Concepts

- **/llms.txt Standard:** A root-level Markdown file (`https://domain.com/llms.txt`) featuring an H1 project title, a blockquote summary, and H2-grouped links with concise descriptions of key canonical pages. It gives agents a curated reading list.
- **/llms-full.txt & .md Mirrors:** Companion endpoints providing either a single concatenated Markdown corpus (`/llms-full.txt` for small doc sets) or clean per-page `.md` versions (e.g., `/docs/auth.md`). They cut token overhead by 60–80% compared to raw HTML.
- **Realistic Role (Doc Index, Not Ranking Switch):** Understanding that `/llms.txt` assists on-demand agent ingestion and coding tools rather than overriding Google/Bing/OpenAI search ranking algorithms. It complements SSR HTML and sitemaps rather than replacing them.
- **Token Efficiency & Noise Stripping:** Delivering clean Markdown free of mega-menus, cookie banners, and CSS wrappers so LLM context windows focus strictly on technical specs and code examples. Cleaner input lowers synthesis hallucinations.

## Step-by-Step Playbook

1. Evaluate fit first: prioritize `/llms.txt` for developer docs, APIs, B2B SaaS knowledge bases, and complex product specs rather than thin brochure sites.
2. Curate only your highest-value canonical URLs (quickstart, auth, core API reference, pricing/limits, security, changelog)—never dump 10,000 low-value blog posts into `/llms.txt`.
3. Format `/llms.txt` cleanly with an H1 brand name, a 1-sentence blockquote summary, and H2 categories containing `[Page Title](URL): concise factual description` lines.
4. Expose clean `.md` versions of key documentation pages (or configure Mintlify/Docusaurus/VitePress plugins) so agents can fetch stripped Markdown directly.
5. Automate `/llms.txt` regeneration inside your docs CI/CD build so new endpoints and deprecated guides stay synchronized automatically.
6. Monitor server logs for requests to `/llms.txt` and `.md` endpoints to measure real agent adoption across coding tools and live fetchers.

## XML Sitemap vs. robots.txt vs. llms.txt

| File | Primary Consumer | Actual 2026 Role |
| --- | --- | --- |
| robots.txt | All search & AI crawlers | Access control & crawl governance rules |
| sitemap.xml | Googlebot, Bingbot, search indexers | Comprehensive URL discovery & `lastmod` freshness |
| llms.txt | AI coding IDEs, MCP fetchers, on-demand agents | Curated high-signal Markdown doc index (not a ranking switch) |
| Page `.md` mirrors | Claude-User, ChatGPT-User, dev agents | Low-token, noise-free technical content ingestion |

## Real-World Example: API Platform Cutting SDK Hallucinations with llms.txt + .md Docs

A developer authentication API saw engineers in Cursor and Claude Code repeatedly generating deprecated v2 SDK calls because raw HTML docs were bulky and bloated with sidebar markup. The docs team deployed an automated `/llms.txt` pointing to 35 curated v4 `.md` documentation files and added a visible 'Copy Markdown for LLMs' link on every guide. Within 45 days, `/llms.txt` logged 14,000+ monthly fetches from developer agents and live AI browsers, and v4 SDK code-generation accuracy in internal prompt benchmarks rose from 61% to 94%.

```text
# Acme Payments API

> Acme Payments provides global card processing, instant payouts, and webhook verification APIs (API v2026-04).

## Core Documentation
- [Quickstart Guide](https://docs.acme.example.com/quickstart.md): End-to-end checkout setup in Node.js, Python, and Go.
- [Authentication & Keys](https://docs.acme.example.com/auth.md): Bearer token headers, scoped keys, and rotation.
- [Webhooks & Signatures](https://docs.acme.example.com/webhooks.md): HMAC-SHA256 verification and retry backoff.

## Commercial & Compliance
- [Pricing & Rate Limits](https://acme.example.com/pricing.md): Transaction fees, volume tiers, and 100 req/s default limits.
- [Security & PCI-DSS v4.0.1](https://acme.example.com/security.md): SOC 2 Type II, PCI Level 1, and data residency.
```

## Common Mistakes to Avoid

- Expecting `/llms.txt` to magically boost Google AI Overviews or replace SSR HTML, sitemaps, and authority building.
- Auto-dumping every tag page and marketing blog into `/llms.txt`, turning a curated index into noisy bloat.
- Letting `/llms.txt` go stale with 404 links or outdated API versions after documentation restructures.
- Serving `/llms.txt` behind a WAF challenge or with an incorrect `404`/`text/html` error wrapper instead of `text/plain; charset=utf-8`.

## Action Checklist

- [ ] `/llms.txt` returns HTTP 200 with `text/plain` or `text/markdown` content type.
- [ ] File contains a curated set of canonical high-value docs with concise descriptions.
- [ ] Every linked URL in `/llms.txt` resolves to HTTP 200 (zero broken links).
- [ ] Generation is automated in CI/CD so doc changes update `/llms.txt` automatically.
- [ ] Server logs track `/llms.txt` fetch volume by user-agent.

## Key Metrics to Track

- Monthly `/llms.txt` & `.md` Endpoint Fetches
- Link Integrity Rate inside `/llms.txt` (target 100%)
- SDK / Technical Prompt Code-Accuracy Pass Rate (%)
- Token Reduction Ratio (`.md` vs. raw HTML page size)
