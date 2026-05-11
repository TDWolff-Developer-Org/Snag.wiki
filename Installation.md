# Installation

## Supported platforms

| OS | Architectures |
|---|---|
| macOS | `arm64` (Apple Silicon), `x86_64` (Intel) |
| Linux | `x86_64`, `arm64` |

`snag version` prints the detected platform — e.g. `snag 1.0.4-a [darwin-arm64]`. Some packages are platform-specific (binary tarballs); others are universal scripts that work anywhere with Ruby.

## Requirements

- **Ruby 2.7+** — snag itself is a Ruby script. macOS ships with Ruby; Linux usually does not.
- **`curl`** — used for downloading the registry, the snag binary on self-update, and package tarballs.
- **`tar`** — preinstalled on every macOS and Linux distro.

### Installing Ruby + curl

```bash
# macOS — Ruby is preinstalled. For a newer version:
brew install ruby

# Ubuntu / Debian
sudo apt update && sudo apt install -y ruby curl

# Fedora / RHEL
sudo dnf install -y ruby curl

# Arch
sudo pacman -S ruby curl

# Alpine
sudo apk add ruby curl
```

## Installing Snag

The one-liner — works on any supported platform:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/install.sh)"
```

The installer:

1. Verifies Ruby and curl are available
2. Creates `~/.snag/` with `bin/`, `Cellar/`, and `venvs/` subdirectories
3. Downloads `snag` to `~/.snag/bin/snag` and chmods it executable
4. Adds `~/.snag/bin` to PATH in your shell config (`.zshrc`, `.bashrc`, `.bash_profile`, or fish config)
5. Installs the venv shell function into your shell config (enables `snag venv activate/deactivate`)
6. Fetches the package registry to `~/.snag/registry.json`

After install, you'll see instructions to either open a new terminal or run the printed `export PATH="$HOME/.snag/bin:$PATH"` command in your current session.

## Verifying the install

```bash
snag version
snag doctor
```

`snag doctor` runs through a checklist:

- Ruby is installed and on PATH
- `snag` binary is executable
- `~/.snag/bin` is in PATH
- Cellar directory exists
- Registry is valid JSON
- No broken symlinks in `~/.snag/bin`
- Each installed package has its expected binaries
- GitHub is reachable

If anything's broken, doctor explains how to fix it.

## Subshell PATH note

If you ran the installer via `bash -c "$(curl ...)"`, the PATH change applies to your `.bashrc`/`.zshrc` but *not* the current shell session — that's a fundamental limitation of how subshells work. Either:

- Open a new terminal (next session picks up the change automatically), or
- Run the printed `export PATH=...` line manually, or
- Run `source ~/.bashrc` (or your shell's equivalent)

The next time you log into the box, `snag` is available without any of these steps.

## Uninstalling

The clean way, with a double-confirm prompt:

```bash
snag self-uninstall
```

Or run the bash uninstaller from the repo:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/uninstall.sh)"
```

Both:

- Remove `~/.snag/` (binary, Cellar, registry, install ledger)
- Strip `~/.snag/bin` lines from `.zshrc`, `.bashrc`, `.bash_profile`, and fish config

## Reinstalling / starting fresh

```bash
snag self-uninstall                                                # clean slate
exec $SHELL                                                        # reload PATH
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/install.sh)"
```

This is also a useful first step when troubleshooting — see **[Troubleshooting](Troubleshooting)**.
