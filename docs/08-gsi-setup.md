# GSI Setup

Resizing the **system** partition on cereus so a modern GSI fits, by taking the
space from **userdata** (the 32 GB / 64 GB storage partition). Summary of
[Ravindu Deshan's repartitioning guide](https://ravindu644.medium.com/repartitioning-android-devices-to-modify-partition-sizes-c6a6aa1ec7e2)
(Medium, 2025-01-24), adapted to cereus with gaon4kr's established practice:
**system >= 5 GB (5120 MB)**, userdata is the donor.

> The article's author warns: do not copy his numbers, they are for his device.
> Every Start/End below must come from **your own saved partition table**.
> Repartitioning **destroys userdata**. Back up personal files off-device first.

## Why repartition at all

cereus uses **physical GPT partitions** (`/dev/block/by-name/system`,
`by-name/vendor`, boot = `mmcblk0p28`, see
[`07-flash-test-and-rollback.md`](07-flash-test-and-rollback.md)), not a dynamic
`super` partition. The official GSI workaround
(`fastboot delete-logical-partition product_a`) only applies to dynamic-partition
devices; on cereus the GPT itself must be edited, which is what the article
teaches. Treble rules for which GSI can boot are in
[`05-treble-compatibility-and-branch-sets.md`](05-treble-compatibility-and-branch-sets.md).

## Requirements (article)

- PC + USB cable, SDK platform-tools (`adb`, `fastboot`)
- TWRP (or any custom recovery) on the device
- `parted` binary, verified present in
  [ravindu644/android-partition-tools](https://github.com/ravindu644/android-partition-tools)
  (470788 bytes):

```bash
curl -L -o parted https://github.com/ravindu644/android-partition-tools/raw/refs/heads/main/parted
```

## Pre-checks (official GSI compliance checks)

From a booted system or recovery adb:

```bash
adb shell getprop ro.treble.enabled      # must print: true
adb shell getprop ro.product.cpu.abi     # cereus: arm64-v8a -> use an arm64 GSI
```

Source: <https://developer.android.com/topic/generic-system-image#device-compliance>

## Step 1 - recovery, unmount everything

Boot TWRP, connect USB. In TWRP **Mount** menu, unmount every partition
(article step 1 note). Nothing may be mounted while the GPT is edited.

## Step 2 - push parted

On the PC:

```bash
adb push parted /sbin/parted
adb shell
```

In the recovery shell:

```bash
chmod +x /sbin/parted
```

## Step 3 - open the disk

```bash
ls /dev/block/
```

The primary block is `mmcblk0` on cereus (eMMC; same device as
`mmcblk0p28` in doc 07). On other devices it may be `sda` (article's case).

```bash
parted /dev/block/mmcblk0
```

## Step 4 - save the original table (your rollback)

At the `(parted)` prompt:

```text
p
```

Copy the **entire** output (Number / Start / End / Size / File system / Name /
Flags) into a text file on the PC. This saved table is the only rollback path
on non-Samsung devices (article: "How to Revert": Samsung = flash stock PIT;
others = restore original sizes manually).

Note the rows you need:

- `system`: Number `Ns`, Start `Ss`, End `Es`, Size `Os`
- `userdata`: Number `Nu`, Start `Su`, End `Eu`, Size `Ou`
- every row between them, and the **highest number** in the table `M`
  (on cereus the last row is userdata, per gaon4kr; if your table shows rows
  after userdata, include them in the delete/recreate range too)

## Step 5 - the arithmetic (article's equation)

Target system size `T = 5120MB` (gaon4kr: 5 GB or higher).
Shift taken from userdata: `shift = T - Os`.

Recreate rule (article step 7): each new partition's **Start = previous
partition's End**, and `End = Start + size`.

- system:   Start `Ss`, End `Ss + T`
- middle partitions: original sizes, Starts shifted by `shift`
- userdata: Start `Su + shift`, End `Eu` (disk end unchanged),
  i.e. size `Ou - shift`

**Sanity check before typing anything:** the last recreated End must equal the
saved table's last End exactly. If it does not, the arithmetic is wrong; stop
and recompute.

Worked example from the article (his device, NOT cereus): vendor End 7527MB ->
product Start 7527MB, size 750MB -> End `7527MB + 750MB = 8277MB`.

## Step 6 - delete and recreate

Delete from the system row down to the last row, ascending, one command per
line (article step 6; numbers are table slots, they do not renumber):

```text
rm Ns
rm Ns+1
...
rm M
```

Recreate **in the original order, same count, same names, same flags** so
partition numbers and `by-name` symlinks stay valid (boot must remain
`mmcblk0p28`, doc 07). For each row, using the saved table:

```text
mkpart system ext2 Ss Ss+5120MB
name Ns system
set Ns msftdata on
```

- `ext2` above is the article's example fs-type argument: use the **File system
  column of your saved row**; if that column is blank, omit the argument
  (article: "leave a space for the partitions which don't have a mentioned
  file system"). The argument only tags the GPT entry; the actual filesystem
  comes from the image you flash later.
- `set <N> msftdata on` **only if the saved row shows that flag** (article note).
- Middle partitions and userdata: same `mkpart` / `name` / `set` triple with
  their computed Start/End from Step 5.
- Any parted warning: type `ignore` (article: warnings do not brick the device).

Then leave parted:

```text
quit
```

## Step 7 - format away the mount errors (article step 9)

1. TWRP: **Reboot > Recovery**. Expect a wall of mount errors: the new
   partitions have no filesystems yet.
2. **Wipe > Format Data > yes**, then **Reboot > Recovery** again.
3. **Wipe > Advanced Wipe**, select **System** and **Cache** (the article wiped
   his resized partition + cache; ours is system), swipe, then
   **Reboot > Recovery** again. Mount errors gone.

## Step 8 - flash the GSI (official procedure)

From the PC, with the arm64 GSI `system.img` (and its `vbmeta.img` if your
package ships one):

```bash
adb reboot bootloader
fastboot erase system
fastboot flash system system.img
fastboot -w
fastboot reboot-bootloader
fastboot --disable-verification flash vbmeta vbmeta.img
fastboot reboot
```

Source: <https://source.android.com/docs/core/tests/vts/gsi#flashing-gsis>
(erase + flash system, wipe data, disable verification with the provided
vbmeta). Run the `vbmeta` line **only if your saved partition table has a
vbmeta row**; cereus vendor AVB is already handled by the hashtree-disabled
flag in our vendor image (doc 04).

Vendor is untouched by all of this: the remine-vendor zip and its
805306368-byte size guard (doc 04) remain valid after repartitioning.


## Flash the GSI - TWRP Way
- Flash the needed Vendor
- Flash the needed Kernel
- Flash the GSI system.img to system partition
  
## Rollback

Recreate every deleted partition with the **original** Start/End/size/name/flag
from the saved table (same `mkpart`/`name`/`set` procedure, Step 5 arithmetic
with `T = Os`), then Format Data again. The article confirms non-Samsung
devices have no PIT-style one-shot revert; the saved table is the restore path.

## Rollback - Easy Scary
Erase all + format all then flash using SP Flash Tool 
! NOT RECOMMENDED, IMEI COULD BE GONE !

## Sources (verified 2026-12-27)

- Article: <https://ravindu644.medium.com/repartitioning-android-devices-to-modify-partition-sizes-c6a6aa1ec7e2>
- parted binary: <https://github.com/ravindu644/android-partition-tools> (parted, 470788 B)
- GSI compliance + flashing: <https://developer.android.com/topic/generic-system-image>,
  <https://source.android.com/docs/core/tests/vts/gsi#flashing-gsis>
- gaon4kr (trusted, on-device practice): system resized to >= 5 GB; userdata
  (32/64 GB cereus storage) is the sacrificed donor.
