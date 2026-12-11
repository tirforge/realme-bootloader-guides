# Verified GitHub sources for the bootloader-unlock / rooting guides site

- **Verified:** Dec 2026 (2026-12-11), via the GitHub API.
  Every repo below marked **OK** resolved on GitHub at verification time.
  Stars / pushed-at are a snapshot of that moment and will drift.
- **Rule:** nothing is listed as a linkable repo unless the GitHub API resolved it.
  Guesses that returned *Could not resolve to a Repository* are listed
  explicitly as missing/dead, never silently dropped.
- **License:** GitHub `licenseInfo.key` converted to SPDX where a standard
  key exists (`gpl-3.0` → GPL-3.0, `apache-2.0` → Apache-2.0,
  `bsd-3-clause` → BSD-3-Clause, `mit` → MIT, `agpl-3.0` → AGPL-3.0);
  `none` = GitHub reports no license; `Other` = GitHub reports a non-standard
  license object.
- Companion notes in this folder: [phones-realme-xiaomi.md](phones-realme-xiaomi.md),
  [rooting-world-2026.md](rooting-world-2026.md), [hiding-root-2026.md](hiding-root-2026.md), [rom-recovery-links.md](rom-recovery-links.md),
  [hyperos-sniper-notes.md](hyperos-sniper-notes.md). Repo names already cited there were verified
  first; those not resolving are flagged in §8 / §9.

Counts of **verified OK rows in tables:** Cat 1 = 9, Cat 2 = 9, Cat 3 = 14,
Cat 4 = 7, Cat 5 = 20, Cat 6 = 5, Cat 7 = 3 (+ 2 not-on-GitHub notes).

---

## 1. Rooting cores

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| topjohnwu/Magisk | https://github.com/topjohnwu/Magisk | 64715 | GPL-3.0 | 2026-12-11 | Official Magisk. Primary root suggestion, releases link. |
| tiann/KernelSU | https://github.com/tiann/KernelSU | 21736 | GPL-3.0 | 2026-12-11 | Official KernelSU (LKM since v3). |
| bmax121/APatch | https://github.com/bmax121/APatch | 8310 | GPL-3.0 | 2026-12-09 | Official APatch (KernelPatch-based). |
| KernelSU-Next/KernelSU-Next | https://github.com/KernelSU-Next/KernelSU-Next | 5147 | GPL-3.0 | 2026-12-11 | KernelSU fork named in companion research; SUSFS line. Label fork, not official. |
| SukiSU-Nova/SukiSU-Nova | https://github.com/SukiSU-Nova/SukiSU-Nova | 7764 | GPL-3.0 | 2026-11-17 | SukiSU (formerly SukiSU-Ultra). `SukiSU-Ultra/SukiSU-Ultra` redirects here — link the new name. Label fork. |
| MoYiha/Wild_KSU | https://github.com/MoYiha/Wild_KSU | 0 | GPL-3.0 | 2026-12-06 | WildKSU fork of KernelSU-Next. Exists, is a fork, 0 stars — do not present as established; own README says testing/unstable (per the companion note). |
| vvb2060/Magisk | https://github.com/vvb2060/Magisk | 1337 | GPL-3.0 | 2026-11-07 | vvb2060's Magisk fork (Magisk Alpha lineage per companion research; GitHub description is just "A Magic Mask…", isFork=true). No separate official "Alpha" release repo found — see §9. |
| NanashiTheNameless/Magisk-Kitsune | https://github.com/NanashiTheNameless/Magisk-Kitsune | 8 | GPL-3.0 | 2025-08-24 | **ARCHIVED.** Kitsune successor found by search. Do not recommend as current; original HuskyDG repos do not resolve (see below). |
| fynks/awesome-kernelsu | https://github.com/fynks/awesome-kernelsu | 133 | MIT | 2026-12-10 | Optional: curated KernelSU/fork list cited in companion research. Not a root tool itself. |

Not resolving (checked, do not link): `HuskyDG/Magisk-Kitsune` — missing;
`HuskyDG/Magisk-Delta` — missing. (The companion note reported original Kitsune
archived Aug 2025; on GitHub today those two names return Not Found.)

