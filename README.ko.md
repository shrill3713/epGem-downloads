# epGem Mac용

[English](README.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md)

epGem은 EPUB, PDF, 오디오와 동영상을 개인 독서 라이브러리에 모아 줍니다.

이 저장소는 공개 다운로드와 릴리스 정보만 제공합니다. 앱 소스 코드는 비공개입니다.

## 다운로드

[epGem Mac용 다운로드](https://github.com/shrill3713/epGem-downloads/releases/download/mac-v0.7-build14/epGem-0.7-build14-mac-arm64.dmg). [0.7 (14) 릴리스 노트](RELEASE-NOTES-0.7-build14.ko.md) 또는 [릴리스 페이지](https://github.com/shrill3713/epGem-downloads/releases)에서 버전 정보와 설치 안내를 확인하세요.

## 요구 사항

- Apple Silicon Mac(M 시리즈 프로세서).
- macOS 26 이상.
- 이 빌드는 Intel Mac을 지원하지 않습니다.

## 설치

1. **Releases**에서 공개된 버전을 선택하세요. 자동 생성되는 ‘Source code’ ZIP/tar.gz에는 앱이 아닌 저장소 문서가 들어 있습니다.
2. `epGem-…-mac-arm64.dmg`를 다운로드하고 필요하면 `SHA256SUMS.txt`도 받으세요.
3. DMG를 열고 왼쪽의 **epGem**을 오른쪽의 **Applications(응용 프로그램)**로 드래그하세요. 디스크 이미지를 추출한 뒤 응용 프로그램에서 epGem을 여세요.
4. 먼저 앱을 한 번 실행해 보세요. 이 앱은 **Developer ID로 서명되었지만 Apple 공증을 받지 않았으므로** macOS가 최초 실행을 차단할 수 있습니다.
5. Apple이 앱을 확인할 수 없다는 메시지가 나오면 닫고 **시스템 설정 → 개인정보 보호 및 보안 → 보안**에서 epGem에 대해 **확인 없이 열기**를 선택하세요. 열기를 확인하고 필요하면 인증하세요. 이 저장소에서 다운로드한 신뢰할 수 있는 앱에만 적용하세요.

이 작업은 해당 앱의 예외를 추가하며 Gatekeeper를 끄지 않습니다. 실행을 시도한 뒤 옵션이 표시되고 관리되는 Mac에서는 사용할 수 없을 수 있습니다. 악성 소프트웨어, 취소된 서명 또는 손상된 앱 경고라면 일반 최초 실행 경고로 취급하지 말고 중단하여 지원팀에 문의하세요. [Apple 안내](https://support.apple.com/ko-kr/102445)를 참고하세요.

다운로드를 검증하려면 DMG와 체크섬 파일을 같은 폴더에 넣고 그 폴더에서 `shasum -a 256 -c SHA256SUMS.txt`를 실행하세요.

## 업데이트

설정 또는 **epGem → About epGem**에서 새 릴리스를 확인할 수 있습니다. 확인 진행 상태와 결과를 표시하며 연결 실패도 안내합니다. 업데이트가 있으면 GitHub 릴리스 페이지를 열어 다운로드하세요.

업데이트는 수동입니다. 현재 앱에서 학습 메모 백업을 내보내고 앱을 종료한 뒤 같은 설치 위치의 앱을 교체하세요. 앱 데이터를 유지하고 정리 도구로 제거하지 마세요. 새 앱을 실행해 라이브러리와 주석이 유지되는지 확인하세요.

## 도움말

- [웹사이트](https://epgem.epgem.workers.dev/ko/)
- [지원 및 자주 묻는 질문](https://epgem.epgem.workers.dev/ko/support/)
- [개인정보 처리방침](https://epgem.epgem.workers.dev/ko/privacy/)
- [튜토리얼](https://epgem.epgem.workers.dev/ko/tutorials/)
- 지원 이메일: epgem.p6ksu@aleeas.com

앱과 포함된 타사 구성요소에는 각자의 라이선스가 적용됩니다. 설치 파일의 공개는 앱 소스 코드의 공개나 오픈 소스 라이선스 부여를 의미하지 않습니다.
