# realme-bootloader-guides — documentation

Bootloader unlock guides as single-file static pages: hub (`index.html`),
three phone guides (`gt-neo-3.html`, `realme-c71.html`, `xiaomi-poco.html`),
`rooting.html`, `hiding-root.html`, plus all-phones deep notes (`NOTES.md`).

| page | contents |
|---|---|
| [getting-started.md](getting-started.md) | prerequisites from the repo's own manifests, install & first run, env-template variable names |
| [architecture.md](architecture.md) | repo layout (top levels), languages, entry points |
| [development.md](development.md) | run/build commands taken from the repo's manifests, editing notes |
| [phones.md](phones.md) | one-page collection of every covered phone (model, codename, chipset, unlock status, root partition) with links to its guide page and research section |

## Research library

Verified Dec 2026. Source-backed notes behind the guides — spec tables,
unlock/ROM/root sections, source URLs and honest **UNVERIFIED** flags are
kept intact in each file.

- [research/phones-realme-xiaomi.md](research/phones-realme-xiaomi.md) — verified phone data pack: Realme GT Neo 3 / C71 and 8 Xiaomi/POCO/Redmi devices (unlock, ROM/recovery, root partition, sources).
- [research/rooting-world-2026.md](research/rooting-world-2026.md) — bootloader unlocking and rooting worldwide in 2026: root tools, Play Integrity, per-brand status, recovery landscape.
- [research/hiding-root-2026.md](research/hiding-root-2026.md) — hiding root / passing integrity checks in 2026: DenyList, Zygisk layers, Play Integrity verdicts, risks (no keybox sourcing).
- [research/rom-recovery-links.md](research/rom-recovery-links.md) — verified official ROM and recovery download links per phone, with dead-link register and verification method.
- [research/github-sources.md](research/github-sources.md) — verified GitHub repositories for the guides (root cores, hiding/integrity, device trees, flashing utilities) plus explicit “no verified repo” list.
- [research/hyperos-sniper-notes.md](research/hyperos-sniper-notes.md) — HyperOsSniper notes: quota-timing helper explained from the repo; no device list exists in that repo.

Repository description: — · Languages: HTML · Default branch: `master`
