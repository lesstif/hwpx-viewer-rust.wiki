# 빌드와 배포

웹 모드는 빌드된 자산과 Rust-WASM을 로컬 Node 서버로 실행하며, 데스크톱은 여기에 Qt 셸과 런타임 자원을 묶는다. 현재 패키징 명령은 배포 준비 디렉터리인 staging을 만들 뿐 설치 프로그램·배포용 서명·공증·플랫폼별 재배포 검증을 완료하지 않는다.

## 실행 전제와 웹 배치

Node.js 22.12+ 또는 24+, npm, stable Rust와 `wasm32-unknown-unknown` 대상이 필요하다. Qt 모드에는 CMake 3.21+, C++17과 같은 아키텍처의 Qt 6.5+ Core·Widgets·Network·WebEngineWidgets·WebChannel·Test가 추가된다. 환경 설치와 초기 실행은 [시작하기](overview--getting-started)를 참고한다.

다음 명령은 저장소 루트에서 실행하는 절차다.

```sh
npm ci
npm run build
npm start
```

`npm run build`는 Cargo의 release WASM 빌드 뒤 Vite 빌드를 수행한다. `npm start`는 빌드를 다시 하지 않고 `server/index.mjs`를 실행해 `http://127.0.0.1:3101`에서 화면과 API를 제공한다.

| 저장소 루트 기준 경로                                           | 실행 시 필요성                                    |
| --------------------------------------------------------------- | ------------------------------------------------- |
| `dist/`                                                         | Vite가 만든 HTML·스크립트·스타일                  |
| `server/index.mjs`, `server/parser-worker.mjs`                  | Node HTTP와 WASM 호스트                           |
| `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm` | 요청별 worker가 읽는 파서                         |
| `package.json`                                                  | 저장소에서 ESM·npm 명령을 사용하는 실행 진입 정보 |

웹 서버는 외부 서비스 배포가 아니라 루프백 실행을 전제로 한다. 기본 3100 개발 서버와 3101 API, 고정 Origin 정책을 그대로 둔 채 프록시·도메인·바인딩만 바꾸어도 동작·안전성이 유지된다고 가정하지 않는다. 개발 서버는 `npm run dev`이며 배포 산출물이 아니다. 포트·환경 설정은 [구성](reference--configuration), 외부 노출의 한계는 [입력 보안](security)에 있다.

## Qt 빌드·실행·시험

`scripts/desktop.mjs`는 셸을 끼우지 않고 명령과 인수를 나누어 실행한다. Qt는 `QT_ROOT_DIR`, `CMAKE_PREFIX_PATH`, Qt 조회 도구, Homebrew 후보에서 탐색하며 Node는 helper 자신의 `process.execPath`를 CMake에 전달한다.

| 모드          | 명령                               | 동작                                                            |
| ------------- | ---------------------------------- | --------------------------------------------------------------- |
| 네이티브 빌드 | `node scripts/desktop.mjs build`   | `desktop/build/`에 Release 구성·빌드. `BUILD_TESTING=ON`        |
| 네이티브 시험 | `node scripts/desktop.mjs test`    | 웹/WASM 존재 확인 → 빌드 → CTest의 실제 QtTest/WebEngine 검사   |
| 실행          | `node scripts/desktop.mjs start`   | 웹/WASM 존재 확인 → 빌드 → 앱을 전경에서 실행                   |
| 패키징        | `node scripts/desktop.mjs package` | 웹/WASM 존재 확인 → 빌드 → CMake 설치·Qt 배포 → 플랫폼별 후처리 |

통합 npm 명령은 다음과 같다.

```sh
npm run build:desktop
npm run desktop
npm run package:desktop
```

`build:desktop`과 `package:desktop`은 웹/WASM 빌드를 먼저 수행하지만 `desktop`은 기존 웹/WASM 산출물이 있어야 한다. 테스트는 [테스트](how-to-contribute--testing)의 순서와 전제를 따른다. 3101을 쓰는 브라우저·Qt·패키지 시험은 병렬 실행하지 않는다. Qt가 없으면 시험을 조용히 생략하지 않고 실패한다.

