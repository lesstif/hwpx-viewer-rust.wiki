# 아키텍처

브라우저와 Qt 셸은 같은 React 뷰어를 사용하고, 문서 해석은 로컬 Node.js worker 안의 Rust-WASM으로 모은다. UI 상태, HTTP 요청 수명, 문서 파싱의 책임을 분리한다. 진입점은 `src/main.tsx`, `server/index.mjs`, `desktop/src/main.cpp`다.

## 구성 요소

```mermaid
graph LR
    File["사용자 파일"] -->|원시 바이트| UI["React 뷰어"]
    Qt["Qt 셸"] -->|호스팅·제한된 브리지| UI
    Qt -->|소유 자식 프로세스| API["Node.js 로컬 API"]
    UI -->|POST /api/extract| API
    API -->|요청별 생성| Worker["일회성 worker"]
    Worker -->|allocate·parse·release| WASM["Rust-WASM 파서"]
    WASM -->|JSON 문서 모델| UI
    UI -->|최근 5개 바이트| Store["로컬 IndexedDB"]
```

Qt를 쓰지 않는 웹 모드에서도 같은 API와 파서를 사용한다. 개발 모드만 Vite가 `127.0.0.1:3100`에서 화면을 제공하고 `/api`를 `127.0.0.1:3101`로 프록시한다. 프로덕션에서는 Node 서버가 `dist/`와 API를 함께 제공한다. 근거는 `vite.config.ts`, `scripts/dev.mjs`, `server/index.mjs`다.

| 경계        | 역할                               | 주요 소스                                                                                      |
| ----------- | ---------------------------------- | ---------------------------------------------------------------------------------------------- |
| 웹 UI       | 열기 상태·메뉴·단축키·확대         | `src/main.tsx`, `src/style.css`                                                                |
| 문서 표시   | 구조 검증·서식·표·이미지·강조      | `src/model.ts`, `src/document.tsx`, `src/styles.ts`, `src/images.ts`                           |
| 검색·저장   | 취소 가능한 검색, 최근 파일 영속화 | `src/search.ts`, `src/use-search.ts`, `src/recent.ts`                                          |
| 로컬 API    | 요청 검증·업로드 예산·worker 수명  | `server/index.mjs`, `server/parser-worker.mjs`                                                 |
| 파서        | ZIP/XML·서식·표·이미지·JSON        | `parser/src/lib.rs`, `parser/src/formatting.rs`, `parser/src/table.rs`, `parser/src/images.rs` |
| 네이티브 셸 | 서버 소유권·메뉴·프로필·요청 정책  | `desktop/src/ServerProcess.cpp`, `desktop/src/DesktopWindow.cpp`, `desktop/src/Browser.cpp`    |

## 추출과 표시

1. `src/main.tsx`가 파일 크기를 검사하고 원시 바이트를 전송한다.
2. `server/index.mjs`가 Host·Origin·요청 형식과 동시 작업 수를 검사한다. 업로드와 파싱을 합쳐 최대 2건만 처리한다.
3. `server/parser-worker.mjs`가 새 WASM 인스턴스에 바이트를 복사한다. `parser/src/lib.rs`는 ZIP과 XML을 검증하고 원본 `text`와 구조화 `blocks`를 함께 만든다.
4. worker는 JSON을 전달하고 종료된다. `src/model.ts`가 구조와 원문 위치의 일관성을 확인한 뒤 `src/document.tsx`가 렌더링한다. 구조가 맞지 않으면 원문 전체를 표시한다.

추출 스키마의 세부 사항은 [문서 모델](reference--data-models), HTTP 계약은 [문서 추출](api--extraction)을 참고한다.

## 비동기 작업의 소유권

`src/main.tsx`는 열기 세대 번호와 `AbortController`를 함께 사용한다. 이전 요청이 늦게 도착해도 새 문서를 덮지 못한다. 최근 파일 쓰기는 직렬 큐로 처리한다. 검색은 `src/use-search.ts`가 현재 작업 객체를 비교하고 이전 작업을 취소한다.

`server/index.mjs`는 응답 연결 종료 또는 15초 파싱 제한에 도달하면 해당 worker를 종료한다. Qt는 `desktop/src/ServerProcess.cpp`의 `QProcess`로 자신이 실행한 Node만 소유한다. 준비 완료는 자식 stdout과 nonce가 포함된 비공개 HTTP 응답을 모두 확인한 뒤 인정한다.

## 신뢰 경계

문서 문자열을 HTML이나 CSS로 직접 주입하지 않는다. `src/styles.ts`는 타입별 허용 값만 CSS로 바꾸며 `src/images.ts`는 이미지 자원을 다시 검사한다. 파서는 네트워크·파일시스템 import 없는 WASM이며 `.cargo/config.toml`이 선형 메모리를 512 MiB로 제한한다. Qt의 추가 요청·권한 제한은 `desktop/src/Browser.cpp`에 있다.

서버가 업로드를 메모리에만 둔다는 사실과 `src/recent.ts`가 최근 문서를 디스크 기반 브라우저 저장소에 남긴다는 사실은 별개다. [입력 보안](security)에서 각 경계와 제한을 확인할 수 있다.

## 언어와 빌드

제품 코드는 TypeScript/TSX·CSS, Rust, C++로 나뉜다. Node 런타임과 빌드 보조는 JavaScript, 합성 픽스처 생성은 Python이다. 추적 코드의 물리 줄 수는 Rust 3,478·TypeScript/TSX 3,427·JavaScript 1,509·C++ 1,196·CSS 983·Python 374·HTML 13줄이다. 주석·빈줄·테스트·TypeScript 구성 파일을 포함한 총 10,980줄이며 2026-11-15에 수집했다.

측정 방법과 범위는 [코드 통계](by-the-numbers)에 있다. 도구 연결은 `package.json`, `parser/Cargo.toml`, `desktop/CMakeLists.txt`가 정의한다.
