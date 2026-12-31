# Phase 1：vendor / system / system_ext 盘点

数据来源：`~/hc600s/dump/{system,vendor,product}/`（由 stock `super.img` 三个逻辑分区 ext4 解出）
+ 设备只读 adb 探查（`logs/`）。

## 1. 规模与布局

| 分区 | 文件数 | 大小 | 备注 |
|---|---:|---:|---|
| vendor（`/vendor`） | 1,470 | 292 MB | 独立逻辑分区 `vendor_a`（290 MiB） |
| system（`/system`） | （含 system_ext）3,649 | 1.3 GB | 独立逻辑分区 `system_a`；根 `/system` 是 SAR 根 |
| └ `system/system_ext`（`/system/system_ext`） | 8 个顶层项 | 212 MB | **system_ext 烘焙在 system 里**（无独立分区），含 44 个 lib64 等 |
| product（`/product`） | 296 | 162 MB | 独立逻辑分区 `product_a`（LatinIME、Music、webview、overlay 等） |
| odm | — | — | 无独立分区；`/odm` → `/vendor/odm`（`/vendor/odm/etc/build.prop`、`vintf/manifest_{ss,dsds,qsqs,tsts}.xml`） |

- `/vendor` 下有 `bin`（约 200 个工具/服务）、`bin/hw`（45 个 HAL 服务/守护）、`lib64/hw`（55 个 HAL 实现 so）、
  `etc/init`（~85 个 rc）、`etc/init/hw`（MTK 平台 rc）、`etc/vintf`、`etc/selinux`、`lib/modules`、`firmware`、`overlay`、`thh` 等。
- `/vendor` 的 32 位/64 位库并存（`lib` + `lib64`）；CPU ABI `arm64-v8a,armeabi-v7a,armeabi`，`ro.zygote=zygote64_32`。

## 2. VINTF（`vendor/etc/vintf/manifest.xml`，target-level=5，sepolicy 30.0，kernel target-level=5）

**标准 HAL（HIDL）**

| HAL | 版本 | 实现/服务要点 |
|---|---|---|
| audio / audio.effect | 6.0 | `android.hardware.audio.service.mediatek`、`audio.primary.mt6765.so`、`audio.r_submix.mt6765.so`、`audio.usb.mt6765.so`、`android.hardware.audio@6.0-impl-mediatek.so`、`android.hardware.audio.effect@6.0-impl.so` |
| bluetooth / bluetooth.audio | 1.0 / 2.0 | `android.hardware.bluetooth@1.0-service-mediatek`、`android.hardware.bluetooth.audio@2.0-impl` |
| boot | 1.0 | `android.hardware.boot@1.1-service` + `android.hardware.boot@1.0-impl-1.1-mtkimpl.so` |
| camera.provider | 2.6 | `android.hardware.camera.provider@2.6-impl-mediatek.so`（instance `internal/0`）、`camerahalserver`、`vendor.mediatek.hardware.camera.bgservice@1.1` |
| gatekeeper | 1.0 | `android.hardware.gatekeeper@1.0-service` + `gatekeeper.beanpod.so` |
| gnss | 1.1 / 2.1 | `android.hardware.gnss@2.1-service-mediatek` + `mnld` |
| graphics.allocator / composer / mapper | 4.0 / 2.1 / 4.0 | `android.hardware.graphics.allocator@4.0-service-mediatek`、`android.hardware.graphics.composer@2.1-service`、`hwcomposer.mt6765.so`、`gralloc.rogue.so`、`libGLES_meow.so`（`ro.hardware.egl=meow`，PowerVR Rogue 驱动，合法，不是伪装）、`vulkan.mt6765.so` |
| keymaster | 4.0 | `android.hardware.keymaster@4.0-service.beanpod` + `kmsetkey.beanpod.so`（`ro.hardware.kmsetkey=beanpod`） |
| media.omx | 1.0 | `android.hardware.media.omx@1.0-service`、`vendor.mediatek.hardware.mtkcodecservice@1.1-service` |
| memtrack | 1.0 | `android.hardware.memtrack@1.0-service` + `memtrack.mt6765.so` |
| nfc | 1.2 | `android.hardware.nfc@1.2-service-st`（st21nfc 固件；设备报告未确认整机是否真有 NFC 天线） |
| radio / radio.config | 1.2 / 1.5；1.1 | 实例 `em1`、`imsAospSlot1`、`se1`、`slot1`（+`ISap/slot1`）；`mtkfusionrild`、`mtkrild`、`mtkradioex@2.2` |
| secure_element | 1.2 | `android.hardware.secure_element@1.2-service-mediatek`（SIM1） |
| sensors | 2.0 | `android.hardware.sensors@2.0-service-mediatek` + `sensors.mt6765.so`；设备实际暴露仅加速度计 |
| thermal | 1.0 / 2.0 | `android.hardware.thermal@2.0-service.mtk`、`thermal.mt6765.so` |
| usb / usb.gadget | 1.1 / 1.1 | `android.hardware.usb@1.1-service-mediatekv2` |
| health | 2.1（附加 manifest） | `android.hardware.health@2.1-service` + `health@2.0-impl-2.1.so`、`fuelgauged` |
| drm / cas | 1.3 / 1.2 | clearkey + widevine（L3） |
| wifi（HIDL） | 1.0 | `android.hardware.wifi@1.0-service-lazy`、`vendor.mediatek.hardware.wifi.supplicant@2.0`、`vendor.mediatek.hardware.wifi.hostapd` |

