---
title: "Configuring Split DNS on NetBird"
date: 2025-02-19
updated: 2026-12-31
summary: "A step-by-step guide to configuring Split DNS on NetBird so your internal names resolve correctly over a VPN tunnel."
tags: [networking, netbird, dns, vpn]
image: /static/images/thumbnails/configuring-split-dns-on-netbird.svg
hero_alt: "Line drawing of a laptop with a padlock whose DNS query forks in two: one path to a house for local names, one to a globe for public names."
draft: false
---

Here's the problem split DNS solves. The names that work at home fail over the VPN: your remote device asks a public resolver, the public resolver has never heard of your internal names, and the request dies before it ever reaches your reverse proxy. Split DNS tells NetBird to route those questions through the tunnel instead.

I first set this up with Pi-hole and Nginx Proxy Manager; my lab now uses AdGuard Home and Traefik. The NetBird steps below do not depend on which ones you use.

## The Goal

We will configure **Split DNS**. This tells NetBird: _"When I try to access `anything.example.com`, do not ask a public resolver. Send that question through the VPN tunnel to my own DNS server."_

---

## Prerequisites

1. **NetBird admin access:** you need to log in to the [NetBird dashboard](https://app.netbird.io/).
2. **Your DNS server's IP address** on the network NetBird can reach (Step 1).
3. **NetBird client:** the device you are connecting _from_ (laptop, phone) must have the NetBird app installed and connected.

---

## Step 1: Identify your DNS server address

Which address should NetBird point at?

- If you have **subnet routes** set up in NetBird (you can already reach internal addresses remotely), use your DNS server's **LAN IP**.
- If you do not, install the NetBird client on the host that runs your DNS server and use that peer's **NetBird address** instead. A plain LAN address is unreachable without a route.

## Step 2: Add the nameserver in NetBird

1. Log in to the **[NetBird admin panel](https://app.netbird.io/)**.
2. Open **Networking**, then **DNS**, then **Nameservers** in the left sidebar.
3. Click **Add Nameserver** and choose **Custom DNS**.

## Step 3: Configure the nameserver

Fill in the form:

- **Name:** something recognizable, like `homelab dns`.
- **Nameserver IP:** the address from Step 1.
- **Port:** leave this as `53` (unless you changed your DNS server's port).
- **Distribution Groups:** a group containing your remote devices (the docs recommend distributing to a dedicated group of peers rather than everything).

**The critical part: match domains.** Enter your root domain name.

- Example: if your services are `app.example.com` and `panel.example.com`, just enter **`example.com`**.
- One entry is enough: a match domain covers the domain itself and **all its subdomains**. Do not list the subdomains one by one.

Two notes from the [NetBird DNS docs](https://docs.netbird.io/manage/dns):

- Match-domain nameservers only work on macOS, Windows 10+ and Linux with `systemd-resolved`.
- The docs recommend configuring **at least one primary nameserver** (a nameserver with no match domains) for all peers, so everything else keeps resolving normally.

Click **Save**.

## Step 4: Refresh the client

DNS settings can take a moment to propagate.

1. On your remote device, open the NetBird app.
2. **Disconnect** and **Reconnect**.
3. Wait a few seconds.

## Step 5: Verification (do this before opening the browser)

Before you try to load a dashboard, check that the device is actually finding the address. In a terminal or PowerShell:

```
nslookup app.example.com
```

**What to look for:**

- **Server:** should be your DNS server (or NetBird's local resolver).
- **Address:** this MUST return the address your reverse proxy listens on (in these examples, `192.0.2.10`).
    - If it says "Non-existent domain" or returns a public address, the settings have not applied yet.

## Step 6: The Result

The name matters twice. Your reverse proxy routes by hostname, so it only knows which backend to hand you to because the name arrives intact over the tunnel. And the login cookie is tied to the domain, so once the name resolves, your session works exactly as it does at home.

## If your public site uses the same domain

The match domain also catches the name of any site you publish publicly under that domain. That is not a problem as long as your DNS server holds one record per internal host: it answers the names it knows and forwards everything else upstream, so the public site keeps resolving normally. What breaks it is a **wildcard record** for the whole domain: with one, your DNS server answers for the public site too, with the wildcard's address, and the public site disappears.

## When it does not work

- The remote device has no route to the DNS server. Check with `ping` or `nslookup` against its address directly.
- Your DNS server only answers queries from its own subnet and refuses the ones coming through the tunnel.
- An old answer is cached. Flush the device's DNS cache and reconnect NetBird.
- On Android, **Private DNS** bypasses VPN DNS. The NetBird docs say to turn it off: Settings, Network & internet, Private DNS, Off.
- A lookup that works in the terminal while the browser fails can be the browser's own secure DNS setting (DoH) bypassing the system resolver.
