# 🔐 Security Policy

![SabaLang illustration: mackerel with a speech bubble, audio waveform, and shield](assets/sabalang-docs.jpg)

[English](SECURITY.en.md) | [日本語](SECURITY.md)

## 📌 Reporting a vulnerability

Please do not open a public issue for security problems. Use
GitHub's private vulnerability reporting instead:
**Security** tab of the affected repository →
**Report a vulnerability**.

If that is not available, open an issue that only says you have a
security report and asks for a private contact route, without
including the details. Never include a real bot token in any
report.

## 🛡️ Scope

SabaLang runs Discord bots with safe defaults: tokens are read
only from environment variables, mentions stay off unless
explicitly allowed, and dangerous operations require permission
declarations in the source. Reports about bypassing those
guards, leaking tokens or secrets through logs or error
messages, or crashing the runtime with crafted input are in
scope.

## ⏱️ Response

This is a small personal project, so responses may take a while.
Fixes land in the next patch release where practical.
