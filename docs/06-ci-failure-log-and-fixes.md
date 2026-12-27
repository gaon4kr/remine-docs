# 06 — CI failure log & fixes

Every failure below was read from the actual job log, diagnosed, fixed minimally, and re-run.
Commit convention: description + `Credit: gaon4kr`.

## remine-kernel (Build Kernel)

| Run | Branch/commit | Result | Cause | Fix |
|---|---|---|---|---|
| 1 | `remine-s` @ `120a7d62` | fail | clang 11 rejects MTK's `-Wno-pointer-to-enum-cast` / `-Wno-unaligned-access`; `-Werror,-Wunknown-warning-option` fatal | `49fd07b0`: `KCFLAGS="-Wno-unknown-warning-option"` |
| 2 (`52040254952`) | `remine-s` @ `49fd07b0` | **failure** (finalized 02:56:55Z) | compile step failed at 02:29:48Z after 39 min; runner died at that moment, so `failure()`/`always()` steps never ran; log archive 404 forever, zero artifacts → exact compiler error unrecoverable | `bcaa0103`: CI hardening (see run 3) |
| 3 (`52050187344`) | `remine-s` @ `bcaa0103` | in progress | hardening run: free runner disk, `df`/`free` telemetry, `timeout-minutes: 120`; triggered via `workflow_dispatch` because the push event created no run | — |

### Run 2 orphan incident (2026-12-27, verified via GitHub API)

- Job `160907068522`: steps 1–5 success (checkout, deps, clang-r383902, defconfig
  merge). "Compile kernel" ran 01:50:19Z → 02:29:48Z (~39 min), conclusion
  **failure**. Steps 7–10 ("Package AnyKernel3", "Show build errors"
  `if: failure()`, both uploads incl. `if: always()`) and post-checkout all
  reported `skipped`; "Complete job" success at 02:29:49Z.
- The run object stayed `status: in_progress` with `updated_at: 01:48:50Z`
  (older than the step end) until GitHub reconciled it at **02:56:55Z** as
  `completed / failure`. No runner was executing it during that window.
- `GET /actions/jobs/160907068522/logs` → HTTP 404 both before and after
  finalization: logs are uploaded by the runner at job end, and a runner that
  dies mid-job never uploads them. Run artifacts: `total_count: 0`.
- Contrast run 1: died in ~90 s at `kernel/bounds.s` on the unknown-warning
  flag. Run 2 compiled 39 min, so the `KCFLAGS` fix worked; run 2's failure is
  a different, later one whose identity is lost with the logs.
- Hypothesis (explicitly NOT proven): resource exhaustion on the standard
  runner. `mt6765_defconfig` carries `CONFIG_DEBUG_INFO=y`, `CONFIG_LTO_CLANG=y`,
  `CONFIG_CFI_CLANG=y`, so a full MTK `out/` is very large; disk exhaustion at
  failure time would both fail make and kill the agent when it cannot write
  temp files — matching the observed signature. Freeing runner disk is
  established practice: 18,592 public workflow files remove `/usr/share/dotnet`,
  `/usr/local/lib/android`, `/opt/ghc`, … (e.g.
  `tensorflow/io/.github/workflows/build.space.sh`).
- **gaon4kr decision (2026-12-27): run 2 left exactly as-is; no cancel, no
  monitoring of run 2.** Later, gaon4kr asked for the kernel to compile before
  testing, authorizing run 3.
- Run 3 hardening (`bcaa0103`, CI-only, no kernel source/config change):
  free-disk step, `df -h` / `free -h` before and after compile,
  `timeout-minutes: 120`. If it fails again the runner now has headroom to
  reach "Show build errors" and the `if: always()` `build.log` upload, so the
  exact error becomes readable.
- Trigger note: the `bcaa0103` push created no run (workflow-only commit);
  run 3 was started with `workflow_dispatch` on `remine-s` (HTTP 204).

## remine-vendor (Build Vendor Zip)

| Run | Commit | Result | Cause | Fix |
|---|---|---|---|---|
| 1 (`52038153841`) | `a190867a`/`89e4e55c` | fail | `setfattr security.selinux` EPERM (non-root) | `460a75dc`: sudo labeling + sudo mkfs + chown |
| 2 (`52039290800`) | `460a75dc` | fail | `mkfs.erofs: invalid option -- 'b'` (erofs-utils 1.4) | `4c8802c8`: drop `-b`, add blkszbits==12 guard |
| 3 (`52044028684`) | `4c8802c8` | fail at zip | relative `$OUT` unresolvable after `cd "$ZIPDIR"`; image OK (275472384 B); zip upload skipped (`if: success()`) so only `vendor-image` uploaded | `52e5f330`: absolutize `OUT` |
| 4 (`52045413728`) | `52e5f330` | **success** | — | flashable zip produced |

### Run 4 verification (from job `160923716878` log)

- `labeled 1027 paths`
- `mkfs.erofs 1.4`
- `vendor.img size: 275472384 (limit 805306368)`
- loop-mount `ls -Z`: `u:object_r:vendor_file:s0` on bin/data/etc/firmware/lib/lib64/thh
- `-rw-r--r-- ... 108429414 ... out/RemineVendor-flashable.zip` then `OK`
- Artifacts: `RemineVendor-flashable` = 107,884,577 B (id 17950655056);
  `vendor-image` = 111,052,785 B (id 17950465476).
  (Artifact sizes are the GitHub-zipped wrappers; the inner flashable zip is 108,429,414 B.)

## horizon-kernel (historical, 4.9)

| Commit | Change |
|---|---|
| `e994a892` | restore 8 ABI-affecting configs → WiFi/BT/mic fixed |
| `b903691d` | `IDLE_BALANCE_ENHANCEMENT` typo fix |
| `37f04fcd` | `MTK_SCHED_TRACERS` off → vmlinux multiple-definition link fix |
| `e88c240c` | schedutil up=0 / down=20000 |
| `17ae8d5f` | `vm_swappiness=100` |

## Toolchain / environment facts verified

- erofs-utils 1.4 (jammy): no `-b`; default block = host page size 4096; superblock
  `blkszbits` at offset 1036 must be 12. Confirmed by extracting the official
  `erofs-utils_1.4-1_amd64.deb` and running mkfs/fsck locally.
- clang-r383902 = clang 11; mirror `crdroidandroid/...clang-6443078` branch `10.0`.
- SELinux xattrs (`security.selinux`) require root → `sudo` in CI.
