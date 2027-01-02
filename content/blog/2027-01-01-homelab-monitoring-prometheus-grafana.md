---
title: "Beyond Green Dots: Homelab Monitoring with Prometheus and Grafana"
date: 2027-01-01
series: Homelab monitoring
series_part: 1
summary: "Part 1 of a homelab monitoring series: what Prometheus, Grafana and node_exporter each do, why I picked them, and a small Docker Compose stack to copy."
tags: [monitoring, prometheus, grafana, docker, homelab]
image: /static/images/thumbnails/homelab-monitoring-prometheus-grafana.svg
hero_alt: "Line drawing of a large monitor showing a rising line graph, with a single small green dot in the corner of the screen."
draft: false
---

My lab had a status page full of green dots. They answered one question well: is it up right now? They could not tell me whether a disk was slowly filling up, or what a server was doing in the hour before something broke.

This series fills that gap in five short parts. This one gets you graphs with history for a single server. Then come containers and a second machine, the reverse proxy and the hypervisor, alerts on my phone, and finally a Raspberry Pi that speaks up when the main server cannot.

Parts 2 to 4 build on this one, the Pi works on its own, and you can stop whenever you have enough.

## What each piece does

| Piece | Its job |
|---|---|
| node_exporter | Reads the server's CPU, memory, disks and network, and shows them as a page of plain text |
| Prometheus | Collects that page every 30 seconds and remembers it |
| Grafana | Draws the graphs, and later sends the alerts |

An "exporter" is any small program that turns something into numbers Prometheus can read. Prometheus always does the asking. Once that clicks, parts 2 and 3 are the same move repeated: add an exporter, tell Prometheus where it is, import a dashboard.

## Why this pair

Lighter tools exist. Beszel is one, and if a tidy page of server graphs is all you want, it is less work. I chose Prometheus and Grafana because the other things I wanted to watch (Docker, Traefik and Proxmox) can all feed them.

I kept my old tools too. Uptime Kuma still does green dots and Dozzle still shows container logs. This adds history, which neither of them was built for.

The cost is modest. My finished stack uses about half a gigabyte of memory, most of it Grafana.

## Before you start

You need a Linux server with Docker and the Compose plugin, about 1 GB of free memory and a few GB of disk. In these posts that server is `192.0.2.10`, which is an example address, so swap in your own. The versions are the ones I ran in January 2027.

## Step 1: folders and a password

```bash
sudo mkdir -p /opt/monitoring/{prometheus,secrets}
sudo mkdir -p /opt/monitoring/grafana/provisioning/{datasources,dashboards,alerting,plugins}
sudo chmod 700 /opt/monitoring/secrets
cd /opt/monitoring
echo "GF_SECURITY_ADMIN_PASSWORD=$(openssl rand -hex 24)" | sudo tee secrets/grafana.env >/dev/null
sudo chmod 600 secrets/grafana.env
sudo cat secrets/grafana.env
```

The last line shows you the Grafana password once, so save it in your password manager. Grafana only reads it on its very first start. Keeping it in its own file means the Compose file holds no secrets and can go into git.

## Step 2: the Compose file

```yaml
# /opt/monitoring/docker-compose.yml
name: monitoring

networks:
  monitoring:
    ipam:
      config:
        - subnet: 172.30.0.0/24
          gateway: 172.30.0.1

volumes:
  prometheus-data:
  grafana-data:

services:
  prometheus:
    image: prom/prometheus:v3.17.0
    container_name: prometheus
    restart: unless-stopped
    mem_limit: 512m
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=30d
      - --storage.tsdb.retention.size=2GB
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prometheus-data:/prometheus
    networks: [monitoring]

  grafana:
    image: grafana/grafana:13.4.1
    container_name: grafana
    restart: unless-stopped
    mem_limit: 512m
    env_file: [./secrets/grafana.env]
    ports:
      - "3000:3000"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    networks: [monitoring]

  node-exporter:
    image: prom/node-exporter:v1.13.1
    container_name: node-exporter
    restart: unless-stopped
    mem_limit: 64m
    network_mode: host
    pid: host
    command:
      - --web.listen-address=172.30.0.1:9100
      - --path.rootfs=/host
      - --collector.processes
      - --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)
    volumes:
      - /:/host:ro,rslave
```

Three lines deserve an explanation:

- **Prometheus has no `ports:`.** It has no login by default, so only the other containers can reach it.
- **node_exporter listens on `172.30.0.1`.** It uses the host's network to see the real interfaces, but that address belongs to the Docker network, so it is not listening on your LAN.
- **Two retention limits.** Prometheus keeps 30 days or 2 GB, whichever comes first. Monitoring should not be the thing that fills the disk.

If port 3000 is taken, change the first number, for example `"3005:3000"`. If ufw is active on this server, let the containers reach the exporter:

```bash
sudo ufw allow from 172.30.0.0/24 to any port 9100 proto tcp
```

## Step 3: tell Prometheus and Grafana where to look

```yaml
# /opt/monitoring/prometheus/prometheus.yml
global:
  scrape_interval: 30s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
        labels:
          instance: docker-host

  - job_name: node
    static_configs:
      - targets: ["172.30.0.1:9100"]
        labels:
          instance: docker-host
```

The `instance` label is the name you will see on graphs and alerts. Pick something you will recognise when you are half asleep.

```yaml
# /opt/monitoring/grafana/provisioning/datasources/prometheus.yml
apiVersion: 1

datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 30s
```

## Step 4: start it and check

```bash
sudo docker compose up -d
sudo docker exec prometheus promtool query instant http://localhost:9090 up
```

Give it a minute, then look for two lines ending in `=> 1`. A `1` means Prometheus reached that target, a `0` means it did not. This is the most useful check in the whole series, so remember it.

## Step 5: the first dashboard

Open `http://192.0.2.10:3000` and log in as `admin`. Go to **Dashboards**, **New**, **Import**, type `1860`, click **Load**, choose the Prometheus data source and import it.

That is Node Exporter Full, a community dashboard with more panels than anyone needs. Start with CPU, memory and disk space at the top. The systemd panels stay empty, because that collector is off in this setup.

Keep port 3000 inside your network and do not forward it on your router. Mine sits behind [Traefik and a login page](/blog/nginx-proxy-manager-and-pihole-to-traefik-and-adguard/), which greeted my new dashboard with a flat 403. The login gate refuses any name it has not been told about, and I had not told it. Annoying, and exactly what I want it to do.

## Where this leaves you

One server, with a memory. Leave it alone for a day and the graphs start to mean something, because you can see what normal looks like.

My [homelab agent](/blog/self-hosted-ai-agent-team-with-hermes/) did most of the typing on my version, one approved step at a time. The stack here is a simplified version of what I run, with fewer networks and no reverse proxy, so it is easier to copy.

Next: [the containers themselves, and a second server](/blog/monitoring-docker-containers-and-a-second-server/).
