# 로드맵 및 향후 계획

Kura는 **macOS에서 AI 에이전트가 Base 네트워크 USDC로 안전하게 결제하는 비수탁 로컬 지갑**이라는 본질에 집중해 단계적으로 고도화합니다. 모든 작업 항목은 [`dinggi5/kura` Issues](https://github.com/dinggi5/kura/issues)에서 추적합니다.

---

## 1. 마일스톤 `0.6` — Base 단일화 · 구조 정비 · 디자인 시스템 (완료 · `v0.6.0`)

체인 복잡도를 걷어내고, 장기적으로 보안 감사와 기능 확장이 쉬운 코드베이스·UI 기반을 세웠습니다.

| 영역 | 주요 성과 |
| :--- | :--- |
| **Base 단일화** | Base(Mainnet · Sepolia) 전용으로 단순화하고, 구버전 체인 설정은 Base Sepolia로 안전 폴백하도록 정비했습니다([#4](https://github.com/dinggi5/kura/issues/4)). |
| **한도 안전 · 결제 안정성** | 건당·일일·자율 한도를 네트워크별로 분리하고 Base 메인넷의 무제한(`0`) 저장·결제를 차단했으며, 승인 요청 회수·정산 유실 방지·CLI/MCP 조회 상한을 보강했습니다([#8](https://github.com/dinggi5/kura/issues/8)·[#21](https://github.com/dinggi5/kura/issues/21)~[#25](https://github.com/dinggi5/kura/issues/25)). |
| **공유 정책 · 모듈화** | 공용 정책을 `packages/kura-shared`로 분리하고 비테스트 소스 파일을 책임별 400줄 이하 하위 모듈로 분할했습니다([#5](https://github.com/dinggi5/kura/issues/5)·[#6](https://github.com/dinggi5/kura/issues/6)). |
| **절제형 디자인 시스템** | 3단계 타이포그래피, 라이트·다크 의미 토큰 동기화, 큰 창 64px 아이콘 레일 및 `npm run check` AST 디자인 규칙 자동 검사를 구축했습니다([#7](https://github.com/dinggi5/kura/issues/7)). |

---

## 2. 마일스톤 `0.7` — 차세대 보안 계층 및 AI 에이전트 통제 (완료 · `v0.7.0`)

로컬 설정 변조, 간접 프롬프트 인젝션, 주소 오염, 중복 지출까지 방어하는 다층 보안과 에이전트별 통제를 도입했습니다.

| 영역 | 주요 성과 |
| :--- | :--- |
| **설정 변조 보호 (`seal`)** | 한도·자율 결제·신뢰 주소·에이전트 등록부를 계정 0 키로 서명하고 `wallet.enc` v4 AAD 및 보조 계정 `accounts_sig`에 바인딩했습니다([#9](https://github.com/dinggi5/kura/issues/9)). |
| **상시 안전장치 4종** | 토글 없이 상시 작동하는 ① 연타·금액 변조 차단, ② 판매자 주소 고정(Pay-to Pinning), ③ `0x` 유사 주소(Address Poisoning) 경고, ④ `kura-mcp` 외부 응답 출처 추적(`taint`)을 적용했습니다([#10](https://github.com/dinggi5/kura/issues/10)). |
| **서명 전 온체인 시뮬레이션** | 직접 송금과 `x402` EIP-3009 서명 직전 Base RPC 블록 고정 검증으로 상태·수수료 상한을 확인하고, 실패 시 서명을 차단(fail-closed)합니다([#11](https://github.com/dinggi5/kura/issues/11)). |
| **AI 에이전트 키 · 위임장** | Antigravity · Claude Code · Codex 원클릭 연결, 에이전트별 독립 서명 키, 계정 0 서명 AI 예산(위임장), 프로젝트 예산, SHA-256 조달 영수증을 도입했습니다([#12](https://github.com/dinggi5/kura/issues/12)·[#38](https://github.com/dinggi5/kura/issues/38)). |
| **응답 캐시 · 빈도 한도** | `Cache-Control: max-age` 기반 중복 결제 방지 캐시, 절약 기록, 판매자별 1분 10건 빈도 상한을 추가했습니다([#13](https://github.com/dinggi5/kura/issues/13)). |
| **금융 작업 잠금 · 시드 격리** | 금융 작업과 인앱 업데이트 재시작 간 상호 배제(`FINANCE_GATE`), 프로세스 간 요청 슬롯 잠금(`PaymentSlot`), 소유자별 `spend`·`trusted` 격리를 완료했습니다([#14](https://github.com/dinggi5/kura/issues/14)·[#17](https://github.com/dinggi5/kura/issues/17)·[#28](https://github.com/dinggi5/kura/issues/28)·[#31](https://github.com/dinggi5/kura/issues/31)·[#37](https://github.com/dinggi5/kura/issues/37)). |

---

## 3. 마일스톤 `0.8` — 키체인 무결성 · 화면 정비 · 무서버 결제 검증 (완료 · `v0.8.0`)

재시작 간 롤백 방어까지 보안 경계를 완성하고, 일상 지갑 편의성과 외부 검증 도구를 더했습니다.

| 영역 | 주요 성과 |
| :--- | :--- |
| **OS 키체인 롤백 방어** | 설정 봉인(`seal.json`), 일일 사용액 장부, AI 예산 장부, 판매자 주소 고정 목록(`pins.json`)을 macOS 키체인 기준점에 묶어 재시작 간 파일 삭제·되감기를 탐지하고 내역 기반 재집계·복구 경로를 구축했습니다([#34](https://github.com/dinggi5/kura/issues/34)·[#35](https://github.com/dinggi5/kura/issues/35)). |
| **무서버 결제 검증기 · 정산서** | 외부 의존성 없는 브라우저 검증 페이지([`/verify/`](https://dinggi5.github.io/kura/verify/))와 앱 내 «검증 링크» 복사, 수식 주입 방어 CSV 및 인쇄용 HTML 정산서 내보내기를 출시했습니다([#15](https://github.com/dinggi5/kura/issues/15)). |
| **주소록 · ERC-20 토큰 · 보조 통화** | 신뢰 주소를 별칭·안전 표시가 있는 주소록으로 전환하고([#45](https://github.com/dinggi5/kura/issues/45)), 홈 커스텀 ERC-20 토큰 조회([#44](https://github.com/dinggi5/kura/issues/44))와 opt-in 보조 통화 표시([#46](https://github.com/dinggi5/kura/issues/46))를 추가했습니다. |
| **화면 · 문구 통일** | 설정 6묶음 재배치, 도움말 사용 흐름 재작성, 앱·CLI·MCP 안내 문구 합니다체 통일 및 결제·세션·출처 추적 결함을 정비했습니다([#43](https://github.com/dinggi5/kura/issues/43)·[#47](https://github.com/dinggi5/kura/issues/47)·[#48](https://github.com/dinggi5/kura/issues/48)·[#53](https://github.com/dinggi5/kura/issues/53)). |

---

## 4. 마일스톤 `0.9` — 경로 전환 · 카탈로그 · 에이전트 확장 · 자율 결제 정교화 (완료 · `v0.9.0`)

신규 사용자가 설치 후 첫 `x402` 결제에 닿는 마찰을 걷어내고, 매일 쓰는 자율 결제 정책을 에이전트·도메인 단위로 정교화했습니다.

| 영역 | 주요 성과 |
| :--- | :--- |
| **데이터 경로 `~/.kura` 전환** | 신규 설치 기본 경로를 `~/.kura`로 전환하고 기존 `~/.jigap` 무중단 호환, 앱 잠금 활성 폴더 고정, macOS 키체인 논리 키 기준점(v2)을 적용했습니다([#64](https://github.com/dinggi5/kura/issues/64)). |
| **에이전트 키 5종+커스텀 확장** | 공식 5종(Antigravity · Claude Code · Codex · Claude 데스크톱 `.mcpb` · Cursor)과 사용자 지정 에이전트(`custom-<slug>`, 최대 32개) 서명 키 발급을 지원하고, `kura-mcp`의 `agents` 봉인 해시 검증 및 손상 키 차단을 동기화했습니다([#66](https://github.com/dinggi5/kura/issues/66)). |
| **호스트·에이전트별 자율 결제** | 체인별 전역 자율 일일 한도(`auto_daily_usdc`)와 당일 자율 사용액(`auto_usdc`) 분리, x402 `(origin, pay_to)` 결합 신뢰와 승인 창 명시적 허용(자동 추가 중단), AI 예산 `auto_per_tx` 통합·무서버 검증기 확장, 정책 완화 시 세션 일괄 폐기, IDN/Punycode·와일드카드 차단을 도입했습니다([#67](https://github.com/dinggi5/kura/issues/67)). |
| **검증된 x402 카탈로그 · 첫 결제 안내** | 라이브 HTTP 402 검증 7종(Exa Search · Exa Contents · BlockRun · AiSpace Venice · Pinata IPFS · WeatherXM · WeatherXM Testnet) 정적 카탈로그를 오프라인 내장하고, MCP `list_services` · CLI `kura services`, AI 예산 추천 칩, AI 연결 후 재시작·첫 결제 프롬프트 안내를 추가했습니다([#65](https://github.com/dinggi5/kura/issues/65)). |
| **문서 · CSP · Homebrew CLI 마감** | 공개 문서 Base 지갑·합니다체 통일, 프로덕션 WebView strict CSP 및 `devCsp` 분리, 신규 설치 업데이트 자동 확인 기본 꺼짐 일치, Homebrew Cask `kura` CLI 자동 링크를 마무리했습니다([#63](https://github.com/dinggi5/kura/issues/63)). |

---

## 5. 마일스톤 `0.9.1` — 키체인 기준값 인증 · 스위스 그리드 UI 전면 개편 (완료 · `v0.9.1`)

로컬 키체인 기준값의 삭제·위조 내성을 암호학적으로 보강하고, 큰 창 전체 화면과 앱 아이콘을 스위스 그리드 2단 체계로 전면 개편했습니다.

| 영역 | 주요 성과 |
| :--- | :--- |
| **키체인 기준값 서명 · HMAC · DP Keychain** | `seal-anchor`를 계정 0 ECDSA 서명 + 체크포인트 키 커밋먼트(`AnchorV2`)로 승격하고, 장부·핀 기준점을 지갑 종속 `HMAC-SHA256`(`HEAD_V2`)으로 인증했습니다. 로그인 키체인 배타 재생성, 파일+키체인 동시 삭제 시 거래 내역 교차 차단, macOS Data Protection Keychain 우선·자동 승격 및 선택적 프로비저닝 프로파일 분리 서명 배선을 추가했습니다([#72](https://github.com/dinggi5/kura/issues/72)). |
| **큰 창 셸 · 설정 · 도움말 · 백업 2단화** | 64px 흰 바탕 레일(`top-14` 헤어라인), 반응형 2단 `RailPage`(`<690px` 드롭다운 폴백), 설정 미저장 이탈 확인 및 하단 `Kura 종료`(`FINANCE_GATE` 연동), 2단 설정·도움말·백업 화면을 구축했습니다([#77](https://github.com/dinggi5/kura/issues/77)). |
| **x402 서비스 2단 탐색 화면** | 좌측 레일에 `x402 서비스` 탭을 추가해 오프라인 정적 카탈로그 5카테고리 탐색·복사용 AI 프롬프트와 로컬 거래 기반 판매자 집계를 외부 자동 HTTP 요청 0건으로 제공합니다([#78](https://github.com/dinggi5/kura/issues/78)). |
| **홈 · 거래 내역 · AI 연결 스위스 그리드** | 큰 창 홈을 카드 없는 단일 수직 축(눈썹·56px 히어로·오늘/자율/프로젝트 게이지·받기/보내기 모달·하단 주소/추가 토큰)으로 재구성했습니다. 거래 내역은 4열 좌측 축 정렬 표·인라인 상세 펼침·프로젝트 2단 목록·내보내기 프로젝트 연동을 적용했고, AI 연결은 2단 목록·3종 기본(`Antigravity · Claude Code · Codex` + 기타 AI)·최근 결제로 정리했습니다(420px 팝오버와 기존 등록 키 호환 유지)([#79](https://github.com/dinggi5/kura/issues/79)). |
| **순백 스위스 앱 · 메뉴바 아이콘** | 앱 아이콘과 메뉴바 평상시 아이콘을 순백(`#FFFFFF`) 스퀘어클 + 토스 블루(`#3182F6`) 열쇠구멍 단독 실루엣으로 단순화하고 `.icns`·`.ico`·PNG·`docs/icon.png`·`.mcpb`를 동기화했습니다([#83](https://github.com/dinggi5/kura/issues/83)). |

---

## 6. 장기 검토 (`Backlog`)

- **온체인 금고 연동 검토 ([#16](https://github.com/dinggi5/kura/issues/16))**: 큰 자금은 온체인 금고(자체 P-256 금고 또는 Base Safe + Allowance Module)에 분리 보관하고 주기별 한도 안에서만 로컬 Kura 지갑으로 충전하는 구조입니다.
- **로컬 EVM 사후 잔액 차분 검증 ([#36](https://github.com/dinggi5/kura/issues/36))**: 온체인 금고 등 임의 컨트랙트 호출 도입 시 고정 블록 상태 스냅샷 기반 로컬 EVM 시뮬레이션을 재검토합니다.
