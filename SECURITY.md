# 🔐 セキュリティポリシー

![SabaLang 説明画像：鯖と吹き出し・音声波形・盾](assets/sabalang-docs.jpg)

[日本語](SECURITY.md) | [English](SECURITY.en.md)

セキュリティ上の脆弱性については、**公開 Issue を開かないでください**。本物の Discord Bot トークン、パスワード、個人情報を報告へ含めないでください。

## 📬 非公開の報告ルート

`sabalang` 組織では、本体リポジトリ `sabalang/sabalang` で GitHub の非公開脆弱性報告（Private Vulnerability Reporting）を有効にしています。拡張・サイト・共通リポジトリの脆弱性も、詳細を書かずに `sabalang/sabalang` の非公開報告フォームへお送りください。

| リポジトリ | GitHub 非公開脆弱性報告 | 報告方法 |
| --- | --- | --- |
| [`sabalang/sabalang`](https://github.com/sabalang/sabalang/security/advisories/new) | **有効** | **Security** タブ → **Report a vulnerability** から非公開で報告 |
| `sabalang/vscode-sabalang` | 無効 | [`sabalang/sabalang` の非公開報告](https://github.com/sabalang/sabalang/security/advisories/new) へ対象リポジトリ名を明記して報告 |
| `sabalang/sabalang-site` | 無効 | [`sabalang/sabalang` の非公開報告](https://github.com/sabalang/sabalang/security/advisories/new) へ対象リポジトリ名を明記して報告 |
| `sabalang/.github` | 無効 | [`sabalang/sabalang` の非公開報告](https://github.com/sabalang/sabalang/security/advisories/new) へ対象リポジトリ名を明記して報告 |

上記のフォームが利用できない場合は、詳細を書かずに「セキュリティ報告があるため非公開の連絡経路を希望する」旨のみを Issue でお知らせください。

> ⚠️ Discord Bot トークンが漏れた場合は、Git 履歴からの削除だけでは不十分です。すぐに Discord 開発者ポータルの **Bot** → **Reset Token** で再発行してください。

## 🛡️ サポート対象と範囲

| 項目 | 内容 |
| --- | --- |
| サポート対象バージョン | 最新公開リリースのみ（本体 `v0.39.4` / VS Code 拡張 `v0.3.4`） |
| 対象となる報告 | 下記の安全側の既定値の迂回、ログやエラーを通じたトークン・秘密の漏洩、細工した入力による実行系のクラッシュ、拡張の未信頼ワークスペース保護の回避 |
| 安全側の既定値 | トークンは環境変数からのみ読取、メンション既定無効、危険操作は権限宣言必須、外部 HTTP は許可ホスト明示制 |
| 報告に添える情報 | 対象リポジトリとバージョン（`saba --version` 等）、実行系（Go / Rust / Python）、最小の再現 `.saba`（ID・トークンはダミー値） |

## ⏱️ 対応方針

| 項目 | 目安 |
| --- | --- |
| 応答速度 | 小さな個人プロジェクトのため、返信・調査に時間がかかる場合があります |
| 修正方針 | 確認できた問題は、可能な範囲で次回のパッチリリースに含めます |
