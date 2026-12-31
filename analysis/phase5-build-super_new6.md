# Phase 5 构建与刷写：super_new5 / super_new6（2026-12-31）

- 目标：在 `super_new4` 基础上加入 NFC 应用层（`NfcNci`）并尝试收敛 SELinux denial。
- 设备：HC600S `<DEVICE_SERIAL>`，bootloader fastboot 刷 `super`（90 s）。
- 构建环境：WSL2 `hc600s-build`；`tools/build-lineage-wsl.sh`；`LINEAGE_VERSION=18.1-20261231-UNOFFICIAL-hc600s`。
- 可复现打包脚本：`tools/make-super-wsl.sh <name>`（lpmake 4 GiB、metadata 64 KiB / slots 3 / virtual-A/B、groups `main_a`/`main_b` 4,292,870,144、system/vendor/product/system_ext 全在 `main_a`）。

## 1. 改动

### device.mk
```makefile
PRODUCT_PACKAGES += \
    HCKeyboardHelper \
    NfcNci
```
（ST21NFC 走标准 NCI 栈；`packages/apps/Nfc` 的 `NfcNci` 模块，`overrides: ["Nfc"]`。）

### sepolicy/hc600s.te
- **super_new5 第一版**：尝试给 `system_suspend` 放行 `sysfs:dir` 和 `sysfs_batteryinfo:dir` 的读，想消掉 87 条 wakeup 目录 denial。
- **实测结果**：放行目录后 `system_suspend` 进而读目录下的文件，触发 `sysfs:file` / `sysfs_batteryinfo:file` denial（246 + 120 条）；而且 `system/sepolicy/private/coredomain.te:99` 的 neverallow 禁止 coredomain 读 `sysfs:file`，`full_treble` neverallow 禁止读 `sysfs_batteryinfo:file`——**平台策略无法消掉这类 denial**（vendor 没给 wakeup 节点打专用 type）。
- **super_new6 最终版**：删除这两条 allow，`hc600s.te` 只留 Phase 4 的 `iodev_device` 规则 + 注释说明原因。系统回到原有 ~87 条 / 启动的 dir-read 噪声（无害）。
- 结论：rild/mnld/ccci/nvram/fuelgauged 等也属 vendor 域，平台的 `BOARD_PLAT_PRIVATE_SEPOLICY_DIR` 策略引用不到；SELinux 噪声收敛暂时到此为止，除非将来重建 vendor 策略。

## 2. 构建产物（2026-12-31 12:07，最终版）

| 文件 | 字节 | SHA256 |
|---|---:|---|
| `boot.img`（未刷） | 19,441,664 | `42d42899575ea86ff68c7def47666abc4e53f24b5e91b4ff6aad73d802537780` |
| `system.img`（sparse） | 990,666,996 | `b6571ca7e4e3e82e04745938fcfda4431a5a6caf77ae58f5a0c6df558e913c37` |
| `product.img`（sparse） | 447,246,484 | `d3677430ca2a2f52222c80d6b6b9e887643153bef47c7b26e8989d8d3aac2682` |
| `system_ext.img`（sparse） | 194,728,012 | `c13d9603961ea4abff5fb3ee427a6f4b5de04ba57d8efdb28310e964e7804f63` |
| `super_new5_sparse.img`（已废弃） | 1,924,785,712 | `b40199c3575207f8cf524cd53f10a534b0fc367e7393bd2e845939786137e887` |
| `super_new6_sparse.img`（当前） | 1,924,785,712 | `c8de363dbbb45efe697b1f776e814e2d9d105e2a3e329d33e1de53b0d42aa67a` |

super_new6 元数据（lpdump）：
- 4 GiB super，metadata 64 KiB / slots 3，flags `virtual_ab_device`，groups `default`/`main_a`/`main_b`（main_a/b 各 4,292,870,144）
- `system_a` 993,693,696（raw 242,601×4096）@2048
- `vendor_a` 304,119,808（stock 原样）@1,943,552
- `product_a` 448,602,112 @2,539,520
- `system_ext_a` 195,313,664 @3,416,064
- 每个分区的 SHA256 与构建出的 raw 镜像逐字节一致（已用 `extract_super.py` 验证）。

镜像备份（不进 git，大文件）：
- `08-backups/hc600s/lineage-scan-images/super_new5_sparse.img`
- `08-backups/hc600s/lineage-scan-images/super_new6_sparse.img` ← **当前设备运行**
- 旧版 `super_new4_sparse.img` 保留作回滚。

## 3. 刷写与验证

- `adb reboot bootloader` → `fastboot flash super <super_newX_sparse.img>`（15 个 sparse 块，90.2 s，全 OKAY）→ `fastboot reboot`。
- 日志：`logs/phase5-flash-super_new5-20261231.txt`、`logs/phase5-flash-super_new6-20261231.txt`、`logs/phase5-build-super_new5-20261231.txt`、`logs/phase5-build-super_new6-20261231.txt`。
- **boot_a 未动**（仍是 Phase 4 正常 `boot.img`）；只刷 `super`。

### 刷入 super_new6 后实测（2026-12-31 12:12）

| 项 | 结果 |
|---|---|
| 版本 | `18.1-20261231-UNOFFICIAL-hc600s`，`sys.boot_completed=1`，Enforcing |
| NFC 包 | `com.android.nfc` 已安装（system/app/NfcNci/NfcNci.apk，system/app），进程 `com.android.nfc` 运行（uid nfc） |
| NFC 服务 | `service list` 出现 `117 nfc: [android.nfc.INfcAdapter]` |
| NFC 状态 | `dumpsys nfc`：`mState=on`；`NfcService: Starting NFC service` → `Enabling NFC` → `NCI_Version: 32`；HAL 进程 `android.hardware.nfc@1.2-service-st` 正常，`StNfcHal` 有 NCI 收发日志 |
| TF 卡 | `public:179,97 mounted <TF_VOLUME_ID>`，vfat，`/storage/<TF_VOLUME_ID>` 58G 可用 |
| SIM | `gsm.sim.state=LOADED`（废卡 46011；注册仍 OUT_OF_SERVICE，预期） |
| 键盘助手 | `com.hc.hckeyboardhelper` 前台常驻正常 |
| SELinux AVC（排除 shell/su） | 回到 super_new4 水平：`system_suspend` 读 sysfs / sysfs_batteryinfo 目录共 ~87 条/启动；其余为 vendor 启动噪声（nvram_daemon/ccci_mdinit/fuelgauged/mtk_wmtd_worker 等） |

### 仍待验证/后续
- NFC 真机刷卡：用户 2026-12-31 绕设备刷 IC 卡一圈无反应、未找到 NFC 感应区；目前只验证到服务开启 + HAL 正常通信，待确认天线/感应区或换已知 13.56 MHz NFC 卡/手机复测。
- 户外 GNSS 复测（`tools/gpsprobe`）。
- 正常 SIM 测通话/SMS/移动数据/IMS-VoLTE。
- 扫码上屏接收器（可选，按需补）。
- 内核源码（GPL）→ exFAT / KernelSU / 可能的 LOS 19.1+。
