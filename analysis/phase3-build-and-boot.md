# Phase 3：LineageOS 18.1 从源码构建并成功开机（2026-12-30）

- 目标：`lineage-18.1`（Android 11 / SDK 30），**保 stock vendor**，只构建 boot（recovery-as-boot）+ system + product + system_ext
- 结果：**`sys.boot_completed=1`，进入 LineageOS 18.1 Launcher3**；SELinux Enforcing；WiFi 已连 `<WIFI_SSID>`；设备当前运行中
- 截图：`06-projects/hc600s-probe/captures/lineage-boot-20261230.png`
- 证据日志：`06-projects/hc600s-lineage/logs/lineage-boot-20261230.txt`、`lineage-smoke-20261230.txt`

## 1. 构建环境

- 独立 WSL2 发行版 **`hc600s-build`**（Ubuntu 20.04.5 base，导入到 `<WSL_DISTRO_DIR>`，用户 `builder`）
- 主机 64 GB RAM，`.wslconfig` 给 WSL `memory=32GB`（原 8GB）；`nproc=16`；`/etc/fstab` 自动挂 8G `/swapfile`
- 源码：`/home/builder/android/lineage`，`repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-18.1`
- 同步踩坑：
  - `git-lfs` 缺失 → `apt install git-lfs`；4 个 `external/chromium-webview/prebuilt/*` 用 `git lfs pull` 补拉（arm64 263 MB / arm 98 MB）
  - 最后 4 个 AOSP 大 prebuilt（`misc` / `sdk` / `clang/host/linux-x86` / `darwin-x86`）走 android.googlesource.com 反复 `early EOF` → git `insteadOf` 重定向到清华 AOSP 镜像 `https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/`，`misc` 6m42s、`sdk`+`clang/linux-x86` 成功；`darwin-x86` 未拉（Linux 构建不需要）
  - 基础镜像无 `/etc/mtab` → 预编译 `tune2fs -l` 退出 1 → 建 `ln -sf /proc/self/mounts /etc/mtab`
  - 基础镜像装齐 LineageOS 18.1 构建依赖（含 openjdk-11-jdk、lib32*、python-is-python3 等）
- 命令：`mka -j12 bootimage` + `mka -j12 systemimage productimage systemextimage`
  - 第一次全量约 25 分钟（到 99% 因 webview 失败），修完后增量 21 s + 29 s
  - 脚本：`06-projects/hc600s-lineage/tools/build-lineage-wsl.sh`

## 2. 设备树（`device/hc/hc600s`，源码在 `06-projects/hc600s-lineage/device-tree/`）

相对 aospdtgen 骨架的关键修正：

- `TARGET_COPY_OUT_VENDOR := vendor`、`TARGET_COPY_OUT_PRODUCT := product`、`TARGET_COPY_OUT_SYSTEM_EXT := system_ext`
- fstab：`system_ext` 挂 `/system_ext`（独立镜像）；去掉全部 `avb*` 标志；保留 stock 的 `/metadata`(md_udc)、`/data`、`/mnt/vendor/*` 项；mt6762/mt6765 双份
- `BOARD_USES_RECOVERY_AS_BOOT := true`（boot.img ramdisk = recovery ramdisk，`force_normal_boot=1` 走正常启动）
- fstab 放 `$(TARGET_COPY_OUT_RECOVERY)/root/first_stage_ramdisk/`
- 内核 prebuilt：kernel/dtb 来自 `boot_a.img`，dtbo 来自 `dtbo_a.img`；boot header v2，`base 0x40078000`，page 2048
- **mkbootimg 地址必须对齐 stock**：`--kernel_offset 0x00008000 --ramdisk_offset 0x11a88000 --tags_offset 0x07808000 --dtb_offset 0x07808000`
- `BOARD_AVB_ENABLE := false`；`BOARD_USES_METADATA_PARTITION := true`
- **`TARGET_HAS_FUSEBLK_SEPOLICY_ON_VENDOR := true`**（关键修复，见 §4）
- 不继承 `vendor/hc600s/...`、不构建 vendor/odm；无 `system_ext.prop`/`odm.prop` 缺失引用
- `OVERRIDE_TARGET_FLATTEN_APEX := true`（stock 是 flattened APEX）

## 3. 最终产物（`out/target/product/hc600s/`）

| 文件 | 字节 | SHA256 |
|---|---:|---|
| `boot.img`（raw，未 padding；刷分区需补零到 33,554,432） | 19,441,664 | `6138478682da2391733b05e5a2fd59b642466218e54770d91fcd1257bb4fe8bf` |
| `system.img`（sparse） | 984,695,028 | `e834304e1a52d7c38a3a00b1a190a230ad9100135974173468be956f7769113c` |
| `product.img`（sparse） | 435,875,988 | `e46c225e7185a96c9d8eb24bcb1e97f39044a6176c2fe4fc49451d956b6da6ef` |
| `system_ext.img`（sparse） | 194,728,012 | `89cc4ecc2bb312ccb6a76914bfe01ba48a467b97b35c2e9872081d1a04e8dd6b` |

