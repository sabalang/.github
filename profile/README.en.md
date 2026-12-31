![SabaLang banner: a mackerel swimming through navy digital waves with chat bubbles](../assets/sabalang-banner.jpg)

# 🐟 SabaLang

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](../assets/sabalang-docs.jpg)

[日本語](README.md) | [English](README.en.md)

A small language dedicated to writing Discord bots — English syntax,
Japanese error messages, and safe defaults around permissions and
mentions.

Official site: https://sabalang.vercel.app

## Install

```bash
pipx install "sabalang[discord]"
saba --version
```

The VS Code extension is not on the Marketplace yet; install it from the VSIX attached to the [vscode-sabalang releases](https://github.com/sabalang/vscode-sabalang/releases).

## Repositories

- [sabalang](https://github.com/sabalang/sabalang) — The language,
  runtime, examples, and documentation (`.saba` files, `saba` command)
- [sabalang-site](https://github.com/sabalang/sabalang-site) —
  Official site and playground
- [vscode-sabalang](https://github.com/sabalang/vscode-sabalang) —
  VS Code extension

## Notes

SabaLang is a personal project. It is not affiliated with Discord Inc.
Bot tokens are read only from environment variables, mentions stay off
unless explicitly allowed, and dangerous operations require permission
declarations in the source.
