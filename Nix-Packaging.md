# Nix Packaging for Go Agents

Hydrangea provides first-class support for **reproducible builds** of its Go agents using the **Nix package manager**.
This ensures consistent, pinned toolchains and easy cross-compilation for different targets.

---

## Overview

The Nix setup consists of:

* **`flake.nix`** – Defines the project as a Nix flake exposing two build packages.
* **`flake.lock`** – Pins `nixpkgs` and all transitive dependencies.
* **`nix/mkClient.nix`** – Helper that wraps `buildGoModule` for a given cross-compilation target.
s
The flake is locked to `x86_64-linux` as the build host. Both Linux and Windows binaries can be built from this host.

---

## Prerequisites

Install **Nix** (≥ 2.8) with flake support enabled:

```bash
sh <(curl -L https://nixos.org/nix/install)

# Enable flakes if not already
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

---

## Build Clients

```bash
# Linux amd64 (statically linked ELF)
nix build ".#hydrangea-client-linux"

# Windows amd64 (PE executable)
nix build ".#hydrangea-client-windows"
```

Output binaries appear under `./result/bin/` with version-stamped names:

```
result/bin/hydrangea-client-Linux64-0.1.0
result/bin/hydrangea-client-Windows64-0.1.0.exe
```

The builds set `CGO_ENABLED=0` for fully static binaries and use the pinned Go toolchain from `nixpkgs`.

---

## How It Works

`mkClient.nix` wraps `pkgs.pkgsCross.<target>.buildGoModule`:

| Nix package name | Cross target | Output |
|---|---|---|
| `hydrangea-client-linux` | `gnu64` (Linux x86-64 glibc) | `hydrangea-client-Linux64-<ver>` |
| `hydrangea-client-windows` | `mingwW64` (Windows x86-64 MinGW) | `hydrangea-client-Windows64-<ver>.exe` |

The `vendorHash` in `mkClient.nix` must be updated whenever `go.mod` / `go.sum` changes:

```bash
# Get the new hash after updating dependencies
nix build ".#hydrangea-client-linux" 2>&1 | grep 'got:'
# Then update vendorHash in nix/mkClient.nix
```

---

## CI/CD Integration

The provided **`.github/workflows/ci_cd.yaml`** uses the Nix flake to:

* Build both targets when files under `client/` change (or on pushes to `main` / version tags).
* Produce reproducible artifacts using the locked `flake.lock`.
* On tagged releases (`v*`), upload binaries and a `SHA256SUMS.txt` as a GitHub Release.

---

## Benefits of Nix Packaging

* **Reproducibility** – Same output on every machine, every time.
* **Cross-compilation** – Build Windows PE binaries from a Linux host without Wine or a VM.
* **Isolation** – Does not pollute system Go toolchains.
* **CI-friendly** – Works in GitHub Actions with `cachix/install-nix-action`.
