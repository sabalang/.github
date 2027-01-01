# 📌 Release Preparation Draft

[日本語](release-draft.md) | [English](release-draft.en.md)

Draft preparation for the next update to the `sabalang` organization profile and shared community files. The Japanese [release-draft.md](release-draft.md) is canonical. This draft is not a publication: tagging, releasing, Marketplace publishing, and production deployment happen separately after approval.

## 🗂️ Target Metadata

| Item | Details |
| --- | --- |
| Repository | `sabalang/.github` |
| Versioning | Date-based (no version number) |
| Source of changes | `[Unreleased]` in [CHANGELOG.md](../CHANGELOG.md) |
| Note | Shared files serve as organization defaults; confirm precedence against per-repo overrides before merging |

## ✅ Pre-release Checklist

- [ ] Move `[Unreleased]` in `CHANGELOG(.en).md` to a dated section and leave an empty `[Unreleased]`
- [ ] Confirm cited versions match the latest published releases (core, extension, site) without mixing in unreleased changes
- [ ] Verify CI passes (required files, UTF-8/LF, relative links, templates, YAML syntax)
- [ ] Confirm private vulnerability reporting, Marketplace, and official site links work
- [ ] Confirm rollout order (core → extension → site → org defaults) and production impact

## 📝 Draft Announcement (Misskey Format)

### Note

- Enhance: Update to the `sabalang` organization profile and shared community files. See CHANGELOG for details.

### General

- Enhance: Table-based layout, alignment with published releases (`v0.39.2` / `v0.3.4`), one-line installer / `saba self-update` guidance, and stronger CI checks.

### Verification

- Enhance: Record link check, template check, YAML validation, and GitHub Actions CI results upon publishing.

### Assets

- Enhance: Record asset filenames and `SHA256SUMS` here if applicable.
