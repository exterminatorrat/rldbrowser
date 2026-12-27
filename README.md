<p align="center">
  <img src="docs/assets/readme/mark.png" width="84" alt="RLD Browser icon">
</p>

<h1 align="center">RLD Browser</h1>

<p align="center">
  A quiet, native exam browser for macOS.<br>
  Locked down when it matters, out of the way the rest of the time.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#everything-it-does">Features</a> ·
  <a href="#live-proctor-console">Proctor Console</a> ·
  <a href="#private-by-default">Privacy</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#build-it-yourself">Build</a>
</p>

<p align="center">
  <a href="https://github.com/elevatesoft/rldbrowser/releases/latest"><img src="https://img.shields.io/github/v/release/elevatesoft/rldbrowser?style=flat-square&color=235DBC" alt="Latest release"></a>
  <a href="https://github.com/elevatesoft/rldbrowser/releases"><img src="https://img.shields.io/github/downloads/elevatesoft/rldbrowser/total?style=flat-square&color=235DBC" alt="Downloads"></a>
  <a href="https://github.com/elevatesoft/rldbrowser/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/elevatesoft/rldbrowser/ci.yml?style=flat-square&label=CI" alt="CI status"></a>
  <a href="#what-you-need"><img src="https://img.shields.io/badge/macOS-13%2B%20Apple%20Silicon-192230?style=flat-square" alt="macOS 13 and newer, Apple Silicon"></a>
  <a href="#everything-it-does"><img src="https://img.shields.io/badge/size-~3%20MB-1E7A56?style=flat-square" alt="About 3 MB"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-235DBC?style=flat-square" alt="MIT or Apache 2.0"></a>
</p>

RLD Browser (short for Rust LockDown Browser) is a native macOS exam browser built in Rust on top of `WKWebView` and Apple's Assessment framework. Instead of shipping a whole Chromium runtime, it stays a single ~3 MB app that opens quickly, reads the exam files your school already uses, and gets out of the way. Everything runs locally by default. When you want to watch a classroom, an optional self-hosted proctor server streams live cameras and screens to your browser and keeps nothing on disk.

## Everything it does

### Exam day, without the noise

- **One quiet window.** A 40 px chrome bar shows the exam title and site, with only the controls your exam allows: back and forward, reload, zoom, the accessibility panel, and **Quit Exam**. Everything else stays out of sight.
- **A real macOS assessment session.** Uses Apple's `AutomaticAssessmentConfiguration` (`AEAssessmentSession`) when available and falls back to a full kiosk presentation mode on builds without that entitlement.
- **Navigation that stays on task.** Allowed and blocked domains are enforced for every link and redirect. Popups, context menus, devtools, downloads, and escape shortcuts like `⌘Q`, `⌘H`, and `⌘W` are turned off, and the app menu is stripped in kiosk mode. A blocked page explains what happened without moving the layout around.
- **Setup checks and access codes.** Students see a preflight security check before the exam opens, pass through an access code prompt when the teacher enables one, and only then does the exam load.
- **Pinned reference tabs.** Teachers can add allowed reference pages as tabs, and students can drag them into the order they like.
- **The exam files you already have.** Opens Safe Exam Browser `.seb` files alongside native `.rld` and `.exam` TOML configs. Plain and gzipped `.seb` files work; password- or certificate-encrypted `.seb` configs aren't supported yet. Launch links use `rld://` (with `rustbrowser://` kept as an alias), and the [config builder](tools/config-builder/index.html) makes a new exam config in a browser tab.
- **Leaving takes a password.** A quit modal asks for the teacher's quit password before an exam closes, and the same password hashing is available from the command line.

<p align="center">
  <img src="docs/assets/readme/student-exam.png" width="760" alt="A single exam open in RLD Browser with the locked 40 px chrome bar">
</p>

<p align="center">
  <img src="docs/assets/readme/detail-access-code.png" width="205" alt="Enter access code screen">
  <img src="docs/assets/readme/detail-preflight.png" width="205" alt="Setup check passed screen">
  <img src="docs/assets/readme/detail-blocked.png" width="205" alt="Blocked page notice">
  <img src="docs/assets/readme/detail-quit.png" width="205" alt="Quit exam password prompt">
</p>

### Accessibility that stays inside the exam

