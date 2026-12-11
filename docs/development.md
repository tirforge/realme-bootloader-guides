# Development — realme-bootloader-guides

Bootloader unlock guides as single-file static pages: hub (`index.html`),
phone guides (`gt-neo-3.html`, `realme-c71.html`, `xiaomi-poco.html`),
`rooting.html`, `hiding-root.html`, and all-phones notes (`NOTES.md`).

## Commands (from this repo's manifests)

- Static site: open `index.html` in a browser, or `python3 -m http.server 8000`
- No build, no dependencies to install (Inter font via Google Fonts CDN).

## Editing

- Keep changes scoped; read the nearest README/manifest before editing a subsystem.
- Keep the shared `.site-nav` tabs, step-pill anchors (`ol.step-pills` →
  section ids) and footer links in sync across all six pages.
- Only verified specs/links; mark anything unverified "being verified".
- Regenerate this docs folder when layout or run commands change (it mirrors the committed tree at generation time).
- Published site: this repo is served via GitHub Pages — pushes to the default branch publish automatically.
