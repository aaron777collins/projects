# model-relay

🔱 1 forks

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/model-relay)
- [Latest Release: v0.8.6](https://github.com/aaron777collins/model-relay/releases/tag/v0.8.6) (December 23, 2026)

## 📊 Project Details

- **Primary Language:** Rust
- **Languages Used:** Rust, JavaScript, HTML, CSS, Shell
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
passwords must be 8–256 printable ASCII characters. Anyone can also
self-signup via the dashboard's **Create account** tab or
`POST /api/signup` (name + password; email verification is not wired up
yet). The founding names (doug, aaron) are reserved for admins.

### 2b. Create API keys (optional)

Dashboard → **Keys & usage** → create a key per owner (up to 8 each). The
secret (`relay-…`) is shown exactly once; only its SHA-256 hash is stored.
API keys are the ONLY machine credential: owner passwords log into the
dashboard and never work as API or worker bearer tokens. Keys carry per-key
token usage tracking (prefill, generation, cached prefill), route with their
owner's priority, and are deleted (usage included) when revoked or when the
owner is deleted.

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
  --token "relay-<api key>" \
  --backend http://127.0.0.1:11434/v1 \
  --models llama3.2:3b
```

`--models` is optional: when omitted, models are auto-detected from the
backend's `/models` endpoint. The worker reconnects with exponential backoff
and re-advertises on every connect.

| Flag | Default | Purpose |
|---|---|---|
| `--server` | `wss://127.0.0.1:8395/worker` | Relay URL. `wss://` anywhere, or `ws://` for loopback. A root path is completed to `/worker` automatically. |
| `--owner` | — | Owner name this worker registers under (must match the key's owner). |
| `--token` | `$RELAY_OWNER_PASSWORD` | An API key (`relay-…`) — the only machine credential; owner passwords no longer work. |
| `--backend` | `http://127.0.0.1:11434/v1` | OpenAI-compatible base URL of the local model server. |
| `--name` | hostname | Friendly machine name on the dashboard. |
| `--slots` | `1` | Max concurrent jobs (1–8). |
| `--models` | auto-detect | Comma-separated model IDs to advertise. |
| `--context` | auto-detect | Declare context windows `NAME=SIZE` (e.g. `qwen4=1m`); overrides detection. |
| `--no-auto-update` | off | Disable self-update polling (`RELAY_WORKER_AUTOUPDATE=0` also disables it). See [Worker auto-update](#worker-auto-update). |
| `--update-interval-minutes` | `60` | Minutes between release-manifest checks (env `RELAY_WORKER_UPDATE_INTERVAL_MINUTES`). |

### 4. Call the API

Any OpenAI SDK works — point `base_url` at the relay and use an API key
(or guest token) as the Bearer credential. Owner passwords are dashboard-
login only and are never accepted here:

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
| `GET /api/worker-release` | none | Worker release manifest (auto-generated from the releases directory) |
| `GET /releases/{filename}` | none | Download a published worker binary listed in the manifest |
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

## Worker auto-update

`relay-worker` updates itself from the relay: no per-machine `scp` or manual
restart on Linux nodes.

### Publishing a new worker version (operator)

The relay scans its releases directory (`RELAY_RELEASES_DIR`, default
`data/releases`; production `/opt/llm-cloud/releases`) on demand and computes
each binary's SHA-256 automatically (cached by mtime+size). Publishing is one
file drop — no manifest editing, no relay restart:

```bash
# 1. Build the new worker (from the branch being deployed; version comes from Cargo.toml)
cargo build --release --bin relay-worker
# 2. Name it relay-worker-<version>-<os>-<arch> and copy it to the releases directory
scp target/release/relay-worker clawd@app.collinspainting.ca:/tmp/relay-worker-0.8.0-linux-x86_64
ssh clawd@app.collinspainting.ca \
  'sudo install -o llmcloud -g llmcloud -m 755 /tmp/relay-worker-0.8.0-linux-x86_64 \
     /opt/llm-cloud/releases/relay-worker-0.8.0-linux-x86_64'
# 3. Confirm the manifest advertises it (public endpoint)
curl -s https://openmytoken.com/api/worker-release | python3 -m json.tool
```

- **The filename is the manifest**: `relay-worker-<version>-<os>-<arch>`
  (append `.exe` for Windows). Platform key = Rust target `<os>-<arch>`:
  `linux-x86_64`, `windows-x86_64`, `macos-aarch64`, `linux-aarch64`. Other
  filenames in the directory are ignored.
- The highest semver per platform is that platform's target; `latest` is the
  highest across all platforms. Keep older builds on disk or delete them —
  workers only ever move forward.
- Manifest shape (`GET /api/worker-release`, public):
  `{"schema":1,"latest":"0.8.0","protocol":2,"targets":[{"platform":"linux-x86_64","version":"0.8.0","sha256":"<64 hex>","url":"/releases/relay-worker-0.8.0-linux-x86_64","notes":"","min_protocol":2}]}`.
  Binaries are served at `GET /releases/{filename}` (public; only files in the
  scanned release set are servable).

### How workers pick it up

- Each worker polls `{relay}/api/worker-release` once at startup and then every
  60 minutes (`--update-interval-minutes N` or env
  `RELAY_WORKER_UPDATE_INTERVAL_MINUTES`). The URL derives from `--server`:
  `wss://host/worker` → `https://host/api/worker-release` (plain `ws://`
  loopback → `http://`).
- A release is applied only when its version is **strictly newer** (numeric
  semver: `0.10.0 > 0.9.0`), matches the worker's platform, and its
  `min_protocol` is not above the worker's protocol.
- **Idle gate**: the update only starts when no job is in flight (a busy
  worker defers to the next check); the gate is re-checked after the download
  and before the swap.
- **Verify before anything else**: the binary streams over HTTPS into
  `<exe>.new` while hashing; SHA-256 is compared against the manifest. On a
  mismatch or download error the staged file is deleted, the running binary is
  never touched, the worker logs loudly (error level), and retries with
  exponential backoff (up to 16× the poll interval).
- **Swap + restart**: current binary → `<exe>.prev` (rollback copy), staged →
  `<exe>`, then on Linux/macOS the worker `exec()`s the new binary with its
  original argv (same PID). On **Windows** a running `.exe` cannot be replaced:
  the worker spawns the verified `<exe>.new` with the same argv and exits; the
  new process promotes itself into the canonical path at startup.
- The worker needs write access to the directory holding its binary; if the
  swap fails it logs the error and keeps running the current version.
- The worker sends its binary version in the `Register` frame (optional
  additive field; `protocol` stays 2, old workers/relays interoperate). The
  relay logs it and exposes it at `/api/status` → `workers[].version`; the
  dashboard shows it next to the worker name.

### Rollback

One machine (manual, using the `.prev` copy kept from the last update):

```bash
mv relay-worker relay-worker.broken && mv relay-worker.prev relay-worker && chmod +x relay-worker
# restart the worker (systemd / supervisor)
```

Auto-update is forward-only (monotonic): workers never downgrade on their own.
To revert the fleet, publish a **higher** version number built from the old
code (e.g. `0.8.1`).

### Opt-out and tuning

| Control | Effect |
|---|---|
| `--no-auto-update` flag | Disable self-update for this worker |
| `RELAY_WORKER_AUTOUPDATE=0` (`false`/`off`/`no` also accepted) | Same, via environment |
| `--update-interval-minutes N` / `RELAY_WORKER_UPDATE_INTERVAL_MINUTES=N` | Poll interval in minutes, default 60 |
| `RELAY_RELEASES_DIR` (relay side) | Releases directory, default `data/releases` |

Every check and update attempt is logged (`release check: up to date …`,
`downloading …`, `sha256 verified`, `swapped …`, `restarting …`) with its
result, so `journalctl -u <worker>` / the worker log tells the whole story.

## Security notes

- Workers **must** authenticate with an API key; a guest token can call the
  API but never register a worker. Owner passwords log into the dashboard
  only — they are never accepted as bearer credentials.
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

## Contribution ledger & access history (internal machinery)

> **Note (Dec 21 2026):** the user-facing model is **Earned Credits** +
> **Open Network Capacity** — see "Contribution & credit system" below. The
> ledger-level machinery described here (reserve lock, trial pool, internal
> allowance bounds) remains under the hood as one of the two stores behind the
> single **Earned Credits** number, and `surplus_expired`/`no_credits` are no
> longer emitted by the API (rejections carry `no_contribution_access`).

OpenMyToken turns idle compute into a credit system. Every completed
chat job earns **credits** for the machine's owner, weighted by speed against
a rolling 30-day network-wide speed average (the "bar"): a machine at exactly
the bar earns 1 credit per completion token; 2x the bar earns 2x; below the
10 tok/s floor it earns at the floor rate; above 3x the bar it's capped.
Machines serving a slower model earn more credits per token (model
normalization — see "Contribution & credit system").

### Internal ledger accounting

The contribution ledger is one of the two stores summed into **Earned
Credits** (`earned_credits()` = exchange balance + contribution spendable).
Its internal allowance machinery still runs, but it is not a separate
user-facing tier:

- **Freshness**: the internal draw rights decay after 3 days without
  contribution (`RELAY_SURPLUS_FRESHNESS_SECS`).
- **Dual-bound allowance**: `min(0.25 x 30d avg daily consumption,
  0.50 x 30d contribution / 30)` tokens.
- **Utilization bound**: the pool queue must be empty and busy slots below
  50% (`RELAY_SURPLUS_UTIL_THRESHOLD`).
- **Rate limits**: `RELAY_MAX_SURPLUS_DAILY` tokens per owner per day
  (default 50,000); `RELAY_MAX_SURPLUS_TPS` exposed for per-request
  enforcement (v2).
- Jobs served on this pool still earn credits for the serving contributor.

### Onboarding trial

New owners may claim a one-time trial grant (`RELAY_SURPLUS_TRIAL_CREDITS`,
default 500) funded from the network trial pool: 5% of the reserve slice
(`RELAY_RESERVE_TRIAL_SLICE`) of all earnings accrues there before per-owner
locking. The claim is permanent per owner name (anti-churn). Trial credits are
spendable grants, not reserve-locked, and count toward Earned Credits.

### Solvency invariants (the network never runs a deficit)

- **Micro**: 10% of every owner's earned credits is locked as a reserve
  (`RELAY_RESERVE_RATIO`), so owed tokens never exceed available capacity.
- **Macro**: network-wide internal allowance draws can never exceed the
  tokens actually generated (`surplus_drawn <= surplus_generated`); a draw
  that would breach the invariant is refused.

### Environment tunables

| Variable | Default | Meaning |
|---|---|---|
| `RELAY_RESERVE_RATIO` | 0.10 | fraction of earned credits locked as reserve |
| `RELAY_RESERVE_TRIAL_SLICE` | 0.05 | slice of reserve funding onboarding trials |
| `RELAY_SURPLUS_TRIAL_CREDITS` | 500 | one-time new-owner grant |
| `RELAY_SURPLUS_DEMAND_PCT` | 0.25 | demand-cap fraction of 30d avg consumption |
| `RELAY_SURPLUS_SUPPLY_PCT` | 0.50 | supply-cap fraction of 30d contribution |
| `RELAY_SURPLUS_FRESHNESS_SECS` | 259200 | 3-day contribution window |
| `RELAY_SURPLUS_UTIL_THRESHOLD` | 0.50 | max busy-slot fraction for internal allowance draws |
| `RELAY_MAX_SURPLUS_TPS` | 50 | per-owner token rate on internal allowance (v2 enforcement) |
| `RELAY_MAX_SURPLUS_DAILY` | 50000 | per-owner daily internal allowance cap |

## Contribution & credit system (Dec 18 2026; corrected Dec 19; Earned Credits Dec 21 2026)

The user-facing model has **one number** and **one idle-capacity concept**:

| Concept | What it represents | What it provides |
|---|---|---|
| **Earned Credits** | `exchange balance + contribution spendable` — one canonical number, permanent (never expires) | A spendable currency: guaranteed priority when the network is busy, and access to the whole network. Using the network spends them |
| **Open Network Capacity** (availability score) | Verified compute capacity offered over time (effective throughput × eligible time) over a rolling 7-day window | Access to capacity that is idle right now, shared by contribution potential — equal contribution potential → equal share |

**Earned Credits** collapse the two internal stores (exchange balance and
contribution spendable) into a single dashboard number via
`RelayCore::earned_credits(owner)`. There is no migration: both stores remain
the source of truth underneath, and their sum is the number the access gate,
the scheduler's priority classification, the dashboard JSON, and spend checks
all key off. Earned Credits are a currency — not a standing permission — and
are spent when the network is used (reserve on request, settle on completion).

All of a member's nodes, requests, and connections are aggregated — opening
additional connections never raises entitlement.

### Exchange accounting

When one member's node performs verified work for another:

- The provider's balance increases by the work's credit value; the
  requester's balance decreases by the same amount (zero-sum, busy or idle).
- Credit value uses the speed-bar valuation, normalized per model:
  `ratio = avg_speed(baseline model) / avg_speed(model)`, clamped
  `[0.25, 4.0]`, requiring at least 5 samples (`MIN_MODEL_SAMPLES`) in the
  trailing 30-day window. Serving a slower model earns more credits per token,
  so operators at par for their own model earn the same. The ratio is 1.0
  (no-op) until a second model serves jobs.
- Self-service work (your node serving your own requests) earns nothing.
- Each completed request is recorded exactly once (dedupe by lease id).

Earned Credits are **permanent**: both the supplied (+) and consumed (−)
sides accumulate in a permanent ledger and **never expire**. A balance is the
running total of supplies minus consumptions. The audit history of individual
exchanges is capped for storage, but pruning old audit entries never changes
a balance. Only the availability score rolls (recomputed continuously from
verified uptime and throughput; new members earn immediately, no 7-day wait).

Negative balances are allowed and are NOT a cash debt: they neither block
use of Open Network Capacity nor reduce the availability-score share. They
only mean "you have consumed more than you supplied so far." Supplying work
again increases the balance.

### Scheduling

- **Sole requester:** can use all otherwise-unused capacity, even with a
  negative balance.
- **Contention** (queued demand or capacity fully consumed): requesters are
  classified at admission time.
  - **Credit holder** = `earned_credits(owner) > 0`. The credit class claims
    capacity **first** — a credit holder is never queued behind a member
    without credits. Within the class, entitlement is proportional to earned
    balance (equal balances → equal shares); unused credit shares
    redistribute among active credit holders. Credit-vs-credit never
    preempts.
  - **General class** = everyone else. Gets `total capacity − credit claim` —
    i.e. idle capacity — split by the existing availability-score entitlement
    math, with unused shares redistributed. General-vs-general sharing is
    unchanged from Dec 19.
  - **Bumping (last resort):** if a credit holder's request would queue, no
    slot is free, and a candidate worker has in-flight general-class jobs,
    the **most recently started** general job on that worker is bumped; its
    caller receives a retryable `503 preempted` and the credit lease is
    granted. Guards: never preempt a credit-class job; never preempt a
    machine owner's own work; a job preempted once is never preempted again;
    one preemption per worker per 30 s (`PREEMPT_COOLDOWN_SECS`, env
    overridable); at most one preemption per arriving request.
  - Entitlements are not hard limits: an active requester can absorb unused
    shares other active requesters are not using — spare capacity is never
    left idle. Members who are not requesting hold no capacity. Extra
    connections never raise a share; all of a member's load is aggregated per
    member.
  - **Credit-paid requests:** each request holds a reservation of its
    estimated cost, settled on completion or released on failure, so balances
    can never be double-spent. The single `earned_credits()` accessor is the
    one number for gate, classification, dashboard, and spend checks.
- **Owner's own machines** are always free and exempt from all of the above;
  an owner can preemptively reclaim their own node from a borrower only when
  no other network slot can backfill.
- **Rebalancing delay:** shares are recomputed at request boundaries (lease
  start/drop). A new general requester is served as running requests complete;
  worst case wait is bounded by the per-request duration cap (300 s) or the
  output token limit, whichever comes first. A credit holder may bump a
  general job instead of waiting.

### Access gate

A member drawing on NETWORK capacity must currently have one of:

1. a verified contributing node online (within the disconnect grace
   period, `RELAY_DISCONNECT_GRACE_SECS`), or
2. `earned_credits > 0` (exchange balance + contribution credits spendable).

Otherwise the request is rejected with `no_contribution_access` (403).
Owners with their own capacity online are always exempt.

### Abuse monitoring (flagging only)

`src/abuse.rs` passively watches for reciprocal-traffic rings (mutual
exchange above a threshold), disposable-account churn, and replayed exchange
ids. Flags surface on the admin dashboard; nothing is auto-blocked.

### Migration notes

- The two ledgers (the exchange ledger and the contribution ledger —
  credits, reserve lock, onboarding trial, internal allowance machinery) both
  remain under the hood and are untouched. Nothing is moved or converted
  between them: the single user-facing number **Earned Credits** is the
  `earned_credits()` accessor = exchange balance + contribution spendable.
  The old per-store dashboard fields (including `legacy_spendable`) are gone
  from the owner view; the breakdown stays available for audit.
- New stores are created on first run: `data/exchange.json`,
  `data/availability.json`, `data/abuse.json`.

### Environment tunables

| Variable | Default | Meaning |
|---|---|---|
| `RELAY_AVAILABILITY_WINDOW_SECS` | 604800 | Availability-score rolling window (Open Network Capacity sharing, 7 days) |
| `RELAY_DISCONNECT_GRACE_SECS` | 300 | Grace before a disconnect stops earning |
| `PREEMPT_COOLDOWN_SECS` | 30 | Per-worker cooldown between credit bumps |

`RELAY_EXCHANGE_WINDOW_SECS` (formerly the 7-day exchange expiry) and
`RELAY_ALLOCATION_SPLIT` (formerly the fixed 50/50 pool split) were removed by
the Dec 19 2026 correction: earned credits are permanent and admission is
proportional with redistribution.

## Development

```bash
cargo test          # unit + end-to-end routing/priority tests
cargo clippy --all-targets
```

## License

MIT

