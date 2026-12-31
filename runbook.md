# HC600S 适配 LineageOS runbook

- 设备：HC600S（MT6762V/WB，`k62v1_64_bsp`，`ro.board.platform=mt6765`）
- 日期：2026-12-30（Phase 1 完成）
- 目标：**LineageOS 18.1（Android 11）**，**保 vendor 换 system**，后续再考虑 19.1/20/21
- 相关：`06-projects/hc600s-probe/device-info-20261230.md`（Phase 0 设备信息）、
  `06-projects/hc600s-lineage/`（Phase 1 产出）、`08-backups/hc600s/full-20261230/`（解锁前整盘备份）

> 本文为公开脱敏版。原始 `logs/`、整机/分区备份含设备唯一标识（序列号/cmdline/MAC 等）与厂商二进制，仅保留在本机，不随文档公开。

---

## 1. 现状速查（2026-12-30）

| 项 | 值 |
|---|---|
| SoC / 平台 | MT6762V/WB，`ro.board.platform=mt6765`，`ro.board.platform` 对应 `k62v1_64_bsp`，8×Cortex-A53，GPU PowerVR Rogue（`libGLES_meow.so`、`rgx.fw`） |
| 系统 | Android 11 / SDK 30 / VNDK 30 / `ro.treble.enabled=true` |
| 分区方案 | A/B（`slot a` 活动）+ Virtual A/B（`ro.virtual_ab.enabled=true`）+ 动态分区（`super` 4 GiB） |
| super 逻辑分区 | `main_a`: `system_a` 1,316,200,448 B / `vendor_a` 304,119,808 B / `product_a` 172,396,544 B；`main_b` 只有 64.9 MiB 的空壳 `system_b`，**slot b 不可引导** |
| 无独立分区 | `system_ext` 烘焙在 system 内（`/system/system_ext`，212 MB）；`odm` 在 vendor 内（`/vendor/odm`）；无 `recovery`、无 `vendor_boot`（全 0） |
| boot | header v2，kernel 10,961,200 B，ramdisk 9,244,987 B（gzip cpio，**recovery 形态**），page 2048，base 0x40078000，cmdline `bootopt=64S3,32N2,64N2 buildvariant=user`；附带 DTB 108,253 B；`dtbo_a` 有效 8 MiB |
| 硬件名 | cmdline `androidboot.hardware=mt6765`，但运行时 **`ro.hardware=mt6762`**；mt6762/mt6765 两套 fstab 与 init rc 内容相同，**两套都要提供** |
| 屏幕 | 480×800，230 dpi，`ro.build.characteristics=tablet`，`qemu.hw.mainkeys=1` |
| 内存 | ~1.82 GB RAM |
| 输入 | 触摸 `mtk-tpd`（480×800 + MENU/BACK/HOME）、虚拟键 `mtk-tpd-kpd`、物理键盘 `mtk-kpd`（数字/F1–F10 等）、`odm:gpio_keyad@0`（0xfb/0xfd 疑似扫描触发键）、`HALL_DEV`×2、`mtk-pmic-keys`、耳机 `mt63xx-accdet` |
| 定制外设 | 扫描头：`scanhead` sysfs、`/dev/iodev`、`/dev/cw_scannerctrl`（SELinux `cw_scannerctrl_device`）、`ttysWK0..3`、`ScreenComm`；用户态依赖 `initbarcode`、`com.hc.hckeyboardhelper`、保力系统等原厂 App |
| 解锁状态 | bootloader 已解锁（`flashing unlock` 完成）；`verifiedbootstate=orange`、`veritymode=enforcing`、`ro.boot.flash.locked=0`；userdata 已清 |
| 原厂安全状态 | `ro.debuggable=1`、adbd=root、SELinux **Permissive**、`/system/bin/su` setuid；Lineage 后将消失（预期） |
| 备份 | 解锁前 `mmcblk0.full.img`（15,634,268,160 B，SHA256 `0043d46f…ba5e`）+ 47 分区 + boot0/1 + `data_parts/`；另 `scatter.txt`（参考，未用 SP Flash Tool 验证） |

组件兼容性结论（详见 `06-projects/hc600s-lineage/analysis/phase1-vendor-system-inventory.md`）：

