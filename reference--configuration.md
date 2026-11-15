# 실행 구성

포트와 안전 예산은 주로 소스 상수이며, 데스크톱의 자원·Node·프로필 경로만 환경변수로 선택한다. 임의의 포트나 외부 바인드 주소를 지정하는 범용 운영 설정은 구현되어 있지 않다.

## 주소와 실행 방식

| 대상               | 값과 주의점                                                                    | 근거                                                             |
| ------------------ | ------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| 개발 화면          | `http://127.0.0.1:3100`, `strictPort: true`; 충돌 시 다른 포트로 이동하지 않음 | `vite.config.ts`                                                 |
| 로컬 API·빌드 화면 | `http://127.0.0.1:3101`; IPv4 루프백에만 바인드                                | `server/index.mjs`, `desktop/server-entry.mjs`                   |
| 개발 프록시        | `/api` → `http://127.0.0.1:3101`; Vite CORS 비활성화                           | `vite.config.ts`                                                 |
| 데스크톱 화면      | `http://127.0.0.1:3101/?desktop=1`; 기존 리스너 재사용 금지                    | `desktop/src/DesktopWindow.cpp`, `desktop/src/ServerProcess.cpp` |
| 브라우저 테스트    | 3101 사용, 기존 서버 재사용 금지, worker 1개·파일 병렬화 비활성화              | `playwright.config.ts`                                           |

서버가 허용하는 Host 이름은 `127.0.0.1`, `localhost`, `[::1]`이지만 실제 리스너가 IPv6에 바인드한다는 뜻은 아니다. 허용 Origin은 이 세 이름과 3100·3101 조합으로 고정되며 `cross-site`·`same-site` Fetch Metadata 요청을 거부한다. 포트를 변경하려면 프록시·Origin·Qt 정책·테스트까지 함께 검토해야 한다. 근거는 `server/index.mjs`, `vite.config.ts`, `desktop/src/Browser.cpp`다.

## 데스크톱 환경변수

| 변수                  | 선택 규칙                                                                       | 주의점                                                                         |
| --------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `HWPX_READER_ROOT`    | 앱 자원 루트를 명시. 미지정 시 실행 파일 주변 후보를 순서대로 탐색              | `dist/`, `server/`, WASM, `desktop/server-entry.mjs`를 포함한 완전한 트리 필요 |
| `HWPX_READER_NODE`    | Node 실행 파일 명시 → 자원 루트의 `runtime/node` 또는 `runtime/node.exe` → PATH | 실행 가능한 파일인지 검사하지만 버전까지 검사하지는 않음                       |
| `HWPX_READER_PROFILE` | 프로필 루트 명시 → `QStandardPaths::AppLocalDataLocation` 아래 `web-profile`    | 최근 문서 바이트가 영속 저장됨. 내부 `storage/`와 `cache/` 사용                |
| `QT_ROOT_DIR`         | 네이티브 빌드의 첫 번째 Qt prefix 후보                                          | 런타임 자원 루트와 다른 설정                                                   |
| `CMAKE_PREFIX_PATH`   | Qt prefix 후보 목록에 추가                                                      | OS 경로 구분자와 `;`를 분리한 뒤 중복 제거                                     |

근거는 `desktop/src/RuntimeConfig.cpp`, `desktop/src/DesktopWindow.cpp`, `scripts/desktop.mjs`다. `node scripts/desktop.mjs start`와 `test`는 자식 실행 시 `HWPX_READER_ROOT`를 저장소 루트로, `HWPX_READER_NODE`를 현재 `process.execPath`로 지정하므로 셸의 같은 변수보다 우선한다.

자원 루트 자동 탐색 순서는 실행 파일 디렉터리 기준 `../Resources/app` → `resources/app` → `../lib/hwpx-reader/app` → 빌드에 포함된 `HWPX_SOURCE_ROOT`다. 각 후보에서 `desktop/server-entry.mjs` 존재를 확인하며, 선택 후 필수 자원 전체를 검사한다. 설치 후 저장소가 남아 있으면 마지막 개발용 폴백이 누락 자원을 가릴 수 있으므로 배포 검증은 별도로 수행한다. 근거는 `desktop/src/RuntimeConfig.cpp`다.

### 내부 준비 확인 값

`HWPX_READER_READY_NONCE`는 `desktop/src/ServerProcess.cpp`가 실행마다 생성해 소유 Node 자식에게만 전달하는 64자리 16진수다. `desktop/server-entry.mjs`의 stdout 발표와 비공개 health 응답이 모두 일치해야 준비 완료다. 사용자가 고정 값을 설정하거나 수동 서버 실행용으로 재사용할 변수가 아니다.

