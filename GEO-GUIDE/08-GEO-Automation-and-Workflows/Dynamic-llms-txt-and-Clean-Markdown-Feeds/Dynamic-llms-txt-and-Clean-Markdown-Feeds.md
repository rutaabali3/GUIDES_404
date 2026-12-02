# Dynamic llms.txt & Clean Markdown Feeds

> **Layer:** 03 · GEO (Generative Engine Optimization — AI Citations)  
> **Folder:** 08 · GEO Automation & Workflows

## Overview

Maintaining `/llms.txt` and Markdown documentation mirrors by hand quickly leads to broken links and outdated API specs. Automating `/llms.txt` generation and clean `.md` endpoints inside your CMS or docs CI/CD pipeline keeps developer and agent feeds permanently synchronized with production.

## How It Works & Why It Matters

If your product docs, pricing tables, or API references live in Git (Markdown/MDX via Docusaurus, Mintlify, VitePress, Next.js) or a headless CMS (Sanity, Contentful, Strapi), you already possess clean structured content before HTML chrome is wrapped around it. A lightweight build step can read frontmatter flags (such as `llms_include: true`, `llms_section`, and `llms_summary`) to dynamically compile `/llms.txt`, emit clean `.md` versions at `/docs/<slug>.md`, and optionally support HTTP content negotiation (`Accept: text/markdown`) at the edge. Keeping `/llms.txt` strictly curated via explicit frontmatter opt-in prevents it from ballooning into a noisy sitemap dump, while automated link-validation tests guarantee every endpoint stays HTTP 200 on every deploy.

## Core Concepts

- **Frontmatter-Driven Curation:** Using explicit YAML metadata (`llms_include: true`, `llms_category`, `llms_desc`) in source docs so only high-value canonical pages enter `/llms.txt` automatically during build.
- **Dual-Format Serving (HTML + `.md`):** Publishing standard SSR HTML at `/docs/auth` for browsers and search crawlers alongside a stripped Markdown version at `/docs/auth.md` for coding IDEs, MCP servers, and live user fetchers.
- **Edge Markdown Content Negotiation:** Optional CDN Worker logic that serves clean Markdown when an agent sends `Accept: text/markdown` while continuing to serve standard HTML to normal browsers and search crawlers without cloaking.
- **CI Link & Token-Budget Validation:** Automated build checks verifying that every URL listed in `/llms.txt` resolves to HTTP 200 and that `/llms.txt` stays compact (typically under 15 KB) so agents can read the entire index in a single pass.

## Step-by-Step Playbook

1. Add frontmatter metadata (`llms_include`, `llms_section`, `llms_summary`) to your top 25 to 60 canonical documentation, pricing, and security pages.
2. Write a build-time generator script (Python or Node.js) triggered in CI/CD that compiles `/llms.txt` and copies clean `.md` files (with MDX JSX components stripped to plain text/tables) into your public static directory.
3. Set explicit `Content-Type: text/markdown; charset=utf-8` (or `text/plain; charset=utf-8`) and clean CDN cache headers on `/llms.txt` and `.md` routes.
4. Add a CI test asserting `/llms.txt` size stays concise (<25 KB), has zero broken relative links, and includes current version numbers.
5. Verify `.md` mirrors carry `X-Robots-Tag: noindex` (or canonical headers pointing to the HTML URL) so search engines do not treat `.md` endpoints as duplicate web pages.
6. Track `/llms.txt` and `.md` requests in CDN logs to see which docs AI coding tools and live fetchers consume most.

## Static Manual llms.txt vs. CI-Automated Markdown Pipeline

| Dimension | Manual `/llms.txt` File | CI-Automated Dynamic Pipeline |
| --- | --- | --- |
| Freshness | Drifts behind releases within weeks | Updated automatically on every docs merge |
| Link Integrity | Accumulates 404s after URL restructures | Build-time validation enforces 100% valid URLs |
| Content Cleanliness | Points to noisy HTML pages only | Serves stripped `.md` mirrors with zero nav chrome |
| Duplicate Risk | Low | Eliminated via `Link: <html-url>; rel='canonical'` headers |

## Real-World Example: Automated Docs Build Serving 50+ Clean Markdown Endpoints

An observability SaaS migrated its Docusaurus site to a CI-driven `/llms.txt` pipeline using YAML frontmatter opt-ins, generating a 9 KB `/llms.txt` index and 54 clean `.md` files with canonical HTTP headers pointing to their HTML counterparts. Every API release automatically refreshed both HTML and Markdown endpoints with zero manual editing, cutting average doc token size by 74% for developer AI tools and eliminating stale-endpoint 404s completely.

```text
# Build-time Python generator for curated /llms.txt from frontmatter-tagged Markdown docs
from pathlib import Path
import yaml
sections = {}
for md in sorted(Path('docs').rglob('*.md')):
    raw = md.read_text(encoding='utf-8')
    if not raw.startswith('---'): continue
    meta = yaml.safe_load(raw.split('---', 2)[1]) or {}
    if not meta.get('llms_include'): continue
    sec = meta.get('llms_section', 'Documentation')
    slug = md.relative_to('docs').as_posix()
    sections.setdefault(sec, []).append(f"- [{meta['title']}](https://docs.example.com/{slug}): {meta['llms_summary']}")
out = ['# Acme Docs\n\n> Official technical documentation and pricing specs.\n']
for sec, items in sections.items(): out.append(f'## {sec}\n' + '\n'.join(items) + '\n')
Path('public/llms.txt').write_text('\n'.join(out), encoding='utf-8')
```

## Common Mistakes to Avoid

- Letting search engines index `.md` mirror URLs as duplicate pages instead of setting canonical HTTP headers pointing to the main HTML URL.
- Leaving raw React/MDX import statements (`import Tabs from ...`) unstripped inside generated `.md` files.
- Auto-including every marketing blog post in `/llms.txt`, bloating the file beyond practical agent context limits.
- Generating `/llms-full.txt` on a 500-page documentation site (producing a massive 8 MB file that exceeds LLM context windows).

## Action Checklist

- [ ] `/llms.txt` rebuilds automatically on every docs/CMS deployment.
- [ ] Curated frontmatter flag controls inclusion so only high-value canonical docs appear.
- [ ] Generated `.md` mirrors strip JSX/MDX boilerplate and send `rel='canonical'` headers to HTML URLs.
- [ ] CI build validates 0 broken links and keeps `/llms.txt` compact.
- [ ] CDN serves `/llms.txt` with `text/plain` or `text/markdown` UTF-8 headers.

## Key Metrics to Track

- Build-Time `/llms.txt` Link Validity Rate (target 100%)
- Average Token Size Reduction (`.md` vs. HTML %)
- Monthly Agent Requests to `/llms.txt` and `.md` Endpoints
- Zero Duplicate-Indexation Warnings for `.md` URLs in GSC
