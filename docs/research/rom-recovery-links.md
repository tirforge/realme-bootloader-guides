# Official ROM + recovery download links — verified Dec 2026

- **Research date:** 2026-12-11
- **Scope:** Realme GT Neo 3, Realme C71, 8 representative Xiaomi/POCO/Redmi phones, shared reference tools.
- **Rule used throughout:** a link is only called VERIFIED if it was individually fetched (HEAD, with a 1-byte range-GET fallback) or its full official index page was fetched and checked on 2026-12-11. Version numbers are only quoted where they appear in a fetched page or in a fetched file's own filename — never invented.

## Status legend

| Label | Meaning |
|---|---|
| **VERIFIED** | URL fetched on 2026-12-11 and returned HTTP 200 (file sizes below are from the response headers), or the complete official index/list page was fetched and checked (used for "verified absent" findings, e.g. TWRP lists). |
| **PATTERN-ONLY** | URL constructed from a scheme/API that was verified, but the individual page could not be fetched during the Dec 2026 check (see the c.mi.com / bigota.d.miui.com notes in §2). Constructed ≠ guaranteed live in every region — re-check in a browser before publishing. |
| **UNVERIFIED** | Claimed by a third-party page, or the official status of the host could not be confirmed, or no official source was found. Do not publish as "official". |

## Summary counts (per phone, link-rows in its section)

Counting units (categories, not example-file rows): per Xiaomi phone = portal detail page, fastboot, recovery, TWRP status, OrangeFox status, PBRP status (6; flash tool is shared, §3). Per Realme phone = software-update portal, public OTA/rollback package, EDL/full package, TWRP status, OrangeFox status, PBRP status, flash-tool status (7). "Verified absent" status rows (official list fetched / pattern URL 404) count as VERIFIED here, per the legend.

| Phone | VERIFIED | PATTERN-ONLY | UNVERIFIED | Official source problem? |
|---|---|---|---|---|
| Realme GT Neo 3 (RMX3561/RMX3563) | 6 | 0 | 1 (MSM Download Tool has no public official download page) | No — official rollback OTAs + EDL packages on realme hosts verified |
| Realme C71 (RMX5303, related RMX5313) | 4 (portal page, EDL packages, TWRP-absent, OrangeFox-absent) | 0 | 3 (no public OTA/full package found on the portal, PBRP status untested, SPD tool official download) | **Partly** — no public package listing on realme's software-update portal; EDL files exist on a realme host but were discovered via unofficial listings |
| POCO F6 / Redmi Turbo 3 (`peridot`) | 5 | 1 (portal detail page) | 0 | No |
| POCO F6 Pro / Redmi K70 (`vermeer`) | 5 | 1 | 0 (no official TWRP/OrangeFox/PBRP — unofficial builds only) | No for stock ROM; **yes for custom recovery** (none official) |
| POCO X6 Pro / Redmi K70E (`duchamp`) | 5 | 1 | 0 (OrangeFox/TWRP unofficial only) | No for stock ROM; **yes for custom recovery** |
| POCO X6 / Redmi Note 13 Pro 5G (`garnet`) | 5 | 1 | 0 | No |
| POCO F5 / Redmi Note 12 Turbo (`marble`) | 5 | 1 | 0 (OrangeFox device page exists but lists no releases) | No |
| POCO F5 Pro / Redmi K60 (`mondrian`) | 5 | 1 | 0 | No |
| Xiaomi 13 (`fuxi`) | 5 | 1 | 0 (no official custom recovery found) | No for stock ROM; **yes for custom recovery** |
| Xiaomi 14 (`houji`) | 5 | 1 | 0 (no official custom recovery found) | No for stock ROM; **yes for custom recovery** |

---

## 1. Concepts the guides must explain

### 1.1 Xiaomi recovery ROM vs fastboot ROM

- **Recovery ROM** (`.zip`): a complete system package installed *on the phone*, through the stock updater — Settings → About phone → System update → "Choose update package", or from stock Recovery mode. It does **not** need an unlocked bootloader, wipes nothing by itself (a "full package" OTA still keeps user data unless you factory-reset), and the updater rejects a package for the wrong device/region/base version. Verified filenames look like `miui_PERIDOTGlobal_OS1.0.3.0.UNPMIXM_526df1d0da_14.0.zip` (older naming) or `peridot_eea_global-ota_full-OS3.0.304.0.WNPEUXM-user-16.0-9474090290.zip` (newer naming).
- **Fastboot ROM** (`.tgz`): the full partition images (`*_images_*.tgz`, containing `flash_all.bat`/`flash_all.sh` scripts), flashed *from a PC* to a phone in fastboot/bootloader mode with Mi Flash (§3) — normally requiring an unlocked bootloader, and normally clean-installing (data erased). It is the way back to stock from a custom ROM, across regions, or after a brick. Verified filenames look like `peridot_global_images_OS3.0.304.0.WNPMIXM_20260920.0000.00_16.0_global_c9dc254908.tgz` (Global), `..._eea_...` (EEA), `..._tw_...` (Taiwan), etc.
- Neither is a "custom ROM". Both below are Xiaomi's own unsigned-for-third-party-flashing-but-officially-signed stock packages; fastboot packages can only be flashed with an unlocked bootloader (or an authorised EDL account).

