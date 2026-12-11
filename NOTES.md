# Notes for all phones — bootloader unlocking

> **Site map:** this file is the long-form deep-notes companion to the website. Rendered version of the same notes: hub `index.html#notes`. Per-phone guides: `gt-neo-3.html` (GT Neo 3), `realme-c71.html` (C71 — status/unverified unlock), `xiaomi-poco.html` (HyperOS/Mi Unlock). Rooting: `rooting.html`. Hiding root (concepts): `hiding-root.html`. Nothing below was removed in the 2026 redesign — the hub integrated §§4–9 verbatim-condensed and this file remains the full text.

Universal notes that apply to (almost) every Android phone, collected in one
place. The per-phone guides link here instead of repeating themselves.

> ⚠️ Unlocking wipes the phone, may void warranty, and can brick the device
> if you use files/commands for a different model or build. Read the guide
> for your exact model first.

## 1. Before you start — every phone

- **Back up everything off the device.** Unlock = factory reset on nearly
  all Android phones. Internal storage is erased. Copy photos/videos/files
  to PC, export chats, and save 2FA/authenticator accounts somewhere you can
  sign back in (print codes or a second device).
- **Exact identity first.** Settings → About phone: model number (full
  code, e.g. RMXxxxx), Android version, build number/fingerprint, region
  variant (IN / CN / GLOBAL / EU), chipset (MediaTek vs Snapdragon).
  Firmware and unlock methods are specific to all of these.
- **Battery ≥ 80%, known-good data cable, direct PC USB port.** Charge-only
  cables and flaky hubs cause "fastboot sees nothing" and mid-flash failures.
- **PC setup tested before unlocking:** official brand USB drivers +
  Google Platform-Tools. `adb devices` must list the phone; later,
  `fastboot devices` must list it in bootloader mode.
- **Stock firmware for your exact build downloaded and kept.** This is your
  recovery kit. Also save pristine `boot`/`init_boot`/`vbmeta` images
  extracted from it before modifying anything.
- **Know your account passwords.** After reset you sign in again (Google /
  brand account). Make sure 2FA works without this phone.
- **Write down IMEI 1/2** (`*#06#`) off-phone. On some MediaTek devices,
  lost IMEI/NVRAM data cannot be recreated.

## 2. The universal unlock shape

1. Developer options (tap build number 7×) → **OEM unlocking** [+ USB debugging].
2. Brand gate if your model has one: in-app application (Realme/Oppo deep
   testing), account binding + wait (Xiaomi Mi Unlock), KG-state check
   (Samsung), web unlock code (Motorola).
3. Reboot to bootloader/fastboot: buttons, or `adb reboot bootloader`.
4. `fastboot devices` shows the phone with a serial.
5. Brand unlock command/tool (`fastboot flashing unlock`, `fastboot oem
   unlock`, official PC tool…). Exact command comes from your per-phone guide.
6. Confirm on-device → automatic wipe → slow first boot (normal).
7. Full setup + verify signal/Wi-Fi/IMEI/baseband before any further mods.

Unlock ≠ root ≠ custom ROM. Each later step is separate, riskier, and needs
its own guide.

## 3. Brand quick notes

| Brand | Watch out for |
|---|---|
| Realme / Oppo / OnePlus | Deep-testing/in-depth-test app approval on many models; MediaTek NVRAM/IMEI backup steps; relock only on 100% stock |
| Xiaomi / Redmi / POCO | Mi account binding + waiting period (often ~7 days) via Mi Unlock status; official PC tool must not be interrupted |
| Samsung | KG/FRP state in Download mode decides if modification is even possible; Knox counters trip permanently; region/chip variants differ hugely |
| Google Pixel | Reference-simple path: OEM unlocking toggle + `fastboot flashing unlock`; keep Google factory images as recovery kit |
| Motorola | Web unlock-code flow (`fastboot oem unlock <code>`); many carrier variants are not unlockable at all |
| Nothing / ASUS / Sony | Fastboot-style unlock, but slot/AVB behaviour differs per generation — model guide rules |

## 4. Data, warranty, security side-effects

- **Wipe:** guaranteed. There is no "unlock without reset" on modern Android.
- **Warranty:** policies vary; assume the brand knows (unlock state is
  usually permanently recorded, sometimes by eFuse). Check local consumer law.
- **Fuses/counters** (Samsung Knox, some others): permanent, no undo.
- **Widevine DRM:** L1 → L3 downgrade on some models after unlock kills
  HD/4K streaming in DRM apps, sometimes even after relocking.
- **Play Integrity / banking:** unlocked or rooted phones commonly fail
  integrity checks — banking, payments, and some apps refuse to run.
- **FRP:** after reset, Google account verification may demand the previous
  account. Keep credentials ready.

## 5. A/B slots, OTAs, and updates

- Most phones are A/B (two slots) for seamless updates. **Flash to the
  correct active slot** your guide checked; wrong-slot flashing is a classic
  soft-brick.
- Official OTAs on an unlocked phone: may install but can overwrite modified
  boot images (breaks root/custom setup) or refuse outright. Back up before
  every OTA; re-verify slot + boot after.
- **Android 13+:** Magisk patches `init_boot` on many devices, not `boot`.
  Wrong partition = nothing happens or a bootloop.
- Never flash firmware across regions/chipsets/models to "just try".

## 6. Relocking — handle with extreme care

Relock **only** when the phone is completely stock: exact stock firmware
for the current build, stock recovery, zero modifications — and only by the
exact steps in your model's guide. Relocking a modified system hard-bricks
many phones permanently. If unsure: **stay unlocked**.

## 7. IMEI / baseband / connectivity checks

After unlocking and after every major flash verify:

- `*#06#` shows IMEI 1 (and 2 on dual-SIM),
- baseband version is **not** "unknown",
- mobile signal + data work, Wi-Fi works.

Unknown baseband/no signal = stop flashing random fixes; restore exact
stock firmware, then follow your model's modem/NVRAM restore section
(MediaTek guides include NVRAM backup/restore — never skip those steps).

## 8. Stay recoverable

- Keep a written log: model, build, slot, what was flashed, when.
- One change at a time: unlock → boot → verify → next step. Don't stack
  unlock + recovery + root + ROM in a single session.
- Know your brand's official recovery path before you need it: fastboot
  ROMs, MiFlash, Odin, SP Flash Tool, MSM Download Tool…
- Soft-brick (bootloop/logo/fastboot loop) is usually fixable with stock
  firmware. Hard-brick (no fastboot, no display) often needs service tools.
  Prevention beats rescue.

## 9. Troubleshooting (universal)

| Symptom | First checks |
|---|---|
| `fastboot devices` empty | data cable (not charge-only), brand drivers, phone really in fastboot, different USB port |
| `adb devices` → unauthorized | unlock screen, accept the USB debugging prompt |
| Stuck on logo after unlock | wait 10 min (first boot is slow); then stock recovery → factory reset; then exact stock firmware |
| Unlock rejected / "not allowed" | OEM unlocking toggle off, brand application/binding step skipped, wrong fastboot mode |
| Reboot loop after OTA | modified boot image overwritten or slot switch — check active slot, restore stock images for exact build |
| No signal / unknown baseband | stop, note IMEI from pre-work record, restore stock, modem/NVRAM section of model guide |

## 10. The one rule

**Exact model + exact build + exact guide + stock firmware already on your
PC before the first command.** Everything else is details.
