# 시스템 아키텍처 & 신뢰 경계

Kura는 <strong>판매자·AI와 통신하는 어댑터 프로세스(<code>kura-mcp</code> · <code>kura-cli</code>)</strong>와 <strong>개인키를 보관하고 서명하는 지갑 프로세스(<code>Kura.app</code>)</strong>를 운영체제 수준에서 분리합니다. AI 에이전트와 터미널 CLI는 오직 결제 요청과 상태 조회만 수행하며, 개인키나 지갑 비밀번호는 `Kura.app` 밖으로 절대 나가지 않습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/dinggi5/kura/main/.github/readme/architecture.svg" width="100%" alt="Kura 시스템 아키텍처" />
</p>

---

## 1. 두 프로세스와 신뢰 경계

```text
 AI 에이전트 ──stdio MCP──▶ kura-mcp / kura-cli (Rust)     ~/.kura (파일 IPC)          Kura.app (Tauri: Rust + React)
                           · HTTP · 402 파싱 · 재요청     ──payment_request.json──▶  · 키 파생 · 암호화 보관 · 서명
                           · 키 없음, 비밀번호 없음       ◀──approvals/<id>.json───  · 봉인(seal) · 키체인 기준점 v2
                           · 리다이렉트 · taint · 캐시    ◀──payment_result.json───  · 시뮬레이션 · 한도 · 자율 결제
                           · 에이전트 서명 · 카탈로그 7종 ◀──app_alive.json────────  · 입금 탐지 · 정산 확정 · 업데이트
```

