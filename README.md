# convex-infra

Contains terraform for infrastructure required for my apps.

## Telemetry agents

The Terraform here manages the central Grafana stack on **jackserver**,
including the Alloy that receives logs on `:3101` and OTLP on `:4317` over the
tailnet.

Boxes other than jackserver run their own Alloy agent, forwarding to jackserver:
a Docker network cannot span hosts, so apps need a collector on their own
machine. The **terraform** box's agent is `alloy-agent/`, deployed by
`.github/workflows/deploy-alloy-agent.yml` on changes to it. It tails every
container's logs on the box off the Docker socket, and every site's app sends
it OTLP over the `edge` network:

```
app container (any site on the box)
  └─ OTLP → alloy-agent:4318            (edge network)
       alloy-agent (terraform box)
         ├─ container logs   → TAILNET_IP:3101   (docker socket, all containers)
         └─ traces + metrics → TAILNET_IP:4317
              central Alloy on jackserver → Loki / Tempo / Prometheus → Grafana
```

To send a site's telemetry, set `OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy-agent:4318`
on its app and join it to `edge`. Its container logs are collected with no
configuration at all.

Do not add a second agent for a box that already has one - two agents tailing
the same Docker socket ship every container's logs twice. The agent used to be
part of the `united-states-suiji` stack; the deploy stops that one if it is
still running, after copying its log read positions so the switch neither
re-ships nor skips logs.

## Reverse proxy

`caddy/` is the reverse proxy for every site on the **terraform** box,
deployed by `.github/workflows/deploy-caddy.yml` on changes to it. Only one
container can hold ports 80 and 443, so this Caddy serves them all; each site
is its own compose stack, deployed from its own repo, that joins `edge`, a
Docker network external to every project.

Every site is proxied by Cloudflare and presents a Cloudflare Origin
Certificate, one per zone, stored as `<ZONE>_ORIGIN_CERT` / `<ZONE>_ORIGIN_KEY`
in this repo's secrets. The `convex.coffee` zone's is a wildcard
(`*.convex.coffee`, `convex.coffee`) in `CONVEX_COFFEE_ORIGIN_CERT` /
`CONVEX_COFFEE_ORIGIN_KEY`, shared by every site on a subdomain of it. None
can use ACME: the challenge cannot complete through a proxy that terminates
TLS at the edge.

To add a site:

1. In the site's compose file, join its web container to the external `edge`
   network under a name unique on that network.
2. Add a block for it to `caddy/site/Caddyfile`, proxying to that name.
3. On a `convex.coffee` subdomain, point its `tls` line at the shared
   `convex-coffee-origin` files; nothing else is needed. On another zone, add
   that zone's origin certificate as two secrets, and write them to `certs/`
   in the deploy script alongside the others, including the empty-value
   check.

The Caddyfile is mounted by its directory, never as a single file. A file bind
mount pins the container to one inode, so a deploy replacing the file leaves
the container reading the original, and reloads silently re-apply it.

### Firewall

The box's Linode Cloud Firewall only admits Cloudflare's IP ranges on its HTTP
and HTTPS rules, so no site can be reached around Cloudflare. That covers the
whole box: a site served here must be proxied by Cloudflare or it is
unreachable. When Cloudflare changes its ranges, the owner re-runs
`scripts/update-cloudflare-firewall.ts` with their own Linode token (usage in
its header). It previews by default, and leaves every other rule alone.
