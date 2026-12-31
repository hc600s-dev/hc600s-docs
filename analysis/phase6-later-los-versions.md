# Phase 6：后续 LineageOS 版本适配评估（2026-12-31）

前提：内核源码已搁置（见 `kernel-research/README.md`），当前稳定基线是 **LineageOS 18.1（Android 11）/ super_new6**，保留 stock `vendor_a`。

## 1. 设备与 vendor 约束（决定能升到哪）

| 项 | 值 | 影响 |
|---|---|---|
| `ro.vndk.version` | **30**（`ro.vndk.lite` 未设置=false） | 新系统必须提供 **完整 VNDK 30 快照/linkerconfig 支持**；不是 vndklite 设备 |
| Treble | `ro.treble.enabled=true` | GSI 可用 |
| 架构 | `arm64-v8a,armeabi-v7a,armeabi`，`ro.zygote=zygote64_32` | 标准 arm64 A/B GSI + 32 位兼容 |
| 分区 | A/B + Virtual A/B + 动态分区 `super`，`first_api_level=30` | GSI 需 arm64 A/B；当前 super 4 GiB 需重排分区容纳更大 system |
| Kernel | **4.19.127**（stock 预编译，2023-07，无源码） | 4.19 能跑到 Android 15（未见 16 的确定结论，需看 backport；LOS 23 官方要求 5.4+/backport 到 4.14，4.19 理论上可但要补丁，而我们无法重编内核） |
| Kernel 配置 | `CONFIG_BPF_SYSCALL=y`、`CGROUP_BPF=y`、`BPF_JIT_ALWAYS_ON=y`、`NET_CLS_BPF=y`、`SECCOMP_FILTER=y`、`ANDROID_BINDERFS=y`、FBE/inlinecrypt、DM-BOW、PSI 均有 | 对 Android 12/13 eBPF/netd 要求有利；是加分项 |
| Vendor HAL | HIDL：audio 6.0、camera.provider 2.6、sensors 2.0、gnss 2.1、wifi 1.0、bluetooth 1.0、graphics composer **2.1** / allocator 4.0 / mapper 4.0、keymaster 4.0、gatekeeper 1.0、radio 1.2/1.5；AIDL：lights、vibrator | Android 12/13 仍支持 HIDL；Android 14+ 逐步淘汰；HWC 2.1 在 Android 12+ SurfaceFlinger 上已知有兼容性风险（MT6765 Android 12 GSI 报告过 SurfaceFlinger/HWC 异常）；keymaster 4.0 在 14+ 风险高 |
| 已有自定义 | 框架补丁 keycode 289–292 扫描广播（`frameworks/native` + `frameworks/base`）、`mtk-kpd.kl`、`HCKeyboardHelper` APK、`libNlscan*`、`iodev_device` sepolicy、NfcNci | 升大版本要逐项重移植/重编译 |

## 2. 版本可行性与工作量表