**MTK 私有 HIDL**：aee 1.0、atci 1.0、bluetooth.audio 2.1、camera.bgservice 1.1、engineermode 1.3、keymaster_attestation 1.1、
lbs 1.0（几十个实例）、log 1.0、mdmonitor 1.0、mms 1.5、mtkcodecservice 1.1、mtkpower 1.1、mtkradioex 2.2、
netdagent 1.0、nvram 1.1、pplagent 1.0、pq 2.6、videotelephony 1.0、wifi.supplicant 2.0、microtrust thh 2.0。

**AIDL HAL（Android 11 新增）**：`android.hardware.light.ILights/default`（`android.hardware.lights-service.mediatek`）、
`android.hardware.vibrator.IVibrator/default`（`android.hardware.vibrator-service.mediatek`）。

`compatibility_matrix.xml`：要求 framework 提供 `android.frameworks.schedulerservice@1.0`、`sensorservice@1.0`、`android.hidl.allocator/manager/memory/token@1.0`、`android.system.wifi.keystore@1.0`，VNDK 30 / system-sdk 30。

## 3. vendor init / 脚本

- `vendor/etc/init/hw/init.mt6765.rc`（= `init.mt6762.rc`，39,537 B 逐字节相同）是平台主 rc，开头 import：
  `init.connectivity.rc`、`init.mt6765.usb.rc`、`init.project.rc`、`init.aee.rc`、`init.sensor_1_0.rc`、`init.ago.rc`、
  `init.stnfc.rc`、`init.modem.rc`（最后）以及 `/system_ext/etc/init/hw/init.aee.rc`、`/system/etc/init/hw/init.stnfc.rc`、
  `init.volte.rc`、`init.mal.rc` 等（后几个在 stock 的 system/system_ext 里；Lineage 没有时 init 只是忽略缺文件 import，
  但 vendor 自己的 rc 会通过 `/vendor/etc/init/*.rc` 自动加载）。
- 平台 rc 内做了大量 MTK 节点 chmod/chown：`/proc/bootprof`、`/proc/lk_env`、`/sys/kernel/debug`、`/dev/mali0`、
  `tpd_*`、`/dev/mtk_cmdq`、`/dev/mdp_sync`、`/dev/audio_ipi`、`/dev/audio_scp`、`/dev/Vcodec`、`/dev/MJC`、
  `accdet`、`m4u`、`gps_emi` 等；还有 `symlink /sdcard → /storage/sdcard0`、`/sdcard → /mnt/sdcard`、
  两个 preloader 链接（`mmcblk0boot0/1 → preloader_a/b`）。
