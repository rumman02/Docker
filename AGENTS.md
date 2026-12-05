# Agent Instructions (ultra-compressed; every obligation identical)

**Inventory & procedures**: stack list, cold-start order, secret bootstrap, `POSTGRES_SERVICES` provisioning, Redis ACL users, `.mcp.json`, tailnet IP refresh → `README.md`; cold-start sequence → `BRINGUP.md`. Read both before adding a service or database.

## 0. Docker host, domain-only access
**This = the Docker host.** Services only via `https://<service>.${BASE_DOMAIN}` (Cloudflare Tunnel → Traefik, §4) — never a published port or local URL.

## 1. `compose.yaml` = zero comments; `.env` structured with section comments
`compose.yaml`/`docker-compose*.yml` carry zero comments — strip any found.
**`.env` + `.env.example`**: section-divider comments between logical groups required. `.env.example` = one `#` per key (meaning/allowed values/required), tag keys carry demo placeholders, never real pins (§5.5). `.env` carries active values.

### 1.1 Interpolation: bare `${VAR}` or `${VAR:?}` only
**Testing checkout exception (operator-approved):** when explicitly asked to make settings Git-trackable, inline existing non-sensitive values in each stack Compose; actual configured values only, never guesses. Keep time zones, domains/derived hosts and URLs, contact emails, private host/network IDs, host paths, UID/GID, credentials/connection strings, image tags/digests in `.env` refs. Stable internal paths and explicitly approved service-account names may be literal. Remove an inlined key from `.env`/`.env.example` only after checking all consumers; compare rendered Compose without logging private values.
- `${VAR:?}` = required gate: unset/empty fails and names the key. Use where the stack cannot run without the value (image tag, required secret, `BASE_DOMAIN`, `DNS_DOMAIN`).
- **Forbidden**: `${VAR:?message}`, `${VAR:-default}`, `${VAR-default}`, `${VAR:=default}`, `${VAR:-}`. No default hides inside `${}`.
- Every value (tag, port, secret) lives in `.env`: required → `${VAR:?}`, optional → `${VAR}`.

