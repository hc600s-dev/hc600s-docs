# Phase 4：扫描头 / HC 键盘助手移植（2026-12-30）

目标：把 stock 的扫描头 + `com.hc.hckeyboardhelper`（键盘助手）完整搬到 LineageOS 18.1，保持 SELinux **Enforcing**，不破坏保 vendor 路线。

结果：**成功**。物理扫描触发键（keycode 291 = `SCAN_1`）按下 → 框架广播 → 助手驱动 NLS-N1 扫描头 → 读出条码 → 广播 `android.scanservice.action.UPLOAD_BARCODE_DATA`（extra `barcode`）；`KEY_UP` 停止扫描不再崩溃；全新 `/data` 下无需手工写 prefs 自动启用。

## 1. Stock 机制（分析结论）

- **设备**：HC600S 的扫描头是 **NLscan NLS-N1**（2D），串口 `/dev/ttyS1`（先 9600 配置，再 115200 工作），供电/触发走 `/dev/iodev` ioctl（`libSerialPortHc.so` / `HcPowerCtrl`）。
- **助手 APK**：`/system/preload/app/keyboard.apk`，包名 `com.hc.hckeyboardhelper`，v2.3.5 / versionCode 53，`android:persistent="true"`、`debuggable=true`，无 sharedUserId。
  - `BootBroadCast` 在 `BOOT_COMPLETED` 里 `startForegroundService(KeyBoardService)`。
  - `KeyDownReceiver` 监听 `com.android.hc11.KEY_DOWN`（extra `hcKeyCodeDown`）、`com.android.hc.KEY_UP`（extra `hcKeyCodeUp`），按 `dataOutPutModule` 启停 `Barcode2DThread`：优先 N1 → CM60 → 965 1D。
  - 输出：action 6 = 广播 + “输入框”：
    - `android.scanservice.action.UPLOAD_BARCODE_DATA`，extra 名 `barcode`（值带 `\n`，`openEnter=true`）
    - `com.hcpda.inputkeyboard`，extra `barcode`
  - Stock prefs（`/data/data/com.hc.hckeyboardhelper/shared_prefs/hcKeyBoard.xml`）关键项：
    `isOpenHelper=true`、`dataOutPutModule=2`、`barcodeName=barcode`、`barcodeAction=android.scanservice.action.UPLOAD_BARCODE_DATA`、`isOpenN1=true`、`isOpen965=true`、`isOpenSE965=true`、`openEnter=true`、`openSound=true`、`openKeyUpStopScan=true`、`isOpenKeyLeftBroadCast=true`、`isOpenKeyRightEdit=true`。
  - CM60 软解/停止路径会 `System.loadLibrary("NlscanHostDecodeJni")`；stock 的 `libNlscanHostDecodeJni.so` / `libNlscanCamera*.so` 放在 `/system/lib64|lib`，**不在 APK 里**。`KEY_UP` 时 `BarcodeCm60.stopScan()` 也会加载它，所以 N1 路线也必须补这些库，否则松手即崩溃。
- **触发键链路**（stock）：
  - kernel keypad `mtk-kpd` 上报 scan code 250 / 251 / 252 / 253（`getevent` 显示 `00fa` / `00fb` / `00fc` / `00fd`）。
  - stock `Generic.kl` 额外映射：`key 250 SCAN`、`key 251 PTT`、`key 252 SCAN_1`、`key 253 SCAN_2`。
  - stock 框架在 `KeyEvent`/`keycodes.h`/`InputEventLabels.h` 增加 `KEYCODE_SCAN=289(0x121)`、`KEYCODE_PTT=290(0x122)`、`KEYCODE_SCAN_1=291(0x123)`、`KEYCODE_SCAN_2=292(0x124)`。
  - stock `PhoneWindowManager.interceptKeyBeforeQueueing` 对 0x121–0x124：DOWN 广播 `com.android.hc11.KEY_DOWN` + `hcKeyCodeDown=keyCode`；UP 广播 `com.android.hc.KEY_UP` + `hcKeyCodeUp=keyCode`。
  - 实测 HC600S 物理扫描键映射为 **keycode 291（`SCAN_1`）**。
- **SELinux**：stock vendor policy 里 `untrusted_app_30_0` 的 allow 是按 stock platform 版本写死的；Lineage 的系统域是 `untrusted_app`，且 `/dev/iodev` 是默认 `device` 类型（非 `mlstrustedobject`），MLS 约束导致 `write` 被拒。

