---
title: 'What Is fstrim? How Block Discard Works Inside WSL2'
published: 2026-12-20T01:00:00Z
draft: false
series: 'docker-wsl2-storage'
tags: ['wsl2', 'linux', 'storage', 'explainer']
description: 'fstrim tells the disk underneath a Linux filesystem which blocks are no longer used. Here is what that means for ext4 inside a WSL2 virtual disk.'
toc: true
---

`fstrim` is a Linux command that tells the storage underneath a filesystem: "these blocks are free, you can let go of them."

It comes up a lot when people try to shrink WSL2 or Docker Desktop disks on Windows. Here is what it does, and what it doesn't.

## Deleting a File Doesn't Erase It

When you delete a file on ext4, the filesystem updates its own records to say those blocks can be reused. The old bytes usually stay where they are.

That's fine for ext4, but the disk below it sees no difference between a block holding your database and a block holding an image you pruned last month. The message that closes this gap is called a **discard** (or TRIM, on SSDs).

## Where WSL2 Comes In

Inside WSL2, the "disk" isn't a physical SSD. It's a `.vhdx` file on your Windows drive:

1. Docker deletes a layer, and ext4 marks its blocks as free.
2. `fstrim` asks ext4 for its free blocks and sends discards for them.
3. The virtual disk layer learns that those blocks hold nothing useful.
4. The space can now be given back to Windows.

How step 4 happens depends on the file. A normal `.vhdx` still needs [compacting with Optimize-VHD or diskpart](/posts/optimize-vhd-diskpart-explained). With a [sparse one](/posts/wsl-sparse-vhd-explained), NTFS can release the ranges without a separate compact.

## Running It

For a normal WSL distro, run this inside it:

```bash
sudo fstrim -av
```

`-a` trims every mounted filesystem that supports it, and `-v` prints the result.

In an Ubuntu distro, the output can look like this:

```text
/: 1004.6 GiB (1078627438592 bytes) trimmed on /dev/sdf
```

That `/` is Ubuntu's own disk. Docker Desktop keeps its data on a separate disk, which isn't in that list, so it wasn't trimmed. To trim it, target Docker's data directly while Docker is running:

```powershell
docker run --rm --privileged --pid=host alpine:3 nsenter -t 1 -m -- fstrim -v /var/lib/docker
```

## Why the Number Looks Ridiculous

The example above says 1004.6 GiB. That doesn't mean Windows gets a terabyte back.

The [man page](https://man7.org/linux/man-pages/man8/fstrim.8.html) explains it: the number is the *maximum potential* discard, meaning the bytes passed down to the device. The virtual disk can have a limit of around 1 TB, so most of its "free" blocks never took up space on your SSD at all. Run it again and it may report the same amount again.

:::important
The `fstrim` number is not the space you got back. Compare the free space on C: before and after.
:::

## Is It Safe?

`fstrim` only discards blocks the filesystem already considers free, so your live files aren't the target. What it does remove is any realistic chance of recovering deleted files. If you pruned something by mistake, deal with that first.
