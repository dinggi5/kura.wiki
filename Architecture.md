# 시스템 아키텍처 & 신뢰 경계

Kura는 <strong>판매자·AI와 통신하는 어댑터 프로세스(<code>kura-mcp</code> · <code>kura-cli</code>)</strong>와 <strong>개인키를 보관하고 서명하는 지갑 프로세스(<code>Kura.app</code>)</strong>를 운영체제 수준에서 분리합니다. AI 에이전트와 터미널 CLI는 오직 결제 요청과 상태 조회만 수행하며, 개인키나 지갑 비밀번호는 `Kura.app` 밖으로 절대 나가지 않습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/kura/main/.github/readme/architecture.svg" width="100%" alt="Kura 시스템 아키텍처" />
</p>

---

## 1. 두 프로세스와 신뢰 경계

```text
 AI 에이전트 ──stdio MCP──▶ kura-mcp / kura-cli (Rust)     ~/.jigap/ (파일 IPC)       Kura.app (Tauri: Rust + React)
                           · HTTP · 402 파싱 · 재요청     ──payment_request.json──▶  · 키 파생 · 암호화 보관 · 서명
                           · 키 없음, 비밀번호 없음       ◀──payment_result.json───  · 한도 · 긴급 잠금 · 자율 결제
                           · 리다이렉트 가드 · 파일 저장   ◀──app_alive.json────────  · 입금 탐지 · 직접 송금 · 자동 업데이트
```

