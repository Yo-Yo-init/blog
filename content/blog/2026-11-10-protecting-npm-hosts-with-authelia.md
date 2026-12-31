---
title: "Protecting NPM Hosts with Authelia Snippets"
date: 2026-11-10
updated: 2026-12-31
summary: "A focused, snippet-based walkthrough for putting Authelia in front of services proxied by Nginx Proxy Manager: mount a snippets folder, paste one block per host, done."
tags: [self-hosted, authelia, nginx, docker, security]
image: /static/images/thumbnails/protecting-npm-hosts-with-authelia.svg
hero_alt: "Line drawing of a browser request reaching an arched gate with a keyhole, a phone showing a one-time code beside it, and three services behind the gate."
draft: false
---

*Updated December 31, 2026: I replaced Nginx Proxy Manager with Traefik in December 2026, so this is no longer my live setup. The method still works if you run NPM. I also corrected step 5: you do not need to hard-code each service address.*

I ran [Nginx Proxy Manager](https://nginxproxymanager.com/) (NPM) as the front door for most of my self-hosted services, and I wanted a single login gate in front of all of them. That's what [Authelia](https://www.authelia.com/) gives me: an authentication middleware that sits between the browser and things like Portainer or Nextcloud. Before anyone reaches a protected app, they have to pass Authelia first.

Authelia's own [Get started guide](https://www.authelia.com/integration/prologue/get-started/) covers setting up Authelia itself, from secrets to the users database. This post is the other half: the **NPM side**. How to mount a small folder of reusable nginx "snippets" into NPM, and how to protect any proxy host by pasting one short block into its Advanced tab. Once the snippets are in place, protecting a new service takes about two minutes.

## 1. The big picture

The flow for every protected request looks like this:

```
Browser → NPM → Authelia (is this user logged in?)
                    │
                    ├─ yes → NPM → your service
                    └─ no  → redirect to the Authelia login portal
```

NPM normally builds its proxy config for you from form fields, but it also has an **Advanced** tab per host where you can drop in raw nginx directives. That's where Authelia's checks live. Because the same directives are identical for every host, we keep them in four small `.conf` files on the host and `include` them. That's the snippets approach. It keeps the Advanced tab short and means one edit fixes all hosts at once.

## 2. Create a snippets folder

Pick the folder where your NPM compose file lives and add a `snippets` directory next to `data` and `letsencrypt`:

```
/srv/proxy/   <-- root of your NPM setup
├── docker-compose.yml
├── data/
├── letsencrypt/
└── snippets/                      <-- NEW: create this folder
    ├── authelia-location.conf
    ├── authelia-authrequest.conf
    ├── proxy.conf
    └── websocket.conf
```

```bash
mkdir -p /srv/proxy/snippets
```

Use whatever path fits your setup; the name `snippets` is the only part that matters, because we'll mount it to `/snippets` inside the container. NPM already mounts `./data` as `/data`, so a folder under `data/` works too and needs no extra mount; only the include paths change.

## 3. Mount the folder and share a Docker network

Edit NPM's `docker-compose.yml` so it gets the snippets volume and joins a network that Authelia can also reach. If your Authelia container is already on a shared network (I call mine `proxy_net`), just attach NPM to it:

```yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:<version>'
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      # admin UI: reach it over SSH or VPN only
      - '127.0.0.1:81:81'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
      # REQUIRED: maps host snippets into the container
      - ./snippets:/snippets
    networks:
      - proxy_net

networks:
  proxy_net:
    external: true
```

Pin the image to a version you have tested in place of `latest`, so an upgrade never swaps your proxy out underneath you. And bind the admin port to `127.0.0.1` instead of leaving it open on all interfaces: the admin UI is your proxy's control panel, and nothing should be able to reach it except you, over SSH or VPN.

Two things to check:

- The `proxy_net` must already exist, and your Authelia compose file must attach to the same network (`networks: proxy_net: external: true` on both sides).
- After changing the compose file, recreate the container: `docker compose up -d`.

## 4. The four snippet files

Create these files inside `./snippets/`.

### `authelia-location.conf`

This defines an internal location that forwards auth checks to Authelia's API. Adjust `http://authelia:9091` if your Authelia container has a different name or port; the hostname must match the container name on the shared network.

```nginx
set $upstream_authelia http://authelia:9091/api/authz/auth-request;

location /internal/authelia/authz {
    internal;
    proxy_pass $upstream_authelia;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URL $scheme://$http_host$request_uri;
    proxy_set_header X-Original-Method $request_method;
    proxy_set_header X-Forwarded-Method $request_method;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Uri $request_uri;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header Connection "";
}
```

The `internal;` directive means this location can't be reached directly from the browser; only nginx itself calls it via `auth_request`.

### `authelia-authrequest.conf`

This is the actual gate: it runs the auth check and passes the authenticated user's details (name, groups, email) along to the backend service. The last two lines are Authelia's modern redirect: when the auth check returns 401, nginx follows the Location header Authelia sends (its login portal) instead of a hard-coded URL, so the redirect always matches your configured Authelia domain.

```nginx
auth_request /internal/authelia/authz;
auth_request_set $user $upstream_http_remote_user;
auth_request_set $groups $upstream_http_remote_groups;
auth_request_set $name $upstream_http_remote_name;
auth_request_set $email $upstream_http_remote_email;
proxy_set_header Remote-User $user;
proxy_set_header Remote-Groups $groups;
proxy_set_header Remote-Name $name;
proxy_set_header Remote-Email $email;
auth_request_set $redirection_url $upstream_http_location;
error_page 401 =302 $redirection_url;
```

### `proxy.conf`

Here's the part that cost me a confusing evening. Nginx only inherits `proxy_set_header` lines from an outer level (the generated ones NPM sets from the form) when a location defines none of its own. The authrequest snippet defines some, so NPM's generated headers silently stop applying, and your backend suddenly sees the wrong Host header and wrong client IP. This snippet restores the standard ones inside the location:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Forwarded-Scheme $scheme;
proxy_set_header X-Forwarded-Proto  $scheme;
proxy_set_header X-Forwarded-For    $remote_addr;
proxy_set_header X-Real-IP          $remote_addr;
```

### `websocket.conf`

Websockets need HTTP/1.1 and explicit upgrade headers. Without this, apps like Home Assistant, Portainer, or anything with live notifications keep disconnecting:

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

## 5. Protect a host in the NPM UI

Now the payoff. To protect a service (Nextcloud, Portainer, anything):

1. Log in to the NPM web UI.
2. Edit the **Proxy Host** you want to protect.
3. Go to the **Advanced** tab.
4. Paste this block:

```nginx
# 1. Define the Authelia endpoint location
include /snippets/authelia-location.conf;

location / {
    # 2. Enforce authentication
    include /snippets/authelia-authrequest.conf;

    # 3. Restore standard proxy headers
    include /snippets/proxy.conf;

    # 4. Enable websockets (optional but recommended)
    include /snippets/websocket.conf;

    # 5. Destination service
    # uses the scheme, host and port from the Details tab
    proxy_pass $forward_scheme://$server:$port;
}
```

5. Click **Save**.

One critical detail: once you define your own `location /` block, NPM no longer adds its generated `proxy_pass`, so the block must contain one. But you don't have to repeat your service's address: `$forward_scheme`, `$server` and `$port` are NPM variables that carry the scheme, hostname and port you entered in the Details tab, so the same block works for every host unchanged. This is the setup Authelia documents in its [NGINX Proxy Manager integration guide](https://www.authelia.com/integration/proxies/nginx-proxy-manager/), which is worth a read for the screenshots alone.

Repeat the paste for each host you want behind the login wall. Hosts without the block stay unprotected, and the Authelia login portal host itself must be left unprotected (nothing in its Advanced tab), or you'll get a redirect loop.

## 6. Troubleshooting

- **500 Internal Server Error**: nginx can't reach the Authelia container. Check `authelia-location.conf`: is the container name correct (`authelia`), and are both containers on the same Docker network? `docker network inspect proxy_net` shows who's attached.
- **Login loop**: Authelia keeps bouncing you back to the login page. Check that `configuration.yml` has the correct `domain` set and the cookie settings match your setup (`secure: true` only works behind HTTPS).
- **Websockets failing**: Home Assistant or Portainer disconnects constantly? Make sure `include /snippets/websocket.conf;` is present in that host's Advanced tab.

## 7. Two things that bypass the login wall

- **Another proxy in front of NPM.** If a second proxy (a Cloudflare tunnel, a wireguard-side nginx) forwards requests into NPM, read the [trusted proxies and integration security section](https://www.authelia.com/integration/proxies/nginx/#trusted-proxies-and-integration-security) of Authelia's NGINX guide. Configure only the exact addresses of your proxies (one `set_realip_from` line each) and never trust a whole private range: anything inside the range could then forge the client IP Authelia sees.
- **Custom Locations.** Locations you add in NPM's **Custom Locations** tab are not checked by Authelia for authorization, as the integration guide notes, so they walk straight past your login wall. If you need a custom location, define it in the Advanced tab instead, inside a location block that includes the authrequest snippet.

## Checklist

Before you call it done, verify:

- [ ] `docker network inspect proxy_net` shows both `nginx-proxy-manager` and `authelia` attached
- [ ] All four snippet files exist inside the container (`docker exec nginx-proxy-manager ls /snippets`)
- [ ] A protected host redirects to the Authelia login when not signed in, and lands back on the app after login
- [ ] The protected app still works normally: correct client IPs in its logs, websockets stay connected
- [ ] The Authelia portal host itself has an empty Advanced tab
- [ ] Any Custom Locations you actually need have been rebuilt in the Advanced tab
