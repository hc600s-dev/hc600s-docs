# aospdtgen 生成骨架的说明与待修正项

## 生成方式

- 工具：`aospdtgen 1.2.1`（PyPI，在 Windows 上 `pip install --target` 下载纯 Python 包，再拷进 WSL `~/hc600s/pylibs`）
- 因 WSL 直连 GitHub 不通：在 Windows 用代理下载 `AIK-Linux-mirror` 到 `~/hc600s/AIK`，
  并把 `sebaubuntu_libs/libaik/__init__.py` 的 `Repo.clone_from(AIK_REPO, self.path)` 改为本地 `copytree`
- 输入 dump 视图：`~/hc600s/dtgen_dump/`
  - `system` → `~/hc600s/dump/system/system`（即 system_a 里的 `/system`）
  - `vendor` → 指向 `~/hc600s/dump/vendor` 的逐项符号链接（`vendor/etc` 里排除了 `fstab.enableswap`、`fstab.mt6762`，避免 Fstab 解析挑错文件）
  - `product` → `~/hc600s/dump/product`
  - `system_ext` → `~/hc600s/dump/system/system/system_ext`
  - `boot.img` = `boot_a.img`，`dtbo.img` = `dtbo_a.img`
- 运行：`PYTHONPATH=~/hc600s/pylibs python3 -m aospdtgen dtgen_dump -o device_tree_out`
- 工作区 `device-tree-skeleton/` 是**文本文件副本**（tar 排除 `prebuilts/`）。
  二进制 prebuilts 留在 WSL `~/hc600s/device_tree_out/prebuilts/`：
  - `kernel` = 10,961,200 B（从 boot_a.img 拆出，与 boot header kernel_size 一致）
  - `dtb.img` = 108,253 B（附随内核的 DTB，从 boot_a.img 拆出）
  - `dtbo.img` = 8,388,608 B（= `dtbo_a.img`）
  - kernel 超过 10 MB，按工作区规则不放进 `06-projects/`；如需归档放 `08-backups/hc600s/`。

## 生成器输出里**必须修正**的项

