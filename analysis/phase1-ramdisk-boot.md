# Phase 1：boot_a.img 与 ramdisk 分析

- 源文件：`08-backups/hc600s/full-20261230/partitions/boot_a.img`（33,554,432 B）
- 相关：`vendor_boot_a.img`（67,108,864 B，**全 0，未使用**）、`dtbo_a.img`（8,388,608 B，`0xd7b7ab1e` DTBO 头，有效）
- 解包位置（WSL）：`~/hc600s/dump/ramdisk/`（gzip 解压 → cpio 2,114,112 B，447 项）

## boot 镜像头（header v2）

| 字段 | 值 |
|---|---|
| magic | `ANDROID!` |
| header_version | **2**（Android 11） |
| kernel_size | 10,961,200 |
| ramdisk_size | 9,244,987（gzip + cpio newc） |
| second_size | 0 |
| page_size | 2048 |
| os_version | 0x16000172（Android 11） |
| cmdline（头内） | `bootopt=64S3,32N2,64N2 buildvariant=user` |
| base address（aospdtgen/AIK） | `0x40078000` |
| 附带 DTB | AIK 从 boot_a 拆出 `dtb.img` 108,253 B（`prebuilts/kernel` = 10,961,200 B，与 kernel_size 一致） |
| dtbo | 独立 `dtbo_a.img`（8 MiB，尾大段填充）；`ro.boot.dtbo_idx=0` |

运行时 `/proc/cmdline`（adb 采集，已去掉序列号）：关键项有
`androidboot.hardware=mt6765`、`bootopt=64S3,32N2,64N2 buildvariant=user`、`root=/dev/ram`、
`androidboot.force_normal_boot=1`、`androidboot.slot_suffix=_a`、`androidboot.slot=a`、
`androidboot.vbmeta.device_state=unlocked`、`androidboot.verifiedbootstate=orange`、
`androidboot.veritymode=enforcing`、`androidboot.veritymode.managed=yes`、
`androidboot.boot_devices=bootdevice,soc/11230000.mmc,11230000.mmc`、`firmware_class.path=/vendor/firmware`、
`androidboot.dtb_idx=0`、`androidboot.dtbo_idx=0`。

> ⚠ **`ro.hardware` 实际是 `mt6762`**（`ro.boot.hardware=mt6762`），不是 cmdline 里的 mt6765。
> 因此运行时 init / first-stage 找的是 `fstab.mt6762`、`init.mt6762.rc`、`init.recovery.mt6762.rc`。
> 设备上 `mt6762` 与 `mt6765` 两套文件均存在且**内容逐字节相同**（fstab 4470 B×2；vendor 的
> init.mt6762.rc / init.mt6765.rc 各 39,537 B，`cmp` 相同）。**Lineage 设备树两套都要提供**。

## ramdisk 性质：recovery-in-boot（无 recovery 分区）

- GPT 里没有 `recovery` 分区；`boot_a` 的 ramdisk 是 Android 11 的**可 recovery 通用 ramdisk**：
  - `system/etc/init/hw/init.rc`（6,060 B）第一行即 `import /init.recovery.${ro.hardware}.rc`，
    并定义 `service recovery`、`service fastbootd`、`service adbd ... --device_banner=recovery`；
  - 带 `res/images/*` recovery UI 字库/循环图、`system/etc/recovery.fstab`（= fstab 内容）、
    `system/etc/ueventd.rc`、`sepolicy`（901,015 B）与 plat/vendor/product/system_ext 的
    `*_file_contexts` / `*_property_contexts`；
  - 正常启动由 cmdline `androidboot.force_normal_boot=1` 跳过 recovery 路径，first-stage init 用
    `first_stage_ramdisk/fstab.mt6762|mt6765` 挂好 system/vendor/product 后切根到 system 的 init。
- `first_stage_ramdisk/avb/` 里有 `q-gsi.avbpubkey`、`r-gsi.avbpubkey`、`s-gsi.avbpubkey`
  —— fstab 的 `/system` 项显式带 `avb_keys=/avb/q-gsi.avbpubkey:/avb/r-gsi.avbpubkey:/avb/s-gsi.avbpubkey`，
  即 **原厂就支持带 Google GSI AVB key 的 GSI system 镜像**（对 Phase 2 GSI 试水有利）。
- `init.recovery.mt6762.rc` / `init.recovery.mt6765.rc`（704 B，内容相同）：
  - `on init`: `sys.usb.configfs=1`、`sys.usb.ffs.aio_compat=1`
  - `on fs && ro.debuggable=0`: 写 `/sys/class/udc/musb-hdrc/device/cmode 2`，`start adbd`
  - `on post-fs`: 建立 `sda/sdb → mmcblk0boot0/1`、`mmcblk0boot0/1 → by-name/preloader_a/b`
    的符号链接，并 `exec u:r:update_engine:s0 -- /system/bin/mtk_plpath_utils`
    （MTK 分区布局工具；lineage recovery 版本需保留同类 preloader 链接逻辑）
- `lib/modules/modules.load` 为空（内核模块都在 `/vendor/lib/modules`，由 vendor init 装载）。

## first_stage_ramdisk/fstab.mt6765（与 vendor/etc/fstab.mt6765、fstab.mt6762、recovery.fstab 相同）

关键行：

```
system  /system  ext4 ro wait,avb=vbmeta_system,logical,first_stage_mount,avb_keys=/avb/q-gsi.avbpubkey:/avb/r-gsi.avbpubkey:/avb/s-gsi.avbpubkey,slotselect
vendor  /vendor  ext4 ro wait,avb,logical,first_stage_mount,slotselect
product /product ext4 ro wait,avb,logical,first_stage_mount,slotselect
/dev/block/platform/bootdevice/by-name/md_udc   /metadata ext4 ... formattable,first_stage_mount
/dev/block/platform/bootdevice/by-name/userdata  /data    ext4 ... latemount,check,quota,reservedsize=128M,formattable,resize,checkpoint=block,fileencryption=aes-256-xts:aes-256-cts:v2,keydirectory=/metadata/vold/metadata_encryption
```