소유 프로세스 환경에서는 `NODE_OPTIONS`와 `NODE_PATH`를 제거한다. 준비 확인 HTTP는 시스템 프록시와 리다이렉트를 사용하지 않는다. 자세한 수명은 [데스크톱 수명](applications--desktop--lifecycle)을 참고한다.

## Qt 탐색 순서

`scripts/desktop.mjs`는 다음 순서로 후보를 모아 중복을 제거하고 CMake에 전달한다.

1. `QT_ROOT_DIR`
2. `CMAKE_PREFIX_PATH`
3. `qtpaths6`, `qtpaths`, `qmake6`, `qmake`가 보고하는 `QT_INSTALL_PREFIX`
4. `brew --prefix qt`
5. `Qt6Config.cmake`가 존재하는 `/opt/homebrew/opt/qt`, `/usr/local/opt/qt`

조회 명령마다 제한은 5초다. 경로를 지정했다고 필수 모듈 설치나 CPU 아키텍처 일치가 보장되지는 않는다. 실제 모듈 요구는 `desktop/CMakeLists.txt`가 검사한다.

## 제한 시간과 자원

| 경계                       | 기본값                                                      | 근거                                                                    |
| -------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| 업로드 파일                | 52,428,800바이트, 50 MiB                                    | `server/index.mjs`                                                      |
| 업로드·파싱 동시 처리      | 최대 2건                                                    | `server/index.mjs`                                                      |
| HTTP 헤더·요청             | 각각 10초·30초                                              | `server/index.mjs`                                                      |
| 파싱 worker                | 15초; `createApp({ parseTimeout })`는 코드·테스트용 주입점  | `server/index.mjs`                                                      |
| worker V8 old generation   | 192 MiB; 프로세스 전체 메모리 상한과 다름                   | `server/index.mjs`                                                      |
| WASM 선형 메모리           | 최대 536,870,912바이트, 512 MiB                             | `.cargo/config.toml`                                                    |
| 최근 파일 저장 작업        | 3초                                                         | `src/recent.ts`                                                         |
| JavaScript WebChannel 연결 | 5초                                                         | `src/desktop.ts`                                                        |
| 소유 서버 준비·뷰어 준비   | 각각 15초                                                   | `desktop/src/RuntimeConfig.h`, `desktop/src/DesktopWindow.cpp`          |
| 준비 확인 HTTP·재시도      | 요청 1초, 실패 후 75ms                                      | `desktop/src/ServerProcess.cpp`                                         |
| 네이티브 종료 대기         | stdin EOF 후 1.5초 → terminate 후 1초 → kill 후 1.5초       | `desktop/src/ServerProcess.cpp`                                         |
| Node 종료 유예             | 최대 1초                                                    | `desktop/server-entry.mjs`                                              |
| 네이티브 도구 실행         | 기본 180초, 빌드·설치 600초; 앱 실행은 제한 없음            | `scripts/desktop.mjs`                                                   |
| CTest·브라우저 서버 준비   | CTest 개별 150초·외부 실행 180초, Playwright 서버 준비 30초 | `scripts/desktop.mjs`, `desktop/CMakeLists.txt`, `playwright.config.ts` |

이 값들은 하나의 통합 요청 기한이 아니라 서로 다른 계층의 제한이다. 이미지·표·XML의 세부 예산은 [입력 보안](security)에 있다.

## 빌드 산출물과 설정의 함정

| 경로                                                            | 역할                             | 근거                                       |
| --------------------------------------------------------------- | -------------------------------- | ------------------------------------------ |
| `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm` | 서버가 읽는 릴리스 WASM          | `package.json`, `server/parser-worker.mjs` |
| `dist/`                                                         | Vite 웹 빌드; `npm start`가 제공 | `package.json`, `server/index.mjs`         |
| `desktop/build/`                                                | CMake 빌드·테스트                | `scripts/desktop.mjs`                      |
| `desktop/package/`                                              | 설치 staging                     | `scripts/desktop.mjs`                      |
| `test-results/desktop-package.png`                              | macOS 패키지 렌더 검사 스크린샷  | `desktop/README.md`                        |

`npm start`는 빌드하지 않는다. `build:desktop`·`package:desktop`은 웹·WASM 빌드를 선행하지만 `desktop`과 네이티브 도구의 직접 실행은 기존 자원을 요구한다. macOS 패키지 자원은 `HWPX Reader.app/Contents/Resources/app`, Windows는 `bin/resources/app`, Linux는 `lib/hwpx-reader/app`에 설치한다. 근거는 `package.json`, `scripts/desktop.mjs`, `desktop/CMakeLists.txt`다.

실행 순서는 [시작하기](overview--getting-started), 플랫폼별 패키징 한계는 [빌드와 배포](deployment)를 참고한다.
