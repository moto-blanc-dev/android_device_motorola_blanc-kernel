# Prebuilt GKI 6.12 Kernel for Motorola Razr Fold (`blanc`)

Self-compiled, stamped **Android 16 GKI 6.12 (`KMI_GENERATION=5`)** kernel image and matching `system_dlkm` kernel modules for **Motorola Razr Fold (`blanc` / `SM8845` / `canoe`)**.

## Kernel Info

- **Version**: `Linux version 6.12.38-android16-5-gb059e02d4f1b-4k #1 SMP PREEMPT Mon Dec 14 22:46:32 UTC 2026`
- **Source Branch**: `common-android16-6.12-2025-09` (pinned commit `b059e02d4f1b0c8858aa54810e778feb252d306b` — **191 commits / 9 months newer** than stock `1d46253471dd`)
- **Reproducible Manifest**: [`moto-blanc-dev/kernel_manifest`](https://github.com/moto-blanc-dev/kernel_manifest)

## KMI ABI Gate Result

Verified against **all 660 stock vendor `.ko` modules** (`333` in `vendor_boot` ramdisk + `327` in `vendor_dlkm`):

```text
RESULT: modules=660 matched=31952 vendor_internal=4286 missing=0 crc_mismatch=0
PASS: 0 missing symbols, 0 CRC mismatches!
```

> **Important**: All 660 stock `blanc` vendor modules are built against `KMI_GENERATION=5` (`CONFIG_GENDWARFKSYMS=y`). Do **not** bump to `KMI_GENERATION=6` or `7` (`android16-6.12-2025-12`+), which introduces 1,959 unique / 16,451 total symbol CRC mismatches.

## Contents

- `Image` — Uncompressed arm64 GKI 6.12 kernel image (`~39 MiB`)
- `system_dlkm/*.ko` — 103 matching stamped GKI `system_dlkm` modules
- `system_dlkm/modules.load` — Flattened `system_dlkm` load order
- `check_kmi.py` — Standalone ELF symbol + `__kcrctab` CRC ABI checker
