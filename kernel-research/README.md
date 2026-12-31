# HC600S 内核源码调研（2026-12-31）

## 1. 本机内核事实（从设备/备份提取）

| 项 | 值 |
|---|---|
| Kernel | `Linux localhost 4.19.127 #17 SMP PREEMPT Thu Jul 20 18:42:13 CST 2023 aarch64` |
| 编译器 | Android clang 11.0.1 (6443078 based on r383902)，LLD 11.0.1；`CONFIG_CLANG_VERSION=110001` |
| 厂商版本串 | `alps-mp-r0.mp1-V8.87_lentek.r0mp1.k61v1.64.bsp_P1` |
| BSP 分支 | `alps-mp-r0.mp1`（Android 11 / SDK 30 / MT6765） |
| 平台 | `CONFIG_MTK_PLATFORM="mt6765"`，`CONFIG_MACH_MT6765=y`，`ro.board.platform=mt6765` |
| 工程 | **`CONFIG_ARCH_MTK_PROJECT="k62v1_64_bsp"`**（注意：版本串里写的是 k61v1，但内核工程是 k62v1_64_bsp） |
| 模块 | `CONFIG_MODULES=y`、`CONFIG_MODVERSIONS=y`（vendor 的 wlan/bt/gps 等 .ko 对内核 vermagic/符号 CRC 敏感，自编内核必须考虑兼容性） |
| 配置文件 | `kernel-research/hc600s-config-4.19.127.txt`（`/proc/config.gz` 解压，完整配置） |
| 硬件定制驱动（配置里可见） | `CONFIG_CUSTOM_KERNEL_LCM="HSD3_97IPS JD9161_BOE_IPS_3_97"`；`CONFIG_CUSTOM_KERNEL_IMGSENSOR="gc5035_mipi_raw gc8034_mipi_raw cm60_mipi_raw"`；`CONFIG_TOUCHSCREEN_MTK_FOCALTECH=y` + `CONFIG_TOUCHSCREEN_MTK_GSLX680=y`；`CONFIG_MTK_AUTO_DETECT_ACCELEROMETER=y`；`CONFIG_NFC_ST54_SPI=y`；`CONFIG_MTK_CLKBUF_NFC=y` |
| DTB 里的定制节点 | `cw_scannerctrl`（`compatible = "mediatek,mt6763-cw_scannerctrl"`，路径 `/cw_scannerctrl`）；扫描头另有 `/dev/iodev`（Phase 4 用过） |

## 2. 查找结论：**没有公开的 HC600S / lentek 精确源码**

已查渠道：
- Web 搜索：`HC600S` / `lentek` / `k61v1.64.bsp` / `alps-mp-r0.mp1-V8.87` / `k62v1_64_bsp kernel` 等
- GitHub repo 搜索：`HC600S`=0、`lentek mt6765`=0、`k62v1_64_bsp kernel`=1（无关 dump）
- Sourcegraph 全局代码搜索：`HSD3_97IPS`、`JD9161_BOE_IPS_3_97`、`cw_scannerctrl`、`lentek.r0mp1` 均 **0 命中**
- 公开产品资料：型号名 **HC600S** 见于 **深圳市信联智能识别技术有限公司（Xlioniote / 信联智能）** 产品页（`https://hcpda.cn/shows/9/23.html`，联系页 `/lists/5.html`）；同一 4.0 寸 MT6762 规格族也以 **SP-HC600S** 出现在 **深圳市讯鹏科技有限公司（Sunpn / 讯鹏科技）** 的选型手册与规格书（`sunpn.cn`）。本机 `ro.product.model=HC600S`，2023-07 stock 固件与 2023-V1 SP-HC600S 规格书更接近（见 `DEVICE-IDENTITY.md`）。两家公司之间的代工/渠道/授权关系未见公开说明，本项目不作断言。两个官网均未找到 GPL/源码下载入口，公开资料只有 SDK / 规格书
- 同 BSP 的公开线索：`alps-mp-r0.mp1-V8.87_even...k61v1.64.bsp_P2` 出现在 Unihertz 设备上；`lentek` 只查到老平板（egopad ES10，Android 10，q0.mp1）；都不是 HC600S 源码

结论：**精确源码只能向设备/固件提供方按 GPLv2 索取**（购买渠道、HC600S 产品页所示公司或 SP-HC600S 目录所示公司均可先联系；关系未确认）；同时可以拿同 BSP 的公开 MT6765 Android 11 4.19.127 源做“近似源码”路线，但会缺 HC600S 的板级定制驱动（见 §4）。

