# 04 — Vendor erofs image & flashable zip

## Why a block image, not a file copy

The working ALPS 0.6 vendor zip (`ALPS-Vendor-0.6-ARM64-cereus.zip`) uses
`block_image_update` + a raw `boot.img`. The 4.19 vendor partition is **EROFS (read-only)**,
so we must ship a whole block image and `dd` it to the partition — not copy files into a
mounted rw filesystem.

Device tree `BoardConfig.mk` (`lineage-24.0`):
- `BOARD_VENDORIMAGE_FILE_SYSTEM_TYPE := erofs`
- `BOARD_VENDORIMAGE_PARTITION_SIZE := 805306368` (768 MiB)
- AVB: `--set_hashtree_disabled_flag --flags 2` → hashtree disabled, **no AVB footer needed**.

## Packager: `scripts/build-vendor-zip.sh`

This `.sh` is the **CI packager (source code)**, not the flashable artifact. It builds
`vendor.img` and then wraps it into `RemineVendor-flashable.zip`. Steps:
1. Stage blobs: `cp -a` vendor `proprietary/vendor` into a staging root.
2. Permissions: dirs 755, files 644, ELF + `*.sh` 755.
3. **SELinux labels (needs root):** `sudo python3` labeling pass — catch-all
   `/vendor(/.*)? → vendor_file`, then device `file_contexts` last-match wins;
   `setfattr security.selinux`.
4. `sudo mkfs.erofs "$OUT/vendor.img" "$STAGE/root"` — **no `-b` flag** (see below).
5. `sudo chown` the image back to the runner.
6. Guards: erofs superblock `blkszbits` at file offset **1036 must equal 12** (4 KiB);
   image size `<= 805306368`.
7. Verify: `sudo mount -t erofs` loop + `ls -Z`, else `fsck.erofs`.
8. Build zip: shell `update-binary` (`dd` to `by-name/vendor`, size-guarded) +
   `updater-script`; `( cd "$ZIPDIR" && zip -q -r "$OUT/RemineVendor-flashable.zip" . )`.

## What you actually flash

- **`RemineVendor-flashable.zip`** — the recovery-flashable artifact (TWRP/OrangeFox).
  Inside it there *is* a shell script, `META-INF/com/google/android/update-binary`; that is
  normal — recovery executes it to `dd` the image. You flash the **.zip**, never the `.sh`.
  Produced by run `52045413728`: inner zip 108,429,414 B; GitHub artifact
  `RemineVendor-flashable` 107,884,577 B.
- `vendor.img` — the raw erofs block image (275,472,384 B; artifact `vendor-image`).
  Flashable only by `dd`/fastboot, not by recovery zip on its own.
- `scripts/build-vendor-zip.sh` — the packager source in the repo. Not flashable.

## CI failures & fixes (chronological)

1. **`setfattr security.selinux` EPERM** (non-root runner) → moved labeling + `mkfs.erofs`
   under `sudo`, then `chown` back. Commit `460a75dc`.
2. **`mkfs.erofs: invalid option -- 'b'`** — ubuntu-22.04 ships **erofs-utils 1.4**, which has
   **no `-b` flag**. Verified locally with the jammy `erofs-utils_1.4-1_amd64.deb`:
   `-b` → exit 1; without `-b` → exit 0 and `blkszbits == 12`; `fsck.erofs` exit 0.
   Fix: drop `-b`, add the `blkszbits == 12` guard. Commit `4c8802c8`.
3. **`zip error: Could not create output file (out/RemineVendor-flashable.zip)` exit 15** —
   the zip step `cd`s into `$ZIPDIR`, so a **relative `$OUT`** no longer resolves.
   Image itself was fine (275472384 bytes, labels OK). Because the build step failed, the
   workflow's zip upload (`if: success()`) was skipped and only `vendor-image`
   (`if: always()`) was uploaded — hence **no .zip artifact on run 3**.
   **Fix `52e5f330`:** absolutize right after `mkdir -p "$OUT"`:
   `OUT="$(cd "$OUT" && pwd)"`. Run `52045413728` then **succeeded** and uploaded the zip.

## Local verification assets

- `/tmp/erofs-test/pkg/usr/bin/{mkfs,fsck,dump}.erofs` — extracted jammy erofs-utils 1.4.
- `/workspace/projects/vendor06/vendor06.zip` — the known-good 0.6 vendor zip (reference).
