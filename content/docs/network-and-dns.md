---
title: "Network and DNS"
order: 2
updated: 2026-12-31
---

How names resolve at home and away from home, and where the local names come from.

## AdGuard Home

AdGuard Home is my DNS server. It runs on the home router, so it answers every device in the house without a separate box to look after. It does ad and tracker blocking for the whole network, and it is where the local names live.

Every local name is an explicit DNS rewrite in AdGuard Home, each one pointing at the reverse proxy. There is no wildcard rewrite: the public site shares the domain, and a wildcard would swallow it. Adding a service means adding its line in AdGuard Home before the name will resolve.

## Remote access with NetBird

NetBird is the VPN for getting home from elsewhere. Settings live in its admin panel. Two things matter for DNS:

- **Subnet routes.** With them on, remote devices reach LAN addresses directly. Without them, each service host needs its own NetBird client and is reached by its NetBird address.
- **Distribution groups.** Nameserver settings are pushed per group. I use the group that contains my remote devices.

## Split DNS

Split DNS makes my internal names resolve over the tunnel while everything else goes to the normal public resolver.

1. In the NetBird admin panel open the DNS tab and add a nameserver.
2. Point it at your DNS server on port 53. I use the LAN address because subnet routes are on.
3. Set Match Domains to the root domain only, for example `example.com`. One entry covers every subdomain, so adding them one by one is wrong.
4. Disconnect and reconnect the NetBird app on the client, then wait 10 to 15 seconds.

To verify before opening a browser, run `nslookup jellyfin.example.com`. The server in the answer should be your DNS server (or a NetBird relay), and the address should be the LAN address of the proxy. The step by step version is in [Configuring Split DNS on NetBird](/blog/configuring-split-dns-on-netbird/).

## Status

Status: matches the lab as of December 2026. The domain here is a placeholder.