### 1.2 No hardcoded ports, URLs, domains, addresses in `compose.yaml`
Compose = structure; `.env` = environment-specific values. Host-side = bind `source`, a file supplied into a container, anything outside the project dir; in-project and container paths are structure.
- **Externalize** every port (listen flag/command, Traefik service port, env, healthcheck URL), URL/URI (`redis://…`, `*_BASE_URL`, `*_BROKER_URI`, `*_PUBLIC_BASE_URL`, CORS lists), domain/hostname (`BASE_DOMAIN`, `*_HOST`, the value inside `Host(...)`), host-side path.
- **Literal allowed**: scheme + service-name or self/wildcard host; self-healthcheck loopback; in-container listen address; Traefik label keys; `websecure`; `letsencrypt`; container paths; non-env flags. Number/domain = variable; name = structure.
- **Service-default port exception**: a port equal to the image's documented default may be literal (no `.env` key) if the identical literal is used everywhere that service needs it (listen + healthcheck) so it cannot drift. Deviating from the default, or an undocumented port, stays `*_INTERNAL_PORT`. Other stacks' consumers keep their own connection variable.
- Ports use `*_INTERNAL_PORT`, by role when several; no `*_HOST_PORT` (§4's tailnet form reuses `<STACK>_<ROLE>_INTERNAL_PORT` both sides). Domains: `BASE_DOMAIN` (same key everywhere) → `<STACK>_HOST=<service>.${BASE_DOMAIN:?}` → `<STACK>_PUBLIC_BASE_URL=https://${<STACK>_HOST}` when the app needs its own URL; a stack already naming it otherwise (`N8N_EDITOR_BASE_URL`, `OPENWA_PUBLIC_BASE_URL`) keeps that name. Never `<STACK>_BASE_DOMAIN`; one value = one key.
- **Sweep** every Compose: `rg -n ':\d{2,5}\b'`, `(https?|wss?|redis)://`, `^\s+ports:`, `localhost|127\.0\.0\.1|host\.docker\.internal`. Every hit = permitted variable, service-name host, UID:GID, or §1.2 exception. `ports:` empty except the justified tailnet form. `127.0.0.1` only in a healthcheck, self-bound listen/metrics address, or server-side self-URL — never `localhost`/`host.docker.internal`. Secrets never literal (passwords, keys, tokens, master/encryption keys). A hit = defect, not style.

### 1.3 Env: self-contained per stack, standard invocation
Every stack owns `.env` + `.env.example`; no external env file, no `--env-file`. Root `.env.global`/`.env.local` are maintenance sources only: `./sync-env` writes their unprefixed values into a stack's `.env` only where that stack interpolates the key (aliases stay local: `DNS_DOMAIN=${BASE_DOMAIN:?}`, `GENERIC_TIMEZONE=${TZ:?}`). No unused global copies. `BASE_DOMAIN`/`DNS_DOMAIN` only where consumed; hostnames evaluate `<service>.${BASE_DOMAIN:?}` so Compose halts if it is missing. Network secrets (`NETWORK_CF_DNS_API_TOKEN`, `NETWORK_CLOUDFLARED_TUNNEL_TOKEN`, `NETWORK_TS_AUTHKEY`) live only in that stack's `.env`.
- **Standard invocation**: Compose commands run inside the stack dir. Root `.env` = agent/tooling only (`FIRECRAWL_API_KEY_*`, `DK`), never Compose input. Every engine/Compose command resolves through `DK`, never a literal docker, per shell call: `DK="$(sed -n 's/^DK=//p' ./.env 2>/dev/null)"; DK="${DK:-docker}"`; then `"$DK" …`.
- **Sweep**: `"$DK" compose config -q` in the stack dir; any `variable is not set` warning = defect.

## 2. Serialization: one fixed entry order, every file
Compose, `.env`, `.env.example` are serialized: same keys, same order, always. Reordering ≠ licence to add keys: omit an unneeded key, never an empty placeholder.

### 2.0 Naming: one stem per stack, every name derives from it
One lowercase ASCII underscored stem + role suffix; nothing named twice, nothing invented beside it. Directory = stack = Compose `name:`; `container_name` = `<stack>_<service>`, literal (never `${VAR}`), host-global.
- Single-service stack drops the duplicate prefix (`n8n`, `openwa`, `omniroute`, `browseforge`); a sub-service takes it (`n8n_runner`, `network_traefik`, `database_postgres`). Networks `<owner>_net`, volumes `<stack>_<role>_data`; `name:` = key on every top-level network/volume, own or external (`external` before `name`, §2.3). A joined network keeps its owner stem, never the joiner's.
- Public hostnames replace `_` with `-`, one subdomain level (wildcard cert); `.env` keys stay underscored. DNS label = letters/digits/`-`.
- One separator, always one `_`, never `__`; the directory name settles multi-word boundaries. Covers names this repo mints, not upstream env keys (`N8N_RUNNERS_AUTH_TOKEN`) — renaming those silently unconfigures.
- Omit what the service doesn't need (a stateless tunnel has no `networks:`/`volumes:` block). Rename = that line + every reference (labels, another stack's `external` join, commands); a `container_name` change lands only on the next authorized `up` — say so, never half-rename.
- **Sweep**: `name:` == directory; `container_name` matches pattern; network/volume key == `name:`; `external: true` keeps the original stem (§4.1). Miss = defect.

### 2.1 Top-level order
`name` → `x-*` → `services` → `networks` → `volumes` → `secrets` → `configs` → `include`; one blank line between blocks. `x-*` are extension anchors (`x-logging: &default-logging` → `logging: *default-logging`); an alias references an earlier anchor and its block keeps §2.3's nested order. `include` loads another Compose app recursively; resource-name conflicts warn, never merge.

