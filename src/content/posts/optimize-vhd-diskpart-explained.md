---
title: "What Optimize-VHD and diskpart Actually Do (and Why Your VHDX Won't Shrink)"
published: 2026-12-20T02:00:00Z
draft: false
series: 'docker-wsl2-storage'
tags: ['wsl2', 'windows', 'storage', 'explainer']
description: 'Optimize-VHD and diskpart can only remove blocks they can tell are empty. A look at VHDX sizes, thin provisioning, and the usual reasons compacting fails.'
toc: true
---

`Optimize-VHD` and diskpart's `compact vdisk` both try to make a virtual disk file smaller by removing blocks that aren't in use. The catch is that they can only remove blocks they can *tell* aren't in use.

That catch is why a compact can finish without errors and still leave the file almost the same size.

## One Disk, Three Sizes

WSL2 disks are **thin provisioned**: Linux is promised a big disk, but the file on Windows only grows as data is written. That gives you three different sizes:

- **Virtual size:** the limit Linux sees. The WSL default is 1 TB.
- **Apparent size:** the length of the `.vhdx` file, shown as "Size" in Windows.
- **Physical size:** what NTFS has really allocated on your SSD, shown as "Size on disk".

For a normal `.vhdx`, the last two are about the same. For a [sparse file](/posts/wsl-sparse-vhd-explained), the apparent size can be far bigger than the physical size.

The file grows automatically when you write data. By default, it doesn't shrink automatically when you delete.

## Optimize-VHD

This PowerShell cmdlet comes with the Hyper-V tools:

```powershell
Optimize-VHD -Path "C:\Users\<USER>\AppData\Local\Docker\wsl\disk\docker_data.vhdx" -Mode Full
```

`Quick` mode, the default for VHDX, reclaims unused blocks. `Full` also scans for blocks filled with zeros. According to [Microsoft's docs](https://learn.microsoft.com/en-us/powershell/module/hyper-v/optimize-vhd), `Full` only runs as a true full scan if the disk is mounted read-only. Otherwise it falls back to `Prezeroed` mode.

## diskpart

`diskpart` ships with Windows, so it's the option when you don't have `Optimize-VHD`. Open it as Administrator:

```text
select vdisk file="C:\Users\<USER>\AppData\Local\Docker\wsl\disk\docker_data.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

Don't skip `detach vdisk`, or the file stays attached and Docker may not start.

## Why They Fail

**The blocks still look used.** This is the sneaky one, because the command succeeds and the file barely changes. Deleted ext4 data isn't zeroed, so there's nothing obvious to remove. Run [`fstrim`](/posts/what-is-fstrim) first, and make sure it trims the same disk you're about to compact.

**The file is locked.** Docker Desktop or WSL still has it open. Quit Docker and run `wsl --shutdown`.

**The command doesn't exist.** `Optimize-VHD` depends on the Hyper-V PowerShell module, which Windows Home doesn't normally offer. Use `diskpart`.

**Permission errors.** Use an elevated PowerShell. Some people [still get permission errors as admin](https://forums.docker.com/t/one-click-script-to-shrink-docker-data-vhdx-on-windows-prune-fstrim-diskpart-compact/152616), and `diskpart` is the usual fallback.

**The file is sparse.** `Optimize-VHD` stops with an error saying the file "must not be sparse". Check with `fsutil sparse queryflag`.

**It's the wrong file.** You can have several `.vhdx` files: one for Docker's data, and one for each WSL distro. Compacting Ubuntu's disk won't shrink Docker's, or the other way round.

**There's nothing to reclaim.** If `docker system df` shows 80 GB in use, no tool will compact that to 10 GB. Prune first.

:::caution
Never compact a disk that is in use, and back up anything important before you start.
:::
