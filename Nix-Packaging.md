# Nix

Hydrangea provides a Nix flake that packages all three components: the Python server, the Python controller, and the Go agents. All packages are reproducible and hermetically built from the locked `flake.lock`.

---

## Prerequisites

Install Nix (≥ 2.8) with flake support enabled:

```bash
sh <(curl -L https://nixos.org/nix/install)

mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

---

## Development shell

`nix develop` drops you into a fully provisioned shell with Python, Poetry, Go, ruff, and openssl — no manual installation required:

```bash
nix develop
```

What's in the shell:

| Tool | Purpose |
|---|---|
| `python312` | Python runtime (matches the build) |
| `poetry` | Python dependency management |
| `go` | Go toolchain (≥ 1.23, nixos-unstable tracks latest stable) |
| `ruff` | Python linter and formatter |
| `openssl` | TLS certificate generation (`--tls-auto`) |

Once inside, use the project normally:

```bash
poetry install                      # set up Python virtualenv
poetry run hydrangea-server ...     # run the server
poetry run hydrangea-ctl ...        # run the controller
cd client/go && go build .          # build the Go agent locally
poetry run ruff check server/       # lint
```

---

## Running without installing

The `apps` outputs let you run the server and controller directly with `nix run` — no Python, Poetry, or any other dependency needs to be installed on the host:

```bash
# From the published flake
nix run github:tristanqtn/Hydrangea-C2#hydrangea-server -- \
  --admin-port 9000 --ports 9001 \
  --admin-token ctl-secret --agent-token beacon-secret

nix run github:tristanqtn/Hydrangea-C2#hydrangea-ctl -- \
  --port 9000 --auth-token ctl-secret
```

```bash
# From a local clone
nix run .#hydrangea-server -- --admin-port 9000 --ports 9001 \
  --admin-token ctl-secret --agent-token beacon-secret

nix run .#hydrangea-ctl -- --port 9000 --auth-token ctl-secret
```

All flags documented in [Installation](installation.md) and [Controller](controller.md) apply normally — everything after `--` is passed through to the binary.

---

## Building packages

### Python server and controller

Available on all supported systems.

```bash
nix build .#hydrangea
```

Produces a single derivation under `./result/` with both entry points:

```
result/bin/hydrangea-server
result/bin/hydrangea-ctl
```

The build uses `poetry2nix` to translate `pyproject.toml` + `poetry.lock` directly into a Nix derivation. The `dev` dependency group (ruff) is excluded from the runtime package.

### Go agents

Cross-compilation requires an `x86_64-linux` build host. The three agent targets are only exposed under `packages` on that system.

```bash
# Linux amd64 (statically linked ELF)
nix build .#hydrangea-client-linux

# Linux arm64 (statically linked ELF)
nix build .#hydrangea-client-linux-arm64

# Windows amd64 (PE executable)
nix build .#hydrangea-client-windows
```

Output binaries appear under `./result/bin/`:

```
result/bin/hydrangea-client-Linux64-4.0.0
result/bin/hydrangea-client-LinuxARM64-4.0.0
result/bin/hydrangea-client-Windows64-4.0.0.exe
```

All builds use `CGO_ENABLED=0` for fully static binaries and the pinned Go toolchain from the locked `nixpkgs`.

---

## Multi-system support

The flake uses `flake-utils.lib.eachDefaultSystem` to evaluate on all four default systems:

| System | Python package | Dev shell | Go agents |
|---|---|---|---|
| `x86_64-linux` | ✓ | ✓ | ✓ |
| `aarch64-linux` | ✓ | ✓ | — |
| `x86_64-darwin` | ✓ | ✓ | — |
| `aarch64-darwin` | ✓ | ✓ | — |

Go cross-compilation stays `x86_64-linux`-only because `pkgs.pkgsCross` is only reliable from a Linux host. The Python package and dev shell have no such restriction and build natively on any system.

---

## Flake structure

```
flake.nix            Main flake — inputs, packages, apps, dev shell
flake.lock           Pinned dependency graph (nixpkgs, poetry2nix, flake-utils)
nix/
  mkClient.nix       Go agent cross-compilation (buildGoModule)
  mkPythonApp.nix    Python server + controller (mkPoetryApplication)
