# 의존성과 도구

직접 의존성은 npm 실행용 2개·개발용 8개와 Cargo 2개다. 선언 범위와 잠금 파일의 해석 결과를 구분하며, Qt와 시스템 도구는 이 개수에 포함하지 않는다.

## npm 직접 의존성

`package.json`은 비공개 단일 ESM 앱이며 npm workspace를 선언하지 않는다. 다음 고정 버전은 `package-lock.json`의 lockfileVersion 3에 기록된 값으로, 현재 `node_modules` 설치 상태나 최신 배포 버전을 뜻하지 않는다.

| 구분 | 패키지                 | 선언 범위 | 잠금 버전 | 역할                  |
| ---- | ---------------------- | --------- | --------- | --------------------- |
| 실행 | `react`                | `^19.2.0` | `19.3.1`  | UI 컴포넌트·상태      |
| 실행 | `react-dom`            | `^19.2.0` | `19.3.1`  | 브라우저 렌더링       |
| 개발 | `@playwright/test`     | `^1.56.0` | `1.65.0`  | Chromium 수용 테스트  |
| 개발 | `@types/node`          | `^24.0.0` | `24.19.2` | Node 타입             |
| 개발 | `@types/react`         | `^19.2.0` | `19.3.0`  | React 타입            |
| 개발 | `@types/react-dom`     | `^19.2.0` | `19.3.0`  | DOM 렌더러 타입       |
| 개발 | `@vitejs/plugin-react` | `^5.1.0`  | `5.2.0`   | Vite React 변환       |
| 개발 | `prettier`             | `^3.9.10` | `3.9.10`  | 형식 도구             |
| 개발 | `typescript`           | `^5.9.0`  | `5.9.3`   | 타입 검사·컴파일 도구 |
| 개발 | `vite`                 | `^7.2.0`  | `7.3.7`   | 개발 서버·웹 번들     |

개수는 각각 manifest의 직접 항목 수이며 전이 의존성을 더한 전체 패키지 수가 아니다. 범위는 호환 업데이트를 허용하고 잠금 파일은 현재 선택을 기록한다. 재현 설치에는 [시작하기](overview--getting-started)의 `npm ci`를 사용한다. Prettier가 선언되어 있지만 별도 lint·format npm 스크립트는 없다. 근거는 `package.json`, `package-lock.json`이다.

## Cargo 직접 의존성

`parser/Cargo.toml`의 `hwpx-parser`는 Rust 2021 edition이며 `cdylib`와 `rlib`를 만든다. 아래 외부 crate는 **2개**이고 별도 개발 의존성 선언은 없다.

| crate       | 선언     | `parser/Cargo.lock` 버전 | 용도·제약                                                      |
| ----------- | -------- | ------------------------ | -------------------------------------------------------------- |
| `quick-xml` | `"0.38"` | `0.38.4`                 | 범용 XML 파싱                                                  |
| `zip`       | `"2.4"`  | `2.6.1`                  | ZIP 읽기; `default-features = false`, `features = ["deflate"]` |

Cargo의 `"2.4"`는 정확히 `2.4.0`에 고정한 선언이 아니므로 잠금 버전 `2.6.1`과 모순되지 않는다. 잠금 파일의 전이 crate는 직접 의존성 2개에 합산하지 않는다. 릴리스는 `lto = true`, `opt-level = "s"`, `panic = "abort"`를 사용한다. 근거는 `parser/Cargo.toml`, `parser/Cargo.lock`이다.

`SPEC.md`는 ZIP·zlib/inflate·범용 XML 파서만 문서 파싱 라이브러리로 허용한다. React·Node·Qt는 앱 인프라이며 기존 HWP/HWPX 전용 파서를 추가해 이 제약을 우회하지 않는다. 처리 흐름은 [Rust 파서](packages--parser)에 있다.

## 네이티브 모듈과 도구 체인

| 구성        | 요구·사용 방식                                                                                 | 근거                                                     |
| ----------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Node.js·npm | 프로젝트 안내는 Node.js 22.12+ 또는 24+. Vite·React 플러그인의 잠금 엔진 범위는 `^20.19.0      |                                                          | >=22.12.0`; 프로젝트 안내보다 낮은 버전을 권장하지 않음 | `README.md`, `package-lock.json` |
| Rust·Cargo  | stable 및 `wasm32-unknown-unknown`; edition 2021은 특정 rustc 버전 고정과 다름                 | `README.md`, `package.json`, `parser/Cargo.toml`         |
| CMake·C++   | CMake 3.21+, C++17, Qt와 맞는 아키텍처·플랫폼 컴파일러                                         | `desktop/CMakeLists.txt`, `desktop/README.md`            |
| Qt          | 6.5+ 필수 실행 모듈 **5개**: Core·Widgets·Network·WebEngineWidgets·WebChannel                  | `desktop/CMakeLists.txt`                                 |
| Qt 테스트   | `BUILD_TESTING` 사용 시 Test 추가, 총 **6개** 직접 요구 모듈. npm 보조 도구는 테스트 빌드를 켬 | `desktop/CMakeLists.txt`, `scripts/desktop.mjs`          |
| Chromium    | 웹 테스트는 별도 Playwright Chromium 설치; Qt WebEngine 런타임과 다른 배포물                   | `README.md`, `playwright.config.ts`, `desktop/README.md` |
| Python 3    | 합성 픽스처를 재생성할 때만 필요                                                               | `README.md`, `scripts/make-fixtures.py`                  |

데스크톱 Node 자식은 런타임 실행에 필요하다. 패키징 보조 도구는 현재 `process.execPath`를 복사하지만, 해당 Node의 동적 라이브러리까지 자동으로 자급 가능한 배포물이 된다는 뜻은 아니다. Qt 탐색은 [실행 구성](reference--configuration), 배포 전 점검은 [빌드와 배포](deployment)에 있다.

## 외부 서비스와 라이선스 경계

제품 실행은 로컬 UI·루프백 API·WASM·Qt 프로필을 사용하며 외부 서비스 계정·API 키·데이터베이스 서비스가 필요하지 않다. 문서의 외부 이미지·폰트도 가져오지 않는다. 이는 npm·Cargo·브라우저 바이너리 설치 때 다운로드가 없다는 뜻은 아니다. 근거는 `README.md`, `server/index.mjs`, `desktop/src/Browser.cpp`, `src/images.ts`다.

이번 문서 작업은 레지스트리 최신 버전 확인, 취약점 감사, 설치 트리 대조를 수행하지 않았다. 따라서 패키지를 구버전·취약으로 판정하지 않는다. `private: true`나 잠금 파일만으로 프로젝트·의존성·실제 문서의 재배포 권한을 판단할 수도 없다.

배포자는 선택한 Qt 라이선스, Chromium·Qt WebEngine·Node 및 npm·Rust 전이 의존성의 고지와 의무를 별도 검토해야 한다. `test-data/` 문서의 공개 라이선스도 가정하지 않는다. 구체적 주의사항의 근거는 `desktop/README.md`이며 이는 법적 적합성 확인을 대신하지 않는다.
