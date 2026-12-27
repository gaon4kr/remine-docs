# 02 — Module ABI & the WiFi/BT/mic failure

## Symptom

On the Horizon "S" edition, WiFi, Bluetooth and the microphone all died while the
performance tunes still worked. Base `alps-0.6` was fine.

## Root cause: CONFIG_MODVERSIONS per-symbol CRC gate

MTK connectivity on this device ships as **standalone prebuilt modules**, not built-in:
`wmt_drv`, `wmt_chrdev_wifi`, `wlan_drv_gen4m`, `bt_drv` (plus the built-in path under
`CONFIG_WLAN_DRV_BUILD_IN`). These `.ko` files are compiled against the *vendor's* kernel
headers.

With `CONFIG_MODVERSIONS=y`, `kernel/module.c:check_version()` compares a **CRC per
exported symbol**. If a config change alters a struct that a symbol's prototype touches
(e.g. `task_struct`), the CRC changes and the prebuilt module is rejected with
`disagrees about version of symbol ...`. `same_magic()` ignores the release string when
CRCs are present, so the mismatch is purely structural.

The S edition had **stripped debug/instrumentation options** that affect `task_struct`
layout. That changed CRCs → every prebuilt connectivity module failed to load → WiFi/BT/mic
dead. The performance tunes were unrelated and kept working.

## Fix: restore the ABI-affecting options (commit `e994a892`)

Restored the 8 options whose presence/absence changes `task_struct`/symbol CRCs, including
`PSI`, `MEMCG`, `TASK_DELAY_ACCT`, `FAULT_INJECTION`/`make_it_fail`, `SCHEDSTATS`, tracers and
`DYNAMIC_DEBUG` as they existed in the base. **These were in the base all along** — an earlier
mis-attribution blamed them; corrected. They are not "performance features to remove"; they
are part of the ABI contract with the prebuilt vendor modules.

### What `make_it_fail` means

`CONFIG_FAULT_INJECTION` + `make_it_fail` is a **debug fault-injection** facility (fail
allocations on demand for testing). It is not malicious and not a performance knob. It was
present in the base defconfig; removing it changed CRCs. Restoring it restores ABI parity.

## Separate link-time bug: MTK_SCHED_TRACERS (commit `37f04fcd`)

`CONFIG_MTK_SCHED_TRACERS=y` produced **multiple-definition tracepoint symbols** in `vmlinux`
under clang/lld. Set it off. This is a link error, distinct from the module-CRC issue.

## Transcription typo (commit `b903691d`)

An earlier edit wrote `IDLE_BALANCE_ENHANCE` (dropped `MENT`). Corrected to
`IDLE_BALANCE_ENHANCEMENT`, verified byte-for-byte against upstream.

## Lesson

On MTK with prebuilt connectivity `.ko`, **never strip ABI-affecting configs** to "clean up"
a defconfig. Diff against the vendor base defconfig and keep every option that touches
`task_struct` or exported-symbol prototypes. Performance tunes must be additive, not
subtractive, relative to the vendor ABI.
