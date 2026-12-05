# epGem 0.7 (13) Mac 版

[English](RELEASE-NOTES-0.7-build13.md) · [简体中文](RELEASE-NOTES-0.7-build13.zh-Hans.md) · [日本語](RELEASE-NOTES-0.7-build13.ja.md) · [한국어](RELEASE-NOTES-0.7-build13.ko.md) · [Русский](RELEASE-NOTES-0.7-build13.ru.md)

**[epGem Mac 版をダウンロード（.dmg）](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build13/epGem-0.7-build13-mac-arm64.dmg)**

Apple シリコン Mac と macOS 26 以降が必要です。Intel Mac には対応していません。

epGem で EPUB、PDF、対応する音声や動画を読み、整理できます。

## インストール・更新

Mac ARM64 DMG をダウンロードして開き、左の **epGem** を右の **Applications（アプリケーション）** にドラッグしてから、ディスクイメージを取り出します。更新前には学習メモのバックアップを書き出し、古いアプリを終了して同じ場所で置き換えます。既存のアプリデータは残してください。

ディスクイメージには epGem とアプリケーションへのショートカットのみが入っています。インストール手順とチェックサムはイメージの外にあります。ライブラリと設定の互換性を保つため、既存の bundle とキーチェーンの識別子を維持しています。

このパッケージは **Developer ID で署名されていますが、Apple の公証は受けていません**。付属の SHA256SUMS.txt で DMG を検証してください。

DMG SHA-256：`dceb4f3eb3b2f3026cf0fa2c9a52338bec9af71f9023eddd0142ba015a18fbb1`

## 初回起動：プライバシーとセキュリティ

1. インストールしたアプリを一度開いてみます。Apple が確認できないという警告が出たら閉じます。
2. **システム設定 → プライバシーとセキュリティ → セキュリティ**で EpubLib/epGem の**このまま開く**を選びます。
3. 開くことを確認し、必要なら認証します。このリポジトリからダウンロードした、信頼できるアプリにのみ行ってください。

この操作はこのアプリの例外を保存するだけで、Gatekeeper を無効にしません。マルウェア、署名の失効、破損の警告が出たら中止し、サポートに連絡してください。管理対象の Mac ではこの項目がない場合があります。[Apple の説明](https://support.apple.com/ja-jp/102445)。

更新は手動でインストールします。[サポートと制限事項](https://epgem.epgem.workers.dev/ja/support/)。

GitHub が自動生成する「Source code」の ZIP/tar.gz はリポジトリの文書だけです。アプリのインストールには上記の DMG を使用してください。
