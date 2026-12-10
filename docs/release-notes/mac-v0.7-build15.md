<details open>
<summary>English</summary>

> **Localization status:** Only English has been confirmed. Simplified Chinese, Japanese, Korean and Russian translations are provided but have not yet been verified by fluent speakers. Translation accuracy and wording still require human review.

# epGem 0.7 (15) for Mac

English · 简体中文 · 日本語 · 한국어 · Русский

### What changes in build 15

The Mac app now has an independent epGem identity. **When moving from build 14 or earlier, build 15 starts with an empty library.** It does not automatically migrate or delete the previous library or encryption key. To bring your content across, export publications and study data from the previous app, then import those compatible files into build 15. Keep the previous app and its data until you have checked your imports. Later updates using this new identity preserve the new library.

The interface supports English, Simplified Chinese, Japanese, Korean, and Russian. This release also refines Mac window branding and native notes/backup saving. iPhone and iPad releases are managed separately.

**[Download epGem for Mac (.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)**

Requires an Apple silicon Mac and macOS 26 or later. Intel Macs are not supported.

Read and organize your EPUBs and PDFs alongside supported audio and video in epGem.

### Install or update

Download and open the Mac ARM64 DMG. Drag **epGem** on the left onto **Applications** on the right, then eject the disk image. When replacing an installed copy, quit it first, replace it in the same location, and reopen it.

The disk image contains only the epGem app and the Applications shortcut. Installation instructions and checksums are outside the image. The Mac executable, storage paths, and new export filenames now use epGem names. Transfer files exported by earlier versions can still be imported.

This package is **Developer ID signed but not notarized by Apple**. Verify its DMG with the accompanying SHA256SUMS.txt.

DMG SHA-256: `fb577834c72a87843256e0ae9fb4600a0ed8eedc34dad22861139a0c51bf3341`

### First launch: Privacy & Security

1. Try opening the installed app once. If macOS says Apple cannot check it, dismiss the alert.
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** for epGem.
3. Confirm **Open** and authenticate if asked. Only approve the app downloaded from this repository that you trust.

This saves an exception for this app without disabling Gatekeeper. If macOS reports malware, a revoked signature, or a damaged app, stop and contact support. Managed Macs may not offer this option. [Apple's instructions](https://support.apple.com/en-us/102445).

Updates are installed manually. [Support and known limitations](https://epgem.epgem.workers.dev/support/).

GitHub’s automatic “Source code” ZIP/tar.gz downloads contain repository documentation only; use the DMG linked above to install the app.

### Deleting data and uninstalling

Quit other running copies of epGem before starting full removal.

**Delete Selected Data** removes the selected live library data; settings and saved backup/export archives remain.

To remove this Mac app and its local data, use **Settings → Delete Data → Delete All Local Data and Quit**, type `DELETE`, and wait for epGem to quit. Then move epGem to the Trash. Dragging the app to the Trash alone leaves its data behind. If removal fails, use Retry; interrupted removal resumes at the next launch.

Full removal includes imported copies, study data, history, internal backups, settings, epGem-owned encryption keys, caches and temporary files. Original source files on your SSD, externally saved exports, older apps’ libraries and system backups remain untouched. This is local file deletion, not a guarantee of forensic erasure. Readable working copies can exist while epGem runs; normal Mac quit clears working files, and the next launch sweeps crash leftovers.

</details>

<details>
<summary>简体中文</summary>

> **本地化确认状态：** 目前仅英语版本已获确认。简体中文、日语、韩语和俄语翻译已提供，但尚未经熟练使用相应语言的人士核实。翻译的准确性和措辞仍需人工审核。

# epGem 0.7 (15) Mac 版

English · 简体中文 · 日本語 · 한국어 · Русский

### 构建 15 的变化

Mac 应用现使用独立的 epGem 身份。**从构建 14 或更早版本转用构建 15 时，资料库最初为空。** 应用不会自动迁移或删除旧资料库及其加密密钥。如需转移内容，请先在旧应用中导出出版物和学习资料，再将兼容文件导入构建 15。确认导入结果前，请保留旧应用及其数据。以后沿用新身份的更新会保留新资料库。

界面支持英语、简体中文、日语、韩语和俄语。本版本还改进了 Mac 窗口品牌显示以及笔记和备份的原生保存操作。iPhone 和 iPad 版本单独发布。

**[下载 epGem Mac 版（.dmg）](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)**

需要 Apple 芯片 Mac 和 macOS 26 或更高版本。不支持 Intel Mac。

在 epGem 中阅读和整理 EPUB、PDF，以及支持的音频和视频。

### 安装或更新

下载并打开 Mac ARM64 DMG。将左侧的 **epGem** 拖到右侧的 **Applications（应用程序）**，然后推出磁盘映像。替换已安装的应用前，请先退出，在原位置替换后重新打开。

磁盘映像只包含 epGem 应用和应用程序快捷方式。安装说明和校验文件位于映像外。Mac 可执行文件、存储路径和新导出文件名现使用 epGem 命名。旧版本导出的传输文件仍可导入。

此安装包**已使用 Developer ID 签名，但未经 Apple 公证**。请使用随附的 SHA256SUMS.txt 验证 DMG。

DMG SHA-256：`fb577834c72a87843256e0ae9fb4600a0ed8eedc34dad22861139a0c51bf3341`

### 首次启动：隐私与安全性

1. 先尝试打开已安装的应用。如果 macOS 提示 Apple 无法检查此应用，请关闭提示。
2. 打开**系统设置 → 隐私与安全性**，滚动到**安全性**，为 epGem 选择**仍要打开**。
3. 确认打开，并在需要时认证。只批准从此仓库下载且可信的应用。

此操作只为该应用添加例外，不会关闭 Gatekeeper。如果 macOS 提示恶意软件、签名已撤销或应用已损坏，请停止操作并联系支持。受管理的 Mac 可能不提供此选项。[Apple 的说明](https://support.apple.com/zh-cn/102445)。

更新需手动安装。[支持与已知限制](https://epgem.epgem.workers.dev/zh-hans/support/)。

GitHub 自动生成的“Source code” ZIP/tar.gz 只包含仓库文档；安装应用请使用上方的 DMG。

### 删除数据与卸载

开始完整删除前，请先退出其他正在运行的 epGem 副本。

**删除所选数据**会删除所选的当前资料库数据，保留设置和已保存的备份／导出存档。

要卸载 Mac 应用及其本地数据，请先使用**设置 → 删除数据 → 删除所有本地数据并退出**，输入 `DELETE`，等待 epGem 退出，再将应用移到废纸篓。仅移到废纸篓会留下数据。删除失败时请重试；若中断，下次启动会继续。

完整删除包括导入的副本、学习资料、历史记录、内部备份、设置、epGem 自有加密密钥、缓存和临时文件。SSD 上的原始源文件、外部导出文件、旧应用的资料库和系统备份不会被删除。这是本地文件删除，不保证取证级擦除。应用运行时可能存在可读工作副本；正常退出 Mac 应用时会清理工作文件，崩溃后的下次启动会清理残留。

</details>

<details>
<summary>日本語</summary>

> **ローカライズの確認状況：** 確認済みなのは英語のみです。簡体字中国語、日本語、韓国語、ロシア語の翻訳も提供していますが、各言語に堪能な方による確認はまだ行われていません。翻訳の正確さや表現について、人によるレビューが必要です。

# epGem 0.7 (15) Mac 版

English · 简体中文 · 日本語 · 한국어 · Русский

### ビルド 15 の変更点

Mac アプリは独立した epGem の識別情報を使用します。**ビルド 14 以前から移行すると、ビルド 15 のライブラリは空の状態で始まります。** 以前のライブラリや暗号化キーを自動的に移行または削除することはありません。以前のアプリから出版物と学習データをエクスポートし、互換性のあるファイルをビルド 15 にインポートしてください。インポートを確認するまで、以前のアプリとデータを保持してください。新しい識別情報を使用する今後の更新では、新しいライブラリが保持されます。

インターフェイスは英語、簡体字中国語、日本語、韓国語、ロシア語に対応しています。Mac ウインドウのブランド表示と、メモやバックアップのネイティブ保存操作も改善しました。iPhone と iPad のリリースは個別に管理されます。

**[epGem Mac 版をダウンロード（.dmg）](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)**

Apple シリコン Mac と macOS 26 以降が必要です。Intel Mac には対応していません。

epGem で EPUB、PDF、対応する音声や動画を読み、整理できます。

### インストール・更新

Mac ARM64 DMG をダウンロードして開き、左の **epGem** を右の **Applications（アプリケーション）** にドラッグしてから、ディスクイメージを取り出します。インストール済みのアプリを置き換える場合は、先に終了し、同じ場所で置き換えてから再度開いてください。

ディスクイメージには epGem とアプリケーションへのショートカットのみが入っています。インストール手順とチェックサムはイメージの外にあります。Mac の実行ファイル、保存先のパス、新しく書き出すファイル名に epGem の名前を使用します。以前のバージョンで書き出した転送ファイルも引き続き読み込めます。

このパッケージは **Developer ID で署名されていますが、Apple の公証は受けていません**。付属の SHA256SUMS.txt で DMG を検証してください。

DMG SHA-256：`fb577834c72a87843256e0ae9fb4600a0ed8eedc34dad22861139a0c51bf3341`

### 初回起動：プライバシーとセキュリティ

1. インストールしたアプリを一度開いてみます。Apple が確認できないという警告が出たら閉じます。
2. **システム設定 → プライバシーとセキュリティ → セキュリティ**で epGem の**このまま開く**を選びます。
3. 開くことを確認し、必要なら認証します。このリポジトリからダウンロードした、信頼できるアプリにのみ行ってください。

この操作はこのアプリの例外を保存するだけで、Gatekeeper を無効にしません。マルウェア、署名の失効、破損の警告が出たら中止し、サポートに連絡してください。管理対象の Mac ではこの項目がない場合があります。[Apple の説明](https://support.apple.com/ja-jp/102445)。

更新は手動でインストールします。[サポートと制限事項](https://epgem.epgem.workers.dev/ja/support/)。

GitHub が自動生成する「Source code」の ZIP/tar.gz はリポジトリの文書だけです。アプリのインストールには上記の DMG を使用してください。

### データの削除とアンインストール

完全に削除する前に、実行中のほかの epGem を終了してください。

**選択したデータを削除**は、選択した現在のライブラリデータを削除します。設定と保存済みのバックアップ／書き出しアーカイブは保持されます。

Mac アプリとローカルデータを削除するには、**設定 → データを削除 → すべてのローカルデータを削除して終了**を選び、`DELETE` と入力し、epGem の終了を待ってからアプリをゴミ箱に移動してください。ゴミ箱への移動だけではデータが残ります。失敗した場合は再試行してください。中断した削除は次回の起動時に再開します。

取り込んだコピー、学習データ、履歴、内部バックアップ、設定、epGem 所有の暗号化キー、キャッシュ、一時ファイルを削除します。SSD 上の元のファイル、外部の書き出しファイル、旧アプリのライブラリ、システムのバックアップは保持します。これはローカルファイルの削除であり、復元不能な消去を保証しません。実行中は読み取り可能な作業用コピーが存在する場合があります。Mac で通常終了すると作業用ファイルを削除し、異常終了後の残存ファイルは次回の起動時に削除します。

</details>

<details>
<summary>한국어</summary>

> **현지화 검증 상태:** 영어만 확인되었습니다. 중국어 간체, 일본어, 한국어, 러시아어 번역도 제공되지만, 각 언어에 능통한 사용자의 검증은 아직 이루어지지 않았습니다. 번역의 정확성과 표현은 사람의 검토가 필요합니다.

# epGem 0.7 (15) Mac용

English · 简体中文 · 日本語 · 한국어 · Русский

### 빌드 15의 변경 사항

Mac 앱은 독립적인 epGem 앱 식별자를 사용합니다. **빌드 14 이전 버전에서 전환하면 빌드 15는 빈 보관함으로 시작합니다.** 이전 보관함이나 암호화 키를 자동으로 이전하거나 삭제하지 않습니다. 이전 앱에서 출판물과 학습 데이터를 내보낸 다음 호환 파일을 빌드 15로 가져오세요. 가져온 내용을 확인할 때까지 이전 앱과 데이터를 보관하세요. 새 식별자를 사용하는 이후 업데이트에서는 새 보관함이 유지됩니다.

인터페이스는 영어, 중국어 간체, 일본어, 한국어, 러시아어를 지원합니다. Mac 윈도우의 브랜드 표시와 메모 및 백업의 기본 저장 작업도 개선했습니다. iPhone 및 iPad 버전은 별도로 출시됩니다.

**[epGem Mac용 다운로드(.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)**

Apple Silicon Mac과 macOS 26 이상이 필요합니다. Intel Mac은 지원하지 않습니다.

epGem에서 EPUB, PDF, 지원되는 오디오와 동영상을 읽고 정리하세요.

### 설치 또는 업데이트

Mac ARM64 DMG를 다운로드해 여세요. 왼쪽의 **epGem**을 오른쪽의 **Applications(응용 프로그램)**로 드래그하고 디스크 이미지를 추출하세요. 설치된 앱을 교체할 때는 먼저 종료하고 같은 위치에서 교체한 다음 다시 여세요.

디스크 이미지에는 epGem 앱과 응용 프로그램 바로가기만 있습니다. 설치 안내와 체크섬은 이미지 외부에 있습니다. Mac 실행 파일, 저장 경로, 새로 내보내는 파일 이름에 epGem 이름을 사용합니다. 이전 버전에서 내보낸 전송 파일도 계속 가져올 수 있습니다.

이 패키지는 **Developer ID로 서명되었지만 Apple 공증을 받지 않았습니다**. 함께 제공되는 SHA256SUMS.txt로 DMG를 검증하세요.

DMG SHA-256: `fb577834c72a87843256e0ae9fb4600a0ed8eedc34dad22861139a0c51bf3341`

### 최초 실행: 개인정보 보호 및 보안

1. 설치한 앱을 한 번 열어 보세요. macOS가 Apple이 확인할 수 없다고 알리면 메시지를 닫으세요.
2. **시스템 설정 → 개인정보 보호 및 보안 → 보안**에서 epGem의 **확인 없이 열기**를 선택하세요.
3. 열기를 확인하고 필요하면 인증하세요. 이 저장소에서 다운로드한 신뢰할 수 있는 앱에만 적용하세요.

이 작업은 해당 앱의 예외만 저장하며 Gatekeeper를 끄지 않습니다. 악성 소프트웨어, 취소된 서명 또는 앱 손상 경고가 나오면 중단하고 지원팀에 문의하세요. 관리되는 Mac에는 이 옵션이 없을 수 있습니다. [Apple 안내](https://support.apple.com/ko-kr/102445).

업데이트는 수동으로 설치합니다. [지원 및 알려진 제한 사항](https://epgem.epgem.workers.dev/ko/support/).

GitHub의 자동 ‘Source code’ ZIP/tar.gz는 저장소 문서만 포함합니다. 앱 설치에는 위의 DMG를 사용하세요.

### 데이터 삭제 및 앱 제거

전체 삭제를 시작하기 전에 실행 중인 다른 epGem 사본을 종료하세요.

**선택한 데이터 삭제**는 선택한 현재 보관함 데이터를 삭제하며, 설정과 저장된 백업·내보내기 파일은 유지합니다.

Mac 앱과 로컬 데이터를 제거하려면 **설정 → 데이터 삭제 → 모든 로컬 데이터 삭제 후 종료**를 선택하고 `DELETE`를 입력한 뒤 epGem이 종료될 때까지 기다리세요. 그런 다음 앱을 휴지통으로 옮기세요. 앱만 휴지통으로 옮기면 데이터가 남습니다. 실패하면 다시 시도하세요. 중단된 삭제는 다음 실행 시 계속됩니다.

가져온 사본, 학습 데이터, 기록, 내부 백업, 설정, epGem 소유 암호화 키, 캐시와 임시 파일을 삭제합니다. SSD의 원본 파일, 외부에 저장한 내보내기 파일, 이전 앱의 보관함과 시스템 백업은 유지됩니다. 이는 로컬 파일 삭제이며 포렌식 복구 불가능한 삭제를 보장하지 않습니다. 실행 중에는 읽을 수 있는 작업 사본이 존재할 수 있습니다. Mac에서 정상 종료하면 작업 파일을 정리하며 비정상 종료 후 남은 파일은 다음 실행 시 정리합니다.

</details>

<details>
<summary>Русский</summary>

> **Статус локализации:** Подтверждена только английская версия. Переводы на упрощённый китайский, японский, корейский и русский языки доступны, но ещё не проверены людьми, свободно владеющими соответствующими языками. Точность перевода и формулировки всё ещё требуют проверки человеком.

# epGem 0.7 (15) для Mac

English · 简体中文 · 日本語 · 한국어 · Русский

### Изменения в сборке 15

Приложение для Mac теперь использует отдельный идентификатор epGem. **При переходе со сборки 14 или более ранней версии сборка 15 запускается с пустой библиотекой.** Прежняя библиотека и ключ шифрования не переносятся автоматически и не удаляются. Экспортируйте публикации и учебные данные из прежнего приложения, затем импортируйте совместимые файлы в сборку 15. Сохраните прежнее приложение и его данные до проверки импорта. Последующие обновления с новым идентификатором сохраняют новую библиотеку.

Интерфейс поддерживает английский, упрощённый китайский, японский, корейский и русский языки. Также улучшены оформление окон Mac и сохранение заметок и резервных копий через системный диалог. Версии для iPhone и iPad выпускаются отдельно.

**[Скачать epGem для Mac (.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build15/epGem-0.7-build15-mac-arm64.dmg)**

Нужны Mac с Apple Silicon и macOS 26 или новее. Mac с Intel не поддерживаются.

Читайте и упорядочивайте EPUB, PDF, поддерживаемые аудио и видео в epGem.

### Установка или обновление

Скачайте и откройте DMG для Mac ARM64. Перетащите **epGem** слева на **Applications (Программы)** справа, затем извлеките образ диска. При замене установленного приложения сначала закройте его, замените в том же месте и откройте снова.

В образе находятся только epGem и ярлык Программ. Инструкция и контрольные суммы расположены вне образа. Исполняемый файл Mac, пути хранения и имена новых файлов экспорта используют название epGem. Файлы переноса из предыдущих версий по-прежнему можно импортировать.

Пакет **подписан Developer ID, но не прошёл нотариальное заверение Apple**. Проверьте DMG с помощью прилагаемого SHA256SUMS.txt.

SHA-256 DMG: `fb577834c72a87843256e0ae9fb4600a0ed8eedc34dad22861139a0c51bf3341`

### Первый запуск: конфиденциальность и безопасность

1. Попробуйте открыть установленное приложение. Если macOS сообщает, что Apple не может его проверить, закройте предупреждение.
2. В **Системных настройках → Конфиденциальность и безопасность** прокрутите до раздела безопасности и разрешите открытие epGem кнопкой **Всё равно открыть**.
3. Подтвердите открытие и при необходимости пройдите аутентификацию. Разрешайте только доверенное приложение, скачанное из этого репозитория.

Это сохраняет исключение для приложения без отключения Gatekeeper. При предупреждении о вредоносном ПО, отозванной подписи или повреждении остановитесь и обратитесь в поддержку. На управляемых Mac кнопка может отсутствовать. [Инструкция Apple](https://support.apple.com/ru-ru/102445).

Обновления устанавливаются вручную. [Поддержка и известные ограничения](https://epgem.epgem.workers.dev/ru/support/).

Автоматические архивы «Source code» ZIP/tar.gz на GitHub содержат только документацию. Для установки используйте DMG по ссылке выше.

### Удаление данных и приложения

Перед полным удалением закройте другие запущенные копии epGem.

**Удалить выбранные данные** удаляет выбранные текущие данные библиотеки; настройки и сохранённые архивы резервных копий и экспорта сохраняются.

Для удаления приложения Mac и его локальных данных выберите **Настройки → Удалить данные → Удалить все локальные данные и выйти**, введите `DELETE` и дождитесь завершения epGem. Затем переместите приложение в Корзину. Перемещение только приложения оставляет его данные. При ошибке повторите попытку; прерванное удаление продолжится при следующем запуске.

Удаляются импортированные копии, учебные данные, история, внутренние резервные копии, настройки, принадлежащие epGem ключи шифрования, кэш и временные файлы. Исходные файлы на SSD, экспорт вне приложения, библиотеки старых приложений и системные резервные копии сохраняются. Это удаление локальных файлов без гарантии невозможности экспертного восстановления. Во время работы возможны читаемые рабочие копии. Обычный выход на Mac очищает рабочие файлы; остатки после аварийного завершения удаляются при следующем запуске.

</details>
