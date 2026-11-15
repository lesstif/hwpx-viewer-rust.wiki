# 문제 해결

먼저 실패가 빌드·HTTP·파서·브라우저 상태·네이티브 시작 중 어느 경계에 있는지 나눈다. 합성 입력으로 재현하고 오류 코드·종료 상태·환경만 최소한으로 수집하며 문서 본문과 비밀 값을 노출 로그에 넣지 않는다.

## 안전한 진단 순서

1. 실행 명령과 웹/데스크톱 모드를 확인한다. 개발 화면은 3100, 빌드 화면·API는 3101이다(`vite.config.ts`, `server/index.mjs`).
2. `samples/sample1.hwpx`처럼 출처가 명확한 합성 자료로 재현한다.
3. 브라우저 요청의 상태 코드와 UI 오류를 확인하되 요청 본문·응답 전체·이미지 base64를 로그나 이슈에 붙이지 않는다.
4. 해당 [테스트](how-to-contribute--testing)로 범위를 좁힌다. 실제 문서에서만 발생하면 본문 대신 재현 조건과 최소 합성 사례를 준비한다.

서버 시작 stdout과 실패 stderr는 `server/index.mjs`에 있다. 네이티브 서버 실패는 `desktop/src/ServerProcess.cpp`가 자식 stderr의 마지막 4,096바이트를 메시지에 포함할 수 있다. 여기에 임시 문서 출력이나 인증·환경 비밀을 추가하면 UI와 보고서까지 노출될 수 있다. 준비 nonce·사용자 경로·문서 파일명도 외부 공유 전에 제거한다.

## 빌드와 자원

| 증상                                     | 확인과 대응                                                                                                   | 근거                                            |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| WASM 대상 빌드 실패                      | stable Rust·Cargo를 확인하고 `rustup target add wasm32-unknown-unknown` 후 빌드                               | `package.json`                                  |
| `Missing dist/index.html` 또는 WASM 누락 | `npm run build` 수행. `npm start`, `npm run desktop`, 개별 API·브라우저 테스트는 웹·WASM 빌드를 대신하지 않음 | `scripts/desktop.mjs`, `package.json`           |
| TS 오류인데 Vite 빌드는 성공             | `npm run typecheck` 별도 실행. `build`와 `test`에 타입 검사 없음                                              | `package.json`, `tsconfig.json`                 |
| Rust 수정이 개발 화면에 반영되지 않음    | `dev`의 WASM 빌드는 시작 시 한 번이므로 정상 종료 후 재실행                                                   | `package.json`, `scripts/dev.mjs`               |
| Qt 탐색·컴파일 실패                      | Qt 6.5+ 모듈·CMake 3.21+·C++17·아키텍처를 확인하고 `QT_ROOT_DIR` 또는 `CMAKE_PREFIX_PATH` 지정                | `desktop/CMakeLists.txt`, `scripts/desktop.mjs` |

도구 설치·생성물은 [개발 도구](how-to-contribute--tooling), 처음 환경 준비는 [시작하기](overview--getting-started)에 있다.

## 포트 충돌과 요청 거부

3101이 점유되어 있으면 기존 웹 뷰어·테스트·다른 데스크톱 창을 해당 실행 주체에서 정상 종료한다. `desktop/src/ServerProcess.cpp`는 기존 리스너를 재사용하지도 종료하지도 않는다. 프로세스 이름 일괄 종료로 문제를 해결하지 않는다. Playwright도 기존 서버 재사용을 금지한다(`playwright.config.ts`).

`server/index.mjs`의 추출 응답을 기준으로 분류한다.

| 상태      | 의미와 확인할 점                                                                                |
| --------- | ----------------------------------------------------------------------------------------------- |
| 403       | Host·Origin·Fetch Metadata 거부. 공식 로컬 화면에서 재현하고 CORS·Origin 검사를 끄지 않음       |
| 405 / 415 | `POST /api/extract`, 원시 `application/octet-stream` 바이트인지 확인. 경로나 JSON 업로드가 아님 |
| 413       | 50 MiB 초과. 확장자 변경·chunked 전송으로 제한을 우회하지 않음                                  |
| 503       | 업로드·파싱 동시 작업 2개가 사용 중. 작업 종료 후 재시도                                        |
| 422       | 파서의 `error`·`message`를 확인. `unsupported`, `password`, `corrupt`, `limit` 등 원인을 구분   |
| 400       | 업로드 중단. 합성 입력으로 연결·취소 흐름 재현                                                  |
| 404       | 경로·빌드 자원을 확인. 서버는 저장소 임의 파일을 제공하지 않음                                  |

