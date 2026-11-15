# 기여 안내

HWPX Reader의 변경은 읽기 전용 범위와 원본 텍스트 계약을 유지하는 데서 출발한다. 이 안내는 현재 명세와 실행 도구를 바탕으로 제안하는 작업 순서이며, 저장소에 없는 공식 PR·검토·CI 정책을 대신하지 않는다.

## 먼저 확인할 계약

| 근거                                             | 확인할 내용                                                                      |
| ------------------------------------------------ | -------------------------------------------------------------------------------- |
| `SPEC.md`                                        | HWPX 전용·로컬 처리·읽기 전용, 금지된 파싱 라이브러리, 입력 안전, 단계 완료 승인 |
| `specs/001.hwp-basic-parser-and-web-viewer.md`   | 기본 추출·표·웹 뷰어 수용 조건                                                   |
| `specs/002.hwp-parser-improve-for-formatting.md` | 서식·이미지·검색·Qt 셸의 수용 조건                                               |
| `docs/document-model.md`                         | 원본 `text`와 확장 구조 필드의 호환성                                            |
| `package.json`                                   | 실제 제공되는 빌드·타입 검사·테스트 명령                                         |

`SPEC.md`는 Phase 2를 구현 진행 중, 검증과 최종 작성자 승인 대기로 기록한다. 구현이 존재하거나 테스트가 통과해도 작성자 승인 없이 `Done`으로 바꾸지 않는다. 계획 승인과 구현 승인은 다르다.

## 작업 선택과 시작점

- 화면·열기·최근 파일은 `src/main.tsx`, `src/recent.ts`와 [웹 뷰어](applications--web)에서 시작한다.
- 서식·표시·검색은 `src/document.tsx`, `src/model.ts`, `src/search.ts`, `src/use-search.ts`와 [문서 기능](features)을 본다.
- XML·표·자원 해석은 `parser/src/lib.rs`, `parser/src/table.rs`, `parser/src/formatting.rs`, `parser/src/images.rs`와 [Rust 파서](packages--parser)를 본다.
- 업로드·worker는 `server/index.mjs`, `server/parser-worker.mjs`와 [로컬 서버](applications--server)를 본다.
- 네이티브 수명·요청 제한은 `desktop/src/ServerProcess.cpp`, `desktop/src/Browser.cpp`, `desktop/src/DesktopWindow.cpp`와 [Qt 데스크톱](applications--desktop)을 본다.

작업 전에 [아키텍처](overview--architecture)로 경계를 확인하고, 재현 사례를 합성 픽스처나 작은 테스트로 좁히는 것을 권장한다. 실제 문서의 본문·이미지를 이슈나 새 픽스처로 복사하지 않는다. `samples/SOURCES.md`는 합성 자료와 출처·재배포 권한이 확인되지 않은 `test-data/` 자료를 구분한다.

## 제안하는 변경·검토 절차

1. 변경하려는 수용 조건, 현재 동작, 기대 동작을 구분해 적는다.
2. [구현 규칙](how-to-contribute--patterns-and-conventions)에 따라 원문 보존·취소·입력 제한·프로세스 소유권을 지킨다.
3. 관련 테스트에 성공·실패·오류 후 복구 사례를 추가한다. 새 XML 요소에는 파서 단위 테스트를 작성한다는 요구가 `SPEC.md`에 있다.
4. [개발 절차](how-to-contribute--development-workflow)와 [테스트](how-to-contribute--testing)의 명령으로 확인한다. 실행한 명령·종료 상태·환경·미실행 범위를 구분해 남긴다.
5. 동작이나 계약이 바뀌면 관련 명세·사용 안내·모델 문서의 변경 필요성을 검토한다. 생성물과 민감 자료가 변경 목록에 섞이지 않았는지 확인한다.

검토 설명에는 영향받는 계층, 원본 `text` 호환성, 로컬 저장·외부 요청·자원 제한 영향, 테스트 근거를 포함하는 것이 유용하다. 서버의 메모리 처리와 최근 5개 문서 바이트의 IndexedDB 저장은 서로 다른 계약이므로 “문서를 저장하지 않는다”처럼 합쳐 설명하지 않는다.

## 존재하지 않는 정책을 전제하지 않기

현재 추적 파일에는 `CONTRIBUTING.md`, `CODEOWNERS`, `.github/` CI 설정이나 공식 PR 정책 파일이 없다. 필수 리뷰어 수, 브랜치 이름, PR 템플릿, 자동 병합 조건이 정해졌다고 가정하지 않는다. 아래 후속 문서의 절차는 명세상 요구와 구분한 실무 권장안이다.

- 환경 준비: [시작하기](overview--getting-started)
- 명령과 생성물: [개발 도구](how-to-contribute--tooling)
- 실패 진단: [문제 해결](how-to-contribute--debugging)
