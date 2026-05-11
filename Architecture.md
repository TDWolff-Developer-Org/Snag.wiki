# Architecture

How snag works under the hood. The whole package manager is a single Ruby file ([bin/snag](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/bin/snag)) that you can read in 20 minutes. This page is the conceptual map.

## Directory layout

Everything snag manages lives under `~/.snag/`:

```
~/.snag/
├── bin/                              ← symlinks to installed binaries (added to PATH)
│   ├── snag                          ← the snag binary itself
│   ├── ripgrep                       → ../Cellar/ripgrep/15.1.0/bin/rg
│   ├── myip                          → ../Cellar/myip/1.0.1/bin/myip
│   └── ...
├── Cellar/                           ← per-package, per-version install dirs (global)
│   ├── ripgrep/
│   │   └── 15.1.0/
│   │       ├── bin/rg
│   │       ├── README.md
│   │       └── ...
│   ├── myip/
│   │   └── 1.0.1/
│   │       └── bin/myip
│   └── ...
├── venvs/                            ← isolated environments
│   └── myproject/
│       ├── bin/                      ← venv's own symlinks (prepended to PATH when active)
│       ├── Cellar/                   ← venv's own package installs
│       └── installed.json            ← venv's install ledger
├── registry.json                     ← cached copy of Formula/registry.json
└── installed.json                    ← global install ledger (explicit vs dependency)
```

The Cellar pattern is borrowed from Homebrew. Multiple versions of the same package can coexist on disk, but only one is symlinked at a time — `installed_version()` returns the alphabetically-last version directory.

## Registry format

The source of truth is [`Formula/registry.json`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/Formula/registry.json) at the repo root. `snag update` fetches it to `~/.snag/registry.json`.

```json
{
  "version": "1",
  "snag_version": "1.1.0-ingrid",
  "snag_sha256": "8685b0af...",
  "updated": "2026-05-11",
  "packages": {
    "myip": { "name": "myip", "version": "1.0.1", "url": "...", "sha256": "...", "depends_on": ["snagtools"] },
    "ripgrep": {
      "name": "ripgrep", "version": "15.1.0",
      "auto_bump": { "github_repo": "BurntSushi/ripgrep" },
      "binaries": ["rg"],
      "platforms": {
        "darwin-arm64":  { "url": "...", "sha256": "..." },
        ...
      }
    }
  }
}
```

### Top-level fields

| Field | Purpose |
|---|---|
| `version` | Schema version. Bump if the format changes incompatibly. |
| `snag_version` | Human-readable release name (e.g. `"1.1.0-ingrid"`). Display-only; kept for backwards compatibility with old binaries that don't yet understand `snag_sha256`. |
| `snag_sha256` | SHA256 of the current `bin/snag`. The primary self-update trigger — the running binary computes its own hash at startup and compares; if different, it downloads the new binary. Updated automatically by the `sync-snag.yml` Action on every push to `bin/snag`. |
| `updated` | Date of last registry change (set by `bump.rb`, `build.rb`, and the build-shortcut workflow). |
| `packages` | Map of package name → entry. |

### Per-package fields

| Field | Required | Purpose |
|---|---|---|
| `name` | yes | Display name (matches the key). |
| `version` | yes | Version string. Compared as exact strings. |
| `description` | yes | Shown in `snag info` and `snag search`. |
| `homepage` | recommended | URL shown in `snag info`. |
| `url` + `sha256` | one or the other | For universal/script packages. |
| `platforms` | one or the other | For binary packages. Keys are `darwin-arm64`, `darwin-x86_64`, `linux-x86_64`, `linux-arm64`. Each value has `url` + `sha256`. |
| `binaries` | optional | Explicit list of files to symlink. Used when the tarball doesn't have a `bin/` subdirectory (e.g. third-party wraps). |
| `depends_on` | optional | List of other registry package names to install first. |
| `auto_bump` | optional | `{ "github_repo": "owner/repo" }` enables `bump.rb` to refresh this package weekly. |