## 2. Hiding / integrity

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| LSPosed/LSPosed | https://github.com/LSPosed/LSPosed | 25912 | GPL-3.0 | 2026-10-14 | LSPosed framework (Xposed). Source repo for the Shamiko team. |
| LSPosed/LSPosed.github.io | https://github.com/LSPosed/LSPosed.github.io | 6386 | none | 2026-07-29 | **Shamiko's real release home.** `gh release list` verified: latest is Shamiko 1.2.5 (`shamiko-414`, 2025-06-18); no newer Shamiko release. Repo pushed-at is the .github.io site, not Shamiko itself. Present Shamiko as legacy/unmaintained (absorbed into ZygiskNext 1.3.0 per hiding-root-2026.md), link releases only. Closed-source, no license. |
| Dr-TSNG/ZygiskNext | https://github.com/Dr-TSNG/ZygiskNext | 11419 | none | 2026-11-08 | Standalone Zygisk for KernelSU/APatch, Shamiko successor. Link releases page; never mirror ZIP (closed-source since v4-0.9.2). |
| PerformanC/ReZygisk | https://github.com/PerformanC/ReZygisk | 4224 | AGPL-3.0 | 2026-12-11 | Open-source Zygisk alternative (auditable — the honest contrast to closed ZygiskNext). |
| JingMatrix/NeoZygisk | https://github.com/JingMatrix/NeoZygisk | 2723 | GPL-3.0 | 2026-11-10 | ptrace-based open-source Zygisk provider named in companion research. |
| 5ec1cff/TrickyStore | https://github.com/5ec1cff/TrickyStore | 6550 | none | 2025-11-30 | Keystore attestation module. Link repo/releases for the concept; **never** link keyboxes (see hiding-root-2026.md §3.2). Closed-source since 1.1.0. |
| osm0sis/PlayIntegrityFork | https://github.com/osm0sis/PlayIntegrityFork | 4771 | GPL-3.0 | 2026-12-05 | Maintained PIF fork (of chiteroman's, isFork=true). Link as the current PIF-lineage option. |
| KOWX712/PlayIntegrityFix | https://github.com/KOWX712/PlayIntegrityFix | 4304 | GPL-3.0 | 2026-12-11 | Maintained PIF fork (`inject-s` line; isFork=true, preserves original chiteroman branches/tags). Alternative lineage — link one PIF fork per page, not both as "the" fix. |
| kdrag0n/safetynet-fix | https://github.com/kdrag0n/safetynet-fix | 6362 | MIT | 2023-06-22 | Historical SafetyNet-fix ancestor. Historical mention only; SafetyNet is dead. |

Dead/gone (verified): `chiteroman/PlayIntegrityFix` — **does not resolve**
(404/deleted, matches companion finding "original PIF no longer online").
Do not link it. PlayIntegrityFix-NEXT — **no verified repo found** (searches
for `PlayIntegrityFix-NEXT`, `PlayIntegrityFix NEXT`, `pif-next` found only
unrelated `x1337cn/AutoPIF-Next`, a different tool). See §9.

