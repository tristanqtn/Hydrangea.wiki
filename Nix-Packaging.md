# Nix Packaging for Go Agents

Hydrangea provides first-class support for **reproducible builds** of its Go agents using the **Nix package manager**.
This ensures consistent, pinned toolchains and easy cross-compilation for different targets.

---

## Overview

The Nix setup in this repository consists of:

* **`flake.nix`** – Defines the project as a Nix flake, exposing build outputs for different systems.
* **`flake.lock`** – Pin file that locks dependencies (`nixpkgs`, Go toolchains, etc.).
* **`mkClient.nix`** – A helper function that wraps Go builds for the Hydrangea agents.
* **`ci_cd.yaml`** – CI/CD configuration referencing the flake for automated builds.

Together, these files make it easy to build clients in a reproducible, declarative way.

---

## Prerequisites

* Install **Nix** (>= 2.8) with flake support enabled:

  ```bash
  sh <(curl -L https://nixos.org/nix/install)
  nix --version
  ```
* Enable flakes (if not already):

  ```bash
  mkdir -p ~/.config/nix
  echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
  ```

---

## Build Clients

To build the Go agents with pinned dependencies:

```bash
# Build default client
nix build .#client

# Build for a specific system (example: Linux amd64)
nix build .#client-x86_64-linux

# Build for Windows amd64
nix build .#client-x86_64-windows
```

The resulting binaries will be in `./result/bin/`.

---

## Cross Compilation

Thanks to Nix, you can cross-compile without changing your host environment.

Examples:

```bash
# Linux ARM64 client
nix build .#client-aarch64-linux

# Windows ARM64 client
nix build .#client-aarch64-windows
```

Each attribute in the flake corresponds to a pre-defined platform target, generated through `mkClient.nix`.

---

## Development Shell

You can also drop into a development environment with Go and all dependencies available:

```bash
nix develop
```

This spawns a shell where you can run Go commands (`go build`, `go test`, etc.) against the pinned toolchain.

---

## CI/CD Integration

The provided **`ci_cd.yaml`** integrates with GitHub Actions (or other CI runners) to:

* Run builds for multiple platforms in parallel.
* Ensure reproducible results using the flake lock.
* Export artifacts (`.exe`, ELF binaries, etc.) for distribution.

---

## Adding New Targets

To extend packaging for additional platforms:

1. Edit **`mkClient.nix`** and add a new system entry (`x86_64-darwin`, `aarch64-darwin`, etc.).
2. Update **`flake.nix`** to expose the new target under `packages.<system>.client`.
3. Re-lock dependencies:

   ```bash
   nix flake update
   ```

---

## Example: Build Matrix

Typical usage:

```bash
# All default clients
nix build .#clients

# Specific one
nix build .#client-x86_64-linux
```

This produces binaries like:

```
result/bin/client-x86_64-linux
result/bin/client-x86_64-windows.exe
result/bin/client-aarch64-linux
```

---

## Benefits of Nix Packaging

* **Reproducibility** – Same build everywhere.
* **Cross-compilation** – Build Windows clients on Linux without hassle.
* **Isolation** – No pollution of system Go toolchains.
* **CI-friendly** – Works seamlessly in GitHub Actions, GitLab CI, or local.
