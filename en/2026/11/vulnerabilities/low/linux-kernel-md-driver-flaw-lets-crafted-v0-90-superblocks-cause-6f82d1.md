# Linux Kernel md Driver Flaw Lets Crafted v0.90 Superblocks Cause Out-of-Bounds Writes (CVE-2026-139683)

![Linux Kernel md Driver Flaw Lets Crafted v0.90 Superblocks Cause Out-of-Bounds Writes CVE-2026-139683](linux-kernel-md-driver-flaw-lets-crafted-v0-90-superblocks-cause-6f82d1.png)

## Overview

CVE-2026-139683 is a memory-safety vulnerability in the Linux kernel's software RAID (md) subsystem, specifically in the code that loads and resyncs the legacy v0.90 superblock format. The defect was addressed upstream by tightening the input validation performed when a v0.90 superblock is loaded: device counts that the format cannot legally represent are now rejected before they can propagate into the live metadata structure.

## Technical Description

The v0.90 superblock layout reserves a fixed array of device descriptors (`MD_SB_DISKS` entries) inside a 4 KiB metadata region that lives at the tail of a RAID member. The loader routine `super_90_load()` historically validated only that `raid_disks` was a positive integer. It did not compare the value against the maximum that the v0.90 format can encode.

A second routine, `super_90_sync()`, runs whenever the md driver refreshes the on-disk superblock. It iterates over the in-memory copy of the device array using whatever count has been stored in `mddev->raid_disks`. Because that count is not bounded against `MD_SB_DISKS`, an oversized value passed through from the loader causes the resync walk to step past the end of the 4 KiB superblock buffer. The result is an out-of-bounds read followed by an out-of-bounds write, observable in kernel debug builds through KASAN reports.

The upstream advisory describes a concrete trigger: an attacker supplies a checksum-valid RAID1 member whose v0.90 superblock advertises 64 devices. The image passes the existing positivity check, so `mdadm --incremental --run` is willing to assemble the array. The next write to that array causes `super_90_sync()` to run, which then walks past the buffer boundary.

## Affected Systems

The advisory does not identify specific kernel versions or branches containing the flaw. Based on the code paths involved, affected components include:

- Linux kernel builds that include the `md` (multiple devices) driver and the v0.90 superblock parser. systemd-based systems typically enable this driver by default, and `mdadm` packages ship the user-space tool that performs the assembly step.
- Any host that can be persuaded to assemble an attacker-supplied v0.90 RAID image. Common exposure surfaces include imported storage images, backup archives that contain raw RAID members, removable media, virtual disk snapshots shared from untrusted sources, and container or VM images carrying pre-populated mdadm metadata.
- Systems where unprivileged users can run `mdadm --incremental --run` against locally accessible block devices.

The upstream commit message states that the issue "has been resolved," but the corresponding kernel release, commit hash, and stable-tree backports are not provided in the advisory text included here. Operators should not assume that any particular named kernel release contains the fix.

## Mitigation

The preferred remediation is to apply the upstream fix through the distro or vendor kernel channel and confirm that the change accompanies the update. The fix itself rejects v0.90 device counts that exceed what the format can encode at superblock load time, before the value can be cached in `mddev->raid_disks`.

Where patching is not yet possible, exposure can be reduced by:

- Refusing to assemble or import v0.90 arrays from untrusted storage images and only allowing assembly from media under administrative control.
- Auditing workflows that call `mdadm --incremental --run` against externally sourced block devices.
- Monitoring kernel logs for reports referencing `super_90_load()`, `super_90_sync()`, KASAN out-of-bounds detections attributed to the md subsystem, and unexpected slab corruption associated with 4 KiB superblock allocations.

Detection engineers should look for v0.90 metadata whose `raid_disks` field is larger than `MD_SB_DISKS`, because such values are now considered invalid by the patched loader.


#Linux_Kernel #mdadm #Software_RAID #Out_of_Bounds_Write #KASAN #CVE_2026_139683