## 3. Realme GT Neo 3 (RMX3561 / RMX3563, MT6895) unlock stack

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| bkerler/mtkclient | https://github.com/bkerler/mtkclient | 1700 | GPL-3.0 | 2026-11-25 | MediaTek BROM flash/repair utility. The MTK tool to link; note OPlus signed-DA caveat from companion research. Already linked in the GT Neo 3 guide page — still valid. |
| shomykohai/penumbra | https://github.com/shomykohai/penumbra | 555 | AGPL-3.0 | 2026-12-08 | "MTK flash tool written in rust" — the Penumbra found by search. Modern mtkclient alternative; **not** GT-Neo-3-specific, no RMX3561 page verified. |
| shomykohai/mtk-payloads | https://github.com/shomykohai/mtk-payloads | 74 | AGPL-3.0 | 2026-12-07 | Download-Agent payloads companion to Penumbra. Advanced/reference only. |
| xiaomi-mediatek-devs/mt6895_eng_preloaders | https://github.com/xiaomi-mediatek-devs/mt6895_eng_preloaders | 19 | none | 2024-04-13 | ENG-preloader collection for MT6895 (same SoC family as GT Neo 3, but these are Xiaomi-device preloaders). Reference for how the ENG-preloader method works; **not** an RMX3561 unlock package. |
| Thundergod-thor/Gtneo3-bootloader_unlock | https://github.com/Thundergod-thor/Gtneo3-bootloader_unlock | 0 | none | 2026-07-17 | Repo behind the ENG-preloader unlock page linked from this site (thundergod-thor.github.io/Gtneo3-bootloader_unlock = HTTP 200). Package hosted off-site (OneDrive per the companion note); integrity unverified — link only with the companion note's hard-brick warnings. |
| almightygodthor/gtneo3-docs | https://github.com/almightygodthor/gtneo3-docs | 0 | none | 2025-12-08 | GT Neo 3 docs site repo. **Renamed** from `ninjahunter1357/gtneo3-docs` (GitHub 301-redirects repo; new Pages URL almightygodthor.github.io/gtneo3-docs/ = 200, old ninjahunter1357.github.io URL = **404 — dead link in gt-neo-3.html**). |
| ssut/payload-dumper-go | https://github.com/ssut/payload-dumper-go | 3672 | Apache-2.0 | 2026-09-23 | Recommended payload.bin dumper (extract boot/init_boot from OTA). |
| vm03/payload_dumper | https://github.com/vm03/payload_dumper | 1805 | none | 2025-04-18 | Classic Python payload dumper. Alternative link. |
| 5ec1cff/payload-dumper | https://github.com/5ec1cff/payload-dumper | 850 | none | 2026-04-03 | Payload-dumper by the TrickyStore author. Alternative link. |
| wanghaobai/android_device_Realme_ossi | https://github.com/wanghaobai/android_device_Realme_ossi | 4 | none | 2022-09-04 | TWRP tree for GT Neo3 ("ossi" naming — companion note warns ossi likely = OPlus SI platform, not a safe codename). Link only with that warning. |
| Realme-GT-Neo-3/android_device_realme_lisaa | https://github.com/Realme-GT-Neo-3/android_device_realme_lisaa | 1 | none | 2025-03-27 | `lisaa` device tree (community org named for the phone). |
| almightygodthor/android_device_realme_lisaa | https://github.com/almightygodthor/android_device_realme_lisaa | 1 | none | 2026-03-29 | "Device Tree for Realme GT Neo 3" (`lisaa`). Most recently pushed of the three lisaa trees. |
| Thundergod-thor/android_device_realme_lisaa | https://github.com/Thundergod-thor/android_device_realme_lisaa | 0 | none | 2025-10-19 | Third `lisaa` tree found by search. Same author as the unlock page above. |
| Anurag1255/android_device_realme_ossi | https://github.com/Anurag1255/android_device_realme_ossi | 0 | none | 2026-09-11 | Second `ossi` tree. Same ossi-codename caveat. |

Searches with **no solid repo**: `RMX3561 unlock` → none; `mt6895 unlock` →
none; `penumbra mtk preloader` → none (Penumbra above is a generic MTK tool);
`unlockbt` → none. `LineageOS/android_device_realme_lisaa` and
`crdroidandroid/android_device_realme_lisaa` — **both missing** (the SourceForge
LineageOS/crDroid/EvolutionX `lisaa` builds in companion research have no
device repo under those ROM orgs on GitHub).