### 1.2 Full vs incremental OTA

- **Full package**: contains the complete system for that build. It can be installed over *any* compatible base build of the same device+region (recovery ROMs above; `-ota_full-` in the filename marks this explicitly in current naming). This is what the public ROM portals and the CDN files in this document are.
- **Incremental (delta) OTA**: contains only the changes *from one specific previous build* to the next. Xiaomi/Realme serve these to the device during staged OTA roll-out; they are not the public download-portal files, and they fail (by design) if your current build is not the exact expected base. **Guides should never tell a reader to sideload an incremental OTA unless the guide knows the reader's exact current build.** If a guide links a file, link a full package.

### 1.3 Region-variant mismatch danger

The last part of a Xiaomi version string is the region, and the parts are not interchangeable:

| Suffix (example) | Region |
|---|---|
| `…MIXM` / filename `…_global_…` | Global |
| `…EUXM` / `…_eea_…` | EEA (Europe, GDPR build) |
| `…INXM` / `…_in_…` | India |
| `…IDXM` / `…_id_…` | Indonesia |
| `…TWXM` / `…_tw_…` | Taiwan |
| `…RUXM` / `…_ru_…` | Russia |
| `…CNXM` / no region infix (`peridot-ota_full-…CNXM…`) | China (no Google Mobile Services, different app set) |

(Warning examples (Dec 2026 check): `vermeer_global_images_…UNKMIXM…_global_…tgz` vs `vermeer_eea_global_images_…UNKEUXM…_eea_…tgz`; `garnet_…TNRMIXM` vs `…TNREUXM`.)

- A recovery ROM for another region is rejected by the stock updater.
- A fastboot ROM for another region *will* flash with Mi Flash "clean all", but: (a) China→Global (and the reverse) on some models has hard-bricked devices, especially with "clean all and lock" (relocking the bootloader on a mismatched-region or unofficial build is the classic permanent-brick path); (b) radio/NFC/emergency-call and certification differences follow the ROM region, not the hardware; (c) downgrading below the anti-rollback (ARB) index burned into the device can brick it — always flash the same or a newer version than the phone last ran, and never choose "clean all and lock" when changing region.
- Same warning, Realme edition: `export`, `GDPR`, and `IN` packages are different builds (see §4–§5 file names). RMX3561 (80W) and RMX3563 (150W) GT Neo 3 packages are **not** interchangeable despite being the "same" phone.

### 1.4 Identify your exact build (fingerprint) before downloading anything

Do this first, every time; guides should print these steps before any download link:

1. **On-screen:** Settings → About phone / About device. Record (a) marketing name, (b) model number (Xiaomi: e.g. `24069PC21G`; Realme: e.g. `RMX3561`), (c) the full version string — Xiaomi HyperOS `OS…XM` / MIUI `V…XM` including the region suffix, Realme `RMX3561_14.0.0.100(SP01EX01)`-style string.
2. **Codename (Xiaomi/POCO/Redmi):** with USB debugging on, `adb shell getprop ro.product.device` prints the codename (e.g. `peridot`); `adb shell getprop ro.build.fingerprint` and `adb shell getprop ro.build.version.incremental` print the full build identity. In fastboot mode, `fastboot getvar product` prints the codename.
3. **Match all three** — marketing name ↔ model number ↔ codename — against the download page, then match the **region suffix** and confirm the package is a **full** package (§1.2), then compare the version in the filename with your on-screen version (newer-or-equal for fastboot flashes; §1.3 ARB warning).

---

## 2. How the Xiaomi links below were verified (read before publishing)

