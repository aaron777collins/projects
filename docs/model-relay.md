# model-relay

🔱 1 forks

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/model-relay)
- [Latest Release: v0.7.0](https://github.com/aaron777collins/model-relay/releases/tag/v0.7.0) (December 14, 2026)

## 📊 Project Details

- **Primary Language:** Rust
- **Languages Used:** Rust, HTML, JavaScript, CSS
- **License:** None
- **Created:** December 09, 2026
- **Last Updated:** December 09, 2026

## 📝 About

# model-relay

An owner-prioritized relay that routes OpenAI-compatible chat requests to
outbound local model workers.

Run a small API on a server; attach GPUs around the world as workers; let
each owner get their own machines back first — with transparent preemption,
fast/slow pools, prefix-match prompt-cache routing, and a live dashboard.

> **Source repo:** [`github.com/Dougie777/model-relay`](https://github.com/Dougie777/model-relay) (fork of [aaron777collins/model-relay](https://github.com/aaron777collins/model-relay))
> — this README is the single source of truth. The live server embeds it:
> `GET /README.md` (and `/docs/HOW-TO-ADD-A-WORKER.md`,
> `/docs/HOW-TO-SETUP-A-SERVER.md`) serve the same files, so the dashboard
> login page and the docs never drift from GitHub.
>
> - [How to add a worker](docs/HOW-TO-ADD-A-WORKER.md) — attach a machine with a local model server to a running pool
> - [How to set up a server](docs/HOW-TO-SETUP-A-SERVER.md) — run your own `relayd` hub

```
                        ┌─────────────────────────────┐
   your code / apps     │        relayd (server)      │
   ── OpenAI API ─────► │  owner auth · scheduling    │
   Bearer <pw or key>     │  fast/slow · prefix match  │
                        │  cache · dashboard          │
                        └──────────▲──────────────────┘
                                   │ wss:// (workers dial out)
                 ┌─────────────────┼─────────────────┐
                 │                 │                 │
        ┌────────┴───────┐ ┌───────┴────────┐ ┌──────┴─────────┐
        │ relay-worker   │ │ relay-worker   │ │ relay-worker   │
        │ owner: aaron   │ │ owner: doug    │ │ owner: aaron   │
        └────────┬───────┘ └───────┬────────┘ └──────┬─────────┘
                 │                 │                 │
          Ollama / LM Studio / vLLM / llama-swap / any
          OpenAI-compatible backend on each machine
```

Workers connect **outbound** over WebSocket (TLS everywhere except plain
loopback), so machines behind NAT or firewalls need no ports forwarded.

## Features

- **Owner priority** — a request from an owner is served by that owner's own
  workers first; other owners' free machines are the fallback.
- **Preemption with re-issue** — when an owner needs a machine back, borrowed
  requests are cancelled; not-yet-started ones are transparently re-issued to
  another worker. Guests are preempted before other owners.
- **Fast / slow pools** — rank workers by measured speed; `fast` requests
  fall back to any free matching worker, `slow` requests prefer the
  leisurely ones.
- **Vision-aware routing** — the relay *discovers* vision support itself:
  for each worker model it sends a tiny 1x1-image chat completion through the
  worker's normal job channel to the backend's standard OpenAI endpoint. A
  2xx answer means vision-capable; anything else means text-only. Results are
  cached per worker+model, discovered in the background at worker connect (the
  dashboard never waits on probes), and refreshable from the dashboard: a
  **Rediscover vision** button re-probes everything, and each model's badge
  (vision / no vision / unknown) is clickable to re-probe that one model.
  Requests containing `image_url` content parts are routed only to workers
  whose model is *known* to support vision; unknown is never trusted.
  `/v1/models` reports `vision: true` when any connected worker serves the
  model. No vision-capable worker => clean `503 no_vision_worker`. Workers
  stay standard OpenAI backends — no special endpoints or protocol required
  (`--vision NAME` remains as a manual override only).
- **Speed measurement** — a synthetic benchmark on worker connect plus a
  rolling window of real tok/s samples from traffic.
- **Prefix-match routing (prompt-cache friendly)** — each worker keeps one
  bounded record of its last successful request (messages + the assistant
  reply it produced). Incoming requests are scored by the longest conversation
  prefix they share with each worker's record, counted from the first message
  and stopping at the first difference; the highest-scoring worker wins, so
  continuations land on the machine whose KV cache is already warm. Ties break
  least-recently-dispatched (never-used workers first); owner-first still
  applies. Records expire after 30 minutes and are cleared on any failure,
  cancellation, or disconnect — a worker is never trusted after an uncertain
  outcome. The full original request is always forwarded unchanged; nothing is
  injected from the record.
- **Auth that holds up** — PBKDF2-hashed owner passwords, constant-time
  comparisons, optional shared guest token, session-cookie dashboard.
- **Streaming first-class** — SSE chunks are proxied end to end; token usage
  is counted from stream deltas or `usage` for stats.
- **Hardened by default** — binds loopback (put TLS in front), embedded
  dashboard, no prompt or response storage, request-size and rate limits.

## Quick start

> Running your own inference node behind this relay? See
> [`docs/STRATA-NODE-SETUP-GUIDE.md`](docs/STRATA-NODE-SETUP-GUIDE.md)
> for the full Strata node setup (model download, tuned serve flags,
> benchmarks, and worker-attachment checklist).

### 1. Run the server

```bash
cargo build --release
cp .env.example .env        # then fill in real secrets
./target/release/relayd
```

Required environment (see `.env.example`):

| Variable |Purpose|
|---|---|
| `RELAY_DASHBOARD_PASSWORD` | **Required.** Dashboard/admin password (min 8 chars). Generate: `openssl rand -base64 24` |
| `RELAY_API_TOKEN` | Optional shared guest bearer token. Blank disables guest access. |
| `RELAY_OWNERS_FILE` | Where the owner registry lives (default `data/owners.json`). |
| `RELAY_KEYS_FILE` | Where the API key registry lives (default `data/keys.json`). |
| `RELAY_USAGE_FILE` | Where per-key token usage stats live (default `data/usage.json`). |
| `RELAY_BIND` | Bind address (default `127.0.0.1:8395` — keep it loopback and proxy TLS). |
| `RUST_LOG` | Log filter (default `info,relay=debug`). |

### 2. Create owners

Open the dashboard (`http://127.0.0.1:8395/`), sign in with the dashboard
password, and add owners — or via the API:

```bash
curl -c cookies -X POST http://127.0.0.1:8395/api/login \
     -H 'Content-Type: application/json' -d '{"password":"<dashboard password>"}'
curl -b cookies -X POST http://127.0.0.1:8395/api/owners \
     -H 'Content-Type: application/json' -d '{"name":"aaron","password":"<strong owner password>"}'
```

Owners can be listed in the dashboard, deleted, or have passwords reset
(`DELETE /api/owners/{name}`, `POST /api/owners/{name}/password`). Owner
passwords must be 8–256 printable ASCII characters.

### 2b. Create API keys (optional)

Dashboard → **Keys & usage** → create a key per owner (up to 8 each). The
secret (`relay-…`) is shown exactly once; only its SHA-256 hash is stored.
A key works everywhere an owner password works — API calls (with per-key
token usage tracking: prefill, generation, cached prefill) and worker
registration. Keys route with their owner's priority and are deleted (usage
included) when the key is revoked or the owner is deleted.

### 3. Attach a worker

Full walkthrough (binary downloads, checksums, flags, persistence, tier context):
[docs/HOW-TO-ADD-A-WORKER.md](docs/HOW-TO-ADD-A-WORKER.md).

On any machine with a local OpenAI-compatible model server (Ollama,
LM Studio, vLLM, llama-swap, ...):

> **Setting up a GPU node running Qwen4-35B-A3B via Strata?** Follow
> [`docs/STRATA-NODE-SETUP-GUIDE.md`](docs/STRATA-NODE-SETUP-GUIDE.md) —
> SSD-vs-HDD placement, tuned flags (`--kv k8v4`, MTP, 256k context),
> benchmarking, troubleshooting, and a pre-flight checklist for this relay.

```bash
relay-worker \
  --server wss://relay.example.com \
  --owner aaron \
  --token "<owner password>" \
  --backend http://127.0.0.1:11434/v1 \
  --models llama3.2:3b
```

`--models` is optional: when omitted, models are auto-detected from the
backend's `/models` endpoint. The worker reconnects with exponential backoff
and re-advertises on every connect.

| Flag | Default | Purpose |
|---|---|---|
| `--server` | `wss://127.0.0.1:8395/worker` | Relay URL. `wss://` anywhere, or `ws://` for loopback. A root path is completed to `/worker` automatically. |
| `--owner` | — | Owner name this worker registers under (must match the token). |
| `--token` | `$RELAY_OWNER_PASSWORD` | Owner password or API key. |
| `--backend` | `http://127.0.0.1:11434/v1` | OpenAI-compatible base URL of the local model server. |
| `--name` | hostname | Friendly machine name on the dashboard. |
| `--slots` | `1` | Max concurrent jobs (1–8). |
| `--models` | auto-detect | Comma-separated model IDs to advertise. |
| `--context` | auto-detect | Declare context windows `NAME=SIZE` (e.g. `qwen4=1m`); overrides detection. |

### 4. Call the API

Any OpenAI SDK works — point `base_url` at the relay and use an API key, an
owner password (or guest token) as the Bearer credential:

```bash
curl https://relay.example.com/v1/chat/completions \
  -H "Authorization: Bearer relay-<key>" \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:3b","messages":[{"role":"user","content":"Hi"}]}'
```

#### Route tokens

Optionally prefix the path with up to two tokens, in any order — bodies stay
standard OpenAI:

| Token | Meaning |
|---|---|
| `fast` | prefer the fastest eligible workers (the default) |
| `slow` | prefer the slowest eligible workers |
| `256k`, `1m`, … | context floor: only workers advertising at least that context for the model |

```text
POST /256k/v1/chat/completions       fastest worker with >=256k (262144) context
POST /slow/1m/v1/chat/completions    slowest worker with >=1M context
GET  /256k/v1/models                 models that meet the floor (min_context metadata)
```

Workers detect their context automatically (llama.cpp `/props`, Ollama
`/api/show`) or declare it with `--context NAME=256k` (`k`/`m` are binary).
A tier route answers 503 when no connected worker meets the floor — it never
silently under-serves. The `x-relay-preference` header still overrides the
`fast`/`slow` token; unknown or >2 tokens are 404.

## Endpoints

| Route | Auth | Purpose |
|---|---|---|
| `POST /v1/chat/completions` | owner or guest | Chat completions (streaming and non-streaming), fastest-first |
| `POST /fast/v1/chat/completions` | owner or guest | Same, explicitly preferring fast workers |
| `POST /slow/v1/chat/completions` | owner or guest | Same, preferring slow/leisurely workers |
| `GET /v1/models` | owner or guest | Models currently advertised by connected workers |
| `GET /worker` | owner | WebSocket endpoint workers dial into |
| `GET /healthz` | none | Liveness probe |
| `GET /` + `/static/*` | none (login page) | Embedded dashboard |
| `POST /api/login` / `POST /api/logout` | — | Dashboard session |
| `GET /api/status` | dashboard session | Workers, speeds, counters, recent activity, owners |
| `POST /api/owners`, `DELETE /api/owners/{name}`, `POST /api/owners/{name}/password` | dashboard session | Owner management |
| `POST /api/keys`, `DELETE /api/keys/{key_id}` | dashboard session | API key creation (secret shown once) and revocation |

Optional request headers:

- `x-relay-preference: fastest|slowest` — override pool preference.

Vision routing is automatic: any message whose `content` is an array containing
an `image_url` part marks the request as needing a vision-capable worker. The
relay inspects message structure only to classify it (same posture as cache-key
derivation) — content is never stored.
- `x-relay-cache-key: <string>` — optional client identifier. Routing no
  longer depends on it (prefix-match scoring handles affinity), but when
  present — or when the relay derives one from the conversation's first
  non-system message (SHA-256, system prompts skipped) — it labels requests
  with a stable dashboard client number. The hash is kept only as that label;
  no conversation content is stored.

## Security notes

- Workers **must** authenticate with an owner password or API key; a guest
  token can call the API but never register a worker.
- The worker CLI refuses non-TLS (`ws://`) connections except to loopback.
- Worker connections carry WebSocket ping/pong keepalive (25s interval; a
  silent connection is dropped after 75s and reconnected).
- Owner passwords are stored as PBKDF2 hashes; API keys are stored as
  SHA-256 hashes and their plaintext is never recoverable — it is shown only
  at creation. All secret comparisons are constant-time.
- In production, terminate TLS at your reverse proxy and bind `relayd` to
  loopback only (the bundled systemd unit does exactly this, hardened, as a
  dedicated unprivileged user).
- The relay keeps prompts and responses in memory only for the duration of a
  request, with one bounded exception: each worker holds a single prefix-match
  record (its last successful request's messages plus the assistant reply) so
  continuations can be routed to the warm machine. Records are scoped to one
  caller+model, expire after 30 minutes, are cleared on failure/cancel/
  disconnect, and are never logged or shown in the dashboard. Cache-key
  derivation reads message content to hash it, but only the SHA-256 result is
  kept (as a client label); the content itself is discarded.
- Never commit `.env` or the owners file — `.gitignore` covers both.

## Deploy on systemd

Full walkthrough (env vars, systemd unit, owners/keys, ops notes, peer-to-peer direction):
[docs/HOW-TO-SETUP-A-SERVER.md](docs/HOW-TO-SETUP-A-SERVER.md).

`deploy/model-relay.service` runs `relayd` as a dedicated unprivileged user
(`llmcloud`, no login shell, no sudo) with sandboxing (`ProtectSystem`,
`PrivateTmp`, `ProtectHome`, ...), reading secrets from an env file that is
never committed:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin llmcloud
sudo mkdir -p /opt/llm-cloud/{target/release,data}
sudo install -m 755 -o llmcloud -g llmcloud target/release/relayd /opt/llm-cloud/target/release/relayd
sudo cp .env.example /opt/llm-cloud/.env   # then fill in real secrets
sudo chown llmcloud:llmcloud /opt/llm-cloud/.env && sudo chmod 600 /opt/llm-cloud/.env
sudo chown -R llmcloud:llmcloud /opt/llm-cloud/data
sudo install -m 644 deploy/model-relay.service /etc/systemd/system/model-relay.service
sudo systemctl daemon-reload && sudo systemctl enable --now model-relay
```

Adjust paths/user to your box. Put nginx or Caddy in front for TLS and a
real domain.

## Token contribution ledger & surplus access

OpenMyToken turns idle compute into a bankable credit system. Every completed
chat job earns **credits** for the machine's owner, weighted by speed against
a rolling 30-day network-wide speed average (the "bar"): a machine at exactly
the bar earns 1 credit per completion token; 2x the bar earns 2x; below the
10 tok/s floor it earns at the floor rate; above 3x the bar it's capped.

### The three access tiers

1. **Credits > 0** — normal access, owner priority, standard preemption order.
2. **Credits = 0, surplus-eligible** — throttled access to genuinely-idle
   capacity, gated on:
   - **Freshness**: the owner contributed tokens within the last 3 days
     (`RELAY_SURPLUS_FRESHNESS_SECS`). Dormant owners lose withdrawal rights.
   - **Dual-bound allowance**: `min(0.25 x 30d avg daily consumption,
     0.50 x 30d contribution / 30)` tokens. Neither stale demand nor pure
     contribution alone unlocks extraction; stop contributing and the
     allowance decays to zero within ~30 days.
   - **Utilization gate**: the pool queue must be empty and busy slots below
     50% (`RELAY_SURPLUS_UTIL_THRESHOLD`). Surplus is measured idle capacity,
     not vibes.
   - **Rate limits**: `RELAY_MAX_SURPLUS_DAILY` tokens per owner per day
     (default 50,000); `RELAY_MAX_SURPLUS_TPS` exposed for per-request
     enforcement (v2).
   - Surplus jobs still earn credits for the serving contributor.
3. **Otherwise** — clean rejection with a distinct code: `surplus_expired`
   (freshness), `no_credits` (no allowance yet), `surplus_unavailable`
   (network busy / capacity exhausted), `surplus_daily_cap` (429).

### Onboarding trial

New owners may claim a one-time trial grant (`RELAY_SURPLUS_TRIAL_CREDITS`,
default 500) funded from the network trial pool: 5% of the reserve slice
(`RELAY_RESERVE_TRIAL_SLICE`) of all earnings accrues there before per-owner
locking. The claim is permanent per owner name (anti-churn). Trial credits are
spendable grants, not reserve-locked.

### Solvency invariants (the network never runs a deficit)

- **Micro**: 15% of every owner's earned credits is locked as a reserve
  (`RELAY_RESERVE_RATIO`), so owed tokens never exceed available capacity.
- **Macro**: network-wide surplus draws can never exceed surplus tokens
  actually generated (`surplus_drawn <= surplus_generated`); a draw that would
  breach the invariant is refused.

### Environment tunables

| Variable | Default | Meaning |
|---|---|---|
| `RELAY_RESERVE_RATIO` | 0.15 | fraction of earned credits locked as reserve |
| `RELAY_RESERVE_TRIAL_SLICE` | 0.05 | slice of reserve funding onboarding trials |
| `RELAY_SURPLUS_TRIAL_CREDITS` | 500 | one-time new-owner grant |
| `RELAY_SURPLUS_DEMAND_PCT` | 0.25 | demand-cap fraction of 30d avg consumption |
| `RELAY_SURPLUS_SUPPLY_PCT` | 0.50 | supply-cap fraction of 30d contribution |
| `RELAY_SURPLUS_FRESHNESS_SECS` | 259200 | 3-day contribution window |
| `RELAY_SURPLUS_UTIL_THRESHOLD` | 0.50 | max busy-slot fraction for surplus draws |
| `RELAY_MAX_SURPLUS_TPS` | 50 | per-owner token rate on surplus (v2 enforcement) |
| `RELAY_MAX_SURPLUS_DAILY` | 50000 | per-owner daily surplus cap |

## Development

```bash
cargo test          # unit + end-to-end routing/priority tests
cargo clippy --all-targets
```

## License

MIT

