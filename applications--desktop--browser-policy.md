# 브라우저 정책

최근 기여자: KwangSeob

Qt WebEngine은 임의 사이트를 탐색하는 브라우저가 아니라 고정 루프백 앱을 표시하는 컨테이너다. 요청 허용 목록·페이지 권한·작은 WebChannel 표면을 함께 제한해 문서 열기가 네이티브 파일·명령 실행 권한으로 확대되지 않게 한다.

## 정책 계층

`BrowserPolicy`는 URL·리소스 유형의 순수 판정, `RequestGuard`는 프로필 수준 요청 차단, `RestrictedPage`는 탐색·파일 선택·권한 처리를 담당한다. `DesktopWindow`는 프로필·다운로드·채널을 구성하고 `src/desktop.ts`는 공유 React에 필요한 연결만 사용한다.

### 규모와 이력

2026-11-15 기준, `desktop/src/`·`desktop/server-entry.mjs`·`src/desktop.ts`를 Qt 하위 시스템 범위로 잡으면 구현 11개·관련 테스트 2개이며 테스트/구현 파일 비는 0.18이다. 테스트는 `desktop/tests/DesktopTests.cpp`와 `tests/desktop.test.mjs`이며, 파일 비율은 실행 커버리지가 아니다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 범위는 [코드 통계](by-the-numbers)를 참고한다.

### 주요 소스 파일

| 저장소 루트 기준 경로                              | 역할                                                     |
| -------------------------------------------------- | -------------------------------------------------------- |
| `desktop/src/Browser.h`, `desktop/src/Browser.cpp` | 출처·요청 판정, 인터셉터, 제한 페이지, 파일 선택 훅      |
| `desktop/src/DesktopWindow.h`                      | `DesktopBridge`의 슬롯과 신호                            |
| `desktop/src/DesktopWindow.cpp`                    | 프로필 정책, 다운로드 취소, 객체 등록, 메뉴 연결         |
| `src/desktop.ts`                                   | 실제 transport 검사, 단일 브리지 Promise, 준비·닫기 구독 |
| `src/main.tsx`                                     | 브리지와 공유 열기·닫기·Quit 핸들러 통합                 |
| `server/index.mjs`                                 | 공유 CSP의 `script-src 'self' qrc:` 등 HTTP 방어         |
| `desktop/tests/DesktopTests.cpp`                   | URL 판정과 실제 WebEngine 차단·메뉴·Quit 테스트          |

## 정확한 출처와 탐색

`BrowserPolicy::isOwnedOrigin()`은 유효한 URL에서 `http`, 호스트 `127.0.0.1`, 명시적 포트 `3101`, 빈 사용자 정보를 요구한다. `localhost`, IPv6 루프백, HTTPS, 다른 포트, 사용자 정보가 붙은 URL은 같은 앱 출처로 보지 않는다.

`allowsNavigation()`은 이 출처의 **최상위 프레임**만 허용한다. 경로를 `/`로 한정하는 함수는 아니므로 같은 출처의 다른 경로를 허용하는 것과 임의 외부 주소를 허용하는 것을 구분한다. 하위 프레임과 `qrc:` 스크립트 주소로의 페이지 탐색은 거부한다. `RestrictedPage::createWindow()`는 `nullptr`을 반환해 새 창을 만들지 않는다.

## 요청 허용 목록

`RequestGuard::interceptRequest()`는 아래 판정에 실패하면 요청을 차단하고 `blocked` 신호를 보낸다.

| 대상                                 | 허용 조건                                                                                                               |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `http://127.0.0.1:3101`              | 정확한 앱 출처이며 리소스 유형이 `ResourceTypeSubFrame`이 아님                                                          |
| `qrc:///qtwebchannel/qwebchannel.js` | 첫 출처가 앱 출처, 빈 호스트, 정확한 경로, 쿼리·프래그먼트 없음, 스크립트 유형                                          |
| PNG·JPEG·BMP 데이터 이미지           | 첫 출처가 앱 출처, 이미지 유형, 각각 `data:image/png;base64,`·`data:image/jpeg;base64,`·`data:image/bmp;base64,` 접두사 |

