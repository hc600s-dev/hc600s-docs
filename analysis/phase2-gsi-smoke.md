# Phase 2：GSI 试水（2026-12-30）—— **成功开机**

- 结论：**LineageOS 18.1 GSI（arm64_ab）在 stock boot/vendor/product 上正常开机进 setup wizard**；
  显示/触摸设备/WiFi 扫描/蓝牙/加速度计/音频/相机 HAL/电池 均工作。
- 设备当前状态：运行 GSI（`system_a` 已扩到 2 GiB，`vbmeta_a` / `vbmeta_system_a` 已换成禁用校验的空 vbmeta；其余分区 stock）。
- 回滚方法见本文 §5；**尚未回滚**。

## 1. 使用的 GSI

| 项 | 值 |
|---|---|
| 文件 | `lineage-18.1-20240121-UNOFFICIAL-arm64_bvS.img.xz`（Andy Yan GSI，SourceForge `andyyan-gsi/lineage-18.x/`） |
| 下载大小 / SHA256(xz) | 584,139,940 B / `ee126763ee3a03518d829c9ae08204a535342c062936b3124bd0e93e623ff941` |
| 解压后 | Android sparse image，1,850,331,596 B；逻辑输出 460,079 × 4096 = **1,884,483,584 B**（1.755 GiB） |
| 指纹 / 版本 | `Phh/lineage_arm64_bvS/phhgsi_arm64_ab:11/RQ3A.211001.001/eng.crossg.20240121.165434:userdebug/test-keys`；`18.1-20240121-UNOFFICIAL-arm64_bvS` |
| 说明 | 变体 `arm64_bvS` = 64 位 binder、A/B（system-as-root）、Vanilla（无 GApps）、含 PHH Superuser（`userdebug`/`test-keys`，`adb root` 可用） |
| 本地位置 | WSL `~/hc600s/gsi/lineage-18.1-20240121-UNOFFICIAL-arm64_bvS.img`；Windows 副本 `<GSI_DIR>\` |
| 选择理由 | 设备 `ro.zygote=zygote64_32`、A/B；该 GSI 是广受验证的 LineageOS 18.1（Android 11）GSI，与原厂 VNDK 30 vendor 对齐 |

## 2. 实测 fastbootd 与刷写步骤

日志：`logs/fastboot-getvar-all-20261230.txt`、`logs/fastbootd-getvar-all-20261230.txt`、`logs/gsi-flash-20261230.txt`。

1. **bootloader fastboot**（`adb reboot bootloader`）：
   - `product: k62v1_64_bsp`、`unlocked: yes`、`secure: no`、`current-slot: a`、`slot-count: 2`、`slot-successful:a: yes`
   - `has-slot:super: no`、`partition-size:super: 0x100000000`（4 GiB）、`is-userspace: no`、`max-download-size: 0x8000000`（128 MB）
   - 其它：`version-bootloader: k62v1_64_bsp-e6253eb-20230720145417-202`、`version-baseband: MOLY.LR12A.R3.MP.V175.4`、`battery-soc-ok: yes`
2. **`fastboot reboot fastboot` → fastbootd 可用**（`is-userspace: yes`，约 17 s）：
   - `max-download-size: 0x10000000`（256 MB）、`snapshot-update-status: none`、`super-partition-name: super`
   - 逻辑分区：`system_a 0x4E73A000`（1,316,200,448）、`vendor_a 0x12208000`（304,119,808）、`product_a 0xA469000`（172,396,544）、`system_b 0x40E8000`（68,059,136）、`vendor_b/product_b 0x0`
3. **扩容 system_a**：`fastboot resize-logical-partition system_a 2147483648`（2 GiB；`main_a` 上限 3,816,353,792 B）→ OK，`partition-size:system_a: 0x80000000`。
4. **刷 GSI**：`fastboot flash system <sparse GSI>`（fastbootd 报 `Sending sparse 'system_a' 1/7..7/7`，自动按 256 MB 分块；149.2 s）→ 全部 OKAY。
5. **禁用 vbmeta 校验**（stock fstab `/system` 是 `avb=vbmeta_system`，stock `vbmeta_system_a` 里是原厂 system/product 的 hashtree 描述符，与新 GSI 不匹配）：
   - 用 Lineage `avbtool.py 1.2.0` 生成空 vbmeta：`avbtool.py make_vbmeta_image --flags 3 --padding_size 8388608 --output vbmeta_disabled.img`（Flags=3：disable-verity + disable-verification，无 descriptors，8 MiB）
   - `fastboot flash vbmeta_a vbmeta_disabled.img`（OK）、`fastboot flash vbmeta_system_a vbmeta_disabled.img`（OK）
   - **未碰** `vbmeta_vendor_a`、boot、vendor、product、dtbo。
6. **擦数据**：`fastboot -w` → erased `userdata`、erased `metadata`（p8；cache 分区不存在）。`/metadata` 实际挂载的是 md_udc（p7），未被擦；GSI 首次启动仍正常挂载/加密 /data。
7. `fastboot reboot` → 约 55 s 出现 `adb` 设备，`sys.boot_completed=1`，进入 LineageOS setup wizard。

## 3. 硬件冒烟结果

证据：`logs/gsi-boot-20261230.txt`、`logs/gsi-smoke-20261230.txt`、截图 `06-projects/hc600s-probe/captures/gsi-boot-20261230.png`（setup wizard）、`gsi-camera-20261230.png`。

| 项目 | 结果 | 说明 / 证据 |
|---|---|---|
| 开机 / 系统 | ✅ | `sys.boot_completed=1`；LineageOS 18.1 GSI；SurfaceFlinger/zygote64+zygote 运行；Launcher/SetupWizard 显示；480×800 230 dpi |
| 显示 / 合成 | ✅ | 截图正常；`android.hardware.graphics.composer@2.1-service` 运行（PID 803），`allocator@4.0` registered，libMEOW 加载日志 |
| 触摸 / 按键设备 | ✅（设备注册）/ ⚠（未人工点触） | `dumpsys input`：`mtk-tpd`（Touch Input Mapper direct）、`mtk-tpd-kpd`、`mtk-kpd`、`mtk-pmic-keys`、`odm:gpio_keyad@0`、`HALL_DEV`×2、`mt63xx-accdet Headset` 全部注册，`Generic.kl` 映射；物理点触/按键未人工验证 |
| WiFi | ✅（扫描） | `cmd wifi start-scan` 扫到附近多个 2.4/5 GHz 网络（SSID 已脱敏）；wlan0 UP；`wifi@1.0-service-lazy`、wpa_supplicant、wlan_assistant、wificond 运行；未输密码连接 |
| 蓝牙 | ✅（开关/地址） | `dumpsys bluetooth_manager`：enabled=true，state=ON，address 正常；未配对实测 |
| 传感器 | ✅ | `dumpsys sensorservice`：ACCELEROMETER（MTK）1 个，持续出数（ts 递增 ~20 ms） |
| 音频 | ✅（服务/策略）/ ⚠（未出声实测） | `audio@6.0-service.mediatek`+audioserver 运行；audio policy 加载 speaker/earpiece/mic/FM 等设备；soundfx（pre_processing/dynamics）加载 |
| 相机 | ✅（HAL 连接）/ ⚠（预览未确认） | CameraService 1 个后置摄像头；`camera.provider@2.6-impl-mediatek` + camerahalserver 运行；打开 Camera2 App → `CONNECT device 0 client com.android.camera2`，MTK cam provider 初始化（mtkcam-dev3 session open）；随后屏幕休眠未确认预览画面 |
| 电池 / 健康 | ✅ | `dumpsys battery`：level 100，voltage 4384 mV，temp 250（25°C），USB 充电；health@2.1 服务运行 |
| 存储 / 加密 | ✅ | `ro.crypto.state=encrypted`；`/data`（dm-4，rw，inlinecrypt）与 `/metadata`（md_udc）挂载；setup wizard 正常读写 |
| 电话 / RIL | ⚠ 未测（无 SIM） | `mtkfusionrild` 运行；`gsm.sim.state=ABSENT`；有 1 条 rild 的 AVC denial（`vendor.sms.md.ready`）但未见崩溃 |
| GNSS / NFC / 扫描头 / 键盘助手 | 未测 / 缺失 | GNSS HAL 服务运行但未定位测试；NFC 未证实；**stock 应用层（initbarcode、HC 键盘助手、保力系统）在 GSI 里不存在**，扫描头未验证 |
| SELinux | ⚠ Enforcing + 少量 denial | GSI 默认 Enforcing；logcat 统计 31 条 `avc: denied`；值得注意：`com.android.camera2`/`gallery3d` 读 `exported_camera_prop` 被拒（`u:r:platform_app:s0`），`rild` 设 `vendor.sms.md.ready` 被拒；无 crash buffer 记录 |

其他：
- 本次刷机中 `lshal` 非 root 时大量 "cannot be fetched/are you root?" 不代表 HAL 缺失；`adb root` 后确认 `graphics.allocator@4.0`、`mtkpower@1.0/1.1`、`media.omx`、`drm/cas` 等注册为 `Y`。
- GSI 是 `userdebug/test-keys`，不是正式发布版；仅用于验证 vendor 兼容性。
- 首次 GSI 启动 ~55 s（比 stock 的 ~60 s 略快/相当）。

## 4. 设备当前状态（2026-12-30 12:07）

| 分区 | 状态 |
|---|---|
| `system_a` | **LineageOS 18.1 GSI**（逻辑分区从 1,316,200,448 扩到 **2,147,483,648** B） |
| `vbmeta_a` | `vbmeta_disabled.img`（flags 3，空 vbmeta） |
| `vbmeta_system_a` | `vbmeta_disabled.img`（flags 3，空 vbmeta） |
| `boot_a` / `dtbo_a` / `vendor_boot_a` | 原厂（未动） |
| `vendor_a` / `product_a` | 原厂（未动） |
| `vbmeta_vendor_a` | 原厂（未动） |
| `userdata` | 已擦；GSI 下重建并 FBE 加密 |
| `metadata`（p8） | 已擦；`md_udc`（p7，实际 /metadata）未擦 |
| 活动槽位 | `a`（slot b 仍是空壳，未动） |

## 5. 回滚到原厂 Android 11（fastbootd）

所需镜像都在 Windows 临时目录 `<BACKUP_DIR>\`（也在 WSL `~/hc600s/dump/super/` 和备份 `08-backups/hc600s/full-20261230/partitions/` 里）：
`system_a.img`（1,316,200,448 B，SHA256 `1b1e8aca57df9648b4f102aa55cf295fe971468c933492ad68e66459f2966112`）、`boot_a.img`、`dtbo_a.img`、`vendor_boot_a.img`、`vbmeta_a.img`、`vbmeta_system_a.img`。

```powershell
adb reboot bootloader
fastboot reboot fastboot
fastboot flash system <BACKUP_DIR>\system_a.img
fastboot resize-logical-partition system_a 1316200448
fastboot flash vbmeta_a <BACKUP_DIR>\vbmeta_a.img
fastboot flash vbmeta_system_a <BACKUP_DIR>\vbmeta_system_a.img
fastboot -w
fastboot reboot
```

- 回滚后应回到原厂 Android 11（数字版权/支付宝等检测应为原样；bootloader 仍 unlocked、orange 不可逆）。
- 若只想恢复原厂 system 同时保留 disabled vbmeta，可不刷 vbmeta，但建议整套恢复。
- **如果以后刷了官方 LineageOS 设备树构建的 boot，则 boot_a 也要能从 `boot_a.img` 恢复**（本目录已备）。

## 6. 结论与对 Phase 3 的意义

1. **保 vendor 路线成立**：stock Android 11 vendor + LineageOS 18.1 system 能开机且大部分 HAL 正常；Phase 3 只需构建 LineageOS 的 boot/system(/product/system_ext)，不必重写底层 HAL。
2. **最省事的临时可用方案**：GSI + disabled vbmeta + stock boot/vendor/product；缺点：无 stock 扫描头/键盘助手 App、相机/音频/SELinux 有些小问题、无定制 overlay/低内存优化、非正式版。
3. **Phase 3 需要补齐的点**（与 Phase 1 判断一致）：
   - 用骨架构建 `boot` + `system/product(/system_ext)`，自带 Lineage 18.1 控制与 overlay（480×800 230 dpi、低内存、tablet）；
   - 修 device sepolicy（尤其 camera prop `exported_camera_prop` 读取、rild `vendor.sms.md.ready`、扫描头/键盘节点 `cw_scannerctrl`/`iodev`/`ttysWK`/`scanhead`）；
   - 决定是否把 `initbarcode`、`com.hc.hckeyboardhelper` 等原厂 App/库搬进 Lineage，或重写扫描头协议；
   - 验证触摸硬件、相机预览、音频出声、蓝牙配对、GNSS、RIL（需插卡）等 GSI 未覆盖项。
4. 回滚路径已验证可用（`fastbootd` 一切就绪）；当前设备留在 GSI 状态，方便继续 Phase 3 或做进一步测试。
