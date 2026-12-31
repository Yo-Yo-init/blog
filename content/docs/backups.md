---
title: "Backups"
order: 4
updated: 2026-12-31
---

What gets backed up, and what I check before touching a machine.

## Hypervisor guests

A weekly Proxmox backup job covers the main guests on the hypervisor. It runs in snapshot mode with ZSTD compression.

Snapshots and restores on the hypervisor are always done by hand, by me. The AI agents have no access to it, on purpose.

## App configs

Before I change an app's configuration, I archive it first. On the physical media host that archive is a tarball of the app config folder, taken before every big upgrade. Secrets live in a separate env file that stays out of the YAML.

## Before an upgrade

1. Check that a recent backup of the host in question exists.
2. Snapshot the VM, or tar the configs on the physical host.
3. Upgrade, then reboot if a kernel changed.

## Status

Status: matches the lab as of December 2026.
