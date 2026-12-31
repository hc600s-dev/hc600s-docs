# Building LineageOS 18.1 for HC600S (SP-HC600S)

Target: **LineageOS 18.1** (`lineage-18.1`, Android 11 / SDK 30), keeping the
stock `vendor_a` partition, building `boot` (recovery-as-boot) + `system` +
`product` + `system_ext`, packed into a sparse `super` image.

Naming note: the device reports `HC600S`; Sunpn (讯鹏科技) lists the same
4.0-inch MT6762 family as `SP-HC600S`. See `DEVICE-IDENTITY.md`. Tested
scope and open items are in `TEST-MATRIX.md`. The result is an unofficial
build with **no OTA support** (see `FLASHING.md`).

You need three public repositories:

- `android_device_hc_hc600s` → `device/hc/hc600s`
- `hc600s-tools` → helper scripts + framework patch
- `hc600s-docs` → this document

Plus **your own** copies of the stock `boot_a.img` / `dtbo_a.img` / `super.img`
(or a stock device) to extract the files that are deliberately not published.

## 1. Host requirements

- Linux or WSL2 (Ubuntu 20.04+). The source tree must live on an ext4
  filesystem (not on `/mnt/c` or `/mnt/d`).
- `repo`, `git`, `git-lfs`, and the
  [LineageOS 18.1 build dependencies](https://wiki.lineageos.org/devices/#manually-building-a-rom).
- Disk: ~350–400 GB free; RAM: 16 GB+ recommended (8 GB + 8 GB swap worked
  in bring-up); `-j4`…`-j12` depending on core count.

## 2. Sync LineageOS 18.1

```bash
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-18.1
repo sync -c --no-clone-bundle --no-tags -j"$(nproc)"
```

Notes from bring-up:

- Install `git-lfs` (`apt install git-lfs`) if the webview prebuilt LFS
  objects are not fetched.
- If `android.googlesource.com` resets prebuilt downloads, point
  `mka`/repo to a mirror (Tsinghua AOSP mirror was used successfully for
  `misc`, `sdk`, `clang/host/linux-x86`).
- If `tune2fs`/`e2fsprogs` complains about `/etc/mtab`, run
  `ln -sf /proc/self/mounts /etc/mtab`.

## 3. Add the device tree and tools

```bash
# inside ~/android/lineage
mkdir -p device/hc/hc600s
cp -a /path/to/android_device_hc_hc600s/. device/hc/hc600s/
# keep hc600s-tools outside the tree, e.g. ~/hc600s-tools
```

Copy the patch somewhere accessible; do **not** commit extracted vendor files.

## 4. Extract files from your own stock firmware/device

### 4.1 Kernel / dtb / dtbo (from your own stock `boot_a.img` / `dtbo_a.img`)

```bash
cd device/hc/hc600s
python3 extract-prebuilts.py \
  --boot /path/to/stock/boot_a.img \
  --dtbo /path/to/stock/dtbo_a.img
```

This writes `prebuilts/kernel` (10,961,200 B), `prebuilts/dtb.img`
(108,253 B), `prebuilts/dtbo.img` (8,388,608 B) and prints their SHA-256.
Expected stock hashes are in `prebuilts/README.md`; all three should say
`matches stock hash`.

### 4.2 OEM helper APK and scanner libs (from your own stock device/tree)

```bash
cd device/hc/hc600s

# Option A: stock HC600S connected over adb (USB debugging enabled)
./extract-files.sh --adb

# Option B: an extracted stock system tree (e.g. debugfs rdump of system_a.img)
./extract-files.sh --from-stock-tree /path/to/stock-tree
```

This populates:

- `prebuilt/HCKeyboardHelper/HCKeyboardHelper.apk` (stock
  `com.hc.hckeyboardhelper` v2.3.5, `/system/preload/app/keyboard.apk`)
- `prebuilt/NlscanLibs/libNlscanHostDecodeJni.so`, `libNlscanCamera.so`,
  `libNlscanCameraJava.so`

All of these are git-ignored. Use a **stock** device or dump if you want the
pristine stock APK (the LineageOS port carries a re-signed APK).

> The stock helper enables itself on a fresh `/data` only if its prefs are
> seeded (or if you build with a modified/re-signed helper). After first
> boot, run `hc600s-tools/seed-hckeyboard-prefs.sh` (needs `adb root`,
> userdebug build) to enable the scanner helper.

### 4.3 Stock vendor partition (needed only when packaging `super`)

You need `vendor_a.img` (raw ext4, 304,119,808 B) from your own stock
`super.img`:

```bash
python3 /path/to/hc600s-tools/extract_super.py /path/to/stock/super.img \
  --out /path/to/stock-dump/super --only vendor_a
# -> /path/to/stock-dump/super/vendor_a.img
```

If your stock image is sparse, convert it first with `simg2img`.

## 5. Apply the scanner keycode/broadcast patch

The stock keyboard helper listens for keycodes 289–292 and broadcasts. Apply
the patch from the **root** of the LineageOS tree:

```bash
cd ~/android/lineage
git apply --check /path/to/hc600s-tools/patches/0001-hc600s-scan-keycodes-and-broadcast.patch
git apply /path/to/hc600s-tools/patches/0001-hc600s-scan-keycodes-and-broadcast.patch
# or: patch -p1 < /path/to/hc600s-tools/patches/0001-hc600s-scan-keycodes-and-broadcast.patch
```

It touches `frameworks/native/include/android/keycodes.h`,
`frameworks/native/include/input/InputEventLabels.h`,
`frameworks/base/core/java/android/view/KeyEvent.java`, and
`frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java`.

## 6. Build

```bash
cd ~/android/lineage
export LC_ALL=C
source build/envsetup.sh
lunch lineage_hc600s-userdebug
mka -j"$(nproc)" bootimage
mka -j"$(nproc)" systemimage productimage systemextimage
```

Or with the helper: `LINEAGE_DIR=~/android/lineage JOBS=12 bash ~/hc600s-tools/build-lineage-wsl.sh`.

Outputs in `out/target/product/hc600s/`:

- `boot.img` — raw, **not** padded to the 33,554,432 B `boot_a` partition
  size; pad with zeros before flashing (`truncate -s 33554432 boot_padded.img`).
- `system.img`, `product.img`, `system_ext.img` — sparse ext4 images.

Bring-up reference values from the final build (`super_new6`): `boot.img`
19,441,664 B, `system.img` 990,666,996 B, `product.img` 447,246,484 B,
`system_ext.img` 194,728,012 B. See `analysis/phase5-build-super_new6.md`.
Exact sizes/hashes vary with source updates.

## 7. Package `super`

```bash
VENDOR_RAW=/path/to/stock-dump/super/vendor_a.img \
LINEAGE_DIR=~/android/lineage \
SUPER_WORK_DIR=~/hc600s-scan \
bash ~/hc600s-tools/make-super-wsl.sh hc600s
```

Result: `~/hc600s-scan/hc600s_sparse.img` (sparse 4 GiB `super`: metadata
64 KiB, 3 slots, virtual-A/B, groups `main_a`/`main_b` 4,292,870,144,
partitions `system_a`, stock `vendor_a`, `product_a`, `system_ext_a` all in
`main_a`).

`make-super-wsl.sh` runs `simg2img` on the three built images, checks that the
vendor raw image exists, and invokes `lpmake`; it prints sizes and the final
SHA-256. Verify with `extract_super.py --list` if you want (partition
offsets/hashes in `analysis/phase5-build-super_new6.md`).

## 8. Flash

Continue with [`FLASHING.md`](FLASHING.md). **Do not flash anything before
reading it** — especially the red lines and rollback section.