## 4. Realme C71 (RMX5303, Unisoc T7250 / UMS9230E)

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| FACKER1488/android_device_realme_rmx5303 | https://github.com/FACKER1488/android_device_realme_rmx5303 | 0 | Apache-2.0 | 2026-10-19 | Only RMX5303 device tree found. Source-only (OrangeFox/TWRP building, no prebuilt images, fastboot-boot disabled per the companion note). Link as "developer-only source tree, no release build". |
| TomKing062/CVE-2022-38694_unlock_bootloader | https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader | 668 | none | 2025-06-14 | Original Unisoc CVE-2022-38694 exploit repo. Family-level context only — **no RMX5303-specific package verified** (companion note §2). High brick risk; do not present as a C71 how-to. |
| TomKing062/CVE-2022-38691_38692 | https://github.com/TomKing062/CVE-2022-38691_38692 | 121 | none | 2025-08-22 | Persistent-bypass companion repo linked from the 38694 repo. Same caveat. |
| Alephgsm/CVE-2022-38694_unlock_bootloader | https://github.com/Alephgsm/CVE-2022-38694_unlock_bootloader | 4 | none | 2023-06-17 | Fork cited in companion research (isFork=true). Prefer TomKing062 original. |
| AureliusIvan/ubl-itel-s23 | https://github.com/AureliusIvan/ubl-itel-s23 | 8 | none | 2026-03-04 | CVE unlock on a *different* UMS9230 phone (Itel S23/T606). Example of per-device loaders only — not C71. |
| patrislav1/unisoc-unlock | https://github.com/patrislav1/unisoc-unlock | 173 | none | 2026-07-20 | "Python tool to (un)lock a Unisoc/Spreadtrum Android bootloader." Generic Unisoc tooling link; per-model support unverified for RMX5303. |
| realme-kernel-opensource/android_kernel_realme_ums9230 | https://github.com/realme-kernel-opensource/android_kernel_realme_ums9230 | 0 | Other | 2026-09-07 | Realme kernel-opensource org's UMS9230 kernel. Reference/source only. |

**No verified repo found:** `UnisocReader` (search → none — do not link a
repo by that name); `android_device_realme_RE60B8` (search `RE60B8` → none;
RE60B8 is the on-device codename from companion research, no tree under it);
any RMX5303-specific unlock/flash package. ResearchDownload/UpgradeDownload
have no official GitHub repo (third-party mirrors only, per
rom-recovery-links.md §3).

