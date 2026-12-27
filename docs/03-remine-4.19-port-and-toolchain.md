# 03 — REMINE 4.19 port & toolchain

## Why 4.19

Horizon is 4.9. The parent `7829hw/android_kernel_xiaomi_mt6765` provides a **4.19.325**
tree for the same MT6765/cereus silicon, used by LineageOS 24.0. Porting Horizon's tunes onto
4.19 gives a newer kernel base while keeping the measured gains.

Forked to `gaon4kr/remine-kernel`. Branches: `lineage-24.0`, `lineage-24.0-prelayer`,
`remine-s` (our working branch).

## Toolchain (verified)

- 4.19 MTK builds with **clang-r383902 (clang 11)**, `LLVM=1 LLVM_IAS=1`.
- Mirror used in CI: `crdroidandroid/android_prebuilts_clang_host_linux-x86_clang-6443078`,
  branch `10.0` (= clang-r383902).
- (For reference, the 4.9 Horizon tree uses NDK r21e / clang 9 — different toolchain.)

## Config merge

`arch/arm64/configs/xiaomi/cereus.config` is merged on top of `mt6765_defconfig` via
`scripts/kconfig/merge_config.sh` in CI. Added:
- `CONFIG_TCP_CONG_BBR=y`, `CONFIG_DEFAULT_BBR=y` (commit `9ae3d8c9`).

Device tree `7829hw/android_device_xiaomi_cereus@lineage-24.0` `BoardConfig.mk` confirms:
`TARGET_KERNEL_CONFIG := mt6765_defconfig xiaomi/cereus.config`,
`TARGET_KERNEL_SOURCE := kernel/xiaomi/mt6765-4.19`.

## Ported scripts / packaging

- `scripts/horizon_perf.sh` (`a3bd2fd8`) — runtime perf sysctls.
- `scripts/horizon_net.sh` (`b6441f43`) — BBR-companion net sysctls.
- `scripts/anykernel.sh` (`10e4b5c7`) — AnyKernel3 flasher; `BLOCK=/dev/block/mmcblk0p28`
  (cereus boot partition).
- `README.md` (`7b708d31`).

## CI

`.github/workflows/build-kernel.yml` (`120a7d62`, then `49fd07b0`):
- checks out kernel + clang mirror, merges defconfig + cereus.config, builds with LLVM=1,
  packages AnyKernel3 zip.
- **Fix `49fd07b0`:** MTK Makefile emits `-Wno-pointer-to-enum-cast` / `-Wno-unaligned-access`
  which clang 11 doesn't know; with `-Werror,-Wunknown-warning-option` that was fatal.
  Added `KCFLAGS="-Wno-unknown-warning-option"` so unknown `-Wno-*` are ignored.

## Current state

Run `52040254952` (`remine-s` @ `49fd07b0`) is on its **first full compile** — slow, exactly
like Horizon's first build. Past the flag error; compiling.
