---
title: "Five Grafana Alerts, Sent to Discord and Actually Tested"
date: 2027-01-01
series: Homelab monitoring
series_part: 4
summary: "Part 4: five alerts worth waking up for, sent from Grafana to Discord, with the files to copy and a test that proves they arrive."
tags: [monitoring, grafana, prometheus, docker, self-hosted]
image: /static/images/thumbnails/grafana-alerts-to-discord.svg
hero_alt: "Line drawing of a phone with a large ringing bell on its screen and five small check marks beside it."
draft: false
---

The first time I tested my alerts, every one of them fired and not a single message arrived.

That was on a throwaway copy of Grafana, pointed at made-up numbers, which is the best place to find out. This part covers the five alerts I settled on, how to send them to Discord, and how to prove they work before you rely on them. It needs the stack from [part 1](/blog/homelab-monitoring-prometheus-grafana/).

## What deserves an alert

It is tempting to alert on everything. Then the channel gets noisy, you mute it, and you have no alerts. So I picked five things that I would want to fix, and gave each one time to sort itself out first:

| Alert | Fires when | For how long |
|---|---|---|
| Host or stats collector down | Prometheus cannot reach a target | 5 minutes |
| Low disk space | Less than 15% free | 15 minutes |
| Low memory | Less than 10% available | 10 minutes |
| Container ran out of memory | The kernel stopped something in it | Straight away |
| Proxmox storage filling up | More than 85% used | 15 minutes |

High CPU is missing on purpose. A busy processor is usually just doing its job.

If you skipped part 2 or 3, the last two alerts simply stay quiet.

## Step 1: a Discord webhook

A webhook is a web address that posts into one channel. In Discord, open the channel's settings, then **Integrations**, **Webhooks**, **New Webhook** and **Copy Webhook URL**.

Treat that address like a password, because anyone who has it can post to your channel. Store it without showing it on screen:

```bash
cd /opt/monitoring
read -rsp 'Webhook URL: ' U; echo
echo "DISCORD_WEBHOOK_URL=$U" | sudo tee secrets/discord.env >/dev/null
unset U
sudo chmod 600 secrets/discord.env
```

Then hand it to Grafana, next to the password file:

```yaml
# change this line of the grafana service in docker-compose.yml
    env_file: [./secrets/grafana.env, ./secrets/discord.env]
```

Do this before adding the files below. If Grafana finds a Discord contact without an address, it refuses to start at all. I learned that on the throwaway copy too.

## Step 2: where messages go

```yaml
# /opt/monitoring/grafana/provisioning/alerting/contact-points.yml
apiVersion: 1

contactPoints:
  - orgId: 1
    name: discord-homelab
    receivers:
      - uid: discord-homelab
        type: discord
        settings:
          url: $DISCORD_WEBHOOK_URL
          title: '{{ if eq .Status "firing" }}PROBLEM{{ else }}RESOLVED{{ end }}: {{ .CommonLabels.alertname }}'
          message: '{{ range .Alerts }}{{ if eq .Status "resolved" }}(resolved) {{ end }}{{ .Annotations.summary }}{{ "\n" }}{{ end }}'
```

Grafana's default message is a wall of labels. This one says PROBLEM or RESOLVED, then one plain sentence, which is all I can read on a phone anyway.

```yaml
# /opt/monitoring/grafana/provisioning/alerting/policies.yml
apiVersion: 1

policies:
  - orgId: 1
    receiver: discord-homelab
    group_by: [alertname, instance]
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 12h
```

The last line is the reminder. If I have not fixed a full disk, I want to hear about it twice a day, not every few minutes. Note that this file replaces Grafana's whole notification policy, so merge it by hand if you already have one.

## Step 3: the rules

Here is one complete rule, the most important of the five:

```yaml
# /opt/monitoring/grafana/provisioning/alerting/rules.yml (first rule)
apiVersion: 1

groups:
  - orgId: 1
    name: homelab-alerts
    folder: Homelab
    interval: 1m
    rules:
      - uid: target-down
        title: Host or stats collector down
        condition: B
        for: 5m
        noDataState: Alerting
        execErrState: Alerting
        annotations:
          summary: 'No stats from {{ $labels.job }} on {{ $labels.instance }}'
        data:
          - refId: A
            datasourceUid: prometheus
            relativeTimeRange: { from: 600, to: 0 }
            model:
              refId: A
              instant: true
              expr: min by (job, instance) (up)
          - refId: B
            datasourceUid: __expr__
            model:
              refId: B
              type: threshold
              expression: A
              conditions:
                - evaluator: { type: lt, params: [1] }
```

Every rule has the same shape. Query **A** fetches a number, and **B** compares it with a limit. Here: fetch the `1` or `0` you know from part 1, and complain if it is below 1.

The other four only change the query, the limit and the wording. The [complete file with all five rules](/static/files/homelab-monitoring/rules.yml) is ready to download, so you do not have to retype them.

One detail to keep if you write your own: only this first rule says `Alerting` when there is no data. The others say `OK`. Otherwise, a stopped Prometheus sets off all five at once to tell you about a single problem.

Apply it:

```bash
cd /opt/monitoring
sudo docker compose up -d
sudo docker compose restart grafana
```

## Step 4: break something on purpose

In Grafana, under **Alerting**, **Contact points**, the **Test** button sends a sample message. That proves the address is right. It does not prove that a real problem makes it all the way through, so do this as well:

```bash
sudo docker stop node-exporter
sleep 480
sudo docker start node-exporter
```

Eight minutes is long enough for the five-minute rule to fire. I got one PROBLEM and, after the restart, one RESOLVED. Your apps are not affected, only the graphs get a small gap.

So what went wrong in that first test? Nothing in the rules. Right after its first start, Grafana needed about a minute before it used the new Discord contact, and my test was over by then. I ran it again with more patience, and all five problems and all five recoveries came through. If your first test is silent, wait a minute and try again before you change anything.

One more thing that looks like a fault and is not: the container memory alert looks back over 15 minutes, so its RESOLVED message arrives about that much later.

## The hole in this plan

Every one of these alerts is sent by Grafana, and Grafana runs on the server it is watching. If that server loses power, its alerts go with it. The silence looks exactly like a good day.

The fix costs one Raspberry Pi: [who watches the watcher?](/blog/raspberry-pi-uptime-kuma-watcher/)
