# Phone data pack — Realme & Xiaomi/POCO/Redmi

Verified Dec 2026 (**2026-12-11**). Phone specs, unlock status, ROM/recovery
sources and root-partition notes for the guides in this repo.

**Rules used here:** every spec/fact carries a source URL in the phone's
*Sources* list (inline notes point to them). Anything not verifiable from a
fetched source is marked **UNVERIFIED** — never invent download
links, codenames or model numbers. Contradictions are flagged, not silently
resolved.

---

## Shared background (applies to all Xiaomi entries below)

### Xiaomi HyperOS bootloader unlock — current policy, Global vs China

These are **two different regimes**. Do not merge them in a guide.

**Global (non-mainland-China) devices — the regime HyperOsSniper targets**
(`sgp-api.buy.mi.com`, `sid=18n_bbs_global`, Community App set to
region *Global*):

1. Mi Account active/logged-in on the device **> 30 days** — Xiaomi Community
   unlock announcement & troubleshooting posts; sniper code
   `button_state==3` = "account younger than 30 days"
   (`app/src/main/python/core/auth.py:218,240` in [tirforge/HyperOsSniper](https://github.com/tirforge/HyperOsSniper)).
2. Apply **inside Xiaomi Community App ≥ 5.3.31**, Me → Bootloader unlock →
   Apply. Approvals are a **daily quota** that resets **00:00 Beijing
   (GMT+8)** and fills almost instantly — wall-of-shame summary of the
   official global requirements page.
3. On approval: Settings → Additional settings → Developer options →
   Mi Unlock status → **Add account and device** (SIM with mobile data,
   Wi-Fi off — binding fails over Wi-Fi per sniper `core/i18n.py`).
   Do **not** sign out / factory-reset during the wait, or the countdown resets.
4. **Waiting period:** typically **72 hours (3 days)** for HyperOS
   (vs 168 h/7 days for old MIUI); some users report 7/14/30-day waits
   imposed server-side — wall-of-shame; XDA HyperOS guide ("reduced from
   168 hours to 72 hours"); Magisk guide mirrors ("HyperOS phones are most
   often told 72 hours").
5. Then unlock on PC with **Mi Unlock** using the *same* account
   (official download page linked as `en.miui.com/unlock/download_en.html`
   in wall-of-shame).

**Per-account device limit — CONTRADICTION, flag in guide:**
- "1 device per year" from 2025-01-01: wall-of-shame (citing XiaomiTime
  2025 policy change), xiaomi.eu Global thread snippet, Android Authority
  via droid-developers summary.
- "Up to 3 devices per account": older official FAQ snippet
  (`mi.com/global/support/faq/details/KA-07238`: "Supports up to 3 devices
  unlocked per account") and an older Mi Community post ("only three
  devices can be unlocked in a year").
- LineageOS-wiki-derived summaries say "four per year (one HyperOS device
  and three MIUI devices), no more than once every 30 days".
➡ **UNVERIFIED which limit your account sees today** — the app states it
at apply time; re-check before publishing.

**Mainland-China devices — stricter, different:**
- From **2025-01-01**: one device per account (down from three), permission
  valid **14 days (336 h)** to complete quiz → application → binding →
  unlocking on the *same* device, real-name authentication; unused
  pre-2025 permissions expired 2024-12-31 23:59 — Gizmochina 2025-01-18;
  SecurityOnline 2024-12-27 (notes these rules apply to mainland China,
  international users follow regional policy).
- Wall-of-shame (2026): "currently **impossible** to officially unlock
  Xiaomi phones from the China region officially, especially if imported
  and you are outside China. They have removed the unlocking function in
  their community app." Gizmochina phrases the same restriction as
  "restricted unlocking permissions to retail devices sold in mainland
  China". ⚠ These two framings conflict on whether CN purchase helps —
  **UNVERIFIED**; a CN-model phone (e.g. `…C` suffix) must not be promised
  Global-quota unlockability.

**Exploit note (context, not a recommendation):** wall-of-shame now lists
2026 Qualcomm fastboot-parameter-injection + MQSAS chains claimed for
Snapdragon 8 Gen 2/3/Elite HyperOS devices (incl. Xiaomi 13/14 series)
with patch-level conditions — **UNVERIFIED** beyond that page; do not
publish as a how-to without independent verification.

### Xiaomi official ROMs & flashing (all 8 Xiaomi entries)

- **Recovery ROM** (`.zip`, applied via stock recovery / updater) and
  **Fastboot ROM** (`.tgz`, MiFlash) are the two official formats.
  Official downloads are served from Xiaomi domains — pattern verified:
  `https://bigota.d.miui.com/<VERSION>/<codename>_images_<VERSION>_<date>.0000.00_<AndroidVer>.0_cn_<hash>.tgz`
  (XDA example for nabu) and the Official links note at miuirom.org
  ("OTA Updates, Recovery, and Fastboot Firmware are downloaded from the
  official website, miui.com"). Device download hub:
  `https://new.c.mi.com/global/miuidownload/index`.
  ⚠ The trailing region suffix (`…CNXM` China / `…MIXM` Global /
  `…EUXM` EEA / `…INXM` India / `…TWXM` Taiwan) **must match your exact
  model+region** — a CN fastboot ROM on a Global phone can hard-brick /
  anti-rollback trip. Exact per-build file URLs: **UNVERIFIED** (resolve
  at publish time from the official page; do not guess the hash).
- **MiFlash** (Xiaomi Flash Tool) flashes fastboot ROMs; official guide:
  `https://c.mi.com/mx/miuidownload/detail?guide=2` ("installed …
  open MiFlash.exe and paste … ROM file folder path"). Third-party
  mirrors (xiaomiflashtool.com etc.) are **not** official channels.
  Never relock on a cross-region ROM (`flash_all_lock`).
- **Custom recovery:** none of the 8 devices below has a verified
  `twrp.me` official listing (checked Dec 2026) — all recoveries found
  are **unofficial/community builds** (TWRP by SKKK, OrangeFox, PBRP,
  PitchBlack). They are Android-version-specific: an A14 recovery is used
  to flash A14 firmware, an A15 recovery for A15, etc. (patterns in XDA
  marble/peridot threads). Flashing is typically
  `fastboot flash recovery_ab <recovery.img>` then
  `fastboot reboot recovery` (fuxi/houji device trees / LineageOS wiki).
  Always pull the recovery from its XDA/SourceForge thread, not a
  "TWRP download" aggregator.

### Which partition Magisk patches (root) — the rule

AOSP generic-boot doc: devices **launching with Android 13+** have the
generic ramdisk in a separate **`init_boot`** image (`boot` = GKI kernel
only); devices launching with Android 12 keep the ramdisk in **`boot`**,
and upgrades from A12→A13 keep the A12 layout. Magisk: "patch the
partition image that contains the ramdisk (`boot.img`, `init_boot.img`,
or `vendor_boot.img`)", checking the **Ramdisk: Yes/No** field on Magisk's
home screen.
Sources: https://source.android.com/docs/core/architecture/partitions/generic-boot ·
https://topjohnwu.github.io/Magisk/install.html

Per-device application of this rule is in each entry; **always confirm
against your exact firmware payload** (does `init_boot.img` exist in it?).

---

## 1. Realme GT Neo 3 (80W) & GT Neo 3 150W

### Spec table

| Field | GT Neo 3 (80W) | GT Neo 3 150W |
|---|---|---|
| Model codes | **RMX3561**, RMX3560 | **RMX3563**, RMX3562 |
| Chipset | MediaTek Dimensity 8100 (MT6895, 5 nm), Mali-G610 MC6 | same |
| Launched | Announced 2022-03-22, released 2022-03-30 | Mar 2022 (150W variant) |
| Launch OS | Android 12, Realme UI 3.0 | Android 12, Realme UI 3.0 |
| Latest verified major OS | **Android 14 / Realme UI 5.0** (stable roll-out announced on Realme Community; build `RMX3561_14.0.0.932(EX01)` seen Jan 2025) | Android 14 / Realme UI 5.0, build from `RMX3563_13.1.0.720(EX01)` baseline |
| Android 15 | **No official Android 15 verified.** Realme UI 6.0 (Android 15) eligible lists (May & Sep 2024) do **not** include GT Neo 3; Community posts beg for it. User/YouTube "beta" claims **UNVERIFIED**. | same |
| Battery/charging | 5,000 mAh, 80W | 4,500 mAh, 150W |
| Codename | ⚠ **CONFLICTING — see below** | ⚠ **CONFLICTING — see below** |

Codename evidence (flag, don't pick silently):
- **`lisaa`** — used by custom-ROM builds for GT Neo3 on SourceForge
  (LineageOS 21 `*-lisaa.zip` Dec 2024, crDroid, DerpFest, Evolution X) and
  a Telegram ROM announcement "realme GT Neo 3 (lisaa)". This is the name
  AOSP custom-ROM trees use.
- **`ossi`** — a TWRP device tree (`wanghaobai/android_device_Realme_ossi`,
  twrp-12.1) calls the 150W "codenamed ossi", and an XDA hard-brick rescue
  prompt writes "RMX3561 / ossi / MT6895". **But** an XDA reply on that
  very topic says: *"Ossi is 'Oppo-specific system image' not GT Neo 3
  codename"*, and a separate OPlus `ossi` tree is for realme 12 4G
  (RMX3871, Qualcomm). `ossi` likely denotes the generic OPlus system-image
  platform, **not** a safe flashing codename.
- **`zephyr`** — appears in low-authority "rootable in 2026/2027" listicles
  (droidrooter). **UNVERIFIED**, treat as noise.
- PhoneDB lists project name "BBK Pickle" for RMX3561 (internal project
  tag, not a ROM codename).
➡ **Guide instruction:** tell readers to read `ro.product.device` /
`ro.build.product` on their own phone before flashing any recovery/ROM.
Do **not** print a single codename as fact. ("lisaa" is supported by
the SourceForge custom-ROM evidence above, but not by any official Realme
source found.)

GSMArena's own page for the 80W model still says "upgradable to Android 13,
Realme UI 3.0" — **stale**; superseded by the Android 14 roll-out sources.

### Unlock (current)

- **Official DeepTest / in-depth-test: no working official path verified
  for 2026.** Historically Realme unlocked via the DeepTesting APK
  (apply → wait → `fastboot flashing unlock`). Current-state evidence:
  - XDA thread "Unlock Bootloader on Indian variant": *"Realme recently
    closed their unlocking authentication servers for 'maintenance' …
    they have not reopened them"* (date/model scope in snippet:
    **UNVERIFIED** beyond Indian Realme variants).
  - Widespread reports of DeepTesting APK answering "This phone model
    does not support deep testing" / package-conflict errors on
    Realme UI 3–5 (XDA/Reddit threads).
  - Realme Community answer pages still describe Deep Testing
    generically (e.g. c.realme.com GT Neo 3 post) — outdated advice,
    **UNVERIFIED** as a live service.
  ➡ Present official unlock as **effectively unavailable / unverified
  working** in 2026; do not publish DeepTest APK download links.
- **Unofficial ENG-preloader exploit — exists, high risk.** A community
  page ("GT NEO 3 BOOTLOADER UNLOCK [UNOFFICIAL] — MTK.ENG_PRELOADER_EXPLOIT")
  documents: requirements **latest Realme UI 5 + active Slot A** (check via
  DevCheck; Slot B = do not proceed), backup IMEI first, flash ENG
  preloader (`unlockbt1.bat`), enable OEM unlocking/USB debugging, then
  `unlockbt2.bat` → `unlocked: yes`. Its own warnings, verbatim substance:
  *"Don't update or local install official update packages of stock rom
  after unlock… Remove preloader_raw.img before flashing any stock rom…
  Flashing this preloader_raw file will hardbrick the device and might
  require oplus auth tool (paid) for unbrick."*
  (https://thundergod-thor.github.io/Gtneo3-bootloader_unlock — package is
  hosted off-site (OneDrive); **integrity UNVERIFIED**, do not mirror as
  "safe"). Corroborating risk: an XDA hard-brick rescue thread for
  RMX3561 (`RMX3561_14.0.0.932(EX01)`) shows recovery needs a
  **DAA-signed DA for RMX3561/MT6895** — i.e. authorised download-agent
  flashing, often paid-tool territory.
- **Firmware situation:** Android 14 / Realme UI 5.0 is the last verified
  official major (stable roll-out announced; `14.0.0.932` EX01 build is the
  newest build string found, Jan 2025). Rollback packages to Android 12
  exist officially (`download.c.realme.com/flash/Rollbackpack/realme_GT_Neo3/RMX3561_..._IN.zip`
  pattern cited on XDA). No Android 15 official build verified.

### ROM & Recovery (official sources)

- **Official OTA source:** Realme regional software-update pages, e.g.
  `https://www.realme.com/in/support/software-update`,
  `https://realme.com/my/support/software-update`,
  `https://www.realme.com/bd/support/software-update` — select device →
  download package → local update via File Manager/Updater, or the
  "realme UI Update Tool" (PC assistant, Realme UI 3.0+).
  OTA file domain pattern verified: `download.c.realme.com/osupdate/<BUILD>.ozip`.
  Exact current file URL per build/region: **UNVERIFIED** (resolve on the
  support page; filenames embed `RMX3561`/`RMX3563` + region `EX01` etc.).
- **Flashing method (MediaTek):** stock recovery local-update for OTAs;
  for full scatter/OFP firmware, MediaTek flashing is normally
  **SP Flash Tool** (scatter + DA) — but on OPlus MT6895 devices the DA
  is auth-signed, so stock SP Flash Tool alone commonly fails and the
  authorised **OPlus Flash Tool / MSM** path (with an authorised DA/login)
  is what actually works (evidence: XDA hard-brick thread requiring the
  DAA-signed DA). Present SP Flash Tool as *"the MediaTek scatter tool"*,
  with the auth caveat in bold; guide readers to the exact-build firmware
  for their RMX code. Third-party firmware mirrors (romprovider,
  needrom, givemerom…) are **not official** — label them as mirrors only.
- **Custom recovery:** unofficial TWRP trees exist (the `ossi`-named tree
  above ships TWRP + stock recovery with a `.bat` flasher, usable only in
  bootloader mode, Android 12 branch twrp-12.1). **No official TWRP
  (twrp.me) listing verified.** Custom ROMs (LineageOS etc., `lisaa`
  builds) are the active development line — all require the unlocked
  bootloader above. Recheck decryption/Android-version match per build;
  **current (2026) recovery build status UNVERIFIED** beyond the trees found.

### Rooting

- Prerequisite: unlocked bootloader (ENG exploit above — see risks).
- XDA guideline exists: "Root GT Neo 3 80W (RMX3561) using Magisk",
  Realme UI 4.0 / Android 13 Global, bootloader unlocked
  (https://xdaforums.com/t/guideline-root-gt-neo-3-80w-rmx3561-using-magisk.4602213/).
- **Partition to patch — CONTRADICTORY community advice, verify on-device:**
  launched with Android 12 ⇒ per AOSP rule the ramdisk lives in **`boot`**
  (no `init_boot`) even after upgrading to A13/A14, *unless* Realme migrated
  the layout in later firmware. Some threads/guides mention extracting
  `init_boot.img` from A14 firmware. ➡ **UNVERIFIED definitive answer:**
  extract your exact build's payload and check which of
  `boot.img`/`init_boot.img` exists, and/or read Magisk's
  *Ramdisk: Yes/No* field, then patch that image **on the same device**
  and flash to the matching partition (`fastboot flash boot …` or
  `fastboot flash init_boot …`). Never flash another person's patched image.

### Sources

- https://www.gsmarena.com/realme_gt_neo_3-11436.php (80W: models RMX3561/RMX3560, Dimensity 8100, Android 12 launch)
- https://www.gsmarena.com/realme_gt_neo_3_150w-11597.php + compare page (150W: RMX3563/RMX3562) — https://gsmarena.com/compare.php3?idPhone1=11597&idPhone2=11436
- https://gsmarena.com/realme_gt_neo_3_gt_neo_3_150w_android_13_realme_ui_3_stable_update-news-56561.php (RMX3561_11.A.15 / RMX3563_11.A.15 baselines)
- https://rmupdate.com/2023/11/09/realme-gt-neo-3-receive-android-14-x-realme-ui-5-0-early-access-second-update (RMX3561_14.0.0.81)
- https://c.realme.com/in/post-details/1749738281920143360 (Realme UI 5.0/Android 14 official roll-out; RMX3561_14.0.0.100 mention in Community)
- https://gizmochina.com/2024/09/23/realme-android-15-update-release-date-eligible-devices-and-new-features (RUI 6.0 list — GT Neo 3 absent)
- https://thundergod-thor.github.io/Gtneo3-bootloader_unlock (ENG preloader exploit + hard-brick warnings)
- https://xdaforums.com/t/seeking-help-for-a-hardbrick-realme-gt-neo-3-80w.4792580/post-90799096 (RMX3561/MT6895, DAA-signed DA needed; "ossi" usage + XDA correction that ossi = Oppo-specific system image)
- https://github.com/wanghaobai/android_device_Realme_ossi (TWRP tree, "ossi" naming)
- https://sourceforge.net/projects/realme-gt-neo3/files/LineageOs/December9 (lineage-*-lisaa.zip) + crDroid/DerpFest/EvolutionX `lisaa` folders on same project
- https://xdaforums.com/t/unlock-bootloader-on-indian-variant.4610627 (Realme auth servers closed "for maintenance")
- https://xdaforums.com/t/guideline-root-gt-neo-3-80w-rmx3561-using-magisk.4602213/ (Magisk root guideline, RUI 4.0/Android 13)
- https://www.realme.com/in/support/software-update ·
  https://realme.com/my/support/software-update (official OTA/update-tool pages)
- https://xdaforums.com/t/experimental-rollback-method-on-rui-4-0-to-rui-3-0.4571005 (official rollback .zip on download.c.realme.com)
- https://phonedb.net/?c=oppo_realme_gt_neo_3_5g_2022_80w_standard_edition_global_dual_sim_td-lte_256gb_rmx3561__bbk_pickle&id=20268 ("BBK Pickle" project tag)

---

## 2. Realme C71 (4G)

### Spec table

| Field | Value |
|---|---|
| Model code | **RMX5303** (only code found; also sold as Realme C73 4G in some regions) |
| Chipset | **Unisoc T7250** (12 nm) — official Realme specs + GSMArena. Internal SoC name **UMS9230E / ums9230** (see contradiction note) |
| CPU/GPU | Octa-core 2×1.8 GHz A75 + 6×1.6 GHz A55, Mali-G57 MP1 |
| Launched | 2025-06-02 (GSMArena), Android 15, Realme UI 6.0 |
| Latest OS seen | Android 15 launch; device-owner reports show Android 16 units exist (Device Info, Dec 2026) — official A16 roll-out **UNVERIFIED** |
| Codename / board | **RE60B8** (Device Info, from real phones), board/hardware `ums9230_dhaka` |
| Also known | Realme C73 4G (GSMArena), POCO C71 is a different Xiaomi phone on the same T7250 chip — do not confuse |

Chipset contradiction resolved: an earlier "Unisoc UMS9230?" suggestion and third-party
sites claiming "Unisoc T606 (UMS9230)" are imprecise. **T7250 = the public
name; UMS9230E is its internal codename** (Device Info chipset page:
"Unisoc T7250 · Spreadtrum UMS9230E"). The `ums9230` SoC *family* also
covers T606/T612/T616 (exploit-project table below), but RMX5303-specific
evidence (official specs, GSMchoice, benchmark leak) says **T7250**, and
claims naming T606 for C71 come only from firmware-mirror spam pages.
Treat "T606" as **contradicted**.

### Unlock (current)

- **No official Realme unlock method verified** for RMX5303 (no DeepTest
  listing found; cheap Unisoc C-series are not in Realme's DeepTest set —
  **UNVERIFIED-negative**, i.e. absence of evidence, stated honestly).
- **CVE-2022-38694 (Unisoc BootROM) context:** unchecked write-address in
  BootROM recovery mode → patched SPL/FDL1 execution without signature
  verification. The exploit project's SoC table lists family
  `ums9230 = T606/T612/T616/**T72xx**` at FDL1 `0x65000800` — so T7250 is
  *in the affected family in principle*
  (https://raw.githubusercontent.com/wiki/TomKing062/CVE-2022-38694_unlock_bootloader/AddSupportToModel.md).
  Community unlocks via this CVE are documented for *other* UMS9230
  phones (e.g. Itel S23 / Lava Yuva 3, T606) using device-specific
  patched `fdl1`/`splloader` from the official packet — the method needs
  per-device/per-build loader files, `spd_dump` work, and carries hard-brick
  risk.
  ➡ For **RMX5303 specifically: UNVERIFIED** — no RMX5303-specific
  CVE-2022-38694 unlock package, FDL1 or step-by-step was found in this
  research. Do **not** publish a "C71 unlock" how-to from generic Unisoc
  material. Note the wall-of-shame's general warning that Unisoc devices
  have no vendor-supported unlock.
- **GSI situation:** Device Info reports Treble + A/B seamless updates.
  An unofficial device tree (`FACKER1488/android_device_realme_rmx5303`)
  describes: Virtual A/B, **vendor = Android 13 (API 33)**, system =
  Android 15/16 GSI-compatible, recovery inside `vendor_boot` (no
  standalone recovery partition), and `fastboot boot` disabled by the
  bootloader. So a GSI *requires* an unlocked bootloader and a
  vendor-API-matched image; no verified ready-made GSI build for RMX5303
  was found — **UNVERIFIED** which GSI builds actually boot (radio/sensors
  on Unisoc GSIs are historically flaky — general caution, not C71-verified).

### ROM & Recovery (official sources)

- **Official source:** Realme software-update support pages (same pattern
  as §1: `https://www.realme.com/<region>/support/software-update`,
  OTA domain `download.c.realme.com/osupdate/…`). Firmware builds seen:
  `RMX5303export_15.C.10_…_20250606…`, GDPR variants `RMX5303GDPR_15_C.…`.
  Exact current direct file URL: **UNVERIFIED** — resolve from the support
  page for your region; third-party ".pac download" mirrors are **not**
  official.
- **Flashing method (Unisoc — NOT SP Flash Tool):** full firmware is a
  Spreadtrum `.pac` flashed with **ResearchDownload / UpgradeDownload**
  (per NeedROM instructions for RMX5303 and the device-tree author's
  unbrick warning: EDL + PAC programmer). SP Flash Tool is MediaTek-only
  and must not be suggested for this phone.
- **Custom recovery:** only a **source-only** unofficial device tree exists
  (OrangeFox/TWRP building, "no prebuilt images", warns of permanent
  hard-brick and that `fastboot boot` is removed). **No prebuilt
  TWRP/OrangeFox for RMX5303 verified** — mark recovery "developer-only/
  source tree, no release build found" (2026-12).

### Rooting

- Requires unlocked bootloader (see above — currently **UNVERIFIED path**).
- Partition: launched Android 15 ⇒ expect **`init_boot`** per AOSP rule,
  but the device tree says recovery lives in `vendor_boot` and vendor is
  API 33 — the firmware payload's partition list is the only authority.
  **UNVERIFIED** for RMX5303 builds: check your extracted firmware for
  `init_boot.img` vs `boot.img`, Magisk Ramdisk field, patch on-device only.

### Sources

- https://www.gsmarena.com/realme_c71-13931.php (RMX5303, Unisoc T7250, Android 15/RUI 6.0, "also known as C73 4G")
- https://www.realme.com/global/realme-c71/specs (official: UNISOC T7250, realme UI on Android 15)
- https://gsmarena.com/realme_c71_surfaces_in_benchmark_and_certifications-news-67859.php (RMX5303 + T7250, formerly T615)
- https://deviceinfo.app/devices/realme/c71 (Codename RE60B8, Board ums9230_dhaka, T7250=UMS9230E, Treble, A/B)
- https://github.com/FACKER1488/android_device_realme_rmx5303 (unofficial tree: vendor A13/API33, recovery in vendor_boot, fastboot boot disabled, source-only)
- https://raw.githubusercontent.com/wiki/TomKing062/CVE-2022-38694_unlock_bootloader/AddSupportToModel.md (ums9230 family incl. T72xx)
- https://github.com/Alephgsm/CVE-2022-38694_unlock_bootloader (what the exploit does)
- https://github.com/aureliusivan/ubl-itel-s23 (CVE unlock on a *different* UMS9230 phone — Itel S23/T606 — example of per-device loaders)
- https://needrom.com/download/realme-c71-rmx5303-16 (`.pac` + ResearchDownload/UpgradeDownload pattern — mirror site, method reference only)
- https://www.cve.org/CVERecord?id=CVE-2022-38694

---

## 3. Xiaomi / POCO / Redmi HyperOS devices (from the HyperOsSniper ecosystem)

> **Selection note:** HyperOsSniper itself contains **no device list**
> (see [hyperos-sniper-notes.md](hyperos-sniper-notes.md) §2 — its request payload has no model
> field). The 8 devices below are representative Global HyperOS devices
> chosen to cover launch-OS/layout variety; each codename/model/chipset
> was verified individually. For all of them, follow *Shared background*
> above for unlock policy, official ROM domains, MiFlash, and the
> Magisk-partition rule. Per-device rows only state what differs.

### 3.1 POCO F6 / Redmi Turbo 3 — `peridot`

| Field | Value |
|---|---|
| Models | **24069PC21G** (Global), **24069PC21I** (India). China Redmi Turbo 3: ⚠ sources conflict — `24069RA21C` (GSMArena news/Notebookcheck) vs `24069PC21C` (postmarketOS wiki) — **flag, UNVERIFIED which is correct** |
| Chipset | Qualcomm SM8635 Snapdragon 8s Gen 3 |
| Launch OS | Android 14, HyperOS (May 2024) |
| Root partition | launched A14 ⇒ **`init_boot`** (verify payload) |

- **Unlock:** Global regime (Shared background). Note this is the exact
  model hardcoded as a spoofed UA in HyperOsSniper
  (`auth.py:181`, `network.py:116`) — **not** a support limitation.
- **ROM/Recovery:** official bigota/miui.com domains (region suffix
  matters); MiFlash for fastboot ROMs. Custom recovery: unofficial
  TWRP/OrangeFox builds exist (XDA "working TWRP for peridot?" thread
  notes early Jan-2024 builds stuck on boot screen; later OrangeFox
  R11.3/R12 builds referenced on XDA/Telegram, Android 14–16) —
  **no official twrp.me listing verified**; use a build matched to your
  Android/HyperOS version.
- **Sources:** https://gsmarena.com/xiaomi_poco_f6-13000.php (models, SM8635) ·
  https://wiki.postmarketos.org/wiki/Xiaomi_POCO_F6_/_Redmi_Turbo_3_(xiaomi-peridot) (codename + models, CN-model conflict) ·
  https://gsmarena.com/poco_f6s_chipset_outed_the_phone_could_be_a_rebranded_redmi_note_13_turbo-news-61977.php (24069PC21G/I, CN 24069RA21C) ·
  https://xdaforums.com/t/is-there-a-working-twrp-recovery-for-poco-f6-peridot.4713496/ ·
  https://xdaforums.com/t/recovery-official-stable-orangefox-recovery-r12-0.4778379/

### 3.2 Xiaomi 14 — `houji`

| Field | Value |
|---|---|
| Models | **23127PN0CC** (China), **23127PN0CG** (Global) |
| Chipset | Qualcomm SM8650-AB Snapdragon 8 Gen 3 |
| Launch OS | Android 14, HyperOS (26 Oct 2023, first HyperOS flagship) |
| Root partition | launched A14 ⇒ **`init_boot`** |

- **Unlock:** Global regime for `…CG`; CN `…CC` units subject to CN rules
  (Shared background — CN official unlock reported impossible for imported
  units).
- **ROM/Recovery:** official domains/MiFlash as above. Recovery:
  unofficial TWRP 3.7.1_12 builds (e.g. `twrp-3.7.1_12-v8.6_A14-houji-skkk.img`
  referenced in LineageOS beta thread) flashed `fastboot flash recovery_ab …`;
  SourceForge "Recovery for Xiaomi devices /houji" unofficial builds.
  Android-version-matched build required.
- **Sources:** https://gsmarena.com/xiaomi_14-12626.php (models, SM8650) ·
  https://wiki.postmarketos.org/wiki/Xiaomi_14_(xiaomi-houji) (codename houji, models) ·
  https://devcheck.app/devices/xiaomi/houji (codename houji, SD 8 Gen 3) ·
  https://sourceforge.net/projects/recovery-for-xiaomi-devices/files/houji/ ·
  https://xdaforums.com/t/closed-a14-beta-lineage-os-for-xiaomi-14-houji.4691530/page-4

### 3.3 Xiaomi 14 Ultra — `aurora`

| Field | Value |
|---|---|
| Models | **24030PN60G** (Global), 24031PN0DC (China) |
| Chipset | Qualcomm SM8650-AB Snapdragon 8 Gen 3 |
| Launch OS | Android 14, HyperOS (22 Feb 2024) |
| Root partition | launched A14 ⇒ **`init_boot`** |

- **Unlock:** Global regime (`…G`); CN rules for `…DC`.
- **ROM/Recovery:** official domains/MiFlash. Recovery: unofficial
  TWRP 3.7.1 builds (`twrp-3.7.1_12-0-aurora-grass2.img` cited on XDA;
  users report A15 decryption problems with A14-era builds) and an
  unofficial OrangeFox build (XDA, 2025/26). **Version-match is critical.**
- **Sources:** https://www.gsmarena.com/xiaomi_14_ultra-12827.php (24030PN60G, SD 8 Gen 3) ·
  https://romdb.tel/device/xiaomi/aurora (aurora, models) ·
  https://www.notebookcheck.net/Xiaomi-14-Ultra-stops-by-Geekbench-before-rumoured-February-2024-launch-amid-improved-wireless-charging-claims.798514.0.html (codename aurora) ·
  https://xdaforums.com/t/twrp-for-14-ultra.4688629/ ·
  https://xdaforums.com/t/recovery-unofficial-orangefox-recovery-for-xiaomi-14-ultra-aurora.4801654

### 3.4 Xiaomi 13 — `fuxi`

| Field | Value |
|---|---|
| Models | **2211133C** (China), **2211133G** (Global) |
| Chipset | Qualcomm SM8550-AB Snapdragon 8 Gen 2 |
| Launch OS | Android 13, MIUI 14 (Dec 2022) → HyperOS upgrade |
| Root partition | launched A13 ⇒ **`init_boot`** |

- **Unlock:** original MIUI-regime devices: HyperOS permission step added
  (Community App quota) + 72 h-class wait (Shared background). CN `…C`
  units: CN rules.
- **ROM/Recovery:** official domains/MiFlash (firmware now HyperOS-branded,
  e.g. `OS3.0.307.0.WMCCNXM` cited by LineageOS wiki for fuxi).
  Recovery: LineageOS wiki documents `fastboot flash recovery_ab …` for
  its recovery; unofficial TWRP tree exists
  (`fastboot flash recovery_ab …/recovery.img`); users report OrangeFox
  works where some TWRP builds loop to fastboot. **No twrp.me official
  listing verified.**
- **Sources:** https://gsmarena.com/xiaomi_13-12013.php (2211133C/G) ·
  https://wiki.lineageos.org/devices/fuxi/ (codename fuxi, SM8550, Dec 2022) ·
  https://wiki.lineageos.org/devices/fuxi/install (exact models, firmware version) ·
  https://github.com/YuKongA/device_xiaomi_fuxi_TWRP (recovery_ab flashing) ·
  https://xiaomi.eu/community/threads/twrp-install-on-fuxi-xiaomi-13-i-need-help-with-the-adb-command.76497/

### 3.5 POCO F5 / Redmi Note 12 Turbo — `marble`

| Field | Value |
|---|---|
| Models | POCO F5 **23049PCD8G** (Global); Redmi Note 12 Turbo China variant (model string **UNVERIFIED** in sources fetched — do not guess) |
| Chipset | Qualcomm SM7475-AB Snapdragon 7+ Gen 2 |
| Launch OS | Android 13, MIUI 14 (Mar 2023) → HyperOS |
| Root partition | launched A13 ⇒ **`init_boot`** |

- **Unlock:** Global regime on HyperOS (Community quota + bind + wait).
- **ROM/Recovery:** official domains/MiFlash. Recovery: unofficial
  shared TWRP by SKKK + OrangeFox are well-established for marble
  (crDroid install page: "Use TWRP recovery meant for Android 14";
  "If system is A14 use a recovery A14 to flash the rom A15"). Reports
  exist of TWRP/OrangeFox instability/crashes on newer Android 15 builds —
  **current-build status evolves; check the XDA thread date**. No
  twrp.me official listing verified.
- **Sources:** https://en.wikipedia.org/wiki/POCO_(company) (marble, 23049PCD8G, SM7475) ·
  https://notebookcheck.net/Xiaomi-POCO-F5-sighting-reveals-it-as-new-mid-range-smartphone.697295.0.html (IMEI model) ·
  https://mifirm.net/model/marble.ttt (Android 13/MIUI 14 launch, SM7475) ·
  https://crdroid.net/marble/10/install (A14 TWRP instruction) ·
  https://xdaforums.com/t/poco-f5-cant-install-android-15-custom-roms-help-please.4707765/ (A14 recovery for A15 ROM)

### 3.6 POCO X6 Pro / Redmi K70E — `duchamp`

| Field | Value |
|---|---|
| Models | **2311DRK48G** (Global), **2311DRK48I** (India), 2311DRK48C (China, per romdb) |
| Chipset | MediaTek Dimensity 8300 Ultra (MT6897) |
| Launch OS | Android 14, HyperOS (2024) |
| Root partition | launched A14 ⇒ **`init_boot`** (verify payload) |

- **Unlock:** Global regime. MediaTek note: official unlock still goes
  through Community quota + Mi Unlock (no EDL/engineering-ABL shortcuts
  should be presented as the standard path).
- **ROM/Recovery:** official domains; MiFlash handles MediaTek fastboot
  ROMs too (same tool, fastboot mode). Recovery: community TWRP exists;
  OrangeFox built for duchamp (XDA thread; GitHub tree claims FBE
  decryption) and SourceForge unofficial builds under `/duchamp`.
  **No twrp.me official listing verified**; Reddit users in 2024 asked
  for "official or reliable" recovery — treat builds as unofficial.
- **Sources:** https://en.wikipedia.org/wiki/Poco_(smartphone) (duchamp, models, Dimensity 8300 Ultra) ·
  https://romdb.tel/device/xiaomi/duchamp (2311DRK48C/G/I) ·
  https://deviceinfo.app/devices/poco/x6-pro-5g (codename duchamp, MT6897, A14 launch) ·
  https://xdaforums.com/t/poco-x6-pro-orange-fox-recovery.4774744/ ·
  https://github.com/Dip184/android_device_xiaomi_duchamp ·
  https://sourceforge.net/projects/recovery-for-xiaomi-devices/files/duchamp/

### 3.7 Redmi Note 13 Pro 5G / POCO X6 — `garnet`

| Field | Value |
|---|---|
| Models | **2312DRA50C** (China), **2312DRA50G** (Global), 2312DRA50I (India), 2312CRAD3C; POCO X6: 23122PCD1G/I (same codename) |
| Chipset | Qualcomm SM7435-AB Snapdragon 7s Gen 2 |
| Launch OS | Android 13 (`garnet_global`, API 33) → HyperOS |
| Root partition | launched A13 ⇒ **`init_boot`** |

- **Unlock:** Global regime for `…G`/`…I`; CN rules for `…C`.
- **ROM/Recovery:** official domains/MiFlash. Recovery: OrangeFox
  presents an "OFFICIAL" build for garnet on XDA (R12.0, A13–A16 claim in
  thread title) and PitchBlack lists garnet — these are project-official,
  **not** TeamWin-official; no twrp.me page verified. Use the thread's
  exact build for your Android version.
- **Sources:** https://gsmarena.com/xiaomi_redmi_note_13_pro-12581.php (models, SM7435) ·
  https://deviceinfohw.ru/devices/item.php?item=102036 (PRODUCT garnet_global) ·
  https://deviceinfo.app/devices/redmi/note-13-pro-5g (codename garnet, A13) ·
  https://xiaomiui.net/all-xiaomi-codenames-5137 (garnet = RN13P + POCO X6 models) ·
  https://xdaforums.com/t/recovery-official-xiaomi-redmi-note-13-pro-5g-poco-x6-5g-orangefox-recovery-project-r12-0-13-14-15-16.4673885/ ·
  https://pitchblackrecovery.com/garnet/

### 3.8 Redmi 12C / POCO C55 — `earth` (NFC variant `aether`)

| Field | Value |
|---|---|
| Models | **22120RN86C** (China), **22120RN86G/H** (Global), 22126RN91Y; POCO C55: 22127PC95I |
| Chipset | MediaTek Helio G85 (MT6769Z) |
| Launch OS | Android 12, MIUI 13 (31 Dec 2022) → HyperOS upgrade (exact HyperOS/Android combo **UNVERIFIED** — check on device) |
| Root partition | launched A12 ⇒ expect **`boot`** ramdisk; **UNVERIFIED** after HyperOS upgrade (check payload/Magisk field) |

- **Unlock:** Global regime applies to Global `…G` units once on HyperOS;
  older MIUI-era waits were 168 h-class. Cheap MediaTek Redmi — **no
  EDL/engineering shortcuts presented as standard**; official path only.
- **ROM/Recovery:** official domains/MiFlash (fastboot ROMs exist for
  Redmi 12C; note region suffixes incl. `…UCV…` China builds on mirrors).
  Recovery: XDA TWRP release thread for Redmi 12C/POCO C55 (2023,
  marked CLOSED); current maintained build **UNVERIFIED**.
- **Sources:** https://en.wikipedia.org/wiki/Redmi_12C (models; codename earth, NFC=aether; Helio G85) ·
  https://wiki.lineageos.org/devices/earth/variant1/ (earth, Helio G85, Jan 2023) ·
  https://wiki.postmarketos.org/wiki/Xiaomi_Redmi_12C_(xiaomi-earth) (codename/models) ·
  https://mifirm.net/download/14363 (launch: MIUI 13, MT6769Z Helio G85) ·
  https://xdaforums.com/t/closed-released-twrp-for-redmi-12c-poco-c55.4578927/

---

## UNVERIFIED / contradiction register (do not publish as fact)

**Realme GT Neo 3**
1. Single codename — `lisaa` (SourceForge ROMs) vs `ossi` (TWRP tree/XDA,
   likely OPlus SI platform name) vs `zephyr` (listicle noise) vs
   `BBK Pickle` (PhoneDB project tag). Read on-device.
2. Official DeepTest availability in 2026 (auth-server "maintenance"
   closure reports; exact device/date scope unverified).
3. Android 15 official build (none verified; eligibility lists exclude it).
4. Root partition `boot` vs `init_boot` per A14 firmware (verify payload).
5. Current maintained TWRP/OrangeFox build for A14/RUI 5.
6. Safety/integrity of the off-site ENG-preloader unlock package.

**Realme C71**
7. Any working, RMX5303-specific bootloader-unlock path (official or
   CVE-2022-38694) — generic Unisoc family membership only.
8. Prebuilt custom recovery (source-only tree found).
9. Which GSI builds boot cleanly (vendor API 33 per unofficial tree).
10. Direct official firmware file URL per build/region (resolve from
    Realme support page at publish time).
11. Android 16 official roll-out (owner-report sightings only).
12. Root partition for its builds (verify payload).

**Xiaomi (all)**
13. Per-account unlock limit today: 1/year vs 3 devices vs
    "1 HyperOS + 3 MIUI" — sources conflict; app states it at apply time.
14. CN-model unlockability from outside China (wall-of-shame "impossible"
    vs Gizmochina "mainland-retail only" framing).
15. Exact official ROM file URLs/hashes per build (domain + naming pattern
    verified; resolve per build on miui.com).
16. POCO F6 China model: `24069RA21C` vs `24069PC21C`.
17. Redmi 12C exact HyperOS/Android version + root partition after upgrade.
18. `marble` China model string; current TWRP stability on A15 firmware.
19. 2026 Qualcomm exploit-chain unlock claims (wall-of-shame) — unverified
    beyond that page.

## Shared source list (Xiaomi policy/tooling)

- https://raw.githubusercontent.com/zenfyrdev/bootloader-unlock-wall-of-shame/main/brands/xiaomi/README.md (Global steps, 30-day account, 00:00 Beijing quota, 72 h typical wait, 1/year from 2025-01-01 claim, CN impossibility claim)
- https://gizmochina.com/2025/01/18/xiaomi-tightens-bootloader-unlocking-rules-for-2025 (CN 2025 rules: 14-day window, 1 device, quiz/real-name)
- https://securityonline.info/xiaomi-limits-hyperos-bootloader-unlocking-to-one-device-per-account/ (2025-01-01 rules; mainland-China scope note)
- https://new.c.mi.com/global/post/673501 (official HyperOS unlock-rules announcement — 403 to automated fetch; snippets via search)
- https://new.c.mi.com/global/post/850671 (official "who can/cannot" post — level-1 OK if account >30 days — snippets via search)
- https://mi.com/global/support/faq/details/KA-07238 (official FAQ snippet: bind+wait, ≤3 devices claim — conflicts with 2025 reports)
- https://xiaomi.eu/community/threads/unlock_hyperos_-global-devices.71752/ (Global: account >30 days, 1 device/year claim)
- https://new.c.mi.com/global/miuidownload/index (official ROM download hub)
- https://c.mi.com/mx/miuidownload/detail?guide=2 (official MiFlash guide)
- https://miuirom.org (official-format note: files from miui.com)
- https://topjohnwu.github.io/Magisk/install.html (patch the ramdisk partition; on-device patching only)
- https://source.android.com/docs/core/architecture/partitions/generic-boot (A13+ ⇒ init_boot; A12 launches keep ramdisk in boot)
