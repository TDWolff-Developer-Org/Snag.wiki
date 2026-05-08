# Authoring Packages

Three flavors, in order of effort:

1. **Universal script** — Ruby / Python / Bash, one tarball, one URL, one SHA. (myip, snagtools)
2. **Third-party binary wrap** — point at someone else's GitHub release. Add `auto_bump` and forget about it. (ripgrep, bat, fd)
3. **Compiled-from-source binary** — your own C/Go/Rust. Build pipeline lives in `.github/workflows/`. (shortcut)

## 1. Universal script

The simplest case. Your script runs anywhere with the right interpreter.

### Layout

```
examples/
└── mypackage/
    └── mypackage     ← your script with valid shebang
```

The filename inside the directory becomes the binary name on PATH. Make sure it has a shebang (`#!/usr/bin/env ruby`, `#!/usr/bin/env bash`, etc.) and is committed without execute-bit problems.

### Build

```bash
ruby build.rb mypackage
```

This:

- Stages files into `mypackage-1.0.0/bin/mypackage`
- Normalizes timestamps for reproducibility (`File.utime(0, 0, f)`)
- Tarballs to `dist/mypackage-1.0.0.tar.gz`
- Computes the SHA256 and patches `Formula/registry.json`

### Registry entry

```json
"mypackage": {
  "name": "mypackage",
  "version": "1.0.0",
  "description": "Does something useful",
  "homepage": "https://github.com/TDWolff-Developer-Org/Snag",
  "url": "https://github.com/TDWolff-Developer-Org/Snag/releases/download/mypackage-1.0.0/mypackage-1.0.0.tar.gz",
  "sha256": "PLACEHOLDER"
}
```

`build.rb` fills in the SHA. The URL is constructed by you and matches the GitHub Release tag you'll create next.

### Release

```bash
gh release create mypackage-1.0.0 \
  dist/mypackage-1.0.0.tar.gz \
  --title "mypackage 1.0.0"

git add Formula/registry.json examples/mypackage/
git commit -m "Add mypackage 1.0.0"
git push
```

> **Never reuse a release tag.** GitHub's release CDN caches asset bytes by URL forever. If you need to change the tarball, bump the version and create a new release.

Users get the new package on their next `snag update`.

## 2. Third-party binary wrap

When some other project already publishes per-platform tarballs on GitHub Releases (ripgrep, bat, fd, fzf, gh, lazygit, eza, zoxide, jq…), you can wrap them in your registry without hosting anything yourself.

### Anatomy

```json
"ripgrep": {
  "name": "ripgrep",
  "version": "15.1.0",
  "description": "Recursive search with regex support",
  "homepage": "https://github.com/BurntSushi/ripgrep",
  "auto_bump": { "github_repo": "BurntSushi/ripgrep" },
  "binaries": ["rg"],
  "platforms": {
    "darwin-arm64":  { "url": "...", "sha256": "..." },
    "darwin-x86_64": { "url": "...", "sha256": "..." },
    "linux-x86_64":  { "url": "...", "sha256": "..." },
    "linux-arm64":   { "url": "...", "sha256": "..." }
  }
}
```

### Why each field matters

- **`platforms`** — replaces top-level `url` + `sha256` for binary packages. snag's `current_platform` (computed from `uname -s` + `uname -m`) picks the matching key. If your platform isn't in the map, snag prints "not available for `<platform>`" and exits.
- **`binaries`** — explicit list of files to symlink. Use this when the upstream tarball doesn't have a `bin/` subdirectory. ripgrep's tarball is structured `ripgrep-X.Y.Z-aarch64-apple-darwin/rg` (binary at top level), so we say `"binaries": ["rg"]`. Without `binaries`, snag falls back to scanning `bin/` (the convention universal scripts use).
- **`auto_bump`** — wires this package into the weekly auto-bump pipeline. See below.

### Computing SHAs without downloading anything to disk

```bash
RG_VERSION=15.1.0
for triple in "aarch64-apple-darwin" "x86_64-apple-darwin" "x86_64-unknown-linux-musl" "aarch64-unknown-linux-gnu"; do
  url="https://github.com/BurntSushi/ripgrep/releases/download/${RG_VERSION}/ripgrep-${RG_VERSION}-${triple}.tar.gz"
  printf "%-35s " "$triple"
  curl -sL "$url" | shasum -a 256 | awk '{print $1}'
done
```

Paste the resulting hashes into the registry entry.

### Auto-bump

