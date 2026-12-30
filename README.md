# cofiswarm-infer-ollama

Go sidecar that reports whether a local [Ollama](https://ollama.com) server is reachable, over HTTP or the Cofiswarm NATS observer bus. It does not run Ollama or proxy inference traffic.

**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).** Author: Bret Kuhne, Coficube LLC.

## What it does

`cofiswarm-infer-ollama` is a small metadata process that fronts an already-running Ollama server:

- **HTTP mode (default):** serves process liveness at `GET /healthz` and engine status at `GET /v1/info`.
- **Bus mode (`-bus`):** announces as `infer-ollama` on the observer bus and answers `swarm.observer.infer.ollama.health` and `swarm.observer.infer.ollama.info`.
- **Availability check:** `.info` / `/v1/info` call `GET {ollama}/v1/models` (3s timeout). Process health stays `ok` even when Ollama is down; `available` reflects the real check.
- **Optional HTTP presence:** if `COFISWARM_BRIDGE_URL` is set in HTTP mode, the process announces online/offline via the zmq-bridge carrier (no-op when unset).

## How it fits in Cofiswarm

This repo is a self-supporting Go module of the larger Cofiswarm application: the desktop/stack expects an `infer-ollama` component that can appear in the observer roster and answer the shared `.infer.ollama.*` capability subjects (or the equivalent HTTP endpoints). It depends on [`cofiswarm-observer-sdk`](https://github.com/keepdevops/cofiswarm-observer-sdk) for bus presence and service wiring.

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- A reachable Ollama (or OpenAI-compatible) server for `available: true` — not required just to start the sidecar
- For `-bus`: a NATS server (default `nats://127.0.0.1:4222`)

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-infer-ollama.git
cd cofiswarm-infer-ollama
go build -o cofiswarm-infer-ollama ./cmd/cofiswarm-infer-ollama
# or:
go install ./cmd/cofiswarm-infer-ollama
```

Tests:

```bash
go test ./...
make test   # asserts the XDG-shaped sandbox under test/standalone/
```

## Usage

HTTP mode requires `-listen` or `COFISWARM_INFER_LISTEN` (there is no default port):

```bash
./cofiswarm-infer-ollama -listen :19089
curl -sS http://127.0.0.1:19089/healthz
# ok
curl -sS http://127.0.0.1:19089/v1/info
# {"schema_version":"1.0.0","ok":true,"engine":"ollama","server":"http://127.0.0.1:11434","available":false,"error":"..."} 
```

When Ollama answers `GET /v1/models`, `available` becomes `true` and `error` is omitted.

Bus mode (NATS must already be listening):

```bash
./cofiswarm-infer-ollama -bus -nats nats://127.0.0.1:4222
# request body must be valid JSON (e.g. {}); an empty payload is rejected as invalid json
```

Flags:

| Flag | Default | Meaning |
|------|---------|---------|
| `-listen` | `$COFISWARM_INFER_LISTEN` | HTTP listen address; required in HTTP mode |
| `-bus` | `false` | Use NATS observer bus instead of HTTP |
| `-nats` | `nats://127.0.0.1:4222` | NATS URL for bus mode |

SIGINT/SIGTERM shut down cleanly (HTTP graceful drain; bus goodbye so presence flips offline).

## Configuration

The binary reads **no config files**. Environment variables:

| Variable | Role |
|----------|------|
| `COFISWARM_INFER_LISTEN` | HTTP listen address if `-listen` is omitted |
| `COFISWARM_OLLAMA_SERVER_URL` | Ollama base URL (wins over port); trailing `/` stripped |
| `COFISWARM_INFER_PORT` | Port for `http://127.0.0.1:<port>` when `COFISWARM_OLLAMA_SERVER_URL` is unset (default `11434`) |
| `COFISWARM_BRIDGE_URL` | Optional zmq-bridge base for HTTP-mode presence; blank disables it |

`test/scripts/env.sh` points XDG dirs at `test/standalone/` for layout tests. The sidecar itself does not resolve those paths.

## Status / limitations

- **Metadata only.** Does not proxy model traffic, pull models, or manage the Ollama process.
- **HTTP surface is two endpoints** (`/healthz`, `/v1/info`); nothing else is registered.
- **Bus requests need a JSON body.** The observer SDK rejects non-JSON payloads before the handlers run.
- **Bus mode needs a live NATS server**; without one, startup fails with a connection error.
- **`internal/engine` has no package-local tests**; coverage is via `internal/bus` tests against a mock `/v1/models` server.
- Layout under `test/standalone/` is a sandbox skeleton for `make test`, not runtime state used by the binary.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
