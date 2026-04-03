---
name: review-website
description: Review a website for Design/UX, SEO/performance, and tech stack. Use when the user wants to audit, evaluate, or get a report on a website. Produces a structured report and can save it to Google Docs via n8n.
argument-hint: <url>
allowed-tools: WebFetch, Bash, mcp__n8n__run_webhook
---

# Website Review

You are conducting a professional website audit on behalf of Antigravity (Bond Design Co).

The target URL is: **$ARGUMENTS**

---

## Step 1 — Fetch the site

Use WebFetch to fetch the main URL. Also try:
- `[url]/about`
- `[url]/contact`
- `[url]/pricing` or `/services`

Fetch the raw HTML source to detect tech stack signals.

---

## Step 2 — Analyse across three dimensions

### A. Design & UX
- Visual hierarchy and layout clarity
- Typography (font choices, readability, size consistency)
- Colour palette and contrast ratios (WCAG)
- Use of whitespace and breathing room
- Call-to-action placement and clarity
- Navigation structure and findability
- Mobile-first / responsive signals (viewport meta, fluid grids)
- Brand consistency across pages

### B. SEO & Performance
- Page `<title>` and meta description quality and length
- Heading structure (logical H1 → H2 → H3)
- Image alt text presence
- Canonical tags, robots meta
- Schema / structured data (look for `application/ld+json`)
- Open Graph + Twitter Card meta tags
- Page weight signals (count of `<script>`, `<link>` tags)
- Performance signals: lazy loading, `font-display`, `defer`/`async` on scripts
- HTTPS
- Internal linking quality

### C. Tech Stack Detection
Scan HTML for these signals and list what you find:

| Category | What to look for |
|---|---|
| Framework | React root, `__NEXT_DATA__`, `nuxt`, `gatsby`, Webflow attrs, `data-wf-`, WordPress `wp-content`, Shopify `.myshopify`, Squarespace `static.squarespace.com` |
| Analytics | `gtag`, `GTM-`, `_hjSettings`, `mixpanel`, `segment`, `posthog` |
| Chat / CRO | Intercom, Drift, Crisp, Hotjar, Lucky Orange |
| Fonts | Google Fonts URLs, Adobe Typekit, custom `@font-face` |
| CDN | Cloudflare, Fastly, Vercel, Netlify headers/scripts |
| A/B / Personalisation | Optimizely, VWO, LaunchDarkly |

---

## Step 3 — Write the report

Produce the report in this exact markdown structure:

---

# Website Review: [domain]
**URL:** [full url]
**Date:** [today's date]
**Reviewed by:** Claude — Antigravity Agents

---

## Executive Summary
2–3 sentences: what the site does well and its single biggest opportunity.

---

## Design & UX — [score /10]

### Strengths
- Point 1
- Point 2
- Point 3

### Improvements
- Point 1 (actionable, specific)
- Point 2
- Point 3

---

## SEO & Performance — [score /10]

### Strengths
- Point 1
- Point 2

### Improvements
- Point 1 (actionable, specific)
- Point 2
- Point 3

---

## Tech Stack
| Category | Detected |
|---|---|
| Framework / Platform | … |
| CMS | … |
| Analytics | … |
| Chat / Support | … |
| Fonts | … |
| CDN / Hosting | … |
| Other tools | … |

---

## Priority Actions
Top 5 highest-impact improvements across all categories:

1. **[Action title]** — [why it matters and how to fix it]
2. **[Action title]** — …
3. **[Action title]** — …
4. **[Action title]** — …
5. **[Action title]** — …

---

## Overall Score: [X/10]

---

## Step 4 — Offer Google Docs export

After the report, say:

> "Review complete. Want me to save this to Google Docs? I can push it via n8n — just say yes."

If the user confirms, POST to the n8n webhook using Bash:

```bash
curl -s -X POST "https://primary-n8n-b0f8.up.railway.app/webhook/website-review" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "<reviewed url>",
    "title": "Website Review: <domain> — <YYYY-MM-DD>",
    "content": "<full markdown report — escape quotes properly>"
  }'
```

If the webhook returns a Google Doc URL, share it with the user.
If it returns a 404 or error, tell the user: "The Google Docs workflow isn't set up in n8n yet — I can build it if you'd like."
