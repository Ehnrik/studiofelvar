# studiofelvar.com

Static one-page site. No build step — Cloudflare serves these files as-is.

## Update the live site
1. Replace the repo contents with this folder's contents (keep the same structure).
2. Commit to `main`.
3. Cloudflare redeploys automatically; check the Worker's Deployments tab.
4. Hard-reload the site (Cmd+Shift+R) — the old version caches.

## Files
- `index.html` — the whole site (inline styles, one inline script)
- `favicon.svg` — F monogram
- `wrangler.toml` — tells Cloudflare the repo root is a static asset directory
- `assets/` — artwork and the awards photo
- `robots.txt`, `sitemap.xml`

## Changes (Nov 2026)
- Removed template-style details: monospace labels, 01–06 numbering, scroll animations.
- Bigger headline, project titles and descriptions; wider videos.
- Credit columns top-aligned; podcast artwork no longer cropped at medium widths.
- Instagram link in the footer; structured data for search engines.

## Still to do
- Add Manuela Menzi Studio once the video file arrives.
