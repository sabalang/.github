![SabaLang バナー：紺色の波を泳ぐ鯖とチャット吹き出し](../assets/sabalang-banner.jpg)

# 🐟 SabaLang

![SabaLang の流れ図：書く、確かめる、変換する、動かす](../assets/sabalang-flow.jpg)

[日本語](README.md) | [English](README.en.md)

Discord Bot 専用の小さなプログラミング言語です。構文は英語、エラーメッセージは日本語で、権限やメンションまわりは安全側の既定値にしています。

## 📌 概要

| 項目 | 内容 |
| --- | --- |
| 対象用途 | Discord Bot 専用言語（拡張子 `.saba`、コマンド `saba`） |
| 言語設計 | 英語構文・日本語エラー（行番号付き・近い候補の提案） |
| 公開中の本体版 | [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0)（2026-12-31 公開・ベータ版） |
| 公開中の VS Code 拡張 | [`v0.3.2`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2)（Marketplace: `i-mabu.sabalang`） |
| 公式サイト | https://sabalang.vercel.app |
| プレイグラウンド | https://sabalang.vercel.app/playground |
| ライセンス | MIT |

## 📦 導入（公開済みリリース）

最新公開リリース [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) では、単体バイナリ（Go 版 / Rust 版）と PyPI パッケージを配布しています。単体バイナリには検証用の `SHA256SUMS` も添付しています。

| 配布形態 | 対象環境 | Python | 入手先 / 導入コマンド | 備考 |
| --- | --- | --- | --- | --- |
| Go 単体バイナリ | Linux (amd64 / arm64)・macOS (arm64)・Windows (amd64) | 不要 | [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) の `saba-<os>-<arch>` | 単一ファイルで検査・コンパイル・実行可 |
| Rust 単体バイナリ | Linux (amd64 / arm64)・macOS (arm64)・Windows (amd64) | 不要 | [GitHub Releases](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) の `saba-rust-<os>-<arch>` | メディア強化・Win SQLite 書込・DAVE/映像コア※ |
| PyPI（Python 版） | Python 3.11+ | 必要 | `pipx install "sabalang[discord]"` | `sabalang` `0.38.0`（wheel / sdist 配布あり） |

※ Rust 単体バイナリの DAVE・映像操作はモック検証済みで、実 Discord 環境での確認は未実施です。

```bash
# 📌 導入後の動作確認（PyPI 版の例）
pipx install "sabalang[discord]"
saba --version
saba check bot.saba
```

## 🧩 エディタ支援（VS Code 拡張）

[vscode-sabalang](https://github.com/sabalang/vscode-sabalang) の `v0.3.2` は、VS Code Marketplace と GitHub Releases の両方から導入できます。補完・ホバー・診断・整形を使う場合は、先に SabaLang 本体を導入して `saba --version` が実行できる状態にしてください。

| 導入方法 | 入手先・ID | 特徴 |
| --- | --- | --- |
| VS Code Marketplace | [SabaLang (`i-mabu.sabalang`)](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) | 拡張機能ビューから検索して導入・自動更新 |
| GitHub Release（VSIX） | [`sabalang-vscode-0.3.2.vsix`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2) | 版固定・オフライン導入（`SHA256SUMS` 添付） |

## 🗂️ リポジトリ一覧

| リポジトリ | 役割 | 最新公開版 / 公開先 |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang) | 言語本体、Go / Rust / Python 実行系、サンプル25件、マニュアル | [`v0.38.0`](https://github.com/sabalang/sabalang/releases/tag/v0.38.0) / [PyPI](https://pypi.org/project/sabalang/) |
| [`sabalang/vscode-sabalang`](https://github.com/sabalang/vscode-sabalang) | VS Code 拡張（ハイライト、スニペット、LSP 連携、検査コマンド） | [`v0.3.2`](https://github.com/sabalang/vscode-sabalang/releases/tag/v0.3.2) / [Marketplace](https://marketplace.visualstudio.com/items?itemName=i-mabu.sabalang) |
| [`sabalang/sabalang-site`](https://github.com/sabalang/sabalang-site) | 公式サイトとブラウザ版プレイグラウンド（静的 HTML / CSS / JS） | https://sabalang.vercel.app |
| [`sabalang/.github`](https://github.com/sabalang/.github) | 組織プロフィールと共通コミュニティファイル・テンプレート | `main`（組織全体の既定） |

## 🛡️ 安全側の既定値と注意

| 項目 | 方針 |
| --- | --- |
| トークン管理 | 環境変数からのみ読み取り（ソースコードや Issue への記載は禁止） |
| メンション | 明示的に許可しない限り無効 |
| 危険な操作 | ソースコード内の権限宣言を必須化 |
| 外部 HTTP | 許可ホスト明示制 |
| プロジェクトの立場 | 個人プロジェクトであり、Discord Inc. とは関係ありません |
