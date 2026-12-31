# Flashing HC600S (LineageOS 18.1 unofficial)

**This can brick your device. Read everything, keep a full stock backup, and
accept the risk.** These instructions were verified on one HC600S with an
unlocked bootloader, active slot `a`, stock `vendor_a` untouched, and
`vbmeta_a` / `vbmeta_system_a` set to empty vbmeta `flags 3`.

> Unofficial instructions. Not affiliated with LineageOS, Google, MediaTek,
> or the HC600S vendor. No warranty.

## Preconditions (check first)

- [ ] Bootloader unlocked (`fastboot getvar unlocked` → `yes`,
      `verifiedbootstate=orange`).
- [ ] Active slot is `a` (`fastboot getvar current-slot` → `a`). Slot `b`
      is **not bootable** (only an empty 64.9 MiB `system_b`; no
      `vendor_b`/`product_b`).
- [ ] You have your own full stock backup (`super`/`boot_a`/`dtbo_a`/
      `vbmeta*` at minimum) stored **off-device**, and you know how to
      restore it.
- [ ] You have built `super` (`hc600s-<name>_sparse.img`), and `boot.img`
      padded to 33,554,432 B if you flash a new boot.
- [ ] Stock `vendor_a` stays inside your `super` image (`make-super-wsl.sh`
      takes it via `VENDOR_RAW`).

## Understand the state

- The bootloader is unlocked; `verifiedbootstate=orange`.
- AVB is disabled for the modified logical partitions by writing an empty
  vbmeta (`avbtool make_vbmeta_image --flags 3 --padding_size 8388608`) to
  `vbmeta_a` and `vbmeta_system_a`. `vbmeta_vendor_a` is left stock.
- `vendor_a` (304,119,808 B, VNDK 30) is stock; LineageOS only replaces
  `boot`, `system`, `product`, `system_ext` (the latter three inside `super`).
- LineageOS recovery's embedded **fastbootd cannot see logical partitions**.
  Use **bootloader fastboot** (`is-userspace: no`) to flash the physical
  `super` partition instead. Do not use `fastboot reboot fastboot` to flash
  `system`/`product`.

## Step 1 — disable stock verification (first transition only)

Skip if `vbmeta_a` and `vbmeta_system_a` already contain empty flags-3
vbmeta (e.g. coming from a previous GSI/Lineage installation).

```bash
# Generate an 8 MiB empty vbmeta with verity + verification disabled
avbtool make_vbmeta_image --flags 3 --padding_size 8388608 --output vbmeta_disabled.img
# (avbtool comes from an AOSP tree: out/host/linux-x86/bin/avbtool or external/avb/avbtool.py)

adb reboot bootloader
fastboot devices
fastboot flash vbmeta_a vbmeta_disabled.img
fastboot flash vbmeta_system_a vbmeta_disabled.img
# NEVER touch vbmeta_vendor_a
```

## Step 2 — flash `boot` (if using a new boot image)

```bash
# boot.img from the build is raw and shorter than the partition; pad with zeros
cp out/target/product/hc600s/boot.img boot_padded.img
truncate -s 33554432 boot_padded.img
fastboot flash boot_a boot_padded.img
```

If you are only updating system/product/system_ext and already run a
compatible LineageOS boot, `boot_a` can stay as is.

## Step 3 — flash `super` (the actual ROM)

```bash
# still in bootloader fastboot (is-userspace: no)
fastboot flash super /path/to/hc600s_sparse.img
# ~90 s; fastboot splits sparse chunks automatically
```

## Step 4 — wipe data (first install / when encryption is incompatible)

Switching between stock, GSI and this port requires clearing
userdata/metadata because `/data` uses FBE v2 + metadata encryption:

```bash
fastboot -w
# or: fastboot erase userdata; fastboot erase metadata
```

## Step 5 — reboot

```bash
fastboot reboot
```

First boot takes roughly a minute. Check with:

```bash
adb shell getprop sys.boot_completed       # 1
adb shell getprop ro.lineage.version       # 18.1-...-UNOFFICIAL-hc600s
adb shell getprop ro.boot.verifiedbootstate # orange
adb shell getenforce                       # Enforcing
```

If you cannot get past boot: boot to fastboot (volume key combination) and
roll back with Step 7. Do not randomly flash other partitions to "fix" it.

## Step 6 — enable the scanner helper on a fresh `/data`

On a userdebug build with `adb root`:

```bash
bash /path/to/hc600s-tools/seed-hckeyboard-prefs.sh
# reboot or restart the helper; physical scan key should emit
# android.scanservice.action.UPLOAD_BARCODE_DATA with extra "barcode"
```

## Step 7 — rollback to stock Android 11

Have your own stock images ready (`super.img` or `system_a.img`/`boot_a.img`/
`dtbo_a.img`/`vbmeta_a.img`/`vbmeta_system_a.img`). Two options:

**Option A — restore the whole stock `super` (simplest if you have a raw or
sparse stock `super.img`):**

```bash
adb reboot bootloader
fastboot flash super /path/to/stock/super.img
fastboot flash boot_a /path/to/stock/boot_a.img
fastboot flash vbmeta_a /path/to/stock/vbmeta_a.img
fastboot flash vbmeta_system_a /path/to/stock/vbmeta_system_a.img
fastboot -w
fastboot reboot
```

**Option B — restore only the logical system (from the GSI rollback notes):**

```bash
adb reboot bootloader
fastboot reboot fastboot      # stock ramdisk fastbootd does see logical partitions
fastboot flash system /path/to/stock/system_a.img
fastboot resize-logical-partition system_a 1316200448
fastboot flash vbmeta_a /path/to/stock/vbmeta_a.img
fastboot flash vbmeta_system_a /path/to/stock/vbmeta_system_a.img
fastboot -w
fastboot reboot
```

Stock `system_a.img` from the reference dump is 1,316,200,448 B, SHA-256
`1b1e8aca57df9648b4f102aa55cf295fe971468c933492ad68e66459f2966112`.
After rollback, `bootloader` stays unlocked (`orange`) — that is irreversible
without the stock boot partition state; stock functionality otherwise
returns.

## Red lines (do not do)

- **Do not flash**: `preloader_a/b` (`mmcblk0boot0/1`), `lk_a/b`, `tee_a/b`,
  `md1img_a/b`, `nvram`, `nvdata`, `persist`, `proinfo`, `expdb`, `sec1`,
  `otp`, `frp`, `seccfg`, `nvcfg`, `protect1/2`, `para`, `boot_para`, `logo`.
  Some of these hold per-device keys/calibration; losing them is permanent.
- Do not `dd` the whole `/dev/block/mmcblk0` device.
- Do not use a SP Flash Tool `scatter.txt` with "select all / format all" —
  the reference scatter file is unverified for this device.
- Do not touch `vendor_a` / `vbmeta_vendor_a` in the "keep stock vendor"
  route.
- Do not rely on slot `b`.
- Do not flash OEM binaries you did not obtain from your own device/firmware
  (and do not redistribute them).
- Lineage recovery's fastbootd does not list logical partitions; use
  bootloader fastboot `flash super` as above.
