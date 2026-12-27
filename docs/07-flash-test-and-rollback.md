# 07 — Flash test & rollback plan

Experimental. The 4.19 kernel + 4.19 vendor have **not** been boot-tested yet. Do this only
after both CI artifacts exist, and **back up first**.

## Preconditions

- `remine-kernel` run produces `Image` / AnyKernel3 zip (boot).
- `remine-vendor` run produces `RemineVendor-flashable.zip` (vendor block image).
- A LineageOS 24.0 (Android 17) system installed, or a compatible GSI.
- Recovery / fastboot access, and a known-good fallback (the working Horizon 4.9 + 0.6 vendor).

## Backup (before anything)

From a root shell (Termux `su`) or recovery:
```
dd if=/dev/block/mmcblk0p28 of=/sdcard/boot-backup.img
dd if=/dev/block/by-name/vendor of=/sdcard/vendor-backup.img
```
Pull both off-device. These are the restore points.

## Flash order

1. Flash the **vendor** zip (`RemineVendor-flashable.zip`) — it `dd`s `vendor.img` to
   `by-name/vendor` (size-guarded to <= 805306368).
2. Flash the **kernel** AnyKernel3 zip — writes boot to `mmcblk0p28`.
3. Reboot. Allow a settle period before judging performance or connectivity.

## Verify

- Boot completes (no bootloop / mi-logo hang).
- **WiFi** associates and passes traffic.
- **Bluetooth** pairs / scans.
- **Microphone** records (the exact failure mode from the 4.9 S edition — must not recur).
- `lsmod` shows `wmt_drv`, `wmt_chrdev_wifi`, `wlan_drv_gen4m`, `bt_drv` loaded (no
  "disagrees about version of symbol" in `dmesg`).
- Performance A/B per `docs/01`.

## Rollback

If boot fails or connectivity is dead:
```
dd if=/sdcard/boot-backup.img of=/dev/block/mmcblk0p28
dd if=/sdcard/vendor-backup.img of=/dev/block/by-name/vendor
```
or restore via recovery / reflash the known-good Horizon 4.9 + 0.6 vendor zip.

## If modules reject (CRC mismatch)

That means the 4.19 kernel config diverged from the 4.19 vendor's ABI. Diff
`mt6765_defconfig + xiaomi/cereus.config` against the vendor base and restore any
ABI-affecting option (see `docs/02`). Do not strip configs to "clean up".
