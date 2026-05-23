# Capture notes

## Provenance

- **Source:** Internet Archive Wayback Machine (CDX server + replay).
- **Capture date:** 2026-05-23
- **Tool:** [`wayback_machine_downloader_straw`](https://rubygems.org/gems/wayback_machine_downloader_straw) v2.4.7 (actively-maintained fork of the unmaintained `hartator/wayback-machine-downloader`).
- **Ruby:** 4.0.5 (Homebrew).

## Command

```bash
wayback_machine_downloader https://www.bitnative.com \
  --local \
  --concurrency 3 \
  --directory ./site
```

Flag rationale:
- `--local` — rewrite URLs in the captured HTML to relative paths so the mirror browses without a server.
- `--concurrency 3` — gentle on the Internet Archive (an initial run at concurrency 5 hit 429 rate-limit errors).
- No `--from`/`--to` — by default the tool collapses by digest and keeps the latest capture per unique URL, which is what we want.
- **No `--page-requisites`.** An initial attempt with this flag generated thousands of malformed CDX lookups (e.g., `https://www.bitnative.com/2020/08/19/post-slug/wp-content/themes/.../foo.css` — protocol-relative URLs resolved against the post path instead of the site root) and tripped severe rate-limiting. The site's own assets are already captured under the `bitnative.com` domain CDX, so dropping the flag keeps fidelity for 99% of assets; only cross-domain assets (Gravatar avatars, Google Fonts CDN, jQuery CDN) are lost.

## Inventory (pre-capture)

From the CDX server, filtered to `statuscode=200` and collapsed by `urlkey`:

- **1,549** unique URLs ever captured under `bitnative.com/*`.
- **12,986** total successful snapshots across time.
- Mime distribution (unique URLs):
  - 595 `text/html`
  - 228 images (122 PNG, 97 JPEG, 9 GIF)
  - 172 JS (140 `application/javascript` + 32 `text/javascript`)
  - 125 `text/css`
  - 162 `text/xml`, 95 `application/rss+xml`
  - 133 `application/json`

Earliest snapshot: **2012-08-28**. Most-recent samples in CDX: **2024-12** (200-OK).

Manifests:
- `meta/cdx-unique-urls.json` — one row per unique URL (collapsed by `urlkey`). The download target.
- `meta/cdx-all-snapshots.json` — every successful capture across time. Reference only.

## Alternatives that were ruled out

- Google Cache (retired Sep 2024) and Bing Cache (retired Dec 2024).
- `archive.today` — on-demand archive only; no broad historical coverage of this site.
- Common Crawl — monthly crawls, sparse for low-traffic personal sites.
- Memento aggregator (timetravel.mementoweb.org) — decommissioned Sep 2025.
- Bluehost backups — host retention is typically ~30 days; not viable months after the loss.

## Capture results

- **1,499 of 1,565 expected files saved** (95.8% capture rate).
- **106 MB on disk.**
- **1,021 HTML pages.** Of these, 439 are canonical (no query-string variant), 582 are `__qXXX/index.html` variants — same logical page accessed via different query strings (`?replytocom=N`, `?share=email`, `?ref=...`). The variant directories can be pruned with `find site -type d -name '__q*' -exec rm -rf {} +` once the canonical pages are validated.
- **Asset coverage:** 128 JS, 92 CSS, ~235 images (PNG/JPG/GIF/SVG), 8 PDFs, 4 fonts (TTF/EOT), 3 PPTX presentations.
- **Failures (66 files):** all `xmlrpc.php` variants. WordPress's XML-RPC endpoint only accepts POST requests; the Wayback fetcher GETs them, producing a permanent 405. These are not content and not recoverable from any source.
- **Link integrity:** `grep -r web.archive.org site/` returns zero matches — `--local` rewrote every internal reference to a relative path.

## Post-capture HTML fix-up

The downloader's `--local` flag produced two classes of broken references that prevented images from displaying:

1. **Hostname kept as a path segment.** Absolute URLs (`https://www.bitnative.com/wp-content/uploads/...`) were rewritten to `./www.bitnative.com/wp-content/uploads/...` instead of stripping the host.
2. **Depth-unaware relative paths.** Every reference used `./foo` regardless of the page's directory depth, so `./images/mvp.jpg` from a nested post like `/2015/08/13/post/` resolved to a path that doesn't exist.

Both were fixed in a single sed pass converting all `./...` and `./www.bitnative.com/...` patterns in HTML `src=`/`href=` attributes to root-absolute (`/...`) paths. Root-absolute paths work at any depth when served via a local HTTP server.

```bash
find site -name "*.html" -print0 | xargs -0 sed -i '' \
  -e 's|="\./www\.bitnative\.com/|="/|g' \
  -e "s|='\./www\.bitnative\.com/|='/|g" \
  -e 's|="\./|="/|g' \
  -e "s|='\./|='/|g"
```

Affected 879 HTML files.

A second pass also fixed `srcset=` attributes (only `src=`/`href=` were handled in the first pass; `srcset` was rewritten by `--local` into `/www.bitnative.com/...`, with the hostname-as-directory leading slash already present). Sed pattern: `s|/www\.bitnative\.com/|/|g`.

## Recovery of Jetpack Photon CDN images

The WordPress site routed images through Jetpack's Photon CDN (`i0.wp.com` / `i1.wp.com` / `i2.wp.com`), which serves resized variants of bitnative.com images. The initial capture scoped CDX to `bitnative.com/*` and so missed the Photon-cached images entirely.

Wayback has these images cached separately under the Photon hosts:
- `i0.wp.com/www.bitnative.com/...`: 442 snapshots
- `i1.wp.com/www.bitnative.com/...`: 24 snapshots
- `i2.wp.com/www.bitnative.com/...`: 21 snapshots
- ⇒ **62 unique bare image URLs** (excluding `?resize=...` variants).

CDX manifests for these are saved to `meta/cdx-i{0,1,2}-wp-com.json`. A second-pass script identified 21 of the 62 as missing from disk and downloaded them via Wayback's `id_` raw-replay endpoint, saving each to its corresponding `wp-content/uploads/<path>`.

**Image-reference audit (post-recovery):**
- 137 unique `/wp-content/uploads/` image references in HTML (up from 121 — srcset fix exposed more).
- 111 exist on disk (81%, up from 75%).

## Thumbnail regeneration from originals

WordPress generates size-suffixed thumbnail variants (e.g., `image-300x199.jpg`, `image-150x150.png`) for each uploaded image. Many of those variants were never captured by Wayback even though the originals were. They were regenerated locally from the recovered originals using ImageMagick:

```
magick <original> -resize WxH^ -gravity center -extent WxH <variant>
```

The `^` modifier in `-resize` scales so the smaller dimension fills the target box; `-extent` then center-crops to exact dimensions. This matches WordPress's default thumbnail behavior closely enough for visual fidelity.

Of 104 `-WxH` variants referenced in HTML: 42 already on disk from Wayback, **59 regenerated from originals**, 3 unrecoverable (original also absent).

**Final image-reference coverage: 124 of 137 on disk (90%).** The 13 still missing are genuine Wayback gaps with no recoverable source — mostly Medium-imported article images, Pluralsight course screenshots, and a banner. Recoverable only from out-of-band sources (personal backups, social media, original platforms).

## External-link recovery (canonical HTML re-fetch)

The `--local` rewriter also stripped hostnames from **external** absolute URLs (Pluralsight, Twitter, GitHub, Wikipedia, etc.), turning `https://pluralsight.com/library/courses/...` into `./library/courses/...` and ultimately (after the earlier sed pass) `/library/courses/...` — which resolves locally to a 404. Pre-fix audit found 580 unique broken hrefs with totals like `/BitNative/`×1155, `/en-us/`×840, `/share/`×681.

Hostnames are unrecoverable from local content alone, so we re-fetched each canonical HTML page from Wayback's raw replay (`https://web.archive.org/web/<ts>id_/<original_url>`) — which serves the original HTML without any Wayback rewriting. Re-applied targeted local rewriting that only touches `bitnative.com` and Photon CDN URLs:

```python
# Strip bitnative.com hostname (internal links become root-absolute)
html = re.sub(r'https?://(?:www\.)?bitnative\.com(/[^"\'\s<>]*)?', fix_bn, html)
# Strip Photon prefix + query string for images
html = re.sub(r'https?://i[012]\.wp\.com/www\.bitnative\.com(/[^"\'\s<>?]+)(?:\?[^"\'\s<>,]*)?', r'\1', html)
```

All other absolute URLs (Pluralsight, Twitter, GitHub, etc.) pass through unchanged.

Worked through 255 canonical HTML pages (matched via CDX path lookup). Wayback rate-limits triggered around request ~20 with 0.3s delays; the script retries on `Connection refused` with 30s backoff and 1.5s steady-state delay between requests. Final result: **255/255 pages re-fetched and rewritten successfully**.

**Out of scope for re-fetching:** 149 RSS feed pages, 28 JSON endpoints, and 1 XML page (matched in CDX but not user-facing) — their stripped-hostname state remains but doesn't affect browsing. The 582 `__q*` query-string variant directories were also skipped (planned for pruning anyway). 6 local HTML files had no clean CDX match and remain unmodified.

## Known limitations

- Pages with very few captures may show their oldest available version, not the final published state.
- WordPress dynamic features (search, login, comment submission) won't function — the mirror is static.
- Anything that was draft, password-protected, or `noindex`'d was never visible to the Wayback crawler and is not recoverable from this source.
- Cross-domain assets (e.g., Gravatar) are fetched from Wayback if they were ever captured; otherwise links may remain broken.

## Next steps (not in this capture)

1. Convert the `site/` HTML to Markdown with front-matter for a static-site generator (Hugo/Jekyll/Astro). Use the URL path (`/YYYY/MM/DD/<slug>/`) for title-slug-date metadata; extract `<article>` / `.entry-content` for the body.
2. Re-host on a DB-free static host (GitHub Pages, Netlify, Cloudflare Pages).
3. Decide what to do with WordPress comment threads (currently embedded in each HTML page).
