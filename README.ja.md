# epGem Mac 版

[English](README.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md)

epGem は EPUB、PDF、音声、動画を個人の読書ライブラリにまとめます。

このリポジトリではダウンロードとリリース情報のみを公開しています。アプリのソースコードは非公開です。

## ダウンロード

[epGem Mac 版をダウンロード](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg)。[0.7 (14) のリリースノート](RELEASE-NOTES-0.7-build14.ja.md)、または[リリース一覧](https://github.com/shrill3713/epGem-downloads/releases)でバージョン情報とインストール手順を確認してください。

## 動作環境

- Apple シリコン Mac（M シリーズ）。
- macOS 26 以降。
- このビルドは Intel Mac に対応していません。

## インストール

1. **Releases** で公開済みのバージョンを選びます。自動生成される「Source code」の ZIP/tar.gz はリポジトリの文書であり、アプリではありません。
2. `epGem-…-mac-arm64.dmg` と、必要に応じて `SHA256SUMS.txt` をダウンロードします。
3. DMG を開き、左の **epGem** を右の **Applications（アプリケーション）** にドラッグします。ディスクイメージを取り出し、アプリケーションから epGem を開きます。
4. 一度起動を試してください。このアプリは **Developer ID で署名されていますが、Apple の公証は受けていません**。初回起動がブロックされることがあります。
5. Apple がアプリを確認できないという警告が出た場合は閉じ、**システム設定 → プライバシーとセキュリティ → セキュリティ**で epGem の**このまま開く**を選びます。開くことを確認し、必要なら認証してください。このリポジトリから入手した信頼できるアプリにのみ行ってください。

これはこのアプリの例外を追加する操作で、Gatekeeper を無効にしません。起動を試みた後に表示される項目で、管理対象の Mac では使えない場合があります。マルウェア、署名の失効、アプリの破損に関する警告では、通常の初回警告とみなさず中止してサポートへ連絡してください。[Apple の説明](https://support.apple.com/ja-jp/102445)をご覧ください。

ダウンロードの検証は、DMG とチェックサムファイルを同じフォルダに置き、その場所で `shasum -a 256 -c SHA256SUMS.txt` を実行します。

## 更新

設定または **epGem → About epGem** で新しいリリースを確認できます。確認中の表示と結果に加え、接続に失敗した場合も通知します。更新がある場合は GitHub のリリースページからダウンロードしてください。

更新は手動です。現在のアプリから学習メモのバックアップを書き出し、終了してから同じ場所のアプリを置き換えます。アプリデータは残し、削除用ツールでアンインストールしないでください。新しいアプリを起動し、ライブラリと注釈が使えることを確認します。

## ヘルプ

- [ウェブサイト](https://epgem.epgem.workers.dev/ja/)
- [サポートとよくある質問](https://epgem.epgem.workers.dev/ja/support/)
- [プライバシーポリシー](https://epgem.epgem.workers.dev/ja/privacy/)
- [チュートリアル](https://epgem.epgem.workers.dev/ja/tutorials/)
- サポートメール：epgem.p6ksu@aleeas.com

アプリと同梱の第三者コンポーネントには各ライセンスが適用されます。インストーラの公開は、ソースコードの公開やオープンソースライセンスの付与を意味しません。
