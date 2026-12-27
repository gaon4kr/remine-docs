# 01 — Horizon performance tuning (4.9, proven on-device)

These tunes were validated on the working `horizon-kernel` (4.9) build and are the
baseline REMINE carries forward. All were measured with `dumpsys gfxinfo` plus an
automated `input swipe` A/B, after a settle period post-reboot (to avoid placebo).

## Scheduler / frequency

- **schedutil rate limits** — `kernel/sched/cpufreq_schedutil.c`:
  - `SUGOV_UP_RATE_LIMIT_US 0` (react to load immediately on the way up)
  - `SUGOV_DOWN_RATE_LIMIT_US 20000` (hold frequency 20 ms on the way down to avoid pumping)
  - Commit `e88c240c` (applied via web editor).
- **schedtune boost** — `/dev/stune/top-app/schedtune.boost`, `foreground/schedtune.boost`,
  `prefer_idle`. NOTE: MTK `perfservice` dynamically overrides these at runtime
  (observed top-app `0/80`, foreground `-80`), so a static boot-script value is not
  authoritative. This is why tunes belong in the kernel, not only a boot script.

## Memory

- **`vm.swappiness = 100`** — `mm/vmscan.c` `int vm_swappiness = 100;` (commit `17ae8d5f`).
  On a 4 GB device with zram, higher swappiness keeps anonymous pages reclaimable and
  reduces direct-reclaim stalls under app churn. Measured improvement in I/O-bound A/B.

## Network

- **BBR** — `CONFIG_TCP_CONG_BBR=y`, `CONFIG_DEFAULT_BBR=y` (horizon-s `99283db7`).
  BBR models bottleneck bandwidth + RTprop instead of loss-based congestion control,
  which stabilises ping and sustains throughput on a single LTE bearer.
- `scripts/horizon_net.sh` (horizon-s `2acdaf10`, `b549f739`) — runtime sysctls that
  complement BBR (buffer sizing, `tcp_fastopen`, etc.).

## What we deliberately did NOT do

- No modem/RF "band locking" or tower selection from the kernel. LTE band/CA is negotiated
  by the modem firmware + network; the AP kernel cannot raise the carrier's GHz allocation.
  Cat-7 DL/CA on MT6765 is a modem capability, not a kernel sysctl.
- No overvolt. Not exposed safely on this PMIC; risk outweighs gain.

## Measurement protocol (repeatable)

1. Reboot, wait for settle (no judging immediately after boot).
2. `dumpsys gfxinfo <pkg> reset`, run a fixed `input swipe` loop, `dumpsys gfxinfo <pkg>`.
3. Compare janky-frame % and percentile frame times A/B (tune on vs off).
4. Only claim a gain if the delta reproduces across runs.
