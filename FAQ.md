# FAQ

### Is this official LineageOS? Which device is it for?

No. It is an unofficial community port for the **HC600S** (the channel
catalogue name used by Sunpn / 讯鹏科技 for the same family is
**SP-HC600S**; see `DEVICE-IDENTITY.md` for sources and the limits of what
is known about the vendors). It is not an official LineageOS, Google,
MediaTek, Sunpn or Xlioniote product and is not endorsed by them.
LineageOS/Android names are used only to describe compatibility.

### Why are there no APK / .so / kernel / ROM / firmware images in the repos?

Because we do not own those files. The OEM helper APK, scanner libraries,
stock kernel/dtb/dtbo and the stock vendor partition remain the property
of their respective rights holders, and the kernel binary is GPL-2.0
without a public corresponding-source location that we could point to.
Excluding them from the repositories is how this project keeps its own
distribution limited to the code, tools and documentation it wrote. This
is a description of what the repositories contain, not a legal guarantee
of any kind — see `LICENSE-AND-NOTICE.txt` and `LICENSE-SCOPE.md`.
Everything missing can be extracted from **your own** device/firmware with
`android_device_hc_hc600s/extract-files.sh` and `extract-prebuilts.py`.

### Is there an OTA or periodic build I can install?

No. **OTA is not supported.** There is no update server or update path for
this port. The build uses test-keys, AVB/verity is disabled (`vbmeta`
flags 3), `super` has an added `system_ext_a` partition, and slot `b` is
not bootable. Do not use Settings → System update or the LineageOS
updater. To update, rebuild and reflash manually (see `FLASHING.md`).

### I don't have a stock device anymore; can I still build?

Yes, if you kept a stock dump (`boot_a.img`, `dtbo_a.img`, `super.img`)
or a stock firmware package. `extract-prebuilts.py` only needs
`boot_a.img` and `dtbo_a.img`; `extract-files.sh --from-stock-tree` can
read an extracted stock tree.

### Why is the helper APK re-signed in some write-ups? Is that distributed?

No. The bring-up used a locally modified `HelperConfig` default dex and a
dedicated signing key, but that modified APK is not published. The stock
APK from your own device works with the `seed-hckeyboard-prefs.sh` prefs
step. If you want baked-in defaults, modify and re-sign your own copy
locally.

### The scanner works but typed text doesn't appear in EditText. Why?

The stock helper only sends two broadcasts
(`android.scanservice.action.UPLOAD_BARCODE_DATA` with extra `barcode`, and
`com.hcpda.inputkeyboard` with `barcode + "\n"`) and plays a sound. No
receiver for `com.hcpda.inputkeyboard` was found on the device; business
apps or an IME register it dynamically. A small receiver/IME is left as
future work.

### Can I get the exact kernel source?

Not from public channels as of 2026-12-31. `kernel-research/README.md`
lists what was searched; `kernel-research/gpl-request-template.txt` is a
letter you can send to the supplier you obtained the device/firmware from
(GPLv2 requires the party distributing the kernel binary to make the
corresponding source available to recipients in the way the licence
describes). Until then the stock prebuilt kernel is extracted from your
own `boot_a.img`, and upgrades are limited by the frozen 4.19.127 kernel.

### Which LineageOS versions are feasible next?

See `analysis/phase6-later-los-versions.md`: GSI smoke tests first, then
source porting is most feasible for LOS 20 (Android 13), with keycode
289–292 reused as `VIDEO_APP_1..4` and VNDK 30/linkerconfig patches
needed. Those are research notes, not supported releases.

### exFAT TF card doesn't mount. Is that a port bug?

No. The stock kernel has no `CONFIG_EXFAT_FS` and the vendor tree has no
exFAT module. Format the card as FAT32/vfat inside Android; it mounts at
`/storage/<volume-id>`. exFAT would need kernel source or a userspace
`mount.exfat` + vold integration.

### Why does `fastboot flash system` fail in Lineage recovery?

In Lineage's recovery-in-boot image, fastbootd cannot see logical partitions
(`current-slot` empty, `Could not open partition`). Use bootloader fastboot
to flash the **physical** `super` partition (`fastboot flash super ...`), as
described in `FLASHING.md`. Stock-ramdisk fastbootd works for restoring
stock.

### What is the state of NFC, GNSS and telephony?

- NFC: `NfcNci` added; `com.android.nfc` runs, `mState=on`, NCI v32, HAL
  `android.hardware.nfc@1.2-service-st` talks NCI. Physical card tap was not
  confirmed (no antenna location found yet).
- GNSS: HAL/MNLD/`/dev/stpgps` start and emit NMEA; only indoor tests done
  (0 satellites after 45 s). Outdoor retest pending.
- SIM/RIL: a test SIM reads `LOADED` and LTE signal is measured, but it did
  not register (`OUT_OF_SERVICE`); calls/SMS/data/IMS (VoLTE) untested.
- WiFi/BT/audio/camera/touch/sensors/vibrator/display: working on the
  tested unit.
- TF card: FAT32/vfat only.
- The full per-subsystem status with evidence is in `TEST-MATRIX.md`.

### Why does the battery capacity not match the vendor sheet?

The fuel gauge on the test unit reports `charge_full ≈ 2,946,000 µAh`
(≈ 2.95 Ah), while the Sunpn 2023-V1 SP-HC600S sheet lists 3.7 V /
4000 mAh. The reading was not verified with external test equipment, and
the gauge's `charge_full_design` value is on a different 10× scale. Both
numbers are documented in `DEVICE-IDENTITY.md`; no single "official"
capacity is claimed here.

### Why do some pages call it HC600S and others SP-HC600S?

`HC600S` is what the device reports and what this project uses. Sunpn
(讯鹏科技) lists the same 4.0-inch MT6762 PDA family as `SP-HC600S`.
`DEVICE-IDENTITY.md` records the public sources and notes that the
business relationship between Sunpn and Xlioniote (信联智能) is not
documented in the sources we found, so we do not assert one.
