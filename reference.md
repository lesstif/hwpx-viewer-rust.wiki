# 참조 안내

실행 구성, 문서 데이터 계약, 직접 의존성을 찾는 출발점이다. 구현을 바꿀 때는 값 자체뿐 아니라 웹·서버·Qt 셸이 공유하는 경계를 함께 확인한다.

| 문서                        | 확인할 내용                                                     | 주요 근거                                                                                               |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [구성](reference--configuration)    | 고정 포트, 환경변수, Qt 검색, 제한 시간, 산출물                 | `vite.config.ts`, `server/index.mjs`, `desktop/src/RuntimeConfig.cpp`, `scripts/desktop.mjs`            |
| [문서 모델](reference--data-models) | 원본 `text`, 선택 필드, 서식 단위, 이미지, 최근 파일, 검색 좌표 | `docs/document-model.md`, `src/model.ts`, `src/recent.ts`, `src/search.ts`                              |
| [의존성](reference--dependencies)   | npm·Cargo의 선언 범위와 잠금 버전, Qt·도구 전제                 | `package.json`, `package-lock.json`, `parser/Cargo.toml`, `parser/Cargo.lock`, `desktop/CMakeLists.txt` |

## 함께 읽기

- 요청·응답의 HTTP 계약은 [문서 추출](api--extraction).
- 입력 예산과 로컬 저장의 차이는 [입력 보안](security).
- 실행 순서는 [시작하기](overview--getting-started), 배포 산출물은 [빌드와 배포](deployment).
- 변경 시 지켜야 할 불변식은 [구현 규칙](how-to-contribute--patterns-and-conventions).
- 검증·승인·구조 분리의 후속 작업은 [유지보수 과제](cleanup-opportunities).

`SPEC.md`의 Phase 2는 최종 검증·작성자 승인 대기 상태다. 이 참조는 현재 구현을 설명하며 승인이나 배포 가능성을 보증하지 않는다.