### 2.2 Service key order
`image` → `pull_policy` → `container_name` → `hostname` → `command` → `entrypoint` → `user` → `working_dir` → `restart` → `stop_signal` → `stop_grace_period` → `security_opt` → `depends_on` → `cap_drop` → `cap_add` → `devices` → `environment` → `env_file` → `secrets` → `configs` → `read_only` → `expose` → `ports` → `dns` → `network_mode` → `networks` → `volumes` → `tmpfs` → `shm_size` → `ulimits` → `healthcheck` → `logging` → `deploy` → `labels`. Two spaces per level, +2 per nested mapping.
- House subset, not the spec's ~90 keys: absent = un-ordered, not forbidden; a new key gets its slot here first, never bolted on the end. `build` is **forbidden** (§9). `ports` holds a slot only for §4's tailnet form.
- `pull_policy` = the fetch decision (`always`/`never`/`missing`/`daily`/…); never licenses a floating tag (§5.4, §9).
- Isolation: `security_opt` after the stop keys; `cap_drop` → `cap_add` after `depends_on`; `devices` right after the caps (`/dev/net/tun` is a privilege); `read_only` right before `expose` — every write must land on a volume or tmpfs or it crash-loops. Default caps re-granted alone (`FOWNER`, `SETUID`) are a no-op; non-default caps (`NET_ADMIN`, `NET_RAW`, `SYS_ADMIN`) need `cap_add` alone. Set caps only where the entrypoint needs headroom.
- `network_mode` occupies the `networks` slot and excludes it (`service:<name>` for a shared netstack — `n8n_runner`, `network_traefik`, `network_coredns`); never `host`.
- A named service cannot scale (`--scale` refused, `replicas` stays 1); `container_name` is an operator handle, never a service→service address (§4).

### 2.3 Nested order
`healthcheck`: `test` → `interval` → `timeout` → `retries` → `start_period` → `start_interval`. `deploy.resources`: `limits` only, inside `cpus` → `memory` → `pids`. `logging`: `driver` → `options` (alphabetical). Long `volumes`: `type` → `source` → `target` → `read_only` → `bind`. Traefik `labels`: non-Traefik → `traefik.enable` → `traefik.docker.network` → `traefik.http.middlewares.*` → router `.rule` → `.priority` → `.entrypoints` → `.middlewares` → `.tls` → `.service` → `traefik.http.services.<name>.loadbalancer.server.port`. No router `.tls.certresolver`/`.tls.domains[*]` — the wildcard cert is entrypoint-level (§4). Top-level network/volume: `driver` → `driver_opts` → `ipam` → `external` → `name` → `labels`.

### 2.4 `environment:` and `.env` share one order
`environment:` keys follow their variables' `.env` order. `.env` grouping: image vars first (so `image:` resolves) → service runtime vars in `environment:` order → routing vars (internal ports, anything only a Traefik label reads) → anything else. `BASE_DOMAIN` → `<STACK>_HOST` → `<STACK>_PUBLIC_BASE_URL` always in that order, wherever first consumed. `.env.example` mirrors `.env` row for row.
- A var several services share = **one** key, one value, same relative slot in each `environment:`. A key another key interpolates is defined earlier (`CACHE_URL=redis://cache:${CACHE_INTERNAL_PORT}/0` above a late port renders `redis://cache:/0`; Compose only warns).

### 2.5 Worked example
Fictional, images invented (machine-validated with `compose config`); never lift a real stack's config from this repo as the reference. Keys appear only where relevant:
```yaml
name: example

x-logging: &default-logging
  driver: json-file
  options:
    max-file: "3"
    max-size: 10m

services:
  api:
    image: example/api:${EXAMPLE_API_IMAGE_TAG:?}
    container_name: example_api
    command: ["serve", "--port", "${EXAMPLE_API_INTERNAL_PORT}"]
    restart: unless-stopped
    depends_on:
      cache:
        condition: service_healthy
        restart: true
    environment:
      CACHE_URL: ${CACHE_URL}
      PUBLIC_BASE_URL: ${EXAMPLE_API_PUBLIC_BASE_URL}
    networks:
      - example_net
      - traefik_net
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://127.0.0.1:${EXAMPLE_API_INTERNAL_PORT}/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging: *default-logging
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 512M
          pids: 128
    labels:
      traefik.enable: "true"
      traefik.http.routers.example_api.rule: "Host(`${EXAMPLE_API_HOST:?}`)"
      traefik.http.routers.example_api.entrypoints: "websecure"
      traefik.http.routers.example_api.tls: "true"
      traefik.http.services.example_api.loadbalancer.server.port: "${EXAMPLE_API_INTERNAL_PORT}"

  cache:
    image: example/cache:${EXAMPLE_CACHE_IMAGE_TAG:?}
    container_name: example_cache
    restart: unless-stopped
    networks:
      - example_net
    volumes:
      - type: volume
        source: example_cache_data
        target: /data
    healthcheck:
      test: ["CMD", "cache-cli", "ping"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    deploy:
      resources:
        limits:
          cpus: "0.25"
          memory: 256M
          pids: 64

networks:
  example_net:
    driver: bridge
    name: example_net
  traefik_net:
    external: true
    name: traefik_net

volumes:
  example_cache_data:
    name: example_cache_data
```
Matching `.env` — image tags first, runtime next, routing last, interpolated keys above their consumers:
```sh
EXAMPLE_API_IMAGE_TAG=1.2.3
EXAMPLE_CACHE_IMAGE_TAG=7.2-alpine
EXAMPLE_CACHE_INTERNAL_PORT=6379
CACHE_URL=redis://cache:${EXAMPLE_CACHE_INTERNAL_PORT}/0
BASE_DOMAIN=example.com
EXAMPLE_API_HOST=api.${BASE_DOMAIN}
EXAMPLE_API_PUBLIC_BASE_URL=https://${EXAMPLE_API_HOST}
EXAMPLE_API_INTERNAL_PORT=8080
```
Only `api` is routed (`traefik_net` + labels, `tls: "true"` only); `cache` is internal — no labels, no `traefik_net`, and carries a healthcheck because `api` gates on `service_healthy`.

