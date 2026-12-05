# epGem for Mac

[English](README.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md)

epGem brings your EPUBs, PDFs, audio, and video together in a personal reading library.

This repository contains public downloads and release information only. The application source is private.

## Availability

[Download epGem for Mac](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg). Read the [0.7 (14) release notes](RELEASE-NOTES-0.7-build14.md). See [Releases](https://github.com/shrill3713/epGem-downloads/releases) for version information and installation instructions.

## Requirements

- Apple silicon Mac (M-series processor).
- macOS 26 or later.
- Intel Macs are not supported by this build.

## Installation

1. Open **Releases** and select a published version. The automatic “Source code” ZIP/tar.gz archives contain this repository’s documentation, not the application.
2. Download its `epGem-…-mac-arm64.dmg` and, optionally, `SHA256SUMS.txt`.
3. Open the DMG and drag **epGem** on the left onto **Applications** on the right. Eject the disk image, then open epGem from Applications.
4. Try opening the application once. This download is **Developer ID signed but not notarized by Apple**, so macOS may block the first launch.
5. If macOS says Apple cannot check the app, dismiss the alert, open **System Settings → Privacy & Security**, scroll to **Security**, and choose **Open Anyway** for epGem. Confirm **Open** and authenticate if asked. Do this only for the app you downloaded from this repository and trust.

This creates an exception for this application; it does not turn off Gatekeeper. The option appears after an attempted launch and may be unavailable on managed Macs. If macOS reports malware, a revoked signature, or a damaged app, stop and contact support rather than treating that as the ordinary first-launch warning. See [Apple's opening instructions](https://support.apple.com/en-us/102445).

To verify the download, place the DMG and checksum file in the same folder and run `shasum -a 256 -c SHA256SUMS.txt` there.

## Updating

Check for a newer release in Settings or **epGem → About epGem**. The check shows progress and a result, including connection failures. When an update is available, open its GitHub release to download it.

Updates are manual. Export a study backup from the current app, quit it, and replace the application in its existing installation location. Keep your app data; do not uninstall it with a cleanup tool. Launch the replacement and confirm your library and annotations remain available.

## Help

- [Website](https://epgem.epgem.workers.dev/)
- [Support and FAQs](https://epgem.epgem.workers.dev/support/)
- [Privacy policy](https://epgem.epgem.workers.dev/privacy/)
- [Tutorials](https://epgem.epgem.workers.dev/tutorials/)
- Support email: epgem.p6ksu@aleeas.com

The application and bundled third-party components retain their respective licenses; publishing an installer here does not publish the application source or grant an open-source license.
