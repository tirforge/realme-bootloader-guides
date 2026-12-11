# Realme Bootloader Guides

Step-by-step bootloader unlock guides for Android phones, published as a
single-file static site — no build step, no framework, just HTML.

**Live site:** https://tirforge.github.io/realme-bootloader-guides/

> ⚠️ Bootloader unlocking can void your warranty, wipe your data, and brick
> your device if done wrong. Every guide starts with warnings — read them
> before touching anything, and follow each step exactly for your model.

## What's inside

| file | what it is |
|---|---|
| `index.html` | **Hub website** — how bootloader unlocking works in general: universal checklist, step-by-step process, brand notes, notes for all phones, troubleshooting |
| `gt-neo-3.html` | **Realme GT Neo 3 guide** — warnings, how the exploit works, requirements, active-slot check, post-unlock steps, stock OTAs, custom ROMs, IMEI/NV restore, troubleshooting, resources |
| `NOTES.md` | **All-phones notes** — the long-form version of the hub's notes: backups, A/B slots, OTAs, relocking dangers, IMEI/baseband, brand differences, recovery |

Start at the hub (`index.html`), read the all-phones notes, then open the
guide for your exact model.

## How unlocking works (short version)

1. Back up everything — unlocking wipes the phone.
2. Developer options → OEM unlocking (+ any brand application step).
3. Reboot to fastboot/bootloader; confirm with `fastboot devices`.
4. Run your brand's unlock command/tool; confirm on the phone.
5. Wait through the wipe and slow first boot; verify signal/IMEI/baseband.
6. Keep stock firmware on your PC, and never relock a modified system.

Full detail: the hub page and `NOTES.md`.

## Run locally

```bash
git clone https://github.com/tirforge/realme-bootloader-guides.git
cd realme-bootloader-guides
# open index.html in a browser, or serve statically:
python3 -m http.server 8000
# → http://localhost:8000/            hub + how-to
# → http://localhost:8000/gt-neo-3.html
```

## Hosting

GitHub Pages is enabled on this repo (legacy deploy, `master` branch, root
folder), so pushing to `master` publishes automatically:

- https://tirforge.github.io/realme-bootloader-guides/
- https://tirforge.github.io/realme-bootloader-guides/gt-neo-3.html

To host anywhere else static (Netlify, Vercel, any web server), copy the
`.html` files as-is — there is no build command.

## Tech

- Plain HTML files with inline CSS; dark theme via CSS variables
  (`--bg`, `--surface`, `--accent`, …) at the top of each file
- Inter font from Google Fonts; no JavaScript files, nothing to install

## Editing the guides

1. Keep `<title>` and `<h1>` in sync when retitling.
2. Content is a stack of sections, one per `<h2>` — copy a block to add steps.
3. Keep warning callouts at the top of each guide; they are the safety part.
4. Commands go in the styled code blocks; keep fastboot/adb commands exact.
5. Open the page locally and skim it fully before pushing.

## Adding a guide for another phone

1. Copy `gt-neo-3.html` to `<phone-slug>.html` (e.g. `realme-x50.html`).
2. Change `<title>`, `<h1>`, and the `--accent` colour.
3. Rewrite sections in safety-first order; link universal notes to `NOTES.md`
   instead of duplicating them.
4. Add a card for it on the hub page (`index.html` → "Choose Your Phone Guide")
   and a row in the table above.

## Disclaimer

Guides are provided as-is for educational/reference purposes. Unlocking a
bootloader and flashing firmware carries real brick and data-loss risk and
may void warranty. Behaviour varies by exact model and firmware build —
always check your variant before proceeding.