## 3. 公开的近似源码候选（4.19.127，已核对部分文件）

| 仓库 | 分支 | Kernel | 匹配点 | 备注 |
|---|---|---|---|---|
| `oppo-source/android_kernel_oppo_mt6765` | `oppo/mt6765_r_11.1.4_a16` | **4.19.127** | 官方厂商开源（OPPO A16/A16s/A16k/A16e/A54 ColorOS 11.1.4，2022-07 同步）；有 `arch/arm64/configs/k62v1_64_bsp_defconfig`、`k61v1_64_bsp_defconfig`、`arch/arm64/boot/dts/mediatek/k62v1_64_bsp.dts`；`MTK_PLATFORM="mt6765"`、`ARCH_MTK_PROJECT="k62v1_64_bsp"` | 有 gc5035/gc8034 相机、st21nfc/st54 NFC、focaltech 触控；**缺** HC600S 的 LCM、扫描头、cm60 |
| `JamiKettunen/android_kernel_duoqin_mt6761` | `android-11.0` | **4.19.127** | 社区维护（Duoqin F21 Pro 替代内核，基于 ALPS 4.19.127）；有 k62v1_64_bsp + k61v1_64_bsp dts/defconfig；**k62v1_64_bsp_defconfig 与 OPPO 的逐字节相同**（sha256 `9629fbdf…cddaa`） | 有大量 F21 Pro 补丁；同样缺 HC600S 定制驱动 |
| `realme-mediatek-dev/android_kernel_realme_mt6765` | `android-11.0` | 4.19.133（比本机新 6 个小版本） | realme C11/C12/C15（`k65v1_64`），有 k61/k62 dts/defconfig | 版本不完全一致 |
| `rabbit-hmi-oss/android_kernel_rabbit_mt6765` | `r1` | 4.19.191 | MT6765 通用 ALPS（Rabbit R1） | 版本偏新 |
| `KrutosVIP/generic_kernel_mediatek_alps` | `4.19.191_mt6765` | 4.19.191 | 通用 ALPS MT6765 | 版本偏新 |
| `dandelion64-Archives/android_kernel_mediatek_mt6765g` | `android-11.0` | 4.19.127 | 社区 WIP | 目录结构与常规不同（arch/arm64/configs 路径 404），未细查 |
| `Jaguarfrr/android_kernel_lge_mdh40lm` | `master` | 4.19.127 | LG K61（MT6765） | 未细查（GitHub API 限流） |

> 已把 OPPO/Jami 的 `k62v1_64_bsp_defconfig` 存到本目录（`oppo-k62v1_64_bsp_defconfig.txt`、`jami-k62v1_64_bsp_defconfig.txt`，两文件哈希相同）。
> 已在 WSL `hc600s-build:/home/builder/kernel-src-research/{oppo,jami}` 做了 `git clone --filter=blob:none --no-checkout --depth 1`（只拉 tree，用于 `git ls-tree` 对比，未 checkout 全量源码）。
> 对应 tree 文件：`{\oppo,\jami}-tree.txt` 在 WSL 那侧；检索结果：两个树里都没有 `HSD3_97IPS` / `JD9161_BOE_IPS_3_97` / `cw_scannerctrl` / `iodev` / `cm60`。

## 4. 近似源码缺什么（为什么不能直接拿来启动）

1. **LCM 驱动缺失（最关键）**：HC600S 配置要 `CONFIG_CUSTOM_KERNEL_LCM="HSD3_97IPS JD9161_BOE_IPS_3_97"`，对应 `drivers/misc/mediatek/lcm/<name>/`。OPPO/Jami 树里各只有 286/几十个 LCM 驱动，没有这两个；用本机 config 直接 `make` 会因缺驱动目录/符号失败；就算临时去掉，开机也会黑屏/无显示。
   - 参考：公开 MTK 源里有大量同类 JD9161/BOE LCM 驱动（如 `jd9161_*`、`xingbangda_jd9161z_fwvgap_dsi_vdo_boe545` 等），理论上可照着写一个兼容 `JD9161_BOE_IPS_3_97` 的 LCM 驱动，但需要屏幕初始化序列（可从 stock kernel 二进制/寄存器序列或靠试验逆出），工作量大且有变砖/黑屏风险。
