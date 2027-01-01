# 🔐 Security Policy

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](assets/sabalang-docs.jpg)

[日本語](SECURITY.md) | [English](SECURITY.en.md)

Please **do not open a public issue** for security vulnerabilities. Never include a real Discord bot token, password, or personal information in any report.

## 📬 Private Reporting Channels

GitHub Private Vulnerability Reporting is enabled on the core repository `sabalang/sabalang`. For vulnerabilities in the extension, website, or `.github` repository, please submit them through the `sabalang/sabalang` private advisory form and note the affected repository.

| Repository | Private Vulnerability Reporting | How to Report |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang/security/advisories/new) | **Enabled** | **Security** tab → **Report a vulnerability** |
| `sabalang/vscode-sabalang` | Disabled | Report via [`sabalang/sabalang` private advisory](https://github.com/sabalang/sabalang/security/advisories/new) naming the repo |
| `sabalang/sabalang-site` | Disabled | Report via [`sabalang/sabalang` private advisory](https://github.com/sabalang/sabalang/security/advisories/new) naming the repo |
| `sabalang/.github` | Disabled | Report via [`sabalang/sabalang` private advisory](https://github.com/sabalang/sabalang/security/advisories/new) naming the repo |

If the form is unavailable, open an issue that only asks for a private contact route without sharing any vulnerability details.

> ⚠️ If a Discord bot token is leaked, removing it from Git history is not enough. Immediately reset it in the Discord Developer Portal under **Bot** → **Reset Token**.

## 🛡️ Supported Versions & Scope

| Item | Details |
| --- | --- |
| Supported versions | Latest published releases only (core `v0.39.4` / VS Code extension `v0.3.4`) |
| In-scope reports | Bypassing safe defaults below, leaking tokens or secrets via logs/errors, crashing the runtime with crafted input, bypassing VS Code Restricted Mode protections |
| Safe defaults | Tokens read only from env vars, mentions disabled by default, permission declarations required for dangerous operations, explicit outbound HTTP host allowlist |
| Helpful details | Affected repository and version (`saba --version`, etc.), runtime (Go / Rust / Python), minimal `.saba` reproducer with dummy IDs and tokens |

## ⏱️ Response Expectations

| Item | Expectation |
| --- | --- |
| Response time | Small personal project; replies and triage may take a while |
| Remediation | Confirmed fixes land in the next patch release where practical |