### 2.6 Where the order lives
The Compose file shows it; §2.2–§2.4 enforce it. No per-service file restates an order.

## 3. Resources: ceiling, per service
**Mandatory**: `deploy.resources.limits` with all three — `cpus`, `memory`, `pids` — on every service; missing = unfinished. Never the mirrors `mem_limit`/`cpus`/`pids_limit`. `"0.000"` = no limit, never write it; bytes `b/k/kb/m/mb/g/gb` (no `t`); exceeding memory = OOM kill. Other `deploy` keys are Swarm-only and ignored.
- **Storage**: Compose caps no disk. Bounded scratch = `tmpfs: - /tmp:size=64m`; a persistent volume is host-fs bounded — watch it or give it a small dedicated fs. No `blkio_config` (Swarm-only).
- **Profiles** — pick one, never invent numbers; default **P1**, deviation needs one justified line; all three set together:

| Profile | cpus | memory | pids | Pick when |
|---|---|---|---|---|
| P0 Nano | `0.25` | `96M` | `64` | idle daemon, socket proxy, one-shot admin |
| P0 Micro | `0.50` | `256M` | `128` | light but continuously active: DNS, VPN, tunnel |
| P1 Minimal (default) | `0.50` | `512M` | `128` | dev/test, light load |
| P2 Balanced | `1.50` | `1G` | `256` | steady multi-service load |
| P3 Roomy | `4.00` | `4G` | `1024` | heaviest workload, JVM/ML/index sized from RAM |
| P4 Custom | — | — | — | only an upstream-documented hard floor; cite it |

- The memory ceiling must clear what the service allocates for itself (`shared_buffers`, `-Xmx`, `mmap`); below that documented minimum the profile is wrong, not the service.
- **Image**: official/prebuilt, smallest variant that runs, pinned `repo:tag` from `.env`; never `latest`/`main`. No published prebuilt image = a gap to report (§9), never a build.
- **Order per service**: research (§5) → report → **wait for the go** → write Compose + `.env` + `.env.example` → `compose config -q` passes → pick profile, state it → hostname unclaimed + no `ports:` → ask before the first `up` (§6). A profile before config passes is a guess.