| 프로세스 | 위치 | 맡는 일 | 구조적으로 못 하는 일 |
| :--- | :--- | :--- | :--- |
| **GUI 지갑 (`Kura.app`)** | [`src-tauri/`](https://github.com/dinggi5/kura/tree/main/src-tauri) + [`src/`](https://github.com/dinggi5/kura/tree/main/src) | 키 파생·암호화 저장, 설정 봉인·키체인 무결성(v2), 상시 위험 평가·온체인 시뮬레이션, 전역/자율 일일 한도·`(origin, pay_to)` 결합 신뢰·AI 예산(`auto_per_tx`)·긴급 잠금 판정, EIP-3009 서명 및 직접 송금, 입금 탐지, 정산 확정, 인앱 업데이트 검증, WebView strict CSP | x402 판매 서버에 직접 HTTP 요청을 보내지 않습니다 |
| **어댑터 (`kura-mcp` · `kura-cli`)** | [`kura-mcp/`](https://github.com/dinggi5/kura/tree/main/kura-mcp) | AI stdio MCP 도구 7종 및 터미널 CLI(`kura`) 처리, 오프라인 검증 카탈로그 7종 조회, 판매자 HTTP 요청·402 해석·재요청, 리다이렉트 차단, 외부 응답 `taint` 추적, 유료 응답 캐시, 에이전트 요청·조달 영수증 서명 및 `agents` 봉인 대조, ERC-8004 조회 | 지갑 개인키·비밀번호를 본 적이 없으며, 한도·잠금·봉인·승인을 우회할 수 없습니다 |

두 Rust 크레이트는 독립 공유 크레이트 [`packages/kura-shared/`](https://github.com/dinggi5/kura/tree/main/packages/kura-shared)를 함께 의존합니다. 데이터 디렉터리 해석(`~/.kura` 기본 · `~/.jigap` 호환), 체인 선택, 계정 정규화, 공식 5종+`custom-<slug>` 에이전트·위임장(`auto_per_tx`)·영수증 규격, `(origin, pay_to)`·origin/IPv6/IDN 정규화, 오프라인 검증 x402 정적 카탈로그 7종, `taint` 저장 형식, 내역·CSV·검증 링크 형식을 단일 정본으로 정의해 두 프로세스가 규칙을 다르게 해석하는 사고를 막습니다.

### 파일 기반 IPC 선택 이유
- GUI 앱과 MCP 서버가 서로 다른 시점에 재시작·종료되더라도 요청과 결제 시도 상태가 유실되지 않습니다.
- 프로세스 간 슬롯 잠금(`PaymentSlot`)과 순서 불변식으로 타임아웃 경합을 닫습니다: `approvals/<id>.json` 시도 기록에 대해 GUI는 기록을 먼저 쓴 뒤 요청 파일을 확인하고, MCP는 시간 초과 시 요청 파일을 먼저 정리한 뒤 시도 기록을 읽습니다.
- `Kura.app`은 `app.lock` 획득 시 활성 데이터 폴더를 프로세스 수명 동안 고정하고, `kura-mcp`는 결제 요청을 잡은 시점의 폴더 스냅샷을 대기·정산·영수증·캐시까지 일관되게 전달합니다.
- GUI 앱이 꺼져 있는 상태에서 결제가 들어오면 `kura-mcp`가 설치된 `Kura.app`을 깨워 승인 창까지 연결합니다.

---

## 2. 결제 한 건의 전체 수명주기

```mermaid
sequenceDiagram
    participant A as AI 에이전트
    participant M as kura-mcp (키 없음)
    participant F as 로컬 파일 IPC (~/.kura)
    participant G as Kura.app (GUI · 키 보관)
    participant S as 판매 서버 + 페이실리테이터
    participant C as Base RPC

    A->>M: x402_fetch(url, method, headers, body, project)
    M->>M: 응답 캐시 · 판매자 1분 10건 빈도 · 에이전트 봉인 확인
    M->>S: HTTP 요청 (10홉 관찰 · taint 기록)
    S-->>M: 402 Payment Required (결제 조건)
    M->>M: 활성 네트워크 · exact · USDC EIP-3009 선택
    M->>F: 에이전트 서명 포함 payment_request.json 기록
    G->>F: 감시 스레드 / 폴링 (ipc)
    G->>G: 봉인·키체인 기준점 v2·AI 예산·빈도 사전 검사 (밖이면 창 없이 거절)
    G->>G: 상시 안전장치 4종(연타·핀·유사주소·taint) · IDN/Punycode 평가
    G->>C: 서명 전 온체인 상태 검증 (실제 서명 미전송)
    alt 자율 결제(허용 origin+pay_to · min 전역/AI 한도 · 자율 일일 한도) 또는 열린 프로젝트 예산 충족
        G->>G: 메모리 키로 자동 승인 (session)
    else 사람 승인 필요
        G->>G: 메뉴바 승인 창 표시 (5분 타임아웃 · review_id 고정 · 명시 허용 체크박스)
        G->>G: 비밀번호 입력 → 키 복호화 · 즉시 zeroize
    end
    G->>G: 조건 재대조 → 일일·자율 일일·AI 예산 한도 선예약
    G->>G: EIP-3009 transferWithAuthorization 서명 및 로컬 복구 검증
    G->>F: 내역 선기록 → approvals/<id>.json → payment_result.json
    M->>S: 원래 요청 + 결제 서명 재전송 (리다이렉트 금지 · peer 핀)
    S->>C: 페이실리테이터가 가스 대납해 Base 온체인 정산
    S-->>M: 200 OK + 정산 응답 + 본문 (또는 파일 저장)
    M->>M: SHA-256 조달 영수증 서명 · 캐시 가능 GET 보관
    M-->>A: 본문·영수증 해시 반환 (불명 시 재결제 금지 경고 포함)
    G->>C: 온체인 정산 상태 확인 (confirm)
    G->>G: 보냄 / 되돌려짐 / 만료 확정 (미정산 시 당일·자율 한도 1회 환불)
```

---

## 3. 코드베이스 구조와 기술 스택

| 계층 | 기술 | 역할 |
| :--- | :--- | :--- |
| **데스크톱 앱 코어** | Tauri 2 · Rust (`src-tauri/`) | 키 암호화(Argon2id + AES-256-GCM), 설정 봉인(`seal`)·계정 0 서명 키체인 기준값(`AnchorV2`)·지갑 종속 HMAC 체크포인트(`HEAD_V2`)·Data Protection Keychain 우선 경로, 상시 위험 평가·온체인 시뮬레이션, 체인별 전역/자율 일일 한도·`(origin, pay_to)` 신뢰·AI 예산(`auto_per_tx`), 공식 5종+커스텀 연결 호환, EIP-3009 서명·직접 송금, 입금 탐지, 정산 확정, CSV/정산서, 자동 업데이트 |
| **UI 프런트엔드** | React 19 · TypeScript · Tailwind CSS 4 · Vite (`src/`) | 420px 메뉴바 팝오버 및 큰 창 64px 흰 레일·스위스 그리드 2단 레이아웃(홈 · 거래 내역 · `x402 서비스` · AI 연결 · 설정 · 도움말 · 백업), 결제 승인 모달(명시 허용 체크박스·IDN 경고), 주소록·허용 판매자·ERC-20 토큰·보조 통화, 내역 인라인 상세·프로젝트별 내보내기·검증 링크 |
| **MCP · CLI 어댑터** | Rust · `rmcp` · `reqwest` (`kura-mcp/`) | MCP 서버(`kura-mcp`, 도구 7종) 및 터미널 CLI(`kura`), 오프라인 카탈로그(`list_services` · `kura services`), 402 해석, 리다이렉트·`taint` 가드, 응답 캐시, 에이전트 요청·영수증 서명 및 `agents` 봉인 대조, ERC-8004 조회 |
| **공유 정책** | Rust (`packages/kura-shared/`) | `~/.kura`/`~/.jigap` 경로 해석, 체인·계정·origin/IPv6/IDN 정규화, 공식 5종+`custom-<slug>` 에이전트·위임장(`auto_per_tx`)·영수증 규격, 오프라인 x402 카탈로그 7종, `taint`·내역·CSV·정산서·검증 링크 규격 |
| **무서버 검증기** | 순수 JS · Web Crypto (`docs/verify/`) | 외부 의존성 없는 GitHub Pages 정적 페이지 — 브라우저에서 Base RPC 정산, EIP-191 위임장(v1·`auto_per_tx` 포함)·영수증 서명, 응답 SHA-256 직접 검증 |
| **EVM 라이브러리** | `alloy` 2.x | BIP-39 니모닉 파생, EIP-712/EIP-3009 서명, ERC-20 잔액 조회·송금, JSON-RPC |

```text
kura/
├── src/                        React UI (420px 팝오버 · 큰 창 64px 레일 2단 레이아웃)
│   ├── screens/                WalletScreen, WindowHome, HistoryScreen(4열·프로젝트 2단), ServicesScreen(x402 2단), ConnectScreen(2단·3종 기본+기타 AI), SettingsScreen, HelpScreen, BackupFlow, WelcomeTour
│   ├── components/             WindowShell, RailPage, winBase/winWidgets, PaymentApprovalModal, SendCard, ReceiveCard, BalanceCard, FirstPaymentHint, SealDialogs, SimulationPreview
│   └── lib/                    chain.ts, dataDir.ts, catalog.ts, services.ts, historyFormat.ts, historyGroups.ts, addressBook.ts, agents.ts, fiat.ts, seal.ts, sync.ts, i18n.ts
├── src-tauri/src/              Tauri Rust 코어 (macOS)
│   ├── wallet/                 BIP-39 파생 · 다중 계정 · Argon2id + AES-256-GCM v4 AAD · accounts_sig
│   ├── seal/, checkpoint_key.rs 설정 봉인(seal.json), AnchorV2 계정 0 서명 기준값, 지갑 종속 K_cp · HEAD_V2 HMAC-SHA256
│   ├── secure_store.rs, integrity/ Data Protection Keychain 우선·배타 재생성, 장부·핀 무결성 및 동시 삭제 교차 차단
│   ├── finance/, app_menu.rs   금융 작업 단일 게이트(FINANCE_GATE), 설정 하단 앱 종료 게이트 연동
│   ├── agents/, agent_spend/   공식 5종+커스텀 키·위임장(auto_per_tx)·사용액 장부·재집계·복구
│   ├── trusted/, limits/       신뢰 주소 및 x402 (origin, pay_to) 결합 판매자, 전역·자율 일일 한도
│   ├── project/, session/      프로젝트 예산, 자율 결제 세션(zeroize)
│   ├── simulate/, similar/     서명 전 Base RPC 시뮬레이션, EVM 유사 주소 검사
│   ├── x402/, transfer/        EIP-3009 서명·복구 검증, 직접 ETH/USDC 송금
│   ├── ipc/, lock.rs, catalog.rs 파일 IPC 중재·사전 거절·위험 평가, 긴급 잠금, 정적 카탈로그 조회
│   ├── history/, confirm/      감사 내역·아카이브·핀·영수증·CSV/정산서·검증 링크, 온체인 정산 확정
│   ├── connect/, settings/     Antigravity · Claude Code · Codex · Claude 데스크톱(.mcpb) · Cursor 연결·자가 복구
│   ├── address_book/, tokens/  주소록 별칭, 커스텀 ERC-20 토큰 잔액
│   ├── deposits/, fiat/        RPC 입금 탐지(최초 90일), opt-in 보조 통화 시세
│   └── tray/, update.rs        메뉴바 팝오버·큰 창, minisign 검증 인앱 업데이트
├── kura-mcp/src/               MCP 서버 & CLI 어댑터
│   ├── server/, bin/kura/      MCP stdio 도구 7종 및 터미널 CLI (`kura`)
│   ├── catalog.rs, wallet/     오프라인 x402 카탈로그 단일 계약, 공개 지갑 메타·`agents` 봉인 대조
│   ├── flow/, x402/, fetch/    402 선택·검증·제출, 10홉 관찰, 리다이렉트 가드, 응답 파일 저장
│   ├── taint/, cache/, agent.rs 외부 응답 출처 추적, 유료 GET 캐시·빈도 한도, 요청·영수증 서명
│   └── payment/, erc8004/      파일 IPC 대기(단일 폴더 스냅샷), ERC-8004 조회
├── packages/kura-shared/       GUI · MCP 공용 정책·정적 카탈로그 크레이트
└── docs/verify/                무서버 Base 결제 검증 정적 웹페이지 + Rust 교차 골든 벡터 테스트
```

---

## 4. 로컬 데이터 경로 및 파일 구조

### 기본 경로 `~/.kura` 및 기존 `~/.jigap` 무중단 호환
`v0.9.0`부터 신규 설치는 <strong><code>~/.kura</code></strong>를 기본 데이터 폴더로 사용합니다. 이전 버전(`v0.8.x` 이하)에서 이미 `~/.jigap`에 지갑을 만들어 둔 사용자는 파일 이관 없이 기존 폴더와 macOS 키체인 기준점을 그대로 이어 받습니다(`packages/kura-shared/src/settings.rs` `data_dir_in`).

1. `~/.kura`에 지갑 파일(`wallet.enc` 또는 `wallet.json`)이 있으면 `~/.kura`
2. `~/.jigap`에 지갑 파일이 있으면 기존 사용자 보호를 위해 `~/.jigap`
3. 지갑 생성 전이라도 `~/.kura` 폴더가 이미 있으면 `~/.kura`
4. 그 외 기존 `~/.jigap` 폴더가 있으면 `~/.jigap`, 둘 다 없는 신규 설치는 `~/.kura`

기존 파일명 호환을 위해 Base Sepolia는 접미사 없이, 메인넷(Base `8453`)은 `-8453` 접미를, 2번 계정부터는 `-a<n>` 접미를 붙여 테스트 기록과 실제 자금 장부가 파일 이름 단계부터 섞이지 않도록 분리합니다. 핵심 파일은 임시 파일 기록 + `fsync` + 원자적 교체로 손상을 방지합니다.

| 파일 / 디렉터리 | 쓰는 쪽 → 읽는 쪽 | 내용 |
| :--- | :--- | :--- |
| `wallet.enc` | GUI → (공개 메타만 MCP) | Argon2id + AES-256-GCM v4 AAD 암호화 시드 및 `accounts_sig` 인증 계정 목록 |
| `seal.json` | GUI → (검증용 MCP) | 계정 0 서명 설정·신뢰 주소/허용 판매자·에이전트 등록부 봉인 스냅샷 (macOS 키체인 기준점 연동) |
| `settings.json` | GUI → MCP | 선택 체인, 체인별 전역·자율 건당/일일 한도(`auto_daily_usdc`), 커스텀 RPC, 언어, 보조 통화, 업데이트 확인 스위치(신규 기본 꺼짐), ERC-8004 스위치 |
| `agents.json` / `agents/<id>.key` | GUI → MCP | 봉인된 에이전트 공개 주소·위임장 머리(공식 5종 + `custom-<slug>`, 최대 32개) / 에이전트별 요청·영수증 서명 키(0600) |
| `mandates[-<체인>].json` | GUI | 계정 0 서명 AI 예산(위임장) 사슬(선택 `auto_per_tx` 포함) |
| `agent_spend[-<체인>].json` | GUI | AI 예산·프로젝트 예산 사용액 장부 (macOS 키체인 논리 키 v2 기준점 보호) |
| `payment_request.json` / `payment_result.json` | MCP ↔ GUI | 단일 결제 요청(에이전트 서명·`taint` 근거 포함) 및 서명 결과 |
| `approvals/<id>.json` | GUI → MCP | 결제 시도 상태(`sending` → `done` / `failed` / `unknown`) — 타임아웃 경합 차단 |
| `history[-<체인>][-a<계정>].json` | GUI → MCP | 결제·송금·차단·입금·조달 영수증 감사 로그(오래된 기록은 `.archive.jsonl` 보관) |
| `pins[-<체인>].json` | GUI | 판매자 origin별 고정 수취 주소 목록 (macOS 키체인 논리 키 v2 기준점 보호) |
| `spend[-<체인>].json` | GUI | 당일 전체 사용액(`usdc`)·당일 자율 사용액(`auto_usdc`) 분리 장부 및 환불 기록 (macOS 키체인 논리 키 v2 기준점 보호) |
| `trusted[-<체인>].json` / `address_book.json` | GUI | 신뢰 주소 및 x402 허용 판매자 `(origin, pay_to)` 결합 목록(최대 256쌍, 봉인 대상) / 주소록 별칭 |
| `tokens[-<체인>].json` / `deposits[-<체인>][-a<계정>].json` | GUI | 홈 ERC-20 토큰 목록 / 입금 탐지 커서 |
| `taint/` / `cache/` / `savings[-<체인>].jsonl` | MCP → GUI | 외부 응답 출처 추적, 캐시 가능 GET 응답 보관, 캐시 절약 기록 |
| `app_alive.json` / `mcp_alive.json` / `agents/<id>.alive.json` / `lock.json` / `app.lock` | 상호 / GUI | 프로세스·에이전트 하트비트, 긴급 잠금, 단일 인스턴스 실행 잠금 |

---

## 5. 현재 지원 범위 및 외부 통신

- **운영체제**: Apple Silicon Mac (macOS 11 이상) 전용입니다.
- **지원 네트워크**: Base 메인넷(`8453`)과 Base Sepolia 테스트넷(`84532`) 전용입니다.
- **오프라인 정적 카탈로그 및 서비스 탐색**: 큰 창 좌측 레일의 `x402 서비스` 화면, `list_services`, `kura services`, AI 예산 추천 칩은 내장된 7종 카탈로그와 로컬 거래 기록만 오프라인으로 조회하며 외부 HTTP 요청을 보내지 않습니다.
- **네트워크 통신 대상 (최대 넷뿐, 분석·텔레메트리·외부 CDN 없음)**:
  1. 설정된 **Base RPC 서버** (잔액·입금 탐지·시뮬레이션·송금·정산 확인·ERC-8004 조회)
  2. 사용자 또는 AI가 지정한 **`x402` 판매 서버** (`kura-mcp` 전용)
  3. **GitHub 업데이트 확인** (신규 설치 기본 꺼짐 · 설정 → 정보 → «시작할 때 확인»을 켜거나 수동 확인할 때만 요청)
  4. **보조 통화 시세 조회** (`api.coinbase.com/v2/exchange-rates?currency=USDC`, 기본 꺼짐 · 테스트넷 비활성 · 주소/잔액 미포함 · 표시 전용)
- **정산 확인 범위**: `confirm` 모듈은 최근 7일 이내의 미확정 기록을 주기적으로 체인에서 확인합니다.

보안 위협 모델과 남아 있는 한계는 [**보안 모델 · 방어 계층 · 한계**](Security-Model)를 참고하세요.