판정 순서상 대상 자체가 앱 출처이면 서브프레임을 제외하고 허용한다. `firstParty` 확인은 뒤의 `qrc:`·`data:` 예외에 적용한다. 이 정책을 서버의 HTTP Host·Origin 검사나 전체 로컬 프로세스 인증으로 해석하지 않는다.

다른 호스트·포트·프로토콜, `file:`·`blob:`·WebSocket, HTML 데이터 URL, 문서 SVG 데이터 이미지는 허용 목록에 없다. 공유 UI에 신뢰된 인라인 SVG 아이콘이 있다는 사실은 문서 SVG 이미지 지원과 다르다.

Chromium은 인라인 데이터 이미지를 네트워크 인터셉터를 거치지 않고 처리할 수 있다. 따라서 인터셉터가 모든 이미지 바이트를 검증한다고 가정하면 안 된다. 문서 이미지의 MIME·시그니처·자원 예산은 공유 파서와 렌더러가 검증한다. 전체 경계는 [입력 보안](security), 표시 경로는 [서식과 레이아웃](features--formatting)에 있다.

## 페이지·프로필 권한

| 범주               | 구현된 제한                                                                     |
| ------------------ | ------------------------------------------------------------------------------- |
| 새 창·팝업         | JavaScript 창 열기 비활성화, 새 페이지 생성 거부                                |
| 클립보드           | JavaScript 클립보드 접근·붙여넣기 비활성화                                      |
| 로컬 자원          | 로컬 콘텐츠의 원격 URL·파일 URL 접근 비활성화                                   |
| 실행·표시 기능     | 플러그인·혼합 활성 콘텐츠·전체 화면·화면 캡처 비활성화, 전체 화면 요청 거부     |
| 네트워크 보조 기능 | 하이퍼링크 감사·DNS 사전 조회 비활성화                                          |
| 권한 요청          | 기능 권한에 `PermissionDeniedByUser`, 프로토콜 핸들러·파일시스템 접근 요청 거부 |
| TLS 오류           | 인증서 예외 승인 없이 거부                                                      |
| 다운로드           | 프로필의 `downloadRequested`에서 취소                                           |
| 드롭·미디어        | 드롭을 탐색으로 사용하지 않음, 미디어 재생에 사용자 동작 요구                   |
| 기타               | WebEngine 컨텍스트 메뉴 없음, 맞춤법 검사 비활성화                              |

로컬 저장은 의도적으로 켜 둔다. 쿠키 비영속 설정과 달리 최근 파일 IndexedDB는 전용 프로필에 영속 저장된다. 프로필 경로와 개인정보 영향은 [Qt 데스크톱](applications--desktop)에 있다.

애플리케이션이나 테스트를 실행하기 위해 Chromium 샌드박스를 전역 비활성화하는 것이 이 설계의 전제는 아니다. 실행 환경이 WebEngine·그래픽·샌드박스 요구를 충족해야 하며 문제를 숨기는 우회 대신 [테스트](how-to-contribute--testing)의 전제를 확인한다.

## 최소 WebChannel 계약

`src/desktop.ts`의 `isDesktopHost()`는 `?desktop=1`과 실제 `window.qt?.webChannelTransport`를 **둘 다** 요구한다. 일반 브라우저 주소에 쿼리만 붙인다고 네이티브 브리지가 생기지 않는다.

초기화는 한 번 만든 Promise를 재사용한다. Qt 채널 생성자가 없으면 `qrc:///qtwebchannel/qwebchannel.js`를 로드하고 transport로 `QWebChannel`을 만든다. `channel.objects.desktopBridge`에 호출 가능한 `quit()`이 있어야 연결로 인정하며, 오류·스크립트 실패·5초 기한 초과는 `null`로 끝난다. HTTP CSP의 `qrc:` 스크립트 허용과 Qt 요청 정책의 단일 리소스 예외가 모두 필요하다.

