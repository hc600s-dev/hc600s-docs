# License scope and third-party material

This repository mixes original documentation with files that are **not**
licensed under the repository's CC-BY-4.0 `LICENSE`. The table below is the
authoritative scope for this repository.

| Path | License / status | Notes |
|---|---|---|
| All `.md` documents in the root and `analysis/` (`README.md`, `BUILDING.md`, `FLASHING.md`, `FAQ.md`, `TEST-MATRIX.md`, `DEVICE-IDENTITY.md`, `ARCHIVE.md`, `CHANGELOG.md`, `SKELETON-NOTES.md`, `runbook.md`, `analysis/*.md`, `kernel-research/README.md`, this file) | **CC-BY-4.0** (see `LICENSE`) | Original text written for this project. Attribution: "The HC600S LineageOS Port Contributors". |
| Code snippets embedded in those documents (shell/Python/Makefile/Java fragments) | **Apache-2.0** | Full text in `LICENSES/Apache-2.0.txt`. They may also be reused under the document's CC-BY-4.0 where compatible. |
| `kernel-research/hc600s-config-4.19.127.txt` | **GPL-2.0-only** | Concatenated kernel configuration read from the test device (`/proc/config.gz`) and decompressed; it is Linux-kernel-derived. GPLv2 text: `LICENSES/GPL-2.0-only.txt`. No source file was modified. |
| `kernel-research/oppo-k62v1_64_bsp_defconfig.txt` | **GPL-2.0-only** | Copy of `arch/arm64/configs/k62v1_64_bsp_defconfig` from <https://github.com/oppo-source/android_kernel_oppo_mt6765> (branch `oppo/mt6765_r_11.1.4_a16`); copyright belongs to its authors. |
| `kernel-research/jami-k62v1_64_bsp_defconfig.txt` | **GPL-2.0-only** | Copy of the same-named defconfig from <https://github.com/JamiKettunen/android_kernel_duoqin_mt6761> (branch `android-11.0`); copyright belongs to its authors. |
| `kernel-research/gpl-request-template.txt` | **CC-BY-4.0** | Original template text (not legal advice). |
| `LICENSE`, `LICENSES/Apache-2.0.txt`, `LICENSES/GPL-2.0-only.txt` | the respective licence text itself | Not modified. |

## No OEM binaries here

This repository contains no OEM APK, `.so`, kernel binary, dtb/dtbo, ROM
image, firmware, backup or device-unique identifier. The vendor kernel
binary for this device is **not** redistributed by this project; it is
GPL-2.0-licensed software obtained by device owners from their own unit.
"Not redistributed here" is a statement about this repository's contents,
not a legal opinion or a guarantee about third parties' compliance. If you
received the vendor firmware, the GPLv2 correspondence obligation runs
with the party that supplied it to you; `kernel-research/gpl-request-template.txt`
is a starting point for asking them for the source.

## Trademarks

LineageOS, Android, MediaTek, HC600S, SP-HC600S, Sunpn, 讯鹏科技,
Xlioniote, 信联智能 and other names are trademarks or product names of
their respective owners. This is an independent community project, is not
an official product of any of those parties, and does not use their logos.
Names are used only to identify the hardware, the compatible software or
the source of a file.