파싱 기한은 기본 15초다. 정상 한도 거부를 단순 손상으로 취급하거나 제한을 없애지 않는다. `tests/server.test.mjs`와 `tests/phase2-server.test.mjs`는 실패 뒤 정상 문서 열기도 검사한다. 세부 계약은 [문서 추출](api--extraction)에 있다.

## 원문은 보이는데 서식·이미지가 다를 때

- `src/model.ts`의 구조 매핑과 `src/document.tsx`의 완전 원문 폴백을 먼저 확인한다. 구조가 맞지 않을 때 폴백이 동작하는 것은 내용 손실을 막는 설계다.
- `src/styles.ts`의 허용 값·내어쓰기 변환과 `parser/src/formatting.rs`의 참조·단위 변환을 구분해 확인한다. 내어쓰기는 `tests/document-layout.spec.ts`가 다룬다.
- `parser/src/images.rs`, `src/images.ts`는 위험하거나 누락된 자원을 경고·플레이스홀더로 처리한다. 이를 외부 URL 요청으로 대체하지 않는다.
- `src/main.tsx`의 `Document warnings`를 확인한다. 글꼴은 설치된 폴백을 사용하며 정확한 자동 페이지 배치는 지원 범위가 아니다(`README.md`).

검색 좌표·강조 문제는 서식 표시와 원문 표시를 비교하고 `tests/phase2-viewer.spec.ts`의 Unicode·공백·run 경계·강조 상한 사례로 좁힌다. 검색어는 2,048 UTF-16 단위, 저장 강조는 첫 10,000건이며 전체 건수와 다를 수 있다. [문서 검색](features--search)을 참고한다.

## 저장 경고와 늦은 결과

최근 파일 저장 실패와 문서 열기 실패는 다르다. `src/main.tsx`, `src/recent.ts` 및 `tests/viewer.spec.ts`는 IndexedDB 읽기·쓰기 실패에도 문서를 여는 흐름을 다룬다. 저장소 초기화는 최근 문서 바이트를 잃는 작업이므로 첫 진단으로 권하지 않는다.

새 열기·Close·Quit 뒤 문서가 되살아나면 `src/main.tsx`의 세대 번호와 `AbortController`, 검색은 `src/use-search.ts`의 작업 객체 비교를 확인한다. 데스크톱 프로필 격리가 필요하면 `HWPX_READER_PROFILE`로 별도 디렉터리를 선택한다(`desktop/src/RuntimeConfig.cpp`). 일반 프로필을 삭제하지 않고 재현하는 편이 안전하다.

## Qt 시작과 패키지

서버 준비 실패는 Node 실행 경로·자원 경로·포트·자식 종료 메시지를 확인한다. 준비 완료는 자식 stdout과 비공개 health 응답의 nonce가 모두 맞아야 하며 임의의 `/` HTTP 200으로 대체할 수 없다(`desktop/src/ServerProcess.cpp`).

서버는 준비됐지만 흰 화면·렌더러 실패라면 `desktop/src/DesktopWindow.cpp`의 네이티브 오류를 확인한다. Linux에서는 디스플레이·그래픽·WebEngine 환경도 필요하다. sandbox 비활성화를 해결책으로 삼지 않는다(`desktop/README.md`).

macOS 개발 실행만 되고 번들이 실패하면 `scripts/macos-bundle.mjs`의 loader-relative 참조 수리와 `scripts/desktop-package-test.mjs`의 실제 패키지 렌더 검사를 구분한다. `npm run package:desktop`은 자원 staging, 링크 수리, 실제 열기·Quit까지 검사하지만 서명·공증·깨끗한 기기 배포 검증을 대체하지 않는다. [빌드와 배포](deployment)와 [데스크톱 수명](applications--desktop--lifecycle)을 참고한다.
