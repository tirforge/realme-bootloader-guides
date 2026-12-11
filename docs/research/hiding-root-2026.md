# Hiding Root / Passing Integrity Checks in 2026 — Methods, Limits, and Risks

**As of Dec 2026, per sources searched in Dec 2026.** This note is the
methods companion to [rooting-world-2026.md](rooting-world-2026.md) §2 (Play Integrity).
[Rooting world 2026](rooting-world-2026.md) §2 defines the
BASIC / DEVICE / STRONG verdicts and the May 2025 hardware-backed
transition; this note goes deeper on *how the hiding layers work*,
what each one can and cannot do, and where the honest limits are.

**Safety and honesty rules for this document**

- Every factual claim has a source URL. Official project
  documentation/repositories are preferred; secondary summaries are
  labelled as such.
- Anything that could not be verified from an official doc/blog,
  the project's own repository, or reputable reporting is marked
  **UNVERIFIED**.
- **No download links are given for leaked/private keyboxes, paid
  keybox sellers, fingerprint/"pif" packs, or mirror-site module
  ZIPs — at all.** Repository links below point only at official
  project pages (Magisk, KernelSU, APatch, LSPosed's Shamiko
  distribution, ZygiskNext, ReZygisk, TrickyStore, and the two
  maintained Play Integrity Fix forks).
- A module that runs with root privileges is system-level code.
  Fake/spoofed re-uploads of popular modules on random sites are a
  known malware risk: one 2026 guide summarising the official
  ZygiskNext distribution warns to pull files from
  `github.com/Dr-TSNG/ZygiskNext`, avoid re-uploads on file-sharing
  sites, and compare SHA-256 hashes before flashing
  (https://www.zygisknext.com — note this is an independent guide
  site describing the official release process, not the project
  itself). A Play Integrity Fix guide makes the same point for
  that module family: "never download 'PIF' zips from mirror
  sites" (https://magiskguide.com/modules/play-integrity-fix —
  secondary).
- Setup outlines in §4 are documentation summaries of the layers,
  written so readers can recognise a correct configuration. They
  are not a promise that any app will work, and they deliberately
  contain no step that obtains a keybox or a spoofed fingerprint.

## Table of contents

