# HC600S LineageOS 18.1 — documentation (unofficial)

Sanitized engineering notes and build/flash/test guides for the unofficial
**LineageOS 18.1 port to the HC600S** (also listed by Sunpn / 讯鹏科技 as
**SP-HC600S**; MT6762V/WB, Android 11 / SDK 30, A/B + Virtual A/B,
dynamic partitions). See [`DEVICE-IDENTITY.md`](DEVICE-IDENTITY.md) for
the naming evidence and verified hardware specifications.

> Independent community project. Not an official LineageOS, Google,
> MediaTek, Sunpn or Xlioniote product; no endorsement is claimed. Names
> are used only for identification. Flashing can brick a device; no
> warranty is given.

## Status at a glance

- LineageOS 18.1 boots on the tested unit:
  `18.1-20261231-UNOFFICIAL-hc600s` (`super_new6`), SELinux Enforcing,
  stock `vendor_a` preserved.
- Working: display, touch, keys, barcode scanner (NLS-N1 via
  `HCKeyboardHelper` broadcasts), Wi-Fi, Bluetooth, audio, rear camera,
  accelerometer, vibrator, encryption, NFC NCI stack, FAT32 TF card.
- Partial / not verified: NFC physical card tap, GNSS outdoors, SIM
  registration and calls/SMS/data/VoLTE, front camera, on-screen scanner
  text injection. exFAT is not supported by the stock kernel.
- **OTA is not supported.** Updates require rebuilding/reflashing with
  bootloader fastboot; see [`FLASHING.md`](FLASHING.md).
- Full status table with evidence: [`TEST-MATRIX.md`](TEST-MATRIX.md).
- **No prebuilt ROM/firmware images are distributed here** — build from
  your own stock files (`BUILDING.md`).

## Repositories and downloads