- vendor 是标准 Android 11 HIDL 体系（VNDK 30），与 LOS 18.1 对齐：audio 6.0、camera.provider 2.6、sensors 2.0、health 2.1、gnss 2.1、wifi 1.0、bluetooth 1.0、graphics composer 2.1/allocator 4.0/mapper 4.0、gatekeeper 1.0、keymaster 4.0、radio 1.2/1.5 + `mtkradioex 2.2`；AIDL：lights、vibrator。
- `ro.hardware.egl=meow`、`gatekeeper/kmsetkey=beanpod` 都是原厂真实实现（`libGLES_meow.so`、`gatekeeper.beanpod.so`、`kmsetkey.beanpod.so`），不是伪装/改名陷阱。
- 原厂 `first_stage_ramdisk/fstab` 的 `/system` 项带 `avb_keys=/avb/{q,r,s}-gsi.avbpubkey` → **原生支持 GSI AVB key**，对 Phase 2 有利。
- vendor 的 `init.mt6765.rc`（=mt6762）会 import 若干 system/system_ext 下的 rc（`init.aee.rc`、`init.stnfc.rc`、`init.volte.rc`、`init.mal.rc` 等），Lineage 缺文件时 init 只警告；vendor 自身 rc 仍从 `/vendor/etc/init/` 生效。
- MTK 专有框架（`mediatek-framework.jar`、`mediatek-telephony-common` 等）只在 stock system，Lineage 没有；telephony/IMS 放在最后阶段。

---

## 2. Phase 0 / Phase 1 已完成

- Phase 0：解锁、整盘备份、分区拆分、解锁后探测（见 `06-projects/hc600s-probe/device-info-20261230.md` 第 9–10 节）。
- Phase 1（本次）：
  - [x] 解析 `super.img` LP 元数据并抽出 `system_a` / `vendor_a` / `product_a`（校验 geometry/header/tables SHA-256）
  - [x] 解出 boot_a ramdisk（gzip cpio，447 项），检查 fstab / init.rc / init.recovery / prop.default / ueventd
  - [x] 盘点 vendor HAL/VINTF/init rc/模块/固件、system/system_ext、定制硬件节点
  - [x] adb 只读采集 cmdline / mounts / dm 映射 / input 设备 / SELinux
  - [x] 用 aospdtgen 1.2.1 生成设备树骨架并列出待修正项
  - [x] 写纯 Python 抽取脚本 `tools/extract_super.py`（`--list` / `--out`，已用 product_a 的 SHA256 复核）

### 产出清单

| 路径 | 内容 |
|---|---|
| `06-projects/hc600s-lineage/README.md` | 项目索引 |
| `06-projects/hc600s-lineage/analysis/phase1-super-and-partitions.md` | LP 元数据、逻辑分区表、ext4 参数、sha256、挂载实测 |
| `06-projects/hc600s-lineage/analysis/phase1-ramdisk-boot.md` | boot 头、ramdisk、fstab、init.rc、prop、硬件名不一致 |
| `06-projects/hc600s-lineage/analysis/phase1-vendor-system-inventory.md` | VINTF、HAL、rc、固件/模块、定制硬件/输入设备、system_ext 依赖 |
| `06-projects/hc600s-lineage/device-tree-skeleton/` | aospdtgen 原始文本输出（**含错误，见 `SKELETON-NOTES.md`**） |
| `06-projects/hc600s-lineage/tools/extract_super.py` | LP super 解析/抽取脚本 |
| `06-projects/hc600s-lineage/logs/phase1-adb-*.txt` | 只读 adb 证据 |
| WSL `~/hc600s/` | 解出的镜像与文件树（不占工作区）：`dump/super/*.img`、`dump/{system,vendor,product}/`、`dump/ramdisk/`、`device_tree_out/`（含 `prebuilts/`） |

### Phase 1 已执行命令（复现用）

```bash
# --- WSL ---
# 1) 抽 super 逻辑分区（脚本用法；实际也可用 lpunpack，但 WSL 没装）
python3 06-projects/hc600s-lineage/tools/extract_super.py \
  08-backups/hc600s/full-20261230/partitions/super.img --list
python3 06-projects/hc600s-lineage/tools/extract_super.py \
  08-backups/hc600s/full-20261230/partitions/super.img --out ~/hc600s/dump/super

# 2) debugfs 解文件树（每步约数秒）
cd ~/hc600s/dump
mkdir -p system  && debugfs -R "rdump / $PWD/system"  super/system_a.img
mkdir -p vendor  && debugfs -R "rdump / $PWD/vendor"  super/vendor_a.img
mkdir -p product && debugfs -R "rdump / $PWD/product" super/product_a.img

# 3) 解 boot_a ramdisk（boot v2: page 2048, kernel 10961200, ramdisk 9244987）
python3 - <<'EOF'
import struct,gzip,os
d=open('08-backups/hc600s/full-20261230/partitions/boot_a.img','rb').read()
ks,ka,rs,ra,ss,sa,ta,pg,hv,osv=struct.unpack_from('<10I',d,8)
off=pg; off=((off+ks+pg-1)//pg)*pg
r=d[off:off+rs]
os.makedirs(os.path.expanduser('~/hc600s/dump/ramdisk'),exist_ok=True)
open(os.path.expanduser('~/hc600s/dump/ramdisk.cpio'),'wb').write(gzip.decompress(r))
EOF
cd ~/hc600s/dump/ramdisk && cpio -idmu --no-absolute-filenames < ../ramdisk.cpio

# 4) aospdtgen 1.2.1（WSL 直连 GitHub/PyPI 可用；包在 Windows 侧 pip 下载后拷入 pylibs，AIK 用本地镜像）
#    详见 device-tree-skeleton/SKELETON-NOTES.md；输出在 ~/hc600s/device_tree_out
```