其它项：`protect1→/mnt/vendor/protect_f`、`protect2→/mnt/vendor/protect_s`、`nvdata→/mnt/vendor/nvdata`、
`nvcfg→/mnt/vendor/nvcfg`、`persist→/mnt/vendor/persist`、`frp→/persistent`、`nvram→/nvram`、
`proinfo→/proinfo`、`lk→/bootloader`、`lk2→/bootloader2`、`para→/misc`、`boot→/boot`（slotselect）、
`vbmeta_vendor→/vbmeta_vendor`、`vbmeta_system→/vbmeta_system`、`logo/expdb/seccfg` 等；
以及 legacy 的 `tee1/tee2/scp1/2/sspm_1/2/md1img/md1dsp/md1arm7/md3img/gz1/2/spmfw/boot_para/odmdtbo/dtbo/vbmeta`
名字（GPT 里实际是 `tee_a/tee_b/...`，这些项运行时未挂载，属 MTK 模板残留）。

要点：

- 逻辑分区只有 `system`、`vendor`、`product`；**fstab 没有 `/system_ext` 和 `/odm`**。
- `/system` 的 `avb=vbmeta_system`、`/vendor` 的 `avb`、`/product` 的 `avb` 都是 dm-verity 链。
- `/data` 用了 **FBE v2 + metadata encryption（keydirectory=/metadata/vold/metadata_encryption）+ checkpoint=block**；
  换 ROM 时必须 `fastboot -w`/format data（解锁时已清过一次）。
- 设备侧实测挂载见 `logs/phase1-adb-mounts-20261230.txt`：`dm-4 system-verity → /`、`dm-5 vendor-verity → /vendor`、
  `dm-6 product-verity → /product`、`dm-9 userdata → /data`、`md_udc → /metadata`。

## ramdisk root 里的其它关键文件

| 文件 | 要点 |
|---|---|
| `default.prop` | 是指向 `prop.default` 的符号链接（12 B） |
| `prop.default`（23,991 B） | 合并后的启动属性：`ro.secure=1`、`ro.adb.secure=1`、**`ro.debuggable=1`**、`ro.vndk.version=30`、`ro.zygote=zygote64_32`、`ro.sf.lcd_density=230`、`ro.oem_unlock_supported=1`、`ro.vendor.rc=/vendor/etc/init/hw/`、`ro.vendor.init.sensor.rc=init.sensor_1_0.rc`、`camera.disable_zsl_mode=1`、`ro.logd.kernel=false`、`ro.bionic.*=cortex-a53`；系统属性 `ro.build.flavor=full_k62v1_64_bsp-user`、`ro.build.system_root_image=false`、`ro.lz.sf_lcd_width=480`、`ro.lz.sf_lcd.height=800`、`ro.display.landscape=0`、`qemu.hw.mainkeys=1`、`wifi.interface=wlan0`/`ap0`/`p2p0`、`vendor.rild.libpath=mtk-ril.so`、`ro.opengles.version=196610`、`ro.minui.default_rotation=ROTATION_NONE`、`persist.sys.bootanimation=1` 等 |
| `system/etc/init/hw/init.rc` | recovery init.rc（见上；含 adbd/fastbootd/recovery、USB configfs 触发） |
| `system/etc/ueventd.rc`（2,876 B） | firmware 搜索路径 `/etc/firmware/ /odm/firmware/ /vendor/firmware/ /firmware/image/`；自定义节点：`/dev/sdl_control`、`/dev/camera_finish`、`/dev/camera_power`、`/dev/mem_nls`、`/dev/i2c-4`、`/dev/cw_scannerctrl` 等；`/dev/dri/*`、`/dev/input/*`、`/dev/snd/*` 常规权限 |
| `sepolicy`（901,015 B） | recovery 用 sepolicy；另有 `*_file_contexts` / `*_property_contexts` |
| `res/images/*` | recovery 图形资源（`loop00000..` 充电动画、字库等） |
| `system/bin/init` | 1,049,584 B（first-stage init） |

## 对 Lineage 设备树的直接结论

1. **boot header v2**、`pagesize=2048`、`base=0x40078000`、cmdline 保持 `bootopt=64S3,32N2,64N2 buildvariant=user`；可先用原厂预编译 kernel + 附带 DTB + 原厂 dtbo（aospdtgen 已拆出）。
2. 无 `vendor_boot`、无 `recovery` 分区：recovery 必须走 **boot ramdisk（recovery-in-boot）** 方案；
   Lineage 18.1 是否继续用 `BOARD_USES_RECOVERY_AS_BOOT := true` 需在 Phase 3 验证。
3. **两套硬件名都要有**：`fstab.mt6762`、`fstab.mt6765`（内容相同），因为运行时 `ro.hardware=mt6762`。
4. `init.recovery.mt6762.rc` / `mt6765.rc` 里的 preloader 符号链接 + `mtk_plpath_utils` 逻辑要保留（或换成 Lineage recovery 对应做法）。
5. 原厂 fstab 已配置 GSI AVB key，对 GSI 测试友好；但 Lineage 自己的 system 需要重新处理 vbmeta/AVB 链（见 runbook）。
6. 原厂 SELinux 为 Permissive、`ro.debuggable=1`、带 setuid `su`；换成 Lineage 后这些都消失，属预期。
