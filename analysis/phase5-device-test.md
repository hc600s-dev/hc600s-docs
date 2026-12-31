# Phase 5：设备全面实测与遗留定位（2026-12-31）

- 设备：HC600S（<DEVICE_SERIAL>），运行 `18.1-20261230-UNOFFICIAL-hc600s` / `super_new4`
- 状态：`sys.boot_completed=1`、`ro.crypto.state=encrypted`、slot `_a`、`verifiedbootstate=orange`、SELinux **Enforcing**
- 插入：TF 卡（62.5 GB，exFAT，label `android`，UUID `<TF_UUID>`）+ 测试废 SIM 卡（中国电信 46011）
- 证据日志：`logs/phase5-device-test-20261231.txt`
- 测试工具：`tools/gpsprobe/`（app_process 直接调 LocationManager，无需装 APK）

## 1. 结果总览

| 项 | 结果 | 说明 |
|---|---|---|
| 开机/系统 | ✅ | uptime 正常、480×800 / 230 dpi、加密 /data、Enforcing |
| WiFi | ✅ | 已连 <WIFI_SSID>（<LAN_IP>），ping 223.5.5.5 0% 丢包 ~40 ms |
| 声音 | ✅ | 用户 2026-12-31 确认正常；audio policy 设备 speaker/earpiece 正常 |
| 蓝牙 | ✅ | 用户确认正常；`enabled=true state=ON`，A2DP Source Enabled（当前 Bonded devices 为空） |
| 相机 | ✅ | 用户确认实拍正常；1 个后置，Camera Provider 2.6 正常 |
| 触摸 / 普通按键 | ✅ | 用户确认触摸正常；普通按键 2026-12-30 已确认正常 |
| 屏幕/显示 | ✅ | 480×800 60 Hz，HWC 2.1/composer 正常（截图/窗口正常） |
| 传感器 | ✅ | 仅 1 个硬件传感器 ACCELEROMETER（MTK），持续出数；与原厂设备信息一致（原厂也只有这一个） |
| 振动 | ✅ | `dumpsys vibrator` 有触摸波形成功记录 |
| 电池/温控 | ✅ | 100% / 4386 mV / 24.9 °C；thermal HAL 已连接，CPU/GPU/SKIN 温度正常 |
| 扫描头 / 键盘助手 | ✅ | `com.hc.hckeyboardhelper` v2.3.5 前台常驻（`/product/app/HCKeyboardHelper`，64-bit）；扫描链路见 Phase 4 |
| TF 卡 | ✅（格式化后） | 初始 exFAT 卡 **UNMOUNTABLE**（`vold: unsupported filesystem exfat`）；**系统内格式化后自动变成 vfat**，现挂载于 `/storage/<TF_VOLUME_ID>`（58G 可用，读写正常）。注意 exFAT 仍不支持 |
| SIM / RIL | ⚠ 部分 | SIM **LOADED**（46011 中国电信），基带 `MOLY.LR12A.R3.MP.V175.4`，AT 通道正常、持续上报 `+ECSQ`（LTE RSRP 约 -80~-88 dBm、level 4）；但 service state `OUT_OF_SERVICE`/`DENIED`（测试废卡无法注册）→ 通话/SMS/数据未测；radio log 见 `MmTelFeatureConnection: binder is null`（无 IMS） |
| GNSS | ⚠ 部分 | HAL `gnss@2.1-service-mediatek`、`mnld`、`agpsd`、`/dev/stpgps` 全部启动成功，NMEA 1 Hz 回传；室内 45 s 测试 0 颗星 / 0 location report → 需室外复测 |
| NFC | ⚠ 硬件在、应用层缺 | 驱动/硬件存在：`spi4.0`、`/dev/st21nfc`、`/proc/interrupts` 有 `nfc` 中断计数、HAL `android.hardware.nfc@1.2::INfc` + `android.hardware.nfc@1.2-service-st` 运行、feature xml 存在；但 **无 `com.android.nfc` 包、无 `nfc` 系统服务**（`service list` 只有 `secure_element`）；原厂解包 system/app 列表里也只有 `Tag`、同样没看到 `Nfc`。**已在 super_new6 补 `NfcNci` 修复，见 `phase5-build-super_new6.md`** |
| 功能键 | ✅ 行为已明确 | 硬件键码：mtk-kpd 支持 250(`00fa`)/252(`00fc`)，gpio_keyad 支持 251(`00fb`)/253(`00fd`)；`mtk-kpd.kl` 映射 250 SCAN(289) / 251 PTT(290) / 252 SCAN_1(291) / 253 SCAN_2(292)。helper 的 KeyDownReceiver 对 289–292 **一视同仁**：DOWN 启动 N1 扫码（action 模式 6），UP 停止（action 4）。实测：实体按 289、291 均能扫码；`input keyevent` 289/290/291/292 四个均触发同样的扫码流程（290/292 实体键未单独按过） |
| SELinux | ⚠ 噪声已归类 | 排除 shell/su 触发后，启动期 denial 主要是 `system_suspend` 读 sysfs wakeup* 目录（共 87 条），其余为 vendor 启动项（见 §5） |

