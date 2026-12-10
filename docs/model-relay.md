# model-relay

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/model-relay)
- [Latest Release: v0.3.0 — API keys, usage tracking, context-tier route tokens](https://github.com/aaron777collins/model-relay/releases/tag/v0.3.0) (December 09, 2026)

## 📊 Project Details

- **Primary Language:** Rust
- **Languages Used:** Rust, JavaScript, HTML, CSS
- **License:** None
- **Created:** December 09, 2026
- **Last Updated:** December 09, 2026

## 📝 About

# model-relay

An owner-prioritized relay that routes OpenAI-compatible chat requests to
outbound local model workers.

Run a small API on a server; attach GPUs around the world as workers; let
each owner get their own machines back first — with transparent preemption,
fast/slow pools, session-sticky prompt caching, and a live dashboard.

```
                        ┌─────────────────────────────┐
   your code / apps     │        relayd (server)      │
   ── OpenAI API ─────► │  owner auth · scheduling    │
   Bearer <pw or key>     │  fast/slow pools · sticky   │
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
- **Speed measurement** — a synthetic benchmark on worker connect plus a
  rolling window of real tok/s samples from traffic.
- **Prompt-cache friendly** — send `x-relay-cache-key` and the session stays
  sticky to the worker that already holds the KV cache (LRU, 512 keys).
- **Auth that holds up** — PBKDF2-hashed owner passwords, constant-time
  comparisons, optional shared guest token, session-cookie dashboard.
- **Streaming first-class** — SSE chunks are proxied end to end; token usage
  is counted from stream deltas or `usage` for stats.
- **Hardened by default** — binds loopback (put TLS in front), embedded
  dashboard, no prompt or response storage, request-size and rate limits.

## Quick start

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

On any machine with a local OpenAI-compatible model server (Ollama,
LM Studio, vLLM, llama-swap, ...):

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
- `x-relay-cache-key: <string>` — pin this conversation to the worker that
  served it before (prompt-cache affinity).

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
  request; the dashboard shows metadata (model, worker, status, duration),
  never content.
- Never commit `.env` or the owners file — `.gitignore` covers both.

## Deploy on systemd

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

## Development

```bash
cargo test          # unit + end-to-end routing/priority tests
cargo clippy --all-targets
```

## License

MIT

