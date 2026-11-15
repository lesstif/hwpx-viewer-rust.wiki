# HWPX Reader

HWPX Reader는 HWPX 문서의 텍스트·서식·표·내장 이미지를 읽는 로컬 전용 뷰어다. 브라우저와 Qt 데스크톱이 같은 React 화면, Node.js API, Rust-WASM 파서를 사용한다. 문서 편집기가 필요한 경우보다 원문을 선택하고 검색하며 확인하는 용도에 맞는다. 구현과 지원 범위는 `README.md`, 공통 제약은 `SPEC.md`에 있다.

## 지원 범위

| 기능      | 동작과 구현 근거                                                                                                              |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 문서 열기 | 파일 선택·단축키·단일 파일 드롭, 최대 50 MiB. `src/main.tsx`                                                                  |
| 서식 보기 | 혼합 글자 서식, 문단 속성, 병합·중첩 표, PNG/JPEG/BMP, 명시적 페이지 경계. `src/document.tsx`                                 |
| 원문 보기 | 완전한 추출 문자열을 공백과 함께 표시. `src/document.tsx`, `parser/src/lib.rs`                                                |
| 검색      | 대소문자·공백 무시, 원문 위치 기반 강조, 이전·다음 이동. `src/search.ts`, `src/use-search.ts`                                 |
| 최근 파일 | 성공한 최근 5개 문서의 바이트를 로컬 IndexedDB에 저장. `src/recent.ts`, `src/main.tsx`                                        |
| 데스크톱  | 네이티브 메뉴·파일 선택, 독립 프로필, 소유 서버의 실행·종료. `desktop/src/DesktopWindow.cpp`, `desktop/src/ServerProcess.cpp` |

구형 HWP, 편집·저장, 매크로, OCR, 외부 이미지·폰트, SVG/WMF/EMF 문서 이미지, 한글과 동일한 자동 페이지 배치는 지원하지 않는다. 페이지 수는 `null`이며 화면에는 `Unknown`으로 표시한다. 명시적 페이지 나눔을 보존한다고 실제 페이지 수를 알 수 있는 것은 아니다. 근거는 `README.md`, `src/model.ts`, `src/main.tsx`다.

## 로컬 처리와 저장

문서 바이트는 같은 기기의 루프백 API로 전송되고 서버 메모리에서 파싱된다. `server/index.mjs`와 `server/parser-worker.mjs`는 업로드 파일을 디스크에 저장하지 않는다. 반면 최근 파일 기능은 문서 바이트를 브라우저 프로필에 남긴다. Close·Quit은 이 기록을 지우지 않으므로 민감 문서를 다룰 때는 [입력 보안](security)과 [열기와 최근 파일](features--open-and-recent)을 먼저 확인한다.

## 읽는 순서

- 처음 실행한다면 [시작하기](overview--getting-started).
- 구성 요소를 바꾸려면 [아키텍처](overview--architecture)와 [애플리케이션](applications).
- 추출 기능을 확장하려면 [내부 패키지](packages)와 [문서 모델](reference--data-models).
- 변경을 제출하려면 [기여 안내](how-to-contribute)와 [테스트](how-to-contribute--testing).
- 문서 기능별로 탐색하려면 [문서 기능](features).

## 구현과 승인 상태

이 위키는 현재 소스에 있는 구현을 설명한다. `SPEC.md`는 Phase 2를 구현 진행 중이며 검증과 최종 작성자 승인이 남은 상태로 기록한다. 위키 생성이나 테스트 통과를 명세의 `Done` 승인으로 해석하지 않는다. Phase 1·2의 세부 수용 조건은 `specs/001.hwp-basic-parser-and-web-viewer.md`, `specs/002.hwp-parser-improve-for-formatting.md`에 있다.