## 5. Xiaomi / POCO HyperOS

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| tirforge/HyperOsSniper | https://github.com/tirforge/HyperOsSniper | 0 | MIT | 2026-12-11 | **Site author's repo.** Android app automating the Global HyperOS bootloader-quota application (fires at 00:00 Beijing quota reset; does not unlock/flash anything). One line on xiaomi-poco page. |
| JoshRob297/hyperos-bl-sniper | https://github.com/JoshRob297/hyperos-bl-sniper | 2 | MIT | 2026-12-09 | Upstream PC tool HyperOsSniper is ported from. Optional credit link. |
| LineageOS/android_device_xiaomi_peridot | https://github.com/LineageOS/android_device_xiaomi_peridot | 4 | none | 2026-11-17 | POCO F6 / Redmi Turbo 3 (`peridot`) — official LineageOS tree. |
| crdroidandroid/android_device_xiaomi_peridot | https://github.com/crdroidandroid/android_device_xiaomi_peridot | 6 | none | 2026-10-18 | crDroid peridot tree ("based on Official - Lineage"). |
| AzzyC/ofox_device_xiaomi_peridot | https://github.com/AzzyC/ofox_device_xiaomi_peridot | 6 | none | 2026-11-12 | OrangeFox peridot tree; description says official tree moved to gitlab.com/OrangeFox/device/peridot_new — GitHub copy is a mirror/staging. |
| lolipuru/android_device_xiaomi_houji | https://github.com/lolipuru/android_device_xiaomi_houji | 37 | none | 2026-12-02 | Xiaomi 14 (`houji`) community tree (highest-star found; "force/incomplete push warning" in description). No LineageOS houji repo (missing, below). |
| xiaomi-aurora-devs/android_device_xiaomi_aurora | https://github.com/xiaomi-aurora-devs/android_device_xiaomi_aurora | 0 | none | 2024-07-09 | Xiaomi 14 Ultra (`aurora`) community dev org tree. Old (2024). |
| mls0x1/android_device_xiaomi_aurora | https://github.com/mls0x1/android_device_xiaomi_aurora | 1 | none | 2026-09-14 | OrangeFox recovery tree for aurora (24031PN0DC) per description. |
| LineageOS/android_device_xiaomi_fuxi | https://github.com/LineageOS/android_device_xiaomi_fuxi | 2 | none | 2026-12-04 | Xiaomi 13 (`fuxi`) — official LineageOS tree. |
| YuKongA/device_xiaomi_fuxi_TWRP | https://github.com/YuKongA/device_xiaomi_fuxi_TWRP | 19 | none | 2023-09-03 | **ARCHIVED.** TWRP tree for fuxi cited in companion research. Historical only. |
| LineageOS/android_device_xiaomi_marble | https://github.com/LineageOS/android_device_xiaomi_marble | 10 | none | 2026-10-27 | POCO F5 / Redmi Note 12 Turbo (`marble`) — official LineageOS tree. |
| Ctapchuk/android_device_xiaomi_marble-OFRP | https://github.com/Ctapchuk/android_device_xiaomi_marble-OFRP | 171 | none | 2026-06-19 | OrangeFox (OFRP) marble tree, highest-star marble recovery tree. |
| AviderMin/ofrp_device_xiaomi_marble | https://github.com/AviderMin/ofrp_device_xiaomi_marble | 21 | none | 2026-10-01 | Alternate OrangeFox marble tree. |
| Evolution-X-Devices/device_xiaomi_marble | https://github.com/Evolution-X-Devices/device_xiaomi_marble | 38 | none | 2026-12-11 | Evolution X marble device tree (org device repo). |
| Dip184/android_device_xiaomi_duchamp | https://github.com/Dip184/android_device_xiaomi_duchamp | 12 | none | 2026-10-30 | POCO X6 Pro (`duchamp`) custom-recovery tree cited in companion research (isFork=true). |
| mt6897-devs/device_xiaomi_duchamp | https://github.com/mt6897-devs/device_xiaomi_duchamp | 41 | none | 2026-12-03 | duchamp community dev org tree (highest-star duchamp tree found). |
| LineageOS/android_device_xiaomi_garnet | https://github.com/LineageOS/android_device_xiaomi_garnet | 3 | none | 2026-11-05 | Redmi Note 13 Pro 5G / POCO X6 (`garnet`) — official LineageOS tree. |
| crdroidandroid/android_device_xiaomi_garnet | https://github.com/crdroidandroid/android_device_xiaomi_garnet | 40 | none | 2026-11-28 | crDroid garnet tree. |
| LineageOS/android_device_xiaomi_earth | https://github.com/LineageOS/android_device_xiaomi_earth | 10 | none | 2026-11-26 | Redmi 12C / POCO C55 (`earth`) — official LineageOS tree. |
| zenfyrdev/bootloader-unlock-wall-of-shame | https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame | 5819 | Other | 2026-12-09 | Community-maintained per-brand unlock-status wiki cited throughout companion research. Good "check your brand" link. |

Verified absences: `LineageOS/android_device_xiaomi_houji`,
`LineageOS/android_device_xiaomi_aurora`,
`LineageOS/android_device_xiaomi_duchamp` — all **missing** (no official
LineageOS tree under those names; community trees above instead).
**TeamWin:** `TeamWin/android_device_xiaomi_{peridot,marble,fuxi,garnet}`
all missing (org exists, 1381 public repos, but none for these codenames —
no TeamWin-official tree for any of the 8). **OrangeFox org:**
`api.orgs/OrangeFox` → 404 and `OrangeFox/android_device_xiaomi_*` guesses
missing; official OrangeFox trees live on GitLab (per AzzyC description),
GitHub trees above are maintainer copies.

