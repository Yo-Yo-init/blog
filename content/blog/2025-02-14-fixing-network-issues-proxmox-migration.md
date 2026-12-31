---
title: "Fixing Network Issues After a Proxmox Physical Migration"
date: 2025-02-14
updated: 2026-12-31
summary: "When you move a Proxmox boot drive to new hardware, the network interface names change and the bridge breaks. Here's how to fix it."
tags: [proxmox, networking, troubleshooting]
image: /static/images/thumbnails/fixing-network-issues-proxmox-migration.svg
hero_alt: "Line drawing of two servers with a virtual machine cube hopping between them along a dotted arc, and a network cable broken by a lightning bolt below."
draft: false
---

When you move a Proxmox boot drive to new hardware, the physical path to the network card changes. Proxmox uses predictable network interface names, so the name the old board gave the port may not exist on the new one. The bridge is left without ports, the host has no network, and the web GUI is gone. Here is the fix from the local console.

## 1. Find the new interface name

```bash
ip link show
```

Look for an entry starting with `en` (eno1, enp1s0). If the cable is plugged in, that interface should say `LOWER_UP`. Ignore `lo` and `vmbr0`. Write the name down exactly; a typo here is the easiest way to lose another half hour.

## 2. Back up and edit the configuration

```bash
cp /etc/network/interfaces /etc/network/interfaces.bak
nano /etc/network/interfaces
```

Replace the old name in both places: the manual interface line and the `bridge-ports` line of the bridge. A clean single-NIC file looks like this:

```
auto lo
iface lo inet loopback

iface enp1s0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.0.2.10/24
        gateway 192.0.2.1
        bridge-ports enp1s0
        bridge-stp off
        bridge-fd 0
```

## 3. Apply and test

```bash
ifreload -a
```

If `ifreload` is not found, use `systemctl restart networking`. Then confirm the bridge is up with the right address:

```bash
ip addr show vmbr0
```

Test in three steps, in this order:

```bash
ping -c 3 192.0.2.1     # the gateway
ping -c 3 1.1.1.1       # any public address
ping -c 3 example.com   # a name lookup
```

If the gateway ping fails, recheck `bridge-ports` and the gateway line. If the public address fails but the gateway works, routing is the problem. If example.com fails but 1.1.1.1 works, DNS is.

## 4. If you are locked out

With no working bridge, emergency commands can make the host reachable just long enough to fix the file:

```bash
ip addr add 192.0.2.10/24 dev enp1s0
ip link set enp1s0 up
ip route add default via 192.0.2.1
```

Two things about these. They are lost at reboot. And if the bridge still holds the NIC, release it first with `ip link set <nic> nomaster`.

## Stop it happening again

The root cause of the whole mess is that interface names are derived from the hardware. Proxmox VE ships a tool that pins a name to the card so it survives kernel, driver or systemd updates. I have not run it myself; the details come from the Proxmox host system administration docs (https://pve.proxmox.com/pve-docs/chapter-sysadmin.html).

```bash
pve-network-interface-pinning generate
```

Optional flags: `--interface enp1s0` pins a single interface, and `--target-name` picks the exact name to pin it to. The tool writes `.link` files and `.new` versions of the config files it touched, which you review before anything is applied:

```bash
diff -y /etc/network/interfaces /etc/network/interfaces.new
```

Applying the pin takes a reboot. Know what it does and does not do: it ties the name to the current card, so new hardware still needs a new pin. What it protects against is the interface changing name after a kernel, driver or systemd update.
