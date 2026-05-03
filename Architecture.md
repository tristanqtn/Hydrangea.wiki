# Architecture

This page covers the internal design of Hydrangea C2: how the three components communicate, how authentication is enforced, how requests and results flow, and how storage is handled.

---

## Components

### Server

The server is an `asyncio`-based TCP server (`server/server.py`). It is the central relay — it never originates orders on its own; it only routes what the controller sends.

**Port model.** The server listens on two distinct port types that are strictly separated:

- **Admin port** (`--admin-port`) — accepts controller connections only. Any frame arriving here that is not an `ADMIN` type is rejected with `wrong_port`. Authentication is validated against `--admin-token`.
- **Agent ports** (`--ports`) — accept agent connections only. Any frame arriving here that is not a `REGISTER` type is rejected with `wrong_port`. Authentication is validated against the configured set of agent tokens.

Both violations are logged. This separation means a misconfigured agent connecting to the admin port, or a controller connecting to an agent port, fails immediately and visibly.

**Session lifecycle.** When an agent connects on an agent port, the server creates a `ClientSession` object that holds:
- The agent's `client_id`, writer socket, originating port, and peer address
- A `user` and `hostname` field populated automatically via an async `SESSION_INFO` request fired 500 ms after registration
- A bounded order queue (`asyncio.Queue`, max 256 entries) drained by a dedicated `_pump_orders` task
- A `last_seen` timestamp updated on every received frame

**Request correlation.** For commands that require a direct result (`exec`, `list`, `session`, `ping`), the server creates an `asyncio.Future` keyed by a UUID `req_id`, injects the `req_id` into the outgoing order, and waits for the agent's corresponding `RESULT_*` frame. The future is resolved immediately when the result arrives, or cancelled if the agent disconnects before responding.

**Keepalive.** The server pings all connected agents every 30 seconds. Any agent that has not produced a frame for 90 seconds is evicted.

**Token scoping.** Agent tokens can be global (accepted on all agent ports) or port-exclusive. When a port has entries in `port_token_map`, only those tokens are accepted on that port — the global set is bypassed. Startup agent ports and the admin port cannot be removed at runtime.

**TLS.** When started with `--tls-auto`, the server generates a self-signed RSA-2048 certificate via `openssl` and prints its SHA-256 fingerprint. With `--tls-cert`/`--tls-key`, an existing certificate is loaded. TLS wraps the raw TCP stream; the frame protocol is unchanged.

---

### Controller

The controller (`server/ctl.py`) is a `prompt_toolkit`-powered REPL. It does not maintain a persistent connection to the server — each REPL command opens a new short-lived TCP connection, sends one frame, reads one reply, and closes.

**Admin frame structure.** Every admin connection sends a single frame with `type: ADMIN`, `token: <admin-token>`, and an `action` field. The server dispatches on `action`. The controller merges the auth header and the action dict so the token is always present without being visible to the action handler.

**Context.** The `use <id>` command sets a session-local `current_client` variable. Commands that accept `--client` fall back to this variable when the flag is omitted.

**Autocomplete.** The REPL uses a custom `_HydrangeaCompleter` that completes command names at position 0 and agent IDs after `use`, `unuse`, and `--client`. The agent ID list is seeded from the startup probe and refreshed after every `clients` command.

**TLS.** The controller connects over TLS when `--tls` is passed. `--tls-fingerprint` pins the server's leaf certificate by its SHA-256 digest (colons optional) and implies `--tls`. The fingerprint is verified manually — no CA chain validation is performed.

---

### Agent

The agent (`client/go/main.go`) is a single static Go binary. It dials the server, sends a `REGISTER` frame, and enters a blocking read loop. Orders arrive as frames; the agent executes them and sends back results. On disconnect, it reconnects with exponential backoff and jitter (2–5 s on error, 1–2 s on clean close).

**Build-time injection.** Six variables can be embedded at compile time via `-ldflags -X`:

| Variable | Default | Purpose |
|---|---|---|
| `DefaultServerHost` | `127.0.0.1` | Server IP or hostname |
| `DefaultServerPort` | `9000` | Agent port to connect to |
| `DefaultAuthToken` | `supersecret` | Agent auth token |
| `DefaultClientID` | `""` | Agent identifier (falls back to hostname if empty) |
| `DefaultTLSEnabled` | `false` | Enable TLS |
| `DefaultTLSFingerprint` | `""` | Pin server cert SHA-256 (implies TLS) |

All variables can be overridden by runtime flags.

---

## Wire Protocol

All communication uses the same frame format across all three components:

```
┌──────────────┬────────────────────────┬──────────────────────────┐
│ uint32 BE    │ header_json (UTF-8)     │ payload (optional)       │
│ header_len   │ compact JSON object     │ exactly header["size"] B │
└──────────────┴────────────────────────┴──────────────────────────┘
```

