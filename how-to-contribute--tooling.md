# 개발 도구

명령 진입점은 `package.json`, Rust 설정은 `parser/Cargo.toml`, 네이티브 설정은 `desktop/CMakeLists.txt`다. 보조 스크립트는 개발 프로세스, 네이티브 빌드·패키지, 합성 픽스처와 독립 원문 기준 생성을 담당한다.

## 도구와 준비 요건

| 도구                  | 용도와 요구                                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Node.js·npm           | Node.js 22.12+ 또는 24+, 패키지 설치·로컬 API·ESM 보조 도구. `README.md`, `package.json`                               |
| Rust·Cargo            | stable, Rust 2021 파서를 `wasm32-unknown-unknown`으로 빌드. `parser/Cargo.toml`                                        |
| Vite·React·TypeScript | 개발 프록시·정적 자산 빌드·UI·별도 strict 타입 검사. `vite.config.ts`, `tsconfig.json`                                 |
| Playwright Chromium   | 실제 브라우저 검증. `playwright.config.ts`                                                                             |
| CMake·C++·Qt          | CMake 3.21+, C++17, Qt 6.5+ Core·Widgets·Network·WebEngineWidgets·WebChannel와 테스트용 Test. `desktop/CMakeLists.txt` |
| Python 3              | 표준 라이브러리만 사용하는 픽스처·독립 digest 재생성. `scripts/make-fixtures.py`                                       |
| macOS 개발 도구       | Qt kit·컴파일러, 패키지 링크 검사·수리·로컬 서명 도구. `desktop/README.md`, `scripts/macos-bundle.mjs`                 |

설치 명령과 웹/데스크톱 차이는 [시작하기](overview--getting-started)를 참고한다.

## npm 명령의 실제 범위

| 명령                                                                 | 수행 범위·사전 조건                                             |
| -------------------------------------------------------------------- | --------------------------------------------------------------- |
| `npm run build:parser`                                               | Cargo release WASM 빌드. Rust·WASM 대상 필요                    |
| `npm run dev`                                                        | WASM 빌드 후 API와 Vite 실행. 3100·3101 필요                    |
| `npm run build`                                                      | WASM 빌드 후 `vite build`. 타입 검사 아님                       |
| `npm start`                                                          | 빌드된 화면·API 제공. 기존 `dist/`·WASM 필요, 빌드하지 않음     |
| `npm run typecheck`                                                  | `tsc --noEmit`. `src/`, Vite·Playwright 설정, `tests/*.ts` 검사 |
| `npm run build:desktop`                                              | 웹·WASM 빌드 후 네이티브 구성·컴파일                            |
| `npm run desktop`                                                    | 기존 웹·WASM 자원 검사 후 네이티브 빌드·전경 실행               |
| `npm run package:desktop`                                            | 웹·WASM 빌드 후 네이티브 빌드·설치 staging, macOS 추가 검사     |
| `npm run test:parser` / `test:api` / `test:browser` / `test:desktop` | 계층별 검사. 자원·포트 전제는 [테스트](how-to-contribute--testing)              |
| `npm test`                                                           | 파서 → 빌드 → API → 브라우저 → 데스크톱. 별도 타입 검사 미포함  |

TypeScript 도구와 `typecheck` 스크립트는 있다. 반면 `package.json`에는 lint·format 스크립트가 없다. Prettier 개발 의존성이 있다는 사실을 자동 포맷 정책이나 CI 실행의 증거로 삼지 않는다. 현재 추적 파일에 CI 워크플로도 없다.

## `scripts/` 전체 역할