| Repository | What it is |
|---|---|
| [hc600s-dev](https://github.com/hc600s-dev) | Project organization (all repos) |
| [`android_device_hc_hc600s`](https://github.com/hc600s-dev/android_device_hc_hc600s) | Device tree `device/hc/hc600s` (no OEM binaries) |
| [`hc600s-tools`](https://github.com/hc600s-dev/hc600s-tools) | `extract_super.py`, build/package scripts, scanner-key patch, `check-release.py`, `gpsprobe/` |
| [`hc600s-docs`](https://github.com/hc600s-dev/hc600s-docs) | This documentation repository |
| [Release v1.0.1](https://github.com/hc600s-dev/android_device_hc_hc600s/releases/tag/v1.0.1) | Source archive (`hc600s-v1.0.1-source.tar.gz`) + `SHA256SUMS` |
| [123pan mirror](https://1644411.share.123pan.cn/123pan/7bLA-ljDa3) | Same open-source snapshot and docs (no binaries) |

## Build and flash in short

```bash
# 1. sync LineageOS 18.1, place device tree at device/hc/hc600s
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-18.1
repo sync -c --no-clone-bundle --no-tags -j"$(nproc)"
git clone https://github.com/hc600s-dev/android_device_hc_hc600s device/hc/hc600s

# 2. extract OEM files from YOUR OWN stock device / firmware
cd device/hc/hc600s
python3 extract-prebuilts.py --boot /path/to/stock/boot_a.img --dtbo /path/to/stock/dtbo_a.img
./extract-files.sh --from-stock-tree /path/to/extracted-stock-tree   # or --adb on stock

# 3. apply the scanner keycode/broadcast patch, build, package super
cd ~/android/lineage
git apply /path/to/hc600s-tools/patches/0001-hc600s-scan-keycodes-and-broadcast.patch
LINEAGE_DIR=~/android/lineage bash /path/to/hc600s-tools/build-lineage-wsl.sh
VENDOR_RAW=/path/to/stock/vendor_a.img bash /path/to/hc600s-tools/make-super-wsl.sh hc600s

# 4. flash from BOOTLOADER fastboot (not fastbootd, not Lineage recovery)
fastboot flash vbmeta_a vbmeta_disabled.img
fastboot flash vbmeta_system_a vbmeta_disabled.img
fastboot flash boot_a boot_padded.img
fastboot flash super ~/hc600s-scan/hc600s_sparse.img
fastboot -w && fastboot reboot
```

Details, caveats and rollback: [`BUILDING.md`](BUILDING.md),
[`FLASHING.md`](FLASHING.md), [`FAQ.md`](FAQ.md).

## Read first

- [`DEVICE-IDENTITY.md`](DEVICE-IDENTITY.md) — HC600S / SP-HC600S naming,
  vendor sources, verified hardware specs (battery discrepancy included).
- [`TEST-MATRIX.md`](TEST-MATRIX.md) — per-subsystem test results, open
  items, OTA status.
- [`BUILDING.md`](BUILDING.md) — sync, device tree, extracting your own
  stock files, patching, building, packaging `super`.
- [`FLASHING.md`](FLASHING.md) — preconditions, flashing, data wipe,
  rollback boundaries, red lines; **OTA not supported**.
- [`FAQ.md`](FAQ.md) — why no binaries, status, OTA, kernel source.
- [`runbook.md`](runbook.md) — full phase-by-phase engineering runbook
  (Phase 0–6).

## Contents

| Path | What it covers |
|---|---|
| `DEVICE-IDENTITY.md` | Naming (HC600S / SP-HC600S), vendor sources, verified hardware table |
| `TEST-MATRIX.md` | Hardware test matrix, partial/not-verified items, OTA/update status |
| `BUILDING.md` | Step-by-step build and `super` packaging |
| `FLASHING.md` | Flashing, data wipe, rollback and red lines |
| `FAQ.md` | Common questions and limits |
| `LICENSE-SCOPE.md` | Per-path licence boundaries |
| `analysis/phase1-super-and-partitions.md` | Stock `super` LP metadata, logical partitions, ext4 parameters, hashes |
| `analysis/phase1-ramdisk-boot.md` | `boot_a` header v2, ramdisk layout, fstab, init/rc, `ro.hardware` mismatch |
| `analysis/phase1-vendor-system-inventory.md` | Vendor HAL/VINTF/init/firmware inventory, custom hardware nodes |
| `analysis/phase2-gsi-smoke.md` | GSI smoke test, fastbootd notes, rollback |
| `analysis/phase3-build-and-boot.md` | First source build and boot; SELinux `genfscon fuseblk` fix |
| `analysis/phase4-scanner-keyboard-helper.md` | NLS-N1 scanner protocol, keycodes 289–292, helper APK/libs, sepolicy |
| `analysis/phase5-device-test.md` | Hardware tests; TF/exFAT, SIM/RIL, GNSS, NFC, SELinux notes |
| `analysis/phase5-build-super_new6.md` | `NfcNci` addition, final `super_new6` build/verify |
| `analysis/phase6-later-los-versions.md` | Feasibility of LOS 19.1/20/21/22/23 (research only) |
| `kernel-research/` | Kernel source search, stock config, candidate defconfigs (GPL-2.0), GPL request template |
| `SKELETON-NOTES.md` | aospdtgen 1.2.1 skeleton corrections table |
| `runbook.md` | Complete working runbook (sanitized) |

## Sanitization and what is not published

This documentation was redacted before publication:

- Device serial → `<DEVICE_SERIAL>`; Wi-Fi SSIDs → `<WIFI_SSID>`;
  LAN IP → `<LAN_IP>`; WSL host proxy IP → `<WSL_HOST_IP>`;
  TF card UUID/volume → `<TF_UUID>` / `<TF_VOLUME_ID>`;
  scanner module SN → `<SCANNER_SN>`; scanned barcodes → `<BARCODE_1>` /
  `<BARCODE_2>`; local machine paths → `<WORKDIR>`, `<BACKUP_DIR>`,
  `<GSI_DIR>`, `<TOOLS_DIR>`, `<WSL_DISTRO_DIR>`.
- Raw `logs/`, full-device/partition backups, stock APKs/SOs, `super*.img`
  images and `prebuilts/` binaries are **not** published. Any `logs/...`
  or `08-backups/...` path mentioned in documents is a private local
  artifact, not part of this repository.
- Paths like `06-projects/hc600s-lineage/...` refer to the original
  author's workspace. Public mapping: `analysis/` → `analysis/`,
  `kernel-research/` → `kernel-research/`, `tools/` → the `hc600s-tools`
  repo, `device-tree/` → the `android_device_hc_hc600s` repo.

Do not paste device identifiers, full logs or backups into issues.

## License

See [`LICENSE-SCOPE.md`](LICENSE-SCOPE.md) for the full table.

- Original documentation in this repository: **CC-BY-4.0** (`LICENSE`).
- Code snippets embedded in the documentation: **Apache-2.0**.
- `kernel-research/hc600s-config-4.19.127.txt`,
  `kernel-research/oppo-k62v1_64_bsp_defconfig.txt` and
  `kernel-research/jami-k62v1_64_bsp_defconfig.txt`:
  **GPL-2.0-only** (Linux-kernel-derived; sources credited in
  `kernel-research/README.md`). Full text: `LICENSES/GPL-2.0-only.txt`.
- `LICENSES/Apache-2.0.txt` contains the Apache-2.0 text for code snippets.

No OEM binaries are distributed here.
