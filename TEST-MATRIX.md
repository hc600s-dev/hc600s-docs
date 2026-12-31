# Hardware test matrix

This matrix records what was actually tested, on which build and hardware,
and what remains unverified. It is a report of test results, not a
compatibility guarantee: the port was brought up on **one** unit.

## Test scope

| Item | Value |
|---|---|
| Unit | HC600S (Sunpn catalogue name: SP-HC600S), stock 2023-07 firmware `PR1_V1.0_A_XL_HC600S_Z216_20230720` (Android 11 / SDK 30) |
| SoC / RAM / storage | MT6762V/WB, 2 GB RAM / 16 GB eMMC SKU; 480×800 4.0-inch display |
| Bootloader | unlocked (`ro.boot.flash.locked=0`, `verifiedbootstate=orange`) |
| Build under test | LineageOS 18.1 `18.1-20261231-UNOFFICIAL-hc600s`, `super_new6` (userdebug, test-keys), stock prebuilt kernel 4.19.127, stock `vendor_a` preserved |
| SELinux | Enforcing |
| Test dates | 2026-12-30 (bring-up) and 2026-12-31 (device tests) |
| Notes | Results apply only to this hardware revision and this build. Other SKUs (3+32 GB, 4+64 GB, other camera/NFC/scanner options, Android 12 revision) were **not** tested. |

Status legend:

- **Verified** — exercised on the device and observed working.
- **Partial** — some aspect works, another aspect is unverified or limited.
- **Not verified** — code/path exists but no successful test yet.
- **Not supported** — known not to work on this build (with reason).

## Matrix

| Subsystem | Status | What was observed | Notes / evidence |
|---|---|---|---|
| Boot / display | Verified | `sys.boot_completed=1`, Launcher3, 480×800 @ 230 dpi | `analysis/phase3-build-and-boot.md`, `analysis/phase5-build-super_new6.md` |
| Touch | Verified | `mtk-tpd` registered, touch and gestures work | user-confirmed 2026-12-31 |
| Physical keys | Verified | normal keys and scanner trigger keys work | user-confirmed; `analysis/phase4-scanner-keyboard-helper.md` |
| Barcode scanner (NLS-N1) | Partial | physical scan triggers (keycode 291, and 289) read codes via `HCKeyboardHelper`; helper plays a beep and sends `UPLOAD_BARCODE_DATA` (`barcode`) and `com.hcpda.inputkeyboard` (`barcode+"\n"`) | no on-screen injection: no receiver listens in this build; business apps or an IME must register. `analysis/phase5-device-test.md` §3.5 |
| Scanner trigger keys 289–292 | Verified | `input keyevent 289..292` start/stop N1 scan; physical 289/291 emit codes; no PTT/UHF key on this unit | `analysis/phase4-scanner-keyboard-helper.md`, `analysis/phase5-device-test.md` |
| Wi-Fi | Verified | 2.4/5 GHz scan, connected on 5 GHz, ping OK | `analysis/phase3-build-and-boot.md`, `analysis/phase5-device-test.md` |
| Bluetooth | Verified | enabled, state ON, address present; user-confirmed working | `analysis/phase5-device-test.md` |
| Audio | Verified | HIDL 6.0 audio HAL, audioserver, policy and soundfx load; playback works | user-confirmed 2026-12-31 |
| Camera | Partial | one back camera (`Facing: Back`) opens in Camera2/stock app; real photo taken | user-confirmed; no front camera device exposed; megapixel count not read over adb |
| Sensors | Verified | `ACCELEROMETER` (MTK) reports data; it is the only sensor (same as stock) | `analysis/phase5-device-test.md` |
| Vibrator | Verified | vibration waveform recorded | `analysis/phase5-device-test.md` |
| NFC (NCI stack) | Partial | `com.android.nfc` installed and running; `service list` shows `nfc: INfcAdapter`, `dumpsys nfc` `mState=on`, NCI v32, HAL `android.hardware.nfc@1.2-service-st` exchanges NCI traffic | **physical card tap not verified**: no reaction found around the body with a card; antenna location or a known 13.56 MHz card still needs a retest |
| TF card | Partial | vfat/FAT32 card (64 GB class, 58 GB usable) mounts at `/storage/<VOLUME_ID>` and reads/writes | exFAT is **Not supported**: stock kernel has `CONFIG_FAT_FS/VFAT_FS` but no `CONFIG_EXFAT_FS` and no `mount.exfat` — same as stock |
| Encryption / `/data` | Verified | FBE v2 + metadata encryption mounted; `/data`, `/metadata` OK | `analysis/phase5-device-test.md` |
| SIM / RIL | Partial | test SIM reads `LOADED`; modem AT channel and LTE signal measurements OK (`mtkfusionrild` runs) | not registered (`OUT_OF_SERVICE` with the test SIM); **calls / SMS / mobile data / IMS-VoLTE not verified** |
| GNSS | Not verified | HAL, MNLD and `/dev/stpgps` start and emit NMEA; indoor test after 45 s saw 0 satellites | outdoor fix test pending (`hc600s-tools/gpsprobe/`) |
| SELinux | Partial | Enforcing; port-specific `iodev_device` and scan-key policy work | ~87 harmless dir-read denials per boot from vendor domains / power sysfs remain (platform policy cannot reference those vendor types); see `analysis/phase5-build-super_new6.md` |
| OTA / system updater | **Not supported** | — | No OTA server, test-keys, AVB/verity disabled (`vbmeta` flags 3), custom `system_ext_a` layout, and slot `b` is not bootable. Do not use any "system update" function. See `FLASHING.md` |
| Recovery (LineageOS recovery-as-boot) | Not supported for flashing | Lineage recovery boots, but its embedded fastbootd cannot see logical partitions (`current-slot` empty, `Could not open partition`) | flash the physical `super` partition from **bootloader fastboot** (`is-userspace: no`) instead; stock-ramdisk fastbootd is only relevant for restoring stock |
| Kernel features (exFAT, KernelSU, newer kernels) | Not supported | stock 4.19.127 prebuilt is used | no public corresponding kernel source; GPL request template in `kernel-research/` |
| 3 GB/4 GB RAM or 32/64 GB SKUs, other scanner/camera modules, Android 12 HC600S revision | Not verified | — | not owned/tested |

## Update / upgrade status

- **OTA: not supported.** The build has no update channel and the device
  cannot receive official LineageOS or stock OTAs after this port is
  installed (unlocked bootloader, disabled vbmeta verification, test-keys,
  repacked `super`, non-bootable slot `b`).
- Updating means rebuilding `boot`/`super` (or obtaining a compatible
  `super` image built by you) and flashing it manually with bootloader
  fastboot. Data wipe may be required; see `FLASHING.md`.
- The tested build is LineageOS **18.1 (Android 11)** only. Later LineageOS
  versions are research notes in `analysis/phase6-later-los-versions.md`,
  not tested releases.

## Not verified (open items)

1. NFC physical card tap / antenna location.
2. GNSS outdoor fix.
3. SIM registration, calls, SMS, mobile data, IMS/VoLTE with a normal SIM.
4. Camera megapixel/resolution details and whether a front camera exists
   on other SKUs.
5. On-screen scanner result injection (a receiver/IME is future work).
6. Any other hardware revision, SKU or stock firmware build.
7. Rollback from LineageOS to stock was verified during GSI bring-up
   (`analysis/phase2-gsi-smoke.md`); a full stock restore must use your own
   stock backup (see `FLASHING.md`).
