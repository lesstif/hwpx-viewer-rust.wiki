# 로컬 API

이 API는 같은 기기의 HWPX 뷰어가 문서 바이트를 추출하기 위한 루프백 HTTP 인터페이스다. 사용자 계정·원격 업로드 서비스·작업 저장소를 제공하지 않으며, Qt의 비공개 준비 확인은 일반 추출 API와 별개다.

## 제공 표면

| 요청                      | 용도와 결과                                                                   |
| ------------------------- | ----------------------------------------------------------------------------- |
| `POST /api/extract`       | 원시 HWPX 바이트를 JSON 문서 모델로 변환한다. [문서 추출](api--extraction) 참고 |
| `GET /`, `HEAD /`         | 빌드된 `dist/index.html`을 제공한다. 성공 시 200이며 HEAD에는 본문이 없다.    |
| 정적 자산의 `GET`, `HEAD` | `dist/` 내부의 파일을 제공한다. 누락·경로 거부·디코딩 실패는 404다.           |
| 그 밖의 `/api/` 시작 URL  | 404와 `{"error":"not_found"}`를 반환한다.                                     |
| 그 밖의 정적 경로 메서드  | GET·HEAD가 아니면 405와 `{"error":"method"}`를 반환한다.                      |
| `GET /__desktop_health`   | Qt가 소유 서버를 확인하는 비공개 절차다. 일반 웹 실행에는 별도 처리기가 없다. |

라우팅은 먼저 공통 요청 정책을 검사한다. 따라서 허용되지 않은 Host·Origin·Fetch Metadata는 경로가 존재하는지와 관계없이 403이다. 추출 경로는 `req.url === "/api/extract"`로 비교하므로 `/api/extract/`나 `/api/extract?x=1`은 추출 요청이 아니라 404다.

`server/index.mjs`의 직접 실행은 `127.0.0.1:3101`에만 바인딩한다. 개발 모드의 `127.0.0.1:3100`은 Vite가 제공하고 `/api`를 3101로 프록시한다. Host에 IPv6 루프백을 허용하는 것과 서버가 IPv6에서 수신하는 것은 다르다.

## 공통 요청 정책

| 항목             | 실제 판정                                                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `Host`           | `127.0.0.1`, `localhost`, `[::1]`만 허용한다. 포트 생략 또는 1~65535의 1~5자리 숫자 포트를 허용하며 임의 도메인은 거부한다. |
| `Origin`         | 없으면 통과한다. 있으면 `http://`와 위 세 호스트, 포트 3100 또는 3101로 만든 여섯 값 중 하나와 정확히 일치해야 한다.        |
| `Sec-Fetch-Site` | `cross-site`와 `same-site`를 거부한다. 이 구현은 두 값의 거부 목록이지 모든 가능한 값을 열거한 허용 목록은 아니다.          |

허용 실패는 403·`forbidden`이다. CORS 허용 헤더나 별도 OPTIONS 성공 경로는 없으며, 정책을 통과한 `/api/extract`의 OPTIONS도 405다. 브라우저의 출처 방어이지 사용자 인증이 아니므로 로컬 프로그램이 헤더를 구성해 호출하는 것을 막는 인증 계약으로 해석하지 않는다. 위협 경계와 CSP는 [입력 보안](security)에 있다.

## 응답과 캐시

일반 API 응답은 `Content-Type: application/json; charset=utf-8`, `Cache-Control: no-store`를 사용한다. 오류에는 `error`가 있고 보통 `message`도 있지만, 경로·메서드 오류 일부에는 `message`가 없다. 클라이언트는 메시지의 언어나 문자열보다 HTTP 상태와 `error` 코드로 분기해야 한다.

정적 응답은 `Cache-Control: no-cache`와 실제 파일 길이를 보낸다. `.html`, `.js`, `.css`, `.svg`의 타입을 지정하고 나머지는 `application/octet-stream`으로 제공한다. 정적 파일 누락 시의 404도 JSON 오류이며 SPA 임의 경로 폴백은 없다.

공유 처리기의 응답에는 CSP, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cross-Origin-Resource-Policy: same-origin`이 붙는다. Node 자체의 HTTP 구문·수신 기한 오류까지 같은 JSON·헤더를 보장하는 것은 아니다.

## 비공개 준비 확인

`desktop/server-entry.mjs`는 Qt가 전달한 실행별 64자리 소문자 16진수 nonce를 사용한다. 다음 조건을 모두 만족할 때에만 `{"nonce":"…"}`를 200으로 반환한다.

- 정확한 `GET /__desktop_health`
- 정확한 `Host: 127.0.0.1:3101`
- 실행별 nonce와 일치하는 `X-HWPX-Desktop-Ready`
- `Origin` 헤더 없음

이 응답의 헤더는 `Content-Type: application/json`, `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`이며 공유 처리기의 전체 보안 헤더 묶음을 거치지 않는다. 조건이 맞지 않으면 별도 인증 오류를 만들지 않고 일반 라우팅으로 넘긴다. 따라서 결과는 공통 정책·메서드·정적 파일 유무에 따라 달라지며 보통 404다.

Qt는 소유 자식의 stdout 준비 공지와 이 HTTP 응답의 nonce를 모두 확인한다. 이는 **소유 프로세스의 준비 확인**이지 `/api/extract`의 인증 토큰, 사용자 인증 또는 일반 모니터링용 상태 엔드포인트가 아니다. nonce를 설정하거나 복사해 수동 운영 토큰으로 사용하지 않는다. 전체 수명은 [데스크톱 시작과 종료](applications--desktop--lifecycle)를 참고한다.

## 변경 시작점과 주요 소스

| 저장소 루트 기준 경로           | 책임                                                  |
| ------------------------------- | ----------------------------------------------------- |
| `server/index.mjs`              | `createApp`, 공통 요청 정책, HTTP 상태·헤더·정적 제공 |
| `desktop/server-entry.mjs`      | 비공개 준비 확인과 소유 서버 종료                     |
| `desktop/src/ServerProcess.cpp` | 실행별 nonce 생성과 네이티브 준비 검증                |
| `vite.config.ts`                | 개발 출처와 `/api` 프록시                             |

추출 스키마를 바꿀 때는 [문서 모델](reference--data-models), HTTP 동작을 바꿀 때는 [로컬 서버](applications--server)와 [테스트](how-to-contribute--testing)를 함께 확인한다.
