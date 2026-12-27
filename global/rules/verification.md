# Verification Rules

실행 증거 없이 완료를 선언하지 않는다. 주장마다 그것을 증명하는 명령을 끝까지 실행하고, 출력과 exit code, 실패 수를 읽은 뒤에 말한다.
출력이 주장과 다르면 실제 상태를 그대로 보고한다. 요구사항 충족은 항목별로 확인한다. (`superpowers:verification-before-completion` 과 함께 쓴다)

- 코드 변경 후 게이트: 타입체크(TypeScript 는 `tsc --noEmit`, 다른 언어는 프로젝트의 동등 검사) + lint + test
- 같은 수정이 2회 실패하면 멈추고 근본 원인을 분석한다
- 증거는 fresh 실행만 인정한다 (fresh = 마지막 코드 변경 이후 이 작업에서 직접 실행한 결과)
- 빌드 깨진 채 커밋 금지

## 검증 분량

- 바꾼 부분의 테스트는 한 번, 전체 테스트는 마지막에 한 번만 돌린다.
- 코드가 그대로면 통과한 검사를 다시 돌리지 않는다. 코드를 또 바꿨으면 영향받는 검사만 다시 돌린다.
- 벤치마크·신구 비교는 요청받았을 때만 한다.
- 재현이 어려운 버그·마이그레이션·보안 변경은 필요한 만큼 확인한다.
- 아래 Red-Green, 독립 QA, Codex 검증, 프로젝트가 정한 필수 게이트는 줄이지 않는다.

## Red-Green Verification (TDD)

회귀 테스트와 버그 수정 시 단일 pass로 불충분:
1. 테스트 작성 → 실행 → PASS (테스트 작동 확인)
2. 수정 되돌리기 → 실행 → FAIL (테스트가 버그를 잡는지 확인)
3. 수정 복원 → 실행 → PASS (수정이 버그를 해결하는지 확인)

## 코드 상태 질문 시 검증 필수

"처리됐나?", "남아있는데?" 같은 질문에는 스크린샷이나 제보만으로 답하지 않고 현재 코드를 검색한 뒤 답한다.
스크린샷이 메인 레포와 worktree 중 어느 쪽 기준인지도 구분한다.

## 브라우저 검증 도구 (2026-09-15 사용자 지시)

브라우저 런타임 검증은 **ego-browser(Ego Lite)를 우선**한다. Aside(`aside exec`/`aside repl`)는 사용자가 지정하거나 ego 실패·미지원 또는 Aside 전용 기능이 필요한 경우에 허용하며, 자동 전환 시 `브라우저: Aside(<사유>)`를 보고한다(`CLAUDE.md` ego-browser 블록, 2026-11-14 지시).
**Playwright·Puppeteer 를 설치하지 않는다** — 저장소는 물론 스크래치패드에 임시로 까는 것도 금지.
`claude-in-chrome`(mcp) 도 쓰지 않는다(전역 deny).

- 기본: `ego-browser nodejs <<'EOF' … EOF` (Playwright 아님 — 문서화된 TaskSpace/Page API만 사용).
- **뷰포트 폭 변경**은 ego-browser 의 CDP 이스케이프 해치로 한다:
  ```js
  await page.cdp('Emulation.setDeviceMetricsOverride', { width: 400, height: 900, deviceScaleFactor: 1, mobile: false });
  // 끝나면 await page.cdp('Emulation.clearDeviceMetricsOverride', {});
  ```
  `window.open`(팝업 차단)·`html{zoom}`(미디어쿼리 미반영)은 뷰포트 대체가 못 된다 — 둘 다 실측 실패.
