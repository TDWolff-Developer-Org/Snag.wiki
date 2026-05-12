# Commands

Full reference for every `snag` subcommand. Run `snag help` for a quick listing in your terminal.

## `snag install <package>`

Download, verify, extract, and symlink a package. If the package has dependencies, they're resolved and installed first.

```bash
snag install ripgrep
```

### Pin a specific version

```bash
snag install snagtools@1.0.1
```

If the requested version isn't the registered one, snag prints the available version and exits without installing. Multiple-version coexistence isn't supported — the latest registered version is always what gets symlinked.

### Dependency resolution

If `ripgrep` declares `depends_on: ["snagtools"]`, then `snag install ripgrep` will install `snagtools` first, then `ripgrep`. Output looks like:

```
ripgrep depends on: snagtools

==> Installing snagtools 1.0.1
...
✓ snagtools 1.0.1 installed successfully!
==> Installing ripgrep 15.1.0
...
✓ ripgrep 15.1.0 installed successfully!
```

Already-satisfied deps are skipped silently. Cycles are detected before any download starts; missing-from-registry deps fail clearly.

### Did-you-mean suggestions

```bash
$ snag install snadtools
✗ Package 'snadtools' not found.

  Are you trying to install snagtools?
  Run: snag install snagtools
```

The Levenshtein-based suggestion only fires when the typo is close enough; otherwise snag points you at `snag search`.

## `snag uninstall <package>`

Remove a package's symlinks and store directory. Aliases: `snag remove`, `snag rm`.

```bash
snag uninstall myip
```

If the package was a dependency for another and that package was just uninstalled, you'll be prompted:

```
Orphaned dependencies (no longer needed): snagtools — Remove them too? [y/N]
```

Saying yes removes the orphans in a batch. Saying no leaves them in place; run `snag autoremove` later to clean up.

## `snag upgrade [package]`

Upgrade one package, or all installed packages if no name is given.

```bash
snag upgrade ripgrep   # one package
snag upgrade           # everything outdated
```

Internally this is uninstall+reinstall of the new version. The install reason (`explicit` vs `dependency`) is preserved across the upgrade, so a package that was originally a dep stays tagged as a dep.

## `snag outdated`

List installed packages that have newer versions in the registry. No changes made.

```
Outdated packages: (2)

  ripgrep            14.1.1 → 15.1.0
  bat                0.25.0 → 0.26.1

  Run snag upgrade to update all, or snag upgrade <package> for one.
```

## `snag list`

List installed packages. Aliases: `snag ls`. Packages installed as dependencies show a `[dep]` tag.

```
Installed packages: (3 total)

  myip               1.0.1
  ripgrep            15.1.0
  snagtools          1.0.1 [dep]
```

## `snag search [query]`

Search the registry by name or description (case-insensitive substring). Results show version and an `[installed]` tag if applicable. Omit the query to list every available package.

```bash
snag search                    # list all available packages
snag search ip
snag search "syntax highlight"
```

## `snag info <package>`

Show full package details — description, version, homepage, dependencies, type (`script` or `binary`), supported platforms, and the URL + SHA256 that would be fetched on your platform.

```
  ripgrep
  ───────
  Description : Recursive line-oriented search with regex support — like grep, but faster
  Version     : 15.1.0
  Homepage    : https://github.com/BurntSushi/ripgrep
  Depends on  : none
  Type        : binary
  Platforms   : darwin-arm64, darwin-x86_64, linux-x86_64, linux-arm64
  URL         : https://github.com/BurntSushi/ripgrep/releases/download/15.1.0/ripgrep-15.1.0-aarch64-apple-darwin.tar.gz
  SHA256      : 378e973289176ca0c6054054ee7f631a065874a352bf43f0fa60ef079b6ba715
  Installed   : 15.1.0
```

If the package isn't available for your current platform, you'll see "Not available for `<platform>`" instead of the URL/SHA.

## `snag update`

The one-stop refresh:

