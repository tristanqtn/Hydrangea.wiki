```
   ▄█    █▄    ▄██   ▄   ████████▄     ▄████████    ▄████████ ███▄▄▄▄      ▄██████▄     ▄████████    ▄████████
  ███    ███   ███   ██▄ ███   ▀███   ███    ███   ███    ███ ███▀▀▀██▄   ███    ███   ███    ███   ███    ███
  ███    ███   ███▄▄▄███ ███    ███   ███    ███   ███    ███ ███   ███   ███    █▀    ███    █▀    ███    ███
 ▄███▄▄▄▄███▄▄ ▀▀▀▀▀▀███ ███    ███  ▄███▄▄▄▄██▀   ███    ███ ███   ███  ▄███         ▄███▄▄▄       ███    ███
▀▀███▀▀▀▀███▀  ▄██   ███ ███    ███ ▀▀███▀▀▀▀▀   ▀███████████ ███   ███ ▀▀███ ████▄  ▀▀███▀▀▀     ▀███████████
  ███    ███   ███   ███ ███    ███ ▀███████████   ███    ███ ███   ███   ███    ███   ███    █▄    ███    ███
  ███    ███   ███   ███ ███   ▄███   ███    ███   ███    ███ ███   ███   ███    ███   ███    ███   ███    ███
  ███    █▀     ▀█████▀  ████████▀    ███    ███   ███    █▀   ▀█   █▀    ████████▀    ██████████   ███    █▀
                                      ███    ███

              Hydrangea C2  •  V4.0
```

# Welcome to the Hydrangea C2 Wiki

Hydrangea is a lightweight command-and-control framework built for post-exploitation fleet management in authorized environments. It prioritizes clarity and explicit control over feature bloat — every order is intentional, every result is structured.

The stack is minimal by design: a Python async TCP server, a Python REPL controller, and a statically compiled Go agent. No dependencies on third-party infrastructure, no persistent implant framework, no obfuscation layer. Just a clean channel between you and your targets.

> [!CAUTION]
> Hydrangea C2 is provided **solely for lawful, authorized use** — lab work, CTF competitions, red team engagements with written authorization, and environments you own or have explicit permission to operate in. Unauthorized use against systems you do not own or have permission to access may violate computer crime laws. **You are fully responsible** for complying with all applicable laws and regulations. The authors accept no liability for misuse.

---

## How it fits together

```
[ Controller ]  ── ADMIN RPC ──▶  [ Server ]  ══ orders ══▶  [ Agent(s) ]
                                              ◀══ results ══
```

- **Server** — the hub. Listens on two sets of ports: one admin port for the controller, one or more agent ports for beacons. Manages sessions, queues orders, relays results, stores received files.
- **Controller** — the operator interface. An interactive REPL that sends one-shot admin connections to the server for each command.
- **Agent** — a Go binary deployed on target machines. Registers to the server, executes orders, returns results. Reconnects automatically on disconnect.

All three components communicate over a shared **length-prefixed binary frame protocol** with JSON headers and optional binary payloads. All connections can be wrapped in TLS with certificate fingerprint pinning.

---

## Wiki Pages

| Page | Description |
|---|---|
| [Installation](https://github.com/tristanqtn/Hydrangea/wiki/Installation) | Requirements, setup, running each component |
| [Architecture](https://github.com/tristanqtn/Hydrangea/wiki/Architecture) | Wire protocol, auth model, request flows, storage |
| [Controller](https://github.com/tristanqtn/Hydrangea/wiki/Controller-&-Beacon-Commands) | Full REPL command reference |
| [Agents](https://github.com/tristanqtn/Hydrangea/wiki/Agents) | Building, deploying, and operating Go agents |
| [Nix](https://github.com/tristanqtn/Hydrangea/wiki/Nix-Packaging) | Reproducible cross-compilation with Nix |