포트가 점유되면 Qt는 기존 서버를 재사용하거나 종료하지 않는다. 패키지의 실행 자원 탐색·소유 Node·준비 확인·종료는 [데스크톱 시작과 종료](applications--desktop--lifecycle)에 있다.

## 배포 준비 디렉터리

패키징은 `cmake --install`과 Qt의 생성된 배포 스크립트를 실행한다. Qt가 지원하는 플랫폼에서는 `macdeployqt`·`windeployqt` 등이 사용되지만, CMake의 `NO_UNSUPPORTED_PLATFORM_ERROR`는 모든 플랫폼의 완전한 의존성 배포를 보장하는 옵션이 아니다.

| 플랫폼  | 저장소 루트 기준 자원 위치                                |
| ------- | --------------------------------------------------------- |
| macOS   | `desktop/package/HWPX Reader.app/Contents/Resources/app/` |
| Windows | `desktop/package/bin/resources/app/`                      |
| Linux   | `desktop/package/lib/hwpx-reader/app/`                    |

자원 루트에는 다음 배치를 유지한다.

```text
dist/
server/
desktop/server-entry.mjs
parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm
runtime/node
```

Windows의 Node 이름은 `runtime/node.exe`다. CMake가 Node를 복사하려면 `HWPX_NODE_EXECUTABLE`이 필요하며 helper는 현재 Node 실행 파일을 지정한다. 수동 CMake 빌드에서는 이 옵션을 생략할 수 있으므로 Node가 자동으로 묶인다고 가정하지 않는다.

helper는 설치 도구의 종료 코드뿐 아니라 출력 중 `ERROR:`·`CMake Error`도 확인하고 빈 staging을 거부한다. 마지막 `Desktop package staged in ...`은 해당 명령의 완료 안내이지 깨끗한 기기·라이선스·배포 서명 검증서가 아니다.

## macOS 경로·서명 수리

Qt 배포 결과의 공유 프레임워크에 주 실행 파일 기준 경로가 남으면 중첩된 `QtWebEngineProcess`에서 라이브러리를 찾지 못할 수 있다. `scripts/macos-bundle.mjs`는 번들 안의 Mach-O를 순회해 다음을 수행한다.

1. `otool -D`, `otool -L`, `otool -l`로 라이브러리 식별자·의존성·rpath를 읽는다.
2. 번들의 `Contents/Frameworks`에 대상이 존재하는지 확인하고 Qt 프레임워크·비시스템 dylib 참조를 `@rpath/...`로 바꾼다.
3. 각 로더 위치에서 Frameworks로 가는 `@loader_path` rpath를 사용하고 다른 rpath를 제거한다.
4. `install_name_tool`로 바뀐 바이너리의 로컬 ad-hoc 서명을 `codesign --sign -`로 갱신한다. 기존 식별자·entitlements·flags·runtime 메타데이터를 보존하고 `--verify --deep --strict`를 실행한다.

이는 **로컬 staging의 링크·서명 수리**다. 누락된 외부 라이브러리를 자동 수집하는 도구도, Developer ID 배포 서명이나 공증 절차도 아니다. 배포용으로는 중첩 프레임워크·WebEngine helper·Node·앱의 서명 순서와 필요한 hardened-runtime 권한을 별도로 설계·검증해야 한다.

## 실제 macOS 패키지 시험의 범위

macOS 패키징은 수리 뒤 `scripts/desktop-package-test.mjs`의 실제 패키지 시험까지 호출한다.

- 3101이 비었는지 확인하고 임시 프로필을 만든다.
- 저장소 밖 임시 디렉터리에서 staging 앱을 실행한다. `PATH`를 `/usr/bin:/bin`으로 제한하고 개발 자원·Node·여러 Qt·DYLD·샌드박스 우회 변수를 제거한다.
- **해당 시험에서만** 루프백 원격 디버깅 포트를 열고 실제 Qt 렌더러에 연결한다. 제품의 상시 진단 포트가 아니다.
- 스타일이 적용된 빈 화면을 확인하고 `test-results/desktop-package.png`를 기록한다.
- 합성 `samples/sample1.hwpx`를 실제 React 파일 입력·업로드 경로로 열어 텍스트 표시를 확인한다.
- 화면 Quit의 정상 종료와 3101 반환을 확인하고 임시 프로필을 정리한다.

