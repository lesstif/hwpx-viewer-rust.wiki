# 개발 절차

웹 UI, Rust-WASM 파서, Node API, Qt 셸은 같은 문서 모델로 연결된다. 아래는 계층별 변경을 작은 회귀 테스트로 확인한 뒤 통합 검증으로 넓히는 권장 절차이며, 단계 승인 요구만큼은 `SPEC.md`의 명시적 규칙이다.

## 환경과 기본 실행

모든 명령은 저장소 루트에서 실행한다. Node.js 22.12+ 또는 24+, npm, stable Rust·Cargo와 WASM 대상이 필요하며, 브라우저 테스트에는 Playwright Chromium을 설치한다. Qt 요구 사항은 [시작하기](overview--getting-started)에 있다.

```sh
rustup target add wasm32-unknown-unknown
npm ci
npx playwright install chromium
npm run dev
```

`package.json`의 `dev`는 먼저 WASM을 빌드하고 `scripts/dev.mjs`가 Node API와 Vite를 함께 실행한다. 화면은 `http://127.0.0.1:3100`, API는 3101이며 `vite.config.ts`가 `/api`를 프록시한다. `scripts/dev.mjs`는 한 자식의 종료·오류 또는 종료 신호를 받으면 두 자식에 `SIGTERM`을 보낸다.

Vite의 프런트엔드 개발 흐름과 Rust 재빌드는 다르다. `dev`에는 Rust 파일 감시·자동 재컴파일 명령이 없으므로 파서 수정 뒤에는 개발 프로세스를 정상 종료하고 `npm run dev`를 다시 실행하는 방법을 권장한다.

## 계층별 변경 순서

| 변경               | 구현 시작점                                                                                 | 우선 확인할 검증                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 텍스트·XML·표      | `parser/src/lib.rs`, `parser/src/table.rs`                                                  | `parser/src/tests.rs`의 요소별·원문 순서·격자 오류 테스트                                        |
| 서식·이미지        | `parser/src/formatting.rs`, `parser/src/images.rs`, `src/styles.ts`, `src/images.ts`        | `parser/src/phase2_tests.rs`, `tests/phase2-server.test.mjs`, `tests/phase2-integration.spec.ts` |
| 열기·저장·경합     | `src/main.tsx`, `src/recent.ts`                                                             | `tests/viewer.spec.ts`의 취소·늦은 응답·저장 실패·최근 파일                                      |
| 검색·강조·배치     | `src/search.ts`, `src/use-search.ts`, `src/document.tsx`                                    | `tests/phase2-viewer.spec.ts`, `tests/document-layout.spec.ts`                                   |
| HTTP·worker        | `server/index.mjs`, `server/parser-worker.mjs`                                              | `tests/server.test.mjs`, `tests/dev.test.mjs`                                                    |
| 네이티브 수명·정책 | `desktop/src/ServerProcess.cpp`, `desktop/src/Browser.cpp`, `desktop/src/DesktopWindow.cpp` | `desktop/tests/DesktopTests.cpp`, `tests/desktop.test.mjs`                                       |

모델 변경은 `docs/document-model.md`, `src/model.ts`, Rust JSON 출력, 브라우저 소비부를 함께 검토한다. 선택 필드 확장으로 원본 `text`를 바꾸거나 구조 불일치 시 완전한 원문을 보여 주는 폴백을 없애지 않는다. 자세한 불변식은 [구현 규칙](how-to-contribute--patterns-and-conventions)에 있다.

## 빌드된 결과와 통합 검증

```sh
npm run typecheck
npm test
```

`typecheck`는 별도 `tsc --noEmit` 검사다. `npm test`는 파서 테스트 → WASM·웹 빌드 → API → 브라우저 → 데스크톱 순서이며 타입 검사를 포함하지 않는다. `build`는 Vite 빌드이지 타입 검사·lint의 대체 명령이 아니다. 근거는 `package.json`, `tsconfig.json`이다.

제품 전체를 실행하지 못한 환경에서는 실행 가능한 범위와 막힌 사유를 명시한다. Qt가 없는 상태에서 웹 테스트만 수행한 결과를 전체 수용 테스트 통과라고 쓰지 않는다. 세부 명령·포트 전제는 [테스트](how-to-contribute--testing)를 참고한다.

빌드 결과를 직접 확인하려면 개발 서버를 종료한 뒤 다음을 실행한다.

```sh
npm run build
npm start
```

프로덕션 화면과 API는 모두 `http://127.0.0.1:3101`이다. `npm start`는 빌드하지 않는다. `src/main.tsx`의 웹 Quit은 문서만 비우므로 서버는 터미널의 Ctrl+C로 종료한다.

## 데스크톱 변경의 추가 확인

```sh
npm run build:desktop
npm run desktop
```

`build:desktop`은 웹·WASM 빌드까지 포함한다. 반면 `desktop`은 기존 자원을 검사하고 네이티브 빌드 후 실행하므로 웹·파서를 수정했다면 먼저 다시 빌드한다. 3101을 사용하는 웹 서버·테스트를 종료하고 실행한다.

`desktop/src/ServerProcess.cpp`는 포트 점유를 실패로 취급하며 기존 서버를 재사용하거나 죽이지 않는다. 네이티브 변경은 시작 실패·Close·Quit·창 닫기·부모 비정상 종료까지 검증한다. 패키지 변경은 별도로 `npm run package:desktop`을 확인하되, staging 성공을 배포 서명·공증·깨끗한 기기 검증으로 해석하지 않는다. [개발 도구](how-to-contribute--tooling)와 [빌드와 배포](deployment)에 구분이 있다.

## 검토와 완료

제안하는 검토 순서는 변경 목록 확인 → 계약·입력 안전 검토 → 테스트 근거 확인 → 사용자 문서 갱신 여부 확인이다. 테스트 자료는 합성 자료를 우선하고 실제 문서 본문을 보고서·로그·스크린샷에 노출하지 않는다. 마지막 단계의 `Done` 표시는 구현·검증에 더해 작성자 승인이 필요하다(`SPEC.md`).
