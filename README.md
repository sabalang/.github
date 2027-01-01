![SabaLang バナー：紺色の波を泳ぐ鯖とチャット吹き出し](assets/sabalang-banner.jpg)

# 🐟 sabalang/.github

[日本語](README.md) | [English](README.en.md)

Discord Bot 専用の小さな言語 [SabaLang](https://github.com/sabalang/sabalang) の組織プロフィールと共通コミュニティファイルを管理するリポジトリです。日本語版（`*.md`）が正本で、英語版は対応する `*.en.md` にまとめています。

このリポジトリのファイル（`CONTRIBUTING`、`SECURITY`、`SUPPORT`、`CODE_OF_CONDUCT`、Issue・PR テンプレート）は組織全体の既定です。各リポジトリ側に同名のファイルがある場合は、リポジトリ側のファイルが優先されます。

## 🗂️ 組織プロフィール・共通ファイル一覧

| 種別 | 日本語（正本） | English | 役割 |
| --- | --- | --- | --- |
| 組織プロフィール | [profile/README.md](profile/README.md) | [profile/README.en.md](profile/README.en.md) | 組織トップページ（概要・公開済み導入方法・リポジトリ一覧） |
| コントリビューション | [CONTRIBUTING.md](CONTRIBUTING.md) | [CONTRIBUTING.en.md](CONTRIBUTING.en.md) | 報告先、変更手順、コメント・文言規約 |
| セキュリティ | [SECURITY.md](SECURITY.md) | [SECURITY.en.md](SECURITY.en.md) | 脆弱性の非公開報告先（対象リポジトリの有効化状況を含む） |
| サポート | [SUPPORT.md](SUPPORT.md) | [SUPPORT.en.md](SUPPORT.en.md) | 質問・不具合・要望・セキュリティの案内先 |
| 行動規範 | [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | [CODE_OF_CONDUCT.en.md](CODE_OF_CONDUCT.en.md) | コミュニティ参加時の期待行動と違反時の報告方法 |
| 更新履歴 | [CHANGELOG.md](CHANGELOG.md) | [CHANGELOG.en.md](CHANGELOG.en.md) | 日付ベースの主な変更記録（Keep a Changelog 形式） |
| リリース準備 | [docs/release-draft.md](docs/release-draft.md) | [docs/release-draft.en.md](docs/release-draft.en.md) | 公開前チェックとリリースノート下書き（公開物ではない） |

## ⚙️ 設定・テンプレート

| パス | 役割 |
| --- | --- |
| [.github/ISSUE_TEMPLATE/bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md) | 不具合報告テンプレート（最小 `.saba` 例・版・実行系・OS） |
| [.github/ISSUE_TEMPLATE/feature_request.md](.github/ISSUE_TEMPLATE/feature_request.md) | 機能提案テンプレート |
| [.github/ISSUE_TEMPLATE/config.yml](.github/ISSUE_TEMPLATE/config.yml) | 空 Issue の無効化とサポート・セキュリティへの誘導リンク |
| [.github/pull_request_template.md](.github/pull_request_template.md) | PR テンプレート（テスト・リンク・更新履歴・トークン確認） |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | 必須ファイル・文字コード/改行・相対リンク・テンプレート検査 CI |
| [.github/dependabot.yml](.github/dependabot.yml) | GitHub Actions 依存関係の週次更新設定 |
| [.editorconfig](.editorconfig) | エディタ共通の文字コード・改行・インデント設定 |

## ⚖️ 適用優先順位

| 優先順位 | 対象 | 補足 |
| --- | --- | --- |
| 1（優先） | 各リポジトリ側の同名ファイル | 例: `sabalang/sabalang/SECURITY.md` |
| 2（既定） | `sabalang/.github` のファイル | 各リポジトリに未配置の場合に自動適用 |

## 📄 ライセンス

[MIT License](LICENSE)（Copyright (c) 2026 i-mabu）
