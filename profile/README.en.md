![SabaLang banner: a mackerel swimming through navy digital waves with chat bubbles](../assets/sabalang-banner.jpg)

# 🐟 SabaLang

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](../assets/sabalang-docs.jpg)

[日本語](README.md) | [English](README.en.md)

A small language dedicated to writing Discord bots — English syntax, Japanese error messages, and safe defaults around permissions and mentions.

## 📌 Overview

| Item | Details |
| --- | --- |
| Purpose | Discord bot DSL (`.saba` files, `saba` command) |
| Design | English syntax, Japanese error messages with line numbers and typo suggestions |
| Latest core release | [`v0.39.2`](https://github.com/sabalang/sabalang/releases/tag/v0.39.2) (published 2027-01-01, beta) |
| Latest VS Code extension | [`v0.3.4`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.4) (Marketplace: `i-mabu.sabalang`) |
| Official site | https://sabalang.vercel.app |
| Playground | https://sabalang.vercel.app/playground |
| License | MIT |

## 📦 Install (Published Releases)

The latest published release [`v0.39.2`](https://github.com/sabalang/sabalang/releases/tag/v0.39.2) distributes one-line installers, standalone binaries (Go and Rust), and the PyPI package, along with `SHA256SUMS` and package-manager definition templates (`saba.rb`, `saba-rust.rb`, `saba.json`, `saba-rust.json`). External Homebrew Tap and Scoop Bucket repositories are not published yet.

| Distribution | Platforms | Python | Source / Command | Notes |
| --- | --- | --- | --- | --- |
| One-line installer (Go / Rust) | macOS (arm64), Linux (amd64 / arm64), Windows (amd64) | Not required | `install.sh` / `install.ps1` below | Verifies `SHA256SUMS` and configures PATH; update with `saba self-update` |
| Go standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `saba-<os>-<arch>` from [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.39.2) | Single binary for checking, compiling, and running |
| Rust standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `saba-rust-<os>-<arch>` from [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.39.2) | Media features, Windows SQLite writes, DAVE/video core* |
| PyPI (Python runtime) | Python 3.11+ | Required | `pipx install "sabalang[discord]"` | `sabalang` `0.39.2` (wheel and sdist available) |

\* DAVE and video operations in the Rust standalone binary are verified with mocks; live Discord testing has not been performed yet.

```bash
# 📌 macOS / Linux (one-line installer, Go runtime by default)
curl -fsSL https://raw.githubusercontent.com/sabalang/sabalang/main/install.sh | sh
# Rust runtime
curl -fsSL https://raw.githubusercontent.com/sabalang/sabalang/main/install.sh | sh -s -- --runtime rust

# Verify installation and check for updates
saba --version
saba check bot.saba
saba self-update --check
```

```powershell
# 📌 Windows PowerShell (Go runtime by default)
irm https://raw.githubusercontent.com/sabalang/sabalang/main/install.ps1 | iex
# Rust runtime
$env:SABA_RUNTIME = "rust"; irm https://raw.githubusercontent.com/sabalang/sabalang/main/install.ps1 | iex
```

## 🧩 Editor Support (VS Code Extension)

[vscode-sabalang](https://github.com/sabalang/vscode-sabalang) `v0.3.4` is available on both the VS Code Marketplace and GitHub Releases. For completion, hover, diagnostics, and formatting, install SabaLang core first so `saba --version` works.

| Method | Link / ID | Notes |
| --- | --- | --- |
| VS Code Marketplace | [SabaLang (`i-mabu.sabalang`)](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) | Search in Extensions view for install and automatic updates |
| GitHub Release (VSIX) | [`sabalang-vscode-0.3.4.vsix`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.4) | Version pinning and offline install (`SHA256SUMS` included) |

## 🗂️ Repositories

| Repository | Role | Latest Published / Live URL |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang) | Core language, Go / Rust / Python runtimes, 25 examples, docs | [`v0.39.2`](https://github.com/sabalang/sabalang/releases/tag/v0.39.2) / [PyPI](https://pypi.org/project/sabalang/) |
| [`sabalang/vscode-sabalang`](https://github.com/sabalang/vscode-sabalang) | VS Code extension (highlighting, snippets, LSP client, check command) | [`v0.3.4`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.4) / [Marketplace](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) |
| [`sabalang/sabalang-site`](https://github.com/sabalang/sabalang-site) | Official site and browser playground (static HTML / CSS / JS) | https://sabalang.vercel.app |
| [`sabalang/.github`](https://github.com/sabalang/.github) | Organization profile and shared community defaults | `main` (organization defaults) |

## 🛡️ Safe Defaults & Notes

| Item | Policy |
| --- | --- |
| Token handling | Read only from environment variables (never put real tokens in code or issues) |
| Mentions | Disabled unless explicitly allowed |
| Dangerous actions | Require explicit permission declarations in source |
| Outbound HTTP | Explicit host allowlist |
| Affiliation | Personal project; not affiliated with Discord Inc. |
