# Flashing HC600S (LineageOS 18.1 unofficial)

**This can brick your device, and it permanently wipes data. Read all of
this first, keep a full stock backup off-device, and accept the risk.**

These instructions were verified on one HC600S (Sunpn catalogue name
SP-HC600S; see `DEVICE-IDENTITY.md`) with:

- unlocked bootloader, active slot `a` (slot `b` is not bootable),
- `vbmeta_a` / `vbmeta_system_a` replaced by empty vbmeta `flags 3`,
- stock `vendor_a` (304,119,808 B) left untouched and packed into `super`,
- build `18.1-20261231-UNOFFICIAL-hc600s` / `super_new6`.

> Independent community project. Not an official LineageOS, Google,
> MediaTek, Sunpn or Xlioniote product; no warranty is given and the
> project is not responsible for damage to your device (see the licences).
> No prebuilt ROM image is distributed by this project: build your own
> `super`, as described in `BUILDING.md`.

## Status you must know before flashing

| Topic | Status |
|---|---|
| **OTA / system updates** | **Not supported.** There is no OTA server and no updater path. Do not use Settings → System → System update or the LineageOS updater. The build uses test-keys, AVB/verity is disabled (`flags 3`), the `super` layout adds `system_ext_a`, and slot `b` cannot boot. An update means rebuilding and reflashing manually. |
| **Slot b / seamless fallback** | Not usable. Only slot `a` is active; `vendor_b` / `product_b` do not exist. Do not pass `--slot b` and do not expect a failed `super` to fall back. |
| **Lineage recovery fastbootd** | Cannot see logical partitions (`current-slot` empty, `Could not open partition`). Use **bootloader fastboot** (`is-userspace: no`) to flash the physical `super` partition, as shown below. |
| **Data** | First install, switching to/from stock or a GSI, and any encryption change require wiping `userdata` (FBE v2 + metadata encryption). Back up first. |
| **Tested hardware** | One 2023 Android 11 unit only. See `TEST-MATRIX.md` before assuming a feature works (NFC card tap, GNSS outdoors, calls/SMS/data/VoLTE are not verified). |

## Preconditions (check every box)

- [ ] Bootloader unlocked (`fastboot getvar unlocked` → `yes`,
      `ro.boot.verifiedbootstate` → `orange`).
- [ ] Active slot is `a` (`fastboot getvar current-slot` → `a`).
- [ ] You have your **own full stock backup** stored off-device:
      at least `super.img` (or the logical `system_a` / `vendor_a` /
      `product_a` images), `boot_a.img`, `dtbo_a.img`, `vbmeta_a.img`,
      `vbmeta_system_a.img`, `vbmeta_vendor_a.img`, and ideally the full
      partition dump. You know how to restore it.
- [ ] You built `super` yourself (`hc600s-<name>_sparse.img`) with
      `make-super-wsl.sh`, using stock `vendor_a` from your own backup.
      Do **not** download or share `super` images containing OEM binaries.
- [ ] You built `boot.img` and padded it to 33,554,432 B if you are
      flashing a new boot image.
- [ ] Your device matches the tested firmware / hardware revision
      (`DEVICE-IDENTITY.md`), or you accept being the first to test yours.

## What this port changes

- `vendor_a` stays stock (VNDK 30). LineageOS replaces `boot` and the
  logical `system_a`, `product_a`, and adds `system_ext_a` (all inside
  `super`).
- Because those images are not signed with the stock keys, an empty
  vbmeta with verity and verification disabled is written to `vbmeta_a`
  and `vbmeta_system_a`:
  `avbtool make_vbmeta_image --flags 3 --padding_size 8388608 --output vbmeta_disabled.img`.
- `vbmeta_vendor_a` is left stock. `preloader`, `lk`, `tee`, `md1img`,
  and the per-device partitions are never touched.

## Step 1 — disable stock verification (first transition only)

Skip this step only if you already run a GSI/Lineage build and
`vbmeta_a` + `vbmeta_system_a` already hold empty `flags 3` vbmeta.

```bash
# Generate an 8 MiB empty vbmeta with verity + verification disabled
avbtool make_vbmeta_image --flags 3 --padding_size 8388608 --output vbmeta_disabled.img

adb reboot bootloader
fastboot devices                  # must list the device in bootloader mode
fastboot flash vbmeta_a vbmeta_disabled.img
fastboot flash vbmeta_system_a vbmeta_disabled.img
# NEVER flash vbmeta_vendor_a
```

## Step 2 — flash `boot` (only if using a new boot image)

```bash
# boot.img from the build is raw and shorter than the partition: pad with zeros
cp out/target/product/hc600s/boot.img boot_padded.img
truncate -s 33554432 boot_padded.img
fastboot flash boot_a boot_padded.img
```

If you already run a compatible LineageOS boot (for example you are only
updating `super`), `boot_a` can stay as is.

## Step 3 — flash `super` (the ROM itself)

Still in **bootloader fastboot** (`fastboot getvar is-userspace` →
`no` on this device; the stock bootloader fastboot, not `fastboot reboot fastboot`):

```bash
fastboot flash super /path/to/hc600s_sparse.img
# 15 sparse chunks, about 90 s on the test unit
```

If you are in fastbootd (`is-userspace: yes`) or Lineage recovery, reboot
to the bootloader first: `fastboot reboot bootloader` (or `adb reboot
bootloader`). Do not try `fastboot flash system/product` from Lineage
recovery.

