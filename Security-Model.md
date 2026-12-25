# 보안 모델 · 방어 계층 · 한계

AI 에이전트에게 지갑을 연결할 때 가장 큰 위험은 간접 프롬프트 인젝션, 로컬 설정 변조, 주소 사칭, 어댑터 침해로 의도치 않은 송금이 실행되는 상황입니다. Kura는 **프로세스 격리, 비밀번호 기반 암호화·승인, 계정 0 서명 설정 봉인(`seal`)·키체인 기준값(`AnchorV2`)·HMAC 체크포인트(`HEAD_V2`), 호스트·에이전트별 자율 결제 통제, 상시 안전장치 4종, 서명 전 온체인 시뮬레이션, 에이전트 서명 위임장, WebView strict CSP 및 배포본·업데이트 서명 강제**로 다층 방어선을 구성합니다.

취약점 비공개 제보 방법과 배포본 확인 명령은 [**SECURITY.md**](https://github.com/dinggi5/kura/blob/main/SECURITY.md)를 참고하세요.

---

## 1. 주체별 위협 모델

| 침해 주체 | 혼자 할 수 있는 최대 피해 | 구조적으로 못 하는 일 | 핵심 방어 장치 |
| :--- | :--- | :--- | :--- |
| **프롬프트 인젝션된 AI 에이전트** | 결제 요청 생성 (자율 결제가 켜진 경우 세션 해제 상태에서 명시 허용된 `(origin, pay_to)` · `min(전역, AI)` 건당/일일 소액 한도 내 결제) | 개인키·비밀번호 열람, 승인 창 우회, 전역 자율 일일 한도·AI 예산·지갑 한도 초과, 긴급 잠금 해제, 외부 응답 오염·IDN 도메인 자율 결제 | 비밀번호 승인 기본값, `taint` 외부 출처 추적, AI 예산(위임장) 사전 거절, 전역 자율 일일 한도·에이전트별 `auto_per_tx`, `(origin, pay_to)` 결합 신뢰, 긴급 잠금, 연타·중복·IDN 재확인 |
| **침해된 `kura-mcp` · `kura-cli`** | 파일 IPC에 결제 요청 작성 | 개인키 복호화, 지갑 비밀번호 접근, GUI 한도·잠금·봉인 우회, 오타·손상 `KURA_AGENT`로 `keyless` 우회 | 키·비밀번호 미보유(프로세스 분리), `kura-mcp` `agents` 봉인 해시 대조 및 `AgentSlot` 차단, GUI 조건·위험 재평가 및 `request_digest` 결합 |
| **로컬 설정·장부 파일 및 키체인 변조 시도** | 디스크 JSON 수정·삭제·구버전 되감기, 로그인 키체인 항목 덮어쓰기·삭제·`~/.jigap`↔`~/.kura` 전환 시도 | 자율 결제 몰래 확대, 일일·자율·AI 예산 초기화, 판매자 수취 주소 고정 우회, 위조 키체인 값 주입 및 다운그레이드 | `seal.json` 계정 0 서명, `wallet.enc` v4 AAD 바인딩, `AnchorV2` 계정 0 서명 · `HEAD_V2` HMAC-SHA256 체크포인트 · 로그인 키체인 배타 재생성 · 동시 삭제 시 `history` 교차 차단 · Data Protection Keychain 우선 경로 |
| **악성 `x402` 판매자 / 리다이렉트** | 거짓 402 조건 응답, 3xx 리다이렉트 유도, 수취 주소 교체, 호모그래프(IDN/Punycode) 도메인 위장, 거짓 정산 응답 | 리다이렉트로 결제 서명 탈취, 수취 주소 바꿔치기 무음 통과, IDN 도메인 원클릭 허용·자율 승인, 미확정 거래 한도 무한 환불 | 결제 재요청 리다이렉트 전면 금지, `(origin, pay_to)` 결합 신뢰 및 판매자 주소 고정(`pins.json`), IDN/Punycode·와일드카드 차단, 온체인 정산 직접 검증(`confirm`) |
| **위조 배포본 / 업데이트 / WebView 주입** | 공식 외 채널 배포 또는 화면 주입 시도 | Apple Gatekeeper 통과, 내장 minisign 공개키 서명 검증 우회, 조용한 자동 설치, WebView 외부 스크립트·연결 유출 | Developer ID 서명·Apple 공증, 끌 수 없는 minisign 검증, 수동 설치 및 `FINANCE_GATE` 상호 배제, 프로덕션 WebView strict CSP |

---

## 2. 핵심 방어 장치

### ① 키 암호화, AAD 바인딩, 보조 계정 인증 (`wallet`)
- BIP-39 12단어 니모닉에서 계정을 파생하며, 개인키는 사용자 비밀번호로 **Argon2id + AES-256-GCM** 암호화해 `wallet.enc` v4에만 저장합니다.
- `wallet.enc` v4는 `owner20`과 `wallet_id16`을 AES-GCM AAD에 바인딩해 봉인 해제 다운그레이드를 차단하고, 보조 계정 주소 목록은 계정 0 키 서명(`accounts_sig`)으로 인증해 입금 주소 변조를 막습니다.
- 기본 모드에서는 결제 승인 시점에만 키를 복호화해 서명하고 `zeroize`로 메모리에서 즉시 지웁니다.

### ② 설정 봉인(`seal`), 계정 0 서명 기준값(`AnchorV2`) 및 HMAC 체크포인트(`HEAD_V2`)
- 체인별 한도(전역 건당·일일, 전역 자율 건당·자율 일일 `auto_daily_usdc`), 자율 결제 설정, 신뢰 주소와 x402 허용 판매자 `(origin, pay_to)` 목록(`trusted_sellers`), 긴급 잠금, RPC 해시, 공식 5종+커스텀 에이전트 등록부(`agents.json`)와 위임장 머리(`mandate_heads`)를 계정 0 secp256k1 키로 서명해 `seal.json`에 보관합니다.
- 기존 `v0.8` 봉인과의 무중단 호환을 유지하면서, 신규 자율 일일 한도·허용 판매자 필드가 활성화되면 도메인 분리 해시(`settings-v2` · `trusted-v2`)로 봉인합니다.
- **암호학적 키체인 기준값 인증 및 동시 삭제 fail-closed (`seal/anchor` · `checkpoint_key` · `integrity` · `secure_store`)**:
  - `seal-anchor`는 계정 0(`root`) ECDSA 서명과 지갑 종속 체크포인트 인증 키(`K_cp`) 공개 커밋먼트가 묶인 `AnchorV2`(`Kura/seal-anchor/v2\0`, low-S·canonical hex)로 저장합니다. 기존 `AnchorV1`은 롤백 감지를 유지하며 첫 비밀번호 해제 시 자동 `AnchorV2` + `HEAD_V2`로 무중단 승격합니다.
  - 일일 사용액 장부(`spend`), AI 예산 장부(`agent_spend`), 판매자 수취 주소 고정 목록(`pins.json`)의 키체인 기준점은 폴더명과 무관한 논리 키(`file-head:v2:<name>`)에 `HEAD_V2`(소유자 · 논리 파일명 · 커밋먼트 · RFC 2104 HMAC-SHA256)로 기록해 위조 덮어쓰기, 교차 파일·교차 지갑 이식, `v2 → v1` 다운그레이드를 차단합니다.
  - 파일과 키체인 항목을 동시에 지워 초기 상태로 되돌리려는 시도는 `history` 감사 로그와 교차 대조해 차단하고, 로그인 키체인 폴백에서는 기존 항목 반복 삭제 후 배타 재생성으로 선점 ACL 상속 경로를 닫습니다.
  - macOS Data Protection Keychain(`kSecUseDataProtectionKeychain`, `kSecAttrSynchronizable = false`)을 우선 사용하며, 프로비저닝 프로파일이 없는 빌드(`errSecMissingEntitlement`)에서만 로그인 키체인으로 폴백합니다.
- 정책을 완화하는 모든 변경(한도 인상, 자율 한도 확대, 신뢰 주소·허용 판매자 추가, 신뢰 제한 해제, 위임장 확대, 에이전트 키 폐기 등)은 비밀번호 재인증을 요구하며, `SealChange::commit`이 성공한 직후 열린 자율 세션을 일괄 폐기합니다.

### ③ 상시 안전장치 4종 (`ipc/risk` · `similar` · `history/pins` · `kura-mcp/taint`)
토글 없이 항상 작동하며, 위험이 감지되면 자율 결제를 보류하고 승인 창에 표시합니다.
1. **연타 · 금액 변조 차단**: 10분 창 내 동일 대상·동일 금액 반복(`Repeat`), 금액 변경(`AmountChanged`), 연속 연타(`Rapid`, 4건 초과)를 감지합니다. 허용된 `(origin, pay_to)` 판매자의 소액 자율 결제에 한해서만 10분 `Rapid` 경고를 완화하되, **분당 10건(`SELLER_PER_MIN`) 하드캡**과 `Repeat`·`AmountChanged`·`PayToChanged`·`Tainted`·IDN 도메인 사람 승인 강제는 그대로 유지합니다.
2. **판매자 수취 주소 고정 (Pay-to Pinning)**: 같은 `x402` origin이 과거와 다른 수취 주소를 제시하면(`PayToChanged`) 즉시 자율 승인을 중단하고 사람 재승인을 요구합니다.
3. **유사 주소 경고 (Address Poisoning)**: EVM 40-hex 해밍 거리 1~2자리 변조 및 앞뒤 4+4 일치를 내 계정·주소록·허용 판매자 수취 주소·최근 거래 코퍼스와 대조하고, UI 전체 주소 확인 체크박스와 백엔드 검증을 이중 강제합니다.
4. **외부 응답 출처 추적 (`taint`)**: `kura-mcp`가 외부 HTTP 응답·리다이렉트·402 본문에 등장한 URL·도메인·EVM 주소를 15분간 추적해, 외부 콘텐츠에서 유도된 결제는 자율 결제와 프로젝트 예산 개설을 차단합니다.

### ④ 서명 전 온체인 시뮬레이션 (`simulate`)
- 직접 ETH/USDC 송금은 미서명 거래 준비 → 고정 최신 블록 `eth_call` · 수수료 상한(`PreviewToken`, 30초) → 로컬 서명 → 역디코딩 대조 순으로 검증합니다.
- `x402`는 무기명 EIP-3009 서명이 외부 RPC나 로그로 유출되지 않도록 실제 서명을 전송하지 않고, 사전 온체인 상태 검증(`DOMAIN_SEPARATOR`, `eth_getCode`, `authorizationState`, 유효 시각, 대리 `transfer`)과 로컬 서명 복구 검증을 강제합니다.

### ⑤ 한도, 긴급 잠금, 호스트·에이전트별 자율 결제, AI 예산 · 프로젝트 예산 (`limits` · `trusted` · `agents` · `project` · `lock`)
- **네트워크별 전역 한도 및 자율 일일 한도**: 건당(기본 5 USDC)·일일(기본 20 USDC) 한도와 함께 체인별 **전역 자율 건당 한도**·<strong>전역 자율 일일 한도(<code>auto_daily_usdc</code>)</strong>를 분리 강제합니다(Base 메인넷에서는 `0` 무제한 저장·결제 차단). `spend` 장부가 당일 자율 사용액(`auto_usdc`)을 별도 집계해 소액 반복 결제의 slow-drip 소진을 막으며, 온체인 미정산 확정 환불 시에도 `auto_usdc <= usdc` 불변식을 유지합니다.
- **`(origin, pay_to)` 결합 신뢰 및 명시적 허용**: `x402` 자율 결제 신뢰 단위는 정규화 origin과 수취 주소 결합 쌍(`TrustedSeller`, 체인·소유자당 최대 256쌍)입니다. 수동 송금이나 비밀번호 승인 직후 자동 신뢰 등록을 수행하지 않으며, 승인 창 체크박스(기본 꺼짐, 프로젝트 예산 개설과 동시 선택 금지)로 사용자가 직접 허용한 판매자·주소만 주소록에 등록합니다.
- **호스트·도메인 정규화 및 IDN/Punycode 차단**: 와일드카드(`*`), 비-ASCII 문자, 연속 trailing dot, 무효 IPv6, 빈 `@` userinfo가 포함된 대상은 거부하며, IDN/Punycode(`xn--`) 도메인은 원클릭 허용과 자율 승인에서 제외하고 승인 창에 경고를 표시합니다.
- **에이전트 키 5종+커스텀 · AI 예산 자율 건당 한도(`auto_per_tx`)**: 공식 5종(Antigravity · Claude Code · Codex · Claude 데스크톱 · Cursor)과 사용자 지정 에이전트(`custom-<slug>`, 최대 32개)에 독립 서명 키를 발급하고 `kura-mcp`에서도 `agents` 봉인 해시 대조 및 오타·손상 `KURA_AGENT` 차단을 수행합니다. 계정 0이 서명한 AI 예산(위임장)은 총액·일일 한도·허용 판매자·기간에 더해 선택 필드 <strong><code>auto_per_tx</code></strong>를 지원합니다. 등록 에이전트가 세션 해제 상태에서 자율 승인받으려면 **허용 `(origin, pay_to)` 일치 + `min(전역, AI)` 건당/일일 소액 한도 교집합**을 모두 만족해야 하며, AI 예산이 하나라도 활성화되어 있으면 키 없이 들어온 요청은 승인 창으로 보냅니다.
- **긴급 잠금 · 조달 영수증**: 헤더 방패 버튼으로 즉시 모든 서명과 송금을 차단하고 열린 세션을 폐기합니다. 정산된 결제마다 응답 본문 SHA-256 조달 영수증을 남겨 [무서버 결제 검증기](https://dinggi5.github.io/kura/verify/)에서 브라우저만으로 대조할 수 있습니다.

### ⑥ WebView strict CSP, 배포본 및 인앱 업데이트 무결성 (`update` · `finance`)
- 프로덕션 WebView에 strict CSP(`default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'` 등)를 적용하고 개발 모드 `devCsp`와 분리합니다.
- 공식 배포본은 Apple Developer ID 서명·Apple 공증을 거쳐 **GitHub Releases**와 **`dinggi5/tap` Homebrew Cask** 두 곳에서만 배포합니다.
- 인앱 업데이트는 내장 **minisign 공개키** 서명 검증을 끌 수 없으며, 신규 설치에서는 시작 시 자동 확인이 기본 꺼짐입니다. 수동 확인 후 사용자가 직접 눌러야만 설치하며, 금융 작업·승인 대기 중에는 `FINANCE_GATE`가 업데이트 설치·재시작을 차단합니다.

---

## 3. 현재 남아 있는 한계

보안 범위를 과장하지 않기 위해 현재 구조의 한계를 투명하게 공개합니다.

1. **이미 침해된 macOS 환경은 경계 밖입니다.** 같은 사용자 권한의 다른 프로세스가 로그인 키체인 항목을 위조·교차 이식·삭제하려는 시도는 `AnchorV2` 계정 0 서명, `HEAD_V2` HMAC, 배타 재생성 및 `history` 교차 대조로 방어하며, 프로비저닝 프로파일이 포함된 배포본에서는 macOS Data Protection Keychain이 커널·`secd` 수준 격리를 더합니다. 다만 키로거·화면 녹화·실행 중 프로세스 메모리 침해 자체는 운영체제 경계 밖입니다.
2. **에이전트 키 파일(`~/.kura/agents/<id>.key`, 이전 설치는 `~/.jigap/agents/<id>.key`)은 신원 식별용입니다.** 같은 사용자 권한의 다른 프로세스가 읽더라도 해당 에이전트의 AI 예산·승인 규칙·지갑 한도 밖으로는 결제할 수 없으며, 지갑 개인키와 완전히 분리되어 있습니다.
3. **공용 RPC 서버와 공개 체인의 관측 가능성.** 잔액 조회, 입금 탐지(앱 실행 중 백그라운드 동작), 정산 확인, 시뮬레이션 요청은 설정된 RPC 서버에 IP와 지갑 주소를 노출하며, 온체인 거래는 영구 공개됩니다. 프라이버시가 중요하면 설정 → 보안에서 개인 RPC를 지정하세요.
4. **로컬 EVM 사후 상태 차분 미적용.** 현재는 공용 RPC 기반 사전 검증과 로컬 서명 검증을 수행하며, 고정 블록 스냅샷 위 로컬 EVM 실행은 임의 컨트랙트 지원 시점의 백로그([#36](https://github.com/dinggi5/kura/issues/36))로 두고 있습니다.
5. **입금 탐지 및 미확정 거래 한계.** 입금 탐지는 활성 계정 기준(최초 90일 탐색)이며 동일 블록 내 컨트랙트 내부 ETH 전송은 잡지 못합니다. 온체인 정산 확인은 최근 7일 내 미확정 기록을 대상으로 합니다.