- **Built-in accessibility panel.** Students can adjust zoom from 50% to 200%, turn on high contrast or reduced motion, switch reading tints (default, warm, high-contrast dark), use a line-focus ruler, and loosen text spacing, all without leaving the locked exam window.
- **Read aloud.** Optional text-to-speech reads selected text or page content at a speaking speed from 0.5× to 2.0×.
- **Per-exam accommodations.** Read aloud, dictation, and spell check are each controlled by exam policy, along with default tint, contrast, motion, line focus, and spacing settings. The accessibility bridge (`window.__examA11y`) is frozen on load and can be constrained per exam so it cannot be tampered with.

<p align="center">
  <img src="docs/assets/readme/accessibility.png" width="760" alt="The accessibility panel open over a locked exam">
</p>

### Live proctor console

- **Self-hosted classroom server.** `rld-proctor` serves a real-time web dashboard over a multiplexed binary WebSocket (`/ws/proctor`). Run it on a teacher's Mac or a Linux machine.
- **Cameras and screens together.** Webcam feeds sit beside zero-permission `WKWebView` screen snapshots, shown as a picture-in-picture tile on the grid and as a full 16:9 live view with the active domain in the Inspector.
- **Rooms and accounts.** Teacher accounts, multi-room management with short room codes like `K7M-92P`, and teacher-scoped isolation: one teacher cannot read, stream, or change another teacher's rooms.
- **Live exam settings.** Change allowed tabs, access code, exit password, and webcam, clipboard, display, download, or accessibility toggles from the console, and connected students pick up the change as they go. A remote unlock is there when someone needs back in.
- **Ready for a full room.** Adaptive frame rates where the student you're inspecting streams in full while background camera and screen tiles are throttled, remote session controls, and optional per-room student join tokens.

<p align="center">
  <img src="docs/assets/readme/proctor-console.png" width="760" alt="The live proctor console showing camera tiles and the student inspector">
</p>

### Small, native, and hard to get around

- **No Chromium, no Electron.** `WKWebView` does the rendering, so the app is about 3 MB, starts fast, and feels like a Mac app rather than a browser inside a browser.
- **Hardened for exam day.** Blocks debugger attachment (`ptrace(PT_DENY_ATTACH)`), virtual machines, runtime hooking and dylib injection, mirrored and secondary displays, and a denylist of screen-capture and remote-desktop apps. The pasteboard is cleared, `navigator.clipboard` is stubbed, and the app fails closed if a critical security check fails.
- **Native networking.** `https://` proctor servers go through macOS `NSURLSession` (TLS 1.3, HTTP/2 connection pooling, system Keychain trust); local `http://` servers use a lightweight keep-alive connection.
- **Private by default.** Student sessions use an ephemeral browser profile, downloads are blocked, and nothing is sent anywhere unless you point an exam at your own `rld-proctor` server. No telemetry, no analytics, and no student accounts.

| | **RLD Browser** | Safe Exam Browser | Respondus LockDown Browser |
| :--- | :--- | :--- | :--- |
| **App size** | **~3 MB** | ~150–250 MB | ~200–300 MB |
| **Web engine** | Native `WKWebView` | Chromium / WebKit | Chromium / Electron |
| **`.seb` config compatibility** | Yes (`.seb`, `.rld`, `.exam`) | Yes | No |
| **Built-in accessibility** | Yes (in-session panel) | Limited | No |
| **Live proctoring** | Self-hosted, zero-retention | External server | Paid cloud recording |
| **License** | MIT or Apache-2.0 | MPL-2.0 | Proprietary |

## Install