## 4. Networking: domain-only, nothing published
Fixed path: client → Cloudflare edge → **Cloudflare Tunnel** (`network_cloudflared`, outbound only, one dashboard route to Traefik) → **Traefik** (`network_traefik`, `websecure`, wildcard TLS: entrypoint carries `certresolver=letsencrypt` + domains `${BASE_DOMAIN}`/`*.${BASE_DOMAIN}` via Cloudflare DNS-01; Docker provider `exposedbydefault=false` on `traefik_net`) → service matched by `Host`. Nothing reachable by IP, port, localhost, or LAN.
- **No `ports:`** — not loopback, not bare, not `0.0.0.0`, not long form, not temporary. `expose:` is documentation only. Found `ports:` = defect to raise (strip when editing, §1).
- **Only exception — tailnet-IP-bound**: `"${NETWORK_TAILSCALE_IP:?}:${<STACK>_<ROLE>_INTERNAL_PORT}:${<STACK>_<ROLE>_INTERNAL_PORT}"` (+ protocol if needed), binding only the Mac's Tailscale IP; never `0.0.0.0`/loopback/bare `IP:port`, never a second host-side variable. `100.64.0.0/10` = CGNAT → tailnet peers only. Record what must reach it and why Traefik/a Docker network cannot.
- **No local URLs** in anything human- or host-readable: no `127.0.0.1:…`, `localhost`, `host.docker.internal`, `192.168.*`, `10.*`, `172.*` in public/base/callback/CORS values or `depends_on` wiring. No `network_mode: host`.
- **Browser access = one domain**: `.env` `BASE_DOMAIN` → `<STACK>_HOST` → `<STACK>_PUBLIC_BASE_URL`; join `traefik_net` (`external: true`, owned by `net_anchor`), never `cloudflared_net` — only Traefik does. Labels in §2.3 order, router+service name = `container_name`: `enable`, `Host(`${<STACK>_HOST:?}`)`, `entrypoints: "websecure"`, `tls: "true"`, service port = internal port. Never a router certresolver/domains label. Several web ports → one router+service pair per role (`<container_name>-<role>`, own `<STACK>_<ROLE>_HOST`).
- Hostname = `<service>.${BASE_DOMAIN}`, one subdomain level (wildcard + Cloudflare Universal SSL). Never a path-prefix route, never a second-level subdomain. Named exception, not precedent: a documented path-restricted public/private split on one hostname (`n8n` `/webhook`+`/form`, `omniroute` `/v1`, `openwa` `/api` public priority 100; private priority 10 + `tailnet-only@docker`); record which paths stay public and why. A hostname outside `*.${BASE_DOMAIN}` = tunnel/DNS change — raise.
- **Non-HTTP stays internal** — DB, cache, queue, gRPC, DNS/UDP, VNC: reached by service name on a shared network; human access via an HTTP admin UI that gets a domain. No raw TCP/UDP Traefik routers. No domain needed → no labels, no `traefik_net`.
- **Auth is the service's job or a middleware's**: app login, `basicauth`/forward-auth, Cloudflare Access, or `tailnet-only@docker` (ipallowlist on `100.64.0.0/10`, defined once in the `network` stack) — the default for admin/CI routes. A routed service with no auth = defect to raise before the first `up`.
- **Service→service**: shared network, hostname = service name, internal port (`http://postgres:5432`) — never the public domain. Backend HTTPS only if the service speaks TLS (`loadbalancer.server.scheme: "https"`).
- **Healthchecks**: inside the container target `127.0.0.1`; inter-service URLs use the service name. A dependent gating `service_healthy` never starts if the dependency has no healthcheck.
- **Hostname collision** replaces port collision: check `rg -n 'Host\(' */compose.yaml` and `rg -n '_HOST=' */.env` first. Two routers on one `Host` → Traefik silently picks by priority. On collision pick a distinct subdomain and say which moved.
- Routed services stay unreachable until `net_anchor` → `network` are up. Starting any = §6, ask.

### 4.1 One owner per network: `net_anchor` owns every one
Every network is declared in `net_anchor/compose.yaml` (`driver: bridge` + `name:`); every other stack joins `external: true`, same name, identical fields. No consumer creates, owns, renames, hand-creates, or removes one — no single-consumer exception.
- A joiner's declaration stays field-identical: a differing `ipam`, driver, or `labels:` triggers `removeDivergedNetwork` (containers stopped, network recreated); `external: true` stops a joiner's `down` from deleting a shared network.
- Adoption warnings on `net_anchor`'s first `up` ("network … was not created for project") are cosmetic — nothing recreated; never assume recreation from them.
- **Never hand-create**: a bare `docker network create` leaves the Compose label empty → hard label error. Networks come only from `compose up` in `net_anchor/`.
- **Add**: declare + attach in `net_anchor`, consumers join `external: true`. **Remove**: strip every join, re-`up` those stacks, drop it from `net_anchor`, `up -d`, then remove the network (refuses while attached).
- A fresh host starts `net_anchor` first; no `depends_on` spans projects.

