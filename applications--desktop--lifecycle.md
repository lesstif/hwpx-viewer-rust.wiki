# 시작과 종료

최근 기여자: KwangSeob

데스크톱은 자신이 실행한 Node 자식이 준비되었는지 확인한 뒤 화면을 연다. 포트 점유·시작 실패·부모 종료를 처리하되 다른 프로세스를 재사용하거나 종료하지 않는 것이 이 계층의 목적이다.

## 소유권을 나누는 추상화

`RuntimeConfig`는 실행 자원의 위치를 결정하고, `ServerProcess`는 단일 `QProcess`와 준비 확인용 네트워크 요청·타이머를 소유한다. `desktop/server-entry.mjs`는 기존 서버의 요청 처리를 재사용하면서 준비 응답과 부모 감시만 추가한다. `DesktopWindow`는 서버보다 페이지를 먼저 정리할 책임이 있다.

### 규모와 이력

2026-11-15 기준, `desktop/src/`·`desktop/server-entry.mjs`·`src/desktop.ts`를 Qt 하위 시스템 범위로 잡으면 구현 11개·관련 테스트 2개이며 테스트/구현 파일 비는 0.18이다. 테스트는 `desktop/tests/DesktopTests.cpp`와 `tests/desktop.test.mjs`이며, 파일 비율은 실행 커버리지가 아니다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 범위는 [코드 통계](by-the-numbers)를 참고한다.

### 주요 소스 파일

| 저장소 루트 기준 경로                                          | 수명 관련 역할                                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------------- |
| `desktop/src/RuntimeConfig.h`, `desktop/src/RuntimeConfig.cpp` | 자원·Node·프로필 탐색, 기본 시작 기한 15,000ms, 필수 파일 확인      |
| `desktop/src/ServerProcess.h`, `desktop/src/ServerProcess.cpp` | 포트 사전 검사, 실행별 nonce, stdout 해석·HTTP 확인, 소유 자식 종료 |
| `desktop/server-entry.mjs`                                     | 3101 바인딩, 준비 응답, stdin EOF·신호 기반 종료                    |
| `desktop/src/main.cpp`                                         | 서버 준비·실패와 창·앱 종료 연결                                    |
| `desktop/src/DesktopWindow.cpp`                                | 화면 준비 기한, 렌더러 오류, 페이지 우선 종료                       |
| `src/desktop.ts`                                               | 화면 연결 완료 알림과 5초 브리지 초기화 기한                        |
| `desktop/tests/DesktopTests.cpp`                               | 포트 충돌·실패·부모 사망·정상 종료 회귀                             |

## 실행 자원 결정

`RuntimeConfig::discover()`는 다음 순서로 값을 구성한다.

| 값      | 선택 순서                                                                                                                                                                                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 앱 루트 | `HWPX_READER_ROOT`, 아니면 실행 파일 위치 기준 `../Resources/app` → `resources/app` → `../lib/hwpx-reader/app` → 컴파일된 `HWPX_SOURCE_ROOT` 중 `desktop/server-entry.mjs`가 있는 첫 경로 |
| Node    | `HWPX_READER_NODE`, 아니면 앱 루트의 `runtime/node` 또는 `runtime/node.exe`, 없으면 `PATH`의 실행 파일                                                                                    |
| 진입점  | 앱 루트의 `desktop/server-entry.mjs`                                                                                                                                                      |
| 프로필  | `HWPX_READER_PROFILE`, 아니면 앱 로컬 데이터 아래 `web-profile/`                                                                                                                          |

`validationError()`는 Node 실행 가능 여부와 다음 파일의 존재를 확인한다.

```text
desktop/server-entry.mjs
server/index.mjs
server/parser-worker.mjs
dist/index.html
parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm
```

이는 전체 번들 무결성·Node 버전·모든 동적 라이브러리 검증이 아니다. 검증에 실패하면 `desktop/src/main.cpp`가 오류 대화상자를 표시하고 종료 코드 1로 끝낸다. 구성 변수는 [구성](reference--configuration), 패키지 자원 배치는 [빌드와 배포](deployment)에 있다.

## 서버 준비 절차

