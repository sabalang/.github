![SabaLang banner: a mackerel swimming through navy digital waves with chat bubbles](assets/sabalang-banner.jpg)

# 🐟 sabalang/.github

[日本語](README.md) | [English](README.en.md)

Organization profile and shared community files for [SabaLang](https://github.com/sabalang/sabalang), a small language dedicated to Discord bots. The Japanese [README.md](README.md) and sibling `*.md` files are canonical; English versions live in `*.en.md`.

The files in this repository (`CONTRIBUTING`, `SECURITY`, `SUPPORT`, `CODE_OF_CONDUCT`, issue and pull request templates) act as organization-wide defaults. A repository's own file takes precedence when present.

## 🗂️ Profile & Community Files

| Category | Japanese (Canonical) | English | Purpose |
| --- | --- | --- | --- |
| Organization profile | [profile/README.md](profile/README.md) | [profile/README.en.md](profile/README.en.md) | Organization landing page (overview, published install methods, repositories) |
| Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) | [CONTRIBUTING.en.md](CONTRIBUTING.en.md) | Reporting targets, workflow steps, comment and language conventions |
| Security | [SECURITY.md](SECURITY.md) | [SECURITY.en.md](SECURITY.en.md) | Private vulnerability reporting (with per-repo enablement status) |
| Support | [SUPPORT.md](SUPPORT.md) | [SUPPORT.en.md](SUPPORT.en.md) | Routing table for docs, bugs, ideas, and security |
| Code of Conduct | [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | [CODE_OF_CONDUCT.en.md](CODE_OF_CONDUCT.en.md) | Expected behavior and reporting process |
| Changelog | [CHANGELOG.md](CHANGELOG.md) | [CHANGELOG.en.md](CHANGELOG.en.md) | Date-based change log (Keep a Changelog format) |
| Release draft | [docs/release-draft.md](docs/release-draft.md) | [docs/release-draft.en.md](docs/release-draft.en.md) | Pre-release checklist and draft notes (not a publication) |

## ⚙️ Templates & Configuration

| Path | Purpose |
| --- | --- |
| [.github/ISSUE_TEMPLATE/bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md) | Bug report template (minimal `.saba`, version, runtime, OS) |
| [.github/ISSUE_TEMPLATE/feature_request.md](.github/ISSUE_TEMPLATE/feature_request.md) | Feature request template |
| [.github/ISSUE_TEMPLATE/config.yml](.github/ISSUE_TEMPLATE/config.yml) | Disables blank issues and links Support / Security |
| [.github/pull_request_template.md](.github/pull_request_template.md) | PR template (checks, links, changelog, secret safety) |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | CI checking required files, encoding/LF, relative links, and templates |
| [.github/dependabot.yml](.github/dependabot.yml) | Weekly GitHub Actions dependency updates |
| [.editorconfig](.editorconfig) | Shared charset, line ending, and indentation settings |

## ⚖️ Precedence

| Priority | Location | Note |
| --- | --- | --- |
| 1 (Higher) | Same-named file in an individual repository | e.g., `sabalang/sabalang/SECURITY.md` |
| 2 (Default) | Files in `sabalang/.github` | Applied when a repository has no override |

## 📄 License

[MIT License](LICENSE) (Copyright (c) 2026 i-mabu)
