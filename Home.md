# Kura 공식 위키

[**Kura**](https://github.com/dinggi5/kura)의 시스템 구조, `x402` 결제·정산 방식, 보안 모델, 로드맵, 빌드·배포 절차를 범주별로 정리한 공식 문서 허브입니다.
설치 방법과 MCP 도구 요약은 [**저장소 README**](https://github.com/dinggi5/kura#readme)에서 먼저 확인하실 수 있습니다.

---

## 문서 안내

### 개요 · 로드맵
- [**로드맵 및 향후 계획**](Roadmap) — Base 단일화, 핵심 모듈 분할 및 절제형 디자인 시스템 개편, 차세대 보안 계층 및 AI 예산 위임장 도입 계획

### 시스템 구조 · 결제
- [**시스템 아키텍처 & 신뢰 경계**](Architecture) — 지갑(`Kura.app`) · 어댑터(`kura-mcp` · `kura-cli`) 프로세스 분리, 결제 수명주기, 코드베이스 지도 및 `~/.jigap/` 파일 명세
- [**x402 결제 · 정산**](x402-Payment-and-Settlement) — Base USDC EIP-3009(`transferWithAuthorization`) 서명, 페이실리테이터 정산, 리다이렉트 차단, `x402_resubmit` 및 온체인 확정·환불 규칙

### 보안 · 개발 · 배포
- [**보안 모델 · 방어 계층 · 한계**](Security-Model) — 주체별 위협 모델, Argon2id + AES-256-GCM 암호화, 한도·긴급 잠금·자율 결제 가드, 배포본 서명·업데이트 무결성 및 현재 남아 있는 한계
- [**개발 · CI 검증 · 배포 및 서명**](Build-and-Release) — `npm run check` 파이프라인, macOS Developer ID 서명·Apple 공증, Homebrew Cask 및 MCP 레지스트리 발행 절차

---

## 목적별 추천 읽기 경로

| 목적 | 추천 순서 |
| :--- | :--- |
| **처음 사용 · 도입 검토** | [저장소 README](https://github.com/dinggi5/kura#readme) → [x402 결제 · 정산](x402-Payment-and-Settlement) → [로드맵 및 향후 계획](Roadmap) |
| **아키텍처 검토** | [시스템 아키텍처 & 신뢰 경계](Architecture) → [x402 결제 · 정산](x402-Payment-and-Settlement) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |
| **보안 감사 · 검토** | [보안 모델 · 방어 계층 · 한계](Security-Model) → [보안 정책 (SECURITY.md)](https://github.com/dinggi5/kura/blob/main/SECURITY.md) → [시스템 아키텍처 & 신뢰 경계](Architecture) |
| **기여 · 로컬 빌드** | [CONTRIBUTING.md](https://github.com/dinggi5/kura/blob/main/CONTRIBUTING.md) → [개발 · CI 검증 · 배포 및 서명](Build-and-Release) |

---

## 현재 구성 요약

| 항목 | 현황 |
| :--- | :--- |
| **지원&nbsp;플랫폼** | Apple Silicon Mac (macOS 11 이상 · Developer ID 서명 · Apple 공증 · Homebrew Cask / DMG) |
| **결제&nbsp;표준** | `x402` · Base USDC (EIP-3009 · 페이실리테이터 가스 대납) — 기존 Arc 지원은 다음 마이너 버전에서 종료하고 Base로 단일화 예정 |
| **AI&nbsp;연결&nbsp;·&nbsp;CLI** | MCP 도구 7종 (`kura-mcp`), Claude 데스크톱(`.mcpb`) · Claude Code 원클릭 연결, 터미널 CLI (`kura`) 동봉 |
| **자동&nbsp;검증** | `npm run check` (`tsc --noEmit` · Rust `clippy -D warnings` · 오프라인 단위 테스트 372건 · 문서 검사) |
| **라이선스** | [MIT License](https://github.com/dinggi5/kura/blob/main/LICENSE) |
