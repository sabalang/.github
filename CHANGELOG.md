# 📝 更新履歴

[日本語](CHANGELOG.md) | [English](CHANGELOG.en.md)

sabalang組織のプロフィールと共通コミュニティファイルの主な変更を
記録します。形式はKeep a Changelogに従い、版番号は付けず
日付で記録します。日本語版が正本です。

## [Unreleased]

- docs・CONTRIBUTING・SECURITY等へ説明画像と流れ図を追加しました。
- READMEへ生成バナー画像を追加しました。

### 追加

- 組織共通ファイルの必須ファイル・相対リンク検査CIと、Dependabot（週次・グループ化・上限3件）を追加した
- 組織プロフィールへ導入手順を追加した
- リリース準備の下書き（`docs/release-draft.md`）を追加した

### 変更

- README・プロフィール・CONTRIBUTING・SECURITY・SUPPORT・CODE_OF_CONDUCTを日本語正本に統一した（英語版は `.en.md`）
- CIをPython 3.13へ更新し、手動実行と同時実行の打ち切りを追加した。必須ファイル一覧も日本語正本の構成へ合わせた
