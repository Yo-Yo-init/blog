---
title: "My Homelab Blueprint: How the Lab Is Laid Out Today"
date: 2026-12-26
summary: "A map of my homelab as it runs today: what lives where, how names and logins work, and how I change things safely."
tags: [homelab, networking, proxmox, self-hosted]
image: /static/images/thumbnails/homelab-blueprint.svg
hero_alt: "Line drawing of a blueprint sheet showing a small network plan, a dimension line and a pencil lying across the corner."
draft: false
---

This is a map of my lab as it runs today, not a tutorial. I wrote it because I kept needing the picture myself: when something breaks, the first question is always "where does this actually live?" The post also covers how the lab got here, because a few of this year's changes explain why things look the way they do. And a warning up front: my written notes lag behind the lab, so treat this as a snapshot, not a spec.

## The shape of it

Everything at home runs on a single hypervisor. On it live three kinds of guests, and each has one job.

<img src="/static/images/diagrams/homelab-layout.svg" alt="Diagram of the lab layout: the internet feeds the home router, which runs AdGuard Home DNS; the router connects to a LAN switch; the switch connects to the Proxmox node, which holds a Docker VM, an agents container and a Samba share container; a separate media host running Jellyfin mounts the Samba share; NetBird is the dashed remote path in from outside." style="width:100%;height:auto;" />

*The whole lab on one sheet: the router, the hypervisor and its guests, the media host, and the NetBird path in from outside.*

The Docker VM carries most of the weight. Its apps run as Docker Compose stacks, one stack per app, which makes moving or rebuilding a single service bearable. The agent box is a container rather than a VM, and it is where the AI agents I write about elsewhere live. The file share container does exactly what its name says: it serves a Samba share that everything else treats as bulk storage.

The media host is the only important thing that is not on the hypervisor. It is a plain physical machine that runs Jellyfin and mounts the Samba share over the network, so the media library never competes with the VMs for the hypervisor's attention.

## Names and DNS

The router runs AdGuard Home, and it is the DNS server for the whole LAN. Every local name is an explicit rewrite, one per service name, all pointing at the reverse proxy. Nothing is wildcards-and-hope: if I want a new name to resolve, I add the rewrite by hand.

I also reserve a fixed address for each server in the router now. That sounds like a small thing, and it is, but it removed a whole class of "why can I no longer reach anything" afternoons.

The other half of the picture is remote access. I use NetBird, with a subnet route into the LAN and a nameserver entry that sends lookups for my domain to the router's DNS. That is split DNS in one line: away from home, internal names still resolve, and they resolve to the same reverse proxy they resolve to on the couch.

## The front door

The reverse proxy is Traefik, running on the Docker VM. It replaced Nginx Proxy Manager earlier this year, and that migration is fully done. Traefik terminates TLS with a single wildcard certificate for my domain, obtained through the DNS challenge, so new services do not each need their own certificate dance.

Two routing paths matter. For apps on the Docker VM, Traefik reads Docker through a socket proxy rather than the raw socket, so a container can label itself into routing without anyone getting broad Docker access. For apps on other hosts, there is a static file of routes, which is boring in the best way: I can read the whole list in one place.

In front of most apps sits Authelia as a forward-auth login gate. A couple of apps deliberately skip it, because their phone or e-reader clients cannot do a browser login, and those rely on their own accounts instead. I would rather have two honest exceptions than a gate that silently breaks half my clients.

<img src="/static/images/diagrams/request-path.svg" alt="Diagram of the request path: a phone or laptop, through NetBird when away from home, to the AdGuard Home DNS rewrite, then Traefik with its wildcard certificate, then the Authelia login gate, then an app; a dashed line labelled own login shows the couple of apps that skip the gate." style="width:100%;height:auto;" />

*The path a request takes from my phone or laptop to an app, including the couple of apps that skip the login gate.*

## Everyday apps and watching them

Beyond the plumbing, the Docker VM runs a few everyday apps: Mealie for recipes, Stirling PDF for document work, and a few more that earn their keep weekly. On the media host, Jellyfin serves the video and music library from that same Samba share.

For keeping an eye on it all: a Homepage start page as the browser's first tab, Uptime Kuma for status, and Dozzle for poking at container logs without typing a log command for the fifth time in an hour.

## How I change things

The rule is simple: nothing changes without a backup or snapshot first. Hypervisor snapshots and restores are done by hand, by me. No agent ever touches the hypervisor, full stop.

For bigger changes, an agent writes a read-only plan and a dry run first. I read the plan, and only then say go. Where it makes sense, I validate new configs in a throwaway container before they go anywhere near the live stack.

New stacks use pinned image versions, and the automatic updater is switched off. I update on purpose, when I feel like reading a changelog. Secrets live in env files that only root can read. They never go into git, and they never go into a dashboard config I might screenshot and forget about.

## What changed this year

The lab moved house. Every address changed, which forced a rebuild of the plan around a new network range. Annoying at the time, useful afterwards: it was the cleanest possible excuse to re-do the naming and the addressing properly instead of patching the old layout again.

The migration plan earned its keep twice. First, the old reverse proxy's list of hosts turned out to point mostly at addresses that no longer existed. The plan found that before anything was switched, which meant I replaced a proxy and threw away a pile of cruft in the same sitting. Second, an SSH key that was restricted to the old control host's address locked my automation out after the move, and it stayed locked out until I fixed the restriction. Lesson written down, key updated, automation talking again.

Pi-hole is retired; AdGuard Home does the DNS now. Nginx Proxy Manager is gone; Traefik does the front door now. And a note for regular readers: some of my earlier posts and the docs pages on this site still describe the old setup, and they are being brought up to date separately.

## What I would tell myself at the start

A few things I wish I had known earlier, all learned the slow way:

- Reserve a fixed address for every server from day one. It costs two minutes per host and saves an afternoon of mystery later.
- Write the plan before the change, even the changes that feel too small to need one. The plan is where you notice that half your hosts no longer exist.
- Keep notes that match the lab. If the notes drift, every future change starts from a lie, and you will trust the wrong diagram at the worst moment.
- Pin your versions and update on purpose. Sleep is worth more than an automatic update you did not read.

## The agents behind it

If you are wondering how the AI agents fit into all of this, I write about them in [the Hermes series](/blog/self-hosted-ai-agent-team-with-hermes/): how they are set up, what they are allowed to do, and the guardrails around them. They drafted parts of this post from my notes, and I checked every line against the lab before it went out.

<img src="/static/images/diagrams/inside-docker-vm.svg" alt="Diagram of the inside of the Docker VM, with boxes for Traefik, the socket proxy, Authelia, Homepage, Uptime Kuma, Dozzle and one generic everyday apps box, next to the agents container, which holds an orchestrator, four specialists named homelab, blog, study and librarian, and the shared wiki." style="width:100%;height:auto;" />

*Inside the Docker VM and the agents container. Boxes only, no arrows: who may talk to what is a story for another post.*
