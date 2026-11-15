# Qt 데스크톱

최근 기여자: KwangSeob

Qt 셸은 웹과 같은 React 화면·Node.js API·Rust-WASM 파서를 실행한다. 네이티브 계층의 목적은 별도 문서 엔진을 만드는 것이 아니라 창·파일 선택·메뉴·브라우저 프로필과 자신이 시작한 서버의 수명을 관리하는 것이다.

## 책임과 읽는 순서

| 관심사                                      | 설명                                                                    |
| ------------------------------------------- | ----------------------------------------------------------------------- |
| [시작과 종료](applications--desktop--lifecycle)                 | 실행 자원 탐색, 포트 충돌, stdout·HTTP 준비 확인, 부모 종료와 자식 정리 |
| [브라우저 정책과 브리지](applications--desktop--browser-policy) | 정확한 출처 제한, 요청·권한 차단, 최소 WebChannel 연결                  |
| [웹 뷰어](applications--web)                        | 공유 React 화면과 열기·닫기 상태                                        |
| [로컬 서버](applications--server)                   | 원시 바이트 API와 요청별 Rust-WASM worker                               |

```mermaid
flowchart LR
    Menu["네이티브 메뉴"] --> Shell["Qt 창"]
    Shell -->|열기 키 입력| UI["공유 React 뷰어"]
    UI -->|단일 파일 선택| Picker["네이티브 파일 대화상자"]
    Picker -->|브라우저 파일 입력| UI
    Shell -->|자식 실행·정리| Server["로컬 Node 서버"]
    UI -->|원시 바이트 요청| Server
    Server --> Parser["Rust-WASM 파서"]
    UI -->|최근 문서 바이트 저장| Profile["전용 브라우저 프로필"]
    UI -->|준비·종료 알림| Shell
```

문서 바이트는 브라우저의 `File`에서 `/api/extract`로 간다. 네이티브 파일 선택 훅이 내부적으로 경로를 반환하더라도 HTTP API나 WebChannel로 파일 경로를 전달해 서버가 파일을 여는 방식은 아니다.

## 디렉터리와 추상화

`desktop/src/`는 네이티브 구현, `desktop/server-entry.mjs`는 기존 HTTP 서버를 감싼 수명 관리 진입점, `src/desktop.ts`는 공유 UI의 선택적 데스크톱 연결이다. `desktop/tests/`는 실제 WebEngine을 사용하는 QtTest를 담는다. `desktop/build/`와 `desktop/package/`는 소스가 아닌 생성물이다.

### 규모와 이력

2026-11-15 기준, `desktop/src/`·`desktop/server-entry.mjs`·`src/desktop.ts`를 Qt 하위 시스템 범위로 잡으면 구현 11개·관련 테스트 2개이며 테스트/구현 파일 비는 0.18이다. 테스트는 `desktop/tests/DesktopTests.cpp`와 `tests/desktop.test.mjs`이며, 파일 비율은 실행 커버리지가 아니다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 범위는 [코드 통계](by-the-numbers)를 참고한다.

### 주요 소스 파일

| 저장소 루트 기준 경로                                          | 역할                                                                        |
| -------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `desktop/src/main.cpp`                                         | 구성 검증, 창·서버 연결, 준비 후 화면 로드, 실패 시 종료                    |
| `desktop/src/RuntimeConfig.cpp`                                | 앱 자원·Node 실행 파일·프로필 위치 탐색                                     |
| `desktop/src/ServerProcess.cpp`                                | 소유 `QProcess`, 준비 nonce, 기한과 단계적 종료                             |
| `desktop/src/Browser.h`, `desktop/src/Browser.cpp`             | `BrowserPolicy`, `RequestGuard`, `RestrictedPage`, 주입 가능한 `FilePicker` |
| `desktop/src/DesktopWindow.h`, `desktop/src/DesktopWindow.cpp` | 창·메뉴·영속 프로필·제한된 `DesktopBridge`                                  |
| `desktop/server-entry.mjs`                                     | 기존 `createApp()` 재사용, 비공개 준비 응답, 부모 stdin 감시                |
| `src/desktop.ts`                                               | 실제 Qt transport 검사, WebChannel 로드, Close 구독과 준비 알림             |
| `src/main.tsx`                                                 | 네이티브 명령이 재사용하는 파일 입력·취소·종료 처리                         |
| `desktop/CMakeLists.txt`                                       | C++17·Qt 모듈·실행 파일·QtTest 구성                                         |
| `desktop/tests/DesktopTests.cpp`                               | 네이티브 메뉴·정책·수명·재시작 저장 회귀                                    |

## 창과 공유 UI의 연결

`DesktopWindow`는 처음에 Open·Close 메뉴를 비활성화한다. `ServerProcess::ready` 이후에만 창을 표시하고 고정 주소 `http://127.0.0.1:3101/?desktop=1`을 로드한다. React가 Close 신호를 구독한 뒤 `viewerReady()`를 호출하면 시작 안내를 숨기고 메뉴를 활성화한다.

서버 준비와 화면 준비는 다른 단계다. 서버가 떠도 React가 연결되지 않으면 15초 화면 준비 기한 뒤 네이티브 오류를 표시한다. 렌더러 종료도 같은 오류 표시로 이어지며 자동 재시작하지 않는다. 자세한 실패 경로는 [시작과 종료](applications--desktop--lifecycle)에 있다.