## 5. Research a service before proposing or adding it
Collect all of: (1) what it does and which existing service already covers it; (2) official image, tags, architectures, cadence, and that a prebuilt image exists (§9); (3) the **whole** config surface — file keys, CLI flags/subcommands, env vars, runtime parameters: meaning, allowed values, default, required, security/network/storage/resource impact; (4) container user/UID:GID, filesystem layout, writable paths, volumes, CPU/RAM; (5) ports, healthcheck endpoint, first-run bootstrap; (6) sidecars/companions (cache, DB, index, queue, auth/SSO, backups), optional vs effectively mandatory; (7) auth model, license/edition tiers, deployment constraints; (8) breaking changes, kernel/filesystem requirements, upstream caveats.
- Prefer the service's own docs and official Compose examples. **The catalogue is exhaustive; relevance is not a filter** — unused, paid-tier, single-host-implausible entries included, each with a status. **Unconfirmed means labelled, not deleted**: ✅ verified / ✗ unverified, named in the report; never drop an entry because a search came back empty (normalise escaped underscores, retry another pattern). Prove coverage mechanically: harvest `[A-Z][A-Z0-9_]{3,}` from every fetched page, expand brace groups, diff, report `N/N documented, 0 fabricated`.
- **Gate**: research → report → **wait for the user's go** → only then write Compose/`.env`. Exception, not a go: a request already scoped to editing existing content. Research never enters Compose/`.env`.

### 5.4 Currency: latest configuration only
- Verify upstream live every task — tags, releases, docs, at the moment of the task (§8). A fact from memory or an earlier turn is a guess with a date on it.
- Unknown ⇒ research, then configure. Never write a version, tag, flag, path, or default not confirmed this task; unconfirmable → ✗ in the report, never in the file.
- Newest **stable** release of the current stable major, then pin it in the gitignored `.env` (§5.5); never floating or pre-release unless asked.
- Currency spans the whole surface: names/existence, defaults, paths, healthcheck commands, flags, setup route. Removed/renamed/deprecated items are reported, never silently dropped.
- Re-verify before claiming currency in a reply and state the fetch date; otherwise say it is unverified. Never raise a major unasked — report breaking changes, migration, rollback, then wait. Findings that change a written config are raised first, applied after the go.

### 5.5 No versions or secrets in committed files
Real image tags, digests, and secret values live **only** in the gitignored `.env`; no committed file or reply states a running version, tag, digest, or secret value — committed text carries the key name and purpose. `.env.example` uses same-shape demo placeholders (`9.9.9`, `1.2.3-alpine`) plus a comment per key giving the format (`X.Y.Z`, `vX.Y.Z`, calver), never the real pin. Docs reference the pin only as "pinned via `${VAR}` in `.env`". Upstream's own facts stay (compatibility floors, tested matrices, `ES_VERSION=v7`-style values). The pin itself stays mandatory (§9).

## 6. Never start or stop without permission
Running state is the user's alone. Explicit permission **in the current conversation** is required for any `up`/`down`/`start`/`stop`/`restart`/`pause`/`unpause`/`kill`/`scale`/`pull`/`--watch`, any build, `run`, `exec` into a stopped container, any recreation (a config change lands only on the next authorized `up`), and anything long-lived/background (dev server, tunnel, proxy). No inference, no standing permission, never "just to check". If runtime verification is needed, state the exact service/command/why and wait.
- **Always allowed, read-only**: `compose config`, `compose ps`, `ps`, `logs`, `inspect`, `stats --no-stream`, `diff`, read-only commands inside running containers.

## 7. Databases and volumes are read-only
Read schemas, tables, dumps, logs, configs — that is all. Never without explicit current permission: any write/DDL/DML (`INSERT`/`UPDATE`/`DELETE`/`TRUNCATE`/`CREATE`/`ALTER`/`DROP`), migrations, seeding, an app bootstrap against a live DB; any file/permission change in a volume (`chown`/`chmod`, moves, pruning, editing config or credential files); state-changing commands in a running DB/app container (`redis-cli SET`, flushes, reindex); volume lifecycle (reset, restore, snapshot, `volume rm`, wiping a data dir, `down -v`); changing `.env` values a running database depends on. Needed? Ask exactly what, against which service, why — then wait. **Read means read**: no "harmless" temp tables, test rows, `VACUUM`, or test data anywhere.

