# Snag

A simple, Homebrew-inspired package manager written in Ruby. Runs on **macOS** and **Linux**, with per-platform binary support, real dependency resolution, and a weekly auto-bump pipeline that keeps third-party tools fresh without manual work.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/install.sh)"
```

## What is Snag?

Snag installs CLI tools to a self-contained `~/.snag/` directory and symlinks them into your PATH. There's no system package interference, no sudo, and uninstalling is a single command.

It supports two kinds of packages:

- **Universal scripts** (Ruby, shell, Python) — one tarball, runs anywhere with the right interpreter
- **Compiled binaries** — per-platform tarballs picked automatically based on `uname`

## Quick start

```bash
# Install snag itself
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/install.sh)"

# Install a package
snag install ripgrep

# Use it
rg "TODO" .

# See what's installed
snag list

# Update everything
snag update
```

## Pages

- **[Installation](Installation)** — install, uninstall, supported platforms, PATH setup
- **[Commands](Commands)** — full reference for every `snag` subcommand
- **[Packages](Packages)** — catalog of every package in the registry, with examples
- **[Authoring Packages](Authoring-Packages)** — write your own; ship script packages, third-party binary wraps, or compiled-from-source binaries
- **[Architecture](Architecture)** — how snag works internally: registry format, install ledger, self-update, SHA256 verification, dependency resolution
- **[Troubleshooting](Troubleshooting)** — common issues (CDN caching, PATH problems, "not available for platform", etc.)

## Highlights

| Feature | Notes |
|---|---|
| **No sudo** | Everything lives in `~/.snag/` |
| **SHA256 verification** | Every download is hashed and compared against the registry |
| **Dependencies** | Packages can declare `depends_on`; deps install transitively, orphans get cleaned up |
| **Per-platform binaries** | Registry's `platforms` map maps `darwin-arm64` / `linux-x86_64` etc. to URLs |
| **Auto-bump** | A weekly GitHub Action checks tracked third-party tools for new releases |
| **Self-updating** | `snag update` refreshes the registry, the snag binary itself, and any outdated packages |
| **Doctor** | `snag doctor` audits the install for broken symlinks, missing PATH, etc. |
| **Cleanup** | `snag cleanup` reclaims space from old versions and stale temp files |
| **Venvs** | `snag venv new <name>` creates a project-isolated environment; activate/deactivate switches between them |

## FAQ

**Why use Snag instead of Homebrew?**
Homebrew is much more capable but also heavier. Snag is for users who want a tiny, auditable, no-sudo way to install a curated set of CLIs. The whole package manager is a single Ruby file you can read in 20 minutes.

**Does it work on Windows?**
Not directly. WSL works because it's Linux underneath. Native Windows isn't supported — different filesystem semantics, different shells, and no symlinks without admin.

**How are packages trusted?**
Every download is SHA256-verified against a hash committed in the registry. The registry itself lives in this repo, so changes are reviewable in git history. See **[Architecture](Architecture)** for details.

**Can I run my own registry?**
Yes — see **[Authoring Packages](Authoring-Packages)** and the [SETUP.md](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/SETUP.md) at the repo root for a "fork and rename" walkthrough.

**What's the difference between a venv and the global install?**
The global install (`~/.snag/`) is the default context — packages go into `~/.snag/Cellar/` and symlinks into `~/.snag/bin/`. A venv (`~/.snag/venvs/<name>/`) is a completely separate subtree with its own Cellar and bin directory. When a venv is active, all snag commands operate on it instead of the global context, and its bin dir is prepended to PATH. The global install is unaffected. See **[Commands](Commands#snag-venv)** for details.

**Where do I report a security issue?**
Open a [GitHub Security Advisory](https://github.com/TDWolff-Developer-Org/Snag/security/advisories/new). See [SECURITY.md](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/SECURITY.md).
