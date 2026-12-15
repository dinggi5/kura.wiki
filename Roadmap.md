# 로드맵 및 향후 계획

Kura는 **macOS에서 AI 에이전트가 Base 네트워크 USDC로 안전하게 결제하는 비수탁 로컬 지갑**이라는 본질에 집중해 단계적으로 고도화합니다. 모든 작업 항목은 [`dinggi5/kura` Issues](https://github.com/dinggi5/kura/issues)에서 추적합니다.

---

## 1. 마일스톤 `0.6` — Base 단일화 · 구조 정비 · 디자인 시스템 (완료 · `v0.6.0`)

체인 복잡도를 걷어내고, 장기적으로 보안 감사와 기능 확장이 쉬운 코드베이스·UI 기반을 세웁니다.

| 영역 | 주요 계획 |
| :--- | :--- |
| **Base 단일화 (완료)** | 기존 Arc 네트워크 지원 및 직접 제출 경로를 제거하고 Base(Mainnet · Sepolia) 전용으로 단순화했습니다. 기존 Arc 설정 파일은 Base Sepolia로 안전하게 폴백하며 전환 안내를 제공합니다([#4](https://github.com/dinggi5/kura/issues/4)). |
| **한도 안전 · 결제 안정성 보강 (완료)** | 건당·일일·자율 한도를 네트워크별로 분리하고 Base 메인넷의 무제한(`0`) 저장·결제를 차단했으며, 보내기 화면 보유액·남은 한도를 반올림 없이 표기하도록 개선했습니다([#8](https://github.com/dinggi5/kura/issues/8)). 승인 요청 회수·거부 안정성, 거래 내역 단일 읽기·소유자 보호·정산 유실 방지, CLI·MCP 표기 및 조회 상한(200건) 보강도 함께 완료했습니다([#21](https://github.com/dinggi5/kura/issues/21)·[#22](https://github.com/dinggi5/kura/issues/22)·[#23](https://github.com/dinggi5/kura/issues/23)·[#24](https://github.com/dinggi5/kura/issues/24)·[#25](https://github.com/dinggi5/kura/issues/25)). |
| **코드 주석 · 모듈화 (완료)** | 공개 저장소 코드 주석을 «왜» 중심의 간결한 문장으로 정리하고([#5](https://github.com/dinggi5/kura/issues/5)), 공용 정책을 독립 공유 크레이트(`packages/kura-shared`)로 분리하며 전체 비테스트 소스 파일을 400줄 이하 책임별 하위 모듈로 분할했습니다([#6](https://github.com/dinggi5/kura/issues/6)). |
| **절제형 디자인 시스템 (완료)** | 3단계 타이포그래피(`text-sm` 12 · `text-md` 14 · `text-lg` 18 + 홈 잔액 `text-hero` 56), 2색 의미 토큰(Kura 블루 · 위험색 + 무채색) 라이트·다크 동기화, 목록 구분선 제거, 큰 창 64px 아이콘 레일·평평한 하위 화면·우측 320px 확장 슬롯 그리드, 그리고 `npm run check` AST 디자인 규칙 자동 검사를 완료했습니다([#7](https://github.com/dinggi5/kura/issues/7)). |

---

## 2. 마일스톤 `0.7` — 차세대 보안 계층 및 AI 에이전트 통제

로컬 설정 변조, 간접 프롬프트 인젝션, 주소 오염, 중복 지출까지 방어하는 다층 보안과 에이전트별 통제를 Base(EVM)에 맞게 도입합니다.

| 영역 | 주요 계획 |
| :--- | :--- |
| **설정 변조 보호 (`seal`)** | 한도·자율 결제·화이트리스트·에이전트 등록부를 니모닉 파생 계정 0 키로 서명하고 `wallet.enc` AAD에 바인딩해, 외부 변조 시 자율 결제를 즉시 차단하고 복구 팝업을 띄웁니다. |
| **상시 안전장치 4종** | 토글 없이 상시 작동하는 ① 연타·금액 변조 차단, ② 판매자 주소 고정(Pay-to Pinning), ③ `0x` 유사 주소(Address Poisoning) 경고, ④ `kura-mcp` 외부 응답 출처 추적(`taint`)을 적용합니다. |
| **서명 전 온체인 시뮬레이션** | 직접 송금과 `x402` EIP-3009 서명 직전 Base RPC 시뮬레이션으로 잔액 변화를 검증하고, 불일치·실패 시 서명을 차단(fail-closed)하며 승인 창에 미리보기를 표시합니다. |
| **AI 에이전트 키 · 위임장** | `Antigravity → Claude Code → Codex` 자동 연결을 지원하고, 에이전트별 독립 서명 키·지갑 키 서명 기반 AI 예산(위임장)·프로젝트 예산·응답 SHA-256 조달 영수증을 도입합니다. |
| **응답 캐시 · 빈도 한도** | `Cache-Control: max-age` 기반 중복 결제 방지 캐시, 절약 기록 표시, 판매자별 1분 빈도 상한을 추가합니다. |
| **금융 작업 잠금 · 시드 격리** | 금융 작업과 인앱 업데이트 재시작 간 상호 배제 잠금(`FINANCE_GATE`)을 도입하고, 시드 초기화 시 이전 `spend`·`trusted`가 승계되지 않도록 소유 주소로 격리합니다. |

---

## 3. 장기 검토 (`Backlog`)

- **무서버 웹 결제 검증기 & 거래 CSV 내보내기**: 브라우저에서 Base 정산과 위임장·조달 영수증을 직접 검증하는 정적 페이지와, 수식 주입 방어가 적용된 체인 기준 CSV 내보내기 검토
- **온체인 금고 (Safe 스마트 계정) 연동 검토**: 큰 자금은 Base Safe 멀티시그에 보관하고 온체인 지출 한도(Allowance Module) 범위 안에서만 로컬 Kura 지갑으로 충전하는 구조 검토