## 2. TF 卡 exFAT 不挂载（新发现）

- `sm list-volumes`：`public:179,97 unmountable <TF_UUID>`；`dumpsys mount`：`fsType=exfat`，disk `size=62526586880`。
- `sm mount public:179,97` 重试日志：
  - `vold: /dev/block/vold/public:179,97: LABEL="android" UUID="<TF_UUID>" TYPE="exfat"`
  - `E vold: public:179,97 unsupported filesystem exfat`
- 内核 `zcat /proc/config.gz`：`CONFIG_FAT_FS=y`、`CONFIG_VFAT_FS=y`，**没有 `CONFIG_EXFAT_FS`**；`/proc/filesystems` 只有 `vfat`、`fuseblk`。
- 系统有 `fsck.exfat` / `mkfs.exfat`，但没有 `mount.exfat`；`/vendor/lib/modules` 也没有 exfat/sdfat 模块。
- 结论：不是 Lineage 回归；**原厂内核/系统同样没有可用的 exFAT 挂载方案**（原厂解包树里也没有 exfat 二进制/模块），这张 62 GB exFAT 卡在 stock 下大概率也挂不上。
- 方案：
  1. **短期（已验证解决）**：在系统设置里格式化该 TF 卡 → 系统自动格式化为 **vfat (FAT32)**，`sm list-volumes` 显示 `public:179,97 mounted <TF_VOLUME_ID>`，挂载在 `/storage/<TF_VOLUME_ID>`（58G 可用，读写正常）。FAT32 单文件 ≤4 GB。
  2. **长期**：要支持 exFAT，需要内核 `exfat` 驱动（依赖 GPL 内核源码/模块，或走用户态 mount.exfat + vold 适配，工作量大），与「申请 `k62v1_64_bsp` 内核源码」一并排期；当前不阻塞使用。

## 3. SIM / RIL（测试废卡）

- `gsm.sim.state=LOADED`、`gsm.sim.operator.numeric=46011`（中国电信）、`gsm.version.baseband=MOLY.LR12A.R3.MP.V175.4`。
- `logcat -b radio`：`rild`/AT 通道持续工作，约每 5 s 一条 `+ECSQ`，`RmcNwHdlr` 解出有效 LTE 信号（RSRP ≈ -80~-88 dBm，level 4）；说明 modem、SIM 读取、射频接收正常。
- `dumpsys telephony.registry`：`mVoiceRegState=OUT_OF_SERVICE`、`mDataRegState=OUT_OF_SERVICE`，`registrationState=NOT_REG_OR_SEARCHING`/`DENIED`，`mOperatorAlphaLong=` 空 → 废卡未入网（预期）。
- `MmTelFeatureConnection: binder is null`：平台没有 IMS 服务（Lineage 无 MTK IMS 栈）。若用**正常卡**验证，需分别测：2G/3G 语音回落、SMS、LTE 数据、IMS/VoLTE（中国电信需 VoLTE 才能通话，可能是后续难点）。
- 待办：换一张**可注册的正常 SIM** 测通话/SMS/数据/IMS；必要时评估 MTK IMS 移植或仅数据可用。

## 3.5 扫码后的“系统反馈”是什么（2026-12-31 补充）

对照反编译的 stock `com.hc.hckeyboardhelper` v2.3.5 与实际 logcat：

1. 扫到条码后 `Barcode2DThread.onBarCodeScanCallBack(String barcode)` 在 `meAction == 6`（左右都开：广播 + 输入框）下执行两步：
   - `sendToBroadCast(barcode, barcodeAction, barcodeName)` → 发广播 **`android.scanservice.action.UPLOAD_BARCODE_DATA`**，extra `barcode` = 原始条码（不带换行）。
   - `sendToEditText(barcode)` → 若 `openSound=true` 调用 `SoundManager.playSound(1)`（SoundPool 播 APK 内 res/raw 提示音）；然后发广播 **`com.hcpda.inputkeyboard`**，extra `barcode` = 条码 + `"\n"`（因 `openEnter=true`）。
