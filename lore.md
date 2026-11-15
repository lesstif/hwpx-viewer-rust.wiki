# 변경 역사

HWPX Reader의 확인 가능한 역사는 **2026-11-08의 두 커밋**이다. 먼저 공통·단계별 명세를 기록하고, 같은 날 웹·파서·데스크톱 구현을 함께 추가했다. 세 단계 이상의 개발 시대나 별도의 Phase 1→Phase 2 구현 커밋은 존재하지 않는다. 현재 구조는 [아키텍처](overview--architecture), 정량 기준은 [코드 통계](by-the-numbers)에 있다.

## 2026-11-08: 명세와 출처부터 기록

**19:44:26 +09:00**, [`28adee17f7197149ca682a20aaa8998c049bb44f`](https://github.com/lesstif/hwpx-viewer-rust/commit/28adee17f7197149ca682a20aaa8998c049bb44f)가 첫 커밋이다.

- 공통 제약 `SPEC.md`, 기본 파서·웹 뷰어 명세 `specs/001.hwp-basic-parser-and-web-viewer.md`, 서식·검색·데스크톱 명세 `specs/002.hwp-parser-improve-for-formatting.md`를 추가했다.
- `samples/SOURCES.md`로 합성 픽스처와 원본 회귀 문서의 출처 구분을 기록했다. 이 시점의 추적 파일은 명세·문서 4개, 475줄뿐이다.
- 읽기 전용 HWPX, Rust-WASM 파서, 로컬 Node API, React 뷰어, Qt WebEngine 재사용이라는 기본 방향이 이미 명세에 있다.
- 문서가 Phase 1의 텍스트·표 기반을 기존 기준으로 설명하더라도, 그 기반을 구현한 더 이른 Git 커밋은 없다. 명세에 서술된 선행 상태와 저장소에 보존된 이력을 구분해야 한다.

커밋 제목은 `docs: define HWPX viewer phase specifications`다. 계획 승인은 구현 완료 승인이 아니라는 규칙도 `SPEC.md`에 명시되어 있다.

## 2026-11-08: 통합 구현과 검증 기반 도입

**21:01:13 +09:00**, [`4e4a1ea5d8a7bb77084c4d93094148cc90f85ee2`](https://github.com/lesstif/hwpx-viewer-rust/commit/4e4a1ea5d8a7bb77084c4d93094148cc90f85ee2)가 현재 기준 커밋이다.

| 도입한 영역 | 이력과 현재 소스에서 확인되는 내용                             | 근거 경로                                                                                                                                               |
| ----------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 문서 파서   | ZIP/XML 검증, 원문·표·서식·내장 이미지 추출, WASM ABI          | `parser/src/lib.rs`, `parser/src/table.rs`, `parser/src/formatting.rs`, `parser/src/images.rs`                                                          |
| 로컬 서버   | 원시 바이트 API, 요청별 worker, 루프백 접근·자원 제한          | `server/index.mjs`, `server/parser-worker.mjs`, `.cargo/config.toml`                                                                                    |
| 웹 뷰어     | 서식·원문 보기, 검색, 최근 파일, 열기 취소·경합 제어           | `src/main.tsx`, `src/document.tsx`, `src/search.ts`, `src/recent.ts`                                                                                    |
| 데스크톱    | 같은 뷰어 재사용, 네이티브 파일 선택, 소유 서버 수명·탐색 제한 | `desktop/src/DesktopWindow.cpp`, `desktop/src/ServerProcess.cpp`, `desktop/src/Browser.cpp`, `desktop/server-entry.mjs`                                 |
| 패키징      | Qt 빌드·패키징, macOS 번들 경로 수리와 패키지 테스트 도구      | `scripts/desktop.mjs`, `scripts/macos-bundle.mjs`, `scripts/desktop-package-test.mjs`                                                                   |
| 회귀 기반   | Rust·Node·브라우저·Qt 테스트, 합성 픽스처·독립 digest          | `parser/src/tests.rs`, `parser/src/phase2_tests.rs`, `tests/`, `desktop/tests/DesktopTests.cpp`, `scripts/make-fixtures.py`, `tests/real-document.json` |

이 커밋은 **89개 파일을 새로 추가하고 기존 3개를 수정**했다. 최종 추적 파일은 93개이며, 커밋 변경량은 13,905줄 추가·7줄 삭제다. 기능별 내부 작업 순서는 하나의 커밋으로 합쳐져 있어 복원할 수 없다.

기존 명세에도 구체화가 있었다. `specs/002.hwp-parser-improve-for-formatting.md`의 이미지 예산은 이미지당 8 MiB·1,600만 픽셀, 문서당 24 MiB·3,200만 픽셀·128개 자원으로 수치화되었다. `SPEC.md`의 상태는 계획 승인·구현 대기에서 **구현 진행 중, 검증과 최종 작성자 승인 대기**로 바뀌었다.

커밋 제목은 `feat: add HWPX web viewer and Qt desktop app`다. 커밋 메시지는 macOS 패키지 렌더링·문서 열기·종료 검증을 언급하지만, 이를 모든 플랫폼의 현재 검증 완료나 명세 승인으로 확대하지 않는다. 이 위키의 통계 작업에서도 테스트를 새로 실행하지 않았다.

## 남은 설계와 확인되지 않는 역사

| 관점                             | 확인 결과                                                                                                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 처음부터 현재까지 유지된 방향    | 읽기 전용 HWPX, Rust-WASM 파서, 루프백 API, 웹 화면을 재사용하는 Qt 셸. `SPEC.md`와 두 단계 명세에서 현재 구현으로 이어짐                                        |
| 가장 오래 남은 구현 기능         | 실행 소스는 모두 두 번째 커밋에서 처음 추적됨. 특정 기능만 더 오래되었다고 순위를 매길 근거 없음                                                                 |
| 폐기된 기능                      | 이력에서 확인되지 않음. 구형 HWP·편집·저장·정확한 자동 페이지 배치는 폐기 기능이 아니라 현재 비지원 범위                                                         |
| 대규모 재작성                    | 이력에서 확인되지 않음. 대량 파일 추가를 기존 구현의 재작성으로 해석하지 않음                                                                                    |
| 장기 성장 추세                   | 이력에서 확인되지 않음. 문서 4개에서 통합 앱 93개로 한 차례 증가한 사실만 확인 가능                                                                              |
| 별도 Phase 1·Phase 2 구현 이정표 | 이력에서 확인되지 않음. 명세의 단계 번호는 별도의 구현 커밋 날짜가 아님                                                                                          |
| 최종 승인                        | `SPEC.md`와 `specs/002.hwp-parser-improve-for-formatting.md`에 최종 작성자 승인 대기 상태가 남아 있음. Phase 1 상태도 비어 있으므로 승인 완료라고 단정할 수 없음 |

## 기록의 한계

전체 도달 가능 이력을 확인했으며 얕은 복제본이 아니다. 두 커밋의 사람 작성자는 KwangSeob Jeong 1명이고 둘 다 `factory-droid[bot]` 공동저자 표기가 있다. 이 사실만으로 사람·봇의 실제 작성 줄 수나 역할 분담을 추정하지 않는다.

날짜는 Git에 기록된 시각이며 실제 최초 작업 시작일을 뜻하지 않는다. 원격은 `git@github.com:lesstif/hwpx-viewer-rust.git`이고 위 링크는 해당 저장소의 정확한 커밋을 가리킨다. `test-data/`는 파일 수·크기와 회귀 테스트 연결만 확인했으며, 원본 문서 본문을 읽거나 인용하지 않았다.