## Step 4 — wipe data (first install / incompatible encryption)

```bash
fastboot -w
# or: fastboot erase userdata; fastboot erase metadata
```

Switching between stock, GSI and this port without wiping `/data` will
not boot. Between two of your own Lineage builds with the same vendor it
may work without wiping, but back up first; there is no supported
migration path or OTA.

## Step 5 — reboot and check

```bash
fastboot reboot
```

First boot takes roughly a minute. Then:

```bash
adb shell getprop sys.boot_completed                 # 1
adb shell getprop ro.lineage.version                 # 18.1-...-UNOFFICIAL-hc600s
adb shell getprop ro.boot.verifiedbootstate          # orange
adb shell getenforce                                 # Enforcing
```

If it does not boot, go back to bootloader fastboot (volume-key
combination) and restore your stock backup (Step 7). Do not randomly
flash other partitions to "fix" it.

## Step 6 — enable the scanner helper on a fresh `/data`

On a userdebug build with `adb root` (the stock helper needs its prefs
seeded after a data wipe):

```bash
bash /path/to/hc600s-tools/seed-hckeyboard-prefs.sh
# reboot or restart the helper; the physical scan key should emit
# android.scanservice.action.UPLOAD_BARCODE_DATA with extra "barcode"
```

## Step 7 — rollback to stock Android 11

Rollback is possible **only if you kept your own stock images**. This
project does not distribute stock firmware.

**Option A — restore the whole stock `super` (if you have a raw/sparse
stock `super.img`; simplest):**

```bash
adb reboot bootloader
fastboot flash super /path/to/stock/super.img
fastboot flash boot_a /path/to/stock/boot_a.img
fastboot flash dtbo_a /path/to/stock/dtbo_a.img
fastboot flash vbmeta_a /path/to/stock/vbmeta_a.img
fastboot flash vbmeta_system_a /path/to/stock/vbmeta_system_a.img
fastboot -w
fastboot reboot
```

**Option B — restore only the logical system via stock fastbootd (if the
stock ramdisk is currently in `boot_a`):**

```bash
adb reboot bootloader
fastboot reboot fastboot          # stock ramdisk fastbootd sees logical partitions
fastboot flash system /path/to/stock/system_a.img
fastboot resize-logical-partition system_a 1316200448
fastboot flash vbmeta_a /path/to/stock/vbmeta_a.img
fastboot flash vbmeta_system_a /path/to/stock/vbmeta_system_a.img
fastboot -w
fastboot reboot
```

Reference stock `system_a.img`: 1,316,200,448 B, SHA-256
`1b1e8aca57df9648b4f102aa55cf295fe971468c933492ad68e66459f2966112`
(other stock partition hashes are in `analysis/phase1-super-and-partitions.md`).
If your `boot_a` currently holds the Lineage recovery-as-boot image,
Option B's fastbootd will not see logical partitions — use Option A
(bootloader fastboot `flash super`) instead.

### Rollback boundaries

- **Data wiped during flash is gone.** Rolling back does not restore it;
  restore from your own backup if you have one.
- **Bootloader unlock cannot be undone by this procedure.** It stays
  unlocked (`verifiedbootstate=orange`, `flash.locked=0`). Re-locking is
  not documented or supported here; do not attempt `fastboot flashing lock`
  — a mis-locked device can refuse to boot.
- **Rollback restores stock functionality only from your own stock
  images.** `vendor_a`, `vbmeta_vendor_a`, `dtbo_a`, `preloader`, `lk`,
  `tee`, `md1img`, `nvram`, `nvdata`, `persist`, `proinfo`, `expdb`,
  `sec1`, `otp`, `frp`, `seccfg` are not touched by the Lineage flash,
  so they remain stock — provided you never flashed them yourself.
- **No OTA downgrade path.** There is no stock OTA, and any later stock
  update has to come from the vendor's firmware package for your exact
  revision.
- **Slot b stays unbootable**; slot a remains the only slot.
- If a rollback still fails to boot, stop and restore the full raw
  partition dump, not random partitions.

## Red lines (do not do)

- **Do not flash**: `preloader_a/b` (`mmcblk0boot0/1`), `lk_a/b`, `tee_a/b`,
  `md1img_a/b`, `nvram`, `nvdata`, `persist`, `proinfo`, `expdb`, `sec1`,
  `otp`, `frp`, `seccfg`, `nvcfg`, `protect1/2`, `para`, `boot_para`, `logo`.
  Some hold per-device keys/calibration; losing them can be permanent.
- Do not `dd` the whole `/dev/block/mmcblk0` device.
- Do not use an SP Flash Tool `scatter.txt` with "select all / format all"
  — the reference scatter file is unverified for this device.
- Do not touch `vendor_a` or `vbmeta_vendor_a` on the keep-stock-vendor
  route.
- Do not rely on slot `b`.
- Do not flash OEM binaries you did not obtain from your own device or
  firmware, and do not redistribute them.
- Do not try Lineage recovery's fastbootd for `system`/`product`; use
  bootloader fastboot `flash super`.
- Do not use any OTA / system-update function on this build.

## Related documents

- `DEVICE-IDENTITY.md` — naming, vendor evidence, verified hardware specs
- `TEST-MATRIX.md` — what was tested and what is unverified
- `BUILDING.md` — sync, extract, build, package `super`
- `FAQ.md` — common questions (OTA, recovery, exFAT, SELinux, kernel source)
