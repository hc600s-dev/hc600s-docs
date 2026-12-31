# HC600S LineageOS 18.1 — documentation (unofficial)

Sanitized engineering notes for the unofficial **HC600S LineageOS 18.1
port** (MediaTek MT6762V/WB / `k62v1_64_bsp`, Android 11 / SDK 30, A/B +
Virtual A/B, dynamic partitions).

> **Unofficial project.** Not affiliated with or endorsed by the LineageOS
> Foundation, Google, MediaTek, or 深圳市信联智能识别技术有限公司.

## Read first

- [`BUILDING.md`](BUILDING.md) — sync, device tree, extracting your own
  stock files, patching, building, packaging `super`.
- [`FLASHING.md`](FLASHING.md) — flashing, data wipe, rollback, red lines.
- [`FAQ.md`](FAQ.md) — why no binaries, status of each subsystem, kernel
  source question.
- [`runbook.md`](runbook.md) — full phase-by-phase runbook (Phase 0–6).

## Contents

| Path | What it covers |
|---|---|
| `analysis/phase1-super-and-partitions.md` | Stock `super` LP metadata, logical partitions, ext4 parameters, hashes |
| `analysis/phase1-ramdisk-boot.md` | `boot_a` header v2, ramdisk layout, fstab, init/rc, `ro.hardware` mismatch |
| `analysis/phase1-vendor-system-inventory.md` | Vendor HAL/VINTF/init/firmware inventory, custom hardware nodes (scanner, keys) |
| `analysis/phase2-gsi-smoke.md` | GSI smoke test (LineageOS 18.1 arm64 GSI), fastbootd notes, rollback |
| `analysis/phase3-build-and-boot.md` | First source build and boot; SELinux `genfscon fuseblk` root cause/fix |
| `analysis/phase4-scanner-keyboard-helper.md` | NLS-N1 scanner protocol, keycodes 289–292, helper APK/libs, sepolicy |
| `analysis/phase5-device-test.md` | Hardware test matrix; TF/exFAT, SIM/RIL, GNSS, NFC, SELinux denial notes |
| `analysis/phase5-build-super_new6.md` | `NfcNci` addition, final `super_new6` build/verify |
| `analysis/phase6-later-los-versions.md` | Feasibility of LOS 19.1/20/21/22/23; VNDK 30, HWC, keycode conflicts |
| `kernel-research/` | Kernel source search, stock config, candidate defconfigs (GPL-2.0), GPL request template |
| `SKELETON-NOTES.md` | aospdtgen 1.2.1 skeleton corrections table |
| `runbook.md` | Complete working runbook (same content as the original, sanitized) |

## Sanitization notes

This documentation was redacted before publication:

- Device serial → `<DEVICE_SERIAL>`; Wi-Fi SSIDs → `<WIFI_SSID>`;
  LAN IP → `<LAN_IP>`; TF card UUID/volume → `<TF_UUID>` / `<TF_VOLUME_ID>`;
  scanner module SN → `<SCANNER_SN>`; scanned barcodes → `<BARCODE_1>` /
  `<BARCODE_2>`; local machine paths → `<WORKDIR>`, `<BACKUP_DIR>`,
  `<GSI_DIR>`, `<TOOLS_DIR>`, `<WSL_DISTRO_DIR>`.
- Raw `logs/`, full-device/partition backups, stock APKs/SOs, `super*.img`
  images and `prebuilts/` binaries are **not** published: they contain
  device-unique identifiers, personal data, or OEM copyright/GPL material.
  Any `logs/...` or `08-backups/...` path mentioned below is a private local
  artifact, not part of this repository.
- Paths like `06-projects/hc600s-lineage/...` refer to the original author's
  workspace. Public mapping: `analysis/` → `analysis/`, `kernel-research/` →
  `kernel-research/`, `tools/` → the `hc600s-tools` repo, `device-tree/` →
  the `android_device_hc_hc600s` repo, `device-tree-skeleton/` → only
  `SKELETON-NOTES.md` + `proprietary-files.txt` are public.

## License

- Text/documentation in this repository: **CC-BY-4.0** (see `LICENSE`).
- Code snippets embedded in the documentation: **Apache-2.0**.
- `kernel-research/hc600s-config-4.19.127.txt`,
  `kernel-research/oppo-k62v1_64_bsp_defconfig.txt` and
  `kernel-research/jami-k62v1_64_bsp_defconfig.txt`:
  **GPL-2.0-only** (Linux kernel derived works; sources credited in
  `kernel-research/README.md`). Full text: `LICENSES/GPL-2.0-only.txt`.
- `LICENSES/Apache-2.0.txt` contains the Apache-2.0 text for code snippets.

No OEM binaries are distributed here.
