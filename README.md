# NW Georgia Weatherization Guide

SEO microsite ranking the top 10 weatherization and insulation contractors in Northwest Georgia.

**Status:** live — deployed on GitHub Pages at https://shylohchavez.github.io/nw-georgia-weatherization-guide/

## What it is

A single-page static microsite targeting local search terms around weatherization, insulation, and energy efficiency in NW Georgia (Calhoun, Dalton, Rome, Chatsworth, and surrounding counties). It ranks 10 contractors, features Anderson Heating, Air & Insulation as #1, and drives calls / site visits to johnandersonservice.com.

Key features:
- Schema.org markup (ItemList + LocalBusiness + FAQPage)
- Optimized title, meta description, Open Graph tags
- Mobile-responsive, fast-loading (no build step, single HTML file)
- FAQ section, methodology section, strong CTAs

## How to run / deploy

No build step required. It is a self-contained HTML file.

**Local preview:**
```bash
# Any static server works, e.g.:
npx serve .
# or
python3 -m http.server 8080
```

**Deploy:**
- GitHub Pages (already active — push to `main`, served from `/`)
- Netlify / Vercel — drag-and-drop the repo or connect via Git
- Cloudflare Pages — connect repo, no build command needed

**After deploying to a custom domain**, update the canonical URL and `og:url` in `index.html`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Full site — self-contained, production-ready |
| `robots.txt` | Allows all crawlers, points to sitemap |
| `sitemap.xml` | Single-page sitemap for Search Console |

## Next steps

1. Submit sitemap to Google Search Console
2. Add real photos (CompanyCam before/after shots)
3. Link from main site footer / blog
4. Monitor rankings for target keywords

## Tags

`seo` `local-seo` `static-site` `georgia` `weatherization` `insulation` `anderson-hai`