```mermaid
flowchart TD
    Config["실행 자원 검사"] --> Port["3101 포트 사전 바인딩"]
    Port --> Child["소유 Node 자식 실행"]
    Child --> Announce["표준 출력의 준비 값 확인"]
    Announce --> Health["네이티브 HTTP 준비 값 확인"]
    Health --> Ready["서버 준비 신호"]
    Ready --> Page["고정 주소로 화면 로드"]
    Page --> React["React 연결 후 메뉴 활성화"]
    Port -->|점유| Fail["실패·소유 자원 정리"]
    Child -->|오류·종료| Fail
    Health -->|시작 기한 초과| Fail
```

1. `desktop/src/main.cpp`는 이벤트 루프 시작 뒤 `ServerProcess::start()`를 호출한다. 동기적인 포트 충돌도 연결된 실패 처리로 전달된다.
2. `QTcpServer`로 로컬 3101 바인딩을 시도하고 즉시 닫는다. 이미 점유되어 있으면 기존 리스너에 접속하지 않고 실패한다. 검사와 실제 실행 사이의 경합은 Node의 별도 바인딩 실패로 처리하며, 기존 서버를 대신 사용하지 않는다.
3. 시스템 난수로 64자리 16진수 nonce를 만든다. 자식 환경에서 `NODE_OPTIONS`·`NODE_PATH`를 제거하고 `HWPX_READER_ROOT`·`HWPX_READER_READY_NONCE`를 넣는다. nonce는 명령행 인수나 파일로 전달하지 않는다.
4. 셸이나 분리 프로세스가 아닌 읽기·쓰기 가능한 `QProcess`로 Node를 실행한다. 작업 디렉터리는 앱 루트다. 기본 서버 시작 기한은 15초다.
5. 진입점이 `127.0.0.1:3101`에 바인딩한 뒤 줄 단위 JSON `{ "type": "hwpx-desktop-ready", "nonce": "…" }`을 stdout으로 보낸다. Qt는 실행별 nonce가 일치한 공지를 받아야 HTTP 확인을 시작한다.
6. 네이티브 `QNetworkAccessManager`가 `GET http://127.0.0.1:3101/__desktop_health`에 `X-HWPX-Desktop-Ready`를 보낸다. 프록시를 사용하지 않고 리다이렉트를 따라가지 않으며 요청 전송 기한은 1초다.
7. HTTP 200·네트워크 오류 없음·JSON nonce 일치·자식 실행 중 조건을 모두 만족하면 `ready()`를 한 번 내보낸다. 확인 실패는 75ms 뒤 재시도하되 전체 시작 기한을 넘을 수 없다.

### 준비 nonce의 의미

진입점은 앱 루트와 64자리 소문자 16진수 nonce가 없으면 시작하지 않는다. 비공개 준비 응답은 정확한 `/__desktop_health` 경로·GET·`Host: 127.0.0.1:3101`·일치하는 준비 헤더·Origin 헤더 없음 조건에만 제공한다. 조건이 다르면 기존 HTTP 요청 처리로 넘어간다.

이 값은 **소유 자식과 포트의 준비 상태를 연결하는 실행별 확인 값**이다. 일반 `/api/extract` 인증, 사용자 인증, 악성 로컬 프로세스에 대한 별도 보안 경계를 제공하는 토큰이 아니다. stdout 공지만 받거나 포트가 열렸다는 이유만으로 준비를 인정하지 않는다. HTTP 입력 방어는 별도로 [로컬 서버](applications--server)와 [입력 보안](security)에 있다.

## 서버 준비와 화면 준비는 별개

서버 `ready()` 뒤에야 창을 표시하고 `http://127.0.0.1:3101/?desktop=1`을 로드한다. `DesktopWindow::loadViewer()`는 별도의 15초 타이머를 시작한다. `src/desktop.ts`의 브리지 초기화 자체는 5초 안에 성공하지 못하면 `null`로 끝난다.

React가 Close 구독을 연결하고 `viewerReady()`를 호출해야 메뉴가 활성화된다. 화면 준비 기한 초과나 `renderProcessTerminated`는 뷰를 숨기고 네이티브 오류 안내를 표시한다. 이 경로는 서버를 자동 재시작하거나 즉시 종료하는 경로가 아니며 사용자는 네이티브 Quit·창 닫기로 종료할 수 있다.

