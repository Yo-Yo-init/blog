---
title: "Monitoring Docker Containers and a Second Server with Prometheus"
date: 2027-01-01
series: Homelab monitoring
series_part: 2
summary: "Part 2: add cAdvisor for per-container graphs, fix the missing container names, and watch a second server without opening its stats to the whole network."
tags: [monitoring, prometheus, grafana, docker, linux]
image: /static/images/thumbnails/monitoring-docker-containers-and-a-second-server.svg
hero_alt: "Line drawing of a magnifying glass over a stack of shipping containers, showing one container in close-up with a small bar chart on its side."
draft: false
---

Prometheus reached my container monitoring on the first try. The target said `1`, and it reported exactly one container: the whole server. No names, no list, just one big lump.

This part adds per-container graphs, explains that lump so you can skip it, and then brings in a second machine. It builds on the stack from [part 1](/blog/homelab-monitoring-prometheus-grafana/).

## What and why

node_exporter tells you the server is short on memory. It cannot tell you who took it. cAdvisor can, because it reads the usage of every running container.

It earns its place the first time you ask "which one of you is doing this?"

## Step 1: add cAdvisor

```yaml
# add to docker-compose.yml, under services:
  cadvisor:
    image: ghcr.io/google/cadvisor:v0.62.0
    container_name: cadvisor
    restart: unless-stopped
    mem_limit: 256m
    network_mode: host
    devices:
      - /dev/kmsg:/dev/kmsg
    command:
      - --listen_ip=172.30.0.1
      - --port=8081
      - --docker_only=true
      - --housekeeping_interval=30s
      - --store_container_labels=false
    volumes:
      - /:/rootfs:ro
      - /sys:/sys:ro
      - /dev/disk:/dev/disk:ro
      - /var/lib/docker:/var/lib/docker:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /run/containerd/containerd.sock:/run/containerd/containerd.sock:ro
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://172.30.0.1:8081/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
```

As with node_exporter, it listens on the Docker network's own address and not on your LAN.

One thing to know before you paste it: access to the Docker and containerd sockets is as good as root on that server, and `:ro` does not change that. Use the official image, pin the version and never publish its port.

## The missing names

The line that fixed my lump is the `containerd.sock` one. Recent Docker versions can store images through containerd, and then cAdvisor has to ask containerd about your containers too. Many older guides only mount the Docker socket. You still get numbers that way, just without a single container name.

To see whether this applies to you:

```bash
sudo docker info -f '{{.Driver}} {{.DriverStatus}}'
```

If the answer mentions `io.containerd.snapshotter`, you need that line.

The healthcheck was my second snag. The one built into the image asks `127.0.0.1`, but here cAdvisor listens on `172.30.0.1`, so Docker called a perfectly good container unhealthy. The block above asks the right address.

## Step 2: tell Prometheus

```yaml
# add to prometheus.yml, under scrape_configs:
  - job_name: cadvisor
    static_configs:
      - targets: ["172.30.0.1:8081"]
        labels:
          instance: docker-host
```

If you use ufw, allow port 8081 from `172.30.0.0/24` the same way as 9100 in part 1. Then check the config, start the container and reload:

```bash
cd /opt/monitoring
sudo docker exec prometheus promtool check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose restart prometheus
```

After a minute, count the containers that have a name:

```bash
sudo docker exec prometheus promtool query instant http://localhost:9090 \
  'count(container_last_seen{name!=""})'
```

The number should match what `docker ps` shows. If nothing comes back, you have met the lump.

Import dashboard `19908` in Grafana for the graphs. Ignore its "Container Restarts" panel: it counts how often a container was seen, which is a different thing and looks alarming for no reason.

## Step 3: a second server

My media server is a separate physical machine, so it needs its own node_exporter. In the examples it is `192.0.2.20`, and the monitoring server is still `192.0.2.10`.

On the second server:

```yaml
# /opt/monitoring-agent/docker-compose.yml
name: monitoring-agent

services:
  node-exporter:
    image: prom/node-exporter:v1.13.1
    container_name: node-exporter
    restart: unless-stopped
    mem_limit: 64m
    network_mode: host
    pid: host
    command:
      - --web.listen-address=192.0.2.20:9100
      - --path.rootfs=/host
      - --collector.processes
      - --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc|mnt)($$|/)
    volumes:
      - /:/host:ro,rslave
```

I gave it its own project folder on purpose. The apps on that server never notice it, and removing it later is one command.

The `mnt` in the exclude line is for network shares. If the file server disappears, asking a share for its free space can hang the exporter, and then you lose the graphs for the whole machine. Put the path of your own share there, and watch that disk from the machine that owns it.

## Step 4: close the door behind it

This exporter does listen on the LAN, and it has no login. So only the monitoring server gets to talk to it. I use a tiny nftables file:

```text
# /etc/nftables.d/monitoring-acl.nft
table inet monitoring_acl {
  chain input {
    type filter hook input priority -10; policy accept;
    iif "lo" accept
    ip saddr != 192.0.2.10 tcp dport 9100 reject with tcp reset
  }
}
```

It touches port 9100 and nothing else, so it cannot lock you out of SSH. A small service loads it at boot:

```ini
# /etc/systemd/system/monitoring-acl.service
[Unit]
Description=Only the monitoring server may read node_exporter
Before=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=-/usr/sbin/nft delete table inet monitoring_acl
ExecStart=/usr/sbin/nft -f /etc/nftables.d/monitoring-acl.nft
ExecStop=-/usr/sbin/nft delete table inet monitoring_acl

[Install]
WantedBy=multi-user.target
```

Turn the rule on first, then start the exporter:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now monitoring-acl.service
cd /opt/monitoring-agent && sudo docker compose up -d
```

If that server already runs ufw with incoming traffic blocked by default, skip the two files and use one line:

```bash
sudo ufw allow from 192.0.2.10 to any port 9100 proto tcp
```

Test it from both sides. This should print text on the monitoring server and be refused everywhere else:

```bash
curl -s --max-time 5 http://192.0.2.20:9100/metrics | head -3
```

## Step 5: add it to Prometheus

Back on the monitoring server, the `node` job gets a second target:

```yaml
# replace the node job in prometheus.yml
  - job_name: node
    static_configs:
      - targets: ["172.30.0.1:9100"]
        labels:
          instance: docker-host
      - targets: ["192.0.2.20:9100"]
        labels:
          instance: media-server
```

Restart Prometheus, run the `up` check from part 1, and the second server appears in the dropdown of the dashboard you already have. No new dashboard needed. A third server is this step again.

Next: [the two places that see everything](/blog/traefik-and-proxmox-metrics-in-grafana/), the reverse proxy and the hypervisor.
