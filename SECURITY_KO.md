# 보안 — VidPickX 3.0.0

[English](SECURITY.md) · [개인정보](PRIVACY_KO.md) · [설치](SETUP_KO.md)

본 릴리즈는 보안 인증 또는 완전한 보안을 보장하지 않습니다.

## Browser-only

신규 설치에서는 사이트별 권한이 기본이며 전체 HTTP/HTTPS 접근은 선택 사항입니다. 사용하지 않는 권한을 검토하고 철회하세요. URL, 요청 및 파일 목적지 검사는 위험을 줄이지만 모든 네트워크 공격이나 파일 경합 방지를 보장하지 않습니다.

Browser-only에는 Native Host, Native Runtime 및 Runtime 실행 파일이 포함되지 않습니다.

## Full Edition (후속 공개 예정)

Full Edition은 Runtime 출처, 보안, 라이선스 및 재배포 요건을 확인한 뒤 별도 공개할 예정입니다. Native 네트워크 접근은 별도입니다. Native Messaging은 브라우저 표준 허용 Origin 정책 및 설치된 Manifest Origin 검사를 사용하며 동일 사용자로 실행되는 로컬 프로세스를 별도로 인증하는 경계는 아닙니다. Runtime 및 파일 보호를 유지하고 공식 지원 설치 구성만 사용해야 합니다. 현재 Full Edition은 공개 설치할 수 없습니다.

## 오류 및 취약점 신고

일반 오류 및 개선 요청은 공식 저장소의 Issues가 제공될 때 이용하세요. 보안 취약점은 비공개 취약점 신고(Private Vulnerability Reporting) 채널이 개설된 후 해당 채널을 이용하고 상세 내용을 공개하지 마세요. 공개 Issue에 개인 미디어 URL, 접근 토큰, 식별 가능한 로그 또는 개인 파일을 공유하지 마세요. 무결점 보안 또는 지원 SLA는 보장하지 않습니다.