1. Fetches the latest registry from GitHub
2. Compares `snag_sha256` in the registry against the running binary's SHA256 (computed at startup); downloads + replaces `bin/snag` if they differ
3. For each installed package whose registered version is newer than the local one, uninstalls and reinstalls (preserving install reason)

```
==> Updating package registry
✓ Registry updated

==> Checking for snag updates
✓ snag 1.1.0-ingrid +8685b0a is up to date

==> Upgrading installed packages
✓ ripgrep 15.1.0 is up to date
⚠ bat 0.25.0 → 0.26.1
==> Uninstalling bat 0.25.0
...
✓ 1 package(s) upgraded.
```

When an update is available the output shows the short hash before and after:
```
  Updating snag +8685b0a → +a1b2c3d
```

This is what you run on a regular cadence. There's no daemon; nothing happens unless you invoke it.

## `snag doctor`

Audit the install and report problems:

- Ruby installed
- `snag` binary executable
- `~/.snag/bin` in PATH
- Store directory exists
- Registry is present and valid JSON
- No broken symlinks in `~/.snag/bin`
- No dangling aliases (aliases whose package was uninstalled)
- Every installed package has binaries
- GitHub is reachable

Run after install or when something feels off.

## `snag cleanup [--dry-run]`

Four reclaim operations in one command:

1. **Old package versions** — for each package in the store, keep the latest version, delete older versions
2. **Broken symlinks** — remove dangling `~/.snag/bin/*` symlinks (excluding `snag` itself and alias symlinks)
3. **Dangling aliases** — remove alias symlinks whose target package was uninstalled; updates `~/.snag/aliases.json`
4. **Temp files** — wipe `~/.snag/*.tmp` from interrupted updates
5. **Old crash logs** — keep the 10 most recent reports in `~/.snag/logs/`, remove the rest

`--dry-run` previews everything without making changes. Output reports total bytes freed.

## `snag alias <package> <name>`

Create a short alias for any installed binary. The alias is a symlink in `~/.snag/bin/` pointing to the same store target as the original, so it's equally fast and survives upgrades (the original symlink is updated on upgrade, not the alias — run `snag unalias` + `snag alias` if you need to re-point after an upgrade that changed the binary path).

```bash
snag alias quickserve qs     # run 'qs' instead of 'quickserve'
snag alias ripgrep rg2       # extra name for rg
```

Output:

```
✓ qs → quickserve
  You can now run: qs
```

If the alias name already exists (as a package binary or an existing alias), snag errors without overwriting.

## `snag alias` / `snag aliases`

List all defined aliases, their targets, and whether each symlink is active or broken.

```
Aliases: (2 total)

  qs                 → quickserve [active]
  rg2                → ripgrep [active]
```

Run `snag alias` with no arguments or `snag aliases` — both do the same thing.

## `snag unalias <name>`

Remove an alias by name. Deletes the symlink and the entry from `~/.snag/aliases.json`.

```bash
snag unalias qs
```

> **Uninstall integration:** if you `snag uninstall quickserve` and you have aliases pointing to it, snag will prompt "Remove them too? [y/N]" before finishing. Saying no leaves them as broken symlinks; run `snag cleanup` or `snag unalias <name>` to tidy up later.

## `snag autoremove`

Remove packages that were installed as dependencies and are no longer required by any explicit package. Walks the dep tree of every still-installed explicit package; anything reachable is "needed" and stays. The rest gets a single confirmation prompt and then is removed.

```bash
snag uninstall myip      # decline the inline orphan prompt
snag autoremove          # later, clean up
```

If you have multiple explicit packages that share a dependency, autoremove correctly leaves the dep alone — it's only orphaned when *no* explicit package needs it.

## `snag venv`

Venvs (virtual environments) give each project its own isolated set of installed packages. When a venv is active, every snag command — `install`, `uninstall`, `list`, `upgrade`, `cleanup`, etc. — operates on that venv's `store/` and `bin/` instead of the global `~/.snag/` directories. The venv's `bin/` is prepended to PATH so its tools shadow global ones.

