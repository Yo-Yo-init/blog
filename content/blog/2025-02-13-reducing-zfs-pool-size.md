---
title: "Shrinking a Proxmox Container Disk on ZFS"
date: 2025-02-13
updated: 2026-12-31
summary: "pct resize only grows a volume. On ZFS a container disk is a dataset with a refquota, so shrinking it is a property change, not a resize."
tags: [proxmox, zfs, storage]
image: /static/images/thumbnails/reducing-zfs-pool-size.svg
hero_alt: "Line drawing of a storage cylinder shrinking inside the dashed outline of a larger one, with arrows pushing in from both sides."
draft: false
---

I wanted to shrink a container's disk from 2900G to 1800G. `pct resize` failed, and the [pct man page](https://pve.proxmox.com/pve-docs/pct.1.html) says why: "Shrinking disk size is not supported." It only grows a volume.

On ZFS storage that is fine, because a container disk is a dataset with a refquota. Lowering the limit is a property change, not a resize. Two things to know before starting: the pool itself does not get smaller, the container just gets a lower ceiling, and ZFS refuses a refquota below the space already used.

## The steps

**1. Check the usage.** Find the dataset and look at what it holds:

```bash
zfs list -o name,used,refer,refquota pool0/subvol-101-disk-0
```

For example, with 1.2T used under a 2900G refquota, a new limit of 1800G is safe. If more than the new limit is already in use, ZFS rejects the change, so leave some headroom.

**2. Stop the container:**

```bash
pct stop 101
```

**3. Take a snapshot** so the data can be rolled back:

```bash
zfs snapshot pool0/subvol-101-disk-0@before-shrink
```

**4. Lower the refquota:**

```bash
zfs set refquota=1800G pool0/subvol-101-disk-0
```

**5. Update the container config.** Edit /etc/pve/lxc/101.conf and change `size=2900G` to `size=1800G`, so the Proxmox GUI agrees with what the dataset actually allows.

**6. Start the container and verify:**

```bash
pct start 101
zfs get refquota pool0/subvol-101-disk-0
```

Then run `df -h` inside the container and confirm it reports the new size.

**7. Remove the snapshot** once you are satisfied:

```bash
zfs destroy pool0/subvol-101-disk-0@before-shrink
```

## Two notes

One unit quirk: `1.8T` gave me trouble and `1800G` worked. Your mileage may vary depending on Proxmox version, but if the property change fails, try the plain gigabyte form.

And a boundary: this is for containers only. A VM disk is a zvol, and shrinking a zvol can destroy data. Do not apply this to a VM.