> 网络备忘：WSL 直连 `github.com`/`pypi.org` 返回 200；`<WSL_HOST_IP>:7897` 代理在 WSL 内不通（Windows 侧 `127.0.0.1:7897` 正常）。

---

## 3. 设备树骨架：关键配置（已按实测修正）

aospdtgen 的输出**不能直接用**，修正表见 `06-projects/hc600s-lineage/device-tree-skeleton/SKELETON-NOTES.md`。核心差异：

```makefile
# 实测（来自 super LP 元数据）
BOARD_SUPER_PARTITION_SIZE := 4294967296
BOARD_SUPER_PARTITION_GROUPS := main
BOARD_MAIN_PARTITION_LIST := system vendor product
BOARD_MAIN_SIZE := 4292870144
BOARD_USES_METADATA_PARTITION := true

# 生成器写错/缺的
# - 生成器: BOARD_SUPER_PARTITION_SIZE := 9126805504        (模板占位)
# - 生成器: BOARD_SUPER_PARTITION_GROUPS := hc600s_dynamic_partitions
# - 生成器: BOARD_HC600S_DYNAMIC_PARTITIONS_SIZE := 9122611200
# - 生成器: TARGET_SYSTEM_EXT_PROP/TARGET_ODM_PROP 指向不存在的 system_ext.prop / odm.prop
# - 生成器: 只把 fstab.mt6765 放进 first_stage_ramdisk → 必须加 fstab.mt6762（内容相同）
# - 生成器: PRODUCT_BUILD_PROP_OVERRIDES 里是旧 Android 10 指纹 TIGERS/TIS001_S4... → 改或删
# - 生成器: device/hc600s/HC600S 大写路径、PRODUCT_MANUFACTURER := hc600s → 建议 device/hc/hc600s
```

其它已确认可沿用：boot header v2 / base 0x40078000 / pagesize 2048 / cmdline / prebuilt kernel+dtb+dtbo / `AB_OTA_UPDATER := true` / `PRODUCT_USE_DYNAMIC_PARTITIONS := true` / inherit `virtual_ab_ota.mk` / density 230 / tablet / API 30 / `VENDOR_SECURITY_PATCH := 2021-08-05` / `TARGET_2ND_ARCH := arm` + cortex-a53。

**架构待定项（Phase 2/3 开始前拍板）**：

1. **保 vendor**：不动 `vendor_a`（原厂 304 MB），只替换 system/product（及 system_ext）——推荐。
2. **system_ext 放哪**：stock 无 `system_ext` 分区（烘焙在 system 内，fstab 无挂载项）。LOS 18.1 默认会产出 `system_ext.img`：
   - 方案 A：把 system_ext 合进 system（如果所选 LOS 分支支持）；
   - 方案 B：在 super 里新增 `system_ext_a` 逻辑分区（main_a 还有 2.5 GB 空间），同时 fstab 加 `/system/system_ext` 项并处理 vbmeta_system 链。
3. **recovery**：`BOARD_USES_RECOVERY_AS_BOOT := true` 是否适用于 LOS 18.1 的 A/B+VAB（需实测）；原厂 boot ramdisk 的 `init.recovery.*.rc` 含 preloader 符号链接和 `mtk_plpath_utils`，Lineage recovery 版本需要保留同类逻辑。
4. **vendor 是否从 blob 重建**：`proprietary-files.txt`（1,320 条 / 37 节）与 `extract-files.py`、`setup-makefiles.py` 已生成，但保 vendor 路线**不需要**建 `vendor/hc600s/HC600S/HC600S-vendor.mk`；只有"完整重建 vendor"路线才用。

---

## 4. Phase 2：GSI 试水（下一步，先验证 vendor 能否伺候新 system）

目标：用 **LineageOS 18.1 GSI（arm64_ab，64 位 binder，A/B）** 替换 `system_a`，原厂 boot/vendor/product/dtbo 不动，看能否开机、触摸/WiFi 等是否工作。

