---
title: "Four Seconds of Downtime: Replacing Nginx Proxy Manager and Pi-hole"
date: 2026-12-31
summary: "How I moved my homelab from Nginx Proxy Manager and Pi-hole to Traefik and AdGuard Home: run both side by side, test before touching DNS, then swap."
tags: [self-hosted, networking, dns, traefik, adguard-home]
image: /static/images/thumbnails/nginx-proxy-manager-and-pihole-to-traefik-and-adguard.svg
hero_alt: "Line drawing of a large stopwatch with a thin slice of its dial filled in, an unplugged cable on its left and a plugged-in cable on its right."
draft: false
---

The old proxy stopped at 29 seconds past the minute. The new one was serving logins at 33 seconds past. That is the whole outage, and it is the least interesting part of this post, because everything that made it boring happened in the weeks before.

## Why I moved at all

I moved house, and every address in my lab changed with it. My reverse proxy, Nginx Proxy Manager (NPM), kept a list of apps and where to find them. When I checked that list after the move, most of it pointed at addresses that no longer existed. I was also switching the lab to a new domain, so every entry needed editing anyway.

DNS had its own surprise. I ran two Pi-holes that I assumed were copies of each other. They were not. One knew an app by its old name, the other by its new name, and nothing was syncing them. For that app, the answer depended on which one you asked.

So instead of repairing both, I replaced both.

| Job | Before | After |
|---|---|---|
| Reverse proxy | Nginx Proxy Manager | Traefik |
| Local DNS and ad blocking | Two Pi-holes | AdGuard Home on the router |
| Login gate | Authelia | Authelia, wired up differently |
| Certificates | One wildcard | One wildcard, new domain |

## DNS: fewer boxes, explicit names

AdGuard Home runs on my router, so there is no separate DNS machine to patch. Each app gets one DNS rewrite, and every rewrite points at the same place: the reverse proxy.

The tempting shortcut is a single wildcard rewrite for the whole domain. I skipped it, because this blog lives on the same domain. A wildcard would have sent my own devices to my proxy whenever I opened my own site. One line per app is more typing, but it only answers for names I meant to create.

The trade-off is that I went from two DNS servers to one. Since it lives on the router, if it is down, so is my internet.

## Traefik: a list I can read

NPM is a web page with forms, and it is a very good one. Traefik is text files. For an app on another machine, a route looks like this:

```yaml
http:
  routers:
    recipes:
      rule: Host(`recipes.example.com`)
      entryPoints: [websecure]
      middlewares: [authelia]
      service: recipes
      tls: {}
  services:
    recipes:
      loadBalancer:
        servers:
          - url: http://192.0.2.20:9000
```

The line I like most is `middlewares: [authelia]`. In NPM, protecting an app meant pasting [a block of nginx config](/blog/protecting-npm-hosts-with-authelia/) into it. Here it is one word, and I can see at a glance which apps have it.

## The trick: run both at once

Traefik started on two spare ports while NPM kept the real ones. Nobody noticed, because nothing pointed at it yet. That bought me time to do three things in peace:

1. **Get the certificate first.** The DNS challenge does not need ports 80 or 443, so Traefik fetched its wildcard certificate while NPM was still serving everything. It took about 42 seconds.
2. **Let Authelia serve both.** It accepts more than one cookie domain, so I added the new one and left the old one alone. Both proxies used the same login gate.
3. **Test every app without touching DNS.** `curl` can pretend a name already points somewhere:

```bash
curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' \
  --resolve recipes.example.com:8444:192.0.2.10 \
  https://recipes.example.com:8444/
```

A protected app should answer with a redirect to the login page. An open one should answer for itself. I checked 16 names this way and 15 passed.

The one that failed was my dashboard, with a flat `400`. Homepage only answers to hostnames on its allowed list, and that list still had the old name and the old address. It was a one-line fix, found while the old proxy was still doing its job. That is the entire argument for running both.

## The swap

I also paused my automatic container updater, because the middle of a proxy swap is a bad time for a surprise upgrade. Then: stop NPM, start Traefik on the real ports, check every name again through real DNS. Four seconds from stop to first good answer, and under an hour from the first backup to that point.

My [homelab agent](/blog/self-hosted-ai-agent-team-with-hermes/) wrote the plan and ran the commands after I approved them. NPM was stopped, not deleted, so going back would have taken a few commands. I never needed them.

To be fair to those four seconds, the old setup was already limping after the house move. This was not a busy production site. But the method would be the same if it were.

## What I had to clean up after

The proxy was the easy part. Old names and addresses were hiding in other places:

- **The dashboard** still linked to the old domain, so its links needed rewriting.
- **Monitoring was too optimistic.** Several checks only asked whether a name resolved. Now that every name points at the proxy, that check passes even when the app behind it is dead. I changed them to request the app itself.

## If you are planning the same move

- Audit before you migrate. I would have copied a list of dead addresses into a brand new proxy.
- Give the new proxy spare ports and a real certificate before it gets any traffic.
- Test with `--resolve`, and leave DNS alone until everything passes.
- Keep the old one stopped but intact until you trust the new one.
- Then search everything else for the old names. Something is still using them.

Do I miss NPM's web page? Sometimes, when I just want to click a thing. If you have a handful of apps and no reason to move, it is still a good choice. For the wider picture of how it all fits together now, see [my homelab blueprint](/blog/homelab-blueprint/).