반면 소유 Node의 실행 오류·예상 밖 종료·서버 준비 기한 초과는 `ServerProcess::fail()`로 간다. 소유 자원을 정리한 뒤 `failed()`를 내보내고 `desktop/src/main.cpp`는 오류 대화상자·창 닫기·종료 코드 1로 처리한다. 준비 stdout 버퍼는 16,384바이트 초과 시 실패하고, 진단용 stderr는 마지막 4,096바이트로 제한한다.

## 정상·비정상 종료

### 정상 창 닫기

1. `DesktopWindow::closeEvent()`가 중복 처리를 막고 화면 타이머와 메뉴를 중지한다.
2. 페이지 로드를 멈추고 WebChannel을 분리한 뒤 페이지를 파괴한다. 렌더러 정리가 진행 중 fetch와 문서 자원을 해제하는 경로다.
3. `closing()` 신호가 `ServerProcess::stop()`을 호출한다. 페이지 정리보다 먼저 Node를 내리지 않는다.
4. 자식 stdin 쓰기 채널을 닫아 EOF를 전달한다. 1,500ms 안에 종료하지 않으면 해당 `QProcess`에 `terminate()`, 다시 1,000ms 뒤에도 남으면 `kill()`을 호출하고 최대 1,500ms 더 기다린다.
5. 창 소멸자는 중앙 뷰를 먼저, 영속 프로필을 나중에 파괴한다. 페이지보다 프로필이 먼저 사라지지 않게 한다.

`aboutToQuit`과 `ServerProcess` 소멸자도 `stop()`을 호출한다. `stopping_` 플래그로 반복 호출은 같은 종료 작업을 다시 시작하지 않는다. 대기 중 준비 요청과 재시도 타이머도 정리한다.

### Node 진입점과 부모 사망

`desktop/server-entry.mjs`는 부모와 연결된 stdin을 읽기 상태로 유지하고 EOF·오류·SIGTERM·SIGINT에서 같은 종료 함수를 호출한다. `server.close()`와 `closeAllConnections()`를 요청하고, 1초짜리 종료 타이머를 둔다. 비정상 네이티브 부모 사망으로 파이프가 닫혀도 이 경로가 서버를 내린다.

파서 worker는 Node 내부 worker thread다. 별도 분리 서버나 프로세스 그룹을 찾아 정리하지 않는다. 정상 종료의 단계적 신호도 포트 소유자를 검색하거나 이름으로 프로세스를 종료하는 방식이 아니라 Qt가 소유한 단일 자식만 대상으로 한다.

문서 Close는 이 서버 종료 경로를 실행하지 않는다. 화면 상태·이전 열기 요청을 정리하면서 창·서버·최근 파일을 유지한다. 동작 구분은 [Qt 데스크톱](applications--desktop)과 [열기와 최근 파일](features--open-and-recent)을 참고한다.

## 변경 시작점과 검증 근거

| 변경 지점      | 함께 유지할 조건·관련 테스트                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------ |
| 준비 확인 변경 | stdout과 HTTP의 nonce 일치, 정확한 출처, 기한, 자식 생존 확인. `ownedReadinessAndShutdown`                         |
| 포트 처리 변경 | 기존 리스너를 재사용·종료하지 않음. `portConflictNeverReusesOrStopsListener`                                       |
| 오류·종료 변경 | 실행 실패·정지한 자식·비정상 종료에서도 소유 자식 정리. `failedStartAndTimeoutCleanUp`                             |
| 부모 수명 변경 | 부모를 강제 종료한 뒤 포트가 다시 비는지 확인. `abnormalParentDeathStopsOnlyOwnedServer`                           |
| 화면 시작 변경 | 서버 준비와 화면 연결을 혼동하지 않음. `rendererFailureShowsNativeError`, `nativeChooserViewerRestrictionsAndQuit` |

위 이름은 `desktop/tests/DesktopTests.cpp`의 테스트 함수다. 이 문서 작성에서는 소스를 읽어 경로와 기대를 확인했으며 실행 성공을 주장하지 않는다. Qt·웹/WASM 산출물·3101 포트 등 실행 전제와 명령은 [테스트](how-to-contribute--testing)에 있다.
