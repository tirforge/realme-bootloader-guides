# Realme Bootloader Guides

Step-by-step bootloader unlock guides for Realme phones, published as a
single-file static site — no build step, no framework, just HTML.

**Live site:** https://tirforge.github.io/realme-bootloader-guides/
(formerly repo `gt3` — the name `gt3` came from the GT Neo 3 guide below)

> ⚠️ Bootloader unlocking can void your warranty, wipe your data, and brick
> your device if done wrong. Both guides start with a big warnings section —
> read it before touching anything, and follow each step exactly.

## Pages in this repo

| file | guide | covers |
|---|---|---|
| `index.html` | Realme GT Neo 3 — Unlock Bootloader | warnings, how the exploit works, requirements, checking the active slot, post-unlock steps, stock firmware OTAs, custom ROMs, IMEI/NV-data restore, troubleshooting, resources |
| `realme-c71.html` | Realme C71 — Bootloader Unlock & GSI Guide | warnings, key facts, how CVE-2022-38694 works, flashing a GSI, GSI bug ranking for Unisoc UMS9230, the mikasagsifixed GSI fix module, stock firmware, hard-brick recovery, troubleshooting, resources |

Section order in each guide:

**GT Neo 3 (`index.html`)**
1. Critical — Read Before Starting
2. Important Notes
3. How the Exploit Works
4. What You Need
5. Check Active Slot
6. What to Do After Unlocking
7. Stock Firmware OTAs
8. Custom ROMs
9. How to Restore IMEI / NV Data
10. Troubleshooting
11. Resources

**Realme C71 (`realme-c71.html`)**
1. Critical — Read First
2. Key Facts
3. How CVE-2022-38694 Works
4. Flashing a GSI
5. GSI Bug Ranking — Unisoc UMS9230
6. mikasagsifixed — GSI Bug Fix Module
7. Stock Firmware
8. Hard Brick Recovery
9. Troubleshooting
10. Resources

## Tech

- Plain HTML files with inline CSS — open in any browser, nothing to install
- Dark theme defined with CSS variables at the top of each file
  (`--bg`, `--surface`, `--accent`, `--accent2`, …) — change them to re-theme
- Inter font from Google Fonts; everything else (layout, cards, code blocks,
  warning callouts) is hand-written CSS in the same file
- No JavaScript build, no dependencies to audit — view source = what you see

## Run locally

```bash
git clone https://github.com/tirforge/realme-bootloader-guides.git
cd realme-bootloader-guides
# either just open the files:
#   index.html        (GT Neo 3 guide)
#   realme-c71.html   (C71 guide)
# or serve them:
python3 -m http.server 8000
# → http://localhost:8000/          GT Neo 3 guide
# → http://localhost:8000/realme-c71.html
```

## Hosting (GitHub Pages)

This repo is public and Pages is enabled (legacy deploy, `main` branch,
root folder), so pushing to `main` publishes automatically:

- https://tirforge.github.io/realme-bootloader-guides/ — GT Neo 3 guide
- https://tirforge.github.io/realme-bootloader-guides/realme-c71.html — C71 guide

To host it yourself anywhere static (Netlify, Vercel, any web server),
copy the two `.html` files as-is. There is no build command.

## Editing the guides

Each guide is one self-contained file:

1. Title/heading live in `<title>` and the `<h1>` near the top — keep them
   in sync when retitling.
2. Content is a stack of `<section>`-style blocks, one per `<h2>`. To add a
   step, copy an existing block and change its heading/body.
3. Keep the warning callouts (red/amber boxes) at the top — they are the
   safety part of the guide, not decoration.
4. Commands belong in the styled code blocks; keep fastboot/adb commands
   copy-paste exact (flags and slot letters matter).
5. After editing, open the file locally and skim the whole page before
   pushing — a wrong command in a guide is worse than a typo.

## Adding a guide for another phone

1. Copy `realme-c71.html` to `<phone-slug>.html` (e.g. `realme-x50.html`).
2. Change `<title>`, `<h1>`, and `--accent` colour so guides are tellable apart.
3. Rewrite the sections in the same order of safety-first → steps →
   recovery → troubleshooting.
4. Link it from this README's table and from `index.html` if you want it
   discoverable from the landing guide.

## Disclaimer

Guides are provided as-is for educational/reference purposes. Unlocking a
bootloader and flashing firmware/GSIs carries real brick and data-loss risk
and may void warranty. CVE/exploit behaviour varies by firmware build —
check the guide's notes for your exact variant before proceeding.
