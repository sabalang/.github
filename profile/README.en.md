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
| Latest core release | [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) (published 2026-12-31, beta) |
| Latest VS Code extension | [`v0.3.2`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2) (Marketplace: `i-mabu.sabalang`) |
| Official site | https://sabalang.vercel.app |
| Playground | https://sabalang.vercel.app/playground |
| License | MIT |

## 📦 Install (Published Releases)

The latest published release [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) distributes standalone binaries (Go and Rust) alongside the PyPI package, with `SHA256SUMS` for verification.

| Distribution | Platforms | Python | Source / Command | Notes |
| --- | --- | --- | --- | --- |
| Go standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `saba-<os>-<arch>` from [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) | Single binary for checking, compiling, and running |
| Rust standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `saba-rust-<os>-<arch>` from [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) | Media features, Windows SQLite writes, DAVE/video core* |
| PyPI (Python runtime) | Python 3.11+ | Required | `pipx install "sabalang[discord]"` | `sabalang` `0.38.0` (wheel and sdist available) |

\* DAVE and video operations in the Rust standalone binary are verified with mocks; live Discord testing has not been performed yet.

```bash
# 📌 Verify installation (PyPI example)
pipx install "sabalang[discord]"
saba --version
saba check bot.saba
```

## 🧩 Editor Support (VS Code Extension)

[vscode-sabalang](https://github.com/sabalang/vscode-sabalang) `v0.3.2` is available on both the VS Code Marketplace and GitHub Releases. For completion, hover, diagnostics, and formatting, install SabaLang core first so `saba --version` works.

| Method | Link / ID | Notes |
| --- | --- | --- |
| VS Code Marketplace | [SabaLang (`i-mabu.sabalang`)](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) | Search in Extensions view for install and automatic updates |
| GitHub Release (VSIX) | [`sabalang-vscode-0.3.2.vsix`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2) | Version pinning and offline install (`SHA256SUMS` included) |

## 🗂️ Repositories

| Repository | Role | Latest Published / Live URL |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang) | Core language, Go / Rust / Python runtimes, 25 examples, docs | [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) / [PyPI](https://pypi.org/project/sabalang/) |
| [`sabalang/vscode-sabalang`](https://github.com/sabalang/vscode-sabalang) | VS Code extension (highlighting, snippets, LSP client, check command) | [`v0.3.2`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2) / [Marketplace](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) |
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
