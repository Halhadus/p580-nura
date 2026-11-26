# Sources

| Component | Source / revision |
|---|---|
| Nura pmaports | Git submodule, based on `43082c8c84b3a085b496fd6c969bd104d68afb2a`; branch `p580-nura` |
| pmbootstrap | 3.11.0 or later |
| Linux | kernel.org Linux 7.3.4; source and SHA512 in the P580 kernel APKBUILD |
| U-Boot | Official revision `7995bf8dea2d5b3eb7fcb836636f4773924ec35d` (2026.04-rc3), with P580 and runtime address patches |
| Mesa | 26.3.1; local override based on Alpine recipe `82a2f41f324afea53a5225f80242404f259f72a7`, with P580 Midgard spill fallback, upstream MR !46050 bundle-ID fix and a 64 MiB per-process BO-cache default on Mali-T830 |
| libcamera | 0.8.0; Nura override with CSIS match, P580 gain/black-level helpers and frame-start, captured-frame sequence and capture-error backports |
| P580 firmware | [P580 stock dump](https://github.com/Exynos7870-labs/samsung_gtanotexlwifikx_dump/tree/5eb24d166df949fe77ae122b882b200527af7e12), pinned revision `5eb24d166df949fe77ae122b882b200527af7e12` |
| Native QCA9377 SDIO firmware | linux-firmware revision `d7904d5b07a9e2c4cdd9f8b2c5a5faa9c6e665cf`; distribution notice installed by the firmware package |
| Downstream wiring | Valera1978 Samsung Exynos7870 kernel, revision `fd083ee596be966b36d0e6a027f18118fd3a5202` |

## Kernel patch provenance

[`origins.json`](../pmaports/device/testing/linux-samsung-gtanotexlwifi/origins.json) records the source repository, reference revision, upstream commit and local changes for imported kernel patches; `external_patches` records the additional mailing-list backports. Patch files and their application order are listed in the [kernel APKBUILD](../pmaports/device/testing/linux-samsung-gtanotexlwifi/APKBUILD).

The upstream reference is [`alessandro-fontana/linux-exynos7870`](https://github.com/alessandro-fontana/linux-exynos7870/tree/70676211b954eefc79ee71178c097bff96e43676), branch `gtaxlwifi/7.3`, revision `70676211b954eefc79ee71178c097bff96e43676`. [Compare subsequent upstream changes](https://github.com/alessandro-fontana/linux-exynos7870/compare/70676211b954eefc79ee71178c097bff96e43676...gtaxlwifi/7.3) when updating the patch series. The imported series includes fuel-gauge notifications, Exynos7870 MMC extended timeouts and the QCA9377 SDIO WoWLAN/recovery/DTIM/GTK-rekey fixes through patch `0150`.

Additional mailing-list backports:

- `0151`: [Exynos7870 DSIM active-high VSYNC FIFO flush](https://lore.kernel.org/all/20260809-exynos-dsim-fixes-v5-1-6e63dc6c238f@disroot.org/), by Kaustabh Chakraborty; adapted to the local link-init context while retaining P580 PLL sequencing and bootloader handover.
- `0152`: [Exynos USB PHY configuration-array bounds, v3](https://lkml.iu.edu/2610.2/09493.html), by Selvarasu Ganesan; backported configuration sizes and probe/xlate bounds to Linux 7.3.4.

The `1001`–`1005` patches contain local P580 board, panel, thermistor, camera-supply and panel-variant support.

## Userspace patch provenance

- Nura's [libcamera recipe](https://gitlab.nura.eco/postmarketOS/pmaports/-/blob/917fefaba5d2e221473acd96875b0bef8ed43973/temp/libcamera/APKBUILD) uses 0.8.0. That Nura revision has no Mesa override, so the local Mesa source follows Alpine edge's 26.3.1 release. Source archives and SHA512 digests are recorded in the [Mesa](../pmaports/temp/mesa/APKBUILD) and [libcamera](../pmaports/temp/libcamera/APKBUILD) APKBUILDs.
- The Panfrost BO-cache limit comes from [Alessandro Fontana's Mesa patch](https://github.com/alessandro-fontana/gtaxlwifi-lineageos/blob/c93fc96/patches/external_mesa/0001-LINEAGE-panfrost-Allow-capping-the-BO-cache.patch); the local adaptation defaults to 64 MiB on Mali-T830 only, with `PAN_BO_CACHE_MAX_SIZE` retaining its override behavior. The LLVM23 compatibility fix is already included in Mesa 26.3.1.
- Native libcamera backports come from [alessandro-fontana/android_external_libcamera](https://github.com/alessandro-fontana/android_external_libcamera/tree/95f6b20d917be23759710c1f85a6f2deab106e0a): [capture-node frame-start events](https://github.com/alessandro-fontana/android_external_libcamera/commit/c03d55867f8a0f0973928253ef1793cbcbfffe13), [captured-frame controls](https://github.com/alessandro-fontana/android_external_libcamera/commit/204324b0d6742674a265aed7a24e65963e9b0312), [lost-frame output cancellation](https://github.com/alessandro-fontana/android_external_libcamera/commit/080f0ae7b16b40903e3a8b526cdf862bdcd8142b) (native pipeline portion only), and [S5K4H5YC black level](https://github.com/alessandro-fontana/android_external_libcamera/commit/77b0d23500c1552982f7286b129a2f0faede59d1) added to the existing local helper.
- Graphics routing uses wlroots' `WLR_RENDER_DRM_DEVICE` and `WLR_DRM_DEVICES`, and Mutter's [preferred-primary udev tag and multi-GPU copy-mode setting](https://gitlab.gnome.org/GNOME/mutter/-/blob/51.0/doc/multi-gpu.md). The device package installs these for the P580 Panfrost/Exynos DRM arrangement.

## Packaging references

- [Nura deviceinfo reference](https://docs.nura.eco/pmaports/main/packaging/device-packages/deviceinfo-reference.html).
- [Firmware packaging](https://docs.nura.eco/pmaports/main/packaging/firmware-packages.html) and [kernel command lines](https://docs.nura.eco/pmaports/main/packaging/kernel-packages/kernel-cmdline.html).
- Existing pmaports `device-samsung-exynos7` and `device-samsung-n1awifi` packages for U-Boot/EFI and nested USERDATA installation; `device-motorola-dubai` for panel variants.
- [Nura source repositories](https://nura.eco/source-code/).
