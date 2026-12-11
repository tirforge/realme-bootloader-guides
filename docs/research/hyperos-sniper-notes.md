# HyperOsSniper — research notes

- **Repo:** https://github.com/tirforge/HyperOsSniper
- **HEAD at verification:** `594572528bec4bf374ea81b185a19ca765c6f1ef`, 2026-12-11
- **Upstream (stated in repo):** Android port of `JoshRob297/hyperos-bl-sniper`
  — `README.md:3-4` in that repo
- **Verified:** Dec 2026 (2026-12-11)

File:line references below are paths in the [HyperOsSniper repo](https://github.com/tirforge/HyperOsSniper).

> Every claim below is quoted to a file:line in that repo. Anything not in
> the repo is marked **UNVERIFIED** / external.

## 1. What the app/tool does

Native Android app (Kotlin shell + untouched Python core via Chaquopy)
that automates the **Xiaomi Community (Global) HyperOS bootloader-unlock
quota application** — it does **not** unlock a bootloader itself, flash
anything, or exploit a device. It races for permission approval at the
daily quota reset, then tells the user to bind the device manually.

Evidence:

- `README.md:3-7` — "Native Android port of the hyperos-bl-sniper Xiaomi
  bootloader-quota sniper… NTP clock sync, TCP profiling, dual-socket TLS
  preheat, double-tap at exactly 00:00 Beijing (21:30 IST), adaptive
  calibration (+60 ms early-step, +180 ms cap, history of 14)."
- `README.md:9-13` — flow: import `config.json` → ARM nightly (exact
  alarm 21:14 local → foreground service with wake+wifi locks) → fires
  double-tap at **21:30:00 IST** → verdict notification
  (`apply_result 1–6` decoded), calibration saved back to config.
- Python core reused byte-for-byte from the PC tool:
  `core/auth|network|ntp|calibration|i18n` — `README.md:4-5`.
- Android shell entry points: `app/src/main/java/com/hyperos/sniper/MainActivity.kt`
  (UI), `SniperService.kt` (foreground service holding wake+wifi locks,
  calls Python `phone_app.run_shot`), `ShotScheduler.kt:8-12` (daily
  exact alarm 21:14), `LoginActivity.kt` / `TokenStore.kt`.
- Python backend: `app/src/main/python/phone_app.py` —
  `status()` and `run_shot()` port `cli.py status/run`.

### The shot itself

- Target endpoint: `POST https://sgp-api.buy.mi.com/bbs/api/global/apply/bl-auth`
  — `app/src/main/python/core/network.py:16-17`, payload
  `{"is_retry": bool}` only — `network.py:113`.
- State check endpoint:
  `GET /bbs/api/global/user/bl-switch/state` on `sgp-api.buy.mi.com`
  — `app/src/main/python/core/auth.py:20-21,193`.
- Timing: next Beijing midnight = 16:00:00 UTC prev day; NTP-sync
  (`core/ntp.py:10-15` servers: time.google.com, pool.ntp.org,
  time.cloudflare.com, time.apple.com), TCP RTT profiling, TLS preheat
  (single or dual socket), busy-wait fire
  (`phone_app.py` `_run_shot_impl`, steps 3–8).
- Double-tap mode (default `sniper.mode="double_tap"`,
  `tap_interval_ms=100`): Socket A fires `is_retry=False`, Socket B
  fires `is_retry=True` after the interval — `network.py:165-174`.
- Adaptive calibration: if the server `Date` header shows arrival in
  the previous second, next bias += 60 ms (cap +180 ms), history kept
  14 entries — `core/calibration.py:11-12,81,110-114`.
- Result decoding `apply_result`: 1=approved, 2=account error,
  3=quota exhausted, 4=apply failed, 5=try in a minute, 6=risk control
  — `core/calibration.py` `translate_xiaomi_result` (lines ~29-44);
  `code 100004` = token expired, `100001` = invalid format.
- Silent-approval hint: even `apply_result 3` (exhausted) can silently
  approve server-side; app advises trying "Add account and device"
  the next day — `phone_app.py:500-502`.

### After approval (manual, on-device)

`phone_app.py:302` (status output when APPROVED):

> "Settings > Additional settings > Developer options > Mi Unlock
> status > Add account and device"

The older PC-core strings in `core/i18n.py` spell out the binding
conditions the user must satisfy:

> "1. Insert a SIM card with ACTIVE MOBILE DATA. 2. TURN OFF WI-FI
> (binding strictly fails over Wi-Fi). 3. Go to Settings → Additional
> settings → Developer options → Mi Unlock status. 4. Tap 'Add
> account and device'. 5. Your official waiting period (e.g. 72h)
> will begin for PC unlocking."
> — `app/src/main/python/core/i18n.py`, `run_win_guide`

Then unlocking is done on PC with Mi Unlock (not in this app).

## 2. Supported devices — ANSWER: no device list exists in the repo

**The tool is account-quota based and device-agnostic. There is no
supported-device list, codename list, or model filter anywhere in
code/README/resources.**

Evidence (exhaustive search of the clone for codenames/model numbers
`RMX*`, `231*`, `221*`, `marble|fuxi|houji|peridot|…`):

- The apply request contains **no device/model field at all**:
  payload is only `{"is_retry": …}` — `core/network.py:113`.
- The state check likewise sends only cookies
  (`new_bbs_serviceToken`, `versionCode=500439`, `versionName=5.4.39`,
  `deviceId`) — `core/auth.py:180-193`.
- **One** model string exists in the whole repo, inside a hard-coded
  User-Agent: `24069PC21G` in
  `app/src/main/python/core/auth.py:181` and
  `app/src/main/python/core/network.py:116`:
  `"Mozilla/5.0 (Linux; Android 14; 24069PC21G) … Xiaomi/MiuiForum/5.4.39"`.
  Externally verified: `24069PC21G` = **POCO F6 (Global)**, codename
  `peridot` — GSMArena POCO F6 models `24069PC21G, 24069PC21I`
  (https://gsmarena.com/xiaomi_poco_f6-13000.php) and postmarketOS wiki
  "Xiaomi POCO F6 / Redmi Turbo 3 (xiaomi-peridot)", Models
  `24069PC21G (POCO F6, Global), 24069PC21I (India)`
  (https://wiki.postmarketos.org/wiki/Xiaomi_POCO_F6_/_Redmi_Turbo_3_(xiaomi-peridot)).
  This is a **spoofed UA string**, not a support claim — do not present
  it as "the sniper only works on POCO F6".

Consequence: HyperOsSniper applies to **any**
device whose Mi Account is eligible for the **Global** Xiaomi
Community bootloader quota (see §3). Device eligibility must be
checked per-model in [phones-realme-xiaomi.md](phones-realme-xiaomi.md) / current Xiaomi policy,
not from this repo.

## 3. Unlock approach it uses (policy it is built around)

From code comments/strings (`core/auth.py:208-244`
`interpret_account_state`, semantic notes `auth.py:214-218`):

- `is_pass == 1` → already approved, unlock window open until
  `deadline_format`.
- `is_pass == 4, button_state == 1` → eligible, fire tonight.
- `is_pass == 4, button_state == 2` → temporarily rate-limited until
  deadline.
- `is_pass == 4, button_state == 3` → **account younger than 30 days,
  not eligible** (`auth.py:218,240`).
- Quota window: **00:00 Beijing (GMT+8) = 21:30 IST** daily; app only
  fires inside the 21:15–21:29 window — `phone_app.py:351`.
- Token flow: Xiaomi Community login (`account.xiaomi.com/pass/serviceLogin`,
  `sid=18n_bbs_global` / `16391`, `longPolling/loginUrl`) →
  `deviceId/passToken/userId` → exchange passToken →
  `new_bbs_serviceToken` ("migate" flow) — `core/auth.py`
  `refresh_service_token_via_passtoken`; in-app WebView/remote-login
  variants in `phone_app.py` (`remote_login_start/poll`,
  `complete_login`). Stable synthetic `deviceId` =
  `SHA1("Xiaomi_HyperOS_Device_{userId}_Sniper")` hex upper
  — `auth.py` `generate_stable_device_id`.

This matches the independently documented Global policy
(account >30 days, Community-app quota at 00:00 Beijing, then bind,
then ~72 h wait) — see [phones-realme-xiaomi.md](phones-realme-xiaomi.md) (Shared background).

## 4. Requirements (stated in repo)

From `README.md:15-18` and `AndroidManifest.xml`:

- Import `config.json` produced by PC tool `python cli.py login`
  (`README.md:10`), **or** use in-app official login
  (`phone_app.py` remote-login / `LoginActivity.kt`).
- Battery optimization → **Unrestricted** for this app.
- Android 12+: **Alarms & reminders** allowed (exact alarms;
  permission `SCHEDULE_EXACT_ALARM`/`USE_EXACT_ALARM`,
  `AndroidManifest.xml:8-9`; fallback inexact alarm "may drift by
  minutes" — `ShotScheduler.kt` arm()).
- Notifications allowed; `WAKE_LOCK`, `FOREGROUND_SERVICE`,
  `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `RECEIVE_BOOT_COMPLETED`
  (`AndroidManifest.xml:5-12`).
- "The one iron rule: One shooter per account per night — if this app
  is armed, the PC's scheduled task must be disabled" — `README.md:21`.
  (Enforced only by user discipline; code has no cross-check.)
- Build: JDK 17, Android SDK, Python 3.12; `./gradlew assembleDebug`;
  CI artifact `HyperOsSniper-debug-apk` — `README.md:24-25`.
  Chaquopy Python 3.12 + `requests` pip package — `app/build.gradle.kts`
  (`chaquopy { version = "3.12"; pip { install("requests") } }`).

## 5. Risks / warnings stated in repo

- **Security:** "Session tokens live only in app-private storage
  (`filesDir/config.json`). Nothing is uploaded anywhere except
  Xiaomi's official endpoints. Never commit config.json to this repo."
  — `README.md:27-29`; token file persisted mode `0o600` where
  supported — `core/auth.py` `save_config`.
  **Our assessment:** tokens are full Mi Account session credentials;
  treat the phone/config like a password. The synthetic
  `deviceId`/spoofed UA mean Xiaomi sees a MiuiForum 5.4.39 client —
  server-side risk-control bans are possible; `apply_result 6` =
  risk control (`core/calibration.py`).
- **One shooter rule** (above) — double-firing from PC + phone can
  trip rate limits.
- **Silent approval:** a "quota exhausted" shot may still have
  approved; conversely approval is only confirmed by trying
  "Add account and device" — `phone_app.py:500-502`.
- **Binding conditions are strict:** SIM with active mobile data,
  Wi-Fi OFF, or binding fails — `core/i18n.py` `run_win_guide`.
- No warranty/readme disclaimer about account suspension beyond the
  above was found in the repo (**UNVERIFIED** whether Xiaomi may
  penalise automated quota applications — not stated in repo).

## 6. What it does NOT do (negative findings, searched)

- No bootloader unlocking, no Mi Unlock integration, no fastboot/ADB
  flashing in the Android app (the inherited PC strings in
  `core/i18n.py` mention a USB audit assistant/`ahaUnlock`, but no
  such code path exists in `phone_app.py`/Kotlin — treat as dead
  upstream strings, **UNVERIFIED** function).
- No device database, no ROM links, no codename mapping.
- The upstream repo's `docs/` folder is generic auto-generated filler
  (`docs/architecture.md`, `docs/getting-started.md` in that repo) — ignore it for facts.