## 2. 本次修改（均已落盘并进构建树）

### 2.1 框架补丁（`patches/0001-hc600s-scan-keycodes-and-broadcast.patch`）

- `frameworks/native/include/android/keycodes.h`：追加 `AKEYCODE_SCAN=289`、`AKEYCODE_PTT=290`、`AKEYCODE_SCAN_1=291`、`AKEYCODE_SCAN_2=292`。
- `frameworks/native/include/input/InputEventLabels.h`：追加 `DEFINE_KEYCODE(SCAN/PTT/SCAN_1/SCAN_2)`，让 `libinput.so` 能解析 `.kl` 里的标签。
- `frameworks/base/core/java/android/view/KeyEvent.java`：`LAST_KEYCODE = 292`。
- `frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java`：在 `interceptKeyBeforeQueueing` 的 special key switch 之前，若 `keyCode` 在 289–292，DOWN 发 `com.android.hc11.KEY_DOWN`（extra `hcKeyCodeDown`），UP 发 `com.android.hc.KEY_UP`（extra `hcKeyCodeUp`）。

### 2.2 设备树（`06-projects/hc600s-lineage/device-tree/`）

| 文件 | 作用 |
|---|---|
| `rootdir/usr/keylayout/mtk-kpd.kl` | Lineage `Generic.kl` + 4 行 `key 250 SCAN / 251 PTT / 252 SCAN_1 / 253 SCAN_2`；`device.mk` 拷到 `/system/usr/keylayout/mtk-kpd.kl`（`mtk-kpd` 设备名匹配，`dumpsys input` 已确认使用） |
| `prebuilt/HCKeyboardHelper/HCKeyboardHelper.apk` + `Android.bp` | stock preload APK v2.3.5；**只改 `HelperConfig.smali` 默认值**（`isOpenHelper=true`、`dataOutPutModule=2`、`barcodeName=barcode`、`isOpenN1/isOpen965/isOpenSE965=true`、UHF 标志同 stock prefs），dex 级重建（baksmali/smali，未动资源），用独立密钥重签（v1+v2+v3，非 platform key → 仍是 `untrusted_app`）；`android_app_import` `presigned: true`、`product_specific: true` → `/product/app/HCKeyboardHelper/` |
| `prebuilt/NlscanLibs/libNlscanHostDecodeJni.so`、`libNlscanCamera.so`、`libNlscanCameraJava.so` | stock `/system/lib64` 64-bit 库，装到 `/product/lib64/`（product app 的 classloader namespace 已含 `/product/lib64`） |
| `sepolicy/hc600s.te` + `sepolicy/file_contexts` | `type iodev_device, dev_type, mlstrustedobject;`、`allow untrusted_app iodev_device:chr_file { read write open ioctl getattr lock map };`、`/dev/iodev u:object_r:iodev_device:s0`；`BoardConfig.mk` 增加 `BOARD_PLAT_PRIVATE_SEPOLICY_DIR += $(DEVICE_PATH)/sepolicy` → 编入 `system_ext_sepolicy.cil` / `system_ext_file_contexts` |
| `device.mk` | `PRODUCT_PACKAGES += HCKeyboardHelper`；`PRODUCT_COPY_FILES` 加 `mtk-kpd.kl` 与 3 个 Nlscan 库 |

原始 stock APK 留档：`reference/stock-preload-keyboard-2.3.5.apk`（sha256 `e1ff68ce…`）；stock prefs 留档：`reference/hckeyboardhelper-hcKeyBoard.xml`。

### 2.3 构建产物（2026-12-30 22:50，`out/target/product/hc600s/`）

| 文件 | 字节 | SHA256 |
|---|---:|---|
| `system.img`（sparse） | 984,707,316 | `5929fa4139f17a709bd649fd9bf4269d3b63efbe18cd654b36033da9e5089072` |
| `product.img`（sparse） | 447,246,484 | `4d710bc58e90a91d7f0c61d9cf4f009a9bdcfe6c1dfe7acf38a13ff2328005ff` |
| `system_ext.img`（sparse） | 194,728,012 | `7136987987c1ba1e03e3814bb850b0b3034072aee347b87bd11ffe863c51f642` |
| `boot.img`（未变） | 19,441,664 | `d0c9b937b284c2ab015dabc4fcca6c399792abb7b8df50caf18a1c56599062e3` |
| `super_new4_sparse.img`（lpmake -S，4 GiB raw） | 1,918,826,032 | `8d200dc02b853f9e4efcad57605a58a47c2326501bf370c646c1c84ef1faacd5` |

