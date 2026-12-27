# Project REMINE

Make **cereus** (Redmi 6 / MediaTek MT6765) run **LineageOS 24.0 (Android 17)** on a
**4.19.325** kernel, carrying over the performance tuning proven on Horizon (4.9).

> **Naming:** "REMINE" is inspired by **RESCENE** — fan naming only. This is a personal
> fan-inspired project name, **not a collaboration** and implies no affiliation.

## Status (work in progress)

- Not guaranteed to boot yet. Treat every flash as experimental; back up first.
- `remine-kernel` @ `remine-s`: run 3 (`52050187344`, `bcaa0103`) compiling with
  runner disk headroom, resource telemetry and a 120-minute job timeout. Run 2
  finalized `failure` with unrecoverable logs; see
  [`docs/06`](docs/06-ci-failure-log-and-fixes.md).
- `remine-vendor` @ `lineage-24.0`: **green** — run 4 (`52045413728`) produced
  `RemineVendor-flashable.zip` (labels, 4 KiB block, size all verified;
  [`docs/04`](docs/04-vendor-erofs-and-flashable-zip.md)).

## Correction (kept from the original note)

I included the original README claiming this would "only boot Android 17". **That was wrong.**
Treble decouples system from vendor: a *newer* system can run on an *older*
vendor + kernel. The real gate is the **kernel ↔ vendor module ABI**, not the Android
version. See [`docs/05-treble-compatibility-and-branch-sets.md`](docs/05-treble-compatibility-and-branch-sets.md).

## Repository map

| Repo | Forked from | Purpose | Active branch |
|---|---|---|---|
| `gaon4kr/remine-kernel` | `7829hw/android_kernel_xiaomi_mt6765` | 4.19.325 kernel + Horizon tunes | `remine-s` |
| `gaon4kr/remine-vendor` | `7829hw/proprietary_vendor_xiaomi_cereus` | 4.19 vendor blobs → erofs `vendor.img` + flashable zip | `lineage-24.0` |
| `gaon4kr/horizon-kernel` | (ALPS 0.6 lineage) | 4.9 kernel, stable & working | `alps-0.6`, `horizon-s` |
| `gaon4kr/remine-docs` | — | this documentation | `main` |

## Documentation index

1. [Horizon performance tuning](docs/01-horizon-performance.md)
2. [Module ABI & the WiFi/BT/mic failure](docs/02-module-abi-and-connectivity.md)
3. [REMINE 4.19 port & toolchain](docs/03-remine-4.19-port-and-toolchain.md)
4. [Vendor erofs image & flashable zip](docs/04-vendor-erofs-and-flashable-zip.md)
5. [Treble compatibility & branch sets](docs/05-treble-compatibility-and-branch-sets.md)
6. [CI failure log & fixes](docs/06-ci-failure-log-and-fixes.md)
7. [Flash test & rollback plan](docs/07-flash-test-and-rollback.md)
8. [GSI setup: resize system by repartitioning](docs/08-gsi-setup.md)

## Ground rules used throughout

- Verify against real sources (kernel.org, source.android.com, upstream GitHub) before claiming.
- Commit convention: description of the change + `Credit: gaon4kr`. No co-author trailers.
- Every CI failure is diagnosed from its log, fixed minimally, and re-run — never guessed.
