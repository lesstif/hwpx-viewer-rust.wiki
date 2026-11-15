# Rust 파서

최근 기여자: KwangSeob

Rust 파서는 비신뢰 HWPX 바이트를 검증하고 완전한 원본 `text`와 표시용 `blocks`를 함께 만든다. ZIP/XML·문서 순서는 `parser/src/lib.rs`, 구조와 선택 자원의 해석은 세 하위 모듈이 담당하며, Node worker에는 작은 WASM 호출 규약만 노출한다.

## 목적과 구조

| 추상화                       | 책임                                             | 구현 위치                  |
| ---------------------------- | ------------------------------------------------ | -------------------------- |
| `extract`·`Document`·`Error` | 패키지 검증, 처리 순서, 성공·실패 결과           | `parser/src/lib.rs`        |
| `xml`·`XmlEvent`             | namespace를 해석하는 공통 XML 검증·방문          | `parser/src/lib.rs`        |
| `Styles`                     | 헤더의 글자·문단·상자·이름 있는 스타일 참조      | `parser/src/formatting.rs` |
| `Builder`·`Block`            | 이벤트에서 문단·표·이미지 위치·페이지 경계 구성  | `parser/src/table.rs`      |
| `Resolver`                   | 내장 이미지 경로·헤더·예산 검증과 중복 참조 통합 | `parser/src/images.rs`     |
| `json`·`wasm`                | JSON 직렬화와 할당 소유권 경계                   | `parser/src/lib.rs`        |

공개 네이티브 진입점은 `extract(bytes: &[u8])`이다. `Document`는 원문·버전·블록·이미지·경고를 보유한다. `format: "HWPX"`와 `pageCount: null`은 성공 JSON을 만들 때 추가되며, 페이지 수를 섹션 개수로 추측하지 않는다. 전체 필드는 [문서 모델](reference--data-models)을 참고한다.

```mermaid
graph TD
    Input["문서 바이트"] --> Zip["ZIP·형식·전체 예산 검사"]
    Zip --> Meta["버전·목록·본문 순서 해석"]
    Meta --> Header["서식 정의 읽기"]
    Header --> Section["섹션 XML 순회"]
    Section --> Plain["원문 문자열 누적"]
    Section --> Blocks["구조 블록 구성"]
    Blocks --> Assets["내장 이미지 해석"]
    Plain --> Json["호환 JSON 생성"]
    Assets --> Json
    Json --> Host["작업 호스트로 반환"]
```

## ZIP 검증과 본문 순서

`extract`는 확장자 대신 `PK\x03\x04` 시그니처와 ZIP 내부 `mimetype`의 정확한 바이트 `application/hwp+zip`을 확인한다. 모든 항목의 암호화 플래그·선언된 압축 해제 크기·이름 중복을 본문 처리 전에 검사한다. 서버 파일시스템으로 ZIP을 풀지 않고 `ZipArchive<Cursor<&[u8]>>`에서 선택 항목만 메모리로 읽는다.

1. `version.xml`이 있으면 네 숫자 필드 `major`·`minor`·`micro`·`buildNumber`를 해석한다. 각 필드는 1~10자리 ASCII 숫자여야 하며, 없거나 유효하지 않은 버전 값은 `Unknown`이다. XML 자체가 손상된 경우까지 무시하는 것은 아니다.
2. `Contents/content.hpf`가 있으면 OPF `manifest`와 `spine`을 읽는다. `manifest`는 뒤의 이미지 해석에도 사용한다.
3. `spine`이 있으면 `itemref` 순서에서 `Contents/sectionN.xml`에 해당하는 본문을 선택한다. 참조 누락·중복 본문·외부 또는 순회 경로·비어 있는 본문 순서는 `corrupt`다. 잘못된 `spine`을 무시하고 재정렬하지 않는다.
4. `content.hpf` 또는 `spine`이 없으면 ZIP 이름에서 `Contents/sectionN.xml`을 찾아 `N`의 수치 순서로 정렬한다. `section10.xml`을 `section2.xml`보다 먼저 두는 문자열 정렬이 아니다.
5. `Contents/header.xml`을 먼저 해석하고, 선택한 섹션 순서로 원문과 블록을 누적한다.

