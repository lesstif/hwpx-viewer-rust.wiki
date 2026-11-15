# 용어집

문서 구조, 파서의 반환 모델, 검색 좌표, Qt 프로세스 관리에 쓰는 용어를 정리한다. 필드의 정확한 계약은 `docs/document-model.md`와 `src/model.ts`를 기준으로 한다.

| 용어               | 뜻과 근거                                                                                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HWPX               | ZIP 안에 XML과 자원을 담는 한글 문서 형식. `parser/src/lib.rs`는 ZIP 시그니처와 `application/hwp+zip` mimetype을 확인한다.                                         |
| OWPML              | 이 프로젝트가 참조하는 문서 규격의 용어. 규격과 프로젝트 제약은 `SPEC.md`에 있다.                                                                                  |
| 구형 HWP           | HWPX와 다른 바이너리 형식. `parser/src/lib.rs`는 지원하지 않으며 확장자가 아니라 내용으로 판별한다.                                                                |
| section            | `Contents/sectionN.xml` 형태의 본문 단위. 페이지와 같지 않다. 순서 해석은 `parser/src/lib.rs`에 있다.                                                              |
| spine              | HWPX 내부 `Contents/content.hpf`의 본문 순서 참조. 없으면 section 번호로 정렬한다. `parser/src/lib.rs`                                                             |
| block              | 문단·표·이미지·명시적 페이지 나눔을 나타내는 합집합 타입. `src/model.ts`, `parser/src/table.rs`                                                                    |
| run                | 한 문단 안에서 글자 스타일을 공유하는 텍스트 조각. `src/model.ts`, `parser/src/table.rs`                                                                           |
| caption            | 표의 설명을 담는 중첩 block 목록. 표 셀과 함께 원문 순서·검색에 포함된다. `src/document.tsx`, `src/model.ts`                                                       |
| 격자 슬롯          | 표의 행×열 공간. 병합 셀과 빈 위치까지 렌더링 예산에 포함한다. `parser/src/table.rs`, `src/model.ts`                                                               |
| 원본 text          | 문서 순서대로 공백을 보존한 완전한 추출 문자열. 표시·검색의 공통 기준이다. `parser/src/lib.rs`, `src/model.ts`                                                     |
| 명시적 페이지 나눔 | 문단의 `pageBreakBefore` 또는 `pageBreak` block. 자동 배치나 실제 페이지 수가 아니다. `src/model.ts`, `src/document.tsx`                                           |
| WASM ABI           | Node가 Rust를 호출하는 `allocate`·`parse`·`release` 경계. 반환 `u64`의 상위 32비트는 길이, 하위 32비트는 포인터다. `parser/src/lib.rs`, `server/parser-worker.mjs` |
| worker             | 한 번의 문서 파싱을 담당하는 일회성 Node worker thread. `server/index.mjs`, `server/parser-worker.mjs`                                                             |
| UTF-16 좌표        | JavaScript 문자열에서 강조 범위를 나타내는 코드 유닛 위치. Unicode 정규화 후에도 원문 위치로 복원한다. `src/search.ts`                                             |
| KMP                | 검색어 접두사 정보를 이용하는 문자열 검색 알고리즘. `src/search.ts`는 정규화 스트림에 적용한다.                                                                    |
| 열기 세대          | 문서 교체·닫기 뒤 이전 요청이 상태를 변경하지 못하게 하는 번호. `src/main.tsx`                                                                                     |
| IndexedDB          | 문서 이름·크기·수정 시각·바이트를 최근 파일 목록으로 저장하는 브라우저 저장소. `src/recent.ts`                                                                     |
| 프로필             | 데스크톱 Chromium 저장소·캐시를 분리하는 앱 전용 디렉터리. `desktop/src/RuntimeConfig.cpp`, `desktop/src/DesktopWindow.cpp`                                        |
| 준비 nonce         | Qt가 자신이 실행한 Node의 준비 상태를 검증하는 실행별 임의 값. 일반 API 인증 토큰은 아니다. `desktop/src/ServerProcess.cpp`, `desktop/server-entry.mjs`            |
| WebChannel         | Qt와 JavaScript 사이의 제한된 브리지. 종료·준비 알림·닫기 신호만 연결한다. `src/desktop.ts`, `desktop/src/DesktopWindow.h`                                         |
| staging            | 배포용 파일을 모은 결과물. 서명·공증·설치 프로그램·깨끗한 기기 검증을 뜻하지 않는다. `scripts/desktop.mjs`, `desktop/README.md`                                    |

[아키텍처](overview--architecture)에서 용어 사이의 연결을, [문서 모델](reference--data-models)에서 필드 정의를 확인할 수 있다.
