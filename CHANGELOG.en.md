# 📝 Changelog

[日本語](CHANGELOG.md) | [English](CHANGELOG.en.md)

Tracks notable changes to the `sabalang` organization profile and shared community files (date-based, Keep a Changelog format). The Japanese [CHANGELOG.md](CHANGELOG.md) is canonical.

## [Unreleased]

### Changed & Fixed

| Area | Summary |
| --- | --- |
| Profile | Redesigned `profile/README(.en).md` with tables, aligned with published `v0.39.2` (one-line installers, `saba self-update`, Go / Rust standalone binaries, PyPI, `SHA256SUMS`, attached package-manager templates with external tap/bucket unpublished) and VS Code extension `v0.3.4` (published on Marketplace as `i-mabu.sabalang`) |
| Community docs | Converted `README(.en).md`, `CONTRIBUTING(.en).md`, `SECURITY(.en).md`, `SUPPORT(.en).md`, `CODE_OF_CONDUCT(.en).md`, and `docs/release-draft(.en).md` to tables; removed duplicated English paragraph in `README.md`, duplicate link in `SUPPORT.en.md`, and mixed Japanese text in `docs/release-draft.en.md` |
| Security | Documented per-repository Private Vulnerability Reporting status in `SECURITY(.en).md` (enabled on `sabalang/sabalang` only) and synced supported versions to `v0.39.2` / `v0.3.4` |
| Release draft | Synced cited published versions in `docs/release-draft(.en).md` to `v0.39.2` / `v0.3.4` |
| Config & CI | Refined `.editorconfig` and issue/PR templates; expanded CI with missing required files, UTF-8/LF/final-newline checks, code-aware relative link checks, issue frontmatter validation, and YAML syntax validation |

## 2026-12-31

### Added

- Community-file and relative-link CI, plus weekly grouped Dependabot updates (limit 3)
- Installation instructions in the organization profile
- Release preparation draft (`docs/release-draft.md`)
- Banner image, explanatory illustrations, and flow diagrams across README and docs

### Changed

- Standardized README, profile, CONTRIBUTING, SECURITY, SUPPORT, and CODE_OF_CONDUCT on Japanese canonical files with `.en.md` counterparts
- Updated CI to Python 3.13 with `workflow_dispatch` and concurrency cancellation