- `vendor/etc/init/hw/init.project.rc` 是**项目定制重点**（见 §6）。
- `vendor/etc/init/init.wlan_drv.rc`：等 `vendor.connsys.driver.ready=yes` 后 `insmod wmt_chrdev_wifi.ko`、
  `wlan_drv_gen4m.ko`、`start wlan_assistant`；`init.wmt_drv.rc`：`on boot insmod wmt_drv.ko`。
- `vendor/etc/selinux/`：`precompiled_sepolicy`、`vendor_sepolicy.cil`、`plat_pub_versioned.cil`、`vndservice_contexts`、`vendor_file_contexts` 等；
  stock 系统里 SELinux 实际是 **Permissive**（`getenforce`），cmdline 未传 `androidboot.selinux`（`ro.boot.selinux` 为空），
  ramdisk `prop.default` 里只有注释掉的 `#ro.boot.selinux=disable`——说明原厂 image 被改成 permissive。
  Lineage 默认 enforcing，且 platform policy 与 stock 不同，会触发 init 用 CIL 重新编译合并策略（vendor 已提供 CIL，
  且 `plat_pub_versioned.cil` 版本 30.0）；首版 bring-up 可先 permissive，再补 device sepolicy 收 enforcing。

## 4. 内核模块与固件

- `vendor/lib/modules`：`bt_drv.ko`、`fmradio_drv.ko`、`fpsgo.ko`、`gps_drv.ko`、`kheaders.ko`、`met.ko`、
  `mt6357-accdet.ko`、`trace_mmstat.ko`、`wlan_drv_gen4m.ko`、`wmt_chrdev_wifi.ko`、`wmt_drv.ko` + `modules.{alias,dep,load,softdep}`。
  `init.project.rc` 额外 modprobe `helloworld.ko`、`mt6357-accdet.ko`、`trace_mmstat.ko`（后两者在列表内）。
- `vendor/firmware`：`BT_FW.cfg`、`WMT_SOC.cfg`、`WIFI_RAM_CODE_soc1_0_1_1.bin`、`soc1_0_*`/`soc3_0_*` connsys patch、
  `mt6631_fm_v1_coeff.bin`、`mt6631_fm_v1_patch.bin`、`rgx.fw`/`rgx.sh`（PowerVR GPU）、
  `gt1151_default_firmware2.img`（Goodix 触摸）、`novatek_ts_fw.bin`（Novatek 触摸）、`Himax_firmware.bin`、`st21nfc_fw7.bin`。
- 连通芯片：`persist.vendor.connsys.fm_chipid=mt6631`、`ro.vendor.wlan.gen=gen4m`（MT6631，WiFi/BT/GPS/FM 共用 WMT）。
- 调制解调器/连接固件本体在 `md1img_a/b` 等独立分区，不在 vendor。

## 5. system / system_ext / product 内容

- `system/system/framework`（78 个文件 / 178 MB）含 MTK 框架：`mediatek-framework.jar`、`mediatek-common.jar`、
  `mediatek-services.jar`、`mediatek-telephony-common/base.jar`、`mediatek-ims-*.jar`、`mediatek-cta.jar`、
  `mediatek-framework-net.jar`、`mediatek-res.apk`、`via-plugin.jar` 以及对应 vdex。这些是 stock `/system` 专有，Lineage 不会带。
- `system/system/app` 38 个（含 `FactoryTest`、`LzFakeApp`、`LzInitIMEIAndMac`、`LzRebootTest`、`initbarcode`、`MtkBluetooth`、`SecureElement` 等）；
  `priv-app` 49 个（`EngineerMode`、`MtkTeleService`、`MtkTelecom`、`MtkTelephonyProvider`、`MtkMms`、`MtkSettingsProvider`、`MtkPermissionController`、`ImsService` 等）。
