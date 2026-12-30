# Prebuilt Android 17 (6.18) Kernel & Modules for Motorola Razr Fold (`blanc`)

Self-compiled, stamped **Android 17 GKI 6.18** kernel image and complete matching Qualcomm/Motorola vendor kernel modules for **Motorola Razr Fold (`blanc` / `SM8845` / `alor` / `canoe`)**.

## Kernel Info

- **Version**: `Linux version 6.18.21-android17-5-gfbfffc24e1d0-4k` (4K page size, Clang 22.0.1 `r584948c`)
- **Base Release**: AOSP `common-android17-6.18-2026-06` + Motorola `MMI-A172CW.36-19-4`
- **Reproducible Manifest**: [`moto-blanc-dev/kernel_manifest` (`android17-6.18`)](https://github.com/moto-blanc-dev/kernel_manifest/tree/android17-6.18)

## Verification Gates

```text
VERMAGIC GATE: checked=789 expected_prefix='6.18.21-android17-5-gfbfffc24e1d0-4k' mismatches=0
KMI/CRC GATE:  modules=789 matched=41970 vendor_internal=4628 missing=0 crc_mismatch=0
```

## Contents

- `Image` (`41.1 MiB`) — Stamped arm64 GKI 6.18 kernel image
- `system_dlkm/*.ko` — 105 stamped GKI `system_dlkm` modules + `modules.load` (77 entries) + `modules.blocklist` (blocks GKI `zram`/`zsmalloc` in favor of Motorola HybridSwap in `vendor_dlkm`)
- `vendor_boot.img` (`9.5 MiB`, raw/unsigned) — Header v4 with stock `W3WBC36V.36-61-ST4.8` DTB/bootconfig/`fstab.qcom` and 314 6.18 vendor ramdisk `.ko` modules (incl. 6.18 transitive dep `synx-impl.ko`)
- `vendor_dlkm.img` (`35.6 MiB`, raw/unsigned EROFS lz4) — Stock SELinux contexts, 364 6.18 vendor `.ko` modules, `modules.load` (358 entries), `modules.blocklist`, and `etc/build.prop`
- `recovery_touch_modules/*.ko` — 6 Goodix THP recovery touch modules compiled with 6.18 vermagic
- `check_kmi.py` — Standalone ELF symbol + `__kcrctab` CRC ABI verifier

> **AVB Note**: `vendor_boot.img` and `vendor_dlkm.img` are stored raw (unsigned). Sign `vendor_boot.img` with `avbtool add_hash_footer --partition_size 100663296` and `vendor_dlkm.img` with `avbtool add_hashtree_footer --hash_algorithm sha256 --partition_name vendor_dlkm` using your AVB key before embedding into `vbmeta.img`.
