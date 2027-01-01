# 🤝 コントリビューション

![SabaLang 説明画像：鯖と吹き出し・音声波形・盾](assets/sabalang-docs.jpg)

[日本語](CONTRIBUTING.md) | [English](CONTRIBUTING.en.md)

SabaLang への関心をありがとうございます。このファイルは `sabalang` 組織の共通の既定です。各リポジトリ側に `CONTRIBUTING.md` がある場合は、そちらが優先されます。

## 🐛 不具合・提案の報告先

問題が起きたリポジトリを選んで Issue を立ててください。セキュリティ上の問題は公開 Issue に書かず、[SECURITY.md](SECURITY.md) に従ってください。

| リポジトリ | 対象範囲 | 添えると助かる情報 |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang/issues) | 言語仕様、CLI、Go / Rust / Python 実行系、サンプル、マニュアル | `saba --version`、実行系（Go / Rust / Python）、OS、最小の `.saba`、エラー全文 |
| [`sabalang/vscode-sabalang`](https://github.com/sabalang/vscode-sabalang/issues) | ハイライト、スニペット、LSP 連携、診断、VSIX | 拡張版、`saba --version`、VS Code 版、OS、再現手順 |
| [`sabalang/sabalang-site`](https://github.com/sabalang/sabalang-site/issues) | 公式サイト、プレイグラウンド、リンク | URL、ブラウザ、OS、表示崩れや再現手順 |
| [`sabalang/.github`](https://github.com/sabalang/.github/issues) | 組織プロフィール、共通ドキュメント、テンプレート | 対象ファイルパス、不整合の内容、改善案 |

> ⚠️ 実際の Discord Bot トークン、パスワード、個人情報は絶対に貼らず、ダミー値へ置き換えてください。

## 🛠️ 変更の進め方

| 手順 | 内容 |
| --- | --- |
| 1. ブランチ作成 | `main` から作業用の別ブランチを作成します |
| 2. 小さな変更 | 目的を絞り、挙動が変わる場合はテストを追加します |
| 3. ローカル確認 | 対象リポジトリの README に従い、テスト・検査（例: `saba check` / `saba test`）を通します |
| 4. PR 作成 | 何をなぜ変えたか、検証結果、未リリース変更の有無を明記します |

## 📝 文言・コメント・設計の規約

| 項目 | 規約 |
| --- | --- |
| 構文とメッセージ | `.saba` の構文は英語、エラーメッセージとユーザー向け文言は日本語 |
| コードコメント | 絵文字付き 1 行形式で見出し・意図を日本語で記述（例: `# 📌 ...`、`# 💡 ...`） |
| README・文書 | 視認性のため表形式を活用し、日本語版を正本・英語版を `.en.md` で管理 |
| 未リリース変更 | 未公開の PR・機能・配布手段を公開済みとして記述しない |
| 安全側の既定値 | メンション無効、トークンは環境変数のみ、危険操作の権限宣言は相談なしに緩めない |
