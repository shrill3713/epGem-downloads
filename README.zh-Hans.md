# epGem Mac 版

[English](README.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md)

epGem 将 EPUB、PDF、音频和视频整合到个人阅读资料库中。

此仓库仅提供公开下载和发行信息。应用源代码不公开。

## 下载

[下载 epGem Mac 版](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)。请阅读 [0.7 (15) 发行说明](https://github.com/shrill3713/epGem-downloads/releases/tag/mac-v0.7-build15)，或在[发行页面](https://github.com/shrill3713/epGem-downloads/releases)查看版本信息和安装说明。

## 系统要求

- Apple 芯片 Mac（M 系列处理器）。
- macOS 26 或更高版本。
- 此版本不支持 Intel Mac。

## 安装

1. 打开 **Releases** 并选择已发布的版本。自动生成的“Source code” ZIP/tar.gz 只包含仓库文档，不包含应用。
2. 下载 `epGem-…-mac-arm64.dmg`，也可下载 `SHA256SUMS.txt`。
3. 打开 DMG，将左侧的 **epGem** 拖到右侧的 **Applications（应用程序）**。推出磁盘映像，然后从应用程序中打开 epGem。
4. 先尝试打开应用。此下载版本**已使用 Developer ID 签名，但未经 Apple 公证**，因此 macOS 可能阻止首次启动。
5. 如果 macOS 提示 Apple 无法检查此应用，请关闭提示，打开**系统设置 → 隐私与安全性**，滚动到**安全性**，为 epGem 选择**仍要打开**。确认打开，并在需要时认证。仅对从此仓库下载且可信的应用执行此操作。

此操作只为该应用添加例外，不会关闭 Gatekeeper。该选项在尝试启动后出现，受管理的 Mac 可能不提供。如果 macOS 提示恶意软件、签名已撤销或应用已损坏，请停止操作并联系支持，不要将其视为普通的首次启动警告。参阅 [Apple 的打开说明](https://support.apple.com/zh-cn/102445)。

验证下载：将 DMG 和校验文件放在同一文件夹，在该文件夹中运行 `shasum -a 256 -c SHA256SUMS.txt`。

## 更新

**0.7 (15) 重要说明：** 此版本为 Mac 应用使用独立的 epGem 标识，并从新的空资料库开始。版本 13 和 14 的数据仍保留在原存储位置，不会自动载入。完成此次转换后，后续更新会保留新资料库，无需导出或重新导入。

可在设置或 **epGem → 关于 epGem** 中检查新版。检查会显示进度和结果，包括网络连接失败的提示。有更新时，可打开发行页面下载。

更新需手动安装。退出 epGem，在原安装位置替换应用，然后重新打开。常规更新会保留资料库和批注，无需导出或重新导入。替换应用时请保留应用数据。

## 帮助

- [网站](https://epgem.epgem.workers.dev/zh-hans/)
- [支持与常见问题](https://epgem.epgem.workers.dev/zh-hans/support/)
- [隐私政策](https://epgem.epgem.workers.dev/zh-hans/privacy/)
- [教程](https://epgem.epgem.workers.dev/zh-hans/tutorials/)
- 支持邮箱：epgem.p6ksu@aleeas.com

应用及捆绑的第三方组件保留各自的许可。在此发布安装包不代表公开应用源代码，也不授予开源许可。

## 删除数据与卸载

开始完整删除前，请先退出其他正在运行的 epGem 副本。

**删除所选数据**会删除所选的当前资料库数据，保留设置和已保存的备份／导出存档。

要卸载 Mac 应用及其本地数据，请先使用**设置 → 删除数据 → 删除所有本地数据并退出**，输入 `DELETE`，等待 epGem 退出，再将应用移到废纸篓。仅移到废纸篓会留下数据。删除失败时请重试；若中断，下次启动会继续。

完整删除包括导入的副本、学习资料、历史记录、内部备份、设置、epGem 自有加密密钥、缓存和临时文件。SSD 上的原始源文件、外部导出文件、旧应用的资料库和系统备份不会被删除。这是本地文件删除，不保证取证级擦除。应用运行时可能存在可读工作副本；正常退出 Mac 应用时会清理工作文件，崩溃后的下次启动会清理残留。
