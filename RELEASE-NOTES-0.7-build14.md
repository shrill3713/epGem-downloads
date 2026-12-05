# epGem 0.7 (14) for Mac

[English](RELEASE-NOTES-0.7-build14.md) · [简体中文](RELEASE-NOTES-0.7-build14.zh-Hans.md) · [日本語](RELEASE-NOTES-0.7-build14.ja.md) · [한국어](RELEASE-NOTES-0.7-build14.ko.md) · [Русский](RELEASE-NOTES-0.7-build14.ru.md)

**[Download epGem for Mac (.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg)**

Requires an Apple silicon Mac and macOS 26 or later. Intel Macs are not supported.

Read and organize your EPUBs and PDFs alongside supported audio and video in epGem.

## Changes since 0.7 (13)

- Improved reference opening and navigation, including more reliable verse landing.
- Matched Daily Text contents layout to publications.
- Renamed the Study interface to Notes and reordered privacy settings.
- Updated empty-state import icons.
- Unified native Mac menus and the About panel under epGem branding.
- Added manual update checking in Settings and **epGem → About epGem**, with shared progress and results, offline feedback, retry, and a link to an available release. Updates are still downloaded and installed manually.

## Install or update

Download and open the Mac ARM64 DMG below. Drag **epGem** on the left onto **Applications** on the right, then eject the disk image. For an update, first export a study backup, quit the old app, and replace it in the same location. Keep your existing app data.

The disk image contains only the epGem app and the Applications shortcut. Installation instructions and checksums are outside the image. The existing bundle and Keychain identities are retained for library and settings compatibility.

This package is **Developer ID signed but not notarized by Apple**. Verify its DMG with the accompanying SHA256SUMS.txt.

DMG SHA-256: `3c0e1cbfb7879c13b4167ccdb9d3f603a0ee124b912f13e175afe330bbff7009`

## First launch: Privacy & Security

1. Try opening the installed app once. If macOS says Apple cannot check it, dismiss the alert.
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** for epGem.
3. Confirm **Open** and authenticate if asked. Only approve the app downloaded from this repository that you trust.

This saves an exception for this app without disabling Gatekeeper. If macOS reports malware, a revoked signature, or a damaged app, stop and contact support. Managed Macs may not offer this option. [Apple's instructions](https://support.apple.com/en-us/102445).

Updates are installed manually. [Support and known limitations](https://epgem.epgem.workers.dev/support/).

GitHub’s automatic “Source code” ZIP/tar.gz downloads contain repository documentation only; use the DMG linked above to install the app.