### 4.1 前置检查（不刷机）——**已实测（2026-12-30）：fastbootd 可用**

实测流程与结果（完整日志：`logs/fastboot-getvar-all-20261230.txt`、`logs/fastbootd-getvar-all-20261230.txt`）：

1. `adb reboot bootloader` → `fastboot devices` 识别；`getvar all` 存 `logs/fastboot-getvar-all-20261230.txt`。
   - `product: k62v1_64_bsp`、`current-slot: a`、`slot-count: 2`、`unlocked: yes`、`secure: no`、`is-userspace: no`、`has-slot:super: no`、`partition-size:super: 0x100000000`（4 GiB）、`max-download-size: 0x8000000`（128 MB）。
   - `slot-successful:a: yes`、`slot-unbootable:b: no`（但 b 槽只有空壳 system_b）。
2. `fastboot reboot fastboot` → 17 s 后进入 **fastbootd**（stock ramdisk 里的 userspace fastboot）：
   - `is-userspace: yes`、`current-slot: a`、`max-download-size: 0x10000000`（256 MB）、`snapshot-update-status: none`。
   - 逻辑分区可见：`is-logical:*:yes`；`partition-size:system_a: 0x4E73A000`（1,316,200,448）、`vendor_a: 0x12208000`（304,119,808）、`product_a: 0xA469000`（172,396,544）、`vendor_b/product_b: 0x0`、`system_b: 0x40E8000`（68,059,136）。
3. `fastboot reboot` → 回到 stock 系统（首次起来约 60 s，`adb` 正常，`verifiedbootstate=orange`、`slot_suffix=_a`、`veritymode=enforcing`、`flash.locked=0`，见 `logs/phase2-after-fastbootd-20261230.txt`）。

**结论：Phase 2 走 fastbootd 直刷逻辑分区，不需要 `lpmake` 重打整个 super。**

后续刷写要点（尚未执行）：

- 先确认 fastbootd 支持的操作：`fastboot getvar partition-size:system_a`；如要放大 system：
  `fastboot resize-logical-partition system_a <字节数>`（`main_a` 组内可用上限 = 4,292,870,144 − 304,119,808(vendor) − 172,396,544(product) = **3,816,353,792 B**；当前 system 1,316,200,448 B）。
- 再 `fastboot flash system <GSI system.img>`；fastbootd 会自动分块（单次 download ≤ 256 MB），支持 raw/sparse（视 fastboot 版本；GSI 若是 sparse 也可先 `simg2img`）。
- **vbmeta**：stock fstab 的 `/system` 是 `avb=vbmeta_system`（且带 GSI avb keys）。换成非 Google GSI key 签名的 system 时 dm-verity 会失败，需要把 `vbmeta_system_a`（必要时 `vbmeta_a`）用 `--disable-verity --disable-verification` 或 `avbtool make_vbmeta_image --flags 3` 刷成禁用校验；**不要碰 `vbmeta_vendor_a`**。
- **回滚**：fastbootd 下 `fastboot flash system <stock system_a.img>`（WSL `~/hc600s/dump/super/system_a.img`，SHA256 `1b1e8aca…66112`），必要时 `fastboot resize-logical-partition system_a 1316200448`；boot/vendor/product 没动，回滚只需恢复 system + vbmeta_system。
- **数据**：换系统前 `fastboot -w`（或 recovery format data）；当前 userdata 只有解锁后的 ~120 MB，若用户放了东西先另备。
- 其他分区不要动（尤其 preloader_a/b、lk_a/b、tee_a/b、md1img_a/b、nvram/nvdata/persist/proinfo 等）。

### 4.2 AVB / vbmeta 注意（**实测做法**）

- 原厂 `vbmeta_a`：flags 0，chain 到 `vbmeta_system` / `vbmeta_vendor` / `boot`；`vbmeta_system_a`：flags 0，含 system 与 product 的 dm-verity hashtree 描述符（image size/tree/FEC 正好填满分区尾部填充）；`vbmeta_vendor_a`：vendor hashtree 描述符。
- 原厂 `fstab` 的 `/system` 带 `avb_keys=/avb/{q,r,s}-gsi.avbpubkey`（支持 Google GSI key），但 Andy Yan GSI 并非该 key，且 `vbmeta_system_a` 里 stock hashtree 与新 system 不匹配。
- **实际采用（2026-12-30）**：`avbtool.py make_vbmeta_image --flags 3 --padding_size 8388608`（空 vbmeta，flags 3 = disable-verity + disable-verification，8 MiB），通过 fastbootd 刷入 `vbmeta_a` 与 `vbmeta_system_a`；**未碰 `vbmeta_vendor_a`**。bootloader unlocked（orange）下正常启动。
- `fastboot -w` 在 fastbootd 擦除了 `userdata` 与 `metadata`（p8；fstab 的 `/metadata` 实为 `md_udc` p7，未擦，GSI 仍正常加密挂载）。首次启动前建议照做。
- 回滚 stock 时把原厂 `vbmeta_a.img` + `vbmeta_system_a.img` 一并刷回，见 `analysis/phase2-gsi-smoke.md` §5。

