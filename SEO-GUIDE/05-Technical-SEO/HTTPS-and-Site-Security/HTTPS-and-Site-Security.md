# HTTPS & Site Security

> **Pillar:** 05 · Technical SEO  
> **Phase:** Technical & Authority

## Overview

HTTPS encrypts data between a visitor's browser and your web server, protecting privacy and preventing tampering. It has been a confirmed Google ranking signal for years, and browsers actively warn users away from insecure HTTP pages.

## Core Concepts

- **SSL/TLS Certificate:** Digital certificate enabling encrypted HTTPS connections (free via Let's Encrypt or Cloudflare).
- **Mixed Content:** An HTTPS page loading insecure HTTP images, scripts, or stylesheets—triggering browser security warnings.
- **HSTS (Strict-Transport-Security):** An HTTP response header instructing browsers to always connect strictly over HTTPS.
- **Security Issues in GSC:** Alerts for hacked content, malware, or phishing injections that can cause immediate de-indexing.

## Step-by-Step Playbook

1. Install a valid TLS certificate (TLS 1.2/1.3) and enable automatic renewal so it never expires.
2. Set up server-level 301 redirects from all http:// URLs to their exact https:// equivalents.
3. Crawl your site to find and fix any mixed-content references (http:// images, scripts, or canonicals).
4. Update internal links, XML sitemaps, and canonical tags to use https:// exclusively.
5. Enable HSTS once all subdomains are verified on HTTPS, and monitor GSC Security Issues.

## Real-World Example: Enforcing Clean HTTPS Redirects

A company migrated to HTTPS but left canonical tags and internal links pointing to http://. Fixing all internal URLs and enabling a clean 301 redirect eliminated duplicate indexing and browser warnings.

```text
# Nginx 301 HTTP -> HTTPS redirect
server {
  listen 80;
  server_name example.com www.example.com;
  return 301 https://example.com$request_uri;
}
```

## Common Mistakes to Avoid

- Letting an SSL certificate expire, causing full browser lockout warnings.
- Redirecting HTTP to HTTPS using a temporary 302 instead of a permanent 301.
- Leaving both HTTP and HTTPS versions accessible side by side.

## Action Checklist

- [ ] Valid TLS certificate with auto-renewal active.
- [ ] All HTTP requests 301-redirect cleanly to HTTPS.
- [ ] Zero mixed-content warnings in Chrome DevTools.
- [ ] GSC Security Issues tab shows 'No issues detected'.

## Key Metrics to Track

- Mixed Content Errors (Target: 0)
- Certificate Validity Days
- GSC Security Status
