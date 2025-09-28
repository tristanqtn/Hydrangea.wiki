# Hydrangea Controller REPL – Command Reference

The REPL provides an **interactive shell** (`>>`) to manage clients and the server.
Commands can either **target a specific client explicitly** (`--client`) or **use the active context** set by `use`.

---

## Context Commands

### `use <client>`

Set the active client context.
All subsequent commands without `--client` will use this client.

* **client** – Client ID to activate.

---

### `unuse [client]`

Clear the active client.
If an ID is given, it only clears if it matches the current one.

* **client** (optional) – Client ID that must match the current context.

---

## Client Management

### `clients`

List all currently connected clients.

---

### `ping [--client <id>]`

Send a ping to a client. Client replies with a `PONG` (server doesn’t wait by default).

* **--client** (optional) – Target client ID. Uses active context if omitted.

---

## Filesystem Operations

### `list [--client <id>] [--path <p>] [--wait] [--timeout <sec>]`

List a directory on the client.

* **--path** – Path to list (default `.`).
* **--wait** – Wait for the result and display immediately.
* **--timeout** – Seconds to wait when `--wait` (default: 10).

---

### `pull --src <path> --dest <path> [--client <id>]`

Pull a file **from the client** to the server.

* **--src** – Source path on the client.
* **--dest** – Destination path on the server.

  * If absolute → written exactly there.
  * If relative → stored under `server_storage/<client_id>/`.
* **--client** (optional).

---

### `push --src <path> --dest <path> [--client <id>]`

Push a file **from the controller machine** to a client.

* **--src** – Local path (controller-side).
* **--dest** – Destination path on the client.
* **--client** (optional).

---

## Remote Execution

### `exec --command <cmd> [--client <id>] [--shell] [--cwd <dir>] [--timeout <sec>]`

Execute a system command on the client.

* **--command** – Command string, or JSON list (`'["ls","-la"]'`).
* **--shell** – Run through a shell instead of direct exec.
* **--cwd** – Working directory on the client.
* **--timeout** – Max wait for result (default: 30s).
* **--client** (optional).

Returns `rc`, `stdout`, and `stderr`.

---

## Session Info

### `session [--client <id>] [--timeout <sec>]`

Fetch system/session information from the client.

Includes: OS, release, machine, Python version, PID, user, cwd, hostname, and root base.

---

## Build Utilities

### `build-client [options]`

Compile Go clients from `./client/go` with hard-coded server details.

Options:

* **--server-host** – Server hostname/IP.
* **--server-port** – Server port.
* **--build-auth-token** – Auth token to embed.
* **--client-id** – Default client ID.
* **--out** – Output directory (default: `./dist`).
* **--os** – Target OS (`linux`, `windows`). Repeatable.
* **--arch** – Target arch (`amd64`, `arm64`; default `amd64`).

---

## Server Status

### `server-status`

Check the health status of the server.

---

## Reverse Shells

### `reverse-shell <controller_addr> [--client <id>]`

Request the client to start a reverse shell back to the controller.

* **controller_addr** – `host:port` of the controller.
* **--client** (optional).

---

## Port Forwarding

### `port-forward --ligolo-path <path> --connect-args "<args>" [--client <id>]`

Upload and run the **Ligolo agent** on a client to enable port forwarding.

* **--ligolo-path** – Path to the Ligolo binary.
* **--connect-args** – Args for Ligolo `--connect` (e.g., `127.0.0.1:1000 -slefcert`).
* **--client** (optional).

---

## Local Execution

### `local <command>`

Run a local command on the controller host (not on a client).

---

## Meta Commands

### `help [command]`

Show help for all commands, or for a specific one.

---

### `quit` / `exit`

Exit the REPL console.