## 6. ROM project sources (main org repos only)

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| LineageOS/android_build | https://github.com/LineageOS/android_build | 153 | none | 2026-12-06 | LineageOS build-system fork. Relevance: official trees for peridot/fuxi/marble/garnet/earth above; install wiki is the recovery source. |
| LineageOS/android | https://github.com/LineageOS/android | 4809 | none | 2026-12-11 | LineageOS manifest/meta repo (use `repo init` entry point). |
| crdroidandroid/android_build | https://github.com/crdroidandroid/android_build | 48 | none | 2026-11-21 | crDroid build-system fork. Relevance: crDroid trees for peridot/garnet; crDroid `lisaa` builds exist on SourceForge with **no** GitHub device repo in this org (verified missing). |
| crdroidandroid/android | https://github.com/crdroidandroid/android | 726 | none | 2026-12-10 | crDroid manifest/meta repo. |
| Evolution-X/build | https://github.com/Evolution-X/build | 1 | none | 2026-10-19 | Evolution X build fork (org's current `build` repo). Relevance: Evolution X `lisaa`/`marble` builds; marble has an org device tree (Cat 5), lisaa does not on GitHub. Note: `Evolution-X/android` missing and `Evolution-X/platform_build` resolves to legacy `Evolution-X-Legacy/build` (pushed 2021) — do not link those as current. |

## 7. Flashing utilities

| Repo | URL | Stars | License | Last push | Use on page |
|---|---|---:|---|---|---|
| bkerler/edl | https://github.com/bkerler/edl | 2765 | GPL-3.0 | 2026-11-26 | Unofficial Qualcomm Firehose/Sahara/EDL tool. Link with the signed-firehose caveat (see [rooting-world-2026.md](rooting-world-2026.md) §4.6). |
| qualcomm/qdl | https://github.com/qualcomm/qdl | 485 | BSD-3-Clause | 2026-12-11 | Qualcomm's QDL command-line EDL flasher (`linux-msm/qdl` redirects here). Sahara/firehose flashing from the chip vendor's org. |
| libxzr/FastbootEnhance | https://github.com/libxzr/FastbootEnhance | 1360 | MIT | 2024-06-22 | Fastboot toolbox + payload dumper for Windows. **ARCHIVED** since push in 2024 — usable reference, not maintained. |

Not on GitHub (do not link a GitHub repo for these):
- **SP Flash Tool** — no GitHub repo; official-site/mirror only, and even the
  popular mirrors are not MediaTek domains (rom-recovery-links.md §3).
- **MiFlash** — no official GitHub repo; official CDN file only.
  **No verified reputable, actively-maintained GitHub MiFlash alternative
  found**: search surfaced only low-star dormant projects
  (e.g. `gabrielmaierbr/Xiaomi-Fastboot-Tool-v3`, 3 stars, pushed 2023-11-20 —
  verified exists but not reputable enough to recommend). FastbootEnhance
  (above, archived) is the closest reputable GUI alternative.

---

## 8. Link audit — `gt-neo-3.html`

Extracted Dec 2026 (2026-12-11): 37 external URLs. GitHub/tool links among them:

| Link in current page | Verified status |
|---|---|
| https://github.com/bkerler/mtkclient | **OK** — exists (Cat 3). |
| https://github.com/topjohnwu/Magisk/releases/latest | **OK** — repo exists (Cat 1); `/releases/latest` path is standard. |
| https://thundergod-thor.github.io/Gtneo3-bootloader_unlock/ | **OK (HTTP 200)** — backed by `Thundergod-thor/Gtneo3-bootloader_unlock` (pushed 2026-07-17). Keep hard-brick/off-site-package warnings. |
| https://ninjahunter1357.github.io/gtneo3-docs/ | **DEAD — HTTP 404.** Repo renamed to `almightygodthor/gtneo3-docs`; live site is https://almightygodthor.github.io/gtneo3-docs/ (HTTP 200). **Update this link in gt-neo-3.html.** |

No other github.com repo links are present in that page. (Non-GitHub URLs in
the page — SourceForge, Telegram, XDA, Realme/AliDNS hosts, Google Drive/Docs,
Play Store — were out of scope for repo verification here; the Drive/Docs and
Telegram links in particular should be re-checked separately before publish.)

## 9. Explicit "no verified repo found" list

