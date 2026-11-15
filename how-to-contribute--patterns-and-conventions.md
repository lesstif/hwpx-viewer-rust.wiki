# 구현 규칙

변경은 원본 텍스트 보존, 비신뢰 입력 검증, 비동기 작업의 소유권을 유지해야 한다. 공통 제약은 `SPEC.md`, 세부 수용 조건은 `specs/001.hwp-basic-parser-and-web-viewer.md`, `specs/002.hwp-parser-improve-for-formatting.md`에 있다.

## 원문과 구조의 역할

`parser/src/lib.rs`는 원본 `text`와 구조화 `blocks`를 함께 만든다. 서식이나 이미지 지원을 늘리더라도 원문과 필드 호환성을 바꾸지 않는다. `src/model.ts`의 `mapLayout`은 구조의 문단을 원문에서 순서대로 찾고, 사이에서 빠진 내용이 공백뿐인지 검사한다.

`src/document.tsx`는 구조가 일치하지 않으면 원문 전체를 표시한다. run의 문자열을 합친 값이 문단 텍스트와 다르면 run 대신 문단 전체를 사용한다. 이 폴백을 제거해 일부 내용만 표시하지 않는다. 계약은 [문서 모델](reference--data-models)에 정리되어 있다.

## 상태와 취소

`src/main.tsx`는 `empty`·`loading`·`loaded`·`error` 판별 합집합을 사용한다. 새 열기·닫기·종료는 세대 번호를 갱신하고 이전 fetch를 취소한다. 비동기 작업이 상태를 쓰기 전 현재 세대인지 확인하는 패턴을 유지한다.

`src/use-search.ts`는 현재 문서·검색어·옵션·표시 모드를 작업 객체로 묶고 완료 객체와 비교한다. `src/search.ts`는 주기적으로 실행권을 양보하고 취소를 검사한다. UI가 바뀐 뒤 이전 결과가 강조나 문서를 되살리면 안 된다.

`src/main.tsx`의 최근 파일 저장 큐는 이전 쓰기가 최신 목록을 덮지 않도록 직렬화한다. 저장 실패는 문서 열기 실패로 바꾸지 않는다.

## 비신뢰 값의 표현

- `src/document.tsx`는 문서 문자열을 React 텍스트 노드로 렌더링한다. HTML 주입으로 바꾸지 않는다.
- `src/styles.ts`는 색상·길이·글꼴·열거형을 각각 검사한다. 문서 CSS 문자열을 그대로 전달하지 않는다.
- `src/images.ts`와 `parser/src/images.rs`는 MIME·시그니처·크기·자원 합계를 검사한다. 문서의 외부 URL로 대체 요청하지 않는다.
- `parser/src/lib.rs`는 namespace를 해석한 UTF-8 XML을 읽는다. 접두사 문자열에만 의존하거나 DTD를 허용하지 않는다.
- `parser/src/table.rs`와 `src/model.ts`는 셀 중복·범위·격자 예산을 검사한다. 희소 표의 빈 위치도 렌더링 비용이다.

상한과 신뢰 경계는 [입력 보안](security)에 있다.

## 오류와 경고

`parser/src/lib.rs`의 `Error`는 `unsupported`·`password`·`corrupt`·`too_large`·`limit`를 JSON의 `error`와 `message`로 변환한다. `server/index.mjs`는 HTTP 계층 오류를 같은 필드 형태로 반환한다. 오류 코드를 확장하면 API 테스트와 UI 오류 복구도 함께 확인한다.

지원하지 않거나 누락된 선택 자원은 `parser/src/formatting.rs`, `parser/src/images.rs`의 경고와 폴백으로 처리한다. 안전 예산 초과는 부분적으로 검증된 결과 대신 실패한다. 경고 개수도 제한한다.

## 자원 소유권

`server/parser-worker.mjs`는 WASM 입력·출력 할당을 정상 경로에서 각각 해제하고, `server/index.mjs`는 완료·연결 종료·기한 만료에 worker를 종료한다. `.cargo/config.toml`의 WASM 메모리 상한도 유지한다.

`desktop/src/ServerProcess.cpp`는 소유 `QProcess`만 정리한다. 포트 충돌을 해결하려고 이름 기반으로 다른 프로세스를 종료하지 않는다. `desktop/src/DesktopWindow.cpp`는 페이지를 먼저 해제해 진행 중 요청을 취소한 뒤 서버 종료를 알린다.

## 코드와 도구 설정

TypeScript는 `tsconfig.json`의 strict 모드, ES2022, React JSX를 사용한다. Rust는 `parser/Cargo.toml`의 2021 edition, 네이티브 코드는 `desktop/CMakeLists.txt`의 C++17을 사용한다. Node 보조 도구는 ESM이며 `package.json`에 명령이 모여 있다.

`package.json`에는 Prettier 개발 의존성은 있지만 lint·format npm 스크립트는 없다. 확인되지 않은 ESLint 규칙이나 자동 CI를 전제로 하지 않는다. 인접 코드의 형식과 추상화 수준을 따른다.

## 변경 검증

파서가 새 XML 요소를 처리하면 단위 테스트를 추가한다. UI 동작은 실제 브라우저, Qt 수명은 네이티브 테스트로 확인한다. 테스트 방법과 독립 원문 검증은 [테스트](how-to-contribute--testing), 전체 절차는 [개발 절차](how-to-contribute--development-workflow)에 있다. 명세의 최종 완료 표시는 구현·검증 외에도 작성자 승인이 필요하다.
