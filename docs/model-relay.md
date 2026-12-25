# model-relay

🔱 1 forks

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/model-relay)
- [Latest Release: v0.8.7](https://github.com/aaron777collins/model-relay/releases/tag/v0.8.7) (December 24, 2026)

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

> **Live network:** [openmytoken.com](https://openmytoken.com) — an open
> network for sharing AI compute built on this software.
>
> **Source repo:** [`github.com/Dougie777/model-relay`](https://github.com/Dougie777/model-relay)
> (fork of [aaron777collins/model-relay](https://github.com/aaron777collins/model-relay)).
> The live server embeds this README: `GET /README.md` serves the same file,
> so the docs never drift from GitHub.

## Share a machine (worker setup)

Want to plug a computer into an existing network like
[openmytoken.com](https://openmytoken.com)? Three steps:

1. **Download the worker** — <https://openmytoken.com/download> has
   one-click buttons for Windows, Linux, and macOS (Apple Silicon), straight
   from the website, checksums published.
2. **Run one command** — on any machine with a local OpenAI-compatible model
   server (Ollama, LM Studio, vLLM, llama-swap, ...):

   ```bash
   ./relay-worker \
     --server wss://openmytoken.com/worker \
     --owner yourname \
     --token "relay-<api key from the dashboard>" \
     --backend http://127.0.0.1:11434/v1
   ```

   (`.exe` + PowerShell backticks on Windows — full walkthrough with both,
   flags, auto-detection, and service install:
   [docs/HOW-TO-ADD-A-WORKER.md](docs/HOW-TO-ADD-A-WORKER.md).)
3. **Done.** The worker dials out over `wss://` — no port forwarding, NAT is
   fine — models are auto-detected, and it keeps itself updated
   automatically.

```
                        ┌─────────────────────────────┐
   your code / apps     │        relayd (server)      │
   ── OpenAI API ─────► │  owner auth · scheduling    │
   Bearer <api key>     │  fast/slow · prefix match   │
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

### Build the worker locally

Same binary, from source — cross-platform (Linux, Windows, macOS; build on
the platform you run, or cross-compile with
`cargo build --release --target <triple>`; from a Mac to x86_64 Linux, run
`deploy/cross/build-linux-x86_64.sh`, which needs zig):

```bash
git clone https://github.com/Dougie777/model-relay
cd model-relay
cargo build --release --bin relay-worker     # Rust 1.89+, edition 2024
# binary: target/release/relay-worker
```

## Run your own server

```bash
cargo build --release
cp .env.example .env        # set RELAY_DASHBOARD_PASSWORD at minimum
./target/release/relayd     # reads ./.env; data goes to ./data
```

relayd reads `.env` from the directory it runs in. A variable already set in
the environment wins over the file.

Opens an embedded dashboard on `http://127.0.0.1:8395/`. Full walkthrough —
env vars, hardened systemd unit, TLS reverse proxy, owners and keys:
[docs/HOW-TO-SETUP-A-SERVER.md](docs/HOW-TO-SETUP-A-SERVER.md).

## Call the API

Any OpenAI SDK works — point `base_url` at the relay and use an API key
(`relay-…`) as the Bearer credential:

```bash
curl https://openmytoken.com/v1/chat/completions \
  -H "Authorization: Bearer relay-<key>" \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:3b","messages":[{"role":"user","content":"Hi"}]}'
```

Optional path prefixes (combine, any order, at most two): `/fast/` prefer the
fastest workers, `/slow/` prefer the leisurely ones, and a context floor like
`/256k/` or `/1m/` only routes to workers advertising at least that context.
The `x-relay-preference` header (`fast` or `slow`; `fastest` and `slowest`
also work) overrides the `/fast/` or `/slow/` prefix.

## Features

- **Owner priority** — a request from an owner is served by that owner's own
  workers first; other owners' free machines are the fallback.
- **Preemption with re-issue** — when an owner needs a machine back, borrowed
  requests are cancelled; not-yet-started ones are transparently re-issued to
  another worker. Guests are preempted before other owners.
- **Fast / slow pools** — rank workers by measured speed; `fast` requests
  fall back to any free matching worker, `slow` requests prefer the
  leisurely ones.
- **Vision-aware routing** — the relay discovers vision support itself by
  probing each worker model with a tiny 1x1-image completion; requests with
  `image_url` parts only route to workers known to support vision.
- **Speed measurement** — a synthetic benchmark on worker connect plus a
  rolling window of real tok/s samples from traffic.
- **Prefix-match routing (prompt-cache friendly)** — continuations land on
  the machine whose KV cache is already warm: the longest shared conversation
  prefix wins. The full original request is always forwarded unchanged.
- **Auth that holds up** — PBKDF2-hashed owner passwords, constant-time
  comparisons, optional shared guest token, session-cookie dashboard.
- **Streaming first-class** — SSE chunks are proxied end to end; token usage
  is counted from stream deltas or `usage` for stats.
- **Hardened by default** — binds loopback (put TLS in front), embedded
  dashboard, no prompt or response storage, request-size and rate limits.

## Documentation

- [How to add a worker](docs/HOW-TO-ADD-A-WORKER.md) — attach a machine to a
  running pool (downloads, flags, service install, troubleshooting)
- [How to set up a server](docs/HOW-TO-SETUP-A-SERVER.md) — run your own
  `relayd` hub
- [Strata node setup guide](docs/STRATA-NODE-SETUP-GUIDE.md) — GPU node
  running Qwen4-35B-A3B: tuned serve flags, benchmarks, pre-flight checklist
- [How tokens are earned & exchanged](docs/HOW-TOKENS-ARE-EARNED-AND-EXCHANGED.md)
  — the network's credit model in plain terms
- [Agent onboarding](docs/AGENT-ONBOARDING.md) — let an AI agent set up your
  account and register your machine
- [Advanced reference](docs/ADVANCED.md) — full endpoint table, worker
  self-update mechanics and release publishing, security notes, systemd
  deployment, and the contribution/credit system internals

## Development

```bash
cargo test          # unit + end-to-end routing/priority tests
cargo clippy --all-targets
```

CI (`.github/workflows/ci.yml`) runs the build with rustc warnings denied,
the full test suite and a `node --check` of the dashboard script on Linux and
macOS, plus the library tests five times at 64 threads to catch races. Clippy
is reported there but does not fail the run yet.

## License

MIT

