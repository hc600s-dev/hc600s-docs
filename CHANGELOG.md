# Changelog

## v1.0.1 — 2026-12-31

Documentation, licensing and safety corrections after review. No code or
image changes; the tested build remains `18.1-20261231-UNOFFICIAL-hc600s`
(`super_new6`).

- Added `DEVICE-IDENTITY.md`: unified HC600S / SP-HC600S naming, public
  vendor sources and the limits of what is known about the vendor
  relationship, verified hardware specs (including the battery gauge vs
  vendor-sheet discrepancy).
- Added `TEST-MATRIX.md`: per-subsystem status with evidence, open items,
  and explicit **OTA not supported** status.
- Rewrote `FLASHING.md`: OTA unsupported, rollback boundaries, slot-b and
  recovery-fastbootd caveats, data-loss and red-line warnings.
- Added `LICENSE-SCOPE.md` and reworked licence wording: removed absolute
  compliance/safety guarantees; CC-BY-4.0 / Apache-2.0 / GPL-2.0-only
  boundaries stated per path; stock-derived material excluded from the
  project licence.
- Sanitized one private WSL host IP in `runbook.md`; neutral wording on
  vendor relationship in `kernel-research/README.md` and `runbook.md`.
- `README.md` now leads with project status, repository links and the
  build/flash short form.
- v1.0.0 source archive is superseded and was withdrawn from the release
  assets because its `runbook.md` contained that private IP address.

## v1.0.0 — 2026-12-31

Initial public release of the sanitized documentation set.

- Phase 1–6 analysis, runbook, skeleton notes.
- Kernel research notes + stock 4.19.127 config + GPL request template +
  OPPO/Jami `k62v1_64_bsp` defconfigs (GPL-2.0, attributed).
- Added `BUILDING.md`, `FLASHING.md`, `FAQ.md`.
- Redacted serial, SSIDs, LAN IP, TF card UUID/volume, scanner SN, scanned
  barcodes and local machine paths. Raw logs and backups intentionally not
  published.