## Install flow

`snag install ripgrep` walks through:

1. **Parse args** — handle `package@version` syntax, return early on typo (with did-you-mean suggestion).
2. **Resolve deps** — `resolve_deps()` does a DFS through `depends_on`, detects cycles, returns a topologically-sorted list (deps first, target last).
3. **Install each in order** — for each, `install_resolved()`:
   1. Looks up the package in the registry.
   2. Picks `pkg["url"]` (universal) or `pkg["platforms"][PLATFORM]` (binary). Bails out cleanly if the platform isn't supported.
   3. Skips if already installed at the right version (still updates the ledger if reason changed, e.g. dep → explicit).
   4. Downloads to a temp file, computes SHA256, compares against the registered SHA. Aborts on mismatch.
   5. Extracts with `tar -xzf <archive> -C <dest_dir> --strip-components=1`.
   6. Symlinks files in `bin/` (default) or `binaries` (if specified) into `~/.snag/bin/`.
   7. Records the install in `installed.json` as `explicit` or `dependency`.

## Uninstall flow

`snag uninstall myip`:

1. Removes the symlinks listed in `binaries` (or everything in `bin/`).
2. `rm -rf ~/.snag/Cellar/myip/`.
3. Removes the ledger entry.
4. Calls `find_orphans()` — walks the dep tree of every still-installed *explicit* package; collects names into a `needed` set; returns dep-marked packages not in that set.
5. If orphans exist, prompts to remove them in a batch.

`snag autoremove` is the same orphan logic without an inline package being uninstalled — useful for cleanup after declining the prompt.

## Self-update flow

`snag update`:

1. **Refresh registry** — `curl -fsSL` (with `Cache-Control: no-cache` headers) fetches the registry JSON to a temp file, validates JSON, replaces `~/.snag/registry.json`.
2. **Compare hashes** — read `snag_sha256` from the registry; compare to `SNAG_CONTENT_HASH`, which is `Digest::SHA256.file(__FILE__).hexdigest` computed at startup. If the registry has no `snag_sha256` (old registry), falls back to comparing `snag_version` strings for backwards compatibility.
3. **Self-update if different** — `curl -fsSL` the new `bin/snag`, replace `__FILE__`, chmod 0755.
4. **Upgrade installed packages** — for each package in Cellar whose registered version differs from the local one, capture the install reason from the ledger, uninstall, and reinstall (preserving the reason).

The hash approach means `SNAG_VERSION` is purely cosmetic — bumped only for named releases. Every push to `bin/snag` on the `latest` branch is automatically picked up by users on the next `snag update`, with no manual version bump required. The `sync-snag.yml` GitHub Action keeps `snag_sha256` in `registry.json` in sync.

## URL choices

Snag uses `https://raw.githubusercontent.com/.../refs/heads/latest/...` for the registry and binary, *not* the shorter `latest` shorthand. The shorter URL hits a different CDN cache slot that's much more aggressively cached; the `refs/heads/latest` form is more responsive.

## Install ledger (`installed.json`)

```json
{
  "myip":      { "version": "1.0.1", "installed_as": "explicit" },
  "snagtools": { "version": "1.0.1", "installed_as": "dependency" }
}
```

`installed_as` is either:

- `explicit` — user ran `snag install <name>` directly
- `dependency` — installed because something else depended on it

