---
title: "Traefik and Proxmox Metrics in Grafana"
date: 2027-01-01
series: Homelab monitoring
series_part: 3
summary: "Part 3: let Traefik report its own traffic over a private Docker network, and read Proxmox with a token that can look at everything and change nothing."
tags: [monitoring, grafana, prometheus, proxmox, traefik]
image: /static/images/thumbnails/traefik-and-proxmox-metrics-in-grafana.svg
hero_alt: "Line drawing of a toll gate with a counter above it beside a tall server tower with a gauge on its front."
draft: false
---

Two things in my lab see more than any single server does. The reverse proxy handles every request to my apps. The hypervisor carries almost every machine. Until now, neither of them was on a graph.

The two halves of this post are independent. No Traefik? Skip to Proxmox. No Proxmox? Stop after Traefik. Both build on the stack from [part 1](/blog/homelab-monitoring-prometheus-grafana/).

## Traefik: what and why

Traefik can count its own traffic: requests per app, response times and error codes. No extra exporter needed, just a few lines of config.

That makes one vague complaint easy to check. When something "feels slow", the graph shows whether one app is slow or all of them are.

## Step 1: a private line between the two

The numbers should be readable by Prometheus and nobody else. So I gave them their own Docker network, with no way out:

```bash
sudo docker network create --internal traefik-metrics
```

Add this to Traefik's static config, usually `traefik.yml`:

```yaml
# add to traefik.yml (merge with the entryPoints you already have)
entryPoints:
  metrics:
    address: ":8082"

metrics:
  prometheus:
    entryPoint: metrics
    addEntryPointsLabels: true
    addRoutersLabels: true
    addServicesLabels: true
```

Do not add 8082 to Traefik's `ports:`. Nobody outside Docker needs it.

Then connect both containers to the new network. In Traefik's Compose file, keep the networks it already has and add one:

```yaml
# merge into Traefik's docker-compose.yml
services:
  traefik:
    networks:
      - proxy             # whatever yours is called, keep it
      - traefik-metrics

networks:
  traefik-metrics:
    external: true
```

And in the monitoring Compose file:

```yaml
# merge into /opt/monitoring/docker-compose.yml
services:
  prometheus:
    networks:
      - monitoring
      - traefik-metrics

networks:
  traefik-metrics:
    external: true
```

Copy both Traefik files somewhere safe first. Every app behind the proxy depends on them, and a typo here takes down more than a dashboard.

## Step 2: restart and collect

```yaml
# add to prometheus.yml, under scrape_configs:
  - job_name: traefik
    static_configs:
      - targets: ["traefik:8082"]
        labels:
          instance: docker-host
```

The name `traefik` works as long as that is the name of your Traefik service or container. Run `sudo docker compose up -d` in Traefik's folder, then the same in `/opt/monitoring`, and restart Prometheus.

Traefik has to be recreated for this, so your apps blink. Mine was gone for less than a second according to Docker's own event log, but it drops open connections, so do not do it while someone is watching a film.

Import dashboard `17346`, the official Traefik one. It looks empty until somebody visits an app, so click around a little first.

## Proxmox: what and why

A server can only report on itself. Proxmox knows about all of its guests, its own load, and how full the storage underneath everything is. That last one matters most to me. When the storage under your virtual machines fills up, they all have a bad day together.

Proxmox does not speak Prometheus out of the box in the way these dashboards expect, so a small exporter asks the Proxmox API and translates.

## Step 3: a token that can only look

Run this in the Proxmox shell. It creates a user without a password, a token for it, and read-only rights for both:

```bash
pveum user add prometheus@pve --comment "read-only monitoring"
pveum user token add prometheus@pve exporter --privsep 1
pveum acl modify / --users prometheus@pve --roles PVEAuditor
pveum acl modify / --tokens 'prometheus@pve!exporter' --roles PVEAuditor
```

The second command shows the token's secret once. Copy it straight into your password manager.

`PVEAuditor` is a built-in role that can read settings and statistics and change nothing. Both grants are needed: a token like this gets only what the user and the token are both allowed to do. Forget one and you will not get a clear error, only a `0` in the `up` check or a list with your guests missing.

I clicked through the same steps in the web interface, under **Datacenter**, **Permissions**. Either way works.

On the monitoring server, store the secret without leaving it in your shell history:

```bash
cd /opt/monitoring
read -rsp 'Token secret: ' T; echo
printf 'default:\n  user: prometheus@pve\n  token_name: exporter\n  token_value: %s\n  verify_ssl: false\n' "$T" \
  | sudo tee secrets/pve.yml >/dev/null
unset T
sudo chmod 600 secrets/pve.yml
```

`verify_ssl: false` is for the self-signed certificate that Proxmox installs with. If yours has a trusted certificate, use `true` and put its hostname in the next step instead of the address.

## Step 4: the exporter

```yaml
# add to docker-compose.yml, under services:
  pve-exporter:
    image: prompve/prometheus-pve-exporter:3.12.0
    container_name: pve-exporter
    restart: unless-stopped
    mem_limit: 128m
    user: "0:0"
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    tmpfs: ["/tmp:size=16m"]
    command:
      - --config.file=/etc/prometheus/pve.yml
      - --web.listen-address=:9221
    volumes:
      - ./secrets/pve.yml:/etc/prometheus/pve.yml:ro
    networks: [monitoring]
```

It runs as root inside the container because only root may read the secret file. The next three lines take away almost everything else root could do.

The Prometheus part looks stranger than the others:

```yaml
# add to prometheus.yml, under scrape_configs:
  - job_name: pve
    scrape_interval: 60s
    metrics_path: /pve
    params:
      module: [default]
      cluster: ["1"]
      node: ["1"]
    static_configs:
      - targets: ["192.0.2.5"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: pve-exporter:9221
```

`192.0.2.5` is the Proxmox server. The relabelling says: do not visit that address yourself, ask the exporter about it, and file the answer under the Proxmox address. I ask once a minute, because every visit means several API calls.

Start it, restart Prometheus and check:

```bash
sudo docker compose up -d
sudo docker compose restart prometheus
sudo docker exec prometheus promtool query instant http://localhost:9090 pve_up
```

You should get a line for the Proxmox node, each guest and each storage. If lines are missing, or there are none, check the two grants from step 3 first.

Import dashboard `10347` and you are done.

## A habit worth stealing

I added these one at a time and checked `up` after each. It feels slow. But when something broke, and in part 2 it did, I knew which change had caused it, because there was only one.

There is now a graph for everything I care about, and I have to be looking at it to notice a problem. Next: [making the graphs come to me](/blog/grafana-alerts-to-discord/).
