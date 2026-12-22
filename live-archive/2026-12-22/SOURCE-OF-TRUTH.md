# DATORA sales page — source of truth (written 2026-12-22)

## The live page is the source
- Live: https://datora.pages.dev
- Exact copy of what is live: `datora-site-live-2026-12-22.zip` (same folder as this note)
  - zip sha256: 57af6c43bc6533f2dcf9aa4d371f6d54...
  - inside, `index.html` sha256 == the live page sha256: 4026b4ee6855fd010b15...  (size 161542)
  - 5 files: index.html (161542) · 404.html (1,666) · robots.txt (70) · sitemap.xml (267) · og.jpg (39,131)

## The GitHub repo is NOT for publishing
`datora-app-eg/datora-site` holds a different, older variant of the page:
- canonical + og:url point at `datora-app-eg.github.io/datora-site/` instead of `datora.pages.dev`
- no `noindex` meta
- different typography (h1 weight/line-height) and a proof-strip variant

Deploying that repo would silently revert today's fixes and change the design.
**Status: not for publishing** until someone reconciles it with the live page.

## How the project deploys
The Cloudflare Pages project `datora` is a **direct-upload** project, not git-connected.
Every deployment replaces the whole asset set, so all files must be uploaded together
(the dashboard accepts a zip; a single-file upload replaces everything else).

## What changed in this deployment (2026-12-22)
1. `noindex` removed from the meta.
2. `404.html` added (real 404 status for unknown paths, previously 200 + home page).
3. `robots.txt` and `sitemap.xml` added.
4. A SmartScreen line under the download button: exact version 0.4.20, official source
   (github.com/datora-app-eg/datora-download/releases/tag/v0.4.20), the live asset's
   SHA-256 (cb188b49...7c248c1c), and a WhatsApp support path. No "More info / Run anyway"
   instructions anywhere.
5. `og.jpg` added (the page referenced /og.jpg but it did not exist and returned the home page).
6. `JSON-LD` added: one `SoftwareApplication` block (name, applicationCategory, operatingSystem,
   softwareVersion 0.4.20, description copied from the page's own meta description, url, downloadUrl).
   No aggregateRating, no review, no offers, no price - the page states no price and has no ratings.

## Rule for future edits
Start from the zip in this folder, never from the repo. Change only what was asked, upload
all files together, then verify live: 200 on /, 404 on a wrong path, robots and sitemap 200
with the right content, no `noindex`, and the download button still landing on the current
release asset.

## Refresh log
- 2026-12-22 (after the JSON-LD deploy): archive updated to the live page, sha256 4026b4ee6855fd010b1546afd795014e4fdec101c04ff42b00b45682fa9eca4b, 161542 bytes.
