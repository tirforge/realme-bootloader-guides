# Phones covered by the guides

Verified Dec 2026, built only from the facts in
[research/phones-realme-xiaomi.md](research/phones-realme-xiaomi.md).
**UNVERIFIED** flags from that pack are kept here — they are part of the
record, not clutter. Read the linked research section before acting on a
row: unlock rules, ROM regions and root partitions are model- and
build-specific.

Notes that apply to the whole table:

- **Root partition:** patch the partition that contains the ramdisk
  (`init_boot` on most Android 13+ launches, `boot` on Android 12
  launches). Always confirm against your exact firmware payload and the
  Magisk Ramdisk field — several rows below are explicitly UNVERIFIED.
- **GT Neo 3 codename:** sources conflict (`lisaa` vs `ossi` vs others).
  Read `ro.product.device` / `ro.build.product` on your own phone before
  flashing anything. See the research section.
- **Xiaomi Global vs China:** Global and mainland-China units follow
  different bootloader-unlock regimes. See Shared background in the
  research pack.

| Phone | Model | Codename | Chipset | Unlock status | Root partition | Guide page | Research |
|---|---|---|---|---|---|---|---|
| Realme GT Neo 3 (80W) | RMX3561, RMX3560 | Conflicting: `lisaa` / `ossi` — **UNVERIFIED**, read on-device | MediaTek Dimensity 8100 (MT6895) | No working official path verified (Dec 2026). Unofficial ENG-preloader exploit exists, high hard-brick risk. | `boot` expected (launched Android 12); `init_boot` variant **UNVERIFIED** — check payload | [GT Neo 3 guide](../gt-neo-3.html) | [Research](research/phones-realme-xiaomi.md#1-realme-gt-neo-3-80w--gt-neo-3-150w) |
| Realme GT Neo 3 150W | RMX3563, RMX3562 | Conflicting, same as 80W model — **UNVERIFIED**, read on-device | MediaTek Dimensity 8100 (MT6895) | No working official path verified (Dec 2026). ENG-preloader evidence in the pack is for RMX3561; see research. | `boot` expected (launched Android 12); `init_boot` variant **UNVERIFIED** — check payload | [GT Neo 3 guide](../gt-neo-3.html) | [Research](research/phones-realme-xiaomi.md#1-realme-gt-neo-3-80w--gt-neo-3-150w) |
| Realme C71 (4G) | RMX5303 | `RE60B8` (board `ums9230_dhaka`) | Unisoc T7250 (UMS9230E) | No official method verified. CVE-2022-38694 family context only; RMX5303-specific unlock **UNVERIFIED**. | `init_boot` expected (launched Android 15) — **UNVERIFIED**, check payload | [Realme C71 guide](../realme-c71.html) | [Research](research/phones-realme-xiaomi.md#2-realme-c71-4g) |
| POCO F6 / Redmi Turbo 3 | 24069PC21G (Global), 24069PC21I (India); China model conflict **UNVERIFIED** | `peridot` | Qualcomm SM8635 Snapdragon 8s Gen 3 | Global regime: Community quota apply, account+device binding, wait, then Mi Unlock on PC. | `init_boot` (launched Android 14; verify payload) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#31-poco-f6--redmi-turbo-3--peridot) |
| Xiaomi 14 | 23127PN0CG (Global), 23127PN0CC (China) | `houji` | Qualcomm SM8650-AB Snapdragon 8 Gen 3 | Global regime for `…CG` units; mainland-China rules for `…CC` units. | `init_boot` (launched Android 14) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#32-xiaomi-14--houji) |
| Xiaomi 14 Ultra | 24030PN60G (Global), 24031PN0DC (China) | `aurora` | Qualcomm SM8650-AB Snapdragon 8 Gen 3 | Global regime for `…G` units; mainland-China rules for `…DC` units. | `init_boot` (launched Android 14) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#33-xiaomi-14-ultra--aurora) |
| Xiaomi 13 | 2211133G (Global), 2211133C (China) | `fuxi` | Qualcomm SM8550-AB Snapdragon 8 Gen 2 | HyperOS permission step (Community quota) plus 72-hour-class wait on Global; mainland-China rules for `…C` units. | `init_boot` (launched Android 13) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#34-xiaomi-13--fuxi) |
| POCO F5 / Redmi Note 12 Turbo | POCO F5 23049PCD8G (Global); China model string **UNVERIFIED** | `marble` | Qualcomm SM7475-AB Snapdragon 7+ Gen 2 | Global regime on HyperOS (Community quota, binding, wait). | `init_boot` (launched Android 13) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#35-poco-f5--redmi-note-12-turbo--marble) |
| POCO X6 Pro / Redmi K70E | 2311DRK48G (Global), 2311DRK48I (India), 2311DRK48C (China) | `duchamp` | MediaTek Dimensity 8300 Ultra (MT6897) | Global regime (Community quota, binding, wait, Mi Unlock). MediaTek path still uses the official Xiaomi flow for stock ROMs. | `init_boot` (launched Android 14; verify payload) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#36-poco-x6-pro--redmi-k70e--duchamp) |
| Redmi Note 13 Pro 5G / POCO X6 | 2312DRA50G (Global), 2312DRA50I (India), 2312DRA50C (China); POCO X6 23122PCD1G/I | `garnet` | Qualcomm SM7435-AB Snapdragon 7s Gen 2 | Global regime for `…G` / `…I` units; mainland-China rules for `…C` units. | `init_boot` (launched Android 13) | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#37-redmi-note-13-pro-5g--poco-x6--garnet) |
| Redmi 12C / POCO C55 | 22120RN86G/H (Global), 22120RN86C (China); POCO C55 22127PC95I | `earth` (NFC variant `aether`) | MediaTek Helio G85 (MT6769Z) | Global regime for Global `…G` units once on HyperOS; older MIUI-era waits were 168-hour class. | `boot` expected (launched Android 12); after HyperOS upgrade **UNVERIFIED** — check payload | [Xiaomi / POCO guide](../xiaomi-poco.html) | [Research](research/phones-realme-xiaomi.md#38-redmi-12c--poco-c55--earth-nfc-variant-aether) |
