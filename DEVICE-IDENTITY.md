# Device identity, naming and verified specifications

Last checked: 2026-12-31, against the connected test unit running
`18.1-20261231-UNOFFICIAL-hc600s` (build `super_new6`). Values marked
**verified** were read from the device over `adb`/`/proc`/`/sys`; vendor
specifications are quoted from public PDFs/pages and are not treated as
verified unless they match the device.

## 1. Naming: HC600S, SP-HC600S

| Where | Name used | Source |
|---|---|---|
| Device properties (`ro.product.model`, `brand`, `manufacturer`, `device`) | `HC600S` / `hc600s` | `adb shell getprop` on the test unit (stock and LineageOS) |
| LineageOS device tree / product | `HC600S`, `device/hc/hc600s`, `lineage_hc600s` | this project |
| Sunpn / 讯鹏科技 catalogue | `SP-HC600S` | Sunpn 2023-V1 spec sheet and 2024-10 industrial PDA selection manual (sunpn.cn) |
| Xlioniote / 信联智能 website | `HC600S` | hcpda.cn product page (2025 revision of the page) |

**Canonical name used in this project: `HC600S`** — it is what the device
reports and what the LineageOS device tree uses. `SP-HC600S` is recorded as
the model name used by **深圳市讯鹏科技有限公司** (Shenzhen SUNPN Technology
Co., Ltd., <https://www.sunpn.cn>) in its 2023-V1 SP-HC600S spec sheet
(<https://www.sunpn.cn/static/upload/file/20240111/1704933243934164.pdf>)
and its 2024-10 PDA selection manual
(<https://sunpn.cn/static/upload/file/20241016/1729067050148551.pdf>).
Both names describe the same 4.0-inch MT6762 PDA family and the 2023-V1
SP-HC600S sheet matches this 2023-build unit closely (see below).

**Vendor / channel relationship:** the HC600S product page on hcpda.cn is
published by 深圳市信联智能识别技术有限公司 (Xlioniote / 信联智能); Sunpn's
catalogue lists the SP-HC600S (the `SP-` prefix is Sunpn's model prefix).
We found **no public document that states the manufacturing, ODM or
licensing relationship between the two companies**, so this project does
not assert one. This is an independent community project and is affiliated
with, sponsored by, or endorsed by none of these companies, LineageOS,
Google or MediaTek. Names and trademarks belong to their respective owners
and are used only to identify the hardware and compatible software.

Two further observations, kept here so the naming is not over-read:

- The stock build string of the test unit is
  `PR1_V1.0_A_XL_HC600S_Z216_20230720`; the vendor BSP string is
  `alps-mp-r0.mp1-V8.87_lentek.r0mp1.k61v1.64.bsp_P1`. Neither string
  documents a company relationship by itself.
- Vendor pages are revision-dependent. The hcpda.cn HC600S page (checked
  2026-12-31) currently advertises Android 12/15, about 292 g, Bluetooth
  5.0 and a different camera option list. The test unit is a **2023-07
  Android 11** build and matches the **2023-V1 SP-HC600S** sheet (Android
  11, about 254 g, Android 11-era specs) much more closely. Do not assume
  every "HC600S" on sale is the same hardware revision. Results in
  `TEST-MATRIX.md` apply only to the tested revision below.

## 2. Verified hardware of the test unit

| Item | Verified on device | Vendor sheet (Sunpn 2023-V1 SP-HC600S) | Notes |
|---|---|---|---|
| Model / board props | `ro.product.model=HC600S`, `ro.product.board=HC600S`, `ro.product.device=hc600s`, `ro.hardware=mt6762` | — | stock and current LineageOS build |
| SoC | `Hardware: MT6762V/WB`, 8 × ARM Cortex-A53 (implementer `0x41`, part `0xd03`), max 2.001 GHz (`cpuinfo_max_freq = 2001000`), `ro.board.platform=mt6765` | MTK-6762 8-core, 2.0 GHz | matches |
| RAM | `MemTotal: 1,820,208 kB` (~1.8 GiB usable, 2 GB class) | 2 GB + 16 GB (3+32 / 4+64 optional) | matches 2 GB SKU |
| Storage | eMMC 16 GB class; `/data` logical size 9.4 GiB (rest is system/vendor/product and other partitions) | 16 GB | matches 16 GB SKU |
| Display | 480 × 800, 230 dpi (diagonal ≈ 4.0 in), `ro.sf.lcd_density=230`, tablet UI | 4.0 in, 480×800 | matches |
| Touch | `mtk-tpd` capacitive multi-touch | multi-touch, Corning Gorilla Glass 3 | working |
| Cameras | **1** camera device exposed by the camera provider, `Facing: Back`; no front camera device | Rear 8 MP standard; front 5 MP optional | single back camera on this unit; sensor resolution not read over adb |
| Battery | fuel gauge: `charge_full = 2,946,000 µAh` (≈ 2,946 mAh, ≈ 3,000 mAh class); `charge_full_design` reads `294,000` (inconsistent 10× scale in the driver); `POWER_SUPPLY_TECHNOLOGY=Li-ion`, 3.7 V class | 3.7 V / 4000 mAh removable Li-polymer | **discrepancy**: gauge reads ≈ 2.95 Ah, vendor sheet claims 4000 mAh. Both are recorded; capacity was not measured with external equipment |
| Sensors | 1 sensor: `ACCELEROMETER` (MTK) | — | no other sensors in stock or port |
| NFC | ST21NFC controller (`/dev/st21nfc`, `android.hardware.nfc@1.2-service-st`, NCI v32 after `NfcNci` added) | 13.56 MHz, ISO/IEC 14443A, 1–3 cm | stack verified; physical card tap not verified |
| Barcode scanner | NLS-N1 engine; trigger keys keycodes 289–292 drive `HCKeyboardHelper`, which emits `UPLOAD_BARCODE_DATA` | options: Honeywell HS7 / Zebra SE4710 / NLS-CM60 / NLS-N1 | NLS-N1 on this unit |
| Wi-Fi | 2.4/5 GHz dual-band (`wlan0`; stock test connected on 5 GHz) | 802.11 a/b/g/n/ac, 2.4 + 5 GHz | working |
| Bluetooth | enabled and working in tests | BT 4.0 (BLE) | version not re-read via props |
| Modem / SIM | SIM slot detects a test SIM (`LOADED`); LTE signal measured; not registered (`OUT_OF_SERVICE`) | LTE B1/3/5/7/8/20/38/39/40/41, WCDMA 1/2/5/8, GSM 2/3/5/8 | voice/SMS/data/VoLTE untested |
| GNSS | hardware present; HAL/MNLD start; outdoor fix not obtained | BeiDou / GPS / GLONASS | not verified outdoors |
| TF card | vfat/FAT32 mounts and read/write works; exFAT fails (`vold: unsupported filesystem exfat`, stock kernel has no `CONFIG_EXFAT_FS`) | MicroSD slot | matches stock limitation |
| Kernel | `Linux 4.19.127` (`#17 SMP PREEMPT Thu Jul 20 18:42:13 CST 2023 aarch64`), built with clang 11.0.1 | — | stock prebuilt; no public source |
| Stock firmware | `PR1_V1.0_A_XL_HC600S_Z216_20230720` (Android 11 / SDK 30, build date 2023-07-20, security patch 2023-02-01, `full_k62v1_64_bsp-user`) | — | backup kept off-device |
| Partitions / slots | A/B + Virtual A/B, dynamic `super` 4 GiB, active slot `a`, slot `b` has no bootable vendor/product | — | only slot `a` is used |

## 3. How to re-check

```bash
adb shell getprop ro.product.model ro.product.device ro.product.board \
  ro.board.platform ro.hardware ro.boot.hardware
adb shell 'cat /proc/meminfo | head -1; grep -c ^processor /proc/cpuinfo'
adb shell 'cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_max_freq'
adb shell 'cat /sys/class/power_supply/battery/charge_full \
  /sys/class/power_supply/battery/charge_full_design'
adb shell wm size; adb shell wm density
adb shell 'dumpsys media.camera | grep -E "Number of camera|Facing" | head'
```

No device serial number, IMEI, MAC address or LAN address is needed for
these checks; do not paste them into issues.

## 4. Sources

- Sunpn 2023-V1 SP-HC600S spec sheet:
  <https://www.sunpn.cn/static/upload/file/20240111/1704933243934164.pdf>
  (3 pages; title page says "5寸手持轻便式PDA SP-HC600S规格书", parameter
  page says 4.0-inch 480×800, Android 11, MTK-6762 8-core 2.0 GHz,
  2 GB+16 GB, 4000 mAh, rear 8 MP / optional front 5 MP).
- Sunpn 2024-10 industrial PDA selection manual, selection 1 "SP-HC600S":
  <https://sunpn.cn/static/upload/file/20241016/1729067050148551.pdf>
- Xlioniote / 信联智能 HC600S page (2025 revision):
  <https://hcpda.cn/shows/9/23.html>
- Both vendor sites were retrieved on 2026-12-31. Vendor content can
  change; this file records what was seen on that date.
