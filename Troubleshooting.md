# Troubleshooting

Most issues fall into one of these buckets. Start by running `snag doctor` — it surfaces the common ones without you having to think.

## `snag: command not found` after installing

The installer added `~/.snag/bin` to PATH in your shell config, but the change doesn't apply to the *current* shell session because `bash -c "$(curl ...)"` runs in a subshell — and a subshell can't modify the parent's environment.

Three fixes, any of which works:

```bash
# Option A: open a new terminal — next session picks up the new PATH automatically
# Option B: source the rc file
source ~/.bashrc            # or ~/.zshrc, etc.
# Option C: export it manually for now
export PATH="$HOME/.snag/bin:$PATH"
```

The PATH line is permanent — only the current shell needs the nudge.

## `snag update` says "up to date" but the registry on GitHub clearly has a newer version

GitHub's raw-content CDN (Fastly) caches files aggressively and *ignores* client-supplied `Cache-Control: no-cache` headers. Different request fingerprints (browser vs curl, different curl invocations) can hit different cache slots holding different versions of the same URL.

This usually resolves itself in a few minutes when the CDN cache rolls. If you want to verify what GitHub is currently serving to *your* curl:

```bash
curl -s https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/Formula/registry.json | grep snag_version
curl -s https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/bin/snag      | grep '^SNAG_VERSION'
```

If those values match what your local snag thinks they are, snag is correctly reporting "up to date" — the CDN just hasn't caught up yet.

To poll until it does, then auto-trigger an update:

```bash
until curl -s https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/Formula/registry.json \
  | grep -q '"snag_version": "1.2.3"'; do sleep 10; done && snag update
```

## `snag install <pkg>` says "not available for darwin-x86_64" (or similar)

The package's registry entry doesn't list your platform. Run `snag info <pkg>` to see the full platform list. For some packages this is genuine — `fd` upstream doesn't ship a darwin-x86_64 build, for example. For others, you might need to wait for the maintainer to add your platform.

Mac users hitting this on `shortcut` will see it: that package is Linux-only by design.

## SHA256 mismatch on install

```
✗ SHA256 mismatch!
  Expected: <hash from registry>
  Got:      <hash that was downloaded>
```

This means the bytes snag downloaded don't match what the registry said they should be. Three possibilities:

1. **CDN serving a stale tarball after the registry was bumped** — wait a few minutes and retry.
2. **A man-in-the-middle is rewriting the download** — unlikely with HTTPS, but theoretically possible. Check your network.
3. **The registry has the wrong SHA** — open an issue with the package name and the "Got:" hash from the error.

In all cases, the partial install is rolled back automatically. Nothing got installed.

## "Could not self-update: …" warnings

The registry refresh succeeded but downloading the new `bin/snag` failed. Likely causes:

- **Network blip** — try again.
- **CDN serving the old binary even though `snag_version` shows the new one** — the timing window when the registry is fresh but the binary isn't. Wait a few minutes and retry; eventually both URLs will catch up.
- **`__FILE__` not writable** — if you somehow installed snag as another user, your current user can't overwrite the file. Reinstall via the installer one-liner.

## `snag` runs an old version even after `snag update` claims success

Two sub-cases:

**Case A: registry says snag is up to date but it isn't.** Your local `~/.snag/bin/snag` and the one on GitHub are different versions, but the registry's `snag_version` matches one of them, so `snag update` doesn't think there's anything to do. Verify with:

```bash
grep '^SNAG_VERSION' ~/.snag/bin/snag
curl -s https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/Formula/registry.json | grep snag_version
```

If the registry's `snag_version` is wrong, that's a registry bug. If they match and your local copy is older, file an issue or reinstall via the installer one-liner.

**Case B: you have multiple snag binaries on PATH.** Run `which -a snag`. Maybe you previously installed snag somewhere else (Homebrew? `~/.local/bin`?) and that's what's executing first. Reorder your PATH or remove the stray copy.

## `snag install` succeeded but the binary isn't on PATH

`snag list` shows the package, but `<pkg>` isn't found when you try to run it. Causes:

- **Symlink wasn't created** because the tarball didn't have the expected layout. Check `~/.snag/Cellar/<pkg>/<version>/bin/` for the binary. If it's missing, the tarball might lack a `bin/` directory and the registry entry needs a `binaries: [...]` field.
- **Broken symlink** — `snag doctor` will flag this. Run `snag cleanup` to prune broken symlinks.
- **Reinstall** is usually the fastest fix:
  ```bash
  snag uninstall <pkg> && snag install <pkg>
  ```

## "Are you trying to install …?" suggestion is wrong / missing

The Levenshtein-distance threshold scales with input length: typos within `[name.length / 2, 3].max` of an actual package name trigger a suggestion. If you typed something wildly different (like `snag install httpd`), no suggestion fires — snag suggests `snag search` instead.

There's no way to bypass the suggestion; it's purely informational.

## `myip` doesn't show Wi-Fi SSID on Linux

`myip` tries `nmcli` first, then `iwgetid` for the SSID. If neither tool is on PATH (some minimal Linux installs / containers / servers without NetworkManager or wireless-tools), the SSID line is gracefully skipped and you see "Type: Ethernet / wired" or "Wi-Fi (SSID unavailable)" depending on whether any wireless interface exists.

Install one of them to enable SSID detection:

```bash
sudo apt install network-manager     # provides nmcli (Ubuntu/Debian)
sudo apt install wireless-tools      # provides iwgetid
```

## Bump workflow opened a PR I don't want to merge

If `bump.rb` produced a bump that breaks something (upstream's URL pattern changed, a SHA you can't verify, etc.), just close the PR. The next weekly run will try again. To temporarily disable auto-bump for one package, remove its `auto_bump` block until you're ready.

## Permission denied writing `~/.snag/bin/snag`

`snag update` needs write access to its own binary file. If the install ended up owned by another user (e.g. you ran the installer with `sudo` for some reason), this won't work. Reinstall as your normal user — snag never needs sudo for anything.

## Nothing helped — start fresh

```bash
snag self-uninstall                                                  # removes ~/.snag and PATH lines
exec $SHELL                                                          # reload PATH
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/TDWolff-Developer-Org/Snag/refs/heads/latest/install.sh)"
```

You'll re-fetch the latest snag binary and a fresh registry. Ledger and Cellar are empty.