2. **扫描头定制驱动缺失**：DTB 有 `mediatek,mt6763-cw_scannerctrl` 节点，运行时有 `/cw_scannerctrl`、`/dev/iodev`；OPPO/Jami 树里没有 `cw_scannerctrl`/`iodev` 驱动源码 → 自编内核会失去扫描头供电/触发/控制（Phase 4 全部白做）。
3. **相机 `cm60_mipi_raw` 驱动缺失**：配置里有 `cm60_mipi_raw`；OPPO/Jami 只有 `gc5035`/`gc8034` 等通用传感器。
4. **vendor .ko 兼容性**：stock 内核 `CONFIG_MODVERSIONS=y`，vendor 的 `wlan_drv_gen4m.ko`、`bt_drv.ko`、`gps_drv.ko`、`wmt_drv.ko` 等由原厂源码+同一 config 编译。改用近似源码重编内核后，必须核对 vermagic + `Module.symvers` 符号 CRC，否则 WiFi/BT/GPS 模块加载失败（可用 `modprobe`/dmesg 验证）。编译工具链也要尽量用 Android clang 11.0.1 (r383902)。
5. **触控**：配置要 `FOCALTECH` + `GSLX680`；OPPO 树有 focaltech，GSLX680 需确认（两树 grep 未见 gslx680 路径，可能在 `drivers/input/touchscreen/mediatek/` 另名）。

## 5. 建议的下一步

### A. 先向厂商索取精确 GPL 源码（首选）
向你取得设备/固件的供应商，或公开产品页所示公司（Xlioniote 联系页 `https://hcpda.cn/lists/5.html` / 阿里店铺 `hcpda.en.alibaba.com`；Sunpn 联系页 `https://www.sunpn.cn/contact`）提交 GPLv2 源码请求，附上：
- 设备型号：HC600S
- 版本串：`alps-mp-r0.mp1-V8.87_lentek.r0mp1.k61v1.64.bsp_P1`
- 内核：`Linux 4.19.127 #17 SMP PREEMPT Thu Jul 20 18:42:13 CST 2023 aarch64`，Android 11 / SDK 30
- 明确要求：**与出货固件对应的完整内核源码**（含 `arch/arm64/configs/k62v1_64_bsp_defconfig`、`arch/arm64/boot/dts/mediatek/`，以及 `drivers/misc/mediatek/lcm/` 的 HSD3_97IPS、JD9161_BOE_IPS_3_97，`cw_scannerctrl` / `iodev` 扫描头驱动，`cm60_mipi_raw` 相机驱动，和相应 defconfig/Kconfig/Makefile）+ 编译工具链版本/说明。
- 依据：Linux 内核 GPLv2 要求向二进制接收者提供对应源码。
- 模板：`kernel-research/gpl-request-template.txt`

### B. 并行做“近似源码”可行性验证（自担风险，需保留 boot_a 备份/回滚）
1. 用 OPPO A16 源码（官方、4.19.127、k62v1_64_bsp）或 Jami 源码拉全量（删掉 `--filter=blob:none --no-checkout`，浅克隆 + checkout）。
2. 把 `kernel-research/hc600s-config-4.19.127.txt` 放到源码树，先做 `make ARCH=arm64 k62v1_64_bsp_defconfig` + 用我们 config 的差异做 `olddefconfig`；记录缺哪些目录/符号（预期 LCM/扫描头/cm60）。
3. 若继续推进：需要补齐上述缺失驱动（LCM 可参考公开 JD9161 驱动移植；扫描头 iodev 驱动可考虑从 stock 内核逆向/或改用原厂内核）；然后编译 `Image.gz-dtb`（或只 `Image` + 原厂 dtb/dtbo），用 `tools/mkbootimg` 同样的 base/offsets 重打 boot，先只刷 `boot_a` 测试（保留 Phase 4 boot 作回滚）。
4. 验证 WiFi/BT/GPS 模块能否加载（`dmesg | grep -E "module|vermagic|disagrees"`），以及是否值得继续。

### C. 不依赖内核源码的替代方案（评估）
- exFAT：当前 FAT32 已可用；若必须要 exFAT，可评估 userspace `exfat-fuse`/`mount.exfat`（vold 需适配）而非改内核。
- KernelSU/内核模块：仍必须以拿到内核源码（精确或可编译的近似源）为前提。