| # | 生成值 / 现状 | 应改为 / 说明 | 依据 |
|---|---|---|---|
| 1 | `BOARD_SUPER_PARTITION_SIZE := 9126805504` | `4294967296` | `super` 实际 4 GiB；生成器模板硬编码占位并标了 `# TODO` |
| 2 | `BOARD_SUPER_PARTITION_GROUPS := hc600s_dynamic_partitions` | `main` | LP metadata 里组名是 `main_a` / `main_b`（模板自动加 `_a/_b`） |
| 3 | `BOARD_HC600S_DYNAMIC_PARTITIONS_PARTITION_LIST := vendor system product` | `BOARD_MAIN_PARTITION_LIST := system vendor product` | 组名改为 `main` 后变量前缀随之变为 `BOARD_MAIN_*` |
| 4 | `BOARD_HC600S_DYNAMIC_PARTITIONS_SIZE := 9122611200` | `BOARD_MAIN_SIZE := 4292870144` | LP group `main_a` maximum_size = 4,292,870,144 |
| 5 | 无 `metadata` 分区标记 | 加 `BOARD_USES_METADATA_PARTITION := true`（并按 LOS 18.1 确认） | fstab 有 `/metadata`（`md_udc`），VAB `checkpoint=block` + `keydirectory=/metadata/vold/...` |
| 6 | 只打包 `fstab.mt6765` 到 `first_stage_ramdisk/`（`PRODUCT_COPY_FILES` 仅一行） | **同时打包 `fstab.mt6762`**（内容相同） | 运行时 `ro.hardware=mt6762`（not mt6765）；first-stage 找 `fstab.${ro.hardware}`。stock ramdisk 两份都有 |
| 7 | `BoardConfig.mk` 引用 `system_ext.prop`、`odm.prop` | 生成器**没生成**这两个文件 → 新建（stock system_ext/odm 只有 build-id 类 prop，可先空文件）或删掉对应 `TARGET_*_PROP` 行 | `ls device_tree_out/*.prop` 只有 product/system/vendor |
| 8 | `DEVICE_PATH := device/hc600s/HC600S`，`lineage_HC600S.mk`，`PRODUCT_MANUFACTURER := hc600s` | 建议统一成小写 codename（如 `device/hc/hc600s` + `lineage_hc600s.mk`），`PRODUCT_MANUFACTURER := HC600S` | Lineage 惯例 & stock `ro.product.manufacturer=HC600S`；生成器把 manufacturer 小写化了 |
| 9 | `PRODUCT_BUILD_PROP_OVERRIDES` 里用旧指纹 `TIGERS/TIS001_S4/...:10/...` | 改成真实 `HC600S-user 11 HC600S 20211007.160812 release-keys` 或直接去掉指纹覆盖 | stock 指纹是 Android 10 旧值，别带进新 ROM |
| 10 | `BOARD_USES_RECOVERY_AS_BOOT := true` | 先保留并在 LOS 18.1 验证 | 无 recovery 分区、boot ramdisk 是 recovery 形态；需确认 LOS 18.1 对 A/B+VAB 的 recovery 打包方式 |
| 11 | `BOARD_AVB_ENABLE := true` + `--flags 3` | 按 stock vbmeta 链（vbmeta / vbmeta_system / vbmeta_vendor）核对；bring-up 可先按需禁用 verity/verification | stock AVB 1.1，有 `vbmeta_system_a`、`vbmeta_vendor_a` |
| 12 | 没有 `sepolicy/`、file_contexts、overlay 等 | 后续补：custom 节点（scanhead/cw_scannerctrl/iodev/ttysWK）、显示 density/overlay、按键 kl；首版可 permissive | 见 `analysis/phase1-vendor-system-inventory.md` |
| 13 | `proprietary-files.txt` 有 1,320 条 / 37 节；`device.mk` 继承 `vendor/hc600s/HC600S/HC600S-vendor.mk` | **保 vendor 路线不需要构建 vendor**：这棵树目前只是"完整抽 blob"路线的原料；需要 `extract-files.py`/`setup-makefiles.py` 生成 vendor tree 才可用 | aospdtgen 输出 |
| 14 | `TARGET_KERNEL_SOURCE := kernel/hc600s/HC600S`、`TARGET_KERNEL_CONFIG` 残留 | `TARGET_FORCE_PREBUILT_KERNEL := true` 下用 `TARGET_PREBUILT_KERNEL/DTB/DTBO`；这两行可删或留待内核源码 | 生成器模板 |
| 15 | `OVERRIDE_TARGET_FLATTEN_APEX := true` | 审核是否需要（生成器对非标准 APEX 的兜底）；LOS 18.1 一般可按默认 | 生成器模板 |
| 16 | stock 无独立 `system_ext` 分区、fstab 无 `/system_ext` 挂载 | LOS 18.1 默认可能产出独立的 `system_ext` 镜像/分区：要么合进 system，要么在 super 里加 `system_ext_a` 逻辑分区并改 fstab/vbmeta | `analysis/phase1-super-and-partitions.md`、fstab |

## 生成器做对/可直接用的部分

- `BOARD_BOOT_HEADER_VERSION := 2`、`BOARD_KERNEL_BASE := 0x40078000`、`BOARD_KERNEL_PAGESIZE := 2048`、
  `BOARD_KERNEL_CMDLINE := bootopt=64S3,32N2,64N2 buildvariant=user`、`BOARD_KERNEL_SEPARATED_DTBO`、prebuilt dtb/dtbo。
- `AB_OTA_UPDATER := true`、`PRODUCT_USE_DYNAMIC_PARTITIONS := true`、inherit `virtual_ab_ota.mk`、`update_engine` 相关包。
- `TARGET_ARCH arm64` / `TARGET_2ND_ARCH arm` / `cortex-a53`（stock props 也是 cortex-a53）。
- `TARGET_SCREEN_DENSITY := 230`、`PRODUCT_CHARACTERISTICS := tablet`、`PRODUCT_SHIPPING_API_LEVEL := 30`、`VENDOR_SECURITY_PATCH := 2021-08-05`。
- `rootdir/etc/` 已把 vendor 的 `init.hw` 与 ramdisk 的 `init.recovery.*.rc` 都收进来（`mt6762` 与 `mt6765` 两份均在）。
- `system.prop` / `vendor.prop` / `product.prop` 已按 stock build.prop 过滤生成；`manifest.xml` 为 vendor VINTF 清单。

## 建议的下一步

1. 在 WSL 里新建 `device/hc/hc600s/`（或选定 codename），按上表 1–10 修正 `BoardConfig.mk` / `device.mk`。
2. 把 `rootdir/etc/fstab.mt6762`（与 mt6765 相同）补进 `device.mk` 的 `PRODUCT_COPY_FILES` 和目标包。
3. 决定 Phase 2 用 GSI 还是直接用这套树出 `boot.img + system.img`；详见 `07-docs/runbooks/hc600s-lineage-port.md`。