## 8. Web access: Firecrawl REST, never MCP or native
All search/fetch/scrape/crawl/map/extract/convert goes through Firecrawl; never native web/browser tools. Firecrawl fails → report the error, never fall back.
- `POST https://api.firecrawl.dev/v2/<endpoint>`, `Authorization: Bearer $FIRECRAWL_API_KEY`, `Content-Type: application/json`. No MCP.
- **Markdown first**; `rawHtml` only when markdown loses bytes (truncation, machine-readable file) — say which case forced it, unescape the single wrapper element.
- **Output → `.firecrawl/<topic-or-service>/`**, one level: folder = the stack stem when serving one stack, else a lowercase topic slug picked once per batch; filename from the **URL** (`docs.docker.com__reference_compose_file.md`), extension = format, both formats kept.
- **Reuse before fetching** (`.firecrawl/` is a corpus); cached content satisfies §5.4 only when re-fetched this task.
- **Keys**: `FIRECRAWL_API_KEY_1…_N` in the gitignored root `.env` — count the `^FIRECRAWL_API_KEY_[0-9]+=` lines, never assume. Pick a live index at random at session start (gaps normal), say which, don't re-pick. On quota rejection (429/`RATE_LIMIT`) move to the next live index in sorted order, retry the same call, exhaust the pool before reporting failure — rotate only on rejection, never speculatively or in parallel. `_EXHAUSTED_<n>` is not pool. Re-export per shell call.

## 9. Prebuilt images only; never build
Configuration, not construction.
- `image:` only, `repo:tag`, tag from `.env`, newest stable when written (§5.4). Never `build:`, `context:`, `dockerfile:`, `args:`, or an inline Dockerfile — §2.2's order omits `build` because it never appears.
- No `Dockerfile` anywhere: never create, edit, point Compose at, or propose one.
- Never run a build: `docker build`, `compose build`, `--build`, `buildx`, `buildah`, or a wrapper — even if asked; report the need.
- No source substitutes: no `git clone`, `npm/pip install`, `go/cargo build`, `make`, `cmake`, hand-assembled base images.
- **No published prebuilt image = a gap, not a task**: report what's missing and the alternatives (official image, maintained community image, hosted SaaS); the operator decides.
- Validate: every service resolves a registry `image:`, no `build:`, nothing floating on `latest`/`main`.

## 10. `compose.yaml`, Compose Specification
Canonical `compose.yaml` only, one file per directory — a second name is a defect, not an override layer. Versionless: no top-level `version:`. CLI `docker compose` v2+, never `docker-compose` v1; check `"$DK" compose version` before a version-gated key.
- Short and long forms are mutually exclusive per key: `ports` (spec reference only — §4 forbids it), `volumes` (`type/source/target/read_only/bind`), `environment` (`KEY: value`), `depends_on` (`condition`/`restart`/`required`), `configs`/`secrets` (`source/target/uid/gid/mode`).
- **Interpolation is governed by §1.1**, not the spec: bare `${VAR}`/`${VAR:?}` only; `${VAR:-x}` substitutes a value the operator never set, `${VAR:?m}` is prose. `$$` escapes `$`; keys do not interpolate; anchors resolve before interpolation.
- Bytes `{amount}{unit}` (no `t`); durations combinable (`1m30s`). Quote booleans and numeric-looking strings. Healthcheck arrays start `NONE`/`CMD`/`CMD-SHELL` (a bare string is `CMD-SHELL`). Volume short syntax silently creates a missing host dir; long `bind.create_host_path: false` prevents it. `environment` overrides `env_file`. `depends_on` conditions are exactly `service_started`/`service_healthy`/`service_completed_successfully`. An `external: true` volume carries only `name`.

## Network TUN
`network/compose.yaml` is the base: kernel Tailscale (`TS_USERSPACE=false`), `NET_ADMIN`+`NET_RAW`, deliberately omitting the host-specific `/dev/net/tun`. `.env.local` sets `COMPOSE_FILE=compose.yaml:compose.macos.yaml` on macOS (`compose.lxc.yaml` on LXC); `sync-env` copies it into `network/.env` — exactly one override. CoreDNS and Traefik share the Tailscale netns (`network_mode: service:tailscale`), so neither has its own network or a published port; CoreDNS binds the Tailscale IP. Start or validate from `network/` only, after §6 permission.

## Shared environment
Root `.env.global`/`.env.local` are private maintenance sources; their `.example` files are templates. Run `./sync-env` from the repo root: it writes only global keys a stack references plus `<STACK>_`-prefixed local keys, then validates each stack. Run `./refresh-network-tailscale-ip` when the node address changes (rewrites `NETWORK_TAILSCALE_IP`, re-syncs, recreates the three consumers — §6 applies). Review output and validate configs before any start.
