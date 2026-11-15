# 테스트

검증은 Rust 단위 테스트, Node/WASM API, Chromium UI, 실제 Qt WebEngine으로 나뉜다. 합성 입력의 경계 사례와 사용자 제공 문서의 독립 전체 텍스트 digest를 함께 사용하되, 테스트 코드의 존재와 실제 실행 성공을 구분한다.

## 실행 전제와 전체 순서

저장소 루트에서 준비한다. Node.js·Rust·WASM 대상 외에 Playwright Chromium, CMake 3.21+·C++17·Qt 6.5+ Core·Widgets·Network·WebEngineWidgets·WebChannel·Test가 전체 검사에 필요하다. Python 3은 커밋된 픽스처를 다시 만들 때만 필요하다. 근거는 `README.md`, `desktop/CMakeLists.txt`다.

```sh
npm run typecheck
npm test
```

`package.json`의 `test`는 `&&`로 다음을 직렬 실행하므로 앞 단계가 실패하면 뒤 단계는 실행되지 않는다.

1. `npm run test:parser`
2. `npm run build` — release WASM과 Vite 화면
3. `npm run test:api`
4. `npm run test:browser`
5. `npm run test:desktop`

타입 검사는 이 연쇄에 없으므로 별도로 수행한다. Qt가 없으면 데스크톱 검사를 조용히 건너뛰지 않고 실패한다(`tests/desktop.test.mjs`, `scripts/desktop.mjs`).

## 계층별 검증 범위

| 소스                                                       | 검증하는 계약                                                                                           |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `parser/src/tests.rs`                                      | namespace·문자 참조·공백·제어문자, spine/번호 순서, ZIP/XML 오류·한도, 병합·중첩·희소 표                |
| `parser/src/phase2_tests.rs`                               | 글꼴·run·문단·단위 변환, 선택 서식 폴백, 이미지 형식·자원 경로·예산, 페이지 경계·원문 보존              |
| `tests/server.test.mjs`                                    | 실제 WASM ABI와 import 부재, 원시 바이트·메타데이터·표, 전체 digest, 구형 HWP 거부, HTTP 안전·용량·기한 |
| `tests/dev.test.mjs`                                       | Vite 변환·`/api` 프록시·루프백 바인딩                                                                   |
| `tests/phase2-server.test.mjs`                             | 실제 파서의 서식·이미지·페이지 나눔, 자원 초과 후 복구, Qt 브리지용 CSP                                 |
| `tests/viewer.spec.ts`                                     | 열기·드롭·취소·경합·오류 후 복구, IndexedDB 저장·실패·최근 5개, 확대·메뉴·표·전체 원문                  |
| `tests/phase2-viewer.spec.ts`                              | 검색 정규화·UTF-16 좌표·응답성·취소·강조 상한, 주입 방지, 구조 폴백·브리지 조건                         |
| `tests/phase2-integration.spec.ts`                         | 가짜 응답이 아닌 실제 파서부터 브라우저까지의 서식·이미지 디코딩·외부 요청 차단                         |
| `tests/document-layout.spec.ts`                            | 내어쓰기, 캡션·중첩 셀 경계, 1280/390 너비와 50~200% 확대                                               |
| `tests/desktop.test.mjs`, `desktop/tests/DesktopTests.cpp` | 보조 도구 검사와 필수 네이티브 빌드·QtTest·실제 렌더러 통합                                             |

브라우저 테스트에는 `page.route`로 응답이나 실패를 주입하는 사례와 실제 파서를 호출하는 사례가 모두 있다. UI 테스트만 통과했다고 파서 통합까지 검증했다고 판단하지 않는다.

## 개별 실행과 포트

```sh
npm run test:parser
npm run build
npm run test:api
npm run test:browser
npm run test:desktop
```

개별 API·브라우저 검사 전에는 `npm run build`가 필요하다. 데스크톱 검사도 기존 `dist/index.html`과 `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm`이 필요하며 보조 도구가 이 둘을 확인한다.