| LineageOS | Android / API | 可行性 | 主要障碍 | 建议 |
|---|---|---|---|---|
| **18.1**（当前） | 11 / 30 | ✅ 已跑通 | — | 保留为稳定基线 |
| **19.1** | 12L / 32 | ⭐⭐ 中 | VNDK 30 快照+linkerconfig 补丁（`base-vndk30.diff` 等）；HWC 2.1/SF 兼容；`OVERRIDE_TARGET_FLATTEN_APEX` 等构建系统变化；recovery-as-boot；**keycode 289–292 在 19.1 仍空闲**（扫描补丁可直接沿用）；Android 12 仍支持 HIDL | 可选；主要是“验证 Android 12 行为”的踏脚石，已 EOL |
| **20.0** | 13 / 33 | ⭐⭐⭐ **推荐首选** | 需 VNDK30+linkerconfig 补丁；**keycode 289–292 在 20 变成标准 `VIDEO_APP_1..4`** → 扫描键要改用新 keycode（或复用 289–292 并在 `PhoneWindowManager` 优先拦截）并同步改 `mtk-kpd.kl`/helper；Android 13 对后台广播/前台服务更严（helper 的 KEY_DOWN/KEY_UP 广播建议改成显式 package 广播）；HIDL 仍支持；同 SoC 有现成参考：**Redmi 9A（MT6765，Android 11 vendor R，prebuilt 4.19.127）非官方 LOS 20** 已跑通全套硬件（`0xlim/redmi9a-lineageos20-maintenance`，含安全/加密/相机/VoLTE 补丁） | **最优投入产出比**；下一步若继续就做它 |
| **21.0** | 14 / 34 | ⭐⭐ 中/难 | 同上 keycode 冲突；Android 14 对旧 HIDL/HWC 2.1/keymaster 4.0 更挑；VNDK30 仍需外部补丁；4.19.127 冻结内核需看 14 是否有新内核要求（4.19 有社区先例：**DOOV M2（MT6762V/mt6765）非官方 LOS 21，4.19.191 OSS 内核 + 自写 LCM/触控/相机驱动 + MTK IMS**）；参考价值大，但它有开源内核/驱动，我们没有 | 需要先 GSI 验证旧 vendor 能否撑住 |
| **22.1 / 22.2** | 15 / 35 | ⭐ 低/实验 | Android 15 **弃用 VNDK**（需旧 vendor 补丁/快照，参考 InkLineOS 的 VNDK 28–30 + linkerconfig + `base-vndk30.diff` 组合）；HIDL 支持进一步弱化；4.19 有社区先例（Mi 8 LOS 22.2，4.19）但人家的内核在维护，我们的 4.19.127 冻结 | 只建议先做 GSI 冒烟，不建议直接源码移植 |
| **23.0 / 23.2** | 16 / 36 | ⭐ 极低（源码）/ 可 GSI 试验 | LineageOS 23 官方：Android 16 需要 Linux 5.4+，必要特性已 backport 到 4.14；4.19 需内核补丁，而我们无内核源码；VNDK 移除、HIDL 相机/AIDL 化等；但 **MisterZtr LineageOS GSI（23.2，Android 16）明确写了 “Added support for Android 11 vendors”**；InkLineOS（Android 11 vendor + 4.19 kernel 的 HiSense A9）用 VNDK 28–30/linkerconfig 补丁 + TrebleDroid/MisterZtr 跑通 LOS 23.2 GSI | 只做 GSI 试验；源码适配基本被内核源码卡死 |
| 24.x | 17 / 37 | ❌ | 太新，无 4.19 支持，需求/兼容成本过高 | 不评估 |

## 3. 关键发现：扫描键补丁在新版本上的冲突

已核对 LineageOS `frameworks/native/include/android/keycodes.h` 各分支：
- `lineage-19.1`：289–292 **未被占用**（最后到 288）→ 原 Phase 4 的补丁（`AKEYCODE_SCAN=289...SCAN_2=292` + `InputEventLabels.h` + `KeyEvent.LAST_KEYCODE` + `PhoneWindowManager` 广播）可基本原样 rebase。
- `lineage-20.0` / `21.0` / `22.2` / `23.0`：**289–292 已被 Google 定义为 `AKEYCODE_VIDEO_APP_1..4`**（293–304 等也被占）。
  - 不能再新增/重定义 289–292；
  - 方案 A（改动小）：`mtk-kpd.kl` 把 250/251/252/253 映射成 `VIDEO_APP_1..4`，在 `PhoneWindowManager.interceptKeyBeforeQueueing` 里提前拦截 289–292 并广播 `com.android.hc11.KEY_DOWN` / `com.android.hc.KEY_UP`（helper 收到 289–292 原样工作，APK 不用改）；注意会接管这几个标准“视频应用”快捷键（本机无影响）；
  - 方案 B：用大于 309 的自定义 keycode（或新标准空位）并修改 helper APK（smali 常量）——需要重新签名 APK，麻烦一点。
  - 还要处理 Android 12+ 后台广播限制：当前 framework 是无显式包名的 `sendBroadcast`，在 18.1 已打 `Background execution not allowed` 警告但 helper 仍收到；新版本建议改为显式 `intent.setPackage("com.hc.hckeyboardhelper")` 或 `FLAG_RECEIVER_FOREGROUND`，保证 KeyDownReceiver 必达。

