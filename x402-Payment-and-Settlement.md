# x402 결제 · 정산

Kura는 HTTP `402 Payment Required` 응답을 기반으로 AI 에이전트가 가입이나 API 키 없이 유료 웹 API를 건당 결제할 수 있도록 `x402` 표준(V1 · V2)을 구현합니다.

---

## 1. Base EIP-3009 가스리스 결제 흐름

Base에서 Kura는 Circle USDC의 **EIP-3009 (`transferWithAuthorization`)** 오프체인 서명 방식을 사용합니다.

1. **402 조건 수신**: `kura-mcp`가 판매 서버에 요청을 보내 `402` 응답(V2 `payment-required` 헤더 또는 V1 본문 JSON)과 결제 조건을 받습니다.
2. **조건 검증 및 승인**: `kura-mcp`와 `Kura.app`이 `exact` 스킴, 활성 Base 네트워크, USDC 컨트랙트 주소, EIP-712 도메인(`name`, `version`, `chainId`, `verifyingContract`)을 자체 상수와 대조합니다.
   - Base 메인넷 USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`): EIP-712 `name = "USD Coin"`, `version = "2"`
   - Base Sepolia USDC (`0x036CbD53842c5426634e7929541eC2318f3dCF7e`): EIP-712 `name = "USDC"`, `version = "2"`
3. **사전 검증 및 서명**: `Kura.app`이 상시 안전장치 4종, IDN/Punycode 차단, 서명 전 온체인 상태 검증을 통과한 뒤 승인을 진행합니다. 기본값은 사람이 승인 창에서 비밀번호를 입력하는 방식이며(체크박스로 명시 허용한 판매자만 `(origin, pay_to)` 결합 신뢰에 등록), 자율 결제를 켜고 세션을 잠금 해제한 경우에는 **허용 `(origin, pay_to)` 일치 · 체인별 전역 자율 일일 한도 · `min(전역, AI)` 건당 소액 한도 교집합**(또는 열린 프로젝트 예산)을 모두 충족할 때만 자동 승인합니다. 승인 뒤 고유 난수(`nonce`)와 짧은 유효 기간(`validBefore`)을 묶은 EIP-3009 서명을 생성하고 로컬 복구 검증까지 마칩니다.
4. **페이실리테이터 정산**: `kura-mcp`가 원래 요청과 동일한 HTTP 메서드·헤더·본문에 결제 헤더(V2 `PAYMENT-SIGNATURE` / V1 `X-PAYMENT`)를 실어 재요청하고, 페이실리테이터가 Base에 트랜잭션을 제출해 USDC를 정산합니다. **가스비는 페이실리테이터가 부담하므로 구매자 지갑에 ETH가 없어도 `x402` 결제가 완료됩니다.** (직접 송금 시에만 소량의 ETH 필요)

---

## 2. 재요청 보호, 응답 캐시, 빈도 제한

- **요청 무결성 유지**: 결제를 실어 다시 보내는 요청은 처음 요청한 HTTP 메서드, 헤더, 본문을 그대로 유지합니다.
- **리다이렉트 전면 차단**: 결제 서명이 실린 재요청이나 메서드·헤더·본문을 명시한 요청은 HTTP 리다이렉트(3xx)를 따라가지 않고 중단합니다. 리다이렉트를 악용해 결제 헤더를 제3자 서버로 빼돌리는 공격을 막기 위함이며, 이동한 주소만 AI에게 보고합니다.
- **응답 저장**: 이미지 같은 바이너리 응답은 `~/Downloads/Kura/`에 저장하며, 3 MB 이하의 PNG·JPEG·GIF·WebP는 AI에게 이미지로도 바로 전달합니다.
- **유료 응답 캐시 · 빈도 한도**: 판매자가 `Cache-Control: max-age`로 허락한 정산 완료 GET 응답은 최대 24시간 로컬에 보관해 같은 요청을 결제 없이 돌려주고(`fresh: true`로 우회 가능), 아낀 금액을 내역 위에 표시합니다. 허용 `(origin, pay_to)` 판매자의 소액 자율 결제에 한해 10분 연타(`Rapid`) 경고를 완화하지만, **같은 판매자 origin에 분당 10건(`SELLER_PER_MIN`) 상한**과 반복·금액 변경·수취 주소 변경·외부 응답 오염·IDN 도메인 재승인 강제는 MCP와 앱 양쪽에서 유지합니다.

---

## 3. 정산 확정, 한도 환불, 무서버 검증

| 불변식 | 구현 동작 |
| :--- | :--- |
| **서명 시점 한도 선예약** | 서명된 EIP-3009 인가는 제출되면 바로 자금을 옮길 수 있으므로 서명 직전 일일·자율 일일·AI 예산 한도에 선반영하고 내역에 먼저 기록합니다. |
| **온체인 확정 후 환불** | 판매자 응답만 믿지 않고 `confirm` 모듈이 Base RPC에서 `AuthorizationUsed` / `AuthorizationCanceled` 이벤트와 블록 시각을 확인합니다. 되돌려짐·만료·취소로 자금이 나가지 않은 것이 확정된 경우에만 당일 한도(자율 결제는 `auto_usdc <= usdc` 불변식을 지키며 함께 복원)를 1회 환불합니다. |
| **불명 상태 중복 결제 방지** | 네트워크 끊김 등으로 정산 여부를 즉시 알 수 없으면 내역에 «확인 필요»로 남기고 AI에게 스스로 재결제하지 말라는 경고를 돌려줍니다. |
| **조달 영수증 · 무서버 검증** | 정산 완료·2xx·완전 본문 응답마다 본문 SHA-256을 담은 영수증(`kura.receipt`)을 에이전트 키로 서명해 내역에 남깁니다. 내역의 «검증 링크» 또는 거래 해시로 [결제 검증 페이지](https://dinggi5.github.io/kura/verify/)에서 Base 정산·AI 예산 서명(`auto_per_tx` 포함)·영수증·응답 원본 SHA-256을 서버 없이 직접 검증할 수 있습니다. |

---

## 4. 검증된 x402 스타터 카탈로그 (오프라인 · 7종) 및 서비스 탐색

실제 HTTP `402` 라이브 검증(`2026-12-23` 기준)을 통과한 Base `x402` 예시 서비스 7종을 [`packages/kura-shared/src/catalog.rs`](https://github.com/dinggi5/kura/blob/main/packages/kura-shared/src/catalog.rs) 단일 정본으로 오프라인 내장합니다.

- **외부 통신 0건 · 자동 신뢰 없음**: 큰 창 좌측 레일의 `x402 서비스` 2단 탐색 화면(5개 카테고리 필터 · 복사용 AI 프롬프트 · 로컬 거래 기록 기반 «거래한 판매자» 집계)과 MCP `list_services` · CLI `kura services` · AI 예산 추천 칩 · 첫 결제 예시 프롬프트 안내는 모두 외부 HTTP 요청을 보내지 않으며, 목록에 있는 서비스라도 자동 신뢰·자동 승인 대상이 아닙니다.
- **실제 가격은 402 응답 기준**: 아래 금액은 검증 시점 참고치이며, 실제 결제 전 402 응답과 Kura 승인 창의 금액·수취 주소를 직접 확인합니다.

| 서비스 | 카테고리 | 네트워크 | 방식 · 엔드포인트 | 대략 금액 (USDC) |
| :--- | :--- | :--- | :--- | :--- |
| **Exa Search** | `search` | Base | `POST https://api.exa.ai/search` | ~0.007 |
| **Exa Contents** | `crawl` | Base | `POST https://api.exa.ai/contents` | ~0.001 |
| **BlockRun** | `llm` | Base | `POST https://blockrun.ai/api/v1/chat/completions` | ~0.006 |
| **AiSpace Venice** | `image` | Base | `POST https://x402.aispace.bot/api/v1/image/generate/flux-2-pro` | ~0.015 |
| **Pinata IPFS** | `storage` | Base | `POST https://402.pinata.cloud/v1/pin/public` | ~0.001 |
| **WeatherXM** | `data` | Base | `GET https://agent.weatherxm.com/api/current?lat=...&lon=...` | ~0.005 |
| **WeatherXM Testnet** | `test` | Base Sepolia | `GET https://agent-testnet.weatherxm.com/api/current?lat=...&lon=...` | ~0.005 |

---

## 5. 지원 네트워크 범위

Kura는 **Base 메인넷(`8453`)과 Base Sepolia(`84532`)** 전용으로 동작하며, 페이실리테이터 가스 대납 방식의 `exact` 스킴 EIP-3009 서명 경로만 지원합니다. 미지원 스킴·전송 방식·도메인 요구는 승인 전 단계에서 fail-closed로 거절합니다.