Download the latest release from [GitHub Releases](https://github.com/elevatesoft/rldbrowser/releases/latest):

- **macOS app** — `RLD-Browser-<version>-macos-arm64.dmg` (drag **RLD Browser.app** into `/Applications`) or `RLD-Browser-<version>-macos-arm64.zip`.
- **Proctor server** — prebuilt `rld-proctor` binaries for macOS ARM64, Linux ARM64, and Linux x86_64.
- **Checksums** — every release includes `SHA256SUMS.txt`. Verify a download with `shasum -a 256 -c SHA256SUMS.txt`.

> **A note on signing**
> Builds are ad-hoc signed for now, so macOS Gatekeeper may warn on first launch. Right-click **RLD Browser.app** → **Open**, or clear the quarantine attribute from Terminal:
>
> ```bash
> xattr -cr "/Applications/RLD Browser.app"
> ```

## Get started

1. **Start the proctor server.** It prints the dashboard URL and session token on startup:

   ```bash
   ./rld-proctor --room AP-CS-P2
   ```

   Open the printed dashboard URL to create a teacher account, manage rooms, and inspect connected students.

2. **Try RLD Browser in windowed dev mode.** Safe for local testing, with `Cmd+Shift+Opt+Q` as an escape hatch:

   ```bash
   "/Applications/RLD Browser.app/Contents/MacOS/rld-browser" --dev --url https://example.com
   ```

3. **Launch a full kiosk lockdown** from an exam config or `.seb` file:

   ```bash
   "/Applications/RLD Browser.app/Contents/MacOS/rld-browser" --kiosk --config exam.seb
   ```

An annotated example lives in [examples/demo-exam.toml](examples/demo-exam.toml), with a matching [examples/demo-exam.seb](examples/demo-exam.seb) beside it.

### Command line helpers

- `rld-browser hash-password "…"` — make a salted hash for a quit password or entrance code.
- `rld-browser config-key --config exam.toml` — compute the deterministic SHA-256 Config Key for an exam config.
- `rld-browser make-link --config exam.toml` — turn a config into a clickable `rld://config?data=…` launch link.
- `rld-browser seb-key --config exam.seb [--url https://…]` — read an official SEB Config Key and optional request hash.
- `rld-browser check-security [--config exam.toml]` — run the runtime anti-bypass probes on this machine and print a report.

## Private by default

RLD Browser is local-first. Exams run entirely on the Mac unless you start `rld-proctor`, and there is no telemetry or analytics anywhere. When proctoring is on, the same restraint applies:

- **Zero-retention media.** Webcam and screen frames live only in RAM with a **3-second TTL** and are zeroized on replacement, expiry, student exit, and drop. Nothing is written to disk, media and credential endpoints send `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`, and the dashboard revokes `ObjectURL` handles as soon as a stream goes stale or a student exits.
- **Rooms belong to their teacher.** Rooms are scoped to the teacher account that owns them. Cross-teacher reads, stream access, and policy changes return `403 Forbidden`.
- **Join tokens.** `--require-join-token` enforces 128-bit per-room student join tokens through the `X-Room-Code` and `X-Room-Token` headers.
- **Accounts and sessions.** Salted password hashes, `HttpOnly` session cookies with automatic `; Secure` behind `X-Forwarded-Proto: https`, and per-IP sliding-window rate limiting on login and registration (`429 Too Many Requests`).
- **The local HUD is protected too.** The loopback HUD server requires a 128-bit secret path token.
- **The network is only what you configure.** The only traffic is the exam sites you allow and the proctor server you point an exam at.

## What you need

- A Mac with Apple Silicon
- macOS 13 Ventura or newer
- For the proctor server: macOS ARM64, Linux ARM64, or Linux x86_64
- To build from source: a recent Rust toolchain (`edition = "2024"`)

## Build it yourself

```bash
# Build release binaries and assemble dist/RLD Browser.app + dist/rld-proctor
./scripts/bundle-macos.sh

# Also build a drag-to-Applications disk image
./scripts/bundle-macos.sh --dmg

# Lint and test the workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

### Workspace layout

| Crate | What it does |
| :--- | :--- |
| `crates/core` | Exam config parsing (`.seb`, `.rld`, `.exam`), URL allowlist policy, quit-password hashing, Config Key fingerprinting, and the OS-agnostic lockdown and probe traits. |
| `crates/platform` | macOS `AEAssessmentSession` and kiosk lockdown, pasteboard and screen-capture controls, and anti-bypass probes (with Windows and Linux seams). |
| `crates/app` | The native `WKWebView` exam shell (`rld-browser`), navigation gating, accessibility panel, native `NSURLSession` proctor client, and CLI subcommands. |
| `crates/proctor` | The live classroom proctor server (`rld-proctor`), teacher accounts, multi-room isolation, zero-retention frame channels, and the WebSocket dashboard. |

## Documentation

- [Changelog](CHANGELOG.md) — what changed in each release
- [Example exam config](examples/demo-exam.toml) and [example `.seb`](examples/demo-exam.seb)
- [Exam config builder](tools/config-builder/index.html) — a local, single-file page for building `.exam` configs and launch links
- [macOS bundle script](scripts/bundle-macos.sh) and [Info.plist](packaging/macos/Info.plist)
- [CI](.github/workflows/ci.yml) and [Release](.github/workflows/release.yml) workflows

## License

Dual-licensed under either **MIT** or **Apache-2.0** at your option.

<p align="center">
  <sub>RLD Browser · Quiet native exams on macOS</sub>
</p>