The `mark_installed()` helper has a one-way ratchet: dep → explicit is allowed (user asked for it directly later), but explicit → dep is not (we don't downgrade an explicit install just because another package later mentioned it as a dep).

### Backfill / migration

Pre-existing installations from before the ledger existed get a one-time migration on snag startup: every package found in Cellar but not in the ledger is marked `explicit` (so legacy installs are never auto-orphaned). After that, the ledger is the source of truth.

## SHA256 verification

Every download — registry, binary, package tarball — has a known-good hash either in the registry (for packages) or computed live (for the registry itself). Snag's verification:

1. Save the downloaded bytes to a temp file.
2. Hash the file.
3. Compare to the expected SHA.
4. On mismatch, print the expected and actual hashes and abort. The temp file is removed; nothing gets installed.

The `bin/snag` binary itself is **not** SHA-verified during self-update — the integrity rests on TLS and GitHub's servers. See [SECURITY.md](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/SECURITY.md) for the full threat model.

## Reproducible builds

[`build.rb`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/build.rb) normalizes file timestamps with `File.utime(0, 0, f)` before tar so the same source produces byte-identical tarballs every time. This means re-running `build.rb` after a change shows a different SHA only if the source actually changed, not because of metadata noise. The resulting SHA is what gets pinned in the registry.

The build-shortcut workflow uses a similar idea via static linking and `-O2` consistency, though byte-for-byte reproducibility across CI runs isn't a strict v1 goal — we build once per release and pin that SHA.

## Auto-bump pipeline

[`bump.rb`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/bump.rb) iterates registry packages with `auto_bump` blocks, hits `api.github.com/repos/<repo>/releases/latest`, compares the tag (with leading `v` stripped) against the registered `version`, and on difference rewrites every URL in the entry by string-substituting old version → new, then re-fetches each tarball to compute fresh SHAs.

The [bump.yml workflow](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/.github/workflows/bump.yml) runs that script weekly on a `cron: '0 12 * * 1'` schedule, then opens a PR if anything changed. Auth uses `secrets.BUMP_PAT || secrets.GITHUB_TOKEN`.

## Venv isolation

Each venv is a self-contained subtree under `~/.snag/venvs/<name>/` with its own `bin/`, `Cellar/`, and `installed.json`. When a venv is active (indicated by the `SNAG_VENV` environment variable), all path-resolution helpers return venv-local paths:

```ruby
def effective_bin    = active_venv ? File.join(SNAG_VENVS, active_venv, "bin")    : SNAG_BIN
def effective_cellar = active_venv ? File.join(SNAG_VENVS, active_venv, "Cellar") : SNAG_CELLAR
def effective_installed = active_venv ? File.join(SNAG_VENVS, active_venv, "installed.json") : INSTALLED_PATH
```

Every `cmd_*` function uses these helpers, so `install`, `uninstall`, `list`, `upgrade`, `cleanup`, `doctor`, etc. automatically operate on whichever context is active — no special-casing needed in each command.

### Activation mechanism

Since a child process cannot modify the parent shell's environment, activation is handled via the `eval` pattern. When the shell function (added to `.zshrc`/`.bashrc` by the installer or `snag venv install-shell`) intercepts `snag venv activate <name>`, it runs:

```bash
eval "$(command snag venv activate <name> --shell-eval)"
```

The `--shell-eval` flag makes snag print shell code instead of human output:

```sh
export SNAG_VENV="myproject"
export SNAG_VENV_PREV_PATH="$PATH"
export PATH="/Users/you/.snag/venvs/myproject/bin:$PATH"
```

Deactivation reverses this by restoring `SNAG_VENV_PREV_PATH` and unsetting `SNAG_VENV`.

The global `SNAG_HOME`, `SNAG_BIN`, `SNAG_CELLAR` constants remain untouched — they are used by the venv machinery itself and by operations that must always operate on the global state (registry, self-update, the `snag` binary, aliases).

## What's *not* in scope

- **Windows.** Different filesystem semantics, no symlinks without admin, different shells. WSL works because it's Linux.
- **Privilege escalation.** Snag never asks for sudo. Packages that need root to function are out of scope; if you want to run something as root, install it normally and snag-install a wrapper.
- **Dynamic linking against system libs that vary.** All third-party wraps target static or musl-static builds where possible.
- **Caching tarballs offline.** Each install hits the network. Snag could grow a download cache later, but it doesn't have one now.
- **Multiple versions active simultaneously.** You can have multiple in Cellar (until `snag cleanup` runs), but the `bin/` symlink only ever points at one.
