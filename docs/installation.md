# epGem for Mac

[English](../README.md) · [简体中文](translations/README.zh-Hans.md) · [日本語](translations/README.ja.md) · [한국어](translations/README.ko.md) · [Русский](translations/README.ru.md)

epGem brings your EPUBs, PDFs, audio, and video together in a personal reading library.

This repository contains public downloads and release information only. The application source is private.

## Availability

[Download epGem for Mac](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg). Read the [0.7 (15) release notes](release-notes/mac-v0.7-build15.md). See [Releases](https://github.com/shrill3713/epGem-downloads/releases) for version information and installation instructions.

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

**Important for 0.7 (15):** This release gives the Mac app its own epGem identity and starts a new, empty library. Data from builds 13 and 14 remains untouched in the previous storage location and is not loaded automatically. Updates after this transition retain the new library without export or reimport.

Check for a newer release in Settings or **epGem → About epGem**. The check shows progress and a result, including connection failures. When an update is available, open its GitHub release to download it.

Updates are manual. Quit epGem, replace the application in its existing installation location, and reopen it. Normal updates preserve your library and annotations; no export or reimport is required. Keep the app data when replacing the app.

## Help

- [Website](https://epgem.epgem.workers.dev/)
- [Support and FAQs](https://epgem.epgem.workers.dev/support/)
- [Privacy policy](https://epgem.epgem.workers.dev/privacy/)
- [Tutorials](https://epgem.epgem.workers.dev/tutorials/)
- Support email: epgem.p6ksu@aleeas.com

The application and bundled third-party components retain their respective licenses; publishing an installer here does not publish the application source or grant an open-source license.

## Deleting data and uninstalling

Quit other running copies of epGem before starting full removal.

**Delete Selected Data** removes the selected live library data; settings and saved backup/export archives remain.

To remove this Mac app and its local data, use **Settings → Delete Data → Delete All Local Data and Quit**, type `DELETE`, and wait for epGem to quit. Then move epGem to the Trash. Dragging the app to the Trash alone leaves its data behind. If removal fails, use Retry; interrupted removal resumes at the next launch.

Full removal includes imported copies, study data, history, internal backups, settings, epGem-owned encryption keys, caches and temporary files. Original source files on your SSD, externally saved exports, older apps’ libraries and system backups remain untouched. This is local file deletion, not a guarantee of forensic erasure. Readable working copies can exist while epGem runs; normal Mac quit clears working files, and the next launch sweeps crash leftovers.