If the package has `auto_bump`, [`bump.rb`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/bump.rb):

1. Hits `https://api.github.com/repos/<github_repo>/releases/latest`
2. Strips a leading `v` from the tag if present
3. Compares against `version` in the registry
4. If different, rewrites every URL by string-substituting old version → new, re-fetches each tarball, hashes it, and updates the entry
5. Bumps the `version` field

Run it locally any time:

```bash
ruby bump.rb
```

The weekly [`bump.yml`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/.github/workflows/bump.yml) runs it every Monday at 12:00 UTC, then opens a PR if the registry changed. Set `BUMP_PAT` as a repo secret if your org's default `GITHUB_TOKEN` can't open PRs.

### Constraints to know

- `bump.rb` does literal string replacement of the version in URLs. If your package's URL has version-shaped substrings *outside* the version itself (uncommon), the substitution will misfire. Workaround: don't add `auto_bump` and bump manually.
- Auto-bump won't *add* a new platform that didn't exist before — only refreshes the platforms already in the entry. If upstream starts shipping a new arch, add that platform manually.
- Auto-bump doesn't follow tag-name convention changes. If a project switches from `v1.0.0` to `1.0.0` (or vice versa) between releases, you'll see all four URLs 404 and the script will leave the package at the prior version.

## 3. Compiled-from-source binary

When the source lives in this repo and you need to produce per-platform binaries, the build pipeline lives in a GitHub Actions workflow. The shipped example is `shortcut`:

- Source: [`examples/shortcut/shortcut.c`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/examples/shortcut/shortcut.c)
- Workflow: [`.github/workflows/build-shortcut.yml`](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/.github/workflows/build-shortcut.yml)

### Pattern

The workflow triggers on tag pushes matching `<package>-*` (e.g. `shortcut-1.0.0`):

```yaml
on:
  push:
    tags:
      - 'shortcut-*'
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to build'
        required: true
        default: '1.0.0'
```

It then:

1. Installs cross-compilers (`apt-get install -y gcc-aarch64-linux-gnu`)
2. Builds for each platform with appropriate compiler + flags
3. Tars each as `<pkg>-<version>-<platform>.tar.gz` with the binary at `bin/<pkg>` inside
4. Computes SHA256s
5. Creates a GitHub Release and uploads the tarballs
6. Patches `Formula/registry.json` with new URLs/SHAs and opens a PR

### Tarball layout requirement

Snag extracts tarballs with `tar -xf <archive> -C <dest_dir> --strip-components=1` (compression auto-detected, so both `.tar.gz` and `.tar.xz` work), then either reads `bin/` (default) or the `binaries` list (if specified). The cleanest layout for our own builds is:

```
mypackage-1.0.0-linux-x86_64/
└── bin/
    └── mypackage
```

After strip-components=1, the binary lands at `<dest_dir>/bin/mypackage` and gets symlinked into `~/.snag/bin/`. No `binaries` field needed.

### Releasing

```bash
git tag mypackage-1.2.3
git push --tags
```

The workflow runs, the release shows up, the auto-PR for the registry update arrives — merge it and you're done.

## Dependencies

Any package can declare deps:

```json
"depends_on": ["snagtools"]
```

`snag install yourpkg` resolves the dep tree topologically (deps first, target last), installs each in order, and skips anything already at the right version. Cycles are detected before any download starts. Missing-from-registry deps fail with a clear error.

The install ledger (`~/.snag/installed.json`) records each package's reason — `explicit` (user asked) or `dependency` (resolved during another install). This drives `snag autoremove` and the `[dep]` tag in `snag list`.

## Versioning conventions

- Strict semver works (`1.2.3`).
- Letter suffixes are fine (`1.0.3-beta`, `1.0.3-laf`). snag does string equality, not semver comparison.
- For auto-bumped third-party packages, the version is whatever's after the optional `v` in upstream's tag.
- Bumping `snag` itself: change `SNAG_VERSION` in `bin/snag` *and* the top-level `snag_version` in `Formula/registry.json`. The registry's `snag_version` is what `snag update` uses to decide whether to self-update.

## Releasing checklist

1. Write/update the source.
2. Bump the version (in code where applicable + in the registry entry).
3. Run `ruby build.rb <pkg>` (script packages) or push a `<pkg>-<ver>` tag (binary packages with workflows).
4. Make sure SHAs in the registry are real (not `PLACEHOLDER`).
5. Push `latest`. Wait for CDN.
6. `snag update && snag install <pkg>` to verify.
