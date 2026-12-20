---
title: 'WSL2 sparseVhd=true Explained, and How to Check It With fsutil'
published: 2026-12-20T03:00:00Z
draft: false
series: 'docker-wsl2-storage'
tags: ['wsl2', 'windows', 'storage', 'explainer']
description: 'What sparseVhd=true changes in .wslconfig, what it does not change, and how to use fsutil to see whether a VHDX is sparse and what is really allocated.'
toc: true
---

A **sparse file** is a file with holes in it. NTFS remembers that a range is empty without spending real disk space on it. `sparseVhd=true` asks WSL to create its virtual disks this way, so space freed inside Linux can go back to Windows without a separate compact step.

It's useful, but there are some catches.

## Turning It On

Create or edit `C:\Users\<USER>\.wslconfig`:

```ini
[experimental]
sparseVhd=true
```

Note the section: it goes under `[experimental]`, not `[wsl2]`. Then restart WSL, which stops every running distro:

```powershell
wsl --shutdown
```

## What It Doesn't Do

[Microsoft's docs](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) say any **newly created** VHD will be set to sparse. Disks you already have stay as they are.

For an existing WSL distro, there's a separate command:

```powershell
wsl --manage <DISTRO> --set-sparse true
```

:::note[Docker's data disk is a special case]
`docker_data.vhdx` is an extra disk attached to the `docker-desktop` distro, not the distro's own `ext4.vhdx`. I couldn't find documentation confirming that `--set-sparse`, or `sparseVhd` after a rebuild, applies to it. Don't assume. Check the file with `fsutil`.
:::

## Is It Safe?

:::warning
Treat this as experimental. Earlier WSL versions [disabled sparse disks because of potential data corruption](https://github.com/microsoft/WSL/issues/13075) unless you passed `--allow-unsafe`. [WSL 3.0.2](https://github.com/microsoft/WSL/releases/tag/3.0.2) brought sparse creation back, still labelled experimental. Run `wsl --version` to see what you have, and keep backups.
:::

It's also a trade-off: `Optimize-VHD` refuses to work on sparse files. You either go sparse and rely on [discards from `fstrim`](/posts/what-is-fstrim), or stay non-sparse and [compact manually](/posts/optimize-vhd-diskpart-explained).

## Checking With fsutil

Ask whether the file has the sparse flag:

```powershell
$vhdx = "C:\Users\<USER>\AppData\Local\Docker\wsl\disk\docker_data.vhdx"
fsutil sparse queryflag $vhdx
```

You'll get either `This file is set as sparse` or `This file is NOT set as sparse`.

The flag only says the file is *allowed* to have holes. To see which ranges are allocated:

```powershell
fsutil sparse queryrange $vhdx
```

Each line is an allocated range with an offset and a length, both in hexadecimal. Gaps between ranges are the holes. If the file isn't sparse, the command just tells you so.

## Why the File Still Looks Huge

A sparse file keeps its full *apparent* size. So `docker_data.vhdx` can be flagged as sparse and still look huge in a file listing, because that number includes the holes.

To see what it costs you, open **Properties** in File Explorer and look at **Size on disk**, or compare the free space on C: before and after.
