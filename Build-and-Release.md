# 개발 · CI 검증 · 배포 및 서명

Kura 저장소의 로컬 실행, 자동화 검사(`npm run check`), macOS Developer ID 서명·Apple 공증, Homebrew Cask 및 MCP 레지스트리 배포 절차를 정리한 문서입니다.

상세 1회 서명 설정과 장애 복구 절차는 [`docs/RELEASE.md`](https://github.com/dinggi5/kura/blob/main/docs/RELEASE.md)를 참고하세요.

---

## 1. 로컬 개발 및 전체 검증

### 요구 사항
- macOS (Apple Silicon 권장, Xcode Command Line Tools)
- Node.js (`^20.19.0 || >=22.12.0`)
- Rust 툴체인 (`cargo`, `clippy`)

### 개발 실행

```bash
npm ci
npm run sidecars   # kura-mcp · kura-cli 사이드카 바이너리 빌드
npm run tauri dev  # 데스크톱 앱 개발 모드 실행
```

### 전체 검사 한 줄 (`npm run check`)

```bash
npm run check
```

[`scripts/check.mjs`](https://github.com/dinggi5/kura/blob/main/scripts/check.mjs)가 아래 순서를 일괄 실행하며, GitHub Actions([`.github/workflows/check.yml`](https://github.com/dinggi5/kura/blob/main/.github/workflows/check.yml))가 PR과 `main` 푸시마다 동일한 검사를 macOS 러너에서 실행합니다.

1. **핵심 문서 검사**: `README.md` · `README.en.md` · `CONTRIBUTING.md` · `SECURITY.md` 상대 링크·앵커 존재 여부 및 깨진 CommonMark `**` 구문 검사
2. **디자인 규칙 검사**: `scripts/check-design.mjs` AST 검사로 3단계 글자 크기(`text-sm` · `text-md` · `text-lg` + `text-hero`), 라이트·다크 시맨틱 토큰 동기화, 팔레트 색상·목록 구분선(`divide-y`/`x`) 금지 강제
3. **프런트엔드 빌드**: `npm run build` (`tsc` · `vite build`)
4. **`kura-shared` · `kura-mcp`**: 각 크레이트 `cargo clippy --locked --all-targets -- -D warnings` · `cargo test --locked`
5. **사이드카 및 `.mcpb` 검증**: `scripts/build-sidecars.sh` · `scripts/build-mcpb.sh` (소스 신선도 및 확장 번들 무결성 검사)
6. **`src-tauri`**: `cargo clippy --locked --all-targets -- -D warnings` · `cargo test --locked`

실제 외부 RPC 네트워크가 필요한 통합 테스트는 `#[ignore]`로 분리되어 있으며 `cargo test -- --ignored`로 별도 실행합니다.

---

## 2. macOS 배포본 (Developer ID 서명 · Apple 공증)

[`scripts/release.sh`](https://github.com/dinggi5/kura/blob/main/scripts/release.sh)가 사전 점검 → 테스트 → 사이드카·앱 빌드 → 하드닝 런타임 서명 → Apple `notarytool` 공증 → 스테이플 → DMG 공증 → `latest.json` 생성 → `.mcpb` 확장 번들 생성까지 일괄 수행합니다.

```bash
# 1) 로컬 공증 DMG 생성 (게시 전 리허설)
./scripts/release.sh

# 2) 검증 통과 후 태그 · GitHub Release · Homebrew tap 게시
./scripts/release.sh --publish

# 3) 릴리스 게시 도중 네트워크 오류 시 재빌드 없이 같은 바이트로 재개
./scripts/release.sh --resume-publish

# 4) MCP 레지스트리(server.json) 발행
./scripts/publish-registry.sh
```

### 릴리스 무결성 규칙
- **서명 키 로컬 격리**: Apple Developer ID 인증서와 Tauri minisign 업데이터 개인키는 GitHub Actions 시크릿에 올리지 않고 로컬 Mac에만 보관합니다.
- **버전·잠금 일치 강제**: `package.json`, `package-lock.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `kura-mcp/Cargo.toml`, `packages/kura-shared/Cargo.toml`, `mcpb/manifest.json`의 버전 및 세 크레이트 `Cargo.lock` 정합성이 하나라도 어긋나면 빌드를 중단합니다.
- **자격증명 격리**: 컴파일(`npm` · `cargo`)은 서명 자격증명 없이 먼저 수행하고, 서명·공증 단계에만 자격증명을 주입합니다.
- **선택적 Data Protection Keychain 프로파일 배선**: `APPLE_PROVISIONING_PROFILE_PATH`에 `com.dinggi5.kura` Developer ID Direct Distribution 프로파일을 지정하면 팀 ID·유효 인증서·만료일·`ProvisionsAllDevices`를 사전 검증하고, 사이드카(`kura-mcp`·`kura-cli`)에는 엔타이틀먼트를 제외해 분리 서명하며 메인 앱에만 `Entitlements.release.plist`와 `embedded.provisionprofile`을 주입합니다. 비워 두면 엔타이틀먼트 없이 서명합니다(`AnchorV2`·`HEAD_V2` 보호는 그대로 적용).
- **업데이터 자산 대조**: `Kura.app.tar.gz`의 minisign 서명 키 ID가 앱에 내장된 공개키와 일치하는지 확인하고, 게시 후 업로드된 5종 자산을 다시 내려받아 로컬 산출물과 바이트 단위로 대조합니다.
- **공식 배포 채널**: [GitHub Releases](https://github.com/dinggi5/kura/releases)와 Homebrew tap([`dinggi5/homebrew-tap`](https://github.com/dinggi5/homebrew-tap)) 두 곳뿐입니다.