- `chiteroman/PlayIntegrityFix` (original PIF) — deleted/gone, does not resolve.
- PlayIntegrityFix-NEXT as a named fork — no verified repo found by search.
- `HuskyDG/Magisk-Kitsune`, `HuskyDG/Magisk-Delta` (original Kitsune) — do not resolve.
- A standalone official "Magisk Alpha" release repo — none found; `vvb2060/Magisk` is the verified vvb2060 fork.
- `UnisocReader` — no repo by that name found.
- `android_device_realme_RE60B8` — no device tree under the RE60B8 codename.
- Any RMX5303-specific bootloader-unlock package/script — none found (generic CVE repos only).
- `RMX3561 unlock` / `mt6895 unlock` / `unlockbt` GT-Neo-3-specific unlock repos — none found by those searches (ENG-preloader page repo in Cat 3 is the verified artifact).
- `LineageOS/android_device_realme_lisaa`, `crdroidandroid/android_device_realme_lisaa` — missing in those orgs.
- `LineageOS/android_device_xiaomi_{houji,aurora,duchamp}` — missing in LineageOS org.
- TeamWin-official trees for peridot/houji/aurora/fuxi/marble/duchamp/garnet/earth — none found (tested peridot/marble/fuxi/garnet under `TeamWin/`).
- OrangeFox-org GitHub trees (`OrangeFox/android_device_xiaomi_*`) — org/guesses do not resolve; official trees are on GitLab.
- Reputable active GitHub MiFlash alternative — none found (only dormant low-star projects).
- SP Flash Tool / ResearchDownload / MiFlash official GitHub repos — do not exist (official-site/CDN only).

## 10. Which repo links belong on which page

- **gt-neo-3 page:** `bkerler/mtkclient` (already there, keep),
  `Thundergod-thor/Gtneo3-bootloader_unlock` (already there, keep + warnings),
  **fix** gtneo3-docs link to `almightygodthor/gtneo3-docs`,
  `ssut/payload-dumper-go` (payload extraction step),
  one `lisaa` tree (`almightygodthor/android_device_realme_lisaa`) +
  `wanghaobai/android_device_Realme_ossi` only with the ossi warning,
  `topjohnwu/Magisk` (already there). Do **not** add `shomykohai/penumbra`
  as a GT-Neo-3 tool (generic MTK tool; mention at most as alternative).
- **realme-c71 page:** `FACKER1488/android_device_realme_rmx5303` (source-only
  tree, labelled as such), `TomKing062/CVE-2022-38694_unlock_bootloader` +
  `patrislav1/unisoc-unlock` as *family-level context with "no verified
  RMX5303 unlock" honesty box*. No recovery/unlock download links beyond that.
- **xiaomi-poco page:** `tirforge/HyperOsSniper` (one line: automates the
  Global quota application, does not unlock) + upstream credit,
  `zenfyrdev/bootloader-unlock-wall-of-shame`, per-codename LineageOS trees
  (peridot/fuxi/marble/garnet/earth) with community trees labelled for
  houji/aurora/duchamp, OrangeFox maintainer trees (marble/peridot/aurora)
  labelled unofficial/GitLab-official, `libxzr/FastbootEnhance` only as
  archived alternative to MiFlash (official CDN preferred).
- **rooting page:** `topjohnwu/Magisk`, `tiann/KernelSU`, `bmax121/APatch`
  (official three), then clearly-labelled forks `KernelSU-Next/KernelSU-Next`,
  `SukiSU-Nova/SukiSU-Nova`. Skip WildKSU/Kitsune/Alpha as recommendations
  (0-star testing fork / archived / no official release repo).
- **hiding-root page:** `Dr-TSNG/ZygiskNext` (releases only),
  `PerformanC/ReZygisk`, `JingMatrix/NeoZygisk`, `LSPosed/LSPosed.github.io`
  releases for Shamiko labelled legacy, `5ec1cff/TrickyStore` (concept only,
  no keybox links), **one** of `osm0sis/PlayIntegrityFork` /
  `KOWX712/PlayIntegrityFix`. Never link original `chiteroman/PlayIntegrityFix`.
- **ROM/recovery mentions (any device page):** LineageOS trees in Cat 5,
  `LineageOS/android` / `crdroidandroid/android` manifest entry points;
  do not promise LineageOS/crDroid/EvolutionX GitHub trees for `lisaa` or
  `houji/aurora/duchamp` — they do not exist under those orgs.
