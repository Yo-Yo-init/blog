---
title: "Lab overview"
order: 1
updated: 2026-12-31
---

This is the map of my homelab: what runs where, and which page to read for the detail. The pages in this section are reference notes, not tutorials. When something is worth a full write-up it goes on the [blog](/blog/) instead.

## The hosts

- **Hypervisor.** One Proxmox node. It hosts a small number of guests and holds a ZFS pool that backs most of the storage.
- **Docker VM.** A VM on that node running Ubuntu with Docker and Compose. Most of my self-hosted apps live here as Compose stacks, including the reverse proxy and the login gate.
- **LXC guests.** Two of them: one runs my AI agents, the other is a Samba share for the network. The [Hermes series](/blog/self-hosted-ai-agent-team-with-hermes/) covers the first.
- **Media host.** A separate physical machine, not a Proxmox guest. It runs Jellyfin on its own Docker and gets its own upgrades.

## Services by job

- **DNS:** AdGuard Home on the home router. It does blocking and hands out the local names. See [Network and DNS](/docs/network-and-dns/).
- **Remote access:** NetBird, with split DNS so my internal names resolve away from home. Same page.
- **Front door:** Traefik on the Docker VM, with Authelia in front of most apps. See [Reverse proxy and auth](/docs/reverse-proxy-and-auth/).
- **Dashboard and monitoring:** a Homepage dashboard, plus Uptime Kuma and Dozzle for status and logs.
- **Media:** Jellyfin on the media host.
- **Everyday tools:** Mealie and Stirling PDF.

## How I run changes

Nothing gets upgraded without a backup first. Snapshots and restores of the hypervisor are always a manual job done by me. See [Backups](/docs/backups/) for what is done.

## About these pages

Status: matches the lab as of December 2026. I leave out addresses, real domains and anything secret on purpose, so a few details are generic.
