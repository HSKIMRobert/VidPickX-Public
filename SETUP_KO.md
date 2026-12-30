# 설치 안내 — VidPickX 3.0.0

[English](SETUP.md) · [README](README_KO.md)

## Browser-only

Manifest 기준 최소 Chrome 116입니다. 실제 제품 수락은 Windows Chrome 159에서 수행되었으며 다른 Chromium 브라우저는 동작이 다를 수 있습니다.

1. [GitHub Releases](https://github.com/HSKIMRobert/VidPickX-Public/releases)에서 `VidPickX-3.0.0-Browser.zip`을 받고 게시된 SHA-256을 확인합니다.
2. 영구 폴더에 압축 해제합니다. `chrome://extensions`에서 개발자 모드, 압축해제된 확장 프로그램 로드를 선택하고 `manifest.json`이 있는 extension 폴더를 지정합니다.
3. 확장을 고정한 뒤 저장 권한이 있는 원본 탭에서 VidPickX를 실행합니다. 저장 폴더 또는 브라우저 다운로드 폴더를 선택하고 미디어 및 제공 화질을 선택합니다.
4. 언어는 자동·영어·한국어 중 선택합니다. 필요한 사이트 권한만 허용합니다. 전체 사이트 권한은 선택 사항입니다.
5. 결과 파일을 확인합니다. 전송 결과가 불확실하면 재시도 전 저장 위치를 확인하여 원본을 보호합니다.

Browser-only는 Windows Native Host 및 Runtime 설치가 필요하지 않습니다.

File System Access 폴더 선택 기능을 지원하지 않는 Chromium 브라우저(예: 일부 Brave 환경)에서는 브라우저 다운로드 폴더를 사용하세요. 직접 폴더 선택은 브라우저 지원 여부에 따라 달라집니다.

## Full Edition (Windows x64)

Full Edition은 검증된 Runtime과 설치·제거 안내를 함께 별도 공개할 예정이며 현재 공개 설치할 수 없습니다. 개발용 명령, 허용 Origin 수동 추가, 무결성 보호 해제 또는 임의 실행 파일 대체는 지원하지 않습니다.

## 문제 해결 및 제거

문제 해결 및 확장 제거는 브라우저의 정상 관리 화면을 사용합니다. 사용자 저장 파일은 확장 설정과 별개입니다. 제거하기 전에 필요한 파일을 보존하세요.

[개인정보](PRIVACY_KO.md) 및 [보안](SECURITY_KO.md) 안내를 참고하세요.