### 4.3 通过标准 —— **已全部/部分验证（2026-12-30 成功）**

详见 `06-projects/hc600s-lineage/analysis/phase2-gsi-smoke.md`（GSI 文件/哈希/刷写记录/硬件矩阵/回滚步骤/当前设备状态）。

| 项 | 结果 |
|---|---|
| 开机 / setup wizard | ✅ `sys.boot_completed=1`，LineageOS 18.1 GSI `arm64_bvS`（`18.1-20240121-UNOFFICIAL`），480×800 230 dpi |
| 显示 / composer 2.1 / allocator 4.0 | ✅ 截图正常，服务运行 |
| 触摸 / 按键设备 | ✅ `dumpsys input` 注册 `mtk-tpd`（direct）、`mtk-tpd-kpd`、`mtk-kpd`、`gpio_keyad@0`、`HALL_DEV`×2 等（Generic.kl）；未人工点触 |
| WiFi | ✅ 扫描到附近多个 2.4/5 GHz 网络（SSID 已脱敏），wlan0 UP，vendor wifi HAL/wpa_supplicant 运行；未连接 |
| 蓝牙 | ✅ enabled / state=ON，有地址；未配对 |
| 传感器 | ✅ ACCELEROMETER（MTK）持续出数 |
| 音频 | ✅ HIDL 6.0 服务/audioserver/audio policy/soundfx 加载；未出声验证 |
| 相机 | ✅ 1 个后置摄像头，provider 2.6 MTK 加载，Camera2 App 成功连接 device 0（provider 日志正常）；预览未最终确认（屏幕休眠） |
| 电池/健康 | ✅ battery dumpsys 正常（100% / 4.384 V / 25 °C / USB） |
| 加密 / /data | ✅ `ro.crypto.state=encrypted`，/data、/metadata 正常挂载 |
| RIL / 电话 | ⚠ 无 SIM（ABSENT），`mtkfusionrild` 运行，未测通话/数据；有一条 rild AVC denial |
| SELinux | ⚠ Enforcing；31 条 avc denied：camera2/gallery 读 `exported_camera_prop` 被拒、rild 写 `vendor.sms.md.ready` 被拒等；crash buffer 空 |
| 扫描头 / 键盘助手 / 保力系统 | ❌ GSI 无原厂 App；扫描头协议未验证（预期） |

设备当前状态（未回滚）：`system_a` = GSI（逻辑分区扩到 **2,147,483,648 B**）；`vbmeta_a`、`vbmeta_system_a` = `vbmeta_disabled.img`（flags 3）；`boot_a`/`dtbo_a`/`vendor_a`/`product_a`/`vbmeta_vendor_a` 原厂未动；userdata 已擦并由 GSI 重建；slot a。回滚镜像副本在 `<BACKUP_DIR>\`。

---

## 5. Phase 3：正式 LineageOS 18.1 设备树 bring-up

1. **环境**：WSL2 Ubuntu 24.04，现有 `~/` 839 GB 空闲、7 GB RAM / 16 核 → 建议加 swap、`-j4`；源码树放 WSL ext4（别放 `/mnt/d` NTFS）。WSL 直连 GitHub/PyPI 200，可 `repo init -u https://github.com/LineageOS/android.git -b lineage-18.1`。
2. **设备树**：`device/hc/hc600s/`（按 §3 修正 BoardConfig/device.mk），先只做 boot + system(+product)。
3. **内核**：
   - 先用原厂预编译（`prebuilts/kernel` 10,961,200 B + `dtb.img` 108,253 B + `dtbo.img` 8 MiB，均在 WSL `~/hc600s/device_tree_out/prebuilts/`）；
   - 同时向厂商按 GPL 索取内核源码，或按 `k62v1_64_bsp`/`alps-mp-r0.mp1` 在 GitHub 找同 BSP 的 MTK 4.19.127 源码树（`ro.vendor.mediatek.version.release=alps-mp-r0.mp1-V8.87_lentek.r0mp1.k61v1.64.bsp_P1`）；有源码后再考虑 KernelSU。
