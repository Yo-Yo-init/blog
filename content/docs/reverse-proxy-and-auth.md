---
title: "Reverse proxy and auth"
order: 3
updated: 2026-12-31
---

Every web service I expose goes through Traefik on the Docker VM, and most of them go through Authelia first.

## Traefik

Traefik replaced Nginx Proxy Manager in December 2026. It ends TLS for the whole domain with one wildcard Let's Encrypt certificate from the DNS challenge, so adding a subdomain needs no new certificate step. It finds local containers through a Docker socket proxy, not through a mounted Docker socket, and apps running on other hosts are listed in a static file of routes.

## Authelia

Authelia sits in front of most apps as a forward-auth middleware. Traefik asks Authelia whether the request is logged in; if it is not, Authelia takes over the response and shows the login page. After a login, Authelia passes the verified user to the app in the `Remote-User`, `Remote-Groups`, `Remote-Email` and `Remote-Name` headers.

One middleware definition covers every protected app:

```yaml
http:
  middlewares:
    authelia:
      forwardAuth:
        address: http://authelia:9091/api/authz/forward-auth
        trustForwardHeader: true
        authResponseHeaders:
          - Remote-User
          - Remote-Groups
          - Remote-Email
          - Remote-Name
```

This follows the [Authelia Traefik integration guide](https://www.authelia.com/integration/proxies/traefik/). Set the trusted proxy addresses narrowly: Traefik only passes forwarded headers on from proxies you list, and trusting a whole subnet means any host in that subnet can forge them.

## Apps without Authelia

A few apps skip Authelia and use their own accounts instead. Their phone or e-reader clients cannot do a browser login, so a login gate in front of them would lock those clients out.

## Status

Status: matches the lab as of December 2026.

The old Nginx Proxy Manager method is in [Protecting NPM Hosts with Authelia Snippets](/blog/protecting-npm-hosts-with-authelia/).