| 파일                               | 역할과 부수 효과                                                                                                                                   |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scripts/dev.mjs`                  | 현재 Node로 API와 Vite 자식을 실행. 오류·종료·신호 시 둘에 `SIGTERM` 전송                                                                          |
| `scripts/desktop.mjs`              | `build`·`test`·`start`·`package` 모드. Qt 탐색, CMake·CTest, 실행·staging·macOS 후처리                                                             |
| `scripts/macos-bundle.mjs`         | 번들 Mach-O 순회, `otool` 분석, `install_name_tool`로 Qt/비시스템 dylib 참조·rpath 수리, ad-hoc 재서명·검증                                        |
| `scripts/desktop-package-test.mjs` | 실제 macOS 번들을 저장소 밖에서 실행하고 Qt 렌더러를 CDP로 검사. 격리 프로필·임시 루프백 디버깅 포트 사용, 화면·합성 문서 열기·Quit·3101 반환 확인 |
| `scripts/make-fixtures.py`         | 고정 ZIP 시각의 합성 자료와 Python XML 기반 독립 digest 생성. 추적 자료를 덮어쓸 수 있음                                                           |

`scripts/desktop.mjs`는 셸 문자열 대신 `spawn`의 인자 배열을 사용한다. Qt prefix는 `QT_ROOT_DIR`, `CMAKE_PREFIX_PATH`, `qtpaths6`/`qtpaths`/`qmake6`/`qmake`, Homebrew 조회·후보 경로에서 모아 중복 제거한다. 경로에 공백이 있어도 셸 재해석을 하지 않는다.

## 네이티브 모드의 차이

```sh
node scripts/desktop.mjs build
node scripts/desktop.mjs test
node scripts/desktop.mjs start
node scripts/desktop.mjs package
```

직접 호출 시 `build`는 네이티브 대상만 구성·컴파일한다. 나머지 세 모드는 웹·WASM 자원을 먼저 검사하고 네이티브 빌드를 수행한다. `test`는 CTest를 실행하며 Qt 누락을 건너뛰지 않는다. `start`는 애플리케이션이 끝날 때까지 전경에서 실행한다. 네이티브 준비·환경은 `desktop/README.md`가 설명한다.

`package`는 CMake 설치와 Qt 배포 스크립트를 실행하고, 출력의 `ERROR:`·`CMake Error`도 감지한다. macOS에서는 추가로 번들 참조 수리와 실제 패키지 검사를 호출한다. 이 검사는 일반 `npm test`에 포함되지 않고 패키지 모드에서 수행된다. 3101을 비워 두고 다른 제품 검사와 직렬 실행한다.

수리는 개발 머신 경로가 누락 라이브러리를 숨기지 않도록 rpath를 정리하고 로컬 ad-hoc 서명을 갱신한다. 이는 배포 서명·공증이 아니다. 빌드 머신의 Node 실행 파일을 복사해도 외부 dylib 의존성이 남을 수 있으므로 독립 배포 가능성을 보장하지 않는다(`desktop/README.md`).

## 생성물과 자료 관리

| 경로                       | 의미                                                                                                           |
| -------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `dist/`                    | Vite 정적 자산                                                                                                 |
| `parser/target/`           | 네이티브 테스트·WASM 빌드 결과. release WASM은 `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm` |
| `desktop/build/`           | CMake 구성·네이티브 빌드·CTest 결과                                                                            |
| `desktop/package/`         | 배포용 staging. macOS 앱은 `desktop/package/HWPX Reader.app`                                                   |
| `test-results/`            | 테스트 산출물. macOS 패키지 화면은 `test-results/desktop-package.png`                                          |
| `node_modules/`            | 설치 의존성                                                                                                    |
| `samples/`                 | 추적하는 합성 픽스처. 생성물이라고 무조건 제외하지 않음                                                        |
| `tests/real-document.json` | 추적하는 독립 원문 digest·메타데이터. 실제 본문은 미포함                                                       |

빌드 결과·의존성·보고서와 소스·lockfile·추적 픽스처를 구분한다(`README.md`). 픽스처 출처는 `samples/SOURCES.md`를 보며, `test-data/`의 실제 자료에 공개 라이선스가 있다고 추정하지 않는다. 원문을 로그·새 문서에 복사하지 않는 원칙도 동일하다.

재생성 옵션과 digest 한계는 [테스트](how-to-contribute--testing), 변경 순서는 [개발 절차](how-to-contribute--development-workflow), 배포 후속 작업은 [빌드와 배포](deployment)에 있다.