4. **打包与刷写**：
   - `lpmake` 重打 super 时以 LP 元数据为准：super 4,294,967,296；group `main_a`/`main_b` 上限 4,292,870,144；`system_a` / `vendor_a`（stock 原样）/ `product_a`（+ 可选 `system_ext_a`）；metadata max 65536、slots 3；保持 slot a。
   - `BOARD_AVB_ENABLE := true` 与 `--flags 3` 按实际 vbmeta 链核对；首版可先禁用 verity/verification。
5. **Bring-up 顺序**：开机（init/fstab/vbmeta）→ 显示+触摸（`mtk-tpd`）→ 物理按键（`mtk-kpd`、`gpio_keyad`；先确认 Generic.kl 够不够）→ WiFi/WMT → 音频 → 传感器 → 摄像头 → 蓝牙/GPS → 扫描头（原厂 App/协议）→ telephony/IMS。
6. **SELinux**：首版 permissive；稳定后为 `cw_scannerctrl_device`、`iodev`、`ttysWK*`、`scanhead` sysfs、`/proc/smb/ScreenComm` 等补 device sepolicy；注意 vendor 的 `precompiled_sepolicy` 与 Lineage platform policy 不匹配时会走 CIL 合并（vendor 有 `vendor_sepolicy.cil` + `plat_pub_versioned.cil`，版本 30.0）。
7. **system_ext 处理**：若走"新增 system_ext_a 分区"，记得 fstab 增加 `/system/system_ext` first_stage_mount（含 `avb=vbmeta_system` 或禁用），并更新 `BOARD_MAIN_PARTITION_LIST`。

---

## 6. 红线 / 坑

- **不要刷**：`preloader`（在 `mmcblk0boot0/1`，by-name 里是 `preloader_a/b` → dm-7/dm-8）、`lk`、`tee`、`md1img`、`nvram`、`nvdata`、`persist`、`proinfo`、`expdb`、`sec1`、`otp`、`frp`、`seccfg`。
- **不要**拿 `08-backups/hc600s/full-20261230/partitions/scatter.txt` 在 SP Flash Tool 里"全选下载"——它是参考格式、未验证；只勾要写的分区（如 `super`、`boot`、`vbmeta*`）。
- **不要** `dd` 整个 `/dev/block/mmcblk0`；写回必须按 `partition_layout.csv` 偏移并核对 SHA256。
- **不要**动 `vendor_a`（保 vendor 路线）和 `vbmeta_vendor_a`；不要指望 slot b（只有空壳 `system_b`，无 vendor_b/product_b）。
- **不要**把原厂 `su`/permissive/`ro.debuggable=1` 带进 Lineage，也别把 SukiSU 当现成 root。
- 换 ROM 必须清 data（FBE v2 + metadata encryption）；`/data` 里有要留的东西先备。
- 改动前保留 `08-backups/hc600s/full-20261230/`（不可再生的解锁前整盘与 `/data` 分卷备份）；建议复制一份到其他盘。
- 敏感：原始日志/备份含序列号、MAC、SSID 等，不随公开仓库发布；提 issue 时请勿粘贴原始日志或设备唯一标识。

---

## 7. 待办 / 开放问题

