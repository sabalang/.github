# 🤝 Contributing

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](assets/sabalang-docs.jpg)

[English](CONTRIBUTING.en.md) | [日本語](CONTRIBUTING.md)

Thanks for your interest in SabaLang. This file is the shared
default for the sabalang organization; a repository with its own
CONTRIBUTING file takes precedence.

## 🐛 Reporting bugs and ideas

- Open an issue in the repository where the problem happens
  (core: `sabalang/sabalang`, site: `sabalang/sabalang-site`,
  VS Code extension: `sabalang/vscode-sabalang`).
- Include the version (`saba --version`), your OS, the smallest
  `.saba` file that reproduces it, and the full error message.
  Never paste a real bot token; replace it with a dummy value.
- Security issues: see [SECURITY.en.md](SECURITY.en.md).

## 🛠️ Making changes

1. Fork or branch from `main`.
2. Keep changes small and focused; add tests for behavior changes.
3. Run the repository's checks locally (see its README) and make
   sure CI passes.
4. Open a pull request describing what changed and why.

SabaLang syntax is English, but error messages and user-facing
text are in Japanese; please keep that style. Code comments use
one-line emoji headings in Japanese. Safety defaults (mentions
off, permission declarations for dangerous operations) are part
of the design; please do not loosen them without discussion.
