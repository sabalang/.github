# 🤝 Contributing

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](assets/sabalang-docs.jpg)

[日本語](CONTRIBUTING.md) | [English](CONTRIBUTING.en.md)

Thanks for your interest in SabaLang. This file is the shared default for the `sabalang` organization; a repository's own `CONTRIBUTING` file takes precedence when present.

## 🐛 Where to Report Bugs and Ideas

Open an issue in the repository where the problem occurs. For security issues, do not open a public issue — follow [SECURITY.en.md](SECURITY.en.md).

| Repository | Scope | Helpful Details |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang/issues) | Language spec, CLI, Go / Rust / Python runtimes, examples, docs | `saba --version`, runtime (Go / Rust / Python), OS, minimal `.saba`, full error |
| [`sabalang/vscode-sabalang`](https://github.com/sabalang/vscode-sabalang/issues) | Highlighting, snippets, LSP integration, diagnostics, VSIX | Extension version, `saba --version`, VS Code version, OS, steps to reproduce |
| [`sabalang/sabalang-site`](https://github.com/sabalang/sabalang-site/issues) | Official site, playground, links | URL, browser, OS, steps to reproduce |
| [`sabalang/.github`](https://github.com/sabalang/.github/issues) | Organization profile, shared docs, templates | File path, inconsistency, proposed fix |

> ⚠️ Never paste a real Discord bot token, password, or personal information; replace them with dummy values.

## 🛠️ Making Changes

| Step | Action |
| --- | --- |
| 1. Branch | Create a working branch from `main` |
| 2. Keep it focused | Make small, scoped changes and add tests for behavior changes |
| 3. Verify locally | Follow the repository's README (e.g., `saba check` / `saba test`) and pass CI |
| 4. Open a PR | Explain what changed, why, verification results, and keep unreleased changes distinct |

## 📝 Style, Comment, and Safety Conventions

| Topic | Convention |
| --- | --- |
| Syntax and messages | `.saba` syntax is English; error messages and user-facing text are Japanese |
| Code comments | One-line emoji headings in Japanese (e.g., `# 📌 ...`, `# 💡 ...`) |
| READMEs and docs | Use Markdown tables for readability; Japanese `*.md` is canonical, English in `*.en.md` |
| Unreleased work | Do not present unreleased PRs or future distribution channels as already published |
| Safe defaults | Keep mentions off, tokens env-only, and permission declarations for dangerous actions intact |