## 4. VNDK 30 / 旧 vendor 在新时代 Android 的通用做法（可复用参考）

1. **VNDK 30 快照 / vndk 支持**：
   - Android 11 vendor 需要系统侧带 VNDK 30（`ro.vndk.version=30`，非 lite）。
   - 参考 `AndreyGladkov/InkLineOS`（Android 11 vendor + 4.19 跑 LOS 23.2 GSI）：组合使用 TrebleDroid + MisterZtr 的补丁、`packages/modules/VNDK`（VNDK 28–30）、`system/linkerconfig` 以及 `device/phh/treble` 的 `base-vndk30.diff`；没有这些 Android 11 vendor 起不来。
   - 源码移植时（LOS 19/20/21）：需要把同类 VNDK30 快照/linkerconfig 补丁合入系统构建；`device-phh-treble`/TrebleDroid 是现成参考。
2. **HIDL HAL 兼容**：Android 12/13 对 Android 11 HIDL HAL 友好；14 开始收紧；15/16 需更多 shim/补丁（DOOV M2 的 LOS21 已经包含 `com.mediatek.ims`、AOSP sensors SubHAL、`libstagefright_foundation` shim 等大量适配）。我们的 vendor HAL 更旧（keymaster 4.0、composer 2.1），越往上越危险。
3. **内核**：Android 16（LOS 23）官方要求 5.4+（必要特性 backport 到 4.14+），4.19 仅仅“可能有补丁支持”；且 4.19.127 是 2023 年冻结的 MTK BSP，不像 Lineage 维护的 kernel 会持续回溯安全/兼容补丁。**没有内核源码前，LOS 23 源码适配基本不可行；LOS 22 也高风险**。

## 5. 社区先例与参考（可直接借鉴的代码/补丁）

| 项目 | 设备/SoC | 系统/内核 | 借鉴点 |
|---|---|---|---|
| `0xlim/redmi9a-lineageos20-maintenance` | Redmi 9A（MT6765） | LineageOS 20 / Android 13，prebuilt 4.19.127，Android 11 vendor R | MT6765+旧 vendor 跑 LOS20 的补丁：legacy kernel headers、MTK power 初始化、WiFi link stats、SELinux/FBE；验证了硬件全可用可行性 |
| `TrissElan/doov-m2-lineage-21` | DOOV M2（MT6762V/MT6765） | LineageOS 21 / Android 14，4.19.191 OSS 内核 | LOS21 on MT6765 全栈参考：自写 panel/touch/charger 驱动、MTK IMS/VoLTE、sensors SubHAL、Codec2 shim、FBE/Enforcing；也说明缺少内核源码时要自写大量驱动 |
| `MisterZtr/LineageOS_gsi` | 通用 GSI | LineageOS 23.2 / Android 16，**明确支持 Android 11 vendor** | 先拿它的 GSI 做新版冒烟试验的最省事入口 |
| `AndreyGladkov/InkLineOS` | HiSense A9（Android 11 vendor，kernel 4.19） | LineageOS 23.2 GSI / Android 16 | 证明 Android 11 vendor + 4.19 kernel 可借 VNDK 28–30/linkerconfig/Gsi 补丁跑 LOS 23.2 GSI；有完整补丁列表 |
| `rawflux/redmi9a-dandelion`、`oldregime/redmi9a-dandelion-toolkit` | Redmi 9A | Android 14/13/11 | MT6765 刷 Android 14 的经验；GSI 失败常见原因（32/64 ABI、eBPF、super 表、AVB） |
| `LineageOS/android_device_motorola_mt6765-common` | Motorola MT6765 | 官方分支到 lineage-24.0 | MT6765 平台在新 Lineage 上的设备树写法（但它的 vendor/内核更新，不直接适用） |

