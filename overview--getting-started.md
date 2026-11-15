# 시작하기

웹 모드는 Node.js와 Rust-WASM으로 실행하며 Qt가 필요 없다. 데스크톱 빌드와 전체 수용 테스트에는 Qt·CMake·C++ 컴파일러도 필요하다. 아래 명령은 저장소 루트에서 실행한다. 기준은 `README.md`, `package.json`, `desktop/README.md`다.

## 준비

| 구성 요소       | 요구 사항                                                                         |
| --------------- | --------------------------------------------------------------------------------- |
| Node.js·npm     | Node.js 22.12+ 또는 24+                                                           |
| Rust            | stable Rust·Cargo, `wasm32-unknown-unknown` 대상                                  |
| 브라우저 테스트 | Playwright Chromium                                                               |
| 데스크톱        | CMake 3.21+, C++17, Qt 6.5+ Core·Widgets·Network·WebEngineWidgets·WebChannel·Test |
| 픽스처 재생성   | Python 3 표준 라이브러리                                                          |

Qt 모듈 요구는 `desktop/CMakeLists.txt`, 브라우저 설정은 `playwright.config.ts`에서 확인한다.

```sh
rustup target add wasm32-unknown-unknown
npm ci
npx playwright install chromium
```

macOS의 네이티브 도구 설치 예는 다음과 같다. 설치는 개발자가 직접 수행하는 환경 준비 작업이다.

```sh
brew install cmake qtwebengine qtwebchannel
```

## 웹 실행

개발용:

```sh
npm run dev
```

`http://127.0.0.1:3100`을 연다. `package.json`은 먼저 WASM을 빌드하고, `scripts/dev.mjs`가 Node API와 Vite를 실행한다. `vite.config.ts`의 `/api` 프록시는 3101 포트로 연결된다.

빌드된 뷰어 실행:

```sh
npm run typecheck
npm run build
npm start
```

`http://127.0.0.1:3101`을 연다. `npm start`는 빌드를 수행하지 않으므로 `dist/`와 WASM이 먼저 필요하다. 웹 서버를 중지할 때는 실행 터미널에서 Ctrl+C를 누른다. 웹 UI의 Quit은 서버를 종료하지 않는다. 근거는 `package.json`, `server/index.mjs`, `src/main.tsx`다.

## 데스크톱 실행

Qt를 자동으로 찾지 못하면 설치 경로를 `QT_ROOT_DIR` 또는 `CMAKE_PREFIX_PATH`로 지정한다. 검색 순서는 `scripts/desktop.mjs`에 있다.

```sh
npm run build:desktop
npm run desktop
```

`desktop/src/ServerProcess.cpp`는 3101 포트가 이미 사용 중이면 시작을 거부한다. 기존 웹 서버를 재사용하거나 종료하지 않으므로 웹 모드를 먼저 정상 종료한다. 데스크톱 창 닫기와 Quit은 자신이 실행한 서버만 정리한다.

## 테스트

전체 검사:

```sh
npm test
```

`package.json`에 정의된 순서는 Rust 테스트 → WASM·웹 빌드 → Node API 테스트 → Chromium 테스트 → Qt 데스크톱 테스트다. Qt가 없으면 전체 테스트는 실패한다.

개별 검사:

```sh
npm run test:parser
npm run build
npm run test:api
npm run test:browser
npm run test:desktop
```

브라우저·데스크톱 테스트는 3101 포트를 공유하므로 병렬 실행하지 않는다. API 단독 테스트도 먼저 빌드가 필요하다. 픽스처·실제 문서·독립 digest 검증은 [테스트](how-to-contribute--testing)를 참고한다.

## 첫 문서

`samples/sample1.hwpx`처럼 합성 픽스처를 열어 텍스트와 메타데이터를 확인한다. 서식·이미지·표는 `samples/formatting.hwpx`, `samples/images.hwpx`, `samples/tables.hwpx`로 확인할 수 있다. 파일 출처는 `samples/SOURCES.md`에 있다.

실제 문서는 최근 파일에 바이트가 저장된다. 공유 프로필에서는 민감 문서를 열기 전에 [열기와 최근 파일](features--open-and-recent)을 확인한다. 실행이 실패하면 [문제 해결](how-to-contribute--debugging)로 이동한다.