- [x] Phase 2：实测 fastbootd 可用（`is-userspace: yes`）；LOS 18.1 GSI arm64_ab 试刷成功（见 `analysis/phase2-gsi-smoke.md`）
- [x] **Phase 3：从源码构建 LineageOS 18.1 并在 HC600S 成功开机**（`sys.boot_completed=1`，Launcher3，SELinux Enforcing，WiFi 连上 <WIFI_SSID>）；详见 `analysis/phase3-build-and-boot.md`
- [x] 将调试用 `boot_debug.img`（`ro.adb.secure=0`）换回正常 `boot.img`（补零 33,554,432 B；adb 公钥已写入 /data/misc/adb/adb_keys，secure=1 下仍授权）
- [x] **Phase 4：扫描头 / HC 键盘助手移植成功**（2026-12-30）：框架补丁 keycode 289–292 + 广播、`mtk-kpd.kl`、helper 预装并内置 stock 默认值、`libNlscan*` 64-bit 库、`iodev_device` sepolicy；物理扫描键 291 → NLS-N1 出码 → `UPLOAD_BARCODE_DATA` 广播；Enforcing；详见 `06-projects/hc600s-lineage/analysis/phase4-scanner-keyboard-helper.md`
- [x] 声音 / 蓝牙 / 相机实拍 / 触摸 实测正常（用户 2026-12-31 确认）；物理按键普通键正常（用户 2026-12-30 反馈）；功能键中扫描触发键 = keycode 291，其余功能键待逐一确认
- [x] 在 `device/hc/hc600s` 落盘修正版设备树（按 `SKELETON-NOTES.md` 第 1–10 项，已含 Phase 4 改动）→ `06-projects/hc600s-lineage/device-tree/`
- [x] 决定 system_ext 方案：新增逻辑分区 `system_ext_a`（ext4，fstab 已加 `/system/system_ext`），已构建并刷入
- [x] 补 `fstab.mt6762`（与 mt6765 相同）进 `rootdir/etc` 与 first_stage_ramdisk（`device.mk` 已拷入 recovery root）
- [x] 研究原厂 `com.hc.hckeyboardhelper` 与 `/dev/iodev`、`scanhead` 协议并移植（Phase 4；`initbarcode` 判定非必需未移植）
- [x] BROM 工具链/踩坑已记录（`analysis/phase3-build-and-boot.md` §5：mtkclient + UsbDk + preloader 提取、`--preloader` 参数位置、`reset`=关机、`wo` 直写 super 内部偏移）
- [x] **Phase 5 设备实测（2026-12-31）**：WiFi（连 <WIFI_SSID> + ping 通）、传感器（仅 ACCELEROMETER，与原厂一致）、振动（有波形记录）、扫描头 helper 前台常驻、SIM 识别 + modem AT/信号测量正常；TF 卡 exFAT 不挂载、NFC 仅硬件无应用、GNSS 室内无星、功能键 3 个待确认。详见 `06-projects/hc600s-lineage/analysis/phase5-device-test.md` + `logs/phase5-device-test-20261231.txt`
- [x] 确认 NFC 硬件存在：`spi4.0` + `/proc/interrupts` 的 `nfc` 中断 + `/dev/st21nfc` + `android.hardware.nfc@1.2-service-st` HAL 运行；但 Lineage（原厂 app 列表也只看到 Tag）没有 `com.android.nfc`，无 `nfc` 系统服务
- [x] Phase 3 遗留中的实测部分：触摸/声音/蓝牙/相机实拍/普通按键/WiFi/传感器 均正常（其余见下方新待办）
- [ ] Phase 4 遗留：`com.hcpda.inputkeyboard` 广播的“输入框上屏”接收者（任意 EditText 注入）待补/确认；保力等业务 App 未移植；`libNlscan*` 只装 64-bit；dex checksum 警告可忽略
- [x] **扫码后系统反馈已查清**：提示音来自 helper 的 `SoundManager.playSound(1)`（SoundPool，非扫描头）；输出仅两条广播 `android.scanservice.action.UPLOAD_BARCODE_DATA`（extra `barcode`）和 `com.hcpda.inputkeyboard`（extra `barcode+"\n"`）；设备上**无任何 receiver** 监听（`cmd package query-receivers` 为空），helper 自身不做输入注入 → 无可见 UI/输入框上屏。详见 `logs/phase5-scanner-feedback-20261231.txt` 与 `analysis/phase5-device-test.md` §3.5
- [x] **功能键行为已明确**：helper 对 keycode 289–292 一视同仁，DOWN 启动 N1 扫码（mode 6）、UP 停止（mode 4）；实体 289/291 均已出码，`input keyevent` 289/290/291/292 全部触发同样流程；没有额外的 PTT/UHF 键（UHF 走 286，本机无物理键）
- [x] **TF 卡挂载已解决（格式化后）**：测试 TF 系统内格式化后变 **vfat**，`public:179,97 mounted <TF_VOLUME_ID>`，挂载 `/storage/<TF_VOLUME_ID>`（58G 可用，读写正常）
- [ ] **exFAT 仍不支持**：`vold: unsupported filesystem exfat`；内核只有 `CONFIG_FAT_FS/VFAT_FS`，无 `CONFIG_EXFAT_FS`，无 exfat 模块/`mount.exfat`（原厂同样不支持）。长期要内核 exFAT 支持（与内核源码一并）；当前用 FAT32 即可
- [x] **NFC 应用层（super_new6，2026-12-31）**：`device.mk` 加 `NfcNci`，构建刷入后 `com.android.nfc` 进程/包出现、`service list` 有 `117 nfc: INfcAdapter`、`dumpsys nfc mState=on`、`NfcService` 启动并 `NCI_Version: 32`、HAL `android.hardware.nfc@1.2-service-st` 与 `StNfcHal` 收发正常；详见 `analysis/phase5-build-super_new6.md`
- [ ] NFC 实体卡刷卡实测：用户 2026-12-31 绕机身刷 IC 卡无反应、未找到感应区；服务 `mState=on`、HAL `StNfcHal` 通信正常，需确认是否有天线/感应区位置或换已知 13.56 MHz NFC 卡/手机复测（暂缓）
- [ ] **GNSS 室外复测**：`tools/gpsprobe`（HAL/MNLD/`/dev/stpgps` 已启动成功，室内 45 s 0 星）
- [ ] **RIL 用正常 SIM 测**：通话/SMS/移动数据/IMS-VoLTE（废卡 LOADED 但 OUT_OF_SERVICE；AT 通道与 LTE 信号测量正常；radio log 有 `MmTelFeatureConnection: binder is null`）
- [x] SELinux 噪声尝试收敛（super_new5）：给 `system_suspend` 放行 `sysfs`/`sysfs_batteryinfo` 目录读后，其继续读文件触发 `coredomain.te:99` neverallow（224+ 条）→ **super_new6 已回退**，保留注释；平台策略改不到 vendor 域（rild/mnld/ccci/nvram/fuelgauged）和 sysfs_batteryinfo:file，接受 ~87 条/启动的无害 dir-read 噪声。另 `exported_camera_prop` 读取、扫描头/键盘节点（`cw_scannerctrl`、`ttysWK*`、`scanhead`；`iodev` 已完成）、overlay 细化仍待做
- [x] **Phase 5 构建/刷写完成（2026-12-31）**：`super_new5`（含 NfcNci + 初版 sepolicy）→ `super_new6`（最终版，回退 sepolicy 尝试），均 bootloader fastboot 刷 `super` 成功；设备当前运行 `18.1-20261231-UNOFFICIAL-hc600s` / `super_new6`；打包脚本 `tools/make-super-wsl.sh`；详见 `analysis/phase5-build-super_new6.md`
- [ ] 核实 `BOARD_USES_RECOVERY_AS_BOOT` 在 LOS 18.1 A/B+VAB 下的行为（开机 + bootloader fastboot 刷 super 已验证；Lineage recovery 内 fastbootd 读不到逻辑分区，未修）；补 Lineage recovery 的 preloader 符号链接逻辑
- [ ] 补 test/verify 脚本：`fastboot getvar all` 存档、回刷 stock boot_a 脚本（已有手工流程）
- [x] 查找 `k62v1_64_bsp` 内核源码（2026-12-31）：公开渠道无 HC600S/lentek 精确源码；同 BSP 候选 `oppo-source/android_kernel_oppo_mt6765`（oppo/mt6765_r_11.1.4_a16）和 `JamiKettunen/android_kernel_duoqin_mt6761`（android-11.0）均为 4.19.127 + k62v1_64_bsp defconfig/dts，但缺 HC600S 的 LCM（HSD3_97IPS/JD9161_BOE_IPS_3_97）、扫描头（cw_scannerctrl/iodev）、cm60 相机驱动，且 vendor .ko 受 `CONFIG_MODVERSIONS` 约束；调研详见 `06-projects/hc600s-lineage/kernel-research/README.md`
- [ ] 向设备/固件提供方（HC600S 产品页见 hcpda.cn；同规格族亦以 SP-HC600S 见于讯鹏科技目录，厂商/渠道关系未确认，见 `DEVICE-IDENTITY.md`）按 GPLv2 索取精确内核源码；请求模板 `06-projects/hc600s-lineage/kernel-research/gpl-request-template.txt`（**用户 2026-12-31 指示先搁置**）
- [ ] （可选）用 OPPO/Jami 4.19.127 近似源码补驱动做编译/启动试验（需保留 boot_a 回滚，先只刷 boot_a）（已搁置）
- [ ] 后续 LOS 版本评估已完成（2026-12-31）：推荐顺序 **GSI 冒烟（19.1→20→21→22.2→23.2）→ 源码首选 LOS 20**（有 Redmi 9A MT6765+Android11 vendor+4.19.127 先例）；LOS 19.1 可作踏脚石；LOS 21 需先验证 HWC 2.1/keymaster 4.0；LOS 22/23 仅 GSI 试验（Android 16 需 4.14+ 内核补丁，无内核源码基本不可源码适配）。关键坑：Android 13+ 把 keycode 289–292 占用为 `VIDEO_APP_1..4`，扫描补丁需改映射/拦截；VNDK 30 需 `base-vndk30.diff`+linkerconfig+packages/modules/VNDK 补丁。详见 `06-projects/hc600s-lineage/analysis/phase6-later-los-versions.md`
- [ ] （若继续）先做 GSI 冒烟测试：选 MisterZtr LineageOS 23.2 GSI（标称支持 Android 11 vendor）/ AndyYan LOS19.1 等，组 super 刷 system，只看开机/显示/触摸/WiFi/音频/相机；失败刷回 `super_new6`
- [ ] `08-backups/hc600s/full-20261230/`（不可再生）复制一份到其他盘