## 6. 建议路线（按投入产出排序）

### 第 1 步：GSI 冒烟测试（不碰源码，先看旧 vendor 撑得住哪一代）
目标：用现成 GSI 逐个试 `19.1 → 20 → 21 → 22.2 → 23.2`，每个只需组 super + 刷 system 一次，失败就刷回 `super_new6`。
- 候选：AndyYan 的 LineageOS 19.1 GSI（Android 12）/ LineageOS TD-based（13/14）；**MisterZtr LineageOS GSI 23.2（Android 16，标称支持 Android 11 vendor）**；也可顺带测试 phh/TrebleDroid AOSP GSI 作对照。
- 需要的改动：
  - 把 GSI 的 `system.img` 放进 super（现有 system 区只有 ~948 MiB，GSI 通常 1.5–2.5 GiB，需要把 `super` 的 `system_a` 扩到 2–2.5 GiB；`main_a` 总上限 4,292,870,144，现有其余 4 个分区合计 3.29 GiB，需要去/缩 product/system_ext 或重排；可以先用 `super_new4` 的布局或删除/缩小 product/system_ext 测试）；
  - GSI 用 `system` 单分区（无/不同 system_ext），我们当前 boot 的 fstab 会尝试挂 `system_ext_a`/`product_a`，测试 GSI 时需要临时用匹配的 fstab/boot 或直接用 stock boot/stock 18.1 boot 配合 GSI 的系统结构（先查 GSI 是否包含 system_ext）；
  - vbmeta 保持 flags 3（已刷 `vbmeta_a`/`vbmeta_system_a` 禁用校验）；userdata 需清（换系统 FBE 不兼容），`super_new6` 备份 + 数据备份先做。
  - GSI 里不会带我们的扫描键补丁/helper/Nfc 定制，所以只看**开机、显示/SF、触摸、WiFi、蓝牙、音频、相机、传感器、ADB**，不看扫描头。
- 判定：哪个版本 GSI 能稳定过开机+显示+触摸+WiFi/音频/相机，就把它定为源码移植目标；如果 20/21 能过而 22/23 不行，也合理。

### 第 2 步：源码移植（GSI 通过后再做）
- 首选 **LineageOS 20（Android 13）**：基于现有 device-tree 复制一份 `device-tree-los20`：
  1. 合入 VNDK30/linkerconfig 补丁（参考 phh/TrebleDroid/InkLineOS）；
  2. 重打扫描键补丁（按 §3 方案 A/B，处理 289–292 冲突 + 显式广播）；
  3. 处理构建系统变化（flatten APEX、recovery-as-boot、fstab/product/system_ext 布局）；
  4. 复用 Phase 4 的 helper APK/`libNlscan*`/iodev sepolicy、NfcNci；
  5. 先 boot/system/product/system_ext 构建，bootloader fastboot 刷 super，逐项硬件如 18.1 验证。
- 备选 **LOS 19.1**：与 18.1 最接近、扫描补丁几乎不用改；如果只想稳定升级一个大版本且不在意 EOL，可先做它积累经验。
- **LOS 21**：等 LOS20 成功后再评估；重点先验证 HWC 2.1/keymaster 4.0/HIDL 兼容性和 4.19.127 内核能否过 init（也许需要少量内核配置/补丁，但无内核源码时只能看运气）。
- **LOS 22.2/23.2**：在没有内核源码的情况下只停留在 GSI 试验；若将来拿到内核源码，再评估 22/23 的补丁（4.19 有理论可能，但需要内核维护与 HIDL/VNDK 适配）。

### 暂不做
- 不再花时间找精确内核源码（已搁置，等将来真的需要 KernelSU/exFAT/新内核时再按 `kernel-research/gpl-request-template.txt` 联系厂商）。
- 不直接上 LOS 22/23 源码移植；不在没有 GSI 验证前大规模改 device-tree。