실패하면 최근 32,768바이트의 자식 stdout·stderr를 포함해 진단한다. 이 스크립트가 존재한다는 사실과 현재 산출물이 통과했다는 사실은 다르다. 이번 문서 작업에서 패키징이나 이 시험을 실행하지 않았다.

또한 개발 환경변수를 일부 제거해 실행해도 빌드 기기에 설치된 라이브러리의 영향을 모두 제거하지는 못한다. 이 시험은 깨끗한 기기 검증을 대체하지 않는다.

## 실제 배포 전 별도 확인

| 확인 영역     | 남은 운영 책임                                                                                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node 런타임   | 복사된 Node가 재배포 가능하고 아키텍처가 맞는지 확인한다. Homebrew Node 등은 번들 밖 라이브러리에 의존할 수 있다.                                                             |
| 동적 의존성   | `otool -L`·`dumpbin /DEPENDENTS`·`ldd` 등 해당 플랫폼 도구로 Node·Qt·helper의 외부 의존성을 조사하고 필요한 런타임을 포함한다.                                                |
| Qt 자원       | `QtWebEngineProcess`, Chromium 자원·locales, 프레임워크·플러그인, WASM과 정적 자산의 누락을 확인한다.                                                                         |
| 깨끗한 기기   | 개발용 Homebrew·Qt·Node가 없는 대상 OS·아키텍처에서 시작·문서 열기·종료·재실행을 검증한다.                                                                                    |
| macOS 배포    | 적절한 배포 서명, 필요 권한, 공증·staple 요구를 별도로 충족한다.                                                                                                              |
| Windows·Linux | Windows의 MSVC 런타임·서명·설치 방식, Linux의 배포판·Qt 버전·실행기·패키지 구성을 각각 검증한다. macOS 동작으로 대체하지 않는다.                                              |
| 라이선스      | 선택한 Qt 상용 또는 LGPL/GPL 조건, Qt WebEngine·Chromium·Node와 제3자 고지, Rust/npm 의존성의 의무를 검토한다. 필요한 소스·재링크 수단·고지·코덱/특허 조건을 별도로 판단한다. |

현재 명령은 installer를 만들지 않으며 배포 권리·라이선스 충족을 확정하지 않는다. 특히 `test-data/` 실제 문서를 공개 재배포할 권리를 부여하지 않는다. 의존성 범위는 [의존성](reference--dependencies)에 있다.

## 주요 소스와 검증 상태

| 저장소 루트 기준 경로                    | 역할                                                 |
| ---------------------------------------- | ---------------------------------------------------- |
| `package.json`, `scripts/desktop.mjs`    | 웹·Qt 명령 연결, Qt 탐색, 설치·후처리                |
| `desktop/CMakeLists.txt`                 | 네이티브 대상·테스트·플랫폼별 자원·Node 설치·Qt 배포 |
| `scripts/macos-bundle.mjs`               | Mach-O 의존성·rpath·로컬 ad-hoc 서명 수리            |
| `scripts/desktop-package-test.mjs`       | 실제 staging 앱의 렌더·열기·Quit 시험                |
| `desktop/README.md`                      | 플랫폼 전제와 배포·라이선스 주의                     |
| `desktop/src/RuntimeConfig.cpp`          | 배포 자원·Node·프로필 탐색                           |
| `server/index.mjs`, `.cargo/config.toml` | 로컬 HTTP 실행과 WASM 메모리 빌드 옵션               |

이 위키 작업에서 확인된 제품 명령 성공은 별도 실행한 `npm run typecheck`의 종료 코드 0뿐이다. 전체 제품 테스트·플랫폼 배포 검증은 실행하지 않았으며, `SPEC.md`의 Phase 2 최종 작성자 승인도 대기 상태다. 변경별 검사와 도구의 상세 사용법은 [테스트](how-to-contribute--testing), [개발 도구](how-to-contribute--tooling)를 참고한다.
