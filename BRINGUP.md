# Bring-up checklist (cold start)

Order matters; verify each step before moving on. All paths are relative to the repo root. `AGENTS.md` governs every file here; this file only sequences a start. **Starting or stopping anything needs explicit permission in the current conversation (AGENTS.md §6)** — run these only once the operator has said yes.

## 0. Environment
```bash
DK="$(sed -n 's/^DK=//p' ./.env 2>/dev/null)"; DK="${DK:-docker}"
./sync-env
```
`.env.global` (`BASE_DOMAIN`, `TZ`) and `.env.local` (host paths, Tailscale/Cloudflare tokens, `COMPOSE_FILE`) are the sources; `sync-env` writes only keys each stack references, then validates every stack. It must end clean — every `"$DK" compose config -q` silent.

Agents: shell state does not survive between tool calls — never paste step 0, re-resolve `DK` in each call and run each command from its stack directory.

## 1. net_anchor — owns every shared network
```bash
cd net_anchor && "$DK" compose up -d
"$DK" network ls --format '{{.Name}}' | sort
"$DK" ps --filter name=^net_anchor$ --format '{{.Names}}: {{.Status}}'
```
Expect these thirteen (other projects on the host may add their own): `browseforge_net camofox_net network_socket_net nginx_net omniroute_net openclaw_net openwa_net postgres_net postiz_net redis_net tailscale_net temporal_net traefik_net`, and `net_anchor` up. The first `up` prints one "network … was not created for project" warning per adopted network — expected noise, nothing recreated.

## 2. network — edge path: tailscale → socket proxy → traefik → cloudflared, coredns
```bash
cd ../network && "$DK" compose up -d
"$DK" ps --filter name=network_ --format '{{.Names}}: {{.Status}}'
```
Expect `network_tailscale` healthy, `network_socket_proxy` healthy, `network_traefik` healthy, `network_cloudflared` up (it waits on a healthy Traefik), `network_coredns` up (no healthcheck). `COMPOSE_FILE` from `.env.local` is what supplies the TUN device override; a Tailscale that never becomes healthy usually means that key is missing or names the wrong override.

Traefik must reach the engine through the proxy, and the wildcard cert must have arrived:
```bash
"$DK" logs network_traefik 2>&1 | grep -m1 "Failed to retrieve information of the docker client"   # must print NOTHING; a hit = engine-socket group/path problem
"$DK" logs --since 5m network_traefik 2>&1 | grep -iE "unable to obtain|ACME.*error"                  # must print NOTHING
"$DK" logs --since 5m network_traefik 2>&1 | grep -i "failed to verify certificate"                   # must print NOTHING
```
`could not find zone` = Cloudflare DNS not settled → wait, then restart Traefik (a restart needs §6 permission). CoreDNS answers from the zone file:
```bash
TS_IP="$(sed -n 's/^NETWORK_TAILSCALE_IP=//p' .env)"; DNS_DOMAIN="$(sed -n 's/^DNS_DOMAIN=//p' .env)"
dig @"$TS_IP" soa "$DNS_DOMAIN" +short
```

## 3. Tailnet presence
```bash
"$DK" exec network_tailscale tailscale status   # connected, expected node name
```
`NETWORK_TAILSCALE_IP` is the address CoreDNS, the socket-proxy allowlist and `tailnet-only@docker` are written against. If the node got a new address, `./refresh-network-tailscale-ip` from the repo root is the fix (it recreates three consumers — §6).

## 4. database — PostgreSQL + Redis for every app stack
```bash
cd ../database && "$DK" compose up -d
"$DK" ps --filter name=database_ --format '{{.Names}}: {{.Status}}'
```
`database_postgres` and `database_redis` both healthy. On an existing data directory nothing is provisioned: `POSTGRES_SERVICES` in `postgres/.env.services` only runs against an empty cluster, and Redis users come from `redis/users.acl`. A fresh clone missing either file fails here — see `README.md`.

## 5. App stacks — any order, database first
```bash
cd ../n8n && "$DK" compose up -d
"$DK" ps --filter name=n8n --format '{{.Names}}: {{.Status}}'   # n8n healthy (start_period 60s), n8n_runner up
```
```bash
cd ../omniroute && "$DK" compose up -d
"$DK" ps --filter name=^omniroute$ --format '{{.Names}}: {{.Status}}'   # healthy
```
```bash
cd ../openwa && "$DK" compose up -d
"$DK" ps --filter name=^openwa$ --format '{{.Names}}: {{.Status}}'      # healthy after start_period 90s
```
```bash
cd ../browseforge && "$DK" compose up -d
"$DK" ps --filter name=^browseforge$ --format '{{.Names}}: {{.Status}}' # start_period 120s
"$DK" logs --tail 20 browseforge                                        # first boot seeds browsers — watch this, not health
```
Each app needs its database role/database and (for `omniroute`, `openwa`) its Redis user to exist first; a healthy container with auth errors in the log means the DB side is missing, not the app.

## Final: edge path
Request the n8n host (`N8N_HOST` in `n8n/.env`) from outside the tailnet. An answer from the edge (401/403/404 — the private router is `tailnet-only`, only `/webhook` and `/form` are public, `omniroute` publishes `/v1`, `openwa` `/api`) proves tunnel → Traefik → service. A **502**, a Cloudflare 5xx, or the Cloudflare error page means step 2 is broken, not the app. From a tailnet client the same host serves the full editor; `browseforge` and its VNC router are tailnet-only end to end.
