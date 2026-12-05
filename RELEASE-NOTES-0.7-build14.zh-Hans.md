# epGem 0.7 (14) Mac 版

[English](RELEASE-NOTES-0.7-build14.md) · [简体中文](RELEASE-NOTES-0.7-build14.zh-Hans.md) · [日本語](RELEASE-NOTES-0.7-build14.ja.md) · [한국어](RELEASE-NOTES-0.7-build14.ko.md) · [Русский](RELEASE-NOTES-0.7-build14.ru.md)

**[下载 epGem Mac 版（.dmg）](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg)**

需要 Apple 芯片 Mac 和 macOS 26 或更高版本。不支持 Intel Mac。

在 epGem 中阅读和整理 EPUB、PDF，以及支持的音频和视频。

## 相比 0.7 (13) 的更改

- 改进参考链接的打开和导航，使经文定位更加可靠。
- 调整每日经文的目录布局，使其与出版物一致。
- 将学习界面更名为笔记，并调整隐私设置的顺序。
- 更新空资料库中的导入图标。
- 将原生 Mac 菜单和关于面板统一为 epGem 品牌。
- 在设置和 **epGem → 关于 epGem** 中加入手动更新检查，共享检查进度和结果，并提供离线提示、重试和新版发行页面链接。更新仍需手动下载和安装。

## 安装或更新

下载并打开 Mac ARM64 DMG。将左侧的 **epGem** 拖到右侧的 **Applications（应用程序）**，然后推出磁盘映像。更新前，请导出学习笔记备份，退出旧应用，并在原位置替换应用。保留现有应用数据。

磁盘映像只包含 epGem 应用和应用程序快捷方式。安装说明和校验文件位于映像外。原有 bundle 和钥匙串标识保持不变，以维持资料库和设置的兼容性。

此安装包**已使用 Developer ID 签名，但未经 Apple 公证**。请使用随附的 SHA256SUMS.txt 验证 DMG。

DMG SHA-256：`3c0e1cbfb7879c13b4167ccdb9d3f603a0ee124b912f13e175afe330bbff7009`

## 首次启动：隐私与安全性

1. 先尝试打开已安装的应用。如果 macOS 提示 Apple 无法检查此应用，请关闭提示。
2. 打开**系统设置 → 隐私与安全性**，滚动到**安全性**，为 epGem 选择**仍要打开**。
3. 确认打开，并在需要时认证。只批准从此仓库下载且可信的应用。

此操作只为该应用添加例外，不会关闭 Gatekeeper。如果 macOS 提示恶意软件、签名已撤销或应用已损坏，请停止操作并联系支持。受管理的 Mac 可能不提供此选项。[Apple 的说明](https://support.apple.com/zh-cn/102445)。

更新需手动安装。[支持与已知限制](https://epgem.epgem.workers.dev/zh-hans/support/)。

GitHub 自动生成的“Source code” ZIP/tar.gz 只包含仓库文档；安装应用请使用上方的 DMG。
