![SabaLang バナー：紺色の波を泳ぐ鯖とチャット吹き出し](../assets/sabalang-banner.jpg)

# 🐟 SabaLang

![SabaLang の流れ図：書く、確かめる、変換する、動かす](../assets/sabalang-flow.jpg)

[日本語](README.md) | [English](README.en.md)

Discord Bot専用の小さな言語です。構文は英語、エラーメッセージは
日本語で、権限やメンションまわりは安全側の既定値にしています。

公式サイト: https://sabalang.vercel.app

## 導入

```bash
pipx install "sabalang[discord]"
saba --version
```

VS Code拡張はまだマーケットプレイスへ公開していないため、[vscode-sabalangのRelease](https://github.com/sabalang/vscode-sabalang/releases)に添付したVSIXから導入してください。

## リポジトリ

- [sabalang](https://github.com/sabalang/sabalang) — 言語本体、
  ランタイム、サンプル、ドキュメント（拡張子 `.saba`、コマンド `saba`）
- [sabalang-site](https://github.com/sabalang/sabalang-site) —
  公式サイトとプレイグラウンド
- [vscode-sabalang](https://github.com/sabalang/vscode-sabalang) —
  VS Code拡張

## 注意

SabaLangは個人プロジェクトで、Discord Inc. とは関係ありません。
トークンは環境変数からのみ読み取り、メンションは明示的に許可する
まで無効で、危険な操作にはソース側の権限宣言が必要です。