`playwright.config.ts`는 Chromium 화면을 1280×900으로 설정하고 `workers: 1`, `fullyParallel: false`를 사용한다. 자체 `npm start` 서버를 3101에서 띄우며 `reuseExistingServer: false`이므로 기존 서버를 미리 종료해야 한다. 실패 trace는 `retain-on-failure`다.

API 검사 대부분은 임의 포트를 쓰지만 `tests/dev.test.mjs`는 3100·3101을 사용한다. 브라우저·데스크톱·개발 서버·패키지 검사를 서로 병렬 실행하지 않는다. QtTest도 `desktop/CMakeLists.txt`에서 `RUN_SERIAL TRUE`, 150초 제한으로 등록된다.

범위를 좁힌 재현 예:

```sh
cargo test --manifest-path parser/Cargo.toml numeric_fallback_is_not_lexicographic
npx playwright test tests/document-layout.spec.ts
```

이미 네이티브 빌드와 환경 준비가 된 경우 반복 수명 검사는 다음과 같다(`desktop/README.md`).

```sh
ctest --test-dir desktop/build -C Release --output-on-failure --repeat until-fail:3
```

Linux는 실제 디스플레이나 Xvfb를 권장하며 `scripts/desktop.mjs`는 디스플레이 변수가 없을 때 `offscreen`을 기본값으로 사용한다. 그래픽·WebEngine sandbox 요구는 남는다. sandbox를 전역 비활성화해서 실패를 숨기지 않는다.

## 픽스처와 독립 전체 원문 기준

`samples/SOURCES.md`와 `scripts/make-fixtures.py`에 따르면 `samples/`는 Python 표준 라이브러리로 만든 합성 자료다. `samples/password.hwpx`는 실제 암호화 문서가 아니라 ZIP 암호화 플래그 사례이고, `samples/legacy.hwp`는 OLE 시그니처만 담는다. 실제 구형 HWP 거부는 별도로 `test-data/` 입력을 검사한다.

재생성은 추적 픽스처를 덮어쓰는 작업이므로 변경 내용을 검토한다.

```sh
python3 scripts/make-fixtures.py
python3 scripts/make-fixtures.py --tables-only
python3 scripts/make-fixtures.py --phase2-only
```

전체 실행은 표·Phase 2·기본 합성 자료와 `tests/real-document.json`을 만든다. 선택 옵션 두 개는 해당 합성 자료만 다시 만들며 digest는 갱신하지 않는다. 독립 추출기는 Rust 구현을 호출하지 않고 `xml.etree.ElementTree`로 문서 순서·텍스트·제어문자를 추출한다. 정렬된 `test-data/*.hwpx` 중 첫 문서만 기준으로 삼으므로 모든 실제 파일을 자동 검증하는 corpus 도구는 아니다.

`tests/real-document.json`에는 파일명·section 수·UTF-8 바이트 수·SHA-256만 저장하며 본문을 복제하지 않는다. `tests/server.test.mjs`, `tests/viewer.spec.ts`, `desktop/tests/DesktopTests.cpp`는 길이·digest로 전체 바이트와 순서의 회귀를 검증한다. 브라우저·Qt 검사는 실제 문서의 표 62개도 확인한다. Rust의 실제 문서 테스트는 메타데이터·길이·일부 내용 검사이므로 독립 digest 검사와 구분한다.

실제 자료의 출처와 재배포 권한은 확인되지 않았다(`samples/SOURCES.md`). 실패 보고에 문서 본문·이미지를 복사하지 않고, trace·스크린샷도 공유 전에 내용을 검토한다.

## 결과를 기록하는 방법

검사 명령, 종료 상태, 사용한 환경, 실행하지 못한 검사를 따로 적는 것을 권장한다. 이 페이지는 검사 절차와 소스의 보장 범위를 설명할 뿐 제품 전체 테스트의 새 성공 기록은 아니다. 오류별 진단은 [문제 해결](how-to-contribute--debugging), 변경 절차는 [개발 절차](how-to-contribute--development-workflow)를 참고한다.