| 프로세스 | 위치 | 맡는 일 | 구조적으로 못 하는 일 |
| :--- | :--- | :--- | :--- |
| **GUI 지갑 (`Kura.app`)** | [`src-tauri/`](https://github.com/dinggi5/kura/tree/main/src-tauri) + [`src/`](https://github.com/dinggi5/kura/tree/main/src) | 키 파생·암호화 저장, 한도·잠금·자율 결제 판정, EIP-3009 서명 및 직접 송금, 승인 창 표시, 입금 탐지, 온체인 정산 확정, 인앱 업데이트 검증 | x402 판매 서버에 직접 HTTP 요청을 보내지 않습니다 |
| **어댑터 (`kura-mcp` · `kura-cli`)** | [`kura-mcp/`](https://github.com/dinggi5/kura/tree/main/kura-mcp) | AI stdio MCP 통신 및 CLI 명령 처리, 판매자 HTTP 요청·402 조건 해석·재요청, 리다이렉트 차단, 응답 파일 저장, ERC-8004 조회 | 지갑 개인키·비밀번호를 본 적이 없으며, 한도·잠금·승인을 우회할 수 없습니다 |

두 Rust 크레이트는 독립 공유 크레이트 [`packages/kura-shared/`](https://github.com/dinggi5/kura/tree/main/packages/kura-shared)를 함께 의존합니다. `~/.jigap/`의 체인 선택, 계정 정규화, 데이터 파일 이름 규칙, 사용자 지정 RPC, 내역 형식, URL 마스킹을 한 곳에서 정의해 두 프로세스가 체인이나 계정을 다르게 해석하는 사고를 막습니다.

### 파일 기반 IPC (`~/.jigap/`) 선택 이유
- GUI 앱과 MCP 서버가 서로 다른 시점에 재시작·종료되더라도 요청과 결제 시도 상태가 유실되지 않습니다.
- 타임아웃 경합은 **순서 불변식**으로 닫습니다: `approvals/<id>.json` 시도 기록에 대해 GUI는 기록을 먼저 쓴 뒤 요청 파일을 확인하고, MCP는 시간 초과 시 요청 파일을 먼저 정리한 뒤 시도 기록을 읽습니다.
- GUI 앱이 꺼져 있는 상태에서 결제가 들어오면 `kura-mcp`가 설치된 `Kura.app`을 깨워 승인 창까지 연결합니다.

---

## 2. 결제 한 건의 전체 수명주기

```mermaid
sequenceDiagram
    participant A as AI 에이전트
    participant M as kura-mcp (키 없음)
    participant F as ~/.jigap (파일 IPC)
    participant G as Kura.app (GUI · 키 보관)
    participant S as 판매 서버 + 페이실리테이터
    participant C as Base RPC

    A->>M: x402_fetch(url, method, headers, body)
    M->>S: HTTP 요청
    S-->>M: 402 Payment Required (결제 조건)
    M->>M: 활성 네트워크 · USDC 조건 선택
    M->>F: payment_request.json 기록
    G->>F: 감시 스레드 / 폴링 (ipc)
    G->>G: 잠금 · 한도 사전 검사 (초과 시 창 없이 거절)
    alt 자율 결제 조건 충족 (세션 해제 · 소액 · 신뢰 주소 · 10분 중복 없음)
        G->>G: 메모리 키로 자동 승인 (session)
    else 사람 승인 필요
        G->>G: 메뉴바 승인 창 표시 (5분 타임아웃)
        G->>G: 비밀번호 입력 → 키 복호화 · 즉시 zeroize
    end
    G->>G: 조건 재대조 → 일일 한도 선예약 (limits)
    G->>G: EIP-3009 transferWithAuthorization 서명 (x402)
    G->>F: 내역 선기록 → approvals/<id>.json → payment_result.json
    M->>S: 원래 요청 + 결제 서명 재전송 (리다이렉트 금지)
    S->>C: 페이실리테이터가 가스 대납해 Base 온체인 정산
    S-->>M: 200 OK + 정산 응답 + 본문 (또는 파일 저장)
    M-->>A: 본문 반환 (불명 시 재결제 금지 경고 포함)
    G->>C: 온체인 정산 상태 확인 (confirm)
    G->>G: 보냄 / 되돌려짐 / 만료 확정 (미정산 시 당일 한도 1회 환불)
```

---

## 3. 코드베이스 구조와 기술 스택

| 계층 | 기술 | 역할 |
| :--- | :--- | :--- |
| **데스크톱 앱 코어** | Tauri 2 · Rust (`src-tauri/`) | 키 암호화(Argon2id + AES-256-GCM), 한도·잠금·자율 결제, EIP-3009 서명, 직접 송금, 입금 탐지, 온체인 확인, 자동 업데이트 |
| **UI 프런트엔드** | React 19 · TypeScript · Tailwind CSS 4 · Vite (`src/`) | 메뉴바 팝오버 및 큰 창 화면, 결제 승인 모달, 내역·설정·AI 연결 |
| **MCP · CLI 어댑터** | Rust · `rmcp` · `reqwest` (`kura-mcp/`) | MCP 서버(`kura-mcp`) 및 터미널 CLI(`kura`), 402 해석, 리다이렉트 가드, ERC-8004 조회 |
| **공유 정책** | Rust (`packages/kura-shared/`) | `~/.jigap/` 파일 명명, 체인·계정 정규화, 내역·결제 시도 기록 규격 |
| **EVM 라이브러리** | `alloy` 2.x | BIP-39 니모닉 파생, EIP-712/EIP-3009 서명, ERC-20 잔액 조회·송금, JSON-RPC |

```text
kura/
├── src/                        React UI (팝오버 · 큰 창 · 승인 모달)
│   ├── screens/                WalletScreen(wallet/), SettingsScreen(settings/), ConnectScreen(connect/), WelcomeTour(welcome/), HistoryScreen 등
│   ├── components/             PaymentApprovalModal(approval/), SendCard(send/), BalanceCard, ReceiveCard 등
│   └── lib/                    chain.ts, types.ts, sync.ts, i18n.ts, win.ts
├── src-tauri/src/              Tauri Rust 코어 (macOS)
│   ├── wallet/                 BIP-39 파생 · 다중 계정 · Argon2id + AES-256-GCM 암호화
│   ├── x402.rs                 EIP-3009 transferWithAuthorization 서명 및 도메인 검증
│   ├── transfer/               직접 송금 (USDC · ETH), 서명 제출, 가스 추정
│   ├── limits/, session.rs     건당·일일 한도 장부, 당일 환불, 자율 결제 세션(zeroize)
│   ├── ipc/                    파일 IPC 중재, 감시 스레드, 승인·거절 처리
│   ├── history/, confirm/      감사 내역·아카이브, 온체인 정산 확정
│   ├── deposits/               RPC 기반 입금 탐지 (최초 90일 탐색)
│   ├── connect/, settings/     Claude 데스크톱(.mcpb) · Claude Code 등록, 설정 저장·병합
│   ├── tray/, appwin.rs        메뉴바 팝오버 배치 및 별도 앱 창 관리
│   ├── lock.rs, trusted.rs     긴급 잠금, 신뢰 주소 관리
│   └── update.rs               minisign 서명 검증 인앱 업데이트 게이트
├── kura-mcp/src/               MCP 서버 & CLI 어댑터
│   ├── main.rs, server/        MCP stdio 엔트리포인트 · 도구 스키마
│   ├── bin/kura/               터미널 CLI (`kura`)
│   ├── flow/, x402/            402 조건 선택, 결제 요청, 리다이렉트 가드
│   ├── payment/, fetch/        IPC 대기·시도 기록 조회, 안전한 파일 저장
│   └── erc8004/, wallet/       온체인 ERC-8004 에이전트 조회, 로컬 지갑 읽기
└── packages/kura-shared/       GUI · MCP 공용 정책 크레이트 (`settings` · `history` · `approval`)
```

---

## 4. 로컬 데이터 구조 (`~/.jigap/`)

기존 파일명 호환을 위해 Base Sepolia는 접미사 없이, 메인넷(Base `8453`)은 `-8453` 접미를, 2번 계정부터는 `-a<n>` 접미를 붙여 테스트 기록과 실제 자금 장부가 파일 이름 단계부터 섞이지 않도록 분리합니다(`packages/kura-shared`). 핵심 파일은 임시 파일 기록 + `fsync` + 원자적 교체로 손상을 방지합니다.

| 파일 / 디렉터리 | 쓰는 쪽 → 읽는 쪽 | 내용 |
| :--- | :--- | :--- |
| `wallet.enc` | GUI → (공개 메타만 MCP) | Argon2id + AES-256-GCM 암호화 시드 및 평문 계정 주소·라벨 목록 |
| `settings.json` | GUI → MCP | 선택 체인(`chain_id`), 한도 설정, 사용자 지정 RPC, 언어, ERC-8004 조회 스위치 |
| `payment_request.json` / `payment_result.json` | MCP ↔ GUI | 단일 결제 요청 및 서명 결과 |
| `approvals/<id>.json` | GUI → MCP | 결제 시도 상태(`sending` → `done` / `failed` / `unknown`) — 타임아웃 경합 차단 |
| `app_alive.json` / `mcp_alive.json` | 상호 | 하트비트(앱 실행 상태·AI 연결 배지 표시) |
| `history[-<체인>][-a<계정>].json` | GUI → MCP | 결제·송금·차단·입금 감사 로그(오래된 기록은 `.archive.jsonl` 보관) |
| `deposits[-<체인>][-a<계정>].json` | GUI | 입금 탐지 커서 및 조회 상태 |
| `spend[-<체인>].json` | GUI | 당일 사용액 장부 및 환불 기록 |
| `trusted[-<체인>].json` | GUI | 자율 결제 허용 신뢰 주소 목록 |
| `lock.json` / `app.lock` | GUI | 긴급 잠금 상태 및 단일 인스턴스 실행 잠금 |

---

## 5. 현재 지원 범위 및 구조적 제약

- **운영체제**: Apple Silicon Mac (macOS 11 이상) 전용입니다.
- **지원 네트워크**: Base 메인넷(`8453`)과 Base Sepolia 테스트넷(`84532`) 전용입니다. 기존 설정에 지원 종료된 Arc 체인이 남아 있으면 Base Sepolia로 안전하게 폴백하고 이전 Arc RPC를 무시합니다.
- **네트워크 통신 대상**: 앱이 스스로 연결하는 외부 서버는 ① 설정된 RPC 서버, ② AI가 호출한 `x402` 대상 서버, ③ GitHub 업데이트 확인(설정에서 끌 수 있음) 세 곳뿐이며 분석·텔레메트리 코드는 없습니다.
- **정산 확인 범위**: `confirm` 모듈은 최근 7일 이내의 미확정 기록을 주기적으로 체인에서 확인합니다.

보안 위협 모델과 남아 있는 한계는 [**보안 모델 · 방어 계층 · 한계**](Security-Model)를 참고하세요.