- **Official portal:** `https://c.mi.com/global/miuidownload/index` (Xiaomi Community global ROM downloads, linked from Xiaomi's own guide post `https://c.mi.com/global/post/101089`). The page content was fetched during the Dec 2026 check, but direct scripted requests (and requests to every per-device detail page) returned **HTTP 403** (Akamai bot protection). Per-device detail-page URLs below are therefore **PATTERN-ONLY**: the pattern `https://c.mi.com/global/miuidownload/detail/device/<id>` is proven by Xiaomi's own pages, and each `<id>` was taken from Xiaomi's live phone-list API (`https://sgp-api.buy.mi.com/bbs/api/global/phone/getphonelist`, fetched successfully 2026-12-11 — e.g. POCO F6 = `1900601`, Xiaomi 14 = `1900595`). **Re-open each detail URL in a normal browser before publishing it.**
- **CDN files:** `https://bigota.d.miui.com/<VERSION>/<file>` is Xiaomi's file CDN, but it returned **403 (AkamaiGHost)** to scripted requests from the Dec 2026 check IP/region for every file tested. The **same path on `https://cdnorg.d.miui.com/`** returned **200** for every file tested. Below, each fastboot/recovery example is given on `cdnorg.d.miui.com` as **VERIFIED (HEAD 200, 2026-12-11, sizes quoted)**; the identical path on `bigota.d.miui.com` is the same Xiaomi file by the verified scheme but is labelled PATTERN-ONLY here. Prefer linking the portal (§7); if you link a direct file, link the cdnorg host (or bigota, after a browser check) and show the version/filename so readers can verify.
- Example-file versions for non-`peridot` devices are **historical versions taken from a third-party tracker's filename list** (`sanidresobeep/miroms` device JSONs on GitHub — an unofficial index). The *files* are on Xiaomi's CDN and were HEAD-verified live; the versions are **examples proving availability for that codename+region, not claims of "latest"**. Always take the latest build from the portal.
- Unofficial aggregators seen during research — `miuirom.org`, `xiaomifirmwareupdater.com`, `miuidownloader.com`, `xiaomifirmware.com`, `thecustomrom.com`, `mirom.ezbox.idv.tw` — are **not** Xiaomi. They were used only to discover filenames that were then verified on Xiaomi hosts. Do not present them as official; if a guide links an aggregator at all, label it "unofficial mirror/index".

---

## 3. Reference links (verified once, cite everywhere)

| Item | URL | Status | Notes (fetch: 2026-12-11) |
|---|---|---|---|
| Google Platform-Tools (adb/fastboot) — official Android Developers page | https://developer.android.com/tools/adb | **VERIFIED** | HEAD 200 |
| Platform-Tools direct Windows ZIP (the link on that page) | https://dl.google.com/android/repository/platform-tools-latest-windows.zip | **VERIFIED** | HEAD 200, 8,188,601 bytes. This is a rolling "latest" URL — version changes without notice; the Developers page above is the citable source |
| Magisk — official repo | https://github.com/topjohnwu/Magisk | **VERIFIED** | HEAD 200. Downloads are on the repo's Releases tab (release-asset URLs not individually fetched — construct from the repo's own Releases page at publish time) |
| KernelSU — official repo | https://github.com/tiann/KernelSU | **VERIFIED** | HEAD 200; project site https://kernelsu.org/ also HEAD 200 |
| APatch — official repo | https://github.com/bmax121/APatch | **VERIFIED** | HEAD 200 |
| Xiaomi flashing guide (Mi Flash steps, official mi.com) | https://www.mi.com/service/support/rom | **VERIFIED** | GET 200 (Chinese support page; describes OTA full-package download, manual package install, and Mi Flash fastboot flashing) |
| Xiaomi ROM portal (index) | https://c.mi.com/global/miuidownload/index (also https://new.c.mi.com/global/miuidownload/index) | **VERIFIED (page exists; scripted fetch 403)** | Fetched via search index of the live page; direct HEAD during the Dec 2026 check = Akamai 403. See §2 |
| Mi Flash — newest file verified on an official Xiaomi CDN host | https://cdn.alsgp0.fds.api.mi-img.com/micomm/MiFlash2020-3-14-0.rar | **VERIFIED** | HEAD 200, 69,989,804 bytes, `application/octet-stream`; host is `*.fds.api.mi-img.com` (Xiaomi). This is the latest Mi Flash found on a Xiaomi host in the Dec 2026 check |
| Mi Flash — older official-CDN paths (do not publish) | `https://cdnorg.d.miui.com/tools/MiFlash2019-12-06-0.zip`, `http://download.appmifile.com/images/2019/07/01/09cdc3a7-5a11-42aa-81f4-be27fe12ce80.msi` | **DEAD (404 on 2026-12-11)** | Historical links from XiaomiWiki/the old official guide; both gone |
| Mi Flash 20220507 (latest public build, May 2022) | https://www.xiaomiflash.com/downloads/MiFlash20220507.zip | **VERIFIED exists, UNVERIFIED-official host** | HEAD 200, 98,383,038 bytes — but `xiaomiflash.com` is **not** a Xiaomi domain; it is a third-party mirror. No `miui.com`/`mi-img.com` copy of the 20220507 build was found live (`cdnorg.d.miui.com/tools/MiFlash20220507.zip` = 404; `bigota.d.miui.com/tools/MiFlash20220507.zip` = 403 to scripts). Prefer the mi-img 2020 build above, or link a mirror explicitly labelled unofficial |
| SP Flash Tool | https://spflashtool.com/ and https://spflashtool.com/download/ | **VERIFIED exists, UNVERIFIED-official** | Both HEAD 200. No evidence on the site of MediaTek ownership (it is not a `mediatek.com` domain; downloads are password-protected RARs). Treat as an unofficial mirror, **not** "MediaTek official". The same applies to `spflashtools.com` (HEAD 200) and `getspflashtool.com` |
| SPD/Unisoc flash tool (for the Unisoc Realme C71) | https://spdflashtool.com/category/download/ | **VERIFIED exists, UNVERIFIED-official** | HEAD 200; third-party mirror of Unisoc ResearchDownload/UpgradeDownload. No official Unisoc public download page was verified in the Dec 2026 check |
| Samsung — updating a Galaxy (official support) | https://www.samsung.com/us/support/answer/ANS10002027 | **VERIFIED** | HEAD 200 (FOTA + Smart Switch software update via PC/Mac) |
| Samsung Smart Switch (official PC/Mac updater) | https://www.samsung.com/us/apps/smart-switch/ ; direct Windows setup redirects to `downloadcenter.samsung.com/…/Smart.Switch.PC_Setup.exe` | **VERIFIED** | Page HEAD 200; direct exe HEAD 200, 46,304,064 bytes on Samsung's download centre |
| Samsung firmware downloads | — | **No public official portal found (VERIFIED absence claim, see notes)** | Samsung does not publish Galaxy-phone firmware files for public download on samsung.com. Official supported routes are on-device FOTA and Smart Switch (above). `samsung.com/us/support/downloads/` covers PCs/TVs/monitors, not phone firmware. Sites such as SamMobile/SamFw are unofficial — do not label them official |
| Samsung Odin3 | — | **No official public release (UNVERIFIED everywhere it is claimed "official")** | Odin is Samsung's internal/service tool; Samsung has never openly released it (its copies "leaked" via service channels — even `samsungodin.com`, HEAD 200, describes itself that way: "leaked by Samsung Inc."). There is no samsung.com download page. Any "official Odin download" site is a third-party mirror; if a guide must mention Odin, label it unofficial and tell readers to checksum/scan the ZIP |
| Pixel factory images (official Google) | https://developers.google.com/android/images | **VERIFIED** | HEAD 200. Restoring a factory image wipes the device and needs an unlocked bootloader; Google itself recommends sideloading the full OTA instead |
| Pixel OTA images (official Google) | https://developers.google.com/android/ota | **VERIFIED** | HEAD 200 |

---

## 4. Realme GT Neo 3 — RMX3561 (80W) / RMX3563 (150W)

Identity anchors: Realme's own community post (below) gives "RMX3561_14.0.0.100(SP01EX01)" for the GT Neo 3 and "RMX3563_14.0.0.100(SP01EX01)" for the 150W model, and Realme's CN security-update page (HEAD 200, https://www.realme.com/cn/legal/security-mend) additionally lists RMX3560 / RMX3562 (China variants of the same two models). Dimensity 8100 (MT6895) — a MediaTek phone, but Realme does **not** publish Xiaomi-style public fastboot ROMs for it; the public official packages are OTA/rollback ZIPs (recovery-installable) and EDL packages on `rms01.realme.net` (service flashing).

| Item | URL | Status |
|---|---|---|
| Official software-update portal (regional; use your region) | https://www.realme.com/in/support/software-update (also VERIFIED 200: https://www.realme.com/mea-en/support/software-update , https://www.realme.com/eu/support/software-update) | **VERIFIED** HEAD 200. Note: `https://www.realme.com/global/support/software-update` returned **404** — `global` is not a valid region segment here |
| Official rollback OTA — GT Neo 3 RMX3561 (from Realme's official UI 5.0 post) | https://download.c.realme.com/flash/Rollbackpack/realme_GT_Neo3/UI4.0/RMX3561_11_C_OTA_1240_all_ws109R_00011011_IN.zip | **VERIFIED** HEAD 200, 6,335,916,728 bytes. Listed on https://c.realme.com/in/post-details/1749738281920143360 (itself HEAD 200) as the rollback package to `RMX3561_13.1.0.611(EX01)` (India `IN` build) |
| Official rollback OTA — GT Neo 3 150W RMX3563 | https://download.c.realme.com/flash/Rollbackpack/realme_GT_Neo3_150W/UI4.0/RMX3563_11_C_OTA_1240_all_myivFh_00011011_IN.zip | **VERIFIED** HEAD 200, 6,357,918,208 bytes (same official post; rollback to `RMX3563_13.1.0.611(EX01)`) |
| Official rollback OTA — older (Android 13→12 era, RMX3561) | https://download.c.realme.com/flash/Rollbackpack/realme_GT_Neo3/RMX3561_11_A_OTA_0150_all_96e7d9_IN.zip | **VERIFIED** HEAD 200, 5,424,279,061 bytes |
| EDL/full package RMX3561 `C.24` (realme host `rms01.realme.net`; discovered via unofficial listing `realmefirmware.com`, file itself on Realme's host) | https://rms01.realme.net/sw/RMX3561export_11_C.24_2023072810450000.zip | **VERIFIED** HEAD 200, 7,726,669,168 bytes (filename version `RMX3561export_11_C.24`, realme UI 3.0 era) |
| EDL/full package RMX3561 GDPR `A.15` (EU build) | https://rms01.realme.net/sw/RMX3561GDPR_11_A.15_2022082501250000.zip | **VERIFIED** HEAD 200, 7,697,774,083 bytes |
| EDL/full package RMX3561 export `A.15` | https://rms01.realme.net/sw/RMX3561export_11_A.15_2022082923470137.zip | **VERIFIED** HEAD 200, 6,815,258,237 bytes |
| Custom recovery — TWRP official | https://twrp.me/Devices/Realme/ | **No official build (VERIFIED absence)**: the full official Realme list was fetched (10 devices: realme 3, 6, 8 5G/Narzo 30 5G, 8i, C1, C2, X2, X2 Pro, X7 Max, XT) — no GT Neo 3. Guessed slug `https://twrp.me/realme/realmegtneo3.html` = 404 |
| Custom recovery — OrangeFox / PBRP official | https://orangefox.download/device/RMX3561 , https://pitchblackrecovery.com/RMX3561/ | **No official build found** (both pattern URLs 404 on 2026-12-11). Unofficial TWRP builds exist on XDA/SourceForge — label unofficial if ever linked |
| Flash tool | Realme UI Update Tool, linked from the software-update portal above | **Portal VERIFIED**; the **MSM Download Tool** needed for the EDL packages has **no public official download page found — UNVERIFIED**. Do not link MSM mirrors as "official Realme" |

Region warning for this phone: `…_IN.zip` (India), `…export_…` (global/export), `…GDPR_…` (EU) packages, and RMX3561 vs RMX3563 packages, are all different builds — match the suffix in your Settings version string (§1.4).

## 5. Realme C71 — RMX5303 (and the related RMX5313)

Identity anchors: GSMArena lists "Models: RMX5303" for the (global) Realme C71 (page HEAD 200: https://www.gsmarena.com/realme_c71-13931.php); Realme's own security page (HEAD 200: https://www.realme.com/global/security) lists `realme C71(RMX5303)` **and** `realme C71/realme NARZO 80 Lite/realme Note 70s/realme Note 70T/realme Note 70(RMX5313)` as separate entries. Chipset UNISOC T7250 (official specs, HEAD 200: https://www.realme.com/global/realme-c71/specs ; a different-specced India variant exists at https://www.realme.com/in/realme-c71/specs). **This is a Unisoc phone — SP Flash Tool (MediaTek) does not apply; the service tool class is SPD ResearchDownload/UpgradeDownload (§3).**

| Item | URL | Status |
|---|---|---|
| Official software-update portal | https://www.realme.com/in/support/software-update (region variants as in §4) | **VERIFIED page**, but **no C71 package was found listed on the public portal in the Dec 2026 check** — a 2026-12-10 check by droid-developers.com likewise reports Realme's public software-update pages carry no firmware file for RMX5303 (UNVERIFIED absence — the portal is JS-driven). Official updating for C71 owners is via Settings → About device → Software update (OTA) |
| EDL/full package RMX5303 `C.09` (realme host; discovered via unofficial listing `realmefirmware.com`) | https://rms01.realme.net/sw/RMX5303export_15_C.09_2025053001493200.zip | **VERIFIED** HEAD 200, 28,267,946,553 bytes (~28 GB — service-centre EDL package, not a phone-installable OTA) |
| EDL/full package RMX5313 `A.64` (related model above; realme host) | https://rms01.realme.net/sw/RMX5313export_15_A.64_2025121622093600.zip (same file also served as `https://dfs-serverauto-in.allawnofs.com/dfs/…zip`, HEAD 200, identical size) | **VERIFIED** HEAD 200, 27,290,957,975 bytes on the realme.net host |
| Custom recovery — TWRP official | https://twrp.me/Devices/Realme/ | **No official build (VERIFIED absence)** — same fetched list as §4; guessed slug `https://twrp.me/realme/realmec71.html` = 404 |
| Custom recovery — OrangeFox official | https://orangefox.download/device/RMX5303 | **No official build found** (404 on 2026-12-11). PBRP: codename-pattern URL not tested for this model — **UNVERIFIED** (do not assume a build exists) |
| Flash tool | SPD ResearchDownload / UpgradeDownload class | **UNVERIFIED official download** — only third-party mirrors found (§3). The EDL packages above are service packages; guides should send C71 owners to OTA/service centre rather than publish an SPD flashing guide from mirrors |

**Official-source verdict for C71:** Realme publishes no public C71 firmware package listing that could be verified in the Dec 2026 check. The two EDL files above are real files on Realme's own host (HEAD-verified), but they were discovered through unofficial firmware blogs — publish them, if at all, as "file on realme.net host, found via unofficial listing; service use", never as "download from Realme's support page".

---

## 6. "HyperOsSniper supported devices" — what the repo actually says

Source checked: https://github.com/tirforge/HyperOsSniper (HEAD checked Dec 2026). Exhaustive text search of its code/README for codenames/model numbers (`peridot|marble|fuxi|houji|RMX|24069…|codename`) finds **no supported-device list at all**:

- The bootloader-quota request sends **no device/model field** (payload is only `{"is_retry": …}`) — `app/src/main/python/core/network.py:113`.
- The **only** model string in the entire repo is a hard-coded User-Agent: `24069PC21G` at `app/src/main/python/core/auth.py:181` and `app/src/main/python/core/network.py:116`. Externally, `24069PC21G` = POCO F6 Global, codename `peridot` (LineageOS wiki lists supported models `24069PC21G`, `24069PC21I` for peridot). It is a spoofed UA, **not** a support claim.

**Consequence:** there is no repo-derived device list to copy. The 8 phones in §7 are therefore: **1 device actually named in the repo's code (`peridot`), plus 7 representative HyperOS-era Xiaomi/POCO/Redmi phones** chosen for guide coverage. Do not write "HyperOsSniper supports these 8 phones" anywhere — the tool is Mi-Account/quota based and device-agnostic (see the companion notes in [hyperos-sniper-notes.md](hyperos-sniper-notes.md) §2).

## 7. Xiaomi / POCO / Redmi phones (8)

Shared instructions for all rows: official portal index = https://c.mi.com/global/miuidownload/index (§2, §3); flash tool = Mi Flash (§3, mi-img build VERIFIED); "example file" rows are historical full packages HEAD-verified live on `cdnorg.d.miui.com` on 2026-12-11 — take the *latest* build from the portal detail page, and remember the bigota.d.miui.com same-path equivalent (§2). TWRP absence below is against the fetched official list https://twrp.me/Devices/Xiaomi/ (84 device links, HEAD 200) — none of these 8 codenames/models appear in it.

### 7.1 POCO F6 / Redmi Turbo 3 — `peridot` (models `24069PC21G` Global, `24069PC21I` India)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900601 | **PATTERN-ONLY** (ID from Xiaomi's live phone-list API; page 403 to scripts, §2) |
| Fastboot ROM example — Global `OS3.0.304.0.WNPMIXM` | https://cdnorg.d.miui.com/OS3.0.304.0.WNPMIXM/peridot_global_images_OS3.0.304.0.WNPMIXM_20260920.0000.00_16.0_global_c9dc254908.tgz | **VERIFIED** HEAD 200, 9,191,540,484 bytes |
| Recovery ROM example — EEA `OS3.0.304.0.WNPEUXM` (full OTA) | https://cdnorg.d.miui.com/OS3.0.304.0.WNPEUXM/peridot_eea_global-ota_full-OS3.0.304.0.WNPEUXM-user-16.0-9474090290.zip | **VERIFIED** HEAD 200, 6,349,009,117 bytes (China example `OS4.0.3.0.XNPCNXM` CN full OTA also HEAD 200, 7,401,229,192 bytes — same pattern) |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)**; guessed `https://twrp.me/xiaomi/xiaomipocof6.html` = 404. Unofficial TWRP builds exist (SourceForge/XDA) — unofficial only |
| OrangeFox official | https://orangefox.download/device/peridot (redirects to device page `…/698f9357e0fcc8ab190d08d5`) | **VERIFIED** HEAD 200; official builds listed on the page (R12 series, maintainer azzychy, per fetched page/search index) |
| PBRP official | https://pitchblackrecovery.com/peridot/ | **None found** (pattern URL 404; official PBRP site is pitchblackrecovery.com — `pbrp.me` does not resolve) |

### 7.2 POCO F6 Pro / Redmi K70 — `vermeer` (POCO F6 Pro model `23113RKC6G`)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900602 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `OS1.0.2.0.UNKMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNKMIXM/vermeer_global_images_OS1.0.2.0.UNKMIXM_20240328.0000.00_14.0_global_a05f14383d.tgz | **VERIFIED** HEAD 200, 9,127,558,528 bytes |
| Recovery ROM example — Global `OS1.0.2.0.UNKMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNKMIXM/miui_VERMEERGlobal_OS1.0.2.0.UNKMIXM_65fd61fc62_14.0.zip | **VERIFIED** HEAD 200, 6,341,851,174 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/vermeer | **None (pattern URL 404)** — corroborated independently: "there is no official OrangeFox recovery for it" / "Not officially [TWRP/OrangeFox]" (xiaomifirmware.com vermeer guide, checked 2026-11-28). Unofficial builds circulate via SourceForge `recovery-for-xiaomi-devices` — unofficial only |
| PBRP official | https://pitchblackrecovery.com/vermeer/ | **None found** (404) |

### 7.3 POCO X6 Pro / Redmi K70E — `duchamp` (models `2311DRK48G/I`, China `2311DRK48C` — secondary source)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900604 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `OS1.0.2.0.UNLMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNLMIXM/duchamp_global_images_OS1.0.2.0.UNLMIXM_20231221.0000.00_14.0_global_33cdc27f06.tgz | **VERIFIED** HEAD 200, 8,074,517,267 bytes |
| Recovery ROM example — Global `OS1.0.2.0.UNLMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNLMIXM/miui_DUCHAMPGlobal_OS1.0.2.0.UNLMIXM_eeaccaffa2_14.0.zip | **VERIFIED** HEAD 200, 5,389,356,154 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/duchamp | **None (pattern URL 404)** — OrangeFox for duchamp exists only as unofficial builds (XDA `[UNOFFICIAL] OrangeFox Recovery 14.1 for duchamp`, GitHub `Dip184/android_device_xiaomi_duchamp`) |
| PBRP official | https://pitchblackrecovery.com/duchamp/ | **None found** (404) |

Note: duchamp is MediaTek (Dimensity 8300-Ultra class) — flashing follows the Xiaomi fastboot/Mi Flash path for stock ROMs, but recovery flashing specifics differ from Qualcomm devices; do not copy a Qualcomm recovery guide onto it.

### 7.4 POCO X6 / Redmi Note 13 Pro 5G — `garnet` (models `23122PCD1G/I` — secondary source)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900609 (portal name: "Redmi Note 13 Pro 5G/POCO X6 5G") | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `V14.0.4.0.TNRMIXM` | https://cdnorg.d.miui.com/V14.0.4.0.TNRMIXM/garnet_global_images_V14.0.4.0.TNRMIXM_20231123.0000.00_13.0_global_bd496fccd8.tgz | **VERIFIED** HEAD 200, 7,876,369,325 bytes |
| Recovery ROM example — Global `V14.0.4.0.TNRMIXM` | https://cdnorg.d.miui.com/V14.0.4.0.TNRMIXM/miui_GARNETGlobal_V14.0.4.0.TNRMIXM_9304fcc382_13.0.zip | **VERIFIED** HEAD 200, 4,984,719,982 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/garnet (redirects to `…/6654e14cd739290feafe4383`) | **VERIFIED** HEAD 200; official R12 builds listed (maintainer DarthJabba9 per OrangeFox-citing index) |
| PBRP official | https://pitchblackrecovery.com/garnet/ | **VERIFIED** HEAD 200; fetched page labels the device "Official" (Redmi Note 13 Pro 5G / Poco X6 5G, codename garnet) |

### 7.5 POCO F5 / Redmi Note 12 Turbo — `marble` (Global model `23049PCD8G`)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900584 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `V14.0.1.0.TMRMIXM` | https://cdnorg.d.miui.com/V14.0.1.0.TMRMIXM/marble_global_images_V14.0.1.0.TMRMIXM_20230320.0000.00_13.0_global_62017b58b6.tgz | **VERIFIED** HEAD 200, 7,647,545,164 bytes |
| Recovery ROM example — Global `V14.0.1.0.TMRMIXM` | https://cdnorg.d.miui.com/V14.0.1.0.TMRMIXM/miui_MARBLEGlobal_V14.0.1.0.TMRMIXM_2805f4cc27_13.0.zip | **VERIFIED** HEAD 200, 5,094,142,768 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** — marble TWRP is unofficial (SKKK builds via SourceForge/Pling; XDA thread titled `[UNOFFICIAL]`) |
| OrangeFox official | https://orangefox.download/device/marble (redirects to `…/67e643686ff0eafb1a750278`) | **Page VERIFIED, builds: none released there yet** — fetched page text: "Xiaomi Poco F5 / Redmi Note 12 Turbo — marble — Maintainer: Ctapchuk — This device has no releases yet." Do not write "download OrangeFox for marble" from the official site; unofficial builds exist elsewhere |
| PBRP official | https://pitchblackrecovery.com/marble/ | **None found** (404) |

### 7.6 POCO F5 Pro / Redmi K60 — `mondrian` (model numbers UNVERIFIED — check the box/Settings; do not publish a guessed number)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900585 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `V14.0.4.0.TMNMIXM` | https://cdnorg.d.miui.com/V14.0.4.0.TMNMIXM/mondrian_global_images_V14.0.4.0.TMNMIXM_20230426.0000.00_13.0_global_8cd4c66273.tgz | **VERIFIED** HEAD 200, 7,407,044,236 bytes |
| Recovery ROM example — Global `V14.0.4.0.TMNMIXM` | https://cdnorg.d.miui.com/V14.0.4.0.TMNMIXM/miui_MONDRIANGlobal_V14.0.4.0.TMNMIXM_80961dabba_13.0.zip | **VERIFIED** HEAD 200, 4,931,059,113 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/mondrian (redirects to `…/6574e52f7f9618c5be6930ab`) | **VERIFIED** HEAD 200; listed on OrangeFox's own device index, with R12-series builds reported from the official server (incl. a Nov 2026 beta) — check the page itself for the current release before linking a build |
| PBRP official | https://pitchblackrecovery.com/mondrian/ | **None found** (404) |

### 7.7 Xiaomi 13 — `fuxi` (model numbers UNVERIFIED)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900575 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Taiwan `V14.0.4.0.TMCTWXM` | https://cdnorg.d.miui.com/V14.0.4.0.TMCTWXM/fuxi_tw_global_images_V14.0.4.0.TMCTWXM_20230203.0000.00_13.0_tw_00d79e0d0c.tgz | **VERIFIED** HEAD 200, 6,389,303,185 bytes. (Taiwan example used because the tracker's Global branch lists no fastboot filename for fuxi; a Global fastboot package certainly exists via the portal — take it from the detail page, do not substitute the TW file for a Global phone without reading §1.3) |
| Recovery ROM example — Global `V14.0.2.0.UMCMIXM` | https://cdnorg.d.miui.com/V14.0.2.0.UMCMIXM/miui_FUXIGlobal_V14.0.2.0.UMCMIXM_c98b5a7f9b_14.0.zip | **VERIFIED** HEAD 200, 5,760,444,021 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/fuxi | **None found** (pattern URL 404) |
| PBRP official | https://pitchblackrecovery.com/fuxi/ | **None found** (404) |

### 7.8 Xiaomi 14 — `houji` (model numbers UNVERIFIED)

| Item | URL | Status |
|---|---|---|
| Official ROM detail page | https://c.mi.com/global/miuidownload/detail/device/1900595 | **PATTERN-ONLY** (§2) |
| Fastboot ROM example — Global `OS1.0.2.0.UNCMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNCMIXM/houji_global_images_OS1.0.2.0.UNCMIXM_20231213.0000.00_14.0_global_7d5eed51bf.tgz | **VERIFIED** HEAD 200, 7,958,849,674 bytes |
| Recovery ROM example — Global `OS1.0.2.0.UNCMIXM` | https://cdnorg.d.miui.com/OS1.0.2.0.UNCMIXM/miui_HOUJIGlobal_OS1.0.2.0.UNCMIXM_484000c3c2_14.0.zip | **VERIFIED** HEAD 200, 5,774,865,861 bytes |
| TWRP official | https://twrp.me/Devices/Xiaomi/ | **None (VERIFIED absence)** |
| OrangeFox official | https://orangefox.download/device/houji | **None found** (pattern URL 404) |
| PBRP official | https://pitchblackrecovery.com/houji/ | **None found** (404) |

---

## 8. Dead / do-not-publish links found during verification (2026-12-11)

| URL | Result |
|---|---|
| https://cdnorg.d.miui.com/tools/MiFlash2019-12-06-0.zip | 404 |
| http://download.appmifile.com/images/2019/07/01/09cdc3a7-5a11-42aa-81f4-be27fe12ce80.msi | 404 |
| https://cdnorg.d.miui.com/tools/MiFlash20220507.zip | 404 (20220507 build found only on unofficial mirrors, §3) |
| https://www.realme.com/global/support/software-update | 404 (use a regional segment: in / mea-en / eu) |
| https://twrp.me/xiaomi/xiaomipocof6.html , https://twrp.me/realme/realmegtneo3.html , https://twrp.me/realme/realmec71.html | 404 (guessed slugs — also absent from the fetched official lists) |
| https://orangefox.download/device/vermeer , …/duchamp , …/fuxi , …/houji , …/RMX3561 , …/RMX5303 | 404 (no official OrangeFox device page under these codenames) |
| https://pitchblackrecovery.com/{peridot,vermeer,duchamp,marble,mondrian,fuxi,houji}/ | 404 (only `garnet` exists, §7.4) |
| https://pbrp.me/ | DNS does not resolve — official PBRP site is https://pitchblackrecovery.com/ |

## 9. Method note

Every VERIFIED file above was requested with HEAD (falling back to a 1-byte range GET) on 2026-12-11; quoted sizes are the servers' own `Content-Length` values. Two systematic blocks were handled explicitly rather than papered over: `c.mi.com` detail pages and `bigota.d.miui.com` files return Akamai 403 to scripted clients (hence PATTERN-ONLY for detail pages, and cdnorg.d.miui.com — the same Xiaomi CDN path — used for the verified file checks). Re-run a browser check on PATTERN-ONLY rows before publishing, and re-check "latest version" claims at publish time — ROM portals update without notice, which is exactly why this document quotes versions only where a fetched filename/page proves them.
