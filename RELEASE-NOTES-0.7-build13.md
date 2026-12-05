# epGem 0.7 (13) for Mac

[English](RELEASE-NOTES-0.7-build13.md) · [简体中文](RELEASE-NOTES-0.7-build13.zh-Hans.md) · [日本語](RELEASE-NOTES-0.7-build13.ja.md) · [한국어](RELEASE-NOTES-0.7-build13.ko.md) · [Русский](RELEASE-NOTES-0.7-build13.ru.md)

**[Download epGem for Mac (.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build13/epGem-0.7-build13-mac-arm64.dmg)**

Requires an Apple silicon Mac and macOS 26 or later. Intel Macs are not supported.

Read and organize your EPUBs and PDFs alongside supported audio and video in epGem.

## Install or update

Download and open the Mac ARM64 DMG below. Drag **epGem** on the left onto **Applications** on the right, then eject the disk image. For an update, first export a study backup, quit the old app, and replace it in the same location. Keep your existing app data.

The disk image contains only the epGem app and the Applications shortcut. Installation instructions and checksums are outside the image. The existing bundle and Keychain identities are retained for library and settings compatibility.

This package is **Developer ID signed but not notarized by Apple**. Verify its DMG with the accompanying SHA256SUMS.txt.

DMG SHA-256: `dceb4f3eb3b2f3026cf0fa2c9a52338bec9af71f9023eddd0142ba015a18fbb1`

## First launch: Privacy & Security

1. Try opening the installed app once. If macOS says Apple cannot check it, dismiss the alert.
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** for EpubLib/epGem.
3. Confirm **Open** and authenticate if asked. Only approve the app downloaded from this repository that you trust.

This saves an exception for this app without disabling Gatekeeper. If macOS reports malware, a revoked signature, or a damaged app, stop and contact support. Managed Macs may not offer this option. [Apple's instructions](https://support.apple.com/en-us/102445).

Updates are installed manually. [Support and known limitations](https://epgem.epgem.workers.dev/support/).

GitHub’s automatic “Source code” ZIP/tar.gz downloads contain repository documentation only; use the DMG linked above to install the app.
