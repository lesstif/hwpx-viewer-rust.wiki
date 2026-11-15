# 애플리케이션

최근 기여자: KwangSeob

HWPX Reader에는 브라우저 UI, 루프백 HTTP 서버, Qt 데스크톱 셸이 있다. 각각의 진입점은 `src/main.tsx`, `server/index.mjs`, `desktop/src/main.cpp`이며, 데스크톱도 별도의 파서나 렌더러를 만들지 않는다.

## 실행 단위

| 단위      | 책임                                     | 상세 문서                       |
| --------- | ---------------------------------------- | ------------------------------- |
| 웹 뷰어   | 사용자 작업·화면 상태·원문/서식 표시     | [웹 뷰어](applications--web)               |
| 로컬 서버 | 업로드·요청 검증·worker 실행·정적 자산   | [로컬 서버](applications--server)          |
| Qt 셸     | 네이티브 메뉴·파일 선택·소유 서버·프로필 | [Qt 데스크톱](applications--desktop) |

`package.json`의 `npm run dev`는 개발용 Vite와 API를 실행한다. `npm start`는 빌드된 웹과 API를 함께 제공한다. `npm run desktop`은 `scripts/desktop.mjs`를 통해 네이티브 프로그램을 실행하고 그 프로그램이 자신의 Node 서버를 띄운다.

## 연결 원칙

문서 기능은 [문서 기능](features), Rust 라이브러리는 [내부 패키지](packages)에서 다룬다. HTTP 호출·응답을 수정하려면 [로컬 API](api)를 참고한다. 앱 간 공유 계약은 [문서 모델](reference--data-models)에 모은다.

각 실행 단위의 관찰 가능한 동작은 기본 브랜치 이력이 짧아 장기간의 운영 기록을 의미하지 않는다. 실행 전제와 테스트 순서는 [시작하기](overview--getting-started)에 있다.

## 규모와 이력

2026-11-15 기준 집계 범위: src/·server/·desktop/의 구현 파일과 웹·API·네이티브 검사 파일. 구현 22개·관련 테스트 9개이며 테스트/구현 파일 비는 0.41이다. 파일 수 비율이지 실행 커버리지가 아니며, 교차 기능 테스트는 다른 문서와 중복 집계된다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로, 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 기준은 [코드 통계](by-the-numbers)를 참고한다.

## 주요 소스 파일

| 파일                       | 용도                         |
| -------------------------- | ---------------------------- |
| `src/main.tsx`             | React 뷰어 진입점            |
| `server/index.mjs`         | 독립 웹/API 서버 진입점      |
| `desktop/src/main.cpp`     | 네이티브 애플리케이션 진입점 |
| `desktop/server-entry.mjs` | 데스크톱 소유 서버 실행 래퍼 |
| `package.json`             | 실행·빌드·테스트 명령        |
| `scripts/dev.mjs`          | 개발 서버 두 프로세스 실행   |
| `scripts/desktop.mjs`      | Qt 빌드·실행·테스트·staging  |