| 애플리케이션이 사용하는 멤버 | 방향       | 의미                                                                     |
| ---------------------------- | ---------- | ------------------------------------------------------------------------ |
| `quit()`                     | React → Qt | 네이티브 창 닫기 요청. 실제 닫기는 큐 연결로 채널 호출 처리 뒤 수행한다. |
| `viewerReady()`              | React → Qt | React가 네이티브 Close를 구독했다는 준비 알림                            |
| `closeRequested`             | Qt → React | 공유 닫기 핸들러 실행을 요청하는 신호                                    |

`subscribeDesktopActions()`는 Close 신호와 `viewerReady()`가 모두 있는지 확인하고 신호 연결 후 준비를 알린다. 정리 함수는 구독을 해제하며, 비동기 초기화 전에 구독자가 해제된 경우 뒤늦게 연결하지 않는다. 이 준비 알림은 [서버 준비 nonce](applications--desktop--lifecycle)와 다른 UI 연결 절차다.

브리지에는 문서 바이트·파일 경로·업로드·임의 탐색·명령 실행용 메서드가 없다. 네이티브 Open도 이 표면에 파일 선택 함수를 추가하는 대신 키 입력으로 React의 기존 파일 입력을 연다. 화면 Quit에서 브리지를 얻지 못하면 창을 직접 닫으라는 안내를 표시하고, 웹 모드 Quit은 네이티브 호출 없이 뷰어만 비운다.

## 파일 선택 경계

`RestrictedPage::chooseFiles()`는 `FileSelectOpen` 단일 열기와 현재 페이지의 앱 출처를 확인한다. 기본 `NativeFilePicker`는 `QFileDialog::getOpenFileName()`을 호출한다. 선택 취소는 빈 목록을 반환한다.

QtTest는 C++ 생성자로 `DeterministicPicker`를 주입해 실제 `chooseFiles()` 훅을 검사한다. 제품 실행의 환경변수·쿼리·명령행·WebChannel로 파일 선택기를 바꾸는 우회는 제공하지 않는다. 공유 UI는 선택된 `File`을 바이트로 읽어 업로드하므로, 선택기 변경으로 서버가 임의 경로를 읽게 만들지 않는다.

## 변경 시작점과 검증

| 변경 목적           | 시작점과 확인 사항                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 허용 URL 확장       | `desktop/src/Browser.cpp`의 세 판정 함수. 최상위 탐색과 요청 예외를 따로 검토한다.                                   |
| 새 브리지 명령      | `desktop/src/DesktopWindow.h`와 `src/desktop.ts`. 꼭 필요한 기능인지, 경로·명령 권한이 새로 생기는지 검토한다.       |
| 파일 선택·메뉴 수정 | `desktop/src/Browser.cpp`, `desktop/src/DesktopWindow.cpp`, `src/main.tsx`. 사용자 활성화·취소·닫기 경합을 유지한다. |
| CSP 수정            | `server/index.mjs`와 Qt 허용 목록을 함께 확인한다. CSP만으로 네이티브 정책을 대체하지 않는다.                        |

`exactOriginAndResourcePolicy`는 출처·요청 유형의 허용·거부를 검사한다. `nativeChooserViewerRestrictionsAndQuit`는 실제 WebEngine에서 다른 포트 자원 차단, 외부 탐색 거부, 권한 거부, 다운로드 취소, 실제 React 브리지 Quit을 검사한다. 권한 검사는 OS 권한창 대신 해당 거부 핸들러를 결정적으로 호출한다.

이 내용은 `desktop/tests/DesktopTests.cpp`의 검사 범위이며 이번 문서 작성에서 해당 테스트를 실행했다는 뜻은 아니다. 특히 데이터 이미지 네트워크 콜백 관찰만으로 이미지 안전성을 검증했다고 주장하지 않는다. 실행 절차는 [테스트](how-to-contribute--testing), 전체 기능 통합은 [웹 뷰어](applications--web)를 참고한다.