1. [Official hiding mechanisms](#1-official-hiding-mechanisms)
   - 1.1 Magisk DenyList — what it actually does
   - 1.2 Magisk app hiding (removed in v31.1 — confirmed)
   - 1.3 KernelSU "Umount modules" (App Profile)
   - 1.4 APatch "Exclude Modifications"
   - 1.5 Mechanism comparison
2. [The Zygisk spoofing layer](#2-the-zygisk-spoofing-layer)
   - 2.1 Shamiko (LSPosed)
   - 2.2 ZygiskNext (Dr-TSNG / 5ec1cff)
   - 2.3 ReZygisk (PerformanC) — and a note on NeoZygisk
   - 2.4 Conflict matrix: the settings that must not be combined
3. [Play Integrity verdict passing in 2026](#3-play-integrity-verdict-passing-in-2026)
   - 3.1 Play Integrity Fix history (chiteroman — verified status)
   - 3.2 TrickyStore: the keybox/attestation concept, honestly
   - 3.3 Realistic expectations: BASIC usually, DEVICE sometimes, STRONG not honestly
4. [Step-by-step setup outlines](#4-step-by-step-setup-outlines)
   - 4.1 Magisk + DenyList (enforced) alone
   - 4.2 Magisk + DenyList (not enforced) + Shamiko
   - 4.3 ZygiskNext replacing built-in Zygisk (Magisk / KernelSU / APatch)
   - 4.4 KernelSU Umount modules / APatch Exclude Modifications
   - 4.5 TrickyStore — concept steps only
   - 4.6 Source discipline: official repos only
5. [Per-app reality check, 2026](#5-per-app-reality-check-2026)
6. [Risks](#6-risks)
   - 6.1 Bootloops, bricking, and recovery
   - 6.2 Permanent detection and warranty consequences
   - 6.3 Terms-of-service and account risk
   - 6.4 Why this is an arms race with no permanent guarantee
7. [Appendix A — UNVERIFIED items](#appendix-a--unverified-items)
8. [Appendix B — Official repository index](#appendix-b--official-repository-index)

---

## 1. Official hiding mechanisms

The first thing to unlearn: **the root managers themselves no
longer claim to hide root.** Magisk's official FAQ states plainly,
"Magisk no longer handles root hiding. There are plenty of
Magisk/Zygisk modules available that specifically provide these
functionalities":
https://topjohnwu.github.io/Magisk/faq.html .
A maintainer comment in Magisk's own issue tracker makes the same
distinction the guides below rely on — the DenyList "isn't meant
to hide root traces from apps, merely to revert Magisk
modifications for these", and proper root hiding is left to
third-party modules (https://github.com/topjohnwu/Magisk/issues/8786
— official repo thread). Each manager therefore ships a *baseline
isolation mechanism*, and hiding proper is layered on top (§2).

### 1.1 Magisk DenyList — how it works, Zygisk requirement, which apps

**What it is.** The DenyList is a per-app, per-process list
managed in the Magisk app (Settings → Configure DenyList) or from
a root shell. The official CLI is documented at
https://topjohnwu.github.io/Magisk/tools.html :

```
magisk --denylist [action [arguments...]]
  status   Return the enforcement status
  enable   Enable denylist enforcement
  disable  Disable denylist enforcement
  add PKG [PROC]   Add a new target to the denylist
  rm  PKG [PROC]   Remove target(s) from the denylist
  ls      Print the current denylist
  exec CMDs...     Execute commands in isolated mount namespace
                   and do all unmounts
```

**What enforcement does.** When "Enforce DenyList" is **on**,
Magisk undoes its own changes inside the listed processes:
module mounts are unmounted and Zygisk modules are not loaded
into them. When enforcement is **off**, nothing is reverted by
Magisk itself; Zygisk modules still load into the process and
can observe that it is on the list (the `PROCESS_ON_DENYLIST`
flag). That two-mode behaviour is summarised in Dec-2026
secondary documentation:
https://magiskguide.com/zygisk and
https://www.droidrooter.com/blog/magisk-hide-alternatives
(4 Dec 2026, secondary). The practical consequence — stated in
both — is that the DenyList has two legitimate roles:

1. **A simple baseline on its own** (enforcement on): Magisk's
   traces are kept out of the listed apps. Suits apps with light
   checks.
2. **A target list read by a hiding module** (enforcement off):
   the list stays populated, but a module such as Shamiko (§2.1)
   does the actual hiding. Leaving enforcement on in this mode
   is the classic misconfiguration, because Magisk unmounts
   Zygisk before the module can run
   (https://www.droidrooter.com/blog/magisk-hide-alternatives —
   secondary; consistent with the LSPosed discussion at
   https://github.com/LSPosed/LSPosed/discussions/2731).

**The Zygisk requirement — and its recent softening.** Historically
the DenyList required Zygisk to be enabled, because enforcement
worked through the Zygisk injection point. Secondary Dec-2026
documentation reports that since v28.0 the DenyList can be
enforced even with Zygisk off, and that v31.0 added
`webview_zygote` as an unmount target
(https://magiskguide.com/zygisk — secondary). The `webview_zygote`
change is corroborated by Magisk's official changelog
("`webview_zygote` as an unmount target"):
https://topjohnwu.github.io/Magisk/changes.html .
The v28.0 "enforce without Zygisk" detail could not be confirmed
on an official Magisk page in these searches: **UNVERIFIED**
(primary-source level) — see Appendix A.

**What it does not do.** The DenyList alone does not hide Zygisk
itself, does not hide other modules' traces, and does not pass
Play Integrity. Play Integrity Fix forks spell out the GMS
interaction explicitly: for best results enable Enforce DenyList
*if NOT also using Shamiko or Zygisk Assistant or NoHello or
Treat Wheel*, and keep Google Play Services itself off the
enforced list because that interferes with the module
(https://github.com/osm0sis/PlayIntegrityFork — official fork
README). In other words, "tick every app including GMS" is wrong
for integrity modules even though some banking guides recommend
it for pure root-hiding; the two goals want opposite GMS
treatment. Per-app outcomes are covered in §5.

**Which apps belong on it.** The mechanism is app-agnostic: any
installed app (and each of its processes — tick *all* processes,
not just the main one) can be listed. Which apps *need* it is
app-specific and changes with app updates; there is no official
Magisk list to copy. Secondary guidance converges on: the bank/
finance app itself, plus any other app that has shown a
root/integrity refusal — and, for the Shamiko/ZygiskNext stacks,
keeping Magisk Manager-era system apps (Play Store, Play
Services) in the list *only* where the chosen module's README
says so. Treat any fixed "copy this exact list" instruction on
random sites as outdated the moment an app adds a process.

### 1.2 Magisk app hiding — removed in v31.1 (confirmed in the primary release notes)

The companion note [rooting-world-2026.md](rooting-world-2026.md) §1.1 reported,
from secondary release summaries, that Magisk v31.1 removes the
app-hiding (repackaging) feature and the stub app. That is now
confirmed against the primary source. The official v31.1 release
notes at https://github.com/topjohnwu/Magisk/releases/tag/v31.1
state:

> "[General] Remove the app hiding (repackaging) feature and the
> stub app; Magisk no longer reinstalls the app automatically if
> it is missing" … "Finally, the app hiding (package
> repackaging) feature has also been removed. Like interactive
> `su` prompts, the repackaging and stub management mechanisms
> are fundamentally incompatible with HSUM. More importantly,
> truly hiding an installed package from detection is nearly
> technically impossible on Android. Since interactive root
> prompts no longer require the Magisk app to remain installed
> at runtime and Magisk no longer automatically reinstalls the
> app if it is missing, the most effective way to hide the
> Magisk app is to simply uninstall it after configuring your
> superuser policies and modules."

So on v31.x there is **no "Hide the Magisk app" button to find**
— guides that instruct readers to use it are describing ≤v30.x.
The official replacement is: pre-grant superuser policies in the
Superuser tab (v31.0 also removed reactive `su` request prompts),
configure modules, then uninstall the Magisk app itself
(https://github.com/topjohnwu/Magisk/releases/tag/v31.1 —
official). Note that the companion note's secondary-source
framing is thereby upgraded to a primary source for this specific point.

KernelSU and APatch never offered manager repackaging as their
hiding story; their equivalents are per-app mount exclusion
(§1.3–§1.4), and APatch likewise removed its manager-hiding
feature (§1.4).

### 1.3 KernelSU "Umount modules" (App Profile)

KernelSU's official documentation
(https://kernelsu.org/guide/app-profile.html) describes the
mechanism under **Non-root profile → Umount modules**:

- KernelSU modifies system partitions systemlessly via OverlayFS
  mounts; some apps are sensitive to seeing those mounts.
- Setting "Umount modules" for an app unloads the
  module-provided mounts **for that app's view**, so it sees the
  stock files.
- The manager also has a global **"Umount modules by default"**
  setting (enabled by default). Two documented strategies:
  1. Keep the global default **on**, and individually turn
     "Umount modules" **off** in the App Profile of apps that
     need modules loaded (acts as a whitelist);
  2. Turn the global default **off**, and individually turn
     "Umount modules" **on** only for apps to hide from (acts
     as a blacklist).
- **Kernel-version condition:** on kernel 5.10+ the kernel
  performs the unloading natively. Below 5.10 the option is, in
  the docs' words, merely a configuration setting unless the
  `path_umount` function from `fs/namespace.c` is backported
  into the kernel. Some modules (the docs name ZygiskSU, i.e.
  the ZygiskNext lineage) also read this setting to decide
  whether unloading is necessary.

Community shorthand calls this "Hide Unmount"; that is not the
UI wording — a Nov-2026 secondary guide stresses the actual
labels are "Umount modules" / "Umount modules by default"
(https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/native-root-detector-still-finds-modifications-check-hide-unmount-and
— secondary). Crucially, unmounting modules for an app does not
erase every trace: it cannot lock an unlocked bootloader, undo a
changed kernel, or produce a hardware-backed attestation result
(same secondary guide, consistent with the official docs' scope).

Official project: https://github.com/tiann/KernelSU ;
install/LKM context: https://kernelsu.org/guide/installation.html .

### 1.4 APatch "Exclude Modifications"

APatch's per-app equivalent is labelled **Exclude
Modifications** in the SuperUser tab (tap an app → toggle).
APatch's UI derives from KernelSU's, and the concept is the
same: excluded apps do not see module modifications. The
mechanism's documented history matters:

- APatch release 10763 (official changelog) "**Remove buggy and
  redundant hide manager feature**" and "**Re-design exclude
  modifications feature**", with notes that apps already granted
  root no longer support exclusion, and that by default modules
  are *no longer excluded* — users must manually configure the
  apps to exclude (https://github.com/bmax121/APatch/releases/tag/10763
  — official release page).
- An earlier APatch release note explains the button was added
  for compatibility with ZygiskNext's whitelist function, and
  that without ZygiskNext it had no practical effect because
  the feature was not yet implemented in APatch itself
  (https://github.com/bmax121/APatch/releases — official
  releases page). In other words: on APatch, "Exclude
  Modifications" largely means *telling ZygiskNext (or a similar
  handler) which apps to umount for*, rather than APatch
  performing the unmount alone.

Current third-party hiding documentation (the `bindhosts`
project's hiding guide, not an APatch official doc) summarises
the expected 2026 APatch configuration as: latest APatch +
"Exclude Modifications" on the target apps + either NeoZygisk
or ReZygisk as the denylist handler, **or** ZygiskNext with its
"umount only" mode enabled
(https://raw.githubusercontent.com/bindhosts/bindhosts/master/Documentation/hiding.md
— third-party module documentation). It also discourages
"legacy APatch" builds. Because APatch's own README warns its
documentation "is currently not quite complete"
(https://github.com/bmax121/APatch), the exact current-manager
wording for every 1128x/11289 build is **UNVERIFIED** beyond the
release notes above — guides must tell readers to read the
labels in *their* installed manager rather than promising exact
menu paths.

Official project: https://github.com/bmax121/APatch ;
releases: https://github.com/bmax121/APatch/releases/latest .

### 1.5 Mechanism comparison

| Layer | Where it lives | What it reverts for listed apps | Zygisk needed? | Official source |
|---|---|---|---|---|
| Magisk DenyList (enforced) | Magisk itself | Magisk/module mounts; blocks Zygisk loading | Historically yes; v28+ claim **UNVERIFIED** primary | https://topjohnwu.github.io/Magisk/tools.html |
| Magisk DenyList (unenforced) | List only | Nothing (target list for §2 modules) | N/A — list is read by others | https://github.com/topjohnwu/Magisk/issues/8786 |
| KernelSU Umount modules | KernelSU App Profile | OverlayFS module mounts in that app's view | No (kernel 5.10+ / `path_umount` backport) | https://kernelsu.org/guide/app-profile.html |
| APatch Exclude Modifications | APatch App Profile + handler module | Module modifications, via ZygiskNext-family handler | Via handler (§2) | https://github.com/bmax121/APatch/releases/tag/10763 |
| Manager-app hiding | Magisk ≤v30 / old APatch | Package renamed/repackaged | — | **Removed**: Magisk v31.1 https://github.com/topjohnwu/Magisk/releases/tag/v31.1 ; APatch 10763 (above) |

None of these rows, alone, is "root hiding" in the old
MagiskHide sense — Magisk's FAQ is explicit that hiding is now
third-party module territory
(https://topjohnwu.github.io/Magisk/faq.html). That is §2.

---

## 2. The Zygisk spoofing layer

Zygisk is Magisk's framework for loading modules into app
processes as they start (via the zygote). Hiding modules,
Play Integrity modules and LSPosed all depend on it — and it is
also a trace in itself, since something extra is running inside
every app
(https://www.droidrooter.com/blog/magisk-hide-alternatives —
secondary, Dec 2026). KernelSU and APatch ship no Zygisk of
their own, which is why standalone Zygisk implementations exist.

### 2.1 Shamiko (LSPosed) — official distribution and 2026 maintenance status

**What it does.** Shamiko is a Zygisk module from the LSPosed
team that hides Magisk root, Zygisk itself, and other Zygisk
modules from apps on the DenyList. It reads Magisk's DenyList
as its target list but **requires DenyList enforcement to be
disabled**, so that Zygisk loads Shamiko into the process and
Shamiko — not Magisk — performs the hiding (unmounting plus
trace removal) before unhooking itself. Sources:
https://github.com/LSPosed/LSPosed/discussions/2731 (official
LSPosed repo discussion: "With Shamiko … denylist must be
configured but not enabled") and the module README as mirrored
in secondary summaries
(https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/what-is-shamiko-2026
— secondary, Jul 2026: closed-source, prebuilt ZIPs only).

**Official link.** Shamiko is distributed through the LSPosed
organisation's GitHub releases:
https://github.com/LSPosed/LSPosed.github.io/releases .
That releases page lists **Shamiko 1.2.5** at the top as of
Dec-2026 checks (official page). Secondary catalogues
date 1.2.5 to 18 Jun 2025 and describe it as proprietary /
no public source
(https://magisk.yssn.tech/modules/shamiko — secondary
catalogue), and a Dec-2026 status table likewise lists
"Shamiko 1.2.5, Jun 18, 2025 … No release in about 17 months"
(https://www.droidrooter.com/blog/magisk-hide-alternatives —
secondary).

**Maintenance status in 2026 — the honest version.** There has
been no new Shamiko release found in Dec-2026 searches after
1.2.5 (Jun 2025). The ZygiskNext 1.3.0 release notes (official,
§2.2) state that ZygiskNext now integrates most of Shamiko's
functionality and that Shamiko, even if installed, "will not be
loaded" alongside it. A secondary site summarising ZygiskNext's
release notes adds that "the developers announced that Shamiko
would no longer be maintained"
(https://www.zygisknext.com — secondary summary). The primary
announcement text itself was not located in these searches:
**UNVERIFIED** as a formal discontinuation notice, but the
operational facts — last release Jun 2025, absorbed into
ZygiskNext 1.3.0 (Nov 2025 per secondary dating) — are
supported by the official releases page and the official
ZygiskNext 1.3.0 notes. Guides should present Shamiko as
*legacy/unmaintained-by-2026*, still installable from the
official LSPosed releases for older stacks, not as the current
recommended path.

**Modes and requirements (per module README via secondary
summaries).** Default is blacklist mode (hide only from listed
apps). Whitelist mode — hide from *everything except* the list —
is enabled by creating an empty file `/data/adb/shamiko/whitelist`;
secondary documentation warns it has significant performance/
memory cost and is for testing, and that only previously
root-granted apps can access root in that mode
(https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/what-is-shamiko-2026
— secondary). Requirements in practice: Magisk 26+ with Zygisk
on, **Enforce DenyList off**, DenyList populated; or
KernelSU/APatch with a Zygisk implementation (§2.2) providing
the API (https://magisk.yssn.tech/modules/shamiko — secondary).

**Limits.** Shamiko hides local traces. It does not by itself
pass Play Integrity — "On its own it hides root artifacts — it
does not, by itself, pass Play Integrity"
(https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/what-is-shamiko-2026
— secondary). Integrity verdicts are a separate layer (§3).

### 2.2 ZygiskNext (Dr-TSNG / 5ec1cff) — status and official repo

**What it is.** "Standalone implementation of Zygisk, providing
Zygisk API support for KernelSU and a replacement of Magisk's
built-in Zygisk" (official README,
https://github.com/Dr-TSNG/ZygiskNext). It supplies the Zygisk
API that LSPosed-style frameworks, hiding modules and Play
Integrity modules depend on, to managers that ship none
(KernelSU, APatch), and can replace Magisk's built-in Zygisk
with extra controls (dedicated module linker, DenyList modes,
WebUI, `znctl` CLI — feature list via secondary summary of
official release notes, https://www.zygisknext.com).

**Official requirements** (official README,
https://github.com/Dr-TSNG/ZygiskNext):

- No multiple root implementations installed simultaneously;
- KernelSU: minimal KernelSU version 10940, manager (`ksud`)
  11575;
- Magisk: minimal version 26402, **built-in Zygisk turned off**
  (the two Zygisks conflict).

**Licence/closure — material for a guides site.** The official
README states that from v4-0.9.2 ZygiskNext is *no longer under
GPL-3.0*; all rights are reserved, with no modification, no
redistribution, and no "picking" (extracting parts/binaries into
other projects)
(https://github.com/Dr-TSNG/ZygiskNext). Guides must therefore
link the official releases page and must never mirror the ZIP.

**The 1.3.0 change (official release notes).**
https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0
states (English notes):

- "Integrate most of Shamiko's functionality. Add a new
  'Unmount only' mode to the denylist, allowing module
  injection while restoring mount changes."
- Built-in Zygisk module loader ("Zygisk Next Linker"),
  recommended for minimising detectable traces; support for
  loading modules to anonymous memory; multi-zygote support.
- Footnote ^1: ZygiskNext does **not** include Shamiko's prop
  hiding or font-module handling (prop hiding would need
  Shamiko's `service.sh` run via `service.d`; Android 12+
  font modules need a separate FontLoader). "**You do not need
  to uninstall Shamiko before installing ZN — even if Shamiko
  is installed, it will not be loaded.**" For Magisk users,
  Shamiko whitelist mode corresponds to ZygiskNext's "Treat
  non-root apps as denylist" option. Configuration is via
  WebUI or CLI (`zygiskd enforce-denylist …`), effective
  immediately.

**2026 status.** The official releases page lists 1.5.3 at the
top (Android 17 QPR3 adaptation, deadlock and 16 KB page-size
fixes) followed by 1.5.2 / 1.5.0 / 1.4.5
(https://github.com/Dr-TSNG/ZygiskNext/releases — official).
A Dec-2026 secondary table dates 1.5.3 to 7 Nov 2026 and marks
the project "Maintained"
(https://www.droidrooter.com/blog/magisk-hide-alternatives —
secondary; the exact date was not in the official page,
so treat the date as secondary-sourced). Either way: actively
released through late 2026, unlike Shamiko.

**Risks specific to this layer.** ZygiskNext is closed-source
(root-privileged code you cannot audit — see ReZygisk's stated
rationale in §2.3), and Zygisk modules generally are a crash/
bootloop risk if mismatched to the Android build/kernel
(§6.1). "Unmount only" is the mode that matters for hiding:
modules still inject (so integrity/LSPosed-in-app behaviour
survives) while mount changes are reverted for listed apps.
"Enforce" (full Shamiko-style exclusion per the WebUI setting)
is the stricter mode. Mixing modes across modules is the most
common failure — see §2.4.

### 2.3 ReZygisk (PerformanC) — notable open-source alternative

**What it is.** ReZygisk describes itself as "a fork of
Zygisk Next … providing Zygisk API support for KernelSU, APatch
and Magisk", with the codebase "rewritten to C entirely", plus
custom linkers intended to avoid system-linker-based detection
(official README, https://github.com/PerformanC/ReZygisk).

**Why it exists (stated rationale).** The README argues that
recent ZygiskNext releases are not open-source, which "limits
our ability to contribute … but also impossibilities the audit
of the code, which is a major security concern, as Zygisk Next
is a module that runs with superuser (root) privileges"
(https://github.com/PerformanC/ReZygisk — official README). That is the honest security trade-off to put
on the guides site: ZygiskNext is feature-rich and actively
maintained but closed; ReZygisk is auditable but younger.

**Requirements/installation essentials** (official README):
choose the `release` build for normal use (`debug` is
heavy-logging, for bug reports only); flash via the root
manager's Modules section; **Magisk users must disable built-in
Zygisk** or it conflicts; verify via the module description
after reboot (https://github.com/PerformanC/ReZygisk).
A Dec-2026 secondary table lists ReZygisk v1.0.0 (10 May 2026),
AGPL-3.0, "Maintained (commits Dec 2026)"
(https://www.droidrooter.com/blog/magisk-hide-alternatives —
secondary for version/date/licence details).

**Also in this family (short note).** The same Dec-2026
secondary comparison lists **NeoZygisk** (ptrace-based, open
source, own DenyList handling via "Umount modules" or Magisk's
list, v2.4 Aug 2026) alongside ZygiskNext and ReZygisk as the
three standalone-Zygisk options
(https://www.droidrooter.com/blog/magisk-hide-alternatives and
https://magiskguide.com/zygisk — secondary). Play Integrity
Fork's README lists "Zygisk Next or ReZygisk or NeoZygisk" as
the acceptable Zygisk providers on KernelSU/APatch
(https://github.com/osm0sis/PlayIntegrityFork — official fork
README), which is the primary-source anchor for treating all
three as legitimate providers. This note does not evaluate
NeoZygisk's hiding efficacy: **UNVERIFIED** beyond that listing.

### 2.4 Conflict matrix — settings that must not be combined

The single most reported failure mode in Dec-2026 documentation
is stacking the layers with contradictory enforcement settings.
Consolidating the official READMEs/release notes above with the
Dec-2026 secondary checklist
(https://www.droidrooter.com/blog/magisk-hide-alternatives):

| Your stack | Magisk "Enforce DenyList" | Who does the hiding | Source |
|---|---|---|---|
| Magisk built-in Zygisk **only** | **ON** | Magisk (mount revert; no Zygisk in listed apps) | §1.1 |
| Magisk built-in Zygisk + **Shamiko** | **OFF** (list stays populated) | Shamiko reads the list; enforcement on would unmount Zygisk before Shamiko loads | https://github.com/LSPosed/LSPosed/discussions/2731 |
| Magisk + **ZygiskNext** (built-in Zygisk OFF) | Use **ZygiskNext's own** DenyList mode in its WebUI ("Unmount only" or enforce) | ZygiskNext (most Shamiko functions since 1.3.0) | https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0 |
| KernelSU / APatch + ZygiskNext/ReZygisk | N/A (no Magisk toggle) | Umount modules / Exclude Modifications + handler's denylist mode | https://kernelsu.org/guide/app-profile.html ; https://raw.githubusercontent.com/bindhosts/bindhosts/master/Documentation/hiding.md |
| Any stack + **Play Integrity module** | GMS (`com.google.android.gms`) must **not** be on an *enforced* list | Integrity module hooks only GMS DroidGuard | https://github.com/osm0sis/PlayIntegrityFork |

Hard conflicts to warn readers about, each sourced above:

1. **Enforce DenyList ON + Shamiko** — Shamiko never loads;
   hiding silently does nothing
   (https://github.com/LSPosed/LSPosed/discussions/2731).
2. **Magisk built-in Zygisk ON + ZygiskNext/ReZygisk** — the two
   Zygisks conflict; official requirements say built-in Zygisk
   must be off (https://github.com/Dr-TSNG/ZygiskNext ;
   https://github.com/PerformanC/ReZygisk).
3. **Shamiko + ZygiskNext together** — pointless rather than
   harmful: Shamiko "will not be loaded" when ZygiskNext is
   installed (https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0).
4. **Two Play Integrity modules at once** — the maintained
   forks share the same module folder
   (`/data/adb/modules/playintegrityfix`, so install only one)
   (https://magiskguide.com/modules/play-integrity-fix —
   secondary; module-folder fact also implied by both forks'
   READMEs in §3.1).
5. **GMS on an enforced DenyList + integrity module** — breaks
   the very attestation the module is trying to fix
   (https://github.com/osm0sis/PlayIntegrityFork).

---

## 3. Play Integrity verdict passing in 2026

*Recap ([rooting-world-2026.md](rooting-world-2026.md) §2, not repeated in full):* since the May 2025
transition, on Android 13+ **DEVICE** requires hardware-backed
proof of locked verified boot and **STRONG** additionally
requires a security update within the last year, while **BASIC**
remains available to rooted devices with key attestation present
(https://developer.android.com/google/play/integrity/improvements
and https://developer.android.com/google/play/integrity/improvements#faq
— Google official, via [rooting-world-2026.md](rooting-world-2026.md) §2). Everything below is about
what third-party modules do *on top of* that reality.

### 3.1 Play Integrity Fix history — chiteroman's status, verified

**The original project is gone.** Three independent primary/
near-primary signals agree:

- osm0sis's maintained fork states it is "Forked from
  chiteroman's Play Integrity Fix (PIF) (**no longer online**)"
  (https://github.com/osm0sis/PlayIntegrityFork — official
  fork README).
- KOWX712's maintained fork states "The official PIF by
  chiteroman has been removed from GitHub", and preserves the
  untouched `main` and `inject` branches and all original tags
  in its own repo for reference
  (https://github.com/KOWX712/PlayIntegrityFix — official fork
  README).
- A Dec-2026 secondary check reports the original repository
  returning HTTP 404 on 5 Nov 2026 and explicitly declines to
  guess why: "Neither page says why, and we are not going to
  guess" (https://www.droidrooter.com/blog/play-integrity-fix-rooted-android
  — secondary, checked 2026-12-03).

**On the "archived" claim specifically:** mid-2025 secondary
reporting is slightly inconsistent — one report (17 Jun 2025)
says the repository was *deleted* on 14 Jun 2025 with chiteroman
citing Google's increasing restrictions and scarce time
(https://androidgreek.com/play-integrity-fix-module-discontinued
— secondary quoting the developer), while a same-week report
describes it as *archived*
(https://note.com/reindex/n/n14febe79b88f — secondary). The
convergent, defensible statement for the guides site is:
**the original repository was taken offline in mid-2025
(reported deleted 14 Jun 2025) and is not online in Dec 2026;
any site still linking "the official PIF ZIP" is out of date.**
The exact delete-vs-archive mechanics and date are
**UNVERIFIED** beyond those secondary reports — see Appendix A.
Do not present the project as "archived by GitHub" as fact.

**What the original did (for historical accuracy).** PIF was a
Zygisk module that spoofed device properties/fingerprint to
Google Play Services' integrity check; its final notice
(preserved in forks) said Google had removed the legacy checks
on Android 13+ and that a valid keybox + TrickyStore (§3.2) were
then needed for the device verdict
(https://magiskguide.com/modules/play-integrity-fix — secondary
summarising the preserved notice). The concept descends from
kdrag0n's Universal SafetyNet Fix lineage, credited in both
maintained forks' READMEs
(https://github.com/osm0sis/PlayIntegrityFork ;
https://github.com/KOWX712/PlayIntegrityFix).

**The two maintained lineages in Dec 2026:**

| Fork | Official repo | What it does (per its README) | Latest found |
|---|---|---|---|
| PlayIntegrityFork (osm0sis) | https://github.com/osm0sis/PlayIntegrityFork | "Fixes MEETS_DEVICE_INTEGRITY for the Android <13 deviceRecognitionVerdict … On Android 13+ ROMs it still helps to pass checks in Google Wallet and Google Messages RCS support." Injects a `classes.dex` to modify `android.os.Build` fields + native prop hook, spoofed only to GMS DroidGuard. Requires Magisk Zygisk (Enforce DenyList **on** unless Shamiko/Zygisk Assistant/NoHello/Treat Wheel also used), or KernelSU/APatch + ZygiskNext/ReZygisk/NeoZygisk. | v19 (official releases page, 3 Nov 2026 per secondary dating) — https://github.com/osm0sis/PlayIntegrityFork/releases |
| PlayIntegrityFix inject-s (KOWX712) | https://github.com/KOWX712/PlayIntegrityFix | "**Not made to hide root**, nor to avoid detections in other apps. It only serves to pass Device verdict … and certify your device." Needs root + Zygisk (Magisk built-in or ZygiskNext/NeoZygisk/ReZygisk). Options include `spoofBuild` (default on), `spoofProvider`/`spoofProps` (enable when *not* using TrickyStore), `spoofSignature`, `spoofVendingSdk`. The `inject-vending`/`inject-manual` branches are discontinued; `inject-s` is the lightweight current line. | v4.9 line dated 15 Oct 2026 per secondary (https://www.droidrooter.com/blog/play-integrity-fix-rooted-android); repo active Sep 2026 per its page metadata |

Two README admissions worth quoting on the guides site because
they kill common myths (both from KOWX712's official README,
branch-dependent wording): "`spoofVendingSdk` option has been
patched by Google; device verdict on A12+ with spoofVendingSdk
is no longer possible", and a Pixel Beta fingerprint "can no
longer get device verdict even on legacy check"
(https://github.com/KOWX712/PlayIntegrityFix/tree/v4.5-inject-s
— official repo). In plain terms: the Android 12-and-below
legacy fingerprint-spoofing trick that used to yield DEVICE is
progressively dead even where the old check still runs.

A third fork sometimes linked in old guides,
**PlayIntegrityFix-NEXT**, is reported archived 28 Dec 2025 and
not recommended for new setups
(https://magiskguide.com/modules/play-integrity-fix —
secondary only; no primary NEXT release page was verified
here: **UNVERIFIED**, see Appendix A). Guides should not link
it as a current option.

### 3.2 TrickyStore — the keybox/attestation concept, honestly

**What it is** (official README/docs,
https://github.com/5ec1cff/TrickyStore and
https://5ec1cff.github.io/TrickyStore): "A trick of keystore.
Android 10 or above is required. This module is used for
modifying the certificate chain generated for android key
attestation." Its documented usage is three lines:

1. Flash the module and reboot.
2. "**For more than DEVICE integrity, put an unrevoked hardware
   keybox.xml at `/data/adb/tricky_store/keybox.xml`
   (Optional)**."
3. Customise target packages in
   `/data/adb/tricky_store/target.txt` (Optional).

It is closed-source from v1.1.0 ("Due to the rampant misuse
and the contributions received after open-sourcing being less
than expected, this module will be closed-source starting from
version 1.1.0" — official README). Releases continue through
1.4.x with Android 16 / KeyMint 4.0 `moduleHash` support
(https://github.com/5ec1cff/TrickyStore/releases — official;
1.4.1 dated 2 Nov 2025 per secondary catalogue
https://magisk.yssn.tech/modules/trickystore).

**The concept, explained without euphemism.** On Android 13+
Google requires the *hardware* (TEE/StrongBox) to sign a
statement of the device's boot state and OS keys (Platform Key
Attestation — [rooting-world-2026.md](rooting-world-2026.md) §2.2). An unlocked/rooted phone's real
hardware therefore truthfully reports "unlocked/custom", and
DEVICE fails honestly. TrickyStore intercepts the keystore
attestation response in userspace and **replaces/re-signs the
certificate chain** — either by "hacking" the leaf certificate
the TEE produced (default mode; also rewriting security level
and root of trust to non-software in 1.2.0 per release notes),
or by generating keys/certs itself — optionally backed by a
**keybox**: an XML bundling a private key plus an OEM
certificate chain rooted in a CA Google trusts
(https://github.com/5ec1cff/TrickyStore — official README
format section; mechanism summary in secondary analysis
https://magisk.yssn.tech/modules/trickystore). The README is
candid about limits: on "TEE broken" devices the leaf cannot
be retrieved, so it falls back to generated-key mode; and
`security_patch.txt` hacking "will only hack the result of
KeyAttestation, it will not do resetprop, you need do it
yourself" (https://github.com/5ec1cff/TrickyStore).

**Why this is not "passing" in any durable sense.** A keybox is
someone else's factory-provisioned attestation key material
that leaked. Google stated in its 3 Dec 2024 developer blog
that it would "adjust verdicts when it detects key compromise
without requiring developer work"
(https://android-developers.googleblog.com/2024/12/making-play-integrity-api-faster-resilient-private.html
— Google official, via [rooting-world-2026.md](rooting-world-2026.md) §2). Operationally, secondary
tooling documentation describes the two revocation layers
readers will hit (https://github.com/R05P0/TrickyStore-autofetch
— third-party module, cited for mechanism only, **not** as a
recommendation to use):

- Google publishes a certificate revocation list
  (`https://android.googleapis.com/attestation/status`); a
  revoked leaf serial fails attestation immediately.
- "**The CRL is not the whole story.** Google's server-side
  integrity backend can also reject a key that is not in the
  public CRL. So 'not revoked per the CRL' is a good signal,
  not a guarantee your keybox passes integrity. The only 100%
  reliable 'is it dead' test is an actual Play Integrity
  request."

**This note therefore gives no keybox source, no autofetch
tool, and no seller link.** That is deliberate and matches the
companion note's position ([rooting-world-2026.md](rooting-world-2026.md)). A guides site that links "working
keyboxes" is distributing leaked OEM private keys, guaranteeing
the reader a setup that expires without warning, and exposing
readers to malware-laced "keybox" bundles (§4.6).

### 3.3 Realistic expectations in Dec 2026

| Verdict (Android 13+) | Honest position on unlocked/rooted | What modules can do | Sources |
|---|---|---|---|
| **BASIC** | **Usually achievable.** Google's FAQ: rooted devices are eligible "so long as key attestation is present" | PIF forks restore BASIC/legacy verdicts; Shamiko/ZygiskNext stacks keep local checks quiet so BASIC-focused apps don't self-refuse | https://developer.android.com/google/play/integrity/improvements#faq ; https://magiskguide.com/modules/play-integrity-fix (secondary) |
| **DEVICE** | **Not honestly achievable** unlocked on Android 13+ (hardware proof of locked verified boot required). *Temporarily presentable* only via TrickyStore + an unrevoked leaked hardware keybox — revocable at Google's discretion, no warning, no ETA | On Android <13, PIFork still targets DEVICE (legacy check). On 13+, PIF alone "cannot give an unlocked phone the device verdict" | https://developer.android.com/google/play/integrity/improvements ; https://github.com/osm0sis/PlayIntegrityFork ; https://www.droidrooter.com/blog/play-integrity-fix-rooted-android (secondary) |
| **STRONG** | **Generally not honestly achievable** unlocked/rooted. Requires DEVICE **plus** a security update within the last year — both hardware-attested facts an unlocked custom-rooted phone does not have | Some secondary guides claim STRONG "passes" with a fresh keybox stack. Those claims conflict with Google's stated hardware-backed design and key-compromise adjustment power, are inherently transient (keybox revocation), and could not be verified against any primary source. Treat every "STRONG ✓ in 2026" screenshot as **UNVERIFIED/transient**, not a capability | https://developer.android.com/google/play/integrity/improvements ; https://android-developers.googleblog.com/2024/12/making-play-integrity-api-faster-resilient-private.html |

Plain-language bottom line for readers: **BASIC usually,
DEVICE sometimes-and-temporarily (keybox-dependent), STRONG
generally not honestly — and anyone selling you permanence is
selling you a countdown.** This is consistent with [rooting-world-2026.md](rooting-world-2026.md) §2.4
and is the statement the guides site should print
instead of a green-checkbox screenshot.

---

## 4. Step-by-step setup outlines

General outlines per method family, referencing official repos.
**Before any of these:** back up data; keep a copy of the exact
stock/patched `boot`/`init_boot` image for your model (a
secondary guide's advice, and the only way back from §6.1 once
Safe Mode fails — https://www.zygisknext.com); install **one**
layer at a time and reboot/test after each, because stacking
changes is how readers lose track of which module bootlooped
the phone. Download *only* from the official repositories in
Appendix B.

### 4.1 Magisk + DenyList (enforced) alone — the baseline

1. Root with current Magisk from the official repo
   (https://github.com/topjohnwu/Magisk/releases); per [rooting-world-2026.md](rooting-world-2026.md) §1.4, patch the partition that actually holds the ramdisk
   (`init_boot` on most Android 13+ GKI devices) from that
   model's exact stock firmware.
2. Magisk app → Settings → enable **Zygisk** → reboot
   (https://www.droidrooter.com/blog/magisk-hide-alternatives —
   secondary; Magisk's own docs at
   https://topjohnwu.github.io/Magisk/install.html).
3. Settings → **Configure DenyList** → tick the target app
   **and every one of its processes** (expand the entry; a
   missed sub-process is the most common reason a bank app
   still detects root — secondary guidance,
   https://shcho-i-yak.pp.ua/en/posts/play-integrity-fix-root-hide-banking-apps).
4. Settings → **Enforce DenyList ON** → reboot
   (https://www.droidrooter.com/blog/magisk-hide-alternatives).
5. On v31.x there is no "Hide the Magisk app" step (§1.2):
   pre-grant superuser policies, then uninstall the Magisk app
   if manager-package visibility is the concern
   (https://github.com/topjohnwu/Magisk/releases/tag/v31.1).
6. Test the target app. Expect pass only where the app's own
   checks are light (§5); do not add Google Play Services to
   this enforced list if you later add an integrity module
   (§2.4).

### 4.2 Magisk + DenyList (not enforced) + Shamiko — legacy stack

1–2. As §4.1 steps 1–2 (Magisk + Zygisk on, reboot).
3. Populate **Configure DenyList** for the target apps (all
   processes), but leave **Enforce DenyList OFF** — Shamiko
   requires the list configured *but not enabled*
   (https://github.com/LSPosed/LSPosed/discussions/2731 —
   official LSPosed repo).
4. Install Shamiko **only** from the official LSPosed releases
   (https://github.com/LSPosed/LSPosed.github.io/releases) via
   Magisk → Modules → Install from storage → reboot.
5. Confirm the module reports a working/blacklist status
   (status text via secondary summaries,
   https://www.privacyportal.co.uk/blogs/free-rooting-tips-and-tricks/what-is-shamiko-2026);
   whitelist mode (`/data/adb/shamiko/whitelist` file) is a
   testing feature with performance cost — leave it alone for
   normal use (same secondary source).
6. **2026 caveat to print with this outline:** Shamiko's last
   official release is 1.2.5 (Jun 2025, secondary dating);
   §4.3 is the maintained successor path. Do not present
   Shamiko as actively maintained.

### 4.3 ZygiskNext replacing built-in Zygisk (Magisk / KernelSU / APatch)

1. Check prerequisites first (official README,
   https://github.com/Dr-TSNG/ZygiskNext): single root
   implementation only; Magisk ≥26402 with **built-in Zygisk
   OFF**, or KernelSU ≥10940 / manager ≥11575. For APatch,
   use the build flavour matching your manager.
2. Download **only** from
   https://github.com/Dr-TSNG/ZygiskNext/releases ; compare
   the SHA-256 printed in the release notes before flashing
   (release notes publish hashes, e.g. 1.5.3 —
   https://github.com/Dr-TSNG/ZygiskNext/releases).
3. Flash via the manager's Modules section → reboot.
4. In ZygiskNext's WebUI, choose the DenyList mode:
   **"Unmount only"** (modules inject, mounts reverted for
   listed apps — the Shamiko-successor mode) or enforce mode,
   per §2.4 table. If you previously used Shamiko whitelist
   mode on Magisk, the equivalent here is "Treat non-root apps
   as denylist" (official 1.3.0 notes,
   https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0).
5. On KernelSU/APatch, pair this with the manager-side toggle
   (§4.4) — ZygiskNext's denylist handling and the manager's
   umount/exclude setting are designed to cooperate, and some
   handlers read the manager setting to decide on unloading
   (https://kernelsu.org/guide/app-profile.html).
6. Reboot once more after changing modes (settings apply
   immediately per the 1.3.0 notes, but a clean boot confirms
   no module conflict). Test one app at a time.

*Open-source alternative at this step:* ReZygisk
(https://github.com/PerformanC/ReZygisk) — same outline with
the `release` build and built-in Zygisk off on Magisk; its
denylist-handler behaviour is less documented than
ZygiskNext's "Unmount only", so guides should not promise
identical toggles.

### 4.4 KernelSU Umount modules / APatch Exclude Modifications

**KernelSU** (https://kernelsu.org/guide/app-profile.html):

1. Confirm the kernel condition: 5.10+ (native unloading) or a
   kernel with `path_umount` backported; below that without
   the backport the toggle does nothing at the KernelSU layer.
2. Decide the global strategy and set it once: default-on
   ("Umount modules by default") with per-app opt-outs for
   apps that must see modules, *or* default-off with per-app
   opt-ins for apps to hide from (§1.3).
3. SuperUser tab → target app → App Profile → set
   **Umount modules** accordingly → reboot → test.
4. Do not grant the target banking app root in its Root
   Profile "to test" — a root-granted profile and the
   non-root umount profile are independent settings, and
   granting `su` defeats the purpose.

**APatch** (https://github.com/bmax121/APatch/releases/tag/10763 ;
third-party summary
https://raw.githubusercontent.com/bindhosts/bindhosts/master/Documentation/hiding.md):

1. Use a current APatch release (the `bindhosts` guide
   discourages legacy builds); note the 10763 redesign:
   exclusion is manual per app, and root-granted apps no
   longer support exclusion.
2. SuperUser tab → target app → enable **Exclude
   Modifications**.
3. Install a denylist handler — NeoZygisk or ReZygisk, **or**
   ZygiskNext with "umount only" (§4.3) — from its official
   repo/releases only.
4. Reboot and test. If the app still detects root, the
   documented next step in third-party guidance is checking
   for conflicting mount modules (e.g. alternative overlay/
   metamodule mount engines) before stacking more hiding
   modules (§2.4).

### 4.5 TrickyStore — concept steps only (no keybox sourcing)

This outline describes what the official documentation says the
module does, so readers can recognise the shape of a correct
install. It deliberately stops before any step that obtains
key material.

1. Prerequisite: a working Zygisk provider (§4.3) — TrickyStore
   needs a Zygisk-capable stack on Magisk/KernelSU/APatch.
2. Flash TrickyStore from its official releases
   (https://github.com/5ec1cff/TrickyStore/releases) → reboot
   (official usage step 1,
   https://github.com/5ec1cff/TrickyStore).
3. Understand the two modes before touching config:
   *leaf-hack* (default; rewrites the TEE-produced leaf cert)
   vs *generate-key* fallback (TEE-broken devices; forced per
   package with `!`/`?` suffixes in `target.txt`) — official
   README, https://github.com/5ec1cff/TrickyStore.
4. `target.txt` decides which packages get attestation
   modification at all. **Do not add system biometric/
   settings packages** — secondary troubleshooting warns this
   breaks biometric/FIDO app locks
   (https://magisk.yssn.tech/modules/trickystore — secondary).
5. The keybox step: the official README says only that for
   "more than DEVICE integrity" an *unrevoked hardware*
   `keybox.xml` goes at `/data/adb/tricky_store/keybox.xml`
   (Optional). **This guides site does not supply, link, or
   describe how to obtain such a file** (§3.2). Without one,
   expect BASIC at best on Android 13+ (§3.3) — which is the
   honest default readers should plan around.
6. Pairing note: Play Integrity Fix forks document their
   TrickyStore interaction in their READMEs (`spoofProvider`/
   `spoofProps`: enable when *not* using TrickyStore —
   https://github.com/KOWX712/PlayIntegrityFix). Install one
   integrity approach, not both blindly (§2.4).
7. Verify with an attestation/Play Integrity checker only as
   a *diagnostic*, then re-test after days/weeks — a pass
   today proves nothing about next month (§3.2, §6.4).

### 4.6 Source discipline — official repos only (print prominently)

- **Real modules are replicated by malware-laced re-uploads.**
  Root-privileged ZIPs from "mod download" sites, Telegram
  file dumps, and YouTube descriptions are the attack surface.
  The ZygiskNext ecosystem's own guidance is to download from
  `github.com/Dr-TSNG/ZygiskNext`, avoid file-sharing
  re-uploads, and verify SHA-256
  (https://www.zygisknext.com — independent site summarising
  the official process). The PIF ecosystem's guidance is
  identical in spirit: never download "PIF" ZIPs from mirror
  sites (https://magiskguide.com/modules/play-integrity-fix —
  secondary).
- **Closed-source ≠ safe by reputation.** Shamiko, ZygiskNext
  (since v4-0.9.2) and TrickyStore (since 1.1.0) are
  closed-source root-level code. ReZygisk's README makes the
  audit argument explicitly (§2.3). Guides should state the
  licence/closure status next to every download link (all
  sourced in §2–§3) so readers make an informed choice.
- **Hosts-file and "universal fix" mega-modules are a
  detection vector, not just a utility.** Dec-2026 third-party
  hiding documentation exists largely because some root
  detectors now check for a modified hosts file
  (https://raw.githubusercontent.com/bindhosts/bindhosts/master/Documentation/hiding.md),
  and the Play Integrity Fork README warns against third-party
  fingerprint-fetch tools conflicting with its own setup
  (https://github.com/KOWX712/PlayIntegrityFix). Fewer modules,
  each from its official repo, beats a stacked "fix pack".
- **Paid "private keybox" sellers:** not linked, not
  recommended, full stop. The key is leaked OEM material;
  Google revokes it server-side (§3.2); the buyer has no
  recourse and no way to verify the file isn't trojanised
  beyond the (already root-privileged) module that consumes
  it. Any guide revenue model built on this is a liability.

---

## 5. Per-app reality check, 2026

Pattern to teach readers: failures come in two layers — (a) the
app's *own local* root checks (file paths, mounts, manager
package, props — the layer §1/§2 hiding addresses), and (b) a
*server-side Play Integrity* requirement (DEVICE/STRONG — the
layer §3 shows is hardware-gated on Android 13+). A DenyList
tick fixes (a) sometimes; nothing honestly fixes (b) unlocked.
Secondary Dec-2026 troubleshooting makes the same split:
"device is rooted" message → local DenyList/Shamiko problem;
failing DEVICE verdict → expected on unlocked bootloader
(https://thecustomrom.com/tips/hide-root-from-apps — secondary,
28 Mar 2026).

### Banking / finance apps

- **Tend to pass** where the bank relies on local checks only
  and the stack matches §2.4 (correct enforcement mode, all
  processes listed, manager app handled per §1.2). Secondary
  2026 test reports claim broad success against major US banks
  with a Magisk+Zygisk+Shamiko-class stack
  (https://www.droidrooter.com/blog/banking-apps-rooted-android-2026-western
  — secondary, May 2026; commercial "we can fix it for you"
  framing — treat bank-by-bank claims as **UNVERIFIED**).
- **Tend to fail** where the bank requires DEVICE/STRONG
  server-side, or runs native/kernel-level detection that
  umount-based hiding doesn't cover. The same secondary source's
  own "what still doesn't work" section concedes some apps
  have no workaround and advises a second, unrooted device
  (https://www.droidrooter.com/blog/banking-apps-rooted-android-2026-western
  — secondary).
- **Version-specific caveat (mandatory on the guides site):**
  app updates routinely add processes and checks; a bank that
  worked last month failing today usually means the *app*
  changed, not that the reader misconfigured — update modules
  from official repos, re-check that every process is listed,
  change **one thing at a time**
  (https://thecustomrom.com/tips/hide-root-from-apps —
  secondary). Per-bank pass/fail tables rot within weeks:
  **UNVERIFIED** as durable facts; never print them without a
  test date and full stack version.

### Google Wallet (tap-to-pay)

- **Official position, still current:** Google Wallet Help
  lists phones that "Run developer versions of Android… Are
  rooted, run a custom ROM, or have modified factory
  software… [or] Have an unlocked bootloader" as phones
  Google Wallet "doesn't run on" for tap-to-pay, due to
  security risk
  (https://support.google.com/wallet/answer/12200245 —
  Google official).
- Module claims ("PIF fixes Wallet") refer to *presenting* a
  passing verdict to Google's checks via §3 mechanisms —
  i.e. the temporary keybox-dependent path, not an entitlement.
  PlayIntegrityFork's README itself scopes its Android 13+
  help to "pass checks in Google Wallet and Google Messages
  RCS support" rather than guaranteeing payments
  (https://github.com/osm0sis/PlayIntegrityFork).
- **Guides-site line:** Wallet tap-to-pay is officially
  unsupported on rooted/unlocked phones; any apparent success
  is a revocable spoof (§3.3), and a contactless payment
  failing at the till is the expected failure mode — carry a
  physical card. The companion note [rooting-world-2026.md](rooting-world-2026.md) §2.3 reaches the same conclusion from
  secondary summaries; this file upgrades the anchor to
  Google's own help page.

### WhatsApp

- **Reported behaviour (2025–2026, version-specific):** during
  initial authentication WhatsApp flags unofficial/modified
  environments (rooted device, unlocked bootloader, custom
  ROM) with "You need the official WhatsApp to log in", with
  server-side verification described as using the Play
  Integrity API (https://appuals.com/you-need-the-official-whatsapp-to-log-in-error
  — secondary, Oct 2024, still indexed current; and XDA
  community guides built around Shamiko + TrickyStore +
  DenyList targeting `com.whatsapp` specifically,
  https://xdaforums.com/t/guide-how-to-fix-whatsapp-complaining-about-an-unofficial-version-of-it-being-installed-on-custom-roms-rooted-devices.4713507
  — secondary/community).
- Note that the XDA guide's step "use Hide the Magisk app" is
  **obsolete on Magisk v31.x** (§1.2) — a worked example of
  why hiding guides rot: the *mechanism* (hide manager
  presence) survived, the *button* did not.
- **UNVERIFIED as a blanket 2026 rule:** whether a given
  WhatsApp build blocks a given rooted device must be checked
  per version/device, consistent with [rooting-world-2026.md](rooting-world-2026.md) §2.3. Secondary
  claims that a BASIC verdict alone yields a low-trust/ban
  outcome (https://androidsender.com/blog/whatsapp-root-bulk-messaging-risks/en
  — secondary, commercial) are **UNVERIFIED** and should not
  be printed as fact. Account-ban risk is real enough to warn
  about (§6.3) without inventing a precise trigger.

### Netflix / Widevine (HD streaming)

- **Separate system from Play Integrity.** Netflix HD is
  governed by Widevine security level (L1 = hardware-backed
  TEE, required for HD; L3 = software, SD). Unlocking/rooting
  commonly downgrades L1→L3 because the DRM trust chain/
  attestation keystore changes when the verified-boot chain
  breaks (https://www.webidroid.com/android/what-is-widevine-on-android
  — secondary, Jul 2026; https://droidwin.com/watch-netflix-in-hd-root
  — secondary: unlocking forces an alternate keystore without
  the attestation key, TEE provisioning then refuses L1).
- **Device variance is the story:** Pixel devices are
  reported to lose L1 particularly often on unlock, while
  some devices retain/serve L1 with DenyList hiding sometimes
  preserving status (https://www.webidroid.com/android/what-is-widevine-on-android
  — secondary). Restoring L1 is reported to require relocking
  the bootloader on stock firmware — i.e. giving root up —
  on affected models (same source).
- **UNVERIFIED per model:** L1-loss permanence on any specific
  phone ([rooting-world-2026.md](rooting-world-2026.md) §2.3, Appendix A #14). Guides must instruct
  readers to check their exact model's Widevine status
  *before* unlocking, and must not promise a module that
  "restores L1" — install-attestation-key workarounds in
  XDA threads are model-specific exploits involving yet more
  leaked key material (https://xdaforums.com/t/fix-widevine-l1-unlocked-bootloader.4731374/post-90061786
  — community thread), i.e. §4.6 territory.

---

## 6. Risks

### 6.1 Bootloops, bricking, and recovery

**How it happens.** A mismatched/corrupt module (wrong
Android build, wrong Zygisk provider, two integrity modules,
enforcement-mode conflicts §2.4) can stop the phone finishing
boot. KernelSU's official installation guide additionally warns
that flashing a kernel whose security patch level is older
than the device's can bootloop the phone
(https://kernelsu.org/guide/installation.html — official, via
[rooting-world-2026.md](rooting-world-2026.md) §1.4). Any module flashing session carries this risk;
keep the stock patched image (§4 preamble) before you need it.

**Magisk recovery — official mechanisms** (Magisk FAQ,
https://topjohnwu.github.io/Magisk/faq.html):

- **Automatic bootloop protection:** if the device fails to
  finish booting (`boot_completed`) **twice in a row**, Magisk
  enters **Safe Mode** on the next boot, disables all modules
  (creates a `disable` file in each module folder) and
  disables Zygisk.
- **ADB removal:** with USB debugging previously enabled and
  authorised, `magisk --remove-modules` (via `adb wait-for-device
  shell magisk --remove-modules` in secondary write-ups,
  https://magiskguide.com/troubleshooting/bootloop) removes
  all modules and reboots. It needs Magisk's daemon running,
  i.e. boot must reach Magisk's startup — it cannot rescue a
  device stuck before that point.
- **Manual Safe Mode key combo:** without USB debugging, a
  hardware key combo at boot triggers Magisk Safe Mode — but
  Magisk's detection occurs *earlier* than Android's system
  Safe Mode detection, so internet guides' timing may need
  altering, and system Safe Mode ≠ Magisk Safe Mode
  (https://topjohnwu.github.io/Magisk/faq.html). Readers
  should practise their device's combo *while everything
  works* (secondary advice,
  https://www.droidrooter.com/blog/magisk-modules-guide-2026).

**KernelSU/APatch recovery.** KernelSU-family managers have
equivalent safe-mode/module-disable concepts (secondary:
"Safe mode… KernelSU does the same",
https://www.droidrooter.com/blog/magisk-modules-guide-2026),
but key combos and exact flows are device/manager-specific:
**UNVERIFIED** as a single documented procedure in these
searches. The reliable universal fallback on all three
managers is restoring the correct stock (or known-good
patched) `boot`/`init_boot`/`vendor_boot` image for the exact
model/build from fastboot/recovery — which is why §4 insists
on keeping that image. "Uninstall Magisk via recovery"
(TWRP-style module-folder deletion / uninstaller ZIPs in old
guides) is a legacy path: modern devices commonly have no
compatible TWRP ([rooting-world-2026.md](rooting-world-2026.md) §4.1: TWRP's last headline release
was 3.7.1, Feb 2024), so guides must not present recovery-
flashing as the primary recovery route in 2026. Worst case
(no fastboot access, anti-rollback mistakes, wrong-partition
flashes) is a hard brick whose service-mode recovery needs
signed, model-matched tooling the owner typically does not
legitimately have ([rooting-world-2026.md](rooting-world-2026.md) §4.6) — prevention (one module at
a time, official repos, matching builds) is the actual
mitigation.

### 6.2 Permanent detection and warranty consequences

Hiding root from an *app* does not make the phone look
unaltered to the *manufacturer or Google*:

- **Samsung Knox:** unlocking/flashing unsigned software trips
  the Knox warranty e-fuse permanently; relocking does not
  reset it ([rooting-world-2026.md](rooting-world-2026.md) §3.2; source:
  https://deepwiki.com/zenfyrdev/bootloader-unlock-wall-of-shame/2.1-samsung
  — community wiki summarising Samsung behaviour). Knox-gated
  features (Samsung Pay/Knox security) stay broken after
  relock.
- **Sony:** unlocking erases encryption keys, "most likely"
  voids warranty per Sony's own page, and DRM security keys
  cannot be restored / the device cannot be returned to a
  locked original state
  (https://developerworld.wpp.developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader
  — Sony official).
- **Attestation hardware state is itself visible:** an
  unlocked bootloader is reported by the hardware attestation
  that §3 mechanisms intercept in userspace. Server-side
  checks (bank, Wallet, WhatsApp) see the *submitted verdict*,
  not the phone — which is exactly why a spoofed pass can
  become a retrospective fail when Google adjusts verdicts
  on key compromise (§6.4). There is no "clean" state to
  return to while rooted, and relocking a non-stock system
  can itself brick devices (standard fastboot guidance:
  relock only on completely stock firmware — see [rooting-world-2026.md](rooting-world-2026.md) §3.1 Pixel notes, https://developers.google.com/android/images).
- **Warranty** treatment on unlock varies by manufacturer and
  country ([rooting-world-2026.md](rooting-world-2026.md) §3 passim); never promise "relock =
  warranty restored". Pixel blanket warranty-void language
  remains **UNVERIFIED** from a primary Google warranty page
  ([rooting-world-2026.md](rooting-world-2026.md) Appendix A #10).

### 6.3 Terms-of-service and account risk

- **Google Wallet:** officially unsupported on rooted/
  unlocked/modified phones (§5, Google help page). Using a
  spoofed verdict to make payments the issuer/Google would
  otherwise refuse is, at minimum, outside Google's stated
  support terms; card issuers may also treat it as a security
  misrepresentation. State this plainly; do not market Wallet
  as a "works with our guide" outcome.
- **Banks:** account agreements commonly require an unmodified
  device/approved OS. A bank app that *detects* root may
  restrict, lock, or close accounts per its own terms — the
  exact consequence is bank-specific and **UNVERIFIED** in
  general (no primary bank policy was cited here). The safe
  guides-site advice is: check your bank's terms, expect
  detection to be a *when*, not an *if*, over the account's
  life, and keep an unrooted fallback device for money.
- **WhatsApp/Meta:** login-time integrity enforcement and
  account flags for modified environments are reported
  (§5). Registration/login blocks and bans are account-level
  consequences no module can appeal for you. Treat
  "undetectable forever" marketing as a red flag.
- **Play Integrity spoofing itself** (§3) presents false
  device claims to Google's servers using other devices'
  leaked keys. Google has reserved the power to adjust
  verdicts on detected compromise (Dec 2024 blog,
  §3.2). Readers should understand they are in an adversarial
  posture toward Google/Meta/bank servers, with account-side
  downside concentrated on *them*, not on module authors.

### 6.4 Why this is an arms race with no permanent guarantee

Structural reasons, each sourced in §1–§5:

1. **The verifier changed the game in May 2025.** DEVICE/
   STRONG on Android 13+ now rest on hardware-signed boot
   state (Platform Key Attestation), not on spoofable
   properties/fingerprints — the exact inputs PIF-class
   modules manipulate ([rooting-world-2026.md](rooting-world-2026.md) §2.2; Google improvements
   page). Every property-spoofing advance shrinks to BASIC.
2. **Keybox supply is finite and revocable.** Leaked OEM keys
   enter Google's CRL and/or server-side rejection (§3.2);
   "unrevoked" is a decaying property, not a feature.
3. **Apps re-check locally and server-side, independently.**
   Each bank/WhatsApp/Wallet update can add processes, native
   checks, or verdict requirements that invalidate a
   previously-working stack (§5). Detection vendors update
   faster than hobby maintainers — Shamiko's 17-month silence
   (§2.1) vs. bank app release cadence is the cautionary tale.
4. **Maintainer churn is the norm.** Original PIF deleted
   Jun 2025 (§3.1); Shamiko unmaintained into ZygiskNext
   (§2.1–2.2); Magisk removed app-hiding and stub management
   as "nearly technically impossible" to do truly
   (https://github.com/topjohnwu/Magisk/releases/tag/v31.1).
   The people closest to the code are telling readers, in
   action if not in words, that complete hiding is not a
   stable product category.
5. **Closed-source root modules concentrate trust.** §4.6 —
   every "permanent fix pack" asks for superuser trust in
   unauditable code distributed outside store vetting.

**Guides-site standard:** date every claim, version every
stack, link only official repos, print expiry/revocation
warnings next to any integrity instruction, and never use the
words "permanent", "undetectable", or "bypass guaranteed".

---

## Appendix A — UNVERIFIED items

Nothing below may be stated as settled fact on the guides site
without a stronger primary source than was found in Dec-2026
searches:

1. **Shamiko formal discontinuation announcement** — last
   official release 1.2.5 (Jun 2025, secondary dating; latest
   on the official releases page) and absorption into
   ZygiskNext 1.3.0 are sourced (§2.1–2.2); a primary
   "no longer maintained" announcement text was not located.
2. **Magisk DenyList enforcement without Zygisk (v28.0 claim)**
   — secondary only (§1.1); `webview_zygote` target is
   changelog-confirmed.
3. **Shamiko whitelist-mode costs/limits and status strings**
   — secondary summaries of the README (§2.1).
4. **Exact release dates/licences for ZygiskNext 1.5.3 and
   ReZygisk v1.0.0** — secondary tables; official release
   *existence/notes* are primary (§2.2–2.3).
5. **NeoZygisk / Treat Wheel / NoHello / Zygisk Assistant
   hiding efficacy** — listed as acceptable providers/
   companions in official fork READMEs (§2.3, §3.1); efficacy
   not independently verified here.
6. **chiteroman PIF exact removal mechanics/date/reason** —
   "deleted 14 Jun 2025, Google restrictions + time" and
   "archived" reports are both secondary and mutually
   inconsistent; offline-in-Dec-2026 is triple-sourced (§3.1).
7. **PlayIntegrityFix-NEXT archived 28 Dec 2025** — single
   secondary source (§3.1).
8. **KOWX712 latest version/date (v4.9, 15 Oct 2026)** —
   secondary dating; repo activity is primary (§3.1).
9. **Any keybox currently passing DEVICE — and *a fortiori*
   STRONG — at publication time.** Transient by design
   (CRL + server-side rejection, §3.2); secondary STRONG-pass
   claims conflict with Google's hardware-backed design and
   are treated as unverified (§3.3).
10. **Per-bank / per-app pass-fail tables** — secondary test
    reports only, version- and date-sensitive (§5).
11. **WhatsApp blanket 2026 blocking rule and BASIC→ban
    trigger claims** — version-specific reports; ban-trigger
    specifics unverified (§5).
12. **Widevine L1 loss permanence / DenyList preservation per
    model** — secondary, device-dependent (§5).
13. **KernelSU/APatch Safe-mode key combos and exact recovery
    flows** — device-specific; Magisk's are official (§6.1).
14. **APatch Exclude Modifications exact current UI behaviour
    (11289 vs 10763 notes)** — APatch docs self-described as
    incomplete; release notes + third-party guide only (§1.4).
15. **"Hide Unmount" as a KernelSU feature name** — community
    shorthand, not UI wording (official docs: "Umount
    modules", §1.3).

## Appendix B — Official repository index

Link *only* these (and vendor docs) from the guides site:

| Project | Official repository / docs |
|---|---|
| Magisk | https://github.com/topjohnwu/Magisk · https://topjohnwu.github.io/Magisk/faq.html · https://topjohnwu.github.io/Magisk/tools.html · https://github.com/topjohnwu/Magisk/releases/tag/v31.1 |
| KernelSU | https://github.com/tiann/KernelSU · https://kernelsu.org/guide/app-profile.html · https://kernelsu.org/guide/installation.html |
| APatch | https://github.com/bmax121/APatch · https://github.com/bmax121/APatch/releases/latest |
| Shamiko (LSPosed distribution) | https://github.com/LSPosed/LSPosed.github.io/releases |
| ZygiskNext | https://github.com/Dr-TSNG/ZygiskNext · https://github.com/Dr-TSNG/ZygiskNext/releases |
| ReZygisk | https://github.com/PerformanC/ReZygisk |
| TrickyStore | https://github.com/5ec1cff/TrickyStore · https://github.com/5ec1cff/TrickyStore/releases |
| PlayIntegrityFork (osm0sis) | https://github.com/osm0sis/PlayIntegrityFork |
| PlayIntegrityFix inject-s (KOWX712) | https://github.com/KOWX712/PlayIntegrityFix |
| Google (verdicts & Wallet position) | https://developer.android.com/google/play/integrity/verdicts · https://developer.android.com/google/play/integrity/improvements · https://support.google.com/wallet/answer/12200245 |

*End of note. Companion: [rooting-world-2026.md](rooting-world-2026.md) (root methods,
Play Integrity §2, per-brand unlock/root status, recovery
landscape).*