`spine` 경로는 선행 `./` 하나를 제거한 뒤 아카이브 루트의 `Contents/` 경로나 `Contents/`에 대한 상대 경로로 처리한다. 이미지에는 이보다 별도의 엄격한 [자원 경로 정책](packages--parser--images)이 적용된다.

## XML 검증과 원문 보존

공통 `xml`은 **읽는 XML 항목마다** UTF-8, 단일 루트, 닫는 이름, namespace 바인딩을 검사한다. XML 선언에 인코딩이 있으면 UTF-8이어야 한다. DTD와 사용자 정의 엔터티는 거부하고, 미리 정의된 엔터티·숫자 문자 참조·CDATA는 텍스트로 처리한다. 접두사 `hp` 같은 문자열이 아니라 해석된 namespace URI와 로컬 이름을 사용한다.

본문 루트는 section namespace의 `sec`이어야 한다. 원문에는 문단 내부 `t`의 문자열을 공백 제거 없이 붙이고, 모든 문단 종료 시 `\n`을 추가한다. 중첩 표의 텍스트도 XML에서 만난 순서로 들어간다. 본문이 아닌 메타데이터 문자열을 전부 수집하는 방식은 아니다.

| 본문 제어 요소            | 원문에 추가하는 값 |
| ------------------------- | ------------------ |
| `tab`                     | `\t`               |
| `lineBreak`               | `\n`               |
| `nbSpace`                 | `U+00A0`           |
| `fwSpace`                 | `U+3000`           |
| 빈 문단의 종료            | `\n`               |
| 이미지·명시적 페이지 경계 | 별도의 문자 없음   |

제어 요소의 문자 변환은 텍스트 영역 안에서만 적용된다. 페이지 경계는 `pageBreakBefore` 또는 `pageBreak` 블록으로 보존한다. 표·이미지가 문단을 나누어도 원문을 다시 블록에서 합성하지 않는다. 브라우저가 구조와 원문의 일치 여부를 검사하는 이유와 폴백은 [서식과 레이아웃](features--formatting), 원문 좌표를 쓰는 검색은 [문서 검색](features--search)에 있다.

## 공통 예산과 오류

| 검사                       | 허용 상한·범위                                     | 초과·위반 결과                              |
| -------------------------- | -------------------------------------------------- | ------------------------------------------- |
| 입력 바이트                | 50 MiB = 52,428,800바이트                          | `too_large`                                 |
| ZIP 항목 수                | 4,096개                                            | `limit`                                     |
| 선언된 압축 해제 크기 합계 | 100 MiB = 104,857,600바이트. 읽지 않는 항목도 포함 | `limit`                                     |
| 개별 일반 항목 읽기        | 100 MiB, 선언 크기와 실제 읽은 크기도 비교         | 초과는 `limit`, 크기 불일치는 `corrupt`     |
| XML 요소                   | 읽은 버전·목록·헤더·섹션 전체 누적 500,000개       | `limit`                                     |
| XML 중첩 깊이              | 항목마다 최대 128단계                              | `limit`                                     |
| WASM 선형 메모리           | 512 MiB = 536,870,912바이트                        | 메모리 증가 실패·트랩 등은 호스트 오류 경로 |

형식 불일치에는 `unsupported`, 암호화에는 `password`, 손상에는 `corrupt`를 사용한다. `Error`는 `error`와 `message`로 직렬화된다. 선택 서식·이미지의 미지원은 경고와 기본 표시로 처리할 수 있지만, 자원 예산 초과는 부분 성공이 아닌 실패다. 표·서식·이미지별 예산은 각 하위 문서, 전체 신뢰 경계는 [입력 보안](security)에 모아져 있다.

## WASM 호출과 메모리 소유권

`parser/Cargo.toml`은 Rust 2021과 `cdylib`·`rlib`를 사용한다. 일반 ZIP/XML 라이브러리인 `zip 2.4`·`quick-xml 0.38`로 구현하며 기존 HWP/HWPX 파싱 라이브러리를 추가하지 않는다.

