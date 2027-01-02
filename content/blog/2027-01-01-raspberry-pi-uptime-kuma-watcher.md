---
title: "Who Watches the Watcher? A Raspberry Pi Outside the Lab"
date: 2027-01-01
series: Homelab monitoring
series_part: 5
summary: "Part 5: a spare Raspberry Pi running Uptime Kuma tells me when the main server is down, which is the one alert the main server can never send."
tags: [monitoring, uptime-kuma, raspberry-pi, self-hosted, docker]
image: /static/images/thumbnails/raspberry-pi-uptime-kuma-watcher.svg
hero_alt: "Line drawing of a lighthouse standing on a small circuit board, its beam reaching across to a dark server rack."
draft: false
---

There is one alert my main server can never send: "I am down."

Grafana, Prometheus and the [five alerts from part 4](/blog/grafana-alerts-to-discord/) all live on the same machine. If it stops, they stop, and I hear nothing. I also had a spare Raspberry Pi with nothing to do, since [Pi-hole retired](/blog/nginx-proxy-manager-and-pihole-to-traefik-and-adguard/). Now it has a job.

## What and why

The Pi runs one thing, Uptime Kuma, and asks simple questions from the outside every minute. Does the hypervisor answer? Does the Docker server? Does the internet?

If that sounds like the green dots I complained about in part 1, it is. They are the right tool here. The Pi does not need to know why the server is down, only that it is.

The important part is what it does not share with the lab: different hardware, a different power supply and its own system disk. A second Uptime Kuma on the same server would have been easier and useless.

I also thought about moving Grafana and Prometheus to the Pi. Mine is a Pi 3B with just under 1 GB of memory and an SD card. Constant writing wears SD cards out, and the memory would be tight. Keep the heavy work on the server and the small, important job on the small computer.

## Step 1: prepare the Pi

- Flash **Raspberry Pi OS Lite (64-bit)** with a current version of Raspberry Pi Imager. Set a username, a password and SSH in its settings before writing the card.
- Use a network cable if you can. A watcher on bad Wi-Fi reports its own problems.
- Reserve a fixed address for it in your router. Mine is `192.0.2.30` in these examples.

Log in over SSH, update it, and let it install security updates by itself. Nobody remembers to patch the box in the corner.

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y ca-certificates curl unattended-upgrades
printf 'APT::Periodic::Update-Package-Lists "1";\nAPT::Periodic::Unattended-Upgrade "1";\n' \
  | sudo tee /etc/apt/apt.conf.d/20auto-upgrades
```

Then install Docker with the [official Debian instructions](https://docs.docker.com/engine/install/debian/). They also apply to the 64-bit Raspberry Pi OS.

## Step 2: turn on memory limits

Raspberry Pi OS ships with container memory limits switched off, so Docker ignores them. On a machine this small I want them. This adds the setting to the end of the one line in the boot file:

```bash
sudo cp /boot/firmware/cmdline.txt /boot/firmware/cmdline.txt.bak
sudo sed -i '1s/[[:space:]]*$/ cgroup_enable=memory cgroup_memory=1/' /boot/firmware/cmdline.txt
cat /boot/firmware/cmdline.txt
sudo reboot
```

Check before you reboot that the file is still a single line. Run the `sed` command only once.

## Step 3: Uptime Kuma

```yaml
# /opt/pi-watcher/docker-compose.yml
name: pi-watcher

services:
  uptime-kuma:
    image: louislam/uptime-kuma:2.5.13-slim
    container_name: uptime-kuma-watcher
    restart: unless-stopped
    mem_limit: 384m
    ports:
      - "3001:3001"
    volumes:
      - kuma-data:/app/data
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "2"

volumes:
  kuma-data:
```

Start it with `sudo docker compose up -d` in that folder, open `http://192.0.2.30:3001`, choose SQLite as the database and create your account. Do that right away, because the first visitor gets to be the admin.

Under **Settings**, **Notifications**, add a Discord webhook. Use the same channel as Grafana but a different display name. Mine is called "Pi watcher", so I can tell at a glance which side is talking.

## Step 4: choose checks that explain themselves

I use eight, every 60 seconds with 3 retries, so one lost packet does not wake anyone:

| Check | Type | Target |
|---|---|---|
| Hypervisor | TCP port | `192.0.2.5`, port 8006 |
| Docker server | TCP port | `192.0.2.10`, port 22 |
| Media server | TCP port | `192.0.2.20`, port 22 |
| Router | HTTP | its admin page |
| An app, by name | HTTPS | `https://home.example.com` |
| Local DNS | DNS | `home.example.com`, asked at `192.0.2.1` |
| Internet, by address | TCP port | `1.1.1.1`, port 443 |
| Internet, by name | HTTPS | a large public website |

The servers are checked by address on purpose. If they used names, one DNS hiccup would turn the whole page red and point at the wrong culprit.

Put together, the pattern of red tells you where to look:

- **Only the app is red:** the app or the reverse proxy.
- **Docker server and app are red:** that server. The hypervisor underneath is fine.
- **Hypervisor red as well:** the big one. This is the case the Pi exists for.
- **Internet by name red, by address green:** DNS, as usual.

If a device with a self-signed certificate stays red on an HTTPS check, tick the option to ignore certificate errors for that one check.

## Step 5: test it

Edit one check and give it a wrong port, say 2222 for the media server. Wait for the DOWN message, put the right port back and wait for UP. Both arrived.

That proves the message gets out. The full rehearsal is shutting down the server itself and watching the Pi notice. I have not done that one yet, so for now I only claim the first half.

## What it still cannot see

The Pi shares my house. A power cut or a dead internet line silences it along with everything else. If you need to know about that, something outside your home has to do the asking, such as a small hosted check. For a homelab I can live with it: if the power is out at home, I usually find out.

## The whole thing, looking back

Five posts, and the idea fits in three lines:

- **Graphs** show what normal looks like, so you recognise trouble.
- **Alerts** tell you when it is no longer normal.
- **A second machine** tells you when the first one has gone quiet.

If you only have time for some of it, I would build [part 1](/blog/homelab-monitoring-prometheus-grafana/), then [part 4](/blog/grafana-alerts-to-discord/), then this. Containers, Traefik and Proxmox can wait. And whatever you build, break it once on purpose. An alert you have never seen arrive is only a guess.
