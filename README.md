# Realme Bootloader Guides

Step-by-step bootloader unlock guides for Android phones, published as
single-file static pages — no build step, no framework, just HTML.

**Live site:** https://tirforge.github.io/realme-bootloader-guides/

> ⚠️ Bootloader unlocking can void your warranty, wipe your data, and brick
> your device if done wrong. Every guide starts with warnings — read them
> before touching anything, and follow each step exactly for your model.

## What's inside

| file | what it is |
|---|---|
| `index.html` | **Hub website** (`/`) — phone explorer cards, 2026 current-situation box, universal checklist + process, condensed 2026 brand table, all-phones notes, universal troubleshooting |
| `gt-neo-3.html` | **Realme GT Neo 3 guide** (`/gt-neo-3.html`) — warnings, how the ENG-preloader exploit works, requirements, active-slot check, 9-step unlock, post-unlock steps, Magisk rooting, stock OTAs + rollback packages, custom ROMs, ROM & recovery (official OTA source / SP Flash Tool auth caveat), IMEI/NV restore, troubleshooting, resources |
| `realme-c71.html` | **Realme C71 guide** (`/realme-c71.html`) — verified specs (RMX5303, Unisoc T7250), honest unlock status: **no verified unlock method for RMX5303 yet** (CVE-2022-38694 family context marked unverified), official firmware path (Realme support pages, `.pac` + ResearchDownload), partition/root/recovery status |
| `xiaomi-poco.html` | **Xiaomi / POCO (HyperOS) guide** (`/xiaomi-poco.html`) — official Global regime: Community quota apply (00:00 Beijing), account+device binding (SIM data, Wi-Fi off), wait, Mi Unlock on PC; verified model table (peridot, houji, aurora, fuxi, marble, duchamp, garnet, earth); Recovery ROM vs Fastboot ROM + MiFlash; HyperOsSniper explained (quota-timing helper, not an unlocker) |
| `rooting.html` | **Rooting page** (`/rooting.html`) — Magisk vs KernelSU vs APatch comparison, boot vs init_boot rule, 2026 current-situation box, Play Integrity reality (BASIC vs DEVICE/STRONG, May 2025 hardware-backed change) |
| `hiding-root.html` | **Hiding Root page** (`/hiding-root.html`) — Magisk DenyList / KernelSU Umount / APatch Exclude mechanisms, Shamiko (legacy) vs ZygiskNext/ReZygisk, conflict matrix, PlayIntegrityFork + TrickyStore concepts (no keybox sourcing), setup outlines from official docs, per-app reality, risks |
| `NOTES.md` | **All-phones notes (deep text)** — long-form companion to the hub notes: backups, A/B slots, OTAs, relocking dangers, IMEI/baseband, brand differences, recovery. Content preserved in the 2026 redesign; hub carries the integrated version |

Start at the hub (`index.html`), read the all-phones notes, then open the
guide for your exact model. Every phone page shares the same header tabs
(Home · GT Neo 3 · C71 · Xiaomi/POCO · Rooting · Hiding Root), the same dark
theme (CSS variables at the top of each file), spec cards, download buttons
(official links only), and numbered step-pill navigation.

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
# → http://localhost:8000/realme-c71.html · /xiaomi-poco.html · /rooting.html · /hiding-root.html
```

## Hosting

GitHub Pages is enabled on this repo (legacy deploy, `master` branch, root
folder), so pushing to `master` publishes automatically. Existing URLs
(`/` and `/gt-neo-3.html`) are unchanged; the new pages live at
`/realme-c71.html`, `/xiaomi-poco.html`, `/rooting.html`, `/hiding-root.html`.

To host anywhere else static (Netlify, Vercel, any web server), copy the
`.html` files as-is — there is no build command.

## Tech

- Plain HTML files with inline CSS; shared dark theme via CSS variables
  (`--bg`, `--surface`, `--accent`, …) at the top of each file, evolved from
  the original GT Neo 3 theme (site-nav tabs, step pills, spec cards,
  focus-visible states, `prefers-reduced-motion` support)
- Inter font from Google Fonts; one tiny inline copy-button script; nothing
  to install. Pages work from `file://` with no server.

## Editing the guides

1. Keep `<title>` and `<h1>` in sync when retitling; keep the shared
   header-tab nav (`.site-nav`) and footer links in sync across pages.
2. Content is a stack of sections, one per `<h2>`/step-card — copy a block
   to add steps. Step pills (`ol.step-pills`) link to section/step `id`s.
3. Keep warning callouts at the top of each guide; they are the safety part.
4. Commands go in the styled code blocks; keep fastboot/adb commands exact.
5. Never invent specs, codenames, model numbers or download URLs — only
   verified values, or mark them clearly "being verified" / UNVERIFIED.
6. Open the page locally and skim it fully before pushing.

## Adding a guide for another phone

1. Copy `gt-neo-3.html` to `<phone-slug>.html` (e.g. `realme-x50.html`).
2. Change `<title>`, `<h1>`, spec-card values and step pills to verified data.
3. Rewrite sections in safety-first order; link universal notes to the hub
   (`index.html#notes`) / `NOTES.md` instead of duplicating them.
4. Add a card on the hub page (`index.html` → "Choose Your Phone Guide"),
   a nav tab (`.site-nav` in every page), and a row in the table above.

## Documentation library

- [docs/phones.md](docs/phones.md) — one-page collection of every covered phone (model, codename, chipset, unlock status, root partition) linked to its guide and research section.
- [docs/research/](docs/research/) — verified Dec 2026 research library behind the guides (phone data, worldwide rooting/integrity status, ROM/recovery links, GitHub sources, HyperOsSniper notes); indexed in [docs/README.md](docs/README.md).

## Disclaimer

Guides are provided as-is for educational/reference purposes. Unlocking a
bootloader and flashing firmware carries real brick and data-loss risk and
may void warranty. Behaviour varies by exact model and firmware build —
always check your variant before proceeding.
