# Hydrangea C2 — Architecture

> This page explains the overall design of Hydrangea C2: the roles of the **Controller**, **Server**, and **Client**, how they speak using a compact **frame protocol**, and how requests/results flow through the system. It also covers TLS, storage, path resolution, logging/health, and the Go client build pipeline.

---

## 1) High‑level Overview

```
[ Controller (Hydrangea‑ctl) ]  <--ADMIN RPC-->  [ Server ]  === orders ===>  [ Client(s) ]
                                                    ^                          (Go agent)
                                                    └── results / files  <====
```

* The **Controller** connects as an *admin* to send actions ("orders") and, for some actions, wait for results.
* The **Server** listens on one or more TCP ports, authenticates both controller and clients, fans out orders toward the right client, and relays results back when required. It also saves incoming files to disk and exposes a brief health view.
* The **Client** (Go) registers to the server, waits for orders, executes them on the host, and sends structured results or file bytes back.

All communication uses **length‑prefixed JSON headers with an optional binary payload**. Orders that expect a reply carry a `req_id` so the server can correlate the response to the waiting admin connection. All connections can optionally be **TLS-wrapped** with certificate fingerprint pinning.

---

## 2) Components

### 2.1 Controller (Hydrangea‑ctl)

* **Interactive REPL** with a *pinned client context* via `use <client_id>`/`unuse` so `--client` can be omitted in subsequent commands.
* Each REPL command opens a **new short TCP connection** (one connection per command, not a persistent channel), sends a frame with `{type:"ADMIN", token, action:..., ...}`, and (optionally) waits for a reply.
* **TLS support**: pass `--tls` to connect over TLS. Pass `--tls-fingerprint <SHA-256 hex>` to pin the server cert by its leaf-certificate SHA-256 digest (colons optional); a fingerprint alone implies `--tls`. The controller verifies the fingerprint manually — no CA chain validation.
* Extras:
  * **Go agent builder** (`build-client`) to compile cross‑platform Go clients and embed server defaults.
  * Pretty TUI rendering via `rich` and `prompt_toolkit` (tables, tags, banners, arrow-key history persisted to `~/.hydrangea_history`).
  * Minimal server starter (`--start-srv`).

### 2.2 Server

* Listens on one or more TCP ports; accepts both **REGISTER** (clients) and **ADMIN** (controller) initial frames on the same sockets.
* Verifies a shared **auth token**. Unauthenticated peers receive an error and are dropped.
* Tracks connected clients (by `client_id`) and maintains, per client, a queue of outbound orders and a `pending` map for requests awaiting replies (keyed by `req_id`).
* On client disconnect, all pending futures waiting for that client are **immediately cancelled** so admin callers receive `CancelledError` instead of waiting for a full timeout.
* For actions that **don't** require an immediate response (e.g., `list --no-wait`, `push`, `pull`), the server **queues** the order to the client and immediately acknowledges to the controller as `QUEUED`.
* For actions that **do** require a response (`list` (default), `exec`, `session`), the server creates a future, tags the outgoing order with a unique `req_id`, and waits for a matching `RESULT_*` frame from the client before replying back to the controller.
* **File storage:** when clients send a `FILE` frame, the server writes the payload either to an **absolute path** (verbatim) or, if the name is relative, under `server_storage/<client_id>/`, using strict `safe_join()` protection to avoid traversal.
* **TLS:** optional. Start with `--tls-auto` (generates a self-signed RSA-2048 cert via `openssl`) or `--tls-cert`/`--tls-key`. The server prints the cert's SHA-256 fingerprint at startup — copy it to the controller's `--tls-fingerprint` flag and bake it into agents via `--build-tls-fingerprint`.
* **Health/Logging:** logs to console and `hydrangea_server.log`; keeps a 100-entry in-memory buffer exposed via the `server-status` admin action (displays last 10 entries).

### 2.3 Client (Go agent)

* On start, dials the server (plain TCP or TLS), sends a `REGISTER` frame with its `client_id` and shared token, then enters a loop reading orders.
* **TLS support:** `--tls` flag enables TLS; `--tls-fingerprint` pins the server cert by SHA-256 (implies `--tls`). Both can be baked in at compile time via `DefaultTLSEnabled` / `DefaultTLSFingerprint` linker variables.
* Reconnects with jitter on connection failure (2–5 s on error, 1–2 s on clean close).

---

## 3) Wire Protocol (frames)

### 3.1 Frame layout

```
uint32_be   header_len
bytes       header_json (UTF‑8, compact)
bytes       payload (optional; exactly header["size"] bytes)
```

