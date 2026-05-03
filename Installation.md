# Hydrangea C2 — Deploying Server & Controller

## What you’ll need (both setups)

* Python **3.10+** on machines that will run the **server** and/or **controller**.
* One **auth token** you’ll reuse everywhere (server, controller, clients).
* Open TCP port(s) on the server (e.g., **9000**, optionally also **9001**).
* The **Go client** binaries (or build them later).

> Hydrangea’s server listens on one or more ports and accepts **both** controller (admin) connections and client connections on those same ports.

---

## 1) Server and Controller on **Different** Machines

### 1.1 Start the server on Host A

Pick your listening ports, storage path, and token.

```bash
# On Host A (the server box)
python server.py --host 0.0.0.0 --ports 9000 9001 \
  --storage ./server_storage \
  --auth-token supersecret
```

**Notes**

* `--host 0.0.0.0` binds to all interfaces (so your controller and clients can reach it).
* Files sent **from** clients via `pull` land under `./server_storage/<client_id>/` unless you specify an absolute `--dest`.
* You can run multiple ports; both controller and clients may use any one of them.

### 1.2 Use the controller from Host B (your operator workstation)

Point the controller at Host A and one of its ports.

```bash
# On Host B (the controller box)
# List connected clients (should be empty until you connect one)
python serverctl.py --host <SERVER_IP_OR_DNS> --port 9000 --auth-token supersecret

# When clients appear, you can run orders
>> exec --client laptop1 --command "uname -a" --shell

>> list --client laptop1 --path /var/log --wait
```

> Replace `<SERVER_IP_OR_DNS>` with Host A’s reachable IP/DNS (e.g., `10.0.0.5`).

### 1.3 Connect a client to the server

From any machine where you run the Go (or Python) agent, point it at Host A.

```bash
# Example client run (flags may vary by your Go client)
hydrangea-client-linux-amd64 \
  --server <SERVER_IP_OR_DNS> \
  --port 9000 \
  --auth-token supersecret \
  --client-id laptop1
```

Once connected, the controller on Host B will see `laptop1` in `clients` and can send orders.

**Firewall/NAT checklist**

* Allow inbound TCP **9000/9001** on Host A.
* From Host B and client hosts, you must be able to reach `<SERVER_IP_OR_DNS>:9000`.

---

## 2) Server and Controller on the **Same** Machine

This is handy for local labs or a single jump box.

### 2.1 Start the server

```bash
# On the same box you’ll run the controller
python server.py --host 127.0.0.1 --ports 9000 \
  --storage ./server_storage \
  --auth-token supersecret
```

> You can still use `0.0.0.0` if remote clients must reach it; for local-only labs `127.0.0.1` is fine.

### 2.2 Run the controller (talking to localhost)

```bash
python serverctl.py --host 127.0.0.1 --port 9000 --auth-token supersecret clients
```

### 2.3 Connect a client

* **If the client runs on the same box**, just point to `127.0.0.1:9000`.
* **If the client runs elsewhere**, point it to the server box IP (and ensure the server bind is reachable, e.g., `--host 0.0.0.0` and firewall allows inbound).

```bash
# Same-box client
hydrangea-client-linux-amd64 \
  --server 127.0.0.1 \
  --port 9000 \
  --auth-token supersecret \
  --client-id labvm
```

---

## Quick “first run” script (either setup)

**Server**

```bash
python server.py --host 0.0.0.0 --ports 9000 \
  --storage ./server_storage \
  --auth-token supersecret
```

**Controller**

```bash
python serverctl.py --host <SERVER_IP_OR_DNS> --port 9000 --auth-token supersecret clients
```

**Client**

```bash
hydrangea-client-linux-amd64 \
  --server <SERVER_IP_OR_DNS> \
  --port 9000 \
  --auth-token supersecret \
  --client-id mybox
```

---

## Optional: systemd unit for the server

Create `/etc/systemd/system/hydrangea-server.service`:

```ini
[Unit]
Description=Hydrangea C2 Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/hydrangea
ExecStart=/usr/bin/python3 server.py --host 0.0.0.0 --ports 9000 9001 --storage ./server_storage --auth-token supersecret
Restart=on-failure
RestartSec=2s
User=hydrangea
Group=hydrangea
Nice=5
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hydrangea-server
journalctl -u hydrangea-server -f
```

---

## Troubleshooting

* **`unknown_target` from controller**
  The client ID isn’t connected (or typo). Run `clients` to see the exact ID.

* **No output / timeouts on `exec` or `list --wait`**
  Increase `--timeout`; check client reachability and server logs.

* **Pulled file didn’t show up where expected**
  If `--dest` is **relative**, it’s stored under `server_storage/<client_id>/`. Use an **absolute** path to force an exact server location.

* **Clients can’t connect**
  Verify server bind (`--host 0.0.0.0` if remote), firewall rules, and that the **auth token** matches exactly.