转 raw 后（`simg2img`）：

| raw 镜像 | 字节 | SHA256 |
|---|---:|---|
| `system_new_raw.img` | 987,709,440 | `de1011d606aad9add484e5739fc5ac92698d6102eb996ba599c24682e5b74550` |
| `product_new_raw.img` | 437,202,944 | `4f04cb4d2f55edbe912ff3108252b8fdf0b65e47fb6b07e050679d246265901b` |
| `system_ext_new_raw.img` | 195,313,664 | `14dda6a6ef6fe476be1db74e89fa556afd9800dbc55060d0745763df8b55dd8c` |

`super_new.img`：lpmake 4 GiB 镜像（metadata slots 3、metadata 64 KiB、group `main_a`/`main_b` 各 4,292,870,144），group `main_a`：
`system_a` 987,709,440 / `vendor_a`（stock 304,119,808）/ `product_a` 437,202,944 / `system_ext_a` 195,313,664。
**设备当前 super 里的 vendor_a 仍是 stock**，仅把 3 个 Lineage 分区用 BROM `wo` 写到固定偏移：
- `system_a`：super 内 offset `0x100000` → eMMC 绝对 `0x34100000`，len `0x3adf4000`
- `vendor_a`：`0x3af00000`（stock，未动）
- `product_a`：`0x4d200000` → eMMC `0x81200000`，len `0x1a0f3000`
- `system_ext_a`：`0x67300000` → eMMC `0x9b300000`，len `0x0ba44000`

## 4. 启动失败根因与修复（关键）

**现象**：正常启动约 20 多秒后回到 bootloader fastboot；recovery / fastbootd 能起，说明 boot ramdisk 正常。

**取日志路径**：
1. BROM (`mtkclient` + `--preloader preloader_hc600s.bin`) 读 `expdb` 分区
2. `expdb2.img` 里最后一段 kernel log 显示：
```
init: Loading SELinux policy
init: Compiling SELinux policy
init: /system/bin/secilc: Problems processing genfscon rules
init: /system/bin/secilc: Failed post db handling
init: /system/bin/secilc: Failed to compile cildb: -1
init: /system/bin/secilc exited with status 255
init: Unable to load SELinux policy
init: InitFatalReboot: signal 6
```
（此前 `Created logical partition system_a/vendor_a/...`、EXT4 mounted dm-0..3 均成功 → 不是 mount/AVB 问题）

**根因**：合并 stock vendor CIL 与 Lineage platform/system_ext CIL 时，`genfscon fuseblk /` 规则冲突：
- system_ext（`device/lineage/sepolicy/common/private/genfs_contexts`）：`u:object_r:vfat:s0`
- stock vendor（`/vendor/etc/selinux/vendor_sepolicy.cil`）：`u:object_r:fuseblk:s0`

**修复**：`device/hc/hc600s/BoardConfig.mk` 增加
```makefile
TARGET_HAS_FUSEBLK_SEPOLICY_ON_VENDOR := true
```
（`device/lineage/sepolicy/common/sepolicy.mk` 会据此给 m4 加 `board_excludes_fuseblk_sepolicy=true`，去掉 Lineage 那条 genfscon 规则）
- 本地用同一套 `secilc` 离线编译验证通过（输出 868,480 B 合并 policy）
- 重编 `system/product/system_ext`，用 BROM `wo` 写入对应 super 偏移后，重启正常进系统

## 5. 本次 BROM 恢复/刷写经验（工具与技巧）

- **mtkclient 2.1.4**：`<TOOLS_DIR>\mtkclient`，venv `...\mtkclient_venv`（Python 3.14；pyusb/pycryptodome/capstone/keystone/unicorn）
- **UsbDk 1.0.22** 安装（`UsbDk_1.0.22_x64.msi`；`UsbDkController -n` 验证）——Windows 上访问被 COM 驱动占用的 BROM
- **preloader 必须提供**：`mtkclient --preloader <path>`；从备份 `mmcblk0boot0.img` 偏移 2048 提取 `preloader_hc600s.bin`（233,236 B，magic `4d4d4d01`，dasize 0x38f14）；否则 DA stage2 `DRAM setup` 失败
- **参数位置坑**：`--preloader` 要放在 `script` 子命令之前（`printgpt` 等 `parents=[base]` 子命令会覆盖默认值，要放在子命令之后）；示例：
  `mtk.py --preloader ... script flash.txt` / `mtk.py printgpt --preloader ...`
