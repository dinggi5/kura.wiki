# Kura 공식 위키

[**Kura**](https://github.com/dinggi5/kura)의 시스템 구조, `x402` 결제·정산 방식, 보안 모델, 로드맵, 빌드·배포 절차를 범주별로 정리한 공식 문서 허브입니다.
설치 방법과 MCP 도구 요약은 [**저장소 README**](https://github.com/dinggi5/kura#readme)에서 먼저 확인하실 수 있습니다.

---

## 문서 안내

### 개요 · 로드맵
- [**로드맵 및 향후 계획**](Roadmap) — Base 단일화(`v0.6`), 차세대 보안 계층·AI 예산 위임장(`v0.7`), 키체인 무결성·무서버 결제 검증기(`v0.8`), 경로 전환·카탈로그·호스트/에이전트별 자율 결제(`v0.9`), 키체인 서명·HMAC 인증·스위스 그리드 UI 전면 개편(`v0.9.1`) 및 장기 계획

### 시스템 구조 · 결제
- [**시스템 아키텍처 & 신뢰 경계**](Architecture) — 지갑(`Kura.app`) · 어댑터(`kura-mcp` · `kura-cli`) 프로세스 분리, `~/.kura` 기본 경로(기존 `~/.jigap` 호환), 큰 창 2단 화면 구성, 결제 수명주기, 코드베이스 지도 및 로컬 데이터 파일 명세
- [**x402 결제 · 정산**](x402-Payment-and-Settlement) — Base USDC EIP-3009(`transferWithAuthorization`) 서명, 페이실리테이터 정산, 리다이렉트 차단, 응답 캐시, 오프라인 정적 카탈로그 7종 및 큰 창 `x402 서비스` 탐색, 조달 영수증 및 온체인 확정·환불 규칙

### 보안 · 개발 · 배포
- [**보안 모델 · 방어 계층 · 한계**](Security-Model) — 주체별 위협 모델, Argon2id + AES-256-GCM 암호화, 설정 봉인(`seal`)·계정 0 서명 키체인 기준값(`AnchorV2`)·HMAC 체크포인트(`HEAD_V2`)·Data Protection Keychain 우선 경로, 자율 결제 통제, 상시 안전장치 4종, 서명 전 시뮬레이션 및 현재 남아 있는 한계
- [**개발 · CI 검증 · 배포 및 서명**](Build-and-Release) — `npm run check` 파이프라인, macOS Developer ID 서명·Apple 공증·선택적 프로비저닝 프로파일 분리 서명, Homebrew Cask 및 MCP 레지스트리 발행 절차

---

## 목적별 추천 읽기 경로

| 목적 | 추천 순서 |
| :--- | :--- |
| **처음 사용 · 도입 검토** | [저장소 README](https://github.com/dinggi5/kura#readme) → [x402 결제 · 정산](x402-Payment-and-Settlement) → [로드맵 및 향후 계획](Roadmap) |
| **아키텍처 검토** | [시스템 아키텍처 & 신뢰 경계](Architecture) → [x402 결제 · 정산](x402-Payment-and-Settlement) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |
| **보안 감사 · 검토** | [보안 모델 · 방어 계층 · 한계](Security-Model) → [보안 정책 (SECURITY.md)](https://github.com/dinggi5/kura/blob/main/SECURITY.md) → [시스템 아키텍처 & 신뢰 경계](Architecture) |
| **기여 · 로컬 빌드** | [CONTRIBUTING.md](https://github.com/dinggi5/kura/blob/main/CONTRIBUTING.md) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |

---

## 현재 구성 요약 (`v0.9.1`)

| 항목 | 현황 |
| :--- | :--- |
| **지원&nbsp;플랫폼** | Apple Silicon Mac (macOS 11 이상 · Developer ID 서명 · Apple 공증 · Homebrew Cask / DMG · 프로덕션 WebView strict CSP) |
| **화면&nbsp;·&nbsp;아이콘** | 큰 창 64px 흰 레일 · 스위스 그리드 2단 레이아웃(홈 · 거래 내역 · x402 서비스 · AI 연결 · 설정 · 도움말 · 백업) + 420px 메뉴바 팝오버, 순백 스위스 열쇠구멍 앱·메뉴바 아이콘 |
| **로컬&nbsp;데이터&nbsp;·&nbsp;무결성** | 기본 `~/.kura` (이전 `~/.jigap` 무중단 호환) · 계정 0 서명 키체인 기준값(`AnchorV2`) · 지갑 종속 HMAC-SHA256 체크포인트(`HEAD_V2`) · 동시 삭제 교차 차단 · macOS Data Protection Keychain 우선 경로 |
| **결제&nbsp;표준** | `x402` · Base USDC (EIP-3009 · 페이실리테이터 가스 대납 · 오프라인 검증 스타터 카탈로그 7종 및 큰 창 `x402 서비스` 2단 탐색) |
| **AI&nbsp;연결&nbsp;·&nbsp;CLI** | MCP 도구 7종 (`kura-mcp`, `list_services` 포함), 기본 UI 3종(Antigravity · Claude Code · Codex) + 기타 AI(기존 등록·연결된 Claude 데스크톱 `.mcpb` · Cursor 및 사용자 지정 `custom-<slug>` 최대 32개 호환 유지), Homebrew Cask 설치 시 `kura` CLI 자동 링크 |
| **자율&nbsp;결제&nbsp;통제** | 기본값 결제마다 비밀번호 승인; 자율 결제 시 체인별 전역 건당·하루 자율 한도, `(origin, pay_to)` 결합 명시 허용, AI 예산별 자율 건당 한도(`auto_per_tx`), IDN/Punycode 차단 강제 |
| **결제&nbsp;검증&nbsp;·&nbsp;내보내기** | [무서버 Base 결제 검증기](https://dinggi5.github.io/kura/verify/) (정산·위임장·조달 영수증·SHA-256 브라우저 로컬 검증), 거래 CSV(프로젝트별 범위 연동) · 인쇄용 정산서 |
| **자동&nbsp;검증** | `npm run check` (`tsc --noEmit` · 디자인 AST 규칙 · Rust `clippy -D warnings` · 전체 오프라인 단위 테스트 · Rust/JS 교차 벡터 검증 · 문서 검사) |
| **라이선스** | [MIT License](https://github.com/dinggi5/kura/blob/main/LICENSE) |