- `header_len` is a 4-byte big-endian unsigned integer.
- The header is a compact UTF-8 JSON object. It always contains a `type` field.
- When a payload is present, `header["size"]` must equal its byte length exactly.
- **Limits:** header ≤ 64 KB, payload ≤ 256 MB.

### Message types

| Type | Direction | Description |
|---|---|---|
| `ADMIN` | Controller → Server | Admin connection handshake + action |
| `REGISTER` | Agent → Server | Agent registration handshake |
| `REGISTERED` | Server → Agent | Registration acknowledgement |
| `PING` / `PONG` | Bidirectional | Keepalive or latency check |
| `LIST_DIR` | Server → Agent | List a directory |
| `RESULT_LIST_DIR` | Agent → Server | Directory listing result |
| `EXEC` | Server → Agent | Execute a command |
| `RESULT_EXEC` | Agent → Server | Command result (`rc`, `stdout`, `stderr`) |
| `SESSION_INFO` | Server → Agent | Request session metadata |
| `RESULT_SESSION_INFO` | Agent → Server | Session metadata response |
| `PULL_FILE` | Server → Agent | Request a file from the agent |
| `FILE` | Agent → Server | File payload (includes `sha256` in header) |
| `PUSH_FILE` | Server → Agent | Send a file to the agent |
| `LOG` | Agent → Server | Informational message from agent |
| `REVERSE_SHELL` | Server → Agent | Trigger a reverse shell |
| `PORT_FORWARD` | Server → Agent | Launch a Ligolo agent |
| `QUEUED` | Server → Controller | Acknowledgement for fire-and-forget orders |
| `ERROR` | Any | Error response |

### Request correlation

For commands that require a direct reply, the server generates a UUID `req_id` and injects it into the outgoing order frame. The agent copies `req_id` verbatim into the corresponding `RESULT_*` frame. The server resolves the awaiting future using this key. Fire-and-forget orders (e.g., `push`, `pull`, `list --no-wait`) do not use `req_id` — the server queues the order and immediately responds to the controller with `QUEUED`.

---

## Authentication

### Admin port

The first frame on an admin connection must be of type `ADMIN` with the correct `token`. Token check comes before type check — a wrong token is rejected before the type is evaluated.

### Agent ports

The first frame on an agent connection must be of type `REGISTER` with a token present in the port's allowed set. By default, all ports share the global token set. When a port has an exclusive binding (added via `add-agent-token --port`), only tokens in that binding are accepted on that port.

### Auth failure behavior

Both auth failures and wrong-port rejections return an `ERROR` frame with a descriptive `error` field, close the connection, and log the event server-side.

---

## Storage & Path Resolution

### Server side

Files received from agents (`pull` results) are written to disk by the server:

- If `save_as` is an **absolute path**, it is written verbatim at that location.
- If `save_as` is a **relative path**, it is stored under `server_storage/<client_id>/` with `safe_join()` preventing directory traversal.

### Agent side

| Path type | Behavior |
|---|---|
| Absolute (`/etc/hosts`, `C:\Windows\...`) | Used verbatim |
| Relative | Joined to the agent's root base |
| Relative escaping root via `..` | Rejected with an error |

---

## Request Flow Examples

### `exec` (blocking)

```
Controller → Server  ADMIN {action:"exec", target_id, cmd, shell, timeout}
Server → Agent       EXEC {cmd, shell, cwd, req_id, timeout}
Agent → Server       RESULT_EXEC {req_id, rc} + JSON({rc, stdout, stderr})
Server → Controller  RESULT_EXEC + JSON({rc, stdout, stderr})
```

### `pull` (fire and forget)

```
Controller → Server  ADMIN {action:"pull", target_id, src, dest}
Server → Controller  QUEUED {order:"pull"}
Server → Agent       PULL_FILE {src_path, save_as}          ← queued async
Agent → Server       FILE {sha256, save_as} + bytes
Server               writes file to disk
```

### `list` with `--no-wait`

```
Controller → Server  ADMIN {action:"list", target_id, path, wait:false}
Server → Controller  QUEUED {order:"list"}
Server → Agent       LIST_DIR {path}                         ← queued async
Agent → Server       RESULT_LIST_DIR {entries_count} + JSON
Server               logs result; no reply to controller
```

### TLS startup

```
Server (--tls-auto):
  generates hydrangea.crt + hydrangea.key (RSA-2048, self-signed)
  prints SHA-256 fingerprint on startup banner

Controller:
  connects with TLS, verifies fingerprint before sending ADMIN frame

Agent (built with --build-tls-fingerprint):
  DefaultTLSFingerprint baked in at compile time
  at runtime, dialConn() wraps TCP in TLS, pins cert by SHA-256
```

---

## Health & Logging

The server logs to both stdout and `hydrangea_server.log`. It also maintains a 100-entry in-memory ring buffer (`logging.handlers.MemoryHandler`) that the `server-status` admin action reads from, returning the last 10 entries. This gives the controller a live view of recent server activity without requiring direct access to the log file.