```

### Inputs

| Input | Purpose |
|---|---|
| `nixpkgs` | Package set and toolchains |
| `poetry2nix` | Translates `pyproject.toml` + `poetry.lock` to a Nix derivation |
| `flake-utils` | `eachDefaultSystem` helper for multi-system evaluation |

`poetry2nix` follows `nixpkgs` via `inputs.nixpkgs.follows` so both inputs share the same package set revision.

### Packages

| Nix name | Systems | What it builds |
|---|---|---|
| `hydrangea` | all | Python server + controller |
| `hydrangea-client-linux` | `x86_64-linux` | Go agent — Linux amd64 |
| `hydrangea-client-linux-arm64` | `x86_64-linux` | Go agent — Linux arm64 |
| `hydrangea-client-windows` | `x86_64-linux` | Go agent — Windows amd64 |

### Apps

| Nix name | Binary |
|---|---|
| `hydrangea-server` | `hydrangea/bin/hydrangea-server` |
| `hydrangea-ctl` | `hydrangea/bin/hydrangea-ctl` |

---

## How `mkPythonApp.nix` works

`poetry2nix.mkPoetryApplication` reads `pyproject.toml` and `poetry.lock` from `projectDir` and builds a `buildPythonApplication` derivation. The entry points defined under `[tool.poetry.scripts]` become executable scripts in `$out/bin/`. `poetry2nix` must be instantiated per-system (`mkPoetry2Nix { inherit pkgs; }`) so it resolves packages against the correct platform's package set.

`defaultPoetryOverrides` is the base override set — it handles build requirements for common packages including `rich`, `prompt_toolkit`, and their transitive dependencies. The `extend` hook is in place for any future custom overrides:

```nix
overrides = defaultPoetryOverrides.extend (final: prev: {
  # example: some-package = prev.some-package.overridePythonAttrs (old: { ... });
});
```

---

## How `mkClient.nix` works

`pkgs.pkgsCross.<target>.buildGoModule` compiles the Go agent for the specified cross-compilation target. The `vendorHash` pins the exact dependency snapshot from `go.sum`. A `postInstall` script renames the binary to a stable, target-specific name so all three outputs can coexist in the same directory.

| Package name | `pkgsCross` target | Output binary |
|---|---|---|
| `hydrangea-client-linux` | `gnu64` | `hydrangea-client-Linux64-<ver>` |
| `hydrangea-client-linux-arm64` | `aarch64-multiplatform` | `hydrangea-client-LinuxARM64-<ver>` |
| `hydrangea-client-windows` | `mingwW64` | `hydrangea-client-Windows64-<ver>.exe` |

### Updating the vendor hash

When `go.mod` or `go.sum` changes, update `vendorHash` in `nix/mkClient.nix`:

```bash
nix build .#hydrangea-client-linux 2>&1 | grep "got:"
# Copy the reported hash into vendorHash in nix/mkClient.nix
```

---

## Updating the flake

After adding a new Nix input or after `pyproject.toml` / `poetry.lock` / `go.mod` changes:

```bash
# Update all inputs to their latest pinned versions
nix flake update

# Update a single input
nix flake update poetry2nix
nix flake update flake-utils
```

Always commit `flake.nix` and `flake.lock` together.

---

## CI/CD

The `.github/workflows/ci_cd.yaml` workflow uses the Nix flake to:

- Build both Go agent targets when files under `client/` change (or on any push to `main` or a version tag)
- Skip builds when no client files changed (except on `main` push or tag)
- Produce reproducible artifacts from the locked `flake.lock`
- On tagged releases (`v*`): upload binaries and a `SHA256SUMS.txt` as a GitHub Release

The workflow uses `cachix/install-nix-action` to provision Nix in the GitHub Actions runner.