### Shell function requirement

Because a child process can't modify the parent shell's environment, `activate` and `deactivate` work through a shell function installed in your `.zshrc`/`.bashrc`. The installer adds it automatically. Existing installs can add it retroactively:

```bash
snag venv install-shell
source ~/.zshrc
```

### `snag venv new <name>`

Create a new isolated environment at `~/.snag/venvs/<name>/`.

```bash
snag venv new myproject
```

Creates `~/.snag/venvs/myproject/bin/`, `store/`, and `installed.json`. Does nothing else — no packages are installed.

### `snag venv activate <name>`

Activate a venv: prepend its `bin/` to PATH and set `SNAG_VENV=<name>` in the current shell session.

```bash
snag venv activate myproject
```

After activation, all snag commands route to the venv. The prompt or `snag list` will show `[venv: myproject]` as context. Restore with `snag venv deactivate`.

### `snag venv deactivate`

Deactivate the current venv and restore PATH.

```bash
snag venv deactivate
```

Returns to the global `~/.snag/` context.

### `snag venv list`

List all venvs. The active one is marked with a `*`.

```
Venvs: (2 total)

  * myproject  (active)
    oldproject
```

### `snag venv rm <name>`

Delete a venv and all its installed packages. Cannot remove the currently active venv — deactivate first.

```bash
snag venv rm oldproject
```

### `snag venv install-shell`

Append the venv shell function to your shell config files (`.zshrc`, `.bashrc`, `.bash_profile` — whichever exist). Skips files that already have it. Idempotent.

```bash
snag venv install-shell
source ~/.zshrc
```

### Example: isolated project workflow

```bash
# Create two venvs for two projects
snag venv new projectA
snag venv new projectB

# Set up projectA with older tools
snag venv activate projectA
snag install ripgrep@15.1.0
snag venv deactivate

# Set up projectB independently
snag venv activate projectB
snag install ripgrep          # latest version, isolated from projectA
snag venv deactivate

# Global snag is untouched by either
snag list    # shows global packages only
```

## `snag logs`

List crash reports saved to `~/.snag/logs/`. Snag writes a timestamped report whenever an unexpected error escapes to the top level — useful for diagnosing intermittent failures or bug reports.

```
Crash logs: (2 total)
  /Users/you/.snag/logs

  crash-2026-05-12T14-30-00.log  1.2 KB
  crash-2026-05-12T09-11-45.log  0.9 KB

  View a report: cat ~/.snag/logs/crash-<name>.log
  Clear all logs: snag cleanup
```

Each report includes the snag version, platform, Ruby version, the command that was run, the exception class and message, and a full backtrace. `snag cleanup` automatically prunes reports beyond the 10 most recent.

## `snag self-uninstall`

Completely remove snag from the system. Has a double-confirm prompt (initial yes, then "are you REALLY sure?") before doing anything. Removes:

- `~/.snag/` (snag binary, store, registry, install ledger)
- PATH entries from `.zshrc`, `.bashrc`, `.bash_profile`, and fish config

Aliased as `snag --uninstall` for symmetry with `--version`.

## `snag version`

Print version info, platform string, and key paths.

```
snag 1.1.0-ingrid +8685b0a [darwin-arm64]
Home     : /Users/you/.snag
Store    : /Users/you/.snag/store
Binary   : /Users/you/.snag/bin/snag
Platform : darwin-arm64
Venv     : none
```

The `+8685b0a` is the first 7 characters of the binary's SHA256 — it changes with every edit to `bin/snag`, so you can confirm a push landed by comparing hashes before and after. When a venv is active, `Store` shows the venv's store path and `Venv` shows the venv name.

Aliases: `snag --version`, `snag -v`.

## `snag help`

Print the full command list with descriptions and a few examples. Aliases: `snag --help`, `snag -h`. Running `snag` with no arguments prints help.
