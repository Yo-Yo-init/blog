---
title: "Jellyfin Lost Its Library: Making Docker Wait for the NAS Mount"
date: 2025-02-11
updated: 2026-12-31
summary: "A frozen server dropped the CIFS mount and Jellyfin saw an empty folder. How I recovered by hand, then made Docker wait for the NAS at boot."
tags: [self-hosted, jellyfin, nas, troubleshooting]
image: /static/images/thumbnails/jellyfin-nas-mount-recovery.svg
hero_alt: "Line drawing of a NAS connected by a cable to a jellyfish with a play button on its bell, a green check on the reconnected plug."
draft: false
---

One evening Jellyfin came up with an empty library. My first guess was a broken database. It was simpler: the server had frozen under heavy CPU load, and when it came back the CIFS share mounted at /data had dropped. Jellyfin reads that folder to build its library, so with nothing mounted it saw an empty directory and listed nothing. Every file was still on the file server.

## The by-hand recovery

The manual fix takes two minutes and is still worth knowing:

1. Check that the file server is up and actually serving the share.
2. Mount everything listed in /etc/fstab and look at the folder:

```bash
sudo mount -a
ls /data
```

3. If the media folders are back, restart the container:

```bash
docker restart jellyfin
```

That restored the library. It did not explain why the folder kept coming up empty.

## The problem behind the problem

After a reboot the mount sometimes came up empty even though the file server was fine. The cause: nothing made Docker wait for the share. Docker started as soon as it could, my containers started with it, and when the CIFS mount was not up yet they crash-looped against an empty folder. The fix has three parts.

## Part 1: get the share login out of /etc/fstab

My fstab line carried the username and password right in it, and every local user can read /etc/fstab. I moved the login into a root-only file and pointed fstab at it:

```bash
sudo mkdir -p /etc/cifs
sudo nano /etc/cifs/media.cred
```

```
username=<user>
password=<password>
```

```bash
sudo chown root:root /etc/cifs/media.cred
sudo chmod 600 /etc/cifs/media.cred
```

A password that has sat in fstab should be changed, because any local user could already have read it.

## Part 2: fstab options with a mount timeout

The new line in /etc/fstab:

```
//nas.example.com/media  /data  cifs  credentials=/etc/cifs/media.cred,uid=1000,gid=1000,vers=3.0,_netdev,nofail,x-systemd.mount-timeout=30  0  0
```

`x-systemd.mount-timeout=30` gives the mount 30 seconds to come up instead of hanging boot. Two of the other options deserve an honest note, because I got them wrong at first. From the systemd.mount man page (https://manpages.debian.org/trixie/systemd/systemd.mount.5.en.html):

- systemd already recognises cifs as a network file system, so `_netdev` is harmless and explicit here but it is not the fix.
- `nofail` means boot continues without the share. It also means nothing waits for the mount by default, which is exactly what let Docker beat it to the folder.

## Part 3: a systemd drop-in for docker.service

The drop-in is what actually makes Docker wait:

```bash
sudo systemctl edit docker.service
```

```
[Unit]
Requires=data.mount
After=data.mount
```

Then load the change:

```bash
sudo systemctl daemon-reload
```

`data.mount` is the unit systemd generates from the fstab line for /data. Now Docker requires that unit and starts after it.

There is a trade-off: with `Requires=`, Docker does not start at all while the share is down, and that holds back every container on the host, not just Jellyfin. I preferred that over containers happily writing into an empty folder on the local disk.

## Checks

```bash
findmnt /data
findmnt --verify
systemctl show docker.service -p After -p Requires
```

`findmnt /data` should show the cifs share, `findmnt --verify` should read fstab without complaints, and the last command should list `data.mount` in both properties.

## When the mount is hung

If the share dropped while something was still using it, `mount -a` will not repair the hung mount. Stop the containers that use it, then:

```bash
sudo umount -l /data
sudo mount -a
```

Start the containers again once `ls /data` shows real folders.

## How it holds up

In December 2026 the file server rebooted on its own and the mount reconnected by itself, with no remount needed and no empty library. That is the outcome I wanted from these three changes: a boot that does not hang, a login that is not world-readable, and a Docker daemon that refuses to race the NAS.