| 내보낸 함수              | 계약                                                                                |
| ------------------------ | ----------------------------------------------------------------------------------- |
| `allocate(len: u32)`     | 정확한 길이의 초기화된 바이트 할당을 만들고 포인터 반환                             |
| `parse(ptr, len) -> u64` | 입력을 빌려 읽고 결과 JSON의 새 할당 반환. 상위 32비트는 길이, 하위 32비트는 포인터 |
| `release(ptr, len)`      | 해당 포인터·원래 길이의 할당 해제                                                   |

`server/parser-worker.mjs`는 빈 import 객체로 새 WASM 인스턴스를 만들고 입력을 복사한 뒤 `parse`를 호출한다. 반환값은 JavaScript `BigInt`로 해석하며 `packed & 0xffffffffn`이 포인터, `packed >> 32n`이 길이다. 호출 후의 `memory.buffer`로 출력 뷰를 새로 만들고 엄격한 UTF-8 디코딩·JSON 파싱을 수행한다.

정상 경로에서는 입력과 출력을 각각 한 번씩 해제한다. 이 ABI는 `unsafe` 포인터 연산을 사용하므로 호스트가 임의 포인터·잘못된 길이·이중 해제를 전달해도 안전한 일반 API는 아니다. 예외 경로는 `corrupt` 응답을 보내며, 요청별 worker 종료가 인스턴스를 정리한다. 512 MiB는 WASM **선형 메모리** 한도이지 Node 전체 프로세스 메모리 한도가 아니다. HTTP 기한과 worker 수명은 [로컬 서버](applications--server)에서 다룬다.

## 변경 시작점과 확인 기준

- 새 XML 요소: `section_with_styles`의 문자 추출과 `Builder`의 구조 처리를 함께 검토하고 기존 `text`를 바꾸지 않는다.
- 순서·검증 변경: `parser/src/tests.rs`의 namespace·수치 정렬·spine·공백·엔터티·제한 사례부터 확인한다.
- 새 서식·이미지: [서식 해석](packages--parser--styles)과 [이미지 자원](packages--parser--images), 구조 변경은 [표 구성과 격자](packages--parser--tables)를 따른다.
- JSON·ABI 변경: `server/parser-worker.mjs`, `docs/document-model.md`와 소비자의 호환성을 함께 확인한다. `quote`는 직접 JSON 이스케이프를 수행하므로 새 문자열 필드도 같은 경로를 사용한다.

검증 명령과 실제 문서의 독립 원문 비교는 [테스트](how-to-contribute--testing)에 있다. 이 페이지는 테스트 구현을 설명하며 위키 작성 과정의 테스트 통과를 주장하지 않는다. `SPEC.md`의 Phase 2 최종 승인도 별도다.

## 규모와 이력

2026-11-15 기준 집계 범위: parser/src/의 구현 4개와 Rust 테스트 모듈 2개. 구현 4개·관련 테스트 2개이며 테스트/구현 파일 비는 0.50이다. 파일 수 비율이지 실행 커버리지가 아니며, 교차 기능 테스트는 다른 문서와 중복 집계된다. 기본 브랜치의 해당 경로 사람 작성자는 1명이고 이력이 두 커밋뿐이므로, 실제 지식 분산 정도를 판단하기에는 자료가 적다. 산정 기준은 [코드 통계](by-the-numbers)를 참고한다.

## 주요 소스 파일

| 저장소 루트 기준 경로        | 확인할 내용                             |
| ---------------------------- | --------------------------------------- |
| `parser/src/lib.rs`          | ZIP·XML·본문 순서·원문·JSON·WASM 진입점 |
| `parser/src/tests.rs`        | 기본 추출·표·손상·상한 회귀 사례        |
| `parser/src/phase2_tests.rs` | 서식·이미지·페이지 경계와 원문 불변식   |
| `parser/Cargo.toml`          | 라이브러리 형식·파싱 의존성·릴리스 설정 |
| `.cargo/config.toml`         | WASM 최대 메모리 링크 설정              |
| `server/parser-worker.mjs`   | 호스트의 ABI 호출·디코딩·정상 해제      |
| `docs/document-model.md`     | 원문과 구조를 함께 유지하는 출력 계약   |
