# VidPickX 3.0.0

![VidPickX](docs/brand/logo.svg)

[English](README.md) · [설치](SETUP_KO.md) · [개인정보](PRIVACY_KO.md) · [보안](SECURITY_KO.md)

VidPickX는 웹페이지에서 지원되는 미디어를 탐지하여 로컬에 저장하는 Chromium Manifest V3 확장 프로그램입니다. 별도 VidPickX 계정이나 클라우드 서비스가 필요하지 않습니다.

[**GitHub Releases에서 Browser-only 3.0.0 다운로드**](https://github.com/HSKIMRobert/VidPickX-Public/releases)

`VidPickX-3.0.0-Browser.zip`을 내려받고 게시된 SHA-256을 확인하세요.

## 주요 기능

- 지원되는 직접 MP4/WebM, 이미지, 완료된 HLS 및 BAND 콘텐츠 저장.
- 영상 제목 검색, 파일명 제안, 제공되는 화질 선택.
- 브라우저가 지원하는 경우 직접 폴더 또는 브라우저 다운로드 폴더 선택. 진행 상태 확인, 취소 및 기존 파일 자동 덮어쓰기 방지.
- 한국어·영어 지원, 필요한 사이트 권한만 허용. 전체 사이트 접근은 선택 사항.
- 페이지 귀속이 확인되지 않은 미디어는 개별 저장할 수 있으며 자동 일괄 선택에서 제외됩니다.

## Edition 비교

| | Browser-only | Full (Windows x64) |
|---|---|---|
| 출시 상태 | 첫 공개 Edition 3.0.0 | 별도 후속 공개 예정 |
| 미디어 저장 | 브라우저 기능 | 브라우저 기능 및 지원되는 Native 처리 |
| Runtime | Native Host, Python, Node, FFmpeg 불필요 | YouTube 화질 선택, 영상·음성 결합 및 병합 등 지원되는 추가 기능을 위한 로컬 Native Runtime |

실제 제공 해상도별로 화질을 표시하며, 동일 해상도에서 제공되는 경우 H.264를 우선합니다. 고급 선택은 코덱 및 FPS 선택을 유지합니다. Native 기능은 후속 Full Edition에 해당하며 Browser-only에서는 사용할 수 없습니다.

## 설치 및 지원 브라우저

Manifest 기준 Chrome 116 이상이 필요하며, 실제 제품 수락시험은 Windows Chrome 159에서 수행되었습니다. 다른 Chromium 브라우저는 동작이 다를 수 있습니다. 일부 Brave 환경에서 직접 폴더 선택이 지원되지 않으면 브라우저 다운로드 폴더를 사용하세요.

ZIP을 영구 폴더에 압축 해제하고 `chrome://extensions`에서 개발자 모드를 켠 뒤 `manifest.json`이 있는 폴더를 로드하세요. 자세한 내용은 [설치 안내](SETUP_KO.md)를 참고하세요. Chrome 웹 스토어에는 등록되어 있지 않습니다.

저장 권한이 있는 콘텐츠만 사용하세요. DRM, 접근 제한 우회 및 지원하지 않는 라이브/스트리밍 형식은 범위 밖입니다. 사이트의 계속된 지원을 보장하지 않습니다.

## 라이선스·개인정보·보안

VidPickX 자체 보유 자료 저작권 © 2026 Haksoo Kim. VidPickX는 독점 Freeware이며 오픈소스 소프트웨어가 아닙니다. Freeware License v1.0 발효 시 개인·교육·기업 내부 무료 사용 및 자신의 사용을 위한 개인적 소스 수정을 허용합니다. 원본·수정본 재배포는 사전 승인 필요, 상업적 재판매·경쟁 제품 재포장·제품명 및 로고 무단 사용은 법률 및 별도 라이선스 허용 범위를 제외하고 금지됩니다. 향후 유료 버전 출시 권리를 유보하며 외부 오픈소스 라이선스는 유지합니다.

[라이선스](LICENSE_KO.md), [적용 범위](LICENSE_SCOPE.md), [제3자 고지](THIRD_PARTY_NOTICES.md), [브랜드 정책](TRADEMARK.md), [개인정보](PRIVACY_KO.md), [보안](SECURITY_KO.md)을 참고하세요. 공개 저장소는 사용자 문서·브랜드·언어 자료만 제공하며 비공개 개발 이력과 구현 소스는 직접 등록하지 않습니다. 설치 ZIP에 포함된 구현은 열람할 수 있습니다.
