# bitnative.com — Wayback Machine backup

A point-in-time mirror of [bitnative.com](https://www.bitnative.com), reconstructed from the Internet Archive's Wayback Machine after the WordPress database on the original host (Bluehost) was lost.

## Layout

- `site/` — raw HTML + assets, downloaded from the Wayback Machine. The most-recent successful (HTTP 200) capture of each unique URL. Browseable locally — open `site/www.bitnative.com/index.html`.
- `meta/` — the CDX manifests used to drive the capture and the capture notes.

This repo is the **durable source of truth** for the site's content. Don't edit `site/` in place — treat it as immutable archive. Any rebuild (e.g., migration to a static-site generator) should derive new files alongside, not modify the mirror.

## Re-running the capture

The download is resumable; running again only fetches missing files.

```bash
brew install ruby
export PATH="/opt/homebrew/opt/ruby/bin:/opt/homebrew/lib/ruby/gems/4.0.0/bin:$PATH"
gem install wayback_machine_downloader_straw

wayback_machine_downloader https://www.bitnative.com \
  --page-requisites \
  --local \
  --concurrency 5 \
  --directory ./site
```

See `meta/capture-notes.md` for full provenance.