- BROM 进入方式：设备**关机**，按住音量上（或下/两键）**不按电源**，插 USB；mtkclient 提示 "Device detected" 后松手
- `mtk.py` 脚本里的 `reset` 是 **DA 关机（power off）**不是重启；写完后需要手动按电源开机
- `da peek` 在大块/该机型上会陷入 `Unsupported ctrl code` 死循环，别用；读分区用 `r <partition> <file>`
- BROM 可写物理分区，也可用 `wo <绝对字节偏移> <长度> <文件>` 直接改写 `super` 内部逻辑分区对应区间（无需重写 4 GiB super）；偏移 = `super` GPT 偏移 `0x34000000` + super 内 extent 偏移
- 备份：`brom-flash/expdb2.img`（失败时 kernel log）、`para_now.img`；preloader 在 `06-projects/hc600s-lineage/preloader/preloader_hc600s.bin`
- 早期误判“boot 分区末端的 stock AVB footer 残留导致失败”：已通过补零 boot 到 33,554,432 消除，但补零后同样失败；真正原因是 SELinux（不过补零仍是好习惯）

## 6. 当前设备状态（2026-12-30 21:17）

| 分区 | 状态 |
|---|---|
| `boot_a` | **正常版 `boot.img`**（补零到 33,554,432 B，`ro.adb.secure=1`；SHA256 `56c17af41776ec924ba59d3c81de273af6e6ddd6ae9be3db5261730395b9a2ab`）；之前测试用 `boot_debug.img` 已换回；已把本机 adb 公钥写入 `/data/misc/adb/adb_keys`（system:shell 0640，adb_keys_file），所以 secure=1 下 adb 仍授权 |
| `super` | metadata：`main_a` = system_a + vendor_a(stock) + product_a + system_ext_a；当前 3 个 Lineage 分区是修复 SELinux 后的新版本 |
| `vbmeta_a` / `vbmeta_system_a` | 空 vbmeta（flags 3） |
| `vendor_a` | stock 未动（304 MB，VNDK 30） |
| userdata / metadata / md_udc | 由 BROM 格式化为空；首次启动已重建加密 /data（`ro.crypto.state=encrypted`） |
| 其它 | dtbo/boot_para/para/misc 等未动；slot a |

## 7. 启动/硬件冒烟（`lineage-smoke-20261230.txt`）

- 开机：`sys.boot_completed=1`；Launcher3 前台（截图 `lineage-boot-20261230.png`）；480×800 230 dpi；`ro.lineage.version=18.1-20261230-UNOFFICIAL-hc600s`；`userdebug/test-keys`；slot `_a`；`verifiedbootstate=orange`；**SELinux Enforcing**
- WiFi：**已连接 <WIFI_SSID>**（5 GHz，RSSI -29 dBm，390 Mbps）；扫描正常
- 传感器：ACCELEROMETER（MTK）出数
- 相机：CameraService 1 个后置摄像头；MTK Camera Provider 2.6 加载
- 蓝牙：enabled / state ON
- 音频：audio policy 加载 speaker/earpiece 等设备
- 电池：100%，4385 mV，~29.3 °C
- crash buffer：空；logcat 中 `avc: denied` 计数 22（少量，含 camera 读取 exported_camera_prop 等，后续再收 SELinux）
- 输入：`mtk-tpd`、`mtk-tpd-kpd`、`mtk-kpd`、`mtk-pmic-keys`、`gpio_keyad@0`、`HALL_DEV`×2、耳机 accdet 均注册（同 GSI）

## 8. 待办

- [x] 把 `boot_debug.img` 换回正常 `boot.img`（补零 33,554,432 B，`ro.adb.secure=1`；已用 fastboot 写 `boot_a` 并确认重启后 `sys.boot_completed=1`、adb 仍授权）
- [x] 相机 App 启动并连接 Camera device 0（截图 `lineage-camera-20261230.png`，画面偏暗/待实拍确认）
- [x] 音频 AOSP AudioPreview (Eleven) 能起 Activity；audio policy/线程正常（实际出声未人工确认）
- [x] GNSS：`gps provider` 已注册，`android.hardware.gnss@2.1-service-mediatek`、`mnld` 运行（未定位实测）
- [x] 物理触摸/按键人工验证、蓝牙/音频实际出声/相机实拍确认（用户 2026-12-31 确认：声音、蓝牙、相机实拍、触摸正常）
- [ ] SELinux denial 收敛：启动后曾统计 22 条，主要是 system_suspend 读 sysfs wakeup、system_app 读 sysfs_zram、system_server 读 vendor_default_prop、shell 读 device_config_runtime_native_boot_prop（多数无害）；后续补 device sepolicy
- [x] 扫描头/键盘助手（`com.hc.hckeyboardhelper`、`/dev/iodev`、`scanhead`）移植（Phase 4 完成；`initbarcode`、`/dev/cw_scannerctrl` 未用）
- [ ] 设备 overlay（480×800、tablet、低内存优化）与 64-bit/32-bit 细节
- [ ] 决定是否尝试 LOS 19.1/20/21（vendor VNDK 30 + 旧内核，成功率与收益待评估）
- [x] 设备树最终版同步回 `06-projects/hc600s-lineage/device-tree/`（已含 `TARGET_HAS_FUSEBLK_SEPOLICY_ON_VENDOR := true` 与 mkbootimg 偏移）