- `system/system/bin/su`：11,648 B aarch64 setuid root ELF（stock 自带 root；Lineage 不会有，也不会被带过去）。
- `system/system_ext/lib64` 44 个 so，多为 MTK vendor 接口库（`vendor.mediatek.hardware.mtkpower@1.0/1.1.so`、`.aee@1.0`、`.gpu@1.0`、`.lbs@1.0`、`.log@1.0`、`.audio@6.1`、`.bluetooth.audio@2.1`、`.dfps@1.0`、`.modemdbfilter@1.0`、`libteeservice_client.trustonic.so`、`libapuware*.mtk.so` 等）。
  逐 ELF `DT_NEEDED` 检查：**没有** vendor 下 ELF 直接 NEEDED 只在 system_ext 出现的库（vendor/lib64 自带同名副本）；但若遇到 `dlopen` 找不到的库，可从 stock system_ext 补。
- `product`：`LatinIME`、`Music`、`ModuleMetadata`、`webview`、`overlay/*`（IconShape/ThemePicker 等）、`etc/{group,passwd,permissions,security,sysconfig}`；
  `product/build.prop`：`ro.build.characteristics=tablet`、`persist.device_config.runtime_native.usap_pool_enabled=false`、`Build.BRAND=MTK`。

## 6. 项目定制硬件 / 节点（`init.project.rc` + ueventd + SELinux）

| 功能 | 节点 / 服务 | 说明 |
|---|---|---|
| 扫描头供电/控制 | `/sys/bus/platform/drivers/scanhead/scanhead_pwr/scanhead_gpio{1,2}`（0666）、`/dev/iodev`（0666 system）、`/dev/cw_scannerctrl`（0664 system，SELinux type `cw_scannerctrl_device`，允许 `system_app`/`platform_app` ioctl/read/write/open → `vendor_sepolicy.cil`、`vendor_file_contexts`） | 条形码扫描头；stock 配套：`system/app/initbarcode`、`com.hc.hckeyboardhelper`（HC 键盘助手）、`com.balilan.by_scan` / `uni.UNI165A230`（保力系统）等 |
| 串口/扩展 | `/dev/ttyS0`、`/dev/ttyS1`（均 0777）、`/dev/ttysWK0..3`（0777 system）、`/dev/spm`（0660 system） | 可能接扫描头/外设/电源；Lineage 下 vendor init 仍会设好权限，但用户态 App 需自备 |
| 屏幕/通信 | `/proc/smb/ScreenComm`（0660 system）、`/proc/otg_status`（0660 system） | SMB 屏相关与 OTG 状态；vendor `spm_loader`、`remosaic_daemon`（boot 完成后起，oneshot） |
| 按键/键盘 | `mtk-tpd`（触摸 480×800 + MENU/BACK/HOMEPAGE）、`mtk-tpd-kpd`（虚拟 MENU/BACK/HOMEPAGE）、`mtk-kpd`（**完整数字/功能键盘**：KEY_1..0、BACKSPACE、ENTER、DOT、F1..F10、VOL±、SWITCHVIDEOMODE、00f9/00fa/00fc、FN、*、#）、`mtk-pmic-keys`（POWER/VOL+）、`odm:gpio_keyad@0`（键码 0xfb、0xfd）、`mt63xx-accdet Headset`（耳机键/插拔）、`HALL_DEV` ×2（霍尔） | 设备是带物理键盘的 PDA。`/system/usr/keylayout` 151 个文件里**没有** mtk/hc 专用 `.kl`（stock 直接用 `Generic.kl`）；扫描触发键大概率由 HC 键盘助手 App 处理，移植后需装回或重写映射 |
| 相机/马达 | `/dev/MAINAF`、`/dev/MAINAF2`、`/dev/SUBAF`、`/dev/GAF001AF`、`/dev/DW9714AF`、`/dev/LC898212AF`、`/dev/BU64745GWZAF`（0660 system:camera）；`vendor/bin/lib3a.ccu.{cm60,gc5035,gc8034}_mipi_raw.{dm,pm}` | MTK 相机 provider 2.6 + 对焦马达驱动；`camerahalserver` |
| 传感器 | `sensors@2.0`（`sensors.mt6765.so`）；factory rc 有 `msensord`、`akmd8963`（仅 factory） | 设备报告只有加速度计 |
| 指纹 | 无（`init.mt6765.rc` 有 `/dev/goodix_fp` 权限行但不代表有硬件） | — |
| 音频 | `audio.primary.mt6765.so`、`accdet`（`mt6357-accdet.ko`）、`rt5509_param`/`mt6660-param` sysfs | HIDL audio 6.0 |