* The header is a JSON object. The sender sets `"size"` to the payload length (0 when there is no payload).
* Every message carries a `type` field (e.g., `ADMIN`, `REGISTER`, `LIST_DIR`, `RESULT_EXEC`, `FILE`, `LOG`, ...).
* Frame limits: header ≤ 64 KB, payload ≤ 256 MB.
* File transfer frames (`FILE`) carry a `sha256` field in the header for integrity verification.
* When TLS is enabled, the raw TCP stream is wrapped in a standard TLS session before framing begins; the frame protocol itself is unchanged.

### 3.2 Correlation with `req_id`

Orders that expect a direct response include a unique `req_id` (UUID hex). The client copies that value into the corresponding `RESULT_*` header. The server uses it to resolve the awaiting future for the originating admin connection.

---

## 4) Storage & Paths

### 4.1 Server side

* Default destination for files **pulled** from a client is `server_storage/<client_id>/...` when the provided `save_as` is relative.
* If `save_as` is **absolute** (e.g., `/tmp/out.bin`), the server writes **exactly there**.
* A strict `safe_join()` check prevents directory traversal outside the server's storage root when using relative paths.

### 4.2 Client side

* The client will:
  * Allow **absolute paths** like `/etc/hosts` or `C:\Windows\...` — always resolved verbatim.
  * Resolve **relative** paths against its configured `root` base (defaults are embedded at build time but can be overridden by flags at runtime).
  * Create parent directories for `PUSH_FILE` writes when needed.
  * Reject relative paths that would escape the root via `..` traversal.

---

## 5) Build & Deployment (Go client)

Hydrangea includes a builder that compiles the Go client from `./client/go` and **embeds** server defaults via Go linker flags:

* **Embedded defaults (6 variables):** `DefaultServerHost`, `DefaultServerPort`, `DefaultAuthToken`, `DefaultClientID`, `DefaultTLSEnabled`, `DefaultTLSFingerprint`.
* `DefaultClientID` left empty (or set to `"default-hydrangea-beacon"`) → the agent falls back to the machine hostname at runtime.
* Build flags: `CGO_ENABLED=0` (fully static), `-trimpath` (reproducible / strip build paths).
* Cross‑compile targets: `linux/amd64`, `linux/arm64`, `windows/amd64`, `windows/arm64` (configurable via `--os` and `--arch`).
* Output binaries are named `hydrangea-client-<os>-<arch>[.exe]` in the chosen `--out` directory (default `./dist`).
* The builder resolves `--out` to an absolute path **before** changing into the Go source directory, so relative `--out` paths always resolve against the caller's CWD.

At runtime, the client accepts flags (`--server`, `--port`, `--auth-token`, `--client-id`, `--root`, `--tls`, `--tls-fingerprint`) to override any embedded defaults.

---

## 6) Health, Logs & Observability

* The server writes to a standard log file (`hydrangea_server.log`) and keeps a 100-entry in-memory `MemoryHandler` ring buffer.
* The controller's `server-status` command returns:
  * `status` (running),
  * `connected_agents` count,
  * a tail of the last 10 `recent_logs` rendered in the TUI.

---

## 7) Typical Flows (sequence diagrams)

### 7.1 `list` flow (default — waits for result)

```
Controller → Server: ADMIN {action:"list", target_id, path, wait:true, timeout:10}
Server → Client:     LIST_DIR {path, req_id}
Client → Server:     RESULT_LIST_DIR {req_id, entries_count} + JSON([{name,is_dir,bytes,mtime},...])
Server → Controller: RESULT_LIST_DIR + JSON(entries)

# With --no-wait: wait:false is sent, server returns QUEUED immediately
```

### 7.2 `pull` flow

```
Controller → Server: ADMIN {action:"pull", target_id, src, dest}
Server → Client:     PULL_FILE {src_path:src, save_as:dest}
Client → Server:     FILE {src_path, save_as, sha256} + bytes
Server:              writes to absolute dest OR server_storage/<client_id>/save_as
Server → Controller: QUEUED {order:"pull", src, save_as}
```

### 7.3 `exec` flow

```
Controller → Server: ADMIN {action:"exec", target_id, cmd, shell?, cwd?, timeout}
Server → Client:     EXEC {cmd, shell, cwd, timeout, req_id}
Client → Server:     RESULT_EXEC {rc, req_id} + JSON({rc,stdout,stderr})
Server → Controller: RESULT_EXEC + JSON
```

### 7.4 TLS startup flow

```
Server started with --tls-auto:
  Server: generates hydrangea.crt + hydrangea.key (RSA-2048, 10-year)
  Server: prints SHA-256 fingerprint of the cert

Controller: poetry run hydrangea-ctl --tls --tls-fingerprint <printed fingerprint> ...
  Connects with TLS; verifies server cert fingerprint before sending ADMIN frame.

Agent built with: build-client --build-tls --build-tls-fingerprint <fingerprint>
  Bakes DefaultTLSEnabled=true and DefaultTLSFingerprint into the binary.
  At runtime, dialConn() wraps the TCP socket in TLS and pins the cert SHA-256.
```