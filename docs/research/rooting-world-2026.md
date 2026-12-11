# Bootloader Unlocking and Rooting Worldwide — Current Situation, 2026

**As of Dec 2026, per sources searched in Dec 2026.** This is a reference
note for this guides site, not a how-to. Every factual claim below has a
source URL. Anything that could not be verified from an official doc/blog,
XDA, reputable tech press, or the project's own repository is marked
**UNVERIFIED**. No download links are given except official project
repository pages in Section 1. Dates are only those stated by the cited
source.

## Table of contents

1. [Rooting methods — current state](#1-rooting-methods--current-state)
2. [Play Integrity / Safety situation, 2026](#2-play-integrity--safety-situation-2026)
3. [Per-brand unlock + root status, 2026](#3-per-brand-unlock--root-status-2026)
   - 3.1 Google Pixel
   - 3.2 Samsung
   - 3.3 Xiaomi / POCO / Redmi (HyperOS)
   - 3.4 Realme / Oppo / OnePlus
   - 3.5 Motorola
   - 3.6 Nothing
   - 3.7 ASUS
   - 3.8 Sony
   - 3.9 Nokia / HMD
   - 3.10 Tecno / Infinix (Transsion)
4. [Recovery landscape, 2026](#4-recovery-landscape-2026)
5. ["Everything current situation" summary box](#5-everything-current-situation-summary-box)
6. [Appendix A — UNVERIFIED / conflicting items](#appendix-a--unverified--conflicting-items)
7. [Appendix B — Source key](#appendix-b--source-key)

---

## 1. Rooting methods — current state

### 1.1 The three official projects, and who actually maintains them in 2026

| Project | Official repository | Latest version found in Dec 2026 searches | Maintained / active in 2026? |
|---|---|---|---|
| Magisk | https://github.com/topjohnwu/Magisk | v31.1 stable, released 25 Oct 2026 per the changelog and release summaries | Yes — see below |
| KernelSU | https://github.com/tiann/KernelSU | v3.3.1, released 12 Oct 2026 on GitHub Releases | Yes — see below |
| APatch | https://github.com/bmax121/APatch | 11289 listed as latest release (30 Nov 2026); 11282 released 15 Oct 2026 | Yes — see below |

- **Magisk (official, topjohnwu).** The official changelog lists
  v31.1 (2026.10.24) as a release after v31.0 (2026.9.4), v30.7
  (2026.2.23) and v30.6 (2025.12.1):
  https://topjohnwu.github.io/Magisk/changes.html . Secondary summaries
  of the official release notes describe v31.1 as the current stable
  release and note it removes the app-hiding (repackaging) feature and
  the stub app, removes interactive superuser request prompts in favour
  of granting access ahead of time, and drops Android 6.0 support
  (Android 7.0 minimum):
  https://www.droidrooter.com/blog/magisk-modules-guide-2026 and
  https://www.droidrooter.com/blog/magisk-hide-alternatives . The
  author is still publishing in 2026, i.e. topjohnwu has not abandoned
  the project; the v31 line is a major app rewrite (v31.0: Jetpack
  Compose/Material 3 UI, built-in terminal, remote OTA image extraction):
  https://github.com/topjohnwu/Magisk/releases .
- **KernelSU (official, tiann / weishu).** GitHub Releases lists
  v3.3.1 after v3.3.0 (Aug 2026), v3.2.x (Mar–Jun 2026), v3.1.0
  (Feb 2026) and v3.0.0 (Nov 2025):
  https://github.com/tiann/KernelSU/releases and
  https://github.com/tiann/KernelSU/releases/expanded_assets/v3.3.1 .
  v3.3.1 assets are LKM modules (`.ko` per kernel branch) and the
  manager APK, not ready-to-flash GKI `boot.img` files — consistent
  with the v3.0 policy change discussed in §1.3:
  https://kernelsu.org/guide/installation.html .
- **APatch (official, bmax121).** APatch describes itself as a
  kernel-based root solution relying on KernelPatch, with APM
  (Magisk-like modules) and KPM (kernel modules that can hook kernel
  functions), and says downloads are via its GitHub Releases page only:
  https://github.com/bmax121/APatch/releases/latest . Release 11282
  (15 Oct 2026) warns that SELinux-hide and KPM adaptability still have
  issues on some kernels:
  https://github.com/bmax121/APatch/releases/tag/11282 . A release
  index lists 11289 as latest, dated 30 Nov 2026:
  https://thecustomrom.com/mods/apatch .

**Bottom line on maintenance, Dec 2026:** all three official projects
above show 2026 releases. Magisk remains the userspace, patch-the-image
solution; KernelSU and APatch are kernel-based. Which one a given
device can use depends on its kernel/partition layout, not on
preference alone — see §1.4.

### 1.2 Notable forks — status, with caveats

Forks are **not** official projects and are not given repository links
here. Status summaries below rely on secondary sources.

- **Magisk Alpha** — described in secondary sources as an unofficial
  experimental fork by vvb2060, a Magisk contributor, distributed
  outside the official GitHub releases (historically via a Telegram
  channel / App Center), used as a test-bed for features later merged
  upstream: https://grokipedia.com/page/Magisk_Alpha and
  https://magiskapkdownload.org/magisk-alpha (updated 3 Aug 2026).
  **UNVERIFIED:** no primary Alpha release page was located in Dec 2026
  searches, so its current (late-2026) release cadence cannot be
  confirmed from a primary source.
- **Kitsune Mask (formerly Magisk Delta, by HuskyDG)** — AlternativeTo
  lists it as discontinued, with its GitHub repository archived in
  August 2025: https://alternativeto.net/software/kitsune-mask/about .
  XDA discussion in 2025–2026 mentions community forks continuing under
  the Kitsune name, but those are not the original HuskyDG project:
  https://xdaforums.com/t/discussion-kitsune-mask-another-unofficial-mask-of-magisk.4460555/page-111 .
  **UNVERIFIED:** activity/quality of those successor forks.
- **KernelSU-Next** — a fork of KernelSU (originating from the
  pershoot/rifsxd line) that syncs with upstream and adds SUSFS
  support; its v3.2.0 release (2026) mirrors upstream changes:
  https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.2.0
  (cited as a release-history source only). A curated 2026 list
  recommends KernelSU-Next where a kernel is outside the upstream
  supported range or SUSFS is wanted without rebuilding:
  https://github.com/fynks/awesome-kernelsu .
- **SukiSU Ultra (increasingly called SukiSU Nova)** — a fork of
  KernelSU, now independently maintained, adding KPM support,
  built-in susfs tooling and non-GKI support; latest releases in the
  v4.3.0 line were published in 2026:
  https://hysenlabs.com/projects/sukisu-ultra-sukisu-ultra (analysis,
  updated Sep 2026) and
  https://github.com/fynks/awesome-kernelsu (curated list, Jun 2026).
- **WildKSU** — described by its own README  as a
  fork of KernelSU-Next focused on customisation/root-hiding, carrying
  a warning that it is in testing mode and releases should be
  considered unstable until v1.0.0:
  https://github.com/MoYiha/Wild_KSU (cited as a status source only).
  Independent late-2026 confirmation of its maintenance state is
  thin: **UNVERIFIED** beyond that self-description.

Module compatibility note: a 2026 curated list states that official
KernelSU, KernelSU-Next, SukiSU, BakaSU and similar forks share the
same metamodule scripts, so a metamodule ZIP is largely portable
between them, while SukiSU/FinaSU bundle their own mount engines:
https://github.com/fynks/awesome-kernelsu . Treat any single list's
recommendations as community opinion, not upstream policy.

### 1.3 Patching `boot` vs `init_boot` (Android 13+), and LKM vs GKI

**`boot` vs `init_boot`.** Magisk's official docs state: starting with
Android 13 and GKI 2.0, Google decoupled the generic kernel from the
generic ramdisk — the `boot` partition contains only the GKI kernel
and the generic first-stage ramdisk moved to a separate `init_boot`
partition (or `vendor_boot` on some devices). You patch whichever
partition contains the ramdisk (`boot.img`, `init_boot.img` or
`vendor_boot.img`); devices without a boot ramdisk patch
`recovery.img` instead, and Samsung devices patch the `AP` tar
image(s):
https://topjohnwu.github.io/Magisk/boot.html and
https://topjohnwu.github.io/Magisk/install.html . KernelSU's official
installation guide says the same for LKM mode: patch `init_boot.img`
on devices that use a separate `init_boot` partition (commonly devices
launched with Android 13+), otherwise `boot.img`, based on the
device's partition layout and stock firmware — not on the Android
version number alone:
https://kernelsu.org/guide/installation.html .

**LKM mode (KernelSU).** LKM = Loadable Kernel Module. The stock
kernel is kept; a `.ko` module is loaded into it, normally by patching
the ramdisk image (`init_boot.img`/`boot.img`) so the module loads at
boot. The official guide positions LKM as the mode to use since
KernelSU v3.0, because official GKI-image support was discontinued and
current releases ship LKM artefacts instead of ready-to-flash
`boot.img` files. Advantages stated by the project/secondary guides:
no kernel replacement (stock kernel tuning preserved), in-manager
updates, OTA-friendly (install to the inactive slot), and temporary
root/load scenarios without flashing a replacement kernel:
https://kernelsu.org/guide/installation.html and
https://droidwin.com/how-to-root-android-device-via-kernelsu-3-methods .

**GKI mode (KernelSU, legacy for official releases).** GKI mode
replaced the device's kernel with a Generic Kernel Image built with
KernelSU integrated. Historically it was more universal (it worked
where LKM could not, e.g. some Knox-enabled Samsung devices, and did
not require waiting for official firmware as long as the KMI matched),
but since v3.0 the official project no longer publishes or officially
supports ready-to-flash GKI images; the instructions are kept only as
legacy reference for people who build their own kernel. Emulator/WSA/
Waydroid users and fork/custom-kernel builders still use self-built
GKI images:
https://kernelsu.org/guide/installation.html and
https://github.com/tiann/KernelSU/blob/main/website/docs/guide/installation.md .
Note the GKI-priority rule: if both are present, GKI mode takes
precedence and LKM is ignored:
https://droidwin.com/how-to-root-android-device-via-kernelsu-3-methods .

### 1.4 Typical choice per device class (as documented by the projects)

- **Most stock Android phones (Pixel, Motorola, Nothing, etc.),
  newcomer-friendly path:** Magisk patching the stock
  `boot`/`init_boot` image extracted from the official firmware/OTA —
  no custom kernel build required, and the official docs cover
  Pixel/Googlebook seamless-OTA retention and the Samsung AP-tar
  variant separately: https://topjohnwu.github.io/Magisk/install.html .
- **GKI 2.0 phones with a matching official LKM build or a custom
  kernel:** KernelSU in LKM mode, or a fork (KernelSU-Next/SukiSU)
  where the kernel is outside upstream's supported range, SUSFS is
  wanted, or KPM modules are needed:
  https://github.com/fynks/awesome-kernelsu and
  https://kernelsu.org/guide/installation.html .
- **Phones whose stock kernel you want to keep but which are not
  served by a KernelSU LKM build:** APatch, which patches the stock
  kernel image (KernelPatch) rather than requiring a rebuilt kernel,
  and adds KPM modules; it requires a `CONFIG_KALLSYMS=y` kernel per
  secondary summaries and carries a SuperKey concept distinct from the
  manager password: https://thecustomrom.com/mods/apatch and
  https://github.com/bmax121/APatch/releases/latest .
- **Samsung (where unlockable at all — see §3.2):** Magisk via the
  patched `AP` tar is the documented route; rooted Samsung devices
  cannot upgrade via OTA and must be updated manually with
  `HOME_CSC`: https://topjohnwu.github.io/Magisk/install.html#samsung-devices .
  KernelSU LKM may not work on Knox-enabled Samsung devices per the
  KernelSU guide's GKI section:
  https://kernelsu.org/guide/installation.html .

These are positioning statements from project docs and curated
community lists, not guarantees for any specific model — KMI, security
patch level and anti-rollback must match (KernelSU's guide explicitly
warns that flashing a kernel whose security patch level is older than
the device's can bootloop):
https://kernelsu.org/guide/installation.html .

---

## 2. Play Integrity / Safety situation, 2026

### 2.1 What the verdicts are

Google's Play Integrity API returns, among other things, a *device
recognition verdict* with three labels. The official verdicts page is
https://developer.android.com/google/play/integrity/verdicts :

- **`MEETS_BASIC_INTEGRITY`** — the weakest device label. Under the
  revised rules it indicates the check ran on a physical Android
  device with Android Platform Key Attestation present; the bootloader
  may be locked or unlocked and boot state may be verified or
  unverified, and Google gives no security/compatibility assurance.
  Google's own FAQ says rooted devices are eligible for this verdict
  “so long as key attestation is present”:
  https://developer.android.com/google/play/integrity/improvements#faq .
- **`MEETS_DEVICE_INTEGRITY`** — requires a hardware-backed, positive
  verified-boot verdict (Android 13+ table, estimated impact ~0.4%):
  https://developer.android.com/google/play/integrity/improvements .
  In practice this means a locked bootloader running a certified
  manufacturer image.
- **`MEETS_STRONG_INTEGRITY`** — DEVICE plus a security update within
  the last year (Android 13+ table, estimated ~14.5% decrease in
  strong responses from that new requirement):
  https://developer.android.com/google/play/integrity/improvements .

BASIC and STRONG are *optional* labels an app must opt in to receive;
by default an app receives DEVICE or nothing. The existing optional
signals (except device attributes) are `meets-basic-integrity`,
`meets-strong-integrity`, recent device activity, device recall
(beta), Play Protect status and app access risk:
https://developer.android.com/google/play/integrity/improvements#faq .

### 2.2 What changed — the May 2025 hardware-backed transition

Google announced on 3 Dec 2024 that, on Android 13+, Play Integrity
would require and make greater use of hardware-backed security signals
via Android Platform Key Attestation, that it would adjust verdicts
when it detects key compromise without requiring developer work, and
that all API integrations would automatically transition to the new
verdicts in May 2025:
https://android-developers.googleblog.com/2024/12/making-play-integrity-api-faster-resilient-private.html .
The official improvements page tabulates the May 2025 changes:
DEVICE now requires hardware-backed positive verified boot; BASIC
(optional) requires Android Platform Key Attestation (boot state may
be verified or unverified); STRONG requires a security update in the
past year; and optional signals on Android 13+ require the requesting
app to have been installed or updated by Google Play (Play license
verdict likewise on Android 6+):
https://developer.android.com/google/play/integrity/improvements .
Android Authority's May 2025 coverage summarises the same change and
notes BASIC still passes on rooted/unlocked devices, while DEVICE was
tightened to hardware-backed signals:
https://www.androidauthority.com/google-play-integrity-hardware-attestation-3561592 .

Consequences of the design (stated plainly, no bypass instructions):
on Android 13+, secure hardware signs the boot state and the key the
OS was signed with, so a device with an unlocked bootloader or a
self-signed custom ROM cannot honestly present a positive
verified-boot verdict. Secondary Dec-2026 analysis makes the same
point and notes Google's revocation lever exists because
factory-provisioned attestation ("keybox") keys can leak and are then
revoked server-side:
https://asfaleia-tech.com/blog/play-integrity-api-bypass-guide and
https://dev.to/alanwest/banking-app-not-working-on-grapheneos-or-lineageos-skip-playintegrityfix-18n7 .
**UNVERIFIED:** the current efficacy of any particular third-party
hiding module or leaked keybox at any given moment in Dec 2026 — by
Google's own stated design these are revocable, and no primary source
can certify them as working at publication time. This note
intentionally contains no bypass steps and no keybox sources.

### 2.3 Practical effects by app category

- **Google Wallet (tap-to-pay):** treated as not supported on rooted/
  unlocked devices; Google lists rooted and unlocked phones as
  unsupported for tap-to-pay, and DEVICE/STRONG on Android 13+ fail
  without hardware proof of a locked bootloader:
  https://magiskguide.com/troubleshooting/banking-apps (secondary,
  summarising Google's position, updated Oct 2026).
- **Banking / finance apps:** outcomes split by the app's *own*
  root checks (often hideable in principle) versus a Play Integrity
  DEVICE/STRONG requirement (hardware-backed on Android 13+, so not
  honestly obtainable unlocked). The same secondary source separates
  these layers explicitly:
  https://magiskguide.com/troubleshooting/banking-apps .
- **WhatsApp:** XDA/DroidWin reports through 2025 describe WhatsApp
  flagging unlocked-bootloader/rooted environments (including
  “unofficial device” login errors) and workarounds being version-
  dependent — i.e. app-specific enforcement that changes over time,
  not a Google-wide rule:
  https://xdaforums.com/t/whatsapp-and-strong-integrity and
  https://droidwin.com/how-to-run-whatsapp-on-rooted-unlocked-bootloader-devices .
  **UNVERIFIED** as a blanket 2026 rule: whether a given WhatsApp
  build blocks a given rooted device must be checked per version.
- **Netflix / HD DRM:** this is governed by Widevine (L1 vs L3), not
  by Play Integrity. Multiple sources describe unlocking/rooting
  commonly downgrading Widevine to L3 (SD playback) because the DRM
  trust chain/attestation keystore changes, with behaviour varying by
  device and sometimes recoverable on relock:
  https://www.webidroid.com/android/what-is-widevine-on-android (Jul
  2026) and https://android.stackexchange.com/questions/220878/will-nextflix-widevine-l1-play-with-magisk .
  Per-device permanence is **UNVERIFIED** in general — check the exact
  model before unlocking.

### 2.4 Honest summary: where rooting stands vs detection, Dec 2026

Rooting itself is not blocked by Play Integrity — BASIC is explicitly
available to rooted devices with key attestation
(https://developer.android.com/google/play/integrity/improvements#faq).
What *is* effectively closed, on Android 13+, is honestly passing
DEVICE and STRONG while unlocked: those now require hardware-backed
proof of locked, certified, recently-patched software
(https://developer.android.com/google/play/integrity/improvements).
Apps that require DEVICE/STRONG (or run their own checks) will
therefore refuse, degrade, or restrict features on unlocked/rooted
devices, and any spoofing concept relying on leaked attestation keys
sits under Google's stated key-compromise revocation power
(https://android-developers.googleblog.com/2024/12/making-play-integrity-api-faster-resilient-private.html).
SafetyNet is legacy: API integrations completed migration to Play
Integrity with the May 2025 transition above.

---

## 3. Per-brand unlock + root status, 2026

Pattern note: “official ROM/recovery source” below means the maker's
own firmware/download machinery as documented by that maker or by
device-maintainer wikis (e.g. LineageOS). Where no maker page could be
located, that is stated rather than guessed.

### 3.1 Google Pixel

- **Policy/method:** standard `fastboot flashing unlock` after
  enabling OEM unlocking in Developer options; factory images and
  full OTAs are published by Google at
  https://developers.google.com/android/images , which says it is
  typically easier and safer to sideload the full OTA than flash a
  factory image, that factory images erase all data, and that the
  bootloader should be relocked afterwards:
  https://developers.google.com/android/images .
- **Carrier exception:** Pixels sold by Verizon in the US are
  delivered with a locked bootloader with no official unlock, even
  after SIM/carrier unlocking — stated by Verizon support on its own
  community forum:
  https://community.verizon.com/discussion/1770591/google-pixel-6a-oem-locked-even-with-other-carriers .
  The same model bought factory-unlocked behaves differently, so
  purchase channel/SKU matters (secondary analysis:
  https://imeicheckpro.com/guides/google-pixel-carrier-lock-bootloader-oem-toggle ).
- **Anti-rollback:** Google's factory-image page carries special
  warnings that certain Pixel updates (e.g. May 2025 for some models,
  May 2026 for Pixel 10 series) increment the bootloader
  anti-rollback version, after which older builds cannot be flashed/
  booted and an inactive-slot fallback can leave the device
  unbootable:
  https://developers.google.com/android/images .
- **Root method:** Magisk patching stock `boot`/`init_boot` from the
  factory image/OTA, per the official install guide (Pixel devices
  use seamless A/B slots; Magisk documents retaining root across OTA
  on such devices):
  https://topjohnwu.github.io/Magisk/install.html .
- **Warranty:** a blanket statement could not be verified from a
  Google warranty page in these searches — **UNVERIFIED**; check the
  warranty terms for the country/SKU of sale.

### 3.2 Samsung (Galaxy)

- **Unlock method where it exists:** Developer options → OEM
  unlocking, then Download-mode unlock, then patched `AP` firmware via
  Odin. Magisk's official Samsung section instructs checking OEM Lock
  and KnoxGuard (RMM) status in Download mode first: values include
  `OEM Lock: ON (L/U)` states, and KnoxGuard `Active`/`Locked`
  (remotely locked by operator/insurer) prevents Magisk regardless of
  bootloader state; `Prenormal` is temporary and should clear after
  168h uptime; if no OEM Lock value is shown the device is probably
  not unlockable due to market limitations (USA/Canada):
  https://topjohnwu.github.io/Magisk/install.html#samsung-devices .
- **KG / RMM (Knox Guard) lock:** in `Prenormal` state the OEM unlock
  toggle is hidden/greyed-out and custom binaries are refused
  (“Only official released binaries are allowed to be flashed”);
  clearing it requires stock firmware, a SIM/network connection and
  ~7 days (168h) without reboot:
  https://www.thecustomdroid.com/prevent-prenormal-rmm-state-on-samsung-galaxy-devices and
  https://droidwin.com/how-to-fix-samsung-bootloop-due-to-prenormal-kg-rmm-state .
- **Knox trip permanence:** unlocking/flashing unsigned software trips
  the Knox warranty e-fuse (`ro.vendor.boot.warranty_bit` = 1)
  permanently — relocking does not reset it — and breaks Knox-gated
  features; warranty consequences are stated to depend on country and
  failure type rather than being automatic everywhere:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.1-samsung and
  https://www.itechguides.com/how-to-oem-bootloader-unlock-and-root-in-one-ui-8-eligible-samsung-models-not-all-samsung (Aug 2026).
- **One UI 8 change (2025, still the position in 2026 sources):**
  Android Authority (27 Jul 2025) reports Samsung disabling bootloader
  unlocking in One UI 8 beyond the previous US-only restriction: the
  bootloader configuration sets `androidboot.other.locked=1` even on
  non-US devices, hiding the OEM unlocking toggle, and unlocking code
  appears stripped entirely:
  https://www.androidauthority.com/samsung-bootloader-unlocking-disabled-one-ui-8-3581366 .
  Contemporary XDA/SammyGuru analysis reached the same conclusion for
  devices shipping with or updated to One UI 8 (Z Fold 7, Z Flip 7,
  S25 series):
  https://sammyguru.com/breaking-samsung-removes-bootloader-unlocking-with-one-ui-8 .
  Pre-One-UI-8 international models that already exposed OEM unlocking
  are the unlockable population; North American models historically
  lacked the toggle. Paid third-party “unlock” services referenced in
  community wikis are unofficial and at the buyer's risk:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.1-samsung .
- **OTA behaviour rooted:** no OTA upgrades once rooted; update
  manually with new firmware, patched `AP`, and `HOME_CSC` (not
  `CSC`) for upgrades:
  https://topjohnwu.github.io/Magisk/install.html#samsung-devices .
- **Official firmware pattern:** Samsung firmware via Odin tar
  packages (`BL/AP/CP/CSC`); Magisk's guide is the maker-of-record
  documentation for the patching workflow:
  https://topjohnwu.github.io/Magisk/install.html#samsung-devices .
  (Exact current Samsung download portal URL **UNVERIFIED** in these
  searches; do not guess it on the guides site — see Appendix A.)

### 3.3 Xiaomi / POCO / Redmi (HyperOS)

- **Official method:** bind the device to a Mi Account in Settings →
  Developer options → Mi Unlock status (“Bind account and device”),
  then unlock with Xiaomi's Mi Unlock (miflash_unlock) tool on PC
  while signed in with the same account. Xiaomi's official FAQ page
  describes exactly this flow and warns unlocking invalidates the
  official warranty and reduces security:
  https://www.mi.com/global/support/faq/details/KA-07238 .
- **Eligibility (official FAQ):** HyperOS unlock access is “only
  available to some users” per audit result; only accounts/devices
  outside Mainland China can apply; privileges are time-sensitive and
  must be re-applied for after expiration; the FAQ states “Supports up
  to 3 devices unlocked per account”, a >30-day interval between
  unlocks under the same account, SIM-pairing limits, and that Xiaomi
  Community is the only official application channel:
  https://www.mi.com/global/support/faq/details/KA-07238 .
- **Eligibility (2025 secondary reporting — CONFLICTS with the FAQ
  text above):** multiple 2025 sources report that from 1 Jan 2025
  Xiaomi allows only **1 device per account per year** (down from 3),
  requires all steps on the same device, and gives a 14-day (336h)
  window after approval:
  https://sangamshrestha.com/the-current-state-of-xiaomi-bootloader-unlocking-in-2025 (25 Jul 2025) and
  https://miuirom.org/updates/xiaomi-bootloader (states the 1/year
  limit and that changed account security info within 180 days can
  cause rejection). A community-maintained wall-of-shame wiki likewise
  records the 1-per-year rule from 1 Jan 2025:
  https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/brands/xiaomi/README.md .
  **UNVERIFIED / conflicting:** the exact current quota, waiting
  period and window in Dec 2026 could not be settled from a single
  dated official page — Xiaomi's live FAQ text and 2025 reporting
  disagree. Guides must tell readers the Mi Unlock tool / Xiaomi
  Community audit result for *their* account is authoritative, and
  must not hard-code “72h / 168h / 15-day” waits (a 2026 guide makes
  the same caution):
  https://www.itechguides.com/how-to-unlock-the-bootloader-on-xiaomi-hyperos-2-android-15 (Aug 2026).
- **China HyperOS devices:** secondary sources report China-region
  HyperOS devices cannot request unlocking — **UNVERIFIED** against a
  dated Xiaomi China announcement in these searches:
  https://sangamshrestha.com/the-current-state-of-xiaomi-bootloader-unlocking-in-2025 .
  Xiaomi's global FAQ does limit the described privilege to
  non-Mainland-China accounts/devices:
  https://www.mi.com/global/support/faq/details/KA-07238 .
- **Official ROM pattern:** HyperOS Recovery ROMs (`.zip`, installed
  via the system updater/stock recovery, locked bootloader OK for
  matching-region builds) vs Fastboot ROMs (`.tgz`, flashed via Mi
  Flash in fastboot mode, unlocked bootloader required for ordinary
  consumer flashing):
  https://miservicecentre.com/downloads/xiaomi/firmware and
  https://blog.rottenwifi.com/how-to-download-and-install-hyperos-on-xiaomi-recovery-and-fastboot-guide (Aug 2026).

### 3.4 Realme / Oppo / OnePlus (Oplus)

These three share ColorOS-based software and backend, but their 2026
unlock positions differ sharply. Treat every claim as
model + region + shipped-firmware specific.

**Oppo.**
- Historically Oppo ran a “Deep Testing” (in-depth test) application
  programme, originally for mainland-China devices, with conditions
  such as device age >3 months, no application in 60 days, account
  login >60 days, and quota limits:
  https://www.sohu.com/a/277088918_114760 (2018 announcement report).
- Current position per a 2026 service-matrix source: Oppo removed the
  deep-test app from ColorOS 14 in early 2024, most current Oppo
  models (Find X8/X7…, Reno 12/11/10…) have no official unlock path,
  with pre-2022 devices the main exceptions:
  https://www.droidrooter.com/devices/realme-oppo (May 2026).
  **UNVERIFIED** as an official policy statement — no dated Oppo
  announcement of the removal was located; corroborate per model
  (LineageOS device pages are a practical cross-check, see Realme).

**Realme.**
- Realme's route where it exists is the Deep Testing / In-Depth Test
  app from Realme/HeyTap Community, not a PC tool:
  https://thecustomrom.com/guides/realme-deep-testing (updated Oct
  2026).
- That Oct-2026 guide, citing LineageOS install pages checked
  19 Oct 2026, states Deep Testing applies only to Chinese-market
  Realme devices with Chinese-region stock ROM on some models (e.g.
  GT7 Pro), while other models (e.g. 9 Pro 5G page) state no official
  unlock method is available; many recent/non-China models have no
  official unlock at all:
  https://thecustomrom.com/guides/realme-deep-testing .
- Social-media claims that Realme “shut down the DeepTest server for
  global devices” circulate (e.g. TikTok, Nov 2026 index) but are
  **UNVERIFIED** anecdote:
  https://www.tiktok.com/discover/if-your-boot-low-a-dirt-is-graid-off-how-to-unlock-the-bootloader .

**OnePlus.**
- *Global models:* standard fastboot unlock (OEM unlocking →
  `fastboot flashing unlock`) on most global devices; T-Mobile/Metro
  US editions need an unlock token + proof of purchase:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.4-oneplus (Feb 2026).
- *China models shipping with ColorOS 16+ (from late 2025):* OnePlus
  China announced Deep Testing becomes mandatory before unlocking.
  Aug 2025 reporting of the announcement said review takes 1–2
  business days with no quiz and no monthly quota:
  https://androplus.jp/en/entry/china-oneplus-bootloader-unlock and
  https://oxygenupdater.com/article/530 .
  The official OnePlus China community thread, updated 24 Jul 2026,
  supersedes parts of that: conditions now include a 60-day-old
  account with real-name/face + phone binding, 7-day continuous login
  on the device, no application in the last 30 days (same real-name),
  max 4 unlocked devices/year, non-government/carrier mainland-China
  devices only, latest Deep Testing app, and a **quota released on
  the 1st of each month** (first release in September for already-
  supported models); review is stated as 7 working days:
  https://bbs.oneplus.com/thread/2175833961601695750 .
  Whether the quota/slot mechanic applies unchanged to every
  ColorOS 16/17 model in Dec 2026 is **UNVERIFIED** beyond that
  thread; guides should link the community announcement pattern
  (OnePlus Community → ColorOS Upgrade Assistant) rather than promise
  slot timing.
- *China models on ColorOS 15 or earlier, and global models:*
  unaffected by the China Deep Testing requirement per the same
  announcement:
  https://androplus.jp/en/entry/china-oneplus-bootloader-unlock .

Root method on unlockable Oplus devices follows the generic pattern
(official-firmware `boot`/`init_boot` patch for Magisk, or a matching
custom-kernel LKM build for KernelSU forks) — see §1.4. No Oplus-wide
exception was found in primary sources.

### 3.5 Motorola

- **Official programme exists.** Motorola Support states most of its
  latest devices support the Bootloader Unlock programme, with
  restrictions such as carrier-exclusive models (Verizon, AT&T,
  Tracfone), and directs users to its bootloader page: sign in,
  obtain the Device ID, submit “Can my device be unlocked?”:
  https://en-us.support.motorola.com/app/answers/detail/a_id/87215/~/what-devices-are-supported-by-the-bootloader-unlock-program .
- **Method (secondary summary of the official flow, checked
  3 Dec 2026):** `fastboot oem get_unlock_data` → submit the joined
  string on Motorola's page → code by email → `fastboot oem unlock
  <code>`; carrier-exclusive models are excluded, the device is wiped,
  and warranty ends when the code is issued:
  https://www.droidrooter.com/blog/unlock-motorola-bootloader .
- Motorola's own legacy unlock page warns unlocking erases all
  content/data, may break apps/encryption/key functions, and does not
  change subsidy (carrier) lock status:
  https://en-me.support.motorola.com/app/standalone/bootloader/unlock-your-device-a .

### 3.6 Nothing

- **Method evidenced:** Nothing (and CMF) phones use the standard
  fastboot flow — OEM unlocking + USB debugging, then
  `fastboot flashing unlock` on Qualcomm models (Phone 1/2/2a…) and
  `fastboot oem unlock` reported for MediaTek CMF Phone 1 — with no
  account, waiting period or server approval in the documented
  guides:
  https://hosbootloader.blogspot.com/2025/07/how-to-unlock-bootloader-on-nothing.html (Jul 2025) and
  https://xdaforums.com/t/nothing-phone-2-bootloader-unlocking-relocking-rooting-guide.4702114 .
  A Feb 2026 community wiki likewise classifies Nothing as offline
  standard fastboot unlock, “equivalent to unlocking a Google Pixel”:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.15-nothing .
- **UNVERIFIED:** no Nothing-published unlock policy page was located
  in Dec 2026 searches, so “officially supported by Nothing” as a
  policy claim (vs. works in practice) cannot be asserted from a
  primary source. Stock firmware/flash-script locations likewise
  could not be pinned to a primary URL — mark **UNVERIFIED** on the
  guides site until a Nothing source URL is found.

### 3.7 ASUS (ROG Phone / Zenfone)

- **Officially discontinued.** An ASUS staff statement on ZenTalk
  (thread dated Jan 2026 in the index; the position was first stated
  by ASUS in Oct 2025 per the community wiki) says: “ASUS phones
  released after January 2024 will no longer actively provide the
  Bootloader Unlock Tool. For models released in 2023 or earlier…
  the Unlock Tool has been discontinued from the ASUS official website
  due to stability considerations”:
  https://zentalk.asus.com/t5/rog-phone-8/end-of-era-at-least-unlock-bootloader-option-for-rog-phones/td-p/502840 and
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.11-asus .
- The web unlock tool had already gone offline in Nov 2023 and never
  returned:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.11-asus .
- Consequence for 2026 guides: post-Jan-2024 ASUS phones (ROG Phone 8
  series, Zenfone 11 Ultra onwards) have no official unlock; do not
  present old unlock-tool downloads as current:
  https://thecustomrom.com/guides/asus-rog-zenfone-guide (updated
  Nov 2026).

### 3.8 Sony (Xperia)

- **Official programme still documented.** Sony Open Devices'
  official how-to says: check `*#*#7378423#*#*` → Service info →
  Configuration → Rooting Status — “Bootloader unlock allowed: Yes”
  means you may continue, “No”/missing means the device cannot be
  unlocked; obtain the unlock code for the IMEI from Sony's unlock
  page, then `fastboot oem unlock 0x<UNLOCKCODE>`:
  https://developerworld.wpp.developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader .
- Sony warns unlocking triggers a factory reset, may erase encryption
  keys, and “most likely” voids device/operator warranty; unlocking
  does not itself grant root, and DRM security keys cannot be
  restored / the device cannot be returned to a locked original state
  (generic Sony ROM can be flashed, without automatic upgrades):
  https://developerworld.wpp.developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader .
- A secondary Oct-2026 guide confirms the programme page was still
  live and describes the same no-waiting IMEI-code flow:
  https://thecustomrom.com/guides/unlock-bootloader-sony .
  (Whether *every* current Xperia model is listed as
  unlock-allowed is per-unit via the Rooting Status check — operator
  restrictions apply, per Sony's FAQ on the same page.)

### 3.9 Nokia / HMD — historical note

- HMD Global said in 2017 it would not offer official bootloader
  unlocking for Nokia Android phones (security rationale), while
  promising kernel source releases instead:
  https://www.fonearena.com/blog/230808/hmd-global-confirms-it-will-not-unlock-bootloader-on-nokia-android-smartphones.html .
- HMD later operated an official unlock only for the Nokia 8; by
  Jun 2020 XDA reported that server offline (later restored briefly),
  and community loopholes on select models (3.2/4.2) proved unstable:
  https://www.xda-developers.com/hmd-global-allegedly-killed-off-official-nokia-bootloader-unlock .
- **2026 position:** no HMD official unlock programme was located in
  Dec 2026 searches; a specialist KB summarises “Nokia/HMD does not
  provide an official bootloader unlock program”:
  https://www.code-gsm.com/home/page?id=26&article=82 .
  Treat any current-model unlock claim as **UNVERIFIED** without a
  primary HMD source. (Historical loader/OST lore is not a supported
  path.)

### 3.10 Tecno / Infinix (Transsion, incl. Itel)

- **UNVERIFIED official policy:** no Tecno/Infinix official unlock
  portal or dated policy page was located in Dec 2026 searches.
  Do not state Transsion “officially supports” unlocking.
- **What secondary sources document:** on some 2021–2023 MediaTek/
  Qualcomm Transsion models, the classic fastboot flow (`fastboot
  flashing unlock` / `fastboot oem unlock`, command varying by
  firmware) works after enabling OEM unlocking; on locked-down units
  fastboot returns “unknown command”:
  https://hosbootloader.blogspot.com/2025/07/how-to-unlock-bootloader-on-infinix.html (Jul 2025) and
  https://freedom251.com/how-to-unlock-bootloader-on-tecno-devices-mediatek-unisoc (2026).
- For MediaTek models where fastboot refuses, community guides fall
  back to the unofficial MTK Client BROM exploit (`mtk.py da seccfg
  unlock`) to set the unlock flag before fastboot unlocking:
  https://hosbootloader.blogspot.com/2025/07/how-to-unlock-bootloader-on-infinix.html .
  This is a third-party exploit path, model/firmware-specific and not
  an official Transsion method — present it, if at all, as such, with
  per-model verification. Unisoc models are documented with an
  identifier-token fastboot flow in secondary guides:
  https://www.androidgreek.com/how-to-unlock-bootloader-on-tecno-phones (Jun 2025).
- Root on either path then follows §1.4 (stock-image patching).

---

## 4. Recovery landscape, 2026

### 4.1 TWRP (Team Win)

- TWRP's news list shows **TWRP 3.7.1 released 21 Feb 2024** as the
  latest headline release, after 3.7.0 (Oct 2022):
  https://twrp.me .
- Per-device pages on twrp.me still list maintainers and “Support
  Status: Current” for individual devices — e.g. the Galaxy S25 page
  (pa1q, maintainer listed, “Current”):
  http://twrp.me/samsung/S25_pa1q.html .
  Reading those pages in Dec 2026 searches: official *device
  listings* persist, but no post-3.7.1 headline release was found.
  **Trend claim (inference, mark as such):** new-device support in
  2024–2026 is predominantly unofficial builds / ROM-bundled
  recoveries rather than new official TWRP releases; the absence of a
  newer headline release after Feb 2024 is the evidence:
  https://twrp.me . Whether any given 2025/2026 phone's TWRP is
  “official” must be checked on its twrp.me device page — never
  assumed from the word TWRP alone.

### 4.2 OrangeFox

- OrangeFox is a TWRP-based fork/alternative distribution, not an
  unrelated recovery design, and is released per-device via
  orangefox.download:
  https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/what-is-orangefox-recovery-2026 (updated 30 Oct 2026) and
  https://orangefox.download/device/61e6c2efeff912e9c6328516 (device
  page listing R11.x → R12.0_1 “Initial R12 Stable release” for that
  device).
- 2026 XDA device threads show the current pattern — R11.3 stable /
  R12 beta per device, with maintainer-built images and built-in
  Magisk/KernelSU-family support:
  https://xdaforums.com/t/recovery-official-stable-orangefox-recovery-r11-3-stable-r12-beta.4751927 .
  **UNVERIFIED** as a single global “latest OrangeFox version” —
  OrangeFox status is per-device/per-maintainer; check the device
  page on orangefox.download.

### 4.3 PBRP (Pitch Black Recovery Project)

- PBRP is a TWRP fork (v4.0 based on TWRP 3.7.0_12 in 2024 device
  threads), maintained per-device:
  https://xdaforums.com/t/recovery-pbrp-4-0-pitchblack-recovery-project.4506341 and
  https://xdaforums.com/t/closed-unofficial-retrofit-dynamic-partition-pbrp-pitch-black-recovery-project-for-xperia-1-5.4697165 .
- No clear project-wide 2025–2026 release activity was located in
  Dec 2026 searches: **UNVERIFIED** current maintenance. Guides
  should treat most PBRP builds as unofficial device-tree builds and
  verify maintainer/date per device.

### 4.4 ROM-bundled and official recoveries (increasingly the default)

- On many modern devices the correct recovery is the ROM maker's own:
  LineageOS device pages instruct installing the linked Lineage
  Recovery (which may live in `vendor_boot`, `boot`, or a dedicated
  `recovery` partition depending on the device) and warn other
  recoveries may not work:
  https://wiki.lineageos.org/devices/tifa/install .
  General lesson for guides: partition names and the recommended
  recovery are device-specific — follow the ROM's device page, do
  not reuse commands across models.

### 4.5 Official recovery ROMs vs fastboot ROMs

Using Xiaomi as the documented example (pattern varies by OEM):

- **Recovery ROM** (`.zip`): installed via the built-in system
  updater or stock recovery; a locked bootloader is OK for
  matching-region builds in the ordinary consumer flow; used for
  updates and sideload repairs.
- **Fastboot ROM** (`.tgz`): raw partition images flashed from a PC
  (Mi Flash) in fastboot mode; requires an unlocked bootloader for
  ordinary consumer flashing; used for full reinstalls/unbricking
  soft-bricks.

Sources: https://miservicecentre.com/downloads/xiaomi/firmware and
https://blog.rottenwifi.com/how-to-download-and-install-hyperos-on-xiaomi-recovery-and-fastboot-guide .
Caveat stated by the second source: in a no-recovery/no-fastboot
state the route is authorised service, and data may be unrecoverable.

### 4.6 Bricking recovery basics — the EDL/firehose reality

- Qualcomm EDL (9008) is a low-level service mode, but entering it is
  not sufficient: the device must load a *Firehose programmer*
  (`.mbn`, signed ELF) matched to the SoC/device, and secure boot
  typically requires that programmer to be correctly signed by the
  OEM/Qualcomm; generic programmers frequently fail:
  https://devblog.lac.co.jp/entry/20221206 (2022, technical) and
  https://learn.microsoft.com/en-au/answers/questions/6072492/surface-duo-2-stuck-in-qualcomm-edl-mode-9008-requ (Nov 2026, Microsoft Q&A: a generic Snapdragon programmer “will not necessarily work”, and Microsoft does not publicly distribute its EDL programmers).
- For Xiaomi specifically, a 2026 servicing guide states modern
  Qualcomm models demand a signed firehose programmer or authorised
  server credentials before accepting partition writes, and warns
  anti-rollback (ARB) mismatches can permanently brick:
  https://xtoolunlock.com/en/news/xiaomi-mi-account-removal-and-flashing-guide .
- Practical consequence for guides: “just use EDL” is not a
  self-service unbrick guarantee in 2026. Authorised firehose/service
  access is the limiting factor on most current Qualcomm devices;
  MediaTek BROM tooling (§3.10) is a separate, unofficial ecosystem
  with its own per-model limits.

---

## 5. “Everything current situation” summary box

For newcomers, as of Dec 2026 per the sources above:

> - **Unlocking is diverging by brand, and narrowing.** Pixel,
>   Motorola, Sony, Nothing and global OnePlus still offer a standard
>   fastboot unlock; Samsung's One UI 8 removes it even on
>   international models, ASUS discontinued its tool (post-Jan-2024
>   phones get none), Xiaomi gates it behind account binding/audit,
>   and most current Oppo/Realme models have no official path.
>   Sources: §3.2–§3.7.
> - **Some consequences cannot be undone.** A Samsung Knox trip is a
>   permanent e-fuse change relocking cannot reset; Sony states DRM
>   keys cannot be restored after unlock; warranty treatment varies
>   by country/manufacturer — never promise “relock = as new”.
>   Sources: §3.2, §3.8.
> - **Expect to lose environments, not just root privacy.** Banks,
>   Google Wallet tap-to-pay, WhatsApp login checks and similar apps
>   layer their own checks on top of Play Integrity; Netflix HD
>   (Widevine L1→L3) is a separate DRM downgrade that commonly
>   follows unlocking and may be SD-only afterwards. Sources: §2.3.
> - **Play Integrity got hardware-backed in May 2025.** On Android
>   13+, DEVICE needs hardware proof of locked verified boot and
>   STRONG additionally needs a security patch within a year; BASIC
>   remains available to rooted devices with key attestation. Any
>   spoof relying on leaked keys is revocable by Google at will.
>   Sources: §2.1–§2.2.
> - **Patch the right partition.** Android 13+ GKI devices keep the
>   ramdisk in `init_boot` (or `vendor_boot`), not `boot` — patch the
>   partition that contains the ramdisk, from that model's exact
>   stock firmware. Source: §1.3.
> - **Pick the root tool by kernel, not hype.** Magisk (patched stock
>   image, universal), KernelSU LKM (official line since v3.0; GKI
>   images discontinued upstream), or APatch (stock-kernel patching +
>   KPM) — all three official projects released in 2026, but a given
>   phone may only be servable by one of them (or by a fork/custom
>   kernel). Sources: §1.1, §1.4.
> - **Rooted phones don't take normal OTAs.** Samsung explicitly
>   requires manual `AP`+`HOME_CSC` updates once rooted; elsewhere,
>   preserve-root OTA flows are device-specific. Check anti-rollback
>   before any downgrade (Pixel warnings, Xiaomi ARB). Sources:
>   §3.1, §3.2, §4.6.
> - **Recovery is now mostly per-device.** TWRP's last headline
>   release was 3.7.1 (Feb 2024); OrangeFox/PBRP/ROM-bundled
>   recoveries are maintainer- and device-specific; and EDL unbricking
>   needs a signed, model-matched firehose programmer you may not
>   legitimately have. Verify “official” per device page — never
>   trust the recovery's brand name alone. Sources: §4.1–§4.6.

---

## Appendix A — UNVERIFIED / conflicting items

Nothing below may be stated as fact on the guides site without a
stronger primary source than was found in Dec 2026 searches:

1. **Magisk Alpha current maintenance** — no primary release page
   located; secondary descriptions only (§1.2).
2. **Kitsune successor forks** — original HuskyDG Kitsune archived
   Aug 2025 per AlternativeTo; XDA-reported successor forks
   unverified for quality/status (§1.2).
3. **WildKSU 2026 maintenance** — only its self-described
   “testing mode” README warning located (§1.2).
4. **Xiaomi unlock quota/wait/window in Dec 2026** — official FAQ
   text (“up to 3 devices”, >30-day interval) conflicts with 2025
   secondary reporting (1 device/year from 1 Jan 2025, 336h window).
   Authoritative value is per-account audit result only (§3.3).
5. **China-region HyperOS unlock impossibility** — secondary only;
   Xiaomi global FAQ limits HyperOS privilege to non-Mainland-China
   accounts/devices (§3.3).
6. **Oppo DeepTest removal as official policy** — secondary matrix
   claim (ColorOS 14, early 2024); no dated Oppo announcement located
   (§3.4).
7. **Realme global DeepTest server shutdown** — social-media anecdote
   only (§3.4).
8. **OnePlus China Deep Testing slot mechanics for every
   ColorOS 16/17 model in Dec 2026** — official thread located, but
   per-model slot timing/quota application unverified beyond it;
   Aug 2025 “no quota” reporting superseded by Jul 2026 official
   update (§3.4).
9. **Nothing official unlock policy / official firmware URL** — none
   located; method evidence is guides/XDA/wiki only (§3.6).
10. **Pixel blanket warranty-void-on-unlock** — no Google warranty
    page located; country/SKU-specific (§3.1).
11. **Samsung official firmware download portal URL** — intentionally
    not guessed (§3.2).
12. **Any Play Integrity hiding module / keybox efficacy at a given
    date** — revocable by design per Google; no bypass material is
    included (§2.2).
13. **WhatsApp rooted-device blocking as a blanket 2026 rule** —
    version/app-specific reports only (§2.3).
14. **Widevine L1 loss permanence per model** — device-dependent;
    check exact model (§2.3).
15. **OrangeFox/PBRP project-wide “latest version”** — per-device
    maintainer state only; PBRP 2025–26 activity unverified (§4.2–4.3).
16. **TWRP “official” status for any specific newer phone** — verify
    on the twrp.me device page; headline releases stopped at 3.7.1
    (Feb 2024) (§4.1).
17. **Transsion (Tecno/Infinix/Itel) official unlock stance** — no
    official portal/policy located; fastboot success and MTK-Client
    path are model-specific and unofficial (§3.10).
18. **HMD/Nokia current unlock programme** — none located; historical
    Nokia 8-only programme is closed history (§3.9).

## Appendix B — Source key

- Official project docs/repos: Magisk
  (https://github.com/topjohnwu/Magisk,
  https://topjohnwu.github.io/Magisk/install.html,
  https://topjohnwu.github.io/Magisk/boot.html,
  https://topjohnwu.github.io/Magisk/changes.html); KernelSU
  (https://github.com/tiann/KernelSU,
  https://kernelsu.org/guide/installation.html); APatch
  (https://github.com/bmax121/APatch).
- Google official: Play Integrity verdicts/improvements and the
  3 Dec 2024 Android Developers Blog; Pixel factory images
  (https://developers.google.com/android/images).
- Maker official: Xiaomi FAQ
  (https://www.mi.com/global/support/faq/details/KA-07238); Motorola
  Support; Sony Open Devices; ASUS ZenTalk staff statement; OnePlus
  China community announcement; Verizon support community (Pixel
  carrier lock statement).
- Reputable tech press: Android Authority (Samsung One UI 8, Play
  Integrity hardware-backed coverage).
- Community/secondary (used only where primary sources are absent,
  and flagged as such above): XDA Forums, LineageOS Wiki, twrp.me /
  orangefox.download device pages, and the “bootloader unlock wall of
  shame” community wiki (https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame).

*End of note. Compiled Dec 2026 from the sources cited inline;
re-verify per-model/per-region before publishing any device guide.*
