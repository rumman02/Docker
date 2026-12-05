# Compose stacks

Docker Compose stacks for the **test** Docker host. Nothing is published to the
host: clients reach services through Cloudflare Tunnel → Traefik → the stack's
container network, so every URL is `https://<service>.<BASE_DOMAIN>` with a
wildcard certificate. `AGENTS.md` is the authoritative rulebook for how the
files in this repo are written; this README covers what exists and how to bring
it up.

## Stacks

| Directory | Purpose | Services |
|---|---|---|
| `net_anchor/` | Owns every shared Docker network (declares them `bridge`, everyone else joins `external: true`) | `net_anchor` |
| `network/` | Edge: Tailscale sidecar, Traefik, CoreDNS, socket proxy, cloudflared | `network_tailscale`, `network_traefik`, `network_coredns`, `network_socket_proxy`, `network_cloudflared` |
| `database/` | Shared PostgreSQL + Redis for every app stack | `database_postgres`, `database_redis` |
| `n8n/` | n8n + task runner | `n8n`, `n8n_runner` |
| `omniroute/` | LLM gateway | `omniroute` |
| `openwa/` | WhatsApp API | `openwa` |
| `browseforge/` | Headless browser service + VNC | `browseforge` |

Startup order on a cold host and its verification commands: `BRINGUP.md`.
Traefik, CoreDNS and cloudflared share the Tailscale container's network
namespace, so they have no network of their own and no published ports.

## Secrets and environment

Three layers, all local and all required:

| File | Scope | Notes |
|---|---|---|
| `.env.global` | `BASE_DOMAIN`, `TZ` | Copied from `.env.global.example`; propagated by `sync-env` |
| `.env.local` | Host-specific: Tailscale/Cloudflare credentials, host socket path, `COMPOSE_FILE` | Copied from `.env.local.example`; propagated by `sync-env` |
| `<stack>/.env` | Everything that stack consumes | Written by `sync-env` / maintained by hand; each stack also keeps a `<stack>/.env.example` template |

`./sync-env` copies only the global and `<STACK>_`-prefixed keys a stack
actually references into that stack's `.env`, then validates every stack with
`docker compose config -q`. Review its output before starting anything.

Two more files hold live secrets and are gitignored, so a fresh clone cannot
start `database/` without creating them:

- `database/postgres/.env.services` — see `.env.services.example`
- `database/redis/users.acl` — see `users.acl.example`

## Adding a database for a new stack

PostgreSQL provisions app databases on first init from `POSTGRES_SERVICES` in
`database/postgres/.env.services`, via `postgres/initdb.d/10-apps.sh`:

1. Add the stack name (lowercase `a-z0-9_`) to `POSTGRES_SERVICES`.
2. Add `POSTGRES_<SVC>_PASSWORD` to the same file (`openssl rand -hex 32`).
3. For several databases under one login, use `<svc>+<db2>,<db3>`.

Each entry creates database `<svc>` owned by the `NOLOGIN` role `<svc>_role`,
plus login role `<svc>_user` holding that password. The script only runs against
an empty data directory; on an existing cluster, create the role and database by
hand with the same names.

Redis authorisation lives in `database/redis/users.acl`. `default` is off;
`admin` is the operator account, `healthcheck` is used by the container
healthcheck, and each app gets its own user (`omniroute`, `openwa`, …). Add a
user before pointing a new service at Redis.

## Tailnet

`network_tailscale` provides the host's tailnet presence and is the only
container with `NET_ADMIN`/`NET_RAW`. `network/compose.yaml` is the base;
`compose.macos.yaml` and `compose.lxc.yaml` add the TUN device for that host
type and are selected by `COMPOSE_FILE` in `.env.local`.

The Tailscale IP is stored as `NETWORK_TAILSCALE_IP` and is what CoreDNS binds
to and what the socket-proxy allowlist and `tailnet-only` Traefik middleware are
written against. When the node gets a new address, run
`./refresh-network-tailscale-ip`: it re-reads `tailscale ip -4`, rewrites the
value atomically, re-runs `sync-env`, and recreates the three containers that
consume it.

## MCP clients

Each app stack ships a `.mcp.json.example` for MCP-capable clients. Copy it to
`.mcp.json` (gitignored), replace `<BASE_DOMAIN>`, and paste that stack's API
key into the `Authorization` header.
