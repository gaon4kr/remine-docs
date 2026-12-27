# 05 — Treble compatibility & branch sets

## The correct model (corrected)

Android Treble splits **system** (framework/apps) from **vendor** (HALs + kernel modules).
Per source.android.com (shared system image / GSI documentation), a **newer system image can
run on an older vendor** as long as the vendor implements the required HAL/VINTF interfaces.
The hard, non-negotiable gate is the **kernel ↔ vendor module ABI** (symbol CRCs under
`CONFIG_MODVERSIONS`), *not* the Android release number.

Therefore the original claim "this will only boot Android 17, nothing below" was **wrong**.
A 4.19 vendor + kernel built for Lineage 24 can also underpin older systems/GSIs, and a newer
system can run on an older vendor.

## On-device evidence

The user booted an **Android 14 GSI** on the **Android 10 (ALPS 0.6) vendor + Horizon 4.9
kernel**. That is direct proof of newer-system-on-older-vendor working on this exact device.

## Version mapping (verified)

| Tree | Android | SDK | Kernel |
|---|---|---|---|
| ALPS-0.6 (`alps-mp-q0.mp1-V9.122.1`) | 10 | 29 | 4.9 |
| LineageOS 19.1 | 12L | 32 | 4.9 (`certus_defconfig`) |
| LineageOS 24.0 | 17 | — | 4.19.325 (`mt6765_defconfig` + `xiaomi/cereus.config`) |

## Branch sets

- `remine-vendor@lineage-24.0` (default) — 4.19 erofs vendor (our target).
- `remine-vendor@lineage-24.0-4.9` — 4.19-era userspace on 4.9 kernel variant.
- `remine-vendor@lineage-19.1` — ext4, `certus_defconfig`, `kernel/xiaomi/mt6765` (4.9).
- `remine-kernel@remine-s` — 4.19.325 + Horizon tunes (working branch).

## Open question (dropped for now)

The exact 4.9 kernel repo/branch used by Lineage 19.1 was not located with certainty. Since
the 4.19 path is the goal and Treble makes the Android-version gate a non-issue, the
"find the 19.1 4.9 kernel" ask was **dropped** rather than guessed. If ever needed, ask the
user (trust his knowledge) rather than assume a repo path.

## Sources

- source.android.com — Treble / shared system image (GSI) documentation.
- On-device GSI boot test (user-reported, Android 14 GSI on ALPS 0.6 vendor).
- Device tree `BoardConfig.mk` for both `lineage-19.1` and `lineage-24.0`.
