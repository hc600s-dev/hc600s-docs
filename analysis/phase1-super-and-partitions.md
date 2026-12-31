# Phase 1：super.img 与逻辑分区分析

- 源文件：`08-backups/hc600s/full-20261230/partitions/super.img`
  （从 `mmcblk0.full.img` 按 `partition_layout.csv` 切出，起始扇区 1703936，4,294,967,296 字节）
- 解析脚本：`06-projects/hc600s-lineage/tools/extract_super.py`（已校验 geometry/header/tables 三处 SHA-256）
- 工作镜像（WSL）：`~/hc600s/dump/super/{system_a,vendor_a,product_a}.img`

## LP 元数据

| 项 | 值 |
|---|---|
| metadata 版本 | 10.2，header_size 256 |
| geometry | magic 0x616c4467，struct_size 52，metadata_max_size 65536，slot_count 3，logical_block_size 4096 |
| block device | `super`，size 4,294,967,296，first_logical_sector 2048，alignment 1 MiB |
| groups | `default`（max 0）、`main_a`（max 4,292,870,144 = 4094 MiB）、`main_b`（max 4,292,870,144） |

结论：**组名是 `main_a` / `main_b`**（即 AOSP `BOARD_SUPER_PARTITION_GROUPS := main` 的产物），不是设备名/厂名。

## 逻辑分区表（6 项）

| 分区 | 组 | 大小（字节） | 扇区 | extent（super 内起始扇区，线性） | ext4 / 内容 |
|---|---|---:|---:|---|---|
| `product_a` | main_a | 172,396,544（164.4 MiB） | 336,712 | 2048（偏移 1,048,576） | ext4，volume=`product` |
| `product_b` | main_b | 0 | 0 | 无 extent | 空 |
| `vendor_a` | main_a | 304,119,808（290.0 MiB） | 593,984 | 339968（偏移 174,063,616） | ext4，volume=`vendor` |
| `vendor_b` | main_b | 0 | 0 | 无 extent | 空 |
| `system_a` | main_a | 1,316,200,448（1,255.2 MiB） | 2,570,704 | 935936（偏移 479,199,232） | ext4，volume=`/`（system-as-root 根） |
| `system_b` | main_b | 68,059,136（64.9 MiB） | 132,928 | 3508224（偏移 1,796,210,688） | **极小 ext4**：inode 560、block 16,333，根下只有 `system/` 和 `system-other-odex-marker`，空壳 |

要点：

- **没有 `system_ext` 逻辑分区**：system_ext 内容（212 MiB）直接烘焙在 `system_a.img` 的 `/system/system_ext` 里。
- **没有 `odm` 分区**：ODM 内容在 vendor 分区内（`vendor/odm/...`，运行时 `/odm` → `/vendor/odm`）。
- **slot b 不是完整可引导槽位**：`vendor_b`/`product_b` 为 0 长度，`system_b` 只是 64.9 MiB 的空壳；当前活动槽位 `a`，所有操作围绕 `_a` 做。
- 空间余量：`main_a` 已用 1,792,716,800 字节（product+vendor+system），距组上限 4,292,870,144 还剩约 **2.50 GB**（2.33 GiB），足够放更大的 system 或新增 `system_ext_a`。

## ext4 参数（dumpe2fs）

| 分区 | 镜像字节 | ext4 block 数 ×4096 | inode 数 / 剩余 | 剩余 block | 说明 |
|---|---:|---:|---:|---:|---|
| system_a | 1,316,200,448 | 316,246 → 1,295,343,616 | 4,480 / 148 | 957 | 镜像尾有 ~20.9 MB 填充；inode 几乎占满 |
| vendor_a | 304,119,808 | 73,055 → 299,233,280 | 1,776 / 48 | 222 | 尾填充 ~4.9 MB；inode 几乎占满 |
| product_a | 172,396,544 | 41,404 → 169,590,784 | 384 / 1 | 126 | 尾填充 ~2.8 MB；inode 仅剩 1 |

- features：`ext_attr dir_index filetype extent sparse_super large_file huge_file uninit_bg dir_nlink extra_isize`（无 metadata_csum / 无 64bit）
- 三个文件系统 created 均为 2009-01-01 08:00（可复现构建，MTK 常规）。

## 抽取结果与 SHA-256

用 `dd`/`extract_super.py` 从 super 切出的镜像：

| 文件 | SHA-256 |
|---|---|
| `system_a.img` | `1b1e8aca57df9648b4f102aa55cf295fe971468c933492ad68e66459f2966112` |
| `vendor_a.img` | `5ee1904ecf259c1bcfb2978cac13e2336b4e8f3062058c3a40a0c3a051cef937` |
| `product_a.img` | `300fc15548e661dc68c28d46a19969a6e72214191c96710d308e67d88878538c` |

抽出的文件树（`debugfs -R "rdump / <out>" <img>`）：

| 目录 | 文件数 | 大小 |
|---|---:|---:|
| `~/hc600s/dump/system/`（system_a 根） | 3,649 | 1.3 GB |
| `~/hc600s/dump/vendor/` | 1,470 | 292 MB |
| `~/hc600s/dump/product/` | 296 | 162 MB |

system_a 根布局要点：根下有 `system/`（真正的 /system，含 app/bin/etc/framework/lib/priv-app 等）、空的挂载点 `vendor/`、`product/`、`system_ext/`；`odm` 是指向 `/vendor/odm` 的 10 个符号链接；真正的 system_ext 目录在 `/system/system_ext`（8 个顶层项，212 MB）。

## 设备上的实际挂载（adb 只读核实）

见 `logs/phase1-adb-mounts-20261230.txt`：

```
/dev/block/dm-4 /          ext4 ro   (system-verity  ← 挂的是 system_a)
/dev/block/dm-5 /vendor    ext4 ro   (vendor-verity)
/dev/block/dm-6 /product   ext4 ro   (product-verity)
/dev/block/dm-9 /data      ext4 rw   (FBE: aes-256-xts:aes-256-cts:v2, keydirectory=/metadata/...)
dm-0 product_a  dm-1 vendor_a  dm-2 system_a  dm-3 system_b(未挂载)
dm-4 system-verity  dm-5 vendor-verity  dm-6 product-verity
dm-7 pl_a  dm-8 pl_b  (preloader 映射；by-name/preloader_a|b 指向它们)
```

- `/` 就是 system-verity：system-as-root 生效（尽管 prop `ro.build.system_root_image=false` 是过时值）。
- `super` 在 by-name 中存在：`/dev/block/by-name/super -> /dev/block/mmcblk0p41`（/proc/partitions 259:9，4,194,304 个 1K 块 = 4 GiB）。
- `metadata` 分区 = `/dev/block/mmcblk0p8`（32 MiB，设备侧 `md_udc`），挂到 `/metadata`（VAB 的 checkpoint 存储）。

## 复现命令

```bash
# 方式 A：本仓库脚本（WSL / Windows Python 3 均可）
python3 06-projects/hc600s-lineage/tools/extract_super.py \
  08-backups/hc600s/full-20261230/partitions/super.img --list
python3 06-projects/hc600s-lineage/tools/extract_super.py \
  08-backups/hc600s/full-20261230/partitions/super.img \
  --out ~/hc600s/dump/super

# 方式 B：debugfs 解文件树
cd ~/hc600s/dump
mkdir -p system && debugfs -R "rdump / $PWD/system" super/system_a.img
mkdir -p vendor && debugfs -R "rdump / $PWD/vendor" super/vendor_a.img
mkdir -p product && debugfs -R "rdump / $PWD/product" super/product_a.img
```
