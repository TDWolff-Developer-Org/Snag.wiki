# Packages

The current registry. Run `snag list` to see what you have installed, `snag search <query>` to filter, `snag info <package>` for full details on any one of them.

| Package | Type | Platforms | Source | Auto-bumped |
|---|---|---|---|---|
| [myip](#myip) | script (Ruby) | universal | in-house | no |
| [snagtools](#snagtools) | script (Ruby) | universal | in-house | no |
| [ripgrep](#ripgrep) | binary | macOS + Linux | upstream wrap | yes |
| [bat](#bat) | binary | macOS + Linux | upstream wrap | yes |
| [fd](#fd) | binary | macOS-arm64 + Linux | upstream wrap | yes |
| [zig](#zig) | binary | macOS + Linux | upstream wrap | yes |
| [shortcut](#shortcut) | binary | Linux only | in-house | no |

## In-house packages

### `myip`

Detailed local and public IP info — interfaces, default gateway, ISP, geolocation, DNS servers, Wi-Fi SSID. Cross-platform (macOS uses `route`/`scutil`/`networksetup`; Linux uses `ip route`/`/etc/resolv.conf`/`nmcli`/`iwgetid` with graceful fallback).

```bash
snag install myip
myip
```

Sample output:

```
  Local Network
  ────────────────────────────────────────
  Hostname              your-machine.local
  Local IP (en0)        10.0.0.42
  Default interface     en0

  Public IP
  ────────────────────────────────────────
  Public IP             203.0.113.5
  ISP / Org             Your ISP, Inc.
  City                  San Diego
  Region                California
  Country               United States
  ...

  DNS Servers
  ────────────────────────────────────────
  Primary DNS           1.1.1.1 (Cloudflare)
  DNS 2                 8.8.8.8 (Google)

  Connection
  ────────────────────────────────────────
  Wi-Fi SSID            MyNetwork
  Type                  Wi-Fi
```

Depends on `snagtools` (registry-level dependency, demonstrating snag's `depends_on` resolution).

### `snagtools`

A small developer toolkit with three subcommands:

```bash
snagtools cat <file>    # syntax-highlighted file viewer
snagtools json [file]   # JSON pretty-printer / validator (reads stdin if no file)
snagtools hex <file>    # colored hex dump
```

`cat` highlights Ruby, Python, JS, TS, Shell, JSON, YAML, HTML, CSS, diff, Markdown, SQL, Rust, Go, C/C++. Flags: `-n`/`--numbers` for line numbers, `--plain` to disable highlighting.

`json` validates JSON and pretty-prints with colorized strings/numbers/booleans. `--validate` reports validity without printing. `-c`/`--compact` outputs minified JSON.

`hex` dumps any binary in 16-byte rows with byte coloring (printable ASCII / control / extended) and a side ASCII gutter.

```bash
snagtools cat -n shortcut.c
snagtools json --validate registry.json
curl -s https://api.github.com/repos/BurntSushi/ripgrep/releases/latest | snagtools json
snagtools hex /usr/bin/ls
```

## Third-party binary wraps

These point at official upstream releases — snag downloads, SHA-verifies, extracts, and symlinks. The bytes you run are exactly what upstream published.

### `ripgrep`

Recursive line-oriented search with regex support — much faster than `grep`. Upstream: [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep). Platforms: darwin-arm64, darwin-x86_64, linux-x86_64, linux-arm64.

```bash
snag install ripgrep
rg "TODO" .              # search current dir
rg -t ruby "def "        # only Ruby files
rg --json "pattern"      # JSON output for tooling
```

### `bat`

A `cat` clone with syntax highlighting and Git integration. Upstream: [sharkdp/bat](https://github.com/sharkdp/bat). Platforms: darwin-arm64, darwin-x86_64, linux-x86_64, linux-arm64.

```bash
snag install bat
bat README.md
bat --diff old.txt new.txt
```

### `fd`

A simple, fast, user-friendly alternative to `find`. Upstream: [sharkdp/fd](https://github.com/sharkdp/fd). Platforms: darwin-arm64, linux-x86_64, linux-arm64. **Note:** upstream doesn't ship a darwin-x86_64 build, so Intel Macs will see "not available for darwin-x86_64."

```bash
snag install fd
fd '\.rb$' .             # find Ruby files
fd -e md                 # find markdown files
```

### `zig`

The Zig programming language and compiler toolchain. Upstream: [ziglang/zig](https://github.com/ziglang/zig). Platforms: darwin-arm64, darwin-x86_64, linux-x86_64, linux-arm64. Ships as `.tar.xz` (snag handles this automatically).

```bash
snag install zig
zig version          # → 0.14.0
zig build-exe main.zig
zig test mylib.zig
```

No dependencies.

## Linux-only

### `shortcut`

Create a Linux `.desktop` start-menu entry from one command. Built from `examples/shortcut/shortcut.c` in this repo via the [build-shortcut GitHub Action](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/.github/workflows/build-shortcut.yml).

```bash
shortcut <exec_path> <name> [icon_path]
```

Examples:

```bash
shortcut /usr/bin/firefox "Firefox Browser"
shortcut /opt/myapp/bin/myapp "My App" /opt/myapp/icon.png
```

Writes `~/.local/share/applications/<sanitized-name>.desktop` so the entry appears in the GNOME / KDE / etc. application launcher. Most modern desktops pick it up within seconds; older ones may need:

```bash
update-desktop-database ~/.local/share/applications
```

Mac users running `snag install shortcut` get a clear "not available for darwin-arm64" error — this package is Linux-only by design.

## Auto-bumped packages

`ripgrep`, `bat`, and `fd` carry an `auto_bump` block in the registry pointing at their upstream GitHub repo. A weekly GitHub Action ([bump.yml](https://github.com/TDWolff-Developer-Org/Snag/blob/latest/.github/workflows/bump.yml)) checks each upstream's `releases/latest` API endpoint, rewrites URLs and SHA256s when something new shows up, and opens a PR with the diff. Merging the PR ships the bump to all users on their next `snag update`.

See **[Authoring Packages](Authoring-Packages)** for how to add `auto_bump` to your own packages.