`super_new4` 元数据：metadata slots 3 / max 65536 / `--virtual-ab`，group `main_a`/`main_b` 各 4,292,870,144；分区：`system_a` 987,721,728、`vendor_a` 304,119,808（stock 原样）、`product_a` 448,847,872、`system_ext_a` 195,313,664。备份在 `08-backups/hc600s/lineage-scan-images/super_new4_sparse.img`。

## 3. 刷写方式（重要发现）

- Lineage recovery-as-boot 里的 **fastbootd 读不到逻辑分区**：`adb reboot fastboot` / `fastboot reboot fastboot` 后 `is-userspace: yes`，但 `current-slot` 为空、`is-logical:product_a` → `Partition not found`、`partition-size:system_a` → `Could not open partition`（因此 `fastboot flash product/system` 报 `No such file or directory`）。stock ramdisk 的 fastbootd 正常。
- **可行替代（推荐）**：走 **bootloader fastboot 刷物理 `super`**：
  ```powershell
  adb reboot bootloader
  fastboot flash super C:\...\hc600s-super_new4_sparse.img   # 约 90 s
  fastboot reboot
  ```
  bootloader fastboot 的 `is-userspace: no`、`partition-size:super: 0x100000000`，支持 sparse 分块。
- BROM（mtkclient `w super`）仍可用作后备，但不再必需。

## 4. 实测结果（Enforcing，super_new4）

1. 全新 `/data`（`pm clear`）开机：`BootBroadCast` → `KeyBoardService` 自动启动，无需预置 prefs；自动生成的 prefs 里 `isOpenHelper=true`、`isOpenN1=true`、`isOpenCm60=false`。
2. 启动即打印 `N1打开成功`：`Product Name: NLS-N1 / Firmware U6102.ST.T12S.4 / Decoder IOTC0610 / HW V1.1 / SN <SCANNER_SN> / MFG 2023-03-17`。
3. 物理扫描键（keycode 291）：`KeyDownReceiver` 收到 `+291` → action 6 → `扫码二步 N1 扫码`；扫描条码回调 `<BARCODE_1>`、`<BARCODE_2>` → 广播 `android.scanservice.action.UPLOAD_BARCODE_DATA`（extra `barcode`）+ `com.hcpda.inputkeyboard`。
4. 松手（`KEY_UP`）→ action 4 → `new SoftEngine()` / `App StopDecode()`，**进程存活、无 FATAL、无 helper avc denial**。
5. `input keyevent 291` 验证框架补丁链路；`getevent`/`dumpsys input` 确认 `mtk-kpd` 使用 `/system/usr/keylayout/mtk-kpd.kl`。
6. 证据：`logs/phase4-scanner-state-20261230.txt`、`logs/phase4-scanner-logcat-20261230.txt`。

## 5. 已知项 / 后续

- `libNlscan*` 只装了 64-bit（app `primaryCpuAbi=arm64-v8a`，64-bit 进程）；未装 32-bit。
- logcat 有 `Dex checksum does not match for dex ... classes9.dex` 警告（dex 级 patch 后缓存校验提示），功能不受影响；如需消除可在后续整包重编 APK（需先修 apktool/aapt2 资源重编）或忽略。
- 扫描结果“输入到当前输入框”依赖 `com.hcpda.inputkeyboard` 广播的接收者；stock 系统 APK 扫描中也没发现该广播的静态接收者（stock 可能是业务 App/输入法动态注册）。`UPLOAD_BARCODE_DATA` 广播已验证发出，业务 App（保力等）可直接用；若要任意 EditText 自动上屏，需要再补一个接收/输入法。
- 未移植 `initbarcode`（`com.lz.initbarcode`，仅开机初始化 NVRAM `PRODUCT_INFO` 里的条码 SN，不参与扫描；NV 数据已初始化，非必需）。
- 未移植保力系统（`com.balilan.by_scan` / `uni.UNI165A230`）等业务 App。
- `/dev/cw_scannerctrl` 仍未使用（helper 走 `/dev/iodev` + `/dev/ttyS1`）；stock vendor policy 对 `system_app/platform_app` 的 `cw_scannerctrl_device` allow 仍在。
- 物理按键其余功能键的 keycode 尚未逐一确认（本次实测扫描键为 291；Our `mtk-kpd.kl` 同时映射了 250/251/252/253）。
