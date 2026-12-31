# FAQ

### Why are there no APK / .so / kernel / ROM / firmware images in the repos?

Because we do not own the rights to redistribute them, and the vendor kernel
binary is GPL-2.0 without public corresponding source. Keeping them out means
no DMCA exposure, no GPL compliance problem and no platform-policy problem.
Everything missing can be extracted from **your own** device/firmware with
`android_device_hc_hc600s/extract-files.sh` and `extract-prebuilts.py`.

### I don't have a stock device anymore; can I still build?

Yes, if you kept a stock dump (`boot_a.img`, `dtbo_a.img`, `super.img`) or a
stock firmware package. `extract-prebuilts.py` only needs `boot_a.img` and
`dtbo_a.img`; `extract-files.sh --from-stock-tree` can read an extracted
stock tree.

### Why is the helper APK re-signed in some write-ups? Is that distributed?

No. The bring-up used a locally modified `HelperConfig` default dex and a
dedicated signing key, but that modified APK is not published. The stock APK
from your own device works with the `seed-hckeyboard-prefs.sh` prefs step.
If you want baked-in defaults, modify and re-sign your own copy locally.

### The scanner works but typed text doesn't appear in EditText. Why?

The stock helper only sends two broadcasts
(`android.scanservice.action.UPLOAD_BARCODE_DATA` with extra `barcode`, and
`com.hcpda.inputkeyboard` with `barcode + "\n"`) and plays a sound. No stock
receiver for `com.hcpda.inputkeyboard` was found; business apps or an IME
register it dynamically. A small receiver/IME is left as future work.

### Can I get the exact kernel source?

Not from public channels as of 2026-12-31. `kernel-research/README.md` lists
what was searched; `kernel-research/gpl-request-template.txt` is a letter you
can send to the vendor (GPLv2 requires them to provide source to recipients
of the binary). Until then the stock prebuilt kernel is extracted from your
own `boot_a.img`, and upgrades are limited by the frozen 4.19.127 kernel.

### Which LineageOS versions are feasible next?

See `analysis/phase6-later-los-versions.md`: GSI smoke tests first, then
source porting is most feasible for LOS 20 (Android 13), with keycode 289–292
reused as `VIDEO_APP_1..4` and VNDK 30/linkerconfig patches needed.

### exFAT TF card doesn't mount. Is that a port bug?

No. The stock kernel has no `CONFIG_EXFAT_FS` and the vendor tree has no
exFAT module. Format the card as FAT32/vfat inside Android; it mounts at
`/storage/<volume-id>`. exFAT would need kernel source or a userspace
`mount.exfat` + vold integration.

### Why does `fastboot flash system` fail in Lineage recovery?

In Lineage's recovery-in-boot image, fastbootd cannot see logical partitions
(`current-slot` empty, `Could not open partition`). Use bootloader fastboot
to flash the **physical** `super` partition (`fastboot flash super ...`), as
described in `FLASHING.md`. Stock ramdisk fastbootd works for rollback.

### What is the state of NFC, GNSS and telephony?

- NFC: `NfcNci` added; `com.android.nfc` runs, `mState=on`, HAL
  `android.hardware.nfc@1.2-service-st` talks NCI. Physical card tap was not
  confirmed (no antenna location found yet).
- GNSS: HAL/MNLD/`/dev/stpgps` start and emit NMEA; only indoor tests done
  (0 satellites after 45 s). Outdoor retest pending.
- SIM/RIL: a test SIM reads `LOADED` and LTE signal is measured, but it did
  not register (`OUT_OF_SERVICE`); calls/SMS/data/IMS (VoLTE) untested.
- WiFi/BT/audio/camera/touch/sensors/vibrator/display: working.
- TF card: FAT32 only.

### Is this official LineageOS?

No. It is an unofficial community port, not affiliated with or endorsed by
LineageOS, Google, MediaTek or the HC600S vendor. LineageOS/Android names are
used only nominatively.
