# 로컬 서버

최근 기여자: KwangSeob

로컬 서버는 문서 바이트를 메모리에 모으고 일회성 worker에서 Rust-WASM 파서를 실행한다. 프로덕션 웹 자산도 같은 루프백 주소에서 제공한다. 구현은 `server/index.mjs`, WASM 호스트는 `server/parser-worker.mjs`에 있다.

## 구조와 추상화

```text
server/
  index.mjs
  parser-worker.mjs
```

| 항목             | 소스                       | 역할                                              |
| ---------------- | -------------------------- | ------------------------------------------------- |
| `createApp`      | `server/index.mjs`         | 테스트·데스크톱에서도 재사용하는 HTTP 서버 팩터리 |
| `allowedHost`    | `server/index.mjs`         | 루프백 Host 및 포트 문법 확인                     |
| `allowedRequest` | `server/index.mjs`         | Host·Origin·Fetch Metadata 정책 결합              |
| `parseDocument`  | `server/index.mjs`         | worker 수명·기한·연결 종료 처리                   |
| WASM worker      | `server/parser-worker.mjs` | 바이너리 로드·ABI 호출·JSON 디코딩                |

`server/index.mjs`를 직접 실행할 때만 `127.0.0.1:3101`에 바인딩한다. `createApp` 자체는 서버 객체를 반환하므로 `desktop/server-entry.mjs`와 테스트가 각자의 시작·종료를 제어한다.

## 요청 흐름

```mermaid
graph TD
    Request["HTTP 요청"] --> Policy["Host·Origin·Fetch Metadata 검사"]
    Policy -->|추출 요청| Budget["메서드·타입·크기·동시 작업 검사"]
    Budget --> Buffer["메모리에 바이트 수집"]
    Buffer --> Worker["새 worker 생성"]
    Worker --> WASM["새 WASM 인스턴스"]
    WASM --> Result["JSON 결과"]
    Result --> Reply["HTTP 응답 후 worker 종료"]
    Policy -->|GET·HEAD| Static["dist 정적 자산"]
```

`server/index.mjs`는 `Content-Length`와 실제 수신 바이트를 각각 검사한다. 동시 작업 카운터에는 업로드 중인 요청도 포함되며 최대 2건이다. 초과 업로드는 추가 바이트를 보관하지 않고 연결 재사용을 끈다.

본문 수집 뒤 `parseDocument`는 별도의 전송용 `ArrayBuffer`를 worker로 넘긴다. worker가 결과·오류·예상치 못한 종료를 알리거나, 15초 파싱 기한이 지나거나, 응답 연결이 닫히면 한 번만 완료 처리하고 worker를 종료한다. 메인 서버가 문서 객체를 영속 저장하지는 않는다.

HTTP 상태와 응답 예는 [문서 추출](api--extraction), 입력 예산은 [입력 보안](security)에 있다.

## WASM 호출 경계

`server/parser-worker.mjs`는 `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm`을 읽어 빈 import 객체로 인스턴스화한다. `parser/src/lib.rs`의 `allocate`로 입력 공간을 확보하고 바이트를 복사한 뒤 `parse`를 호출한다.

반환 BigInt의 하위 32비트는 출력 포인터, 상위 32비트는 출력 길이다. worker는 현재 `memory.buffer`에서 UTF-8 JSON을 읽고 입력·출력 공간을 각각 `release`한다. 이후 결과를 메인 스레드로 보낸다. 예외는 `corrupt` 오류로 변환된다.

worker의 V8 old-generation 제한은 192 MiB이며 `.cargo/config.toml`의 WASM 선형 메모리 제한은 512 MiB다. 둘은 서로 다른 제한이며 전체 Node 프로세스 RSS 상한을 뜻하지 않는다.

## 정적 자산과 요청 정책

`server/index.mjs`는 `GET`·`HEAD`만 정적 제공하며 경로 해석 결과가 `dist/` 안에 있는지, 숨김 경로 요소가 없는지 검사한다. 자산을 찾지 못하면 404 JSON과 빌드 안내를 반환한다. SPA의 임의 경로로 모두 폴백하는 라우터는 아니다.

API 응답은 `no-store`, 정적 응답은 `no-cache`다. CSP·클릭재킹 방지·MIME 스니핑 방지 헤더를 적용하고 CORS 허용 헤더는 내보내지 않는다. CORS 부재만으로 보호하는 것이 아니라 Host·Origin·Fetch Metadata도 검사한다.

## 통합과 변경 시작점

HTTP 정책·상태·동시성은 `server/index.mjs`부터 바꾼다. ABI가 바뀌면 `server/parser-worker.mjs`와 `parser/src/lib.rs`를 함께 검토한다. Qt 전용 준비 확인·부모 종료 처리는 `desktop/server-entry.mjs`에 있으므로 일반 추출 API에 섞지 않는다.

서버 구현은 2개 파일이며 API 회귀 검사는 `tests/server.test.mjs`, `tests/phase2-server.test.mjs`, 개발 프록시 검사는 `tests/dev.test.mjs`에 있다. 이는 파일 단위 분류이며 테스트 커버리지 수치가 아니다. 실행 방법은 [테스트](how-to-contribute--testing)를 참고한다.

## 규모와 이력

2026-11-15 기준 집계 범위: server/ 전체와 tests/server.test.mjs·tests/phase2-server.test.mjs·tests/dev.test.mjs. 구현 2개·관련 테스트 3개이며 테스트/구현 파일 비는 1.50이다. 파일 수 비율이지 실행 커버리지가 아니며, 교차 기능 테스트는 다른 문서와 중복 집계된다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로, 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 기준은 [코드 통계](by-the-numbers)를 참고한다.

## 주요 소스 파일

| 파일                           | 용도                               |
| ------------------------------ | ---------------------------------- |
| `server/index.mjs`             | 요청 검증·업로드·worker·정적 자산  |
| `server/parser-worker.mjs`     | WASM ABI 호스트                    |
| `parser/src/lib.rs`            | 추출과 ABI 구현                    |
| `.cargo/config.toml`           | WASM 선형 메모리 상한              |
| `desktop/server-entry.mjs`     | 소유 서버 준비 확인·stdin EOF 종료 |
| `tests/server.test.mjs`        | 실제 WASM·HTTP 보안·한계·복구 검증 |
| `tests/phase2-server.test.mjs` | 서식·이미지·페이지 나눔 API 검증   |