2. **你听到的“提示音”来自 helper 的 `SoundManager`（SoundPool），不是扫描头硬件蜂鸣器。**
3. helper 自己**不做任何输入框注入**（没有 InputConnection / Instrumentation / 无障碍注入代码）；“输入框”只是第二个广播的名字。
4. 当前 Lineage 镜像里只有 `com.hc.hckeyboardhelper` 一个相关包；`cmd package query-receivers -a android.scanservice.action.UPLOAD_BARCODE_DATA` 与 `-a com.hcpda.inputkeyboard` 都是 **No receivers found**（系统日志也只是 `Sending non-protected broadcast ...`）。
5. 结论：**系统层目前没有任何可见反馈**（无 Toast/通知/界面），屏幕上不会出现条码文字；唯一反馈就是 helper 的提示音 + 两条广播。原厂是业务 App（保力等）或输入法动态接收 `com.hcpda.inputkeyboard`/`UPLOAD_BARCODE_DATA` 才有上屏效果。若要任意 EditText 上屏，需要我们自己补一个接收器/输入法（Phase 4 遗留项）。

### 功能键补充（反编译 + `input keyevent` 实测）

- `KeyDownReceiver` 对 `0x121–0x124`（289–292）全部走同一套扫码逻辑；`0x11e`(286) 才走 UHF 超高频分支（本机没有该键码的物理键）。
- 实测 `input keyevent 289 / 290 / 291 / 292`：四个 keycode 都触发 `开启扫描 action 模式 = 6` → `扫码二步 N1 扫码`，松手 `action 模式 = 4` 停止。
- 实体按键日志已见到用户按过 289、291 均出码；290(PTT)/292(SCAN_2) 通过 `input keyevent` 验证了框架→helper 链路，实体键只是尚未单独按过。
- 所以当前四个功能键在系统里的作用都是“扫码触发”，没有各自的额外功能；若原厂有长按/其他语义，需业务 App 或另行定制。
- 证据：`logs/phase5-scanner-feedback-20261231.txt`（含 prefs、反编译结论、keyevent 实测日志）。

## 4. GNSS

- 服务链：`init.svc.gnss_service=running`、`init.svc.agpsd=running`；`android.hardware.gnss@2.1-service-mediatek`。用 `GpsProbe` 触发一次真实定位请求：
  - HAL：`hal2mnl_gps_set_position_mode` → `hal2mnl_gps_start` 成功；
  - MNLD：`linux_gps_init: open dsp successfully(fd:25)`、`/dev/stpgps`、`mnld_gps_start() success`；
  - 每秒收到约 896 B NMEA（`mtk_gps_sys_nmea_output_to_mnld`）。
- 室内 45 s：`dumpsys location` 显示 `Number of location reports: 0`、`Total number of sv status messages processed: 0`，`getDebugData` satellite size 0 → 室内无星，不能判失败。
- 另见 `mnld` 一条 `search gsi_metadata_file` denial（见 §5）。
- 待办：室外开阔处用 `tools/gpsprobe` 复测，看 `sv count`、TTFF、`LOCATION` 行和 `dumpsys location` 的 GNSS_KPI。

## 5. SELinux denial 归类（排除 shell/su 触发）

| 计数 | 来源 | 目标 | 处理建议 |
|---:|---|---|---|
| 51+28+8+4 | `system_suspend`（Binder:399_1/2） | `sysfs` / `sysfs_batteryinfo` 的 `wakeup*` 目录 read | 主噪声；在 device sepolicy 补 allow（`system_suspend sysfs:dir r_dir_perms` / `sysfs_batteryinfo:dir r_dir_perms`，先确认不影响 CTS/最小权限） |
| 4+4 | `ccci_mdinit` | `sysfs_dt_firmware_android` | 可补最小 allow（file read / dir search） |
| 4+2+2 | `nvram_daemon` / `fuelgauged_nvram` | `sysfs_dt_firmware_android`、`metadata_file`、`proc_cmdline` | vendor 启动项，通常无害；可不收敛或补最小规则 |
| 4+4 | `mtk_wmtd_worker`（kernel domain） | capability dac_override/dac_read_search | kernel 自身，无害，无法在 device sepolicy 改 |
| 2 | `rild` | `vendor.sms.md.ready` -> `vendor_default_prop` property_service set | 可补 `set_prop(rild, vendor_default_prop)` 或定义专用 property 类型 |
| 1 | `mnld` | `gsi_metadata_file` dir search | 可补 `allow mnld gsi_metadata_file:dir search` |
| 其余 1–2 条 | `init`/`vendor_init`/`bip`/`fuelgauged` 等 | proc、system_prop、net_dns_prop、socket_device | vendor 启动噪声，低优先级 |

注：`exported_camera_prop`/`camera2` 等 Phase 3 的 22 条是早期统计；本次完整 logcat 中未再占主要部分，后续统一清理时再按完整清单核对。