| 사용자 동작           | 실제 경로와 결과                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 네이티브 Open 메뉴    | WebEngine에 포커스를 주고 Ctrl+O 키 누름·해제를 전달한다. React의 기존 열기 핸들러를 사용한다.                           |
| 화면 Open·Ctrl/Cmd+O  | React의 숨겨진 단일 파일 입력이 `RestrictedPage::chooseFiles()`를 거쳐 `QFileDialog`를 연다.                             |
| 파일 선택 취소        | 빈 선택을 반환한다. 기존 문서를 교체하는 열기 작업을 시작하지 않는다.                                                    |
| 네이티브 Close 메뉴   | `closeRequested` 신호가 React의 닫기를 호출한다. 열린 정보 대화상자가 있으면 무시한다. 서버와 창은 유지한다.             |
| 화면 Quit             | React 상태·진행 요청을 정리한 뒤 실제 데스크톱이면 `quit()`을 호출한다. Qt는 호출 처리가 끝나도록 큐 연결로 창을 닫는다. |
| 네이티브 Quit·창 닫기 | 페이지를 먼저 파괴하고 소유 서버를 종료한다. 최근 파일 목록은 지우지 않는다.                                             |

파일 선택은 Chromium의 사용자 활성화 요구를 우회하는 WebChannel 함수로 구현하지 않는다. 네이티브 Open은 키 입력을 사용하고, 실제 단축키 처리는 React가 소유해 중복 실행을 피한다. 파일 필터에 `.hwp`가 있어도 구형 HWP 지원을 의미하지 않는다. 실제 지원 형식은 공유 파서가 내용으로 판정한다.

## 프로필과 최근 파일

`RuntimeConfig::discover()`는 기본 프로필을 `QStandardPaths::AppLocalDataLocation` 아래 `web-profile/`로 정한다. `HWPX_READER_PROFILE`을 지정하면 별도 경로를 사용할 수 있다. 구체적인 OS별 기본 절대 경로를 코드에 고정하지 않는다.

`DesktopWindow`의 이름 있는 `QWebEngineProfile("hwpx-reader")`은 다음과 같이 구성된다.

| 항목        | 설정과 의미                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| 영속 저장소 | 프로필의 `storage/`. IndexedDB 최근 파일에 문서 바이트가 남는다.               |
| HTTP 캐시   | 프로필의 `cache/`, `DiskHttpCache`                                             |
| 쿠키        | `NoPersistentCookies`. 이 설정이 IndexedDB도 비영속으로 만들지는 않는다.       |
| 정상 종료   | 프로필을 사용하는 페이지·뷰보다 프로필을 나중에 파괴해 저장소 정리를 수행한다. |

Close·Quit은 최근 파일 삭제 명령이 아니다. 최근 5개 바이트와 직렬 저장 큐는 [열기와 최근 파일](features--open-and-recent)에서 설명한다. 민감 문서 기록을 없애려면 앱을 닫은 상태에서 해당 전용 프로필 디렉터리를 제거해야 하며, 다른 앱 데이터까지 지우지 않도록 실제 경로를 확인한다. 비정상 종료 직전의 미완료 저장까지 보장하는 것으로 해석하지 않는다.

## 실행과 검증 전제

CMake 3.21+, C++17 컴파일러, 같은 아키텍처의 Qt 6.5+ Core·Widgets·Network·WebEngineWidgets·WebChannel이 필요하다. `BUILD_TESTING`이 켜져 있으면 Qt Test도 필요하다. 웹·WASM 산출물과 Node.js 준비는 [시작하기](overview--getting-started)를 따른다.

저장소 루트에서:

```sh
npm run build:desktop
npm run desktop
```

3101 포트는 비어 있어야 한다. 실행 중인 웹 서버를 데스크톱이 재사용하거나 강제 종료하지 않는다. Qt 검색·빌드 보조 도구는 [개발 도구](how-to-contribute--tooling), staging·macOS 번들 수리·서명 및 플랫폼 검증 한계는 [빌드와 배포](deployment)를 참고한다. Windows/Linux 재배포가 검증되었다는 뜻은 아니다.

`desktop/tests/DesktopTests.cpp`에는 메뉴·선택 취소·Close와 Quit 구분·정책 차단·서버 정리·실제 문서 원문 checksum과 62개 표·별도 프로세스 재시작 후 최근 파일을 확인하는 테스트가 있다. 이는 테스트 코드의 범위 설명이며, 이 문서 작성 중 전체 테스트를 실행했다는 보고가 아니다. 실제 실행 명령과 Qt·표시 장치·산출물·포트 전제는 [테스트](how-to-contribute--testing)를 따른다.

## 변경 시작점

| 변경 목적          | 시작할 구현과 함께 볼 경계                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------ |
| 네이티브 메뉴 추가 | `desktop/src/DesktopWindow.cpp`와 `src/main.tsx`. 공유 열기·취소 경로를 우회하지 않는다.                     |
| 파일 선택 수정     | `desktop/src/Browser.cpp`의 `chooseFiles()`. 단일 선택·정확한 출처 검사·취소 동작을 유지한다.                |
| 프로필 정책 수정   | `desktop/src/RuntimeConfig.cpp`, `desktop/src/DesktopWindow.cpp`. 재시작 영속화와 민감 문서 영향을 확인한다. |
| 서버 수명 수정     | [시작과 종료](applications--desktop--lifecycle)의 stdout·HTTP 이중 확인과 소유 프로세스 정리를 함께 검토한다.                    |
| 네이티브 권한 확장 | [브라우저 정책과 브리지](applications--desktop--browser-policy) 및 [입력 보안](security)의 경계를 먼저 검토한다.        |

구현이 존재한다는 사실과 명세 승인은 별개다. `SPEC.md`의 Phase 2는 최종 작성자 승인이 남아 있으며, 데스크톱 문서 작성으로 완료 승인 상태가 바뀌지 않는다.
