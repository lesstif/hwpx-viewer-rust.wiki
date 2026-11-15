# 내부 패키지

최근 기여자: KwangSeob

저장소는 루트 npm 애플리케이션과 별도 Cargo 파서를 빌드 명령과 JSON 계약으로 연결한다. npm workspace나 공개 배포용 패키지 모음이 아니며, 웹·서버·데스크톱이 같은 파서를 재사용한다.

## 목적과 경계

| 구성 요소           | 책임과 공개 경계                                                               | 정의 위치                                                 |
| ------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------- |
| `local-hwpx-viewer` | React 화면, Node 서버, 개발·검증 명령을 묶는 비공개 ESM 애플리케이션           | `package.json`                                            |
| `hwpx-parser`       | 바이트에서 원문·구조·자원을 추출하는 비공개 Rust 2021 라이브러리               | `parser/Cargo.toml`                                       |
| 웹·서버 연결        | 원시 문서 업로드와 추출 JSON 전달. Rust 코드를 브라우저에서 직접 실행하지 않음 | `src/main.tsx`, `server/index.mjs`                        |
| WASM 호스트         | 요청별 worker가 `allocate`·`parse`·`release` 호출                              | `server/parser-worker.mjs`                                |
| Qt 셸               | 같은 웹 자산과 Node API 사용. 독립적인 HWPX 파서를 두지 않음                   | `desktop/CMakeLists.txt`, `desktop/src/ServerProcess.cpp` |

루트 `package.json`에 `workspaces`는 없다. `parser/Cargo.toml`도 독립 패키지이며 `cdylib`와 `rlib`를 생성한다. 전자는 WASM 산출물, 후자는 Rust 라이브러리·테스트 연결에 사용된다.

## 빌드와 실행 흐름

```mermaid
graph LR
    Root["루트 빌드 명령"] --> Cargo["Rust 대상 빌드"]
    Root --> Web["웹 자산 빌드"]
    Cargo --> Wasm["파서 WASM 산출물"]
    Web --> Dist["정적 화면 산출물"]
    Wasm --> Worker["일회성 파서 작업"]
    Dist --> Server["로컬 서버"]
    Server --> Worker
    Worker --> Model["공유 문서 모델"]
    Model --> View["브라우저·데스크톱 화면"]
```

아래 명령은 저장소 루트에서 실행한다.

| 명령                   | 경계에 미치는 영향                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| `npm run build:parser` | Cargo를 `--manifest-path parser/Cargo.toml --target wasm32-unknown-unknown --release`로 호출 |
| `npm run build`        | 파서 빌드 후 Vite로 `dist/` 생성                                                             |
| `npm run dev`          | 파서 빌드 후 개발용 Node·Vite 실행                                                           |
| `npm start`            | 기존 산출물을 제공하는 서버만 실행. 파서·웹을 다시 빌드하지 않음                             |
| `npm run test:parser`  | Cargo의 네이티브 파서 테스트 실행                                                            |

WASM 경로는 `parser/target/wasm32-unknown-unknown/release/hwpx_parser.wasm`이다. Rust 변경 후 네이티브 테스트만 실행하면 worker가 읽는 WASM은 갱신되지 않는다. 전체 도구 연결은 [개발 도구](how-to-contribute--tooling), 실행 준비는 [시작하기](overview--getting-started)에 있다.

## 유지해야 하는 추상화

`parser/src/lib.rs`의 `extract`는 파일 경로나 브라우저 API가 아닌 바이트를 받는다. JSON에는 완전한 원본 `text`와 구조화 `blocks`가 함께 있으며, 서버와 UI는 이 계약을 통해 Rust 내부 구현과 분리된다. 상세 필드는 [문서 모델](reference--data-models)을 따른다.

`parser/Cargo.toml`의 문서 파싱 직접 의존성은 `quick-xml = "0.38"`과 `zip = "2.4"`뿐이다. `zip`은 기본 기능을 끄고 `deflate`만 활성화한다. `SPEC.md`는 기존 HWP/HWPX 파싱 라이브러리 사용을 금지하므로, 새 포맷 지원을 외부 전용 파서로 우회하지 않는다.

## 변경 시작점

- 추출·ZIP/XML·메모리 계약: [Rust 파서](packages--parser).
- 표 구조와 격자 배치: [표 구성과 격자](packages--parser--tables).
- 문서 서식 참조와 단위: [서식 해석](packages--parser--styles).
- 내장 바이너리 자원: [이미지 자원](packages--parser--images).
- HTTP·worker 수명: [로컬 서버](applications--server).
- 화면 표시 변경: [서식과 레이아웃](features--formatting).

구현이 존재한다는 사실과 명세의 완료 승인은 다르다. `SPEC.md`의 Phase 2는 검증과 최종 작성자 승인이 남은 상태다.

## 규모와 이력

2026-11-15 기준 집계 범위: 루트 npm 앱과 Cargo 파서를 포함한 저장소 전체의 소스·테스트 분류. 구현 32개·관련 테스트 11개이며 테스트/구현 파일 비는 0.34이다. 파일 수 비율이지 실행 커버리지가 아니며, 교차 기능 테스트는 다른 문서와 중복 집계된다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로, 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 기준은 [코드 통계](by-the-numbers)를 참고한다.

## 주요 소스 파일

| 저장소 루트 기준 경로      | 확인할 내용                                        |
| -------------------------- | -------------------------------------------------- |
| `package.json`             | npm 애플리케이션, 빌드·실행·테스트 명령            |
| `parser/Cargo.toml`        | Rust edition, 라이브러리 형식, 의존성, 릴리스 설정 |
| `.cargo/config.toml`       | WASM 선형 메모리 상한                              |
| `server/parser-worker.mjs` | WASM 산출물 경로와 호출 규약                       |
| `docs/document-model.md`   | 언어 경계를 넘는 JSON 계약                         |
| `SPEC.md`                  | 파서 라이브러리 제약과 승인 상태                   |