## 6. 输入设备与键码

- 设备：`HALL_DEV`×2、`mt63xx-accdet Headset`、`mtk-tpd-kpd`、`mtk-tpd`、`mtk-kpd`、`odm:gpio_keyad@0`、`mtk-pmic-keys`。
- `mtk-kpd` 支持：数字 0–9、BACKSPACE、ENTER、DOT、F1–F10、VOLUMEDOWN/UP、SWITCHVIDEOMODE、`00f9`、`00fa(250)`、`00fc(252)`、FN、`*`、`#`。
- `odm:gpio_keyad@0` 只有 `00fb(251)`、`00fd(253)`。
- `/system/usr/keylayout/mtk-kpd.kl`：`key 250 SCAN`、`key 251 PTT`、`key 252 SCAN_1`、`key 253 SCAN_2`（已加载）。Phase 4 已实测 252→291（SCAN_1）触发扫描；250/251/253 需要人工按实体键确认（可用 `getevent`/logcat 配合）。

## 7. 结论与下一步（Phase 5 方案）

### A. 下一次构建（super_new5→new6）**已完成（2026-12-31）**
> 详情见 `analysis/phase5-build-super_new6.md`；设备当前运行 **super_new6**（18.1-20261231-UNOFFICIAL-hc600s）。
1. **sepolicy 收敛**：尝试放行 `system_suspend` 读 sysfs/sysfs_batteryinfo 目录 → 触发 `sysfs:file` 读并被 `coredomain.te:99` neverallow 挡住，**已在 super_new6 回退**；vendor 域（rild/mnld/ccci/nvram/fuelgauged）在平台策略里引用不到，接受 ~87 条/启动的无害 dir-read 噪声。
2. **NFC 应用层**：`device.mk` 加 `PRODUCT_PACKAGES += NfcNci` 已构建刷入 → `com.android.nfc` 运行、`service list` 有 `nfc`、`dumpsys nfc mState=on`、`Nci_Version: 32`、`StNfcHal` 收发正常。
3. **overlay 微调**：仍可后置。
4. 构建/刷写：`tools/build-lineage-wsl.sh` 构建，`tools/make-super-wsl.sh` 打包 sparse super，bootloader fastboot 刷 `super`；保留 `super_new4` 作回滚。

### B. 需用户在设备上/室外配合的验证
1. ~~TF 卡~~：✅ 已完成（系统内格式化→vfat 挂载 `/storage/<TF_VOLUME_ID>`，58G 可读写）。
2. **GNSS**：户外开阔处跑 `tools/gpsprobe`（步骤见其 README），把 `logcat -s GpsProbe`、`dumpsys location` KPI 存档。
3. **正常 SIM**：插可注册卡，测注册/信号/通话/SMS/移动数据；看 `dumpsys telephony.registry` 和 radio log 的 IMS 情况（VoLTE 需求评估）。
4. ~~功能键~~：✅ 已明确（289–292 全部触发扫码；实体 289/291 已按过；290/292 注入验证通过）。
5. 可选：`cmd vibrator vibrate 300` 人工确认振动（历史记录已显示工作）。
6. 可选：若需要扫码文字上屏，后续补一个接收 `com.hcpda.inputkeyboard`/`UPLOAD_BARCODE_DATA` 的系统级接收器或输入法（待定）。
7. **NFC 实体卡实测**：super_new6 已让 NFC 服务开启（`mState=on`）；用户 2026-12-31 绕设备刷 IC 卡一圈无反应、未找到感应区 —— 待确认天线/位置或换已知 13.56 MHz NFC 卡/手机复测（暂缓）。

### C. 中期事项（不阻塞当前）
- `k62v1_64_bsp` 内核源码（GPL 索取 + 同 BSP GitHub 查找）→ 开源后再做 KernelSU / exFAT / 可能的 LOS 19.1+ 适配。
- 业务 App（保力等）/ `com.hcpda.inputkeyboard` 输入框接收者：按需再补。
- `BOARD_USES_RECOVERY_AS_BOOT` 下 Lineage recovery 的 fastbootd 读不到逻辑分区问题：当前用 bootloader fastboot 刷物理 `super` 已够用，后续再修。
- 备份 `08-backups/hc600s/full-20261230/` 复制一份到其他盘。
- test/verify 脚本（`fastboot getvar all` 存档、回刷 stock boot_a）补齐。

## 8. 相关文件

- 证据：`logs/phase5-device-test-20261231.txt`
- 工具：`tools/gpsprobe/GpsProbe.java`、`tools/gpsprobe/README.md`
- 主 runbook：`07-docs/runbooks/hc600s-lineage-port.md` §7
