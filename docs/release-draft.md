# 📌 リリース準備の下書き

[日本語](release-draft.md) | [English](release-draft.en.md)

`sabalang` 組織プロフィール・共通ファイルの次回反映に向けた下書きです。日本語版が正本です。この下書き自体は公開物ではなく、タグ付け・リリース公開・Marketplace 公開・本番反映は承認後に別途行います。

## 🗂️ 対象情報

| 項目 | 内容 |
| --- | --- |
| 対象リポジトリ | `sabalang/.github` |
| 記録方式 | 日付記録（版番号なし） |
| 変更内容の正本 | [CHANGELOG.md](../CHANGELOG.md) の `[Unreleased]` |
| 注意事項 | 組織共通ファイルは各リポジトリの既定に影響するため、マージ前に個別リポジトリ側ファイルとの優先関係を確認する |

## ✅ 公開前チェック

- [ ] `CHANGELOG(.en).md` の `[Unreleased]` を対象日付の節へ移し、空の `[Unreleased]` を残す
- [ ] 記載バージョンが最新公開リリース（本体・拡張・サイト）と一致し、未リリース変更と混同していない
- [ ] 必須ファイル・文字コード/改行・相対リンク・YAML 検査 CI がすべて通っている
- [ ] `sabalang/sabalang` 等の非公開脆弱性報告リンク・Marketplace URL・公式サイト URL が有効
- [ ] 公開順序（本体 → 拡張 → サイト → 組織共通）と本番反映の影響を確認する

## 📝 告知文下書き（Misskey 形式）

### Note

- Enhance: `sabalang` 組織プロフィール・共通ファイルの更新です。詳細は CHANGELOG を参照してください。

### General

- Enhance: 表形式への整理、公開済みリリース（`v0.39.4` / `v0.3.4`）との整合、1行インストーラー／`saba self-update` 案内、CI 検査強化を含みます。

### Verification

- Enhance: リンク検査・テンプレート検査・YAML 検証・GitHub Actions CI の結果を公開時に記録します。

### Assets

- Enhance: 成果物がある場合はファイル名と `SHA256SUMS` をここへ記録します。