## 7. 安全 / 分区状态（与移植相关）

- bootloader 已解锁（Phase 0 已执行）：`ro.boot.verifiedbootstate=orange`、`ro.boot.vbmeta.device_state=unlocked`、`ro.boot.flash.locked=0`；`verifiedbootstate` 解锁前为 green（AVB 1.1，`ro.boot.vbmeta.avb_version=1.1`，digest 存在）。
- `veritymode=enforcing`、`veritymode.managed=yes`；存在 `vbmeta_a/b`、`vbmeta_system_a/b`、`vbmeta_vendor_a/b` 分区，当前 active slot `a`。
- `ro.debuggable=1`，adbd 直接 root（`uid=0`，`context=u:r:su:s0`），SELinux Permissive，`/system/bin/su` setuid。
- `ro.product.first_api_level=30`、`ro.treble.enabled=true`、`ro.vndk.version=30`、`ro.virtual_ab.enabled=true`、`ro.build.ab_update=true`。
- stock fingerprint 是 `TIGERS/TIS001_S4/TIS001_S4:10/QP1A.190711.020/1590891845:user/release-keys`（Android 10 的旧指纹），与 SDK 30 不一致；aospdtgen 把它写进了 `PRODUCT_BUILD_PROP_OVERRIDES`，构建时建议改成真实 `HC600S-user 11 ...` 或 Lineage 默认风格。
- vendor security patch：`2021-08-05`；system patch：`2023-02-01`。

## 8. 对「保 vendor 换 system」的含义

1. vendor 是标准 Android 11 HIDL 体系（VNDK 30），与 **LineageOS 18.1** 对齐；AIDL lights/vibrator 也是 Android 11 接口。
2. MTK 私有 HAL 都只通过 `vendor.mediatek.hardware.*` 暴露，framework 侧不强制依赖；但 **telephony/IMS** 明显依赖 stock MTK framework
   （`mediatek-telephony-common` 等）和 `mtkradioex`；Lineage 通用 RIL 能否打通要实测，排在 bring-up 后面。
3. 摄像头/音频/显示/WiFi/BT/GPS/传感器都走标准 HIDL 服务，**保留 stock vendor 分区**时 Lineage 18.1 只需提供对应 framework 客户端即可。
4. 扫描头、物理键盘触发键、`ScreenComm`、`remosaic_daemon` 等是 HC 定制层：vendor 的 `init.project.rc` 会把节点权限/符号链接建好，
   但需要相应的 **用户态 App/库**（`initbarcode`、`com.hc.hckeyboardhelper`、保力系统等）才能实际用起来；Lineage 里要么装回原厂 APK，要么重写。
5. **system_ext 被烘焙进 stock system**：换 Lineage system 就丢掉 stock system_ext 的 212 MB MTK 库；直接 `DT_NEEDED` 检查无 vendor ELF 强依赖，
   若实测遇到 dlopen 缺库，可从 `~/hc600s/dump/system/system/system_ext` 挑库补进设备树。
