# Architecture — realme-bootloader-guides

Bootloader unlock guides as single-file static pages with inline CSS (no
build step): hub (`index.html`), phone guides (`gt-neo-3.html`,
`realme-c71.html`, `xiaomi-poco.html`), `rooting.html`, `hiding-root.html`,
and all-phones deep notes (`NOTES.md`).

## Layout (top two levels, sensitive filenames omitted)

- `NOTES.md`
- `README.md`
- `index.html` (hub at `/`)
- `gt-neo-3.html`
- `realme-c71.html`
- `xiaomi-poco.html`
- `rooting.html`
- `hiding-root.html`
- `docs/` (this folder)

## Entry points & shape

- Top-level entries: NOTES.md, README.md, index.html, gt-neo-3.html,
  realme-c71.html, xiaomi-poco.html, rooting.html, hiding-root.html
- Languages (GitHub): HTML
- Detected entry files: index.html
- Shared structure per page: `.site-nav` header tabs, spec cards and
  download buttons on phone pages, `ol.step-pills` anchor navigation,
  `.site-footer`, dark theme via CSS variables (evolved from the original
  GT Neo 3 theme), one inline copy-button script.

## Where to look next

- Repo root README for the project's own narrative/history and page map.
- Manifests named in getting-started.md for exact dependencies/commands.
