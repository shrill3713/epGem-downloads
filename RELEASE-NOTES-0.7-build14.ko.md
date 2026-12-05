# epGem 0.7 (14) Mac용

[English](RELEASE-NOTES-0.7-build14.md) · [简体中文](RELEASE-NOTES-0.7-build14.zh-Hans.md) · [日本語](RELEASE-NOTES-0.7-build14.ja.md) · [한국어](RELEASE-NOTES-0.7-build14.ko.md) · [Русский](RELEASE-NOTES-0.7-build14.ru.md)

**[epGem Mac용 다운로드(.dmg)](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg)**

Apple Silicon Mac과 macOS 26 이상이 필요합니다. Intel Mac은 지원하지 않습니다.

epGem에서 EPUB, PDF, 지원되는 오디오와 동영상을 읽고 정리하세요.

## 0.7 (13) 이후 변경 사항

- 참조 링크 열기와 탐색을 개선하고, 성구의 정확한 위치로 더 안정적으로 이동하도록 했습니다.
- 일용할 성구의 목차 배치를 출판물과 일치시켰습니다.
- 학습 화면의 이름을 노트로 변경하고 개인정보 설정 순서를 조정했습니다.
- 빈 라이브러리의 가져오기 아이콘을 업데이트했습니다.
- Mac 기본 메뉴와 앱 정보 패널의 브랜드를 epGem으로 통일했습니다.
- 설정과 **epGem → About epGem**에 수동 업데이트 확인을 추가했습니다. 진행 상태와 결과를 공유하며, 오프라인 안내, 재시도, 새 릴리스 링크를 제공합니다. 업데이트 다운로드와 설치는 계속 수동으로 진행합니다.

## 설치 또는 업데이트

Mac ARM64 DMG를 다운로드해 여세요. 왼쪽의 **epGem**을 오른쪽의 **Applications(응용 프로그램)**로 드래그하고 디스크 이미지를 추출하세요. 업데이트 전에는 학습 메모 백업을 내보내고 이전 앱을 종료한 뒤 같은 위치에서 교체하세요. 기존 앱 데이터는 유지하세요.

디스크 이미지에는 epGem 앱과 응용 프로그램 바로가기만 있습니다. 설치 안내와 체크섬은 이미지 외부에 있습니다. 라이브러리와 설정의 호환성을 위해 기존 bundle 및 키체인 식별자를 유지합니다.

이 패키지는 **Developer ID로 서명되었지만 Apple 공증을 받지 않았습니다**. 함께 제공되는 SHA256SUMS.txt로 DMG를 검증하세요.

DMG SHA-256: `3c0e1cbfb7879c13b4167ccdb9d3f603a0ee124b912f13e175afe330bbff7009`

## 최초 실행: 개인정보 보호 및 보안

1. 설치한 앱을 한 번 열어 보세요. macOS가 Apple이 확인할 수 없다고 알리면 메시지를 닫으세요.
2. **시스템 설정 → 개인정보 보호 및 보안 → 보안**에서 epGem의 **확인 없이 열기**를 선택하세요.
3. 열기를 확인하고 필요하면 인증하세요. 이 저장소에서 다운로드한 신뢰할 수 있는 앱에만 적용하세요.

이 작업은 해당 앱의 예외만 저장하며 Gatekeeper를 끄지 않습니다. 악성 소프트웨어, 취소된 서명 또는 앱 손상 경고가 나오면 중단하고 지원팀에 문의하세요. 관리되는 Mac에는 이 옵션이 없을 수 있습니다. [Apple 안내](https://support.apple.com/ko-kr/102445).

업데이트는 수동으로 설치합니다. [지원 및 알려진 제한 사항](https://epgem.epgem.workers.dev/ko/support/).

GitHub의 자동 ‘Source code’ ZIP/tar.gz는 저장소 문서만 포함합니다. 앱 설치에는 위의 DMG를 사용하세요.
