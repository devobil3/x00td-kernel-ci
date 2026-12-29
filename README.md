# X00TD (Zenfone Max Pro M1) Kernel CI

GitHub Actions build environment for the **ASUS Zenfone Max Pro M1 (`X00TD` / `sdm660`)** running **LineageOS 24.0 (Android 17, kernel 4.19)**.

> **Status:** Environment setup only. The workflow uses `workflow_dispatch` exclusively so nothing builds until you trigger it manually.

## Target Device Baseline

- **Device:** ASUS Zenfone Max Pro M1 (`X00TD` / `ASUS_X00T`, `sdm636` / `sdm660` platform)
- **ROM:** LineageOS `24.0-20261226-NIGHTLY-X00TD` (Android 17, `CP2A.260605.016`)
- **Kernel:** `4.19.325-cip136-st20-perf-g796bb6ddc67d`
- **Upstream Kernel Repo:** `LineageOS/android_kernel_asus_sdm660` (branch `lineage-24.0`, commit `796bb6ddc67d9595400670a1949b51d3e2770b80`)
- **Defconfig Merge Order** (from `LineageOS/android_device_asus_X00TD/BoardConfig.mk`):
  1. `vendor/sdm660-perf_defconfig`
  2. `vendor/common.config`
  3. `vendor/debugfs.config`
  4. `vendor/X00TD.config`
- **Image Format:** `Image.gz-dtb` (`BOARD_KERNEL_BASE := 0x00000000`, `BOARD_KERNEL_PAGESIZE := 4096`)
- **Partition Layout:** A-only, `boot` = `/dev/block/by-name/boot` (`/dev/block/mmcblk0p12`, 64 MB)
- **Toolchain:** Android Clang `r596125` (`clang 22.0.2`, matching the running ROM kernel)
- **Wi-Fi Driver:** In-tree `drivers/staging/qcacld-3.0` (`CONFIG_QCA_CLD_WLAN=y`, version `5.2.05.23C`, WCN3990, 2.4 GHz only)

## Repository Layout

- `.github/workflows/build-kernel.yml` — manual (`workflow_dispatch`) build & optional AnyKernel3 packaging workflow
- `configs/usb-wifi.config` — starter config fragment for `mac80211` + common USB Wi-Fi chipsets (`ath9k_htc`, `rt2800usb`, `rtl8xxxu`)
- `patches/` — drop-in directory for future kernel / `qcacld-3.0` `.patch` files

## Next Steps (When Ready to Build)

1. Back up stock `boot.img` from the device before flashing anything:
   ```sh
   adb root && adb wait-for-device
   adb shell 'cat /dev/block/by-name/boot' > stock_boot.img
   adb shell 'zcat /proc/config.gz' > stock_config
   ```
2. Trigger **Actions -> Build X00TD Kernel -> Run workflow** on GitHub.
3. Download the `AnyKernel3-X00TD-*.zip` (or `Image.gz-dtb`) artifact.
