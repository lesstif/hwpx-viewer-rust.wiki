# 문서 데이터 모델

서버와 웹·Qt 뷰어는 같은 JSON 문서 모델을 공유한다. 완전한 원본 `text`를 표시·검색 좌표의 기준으로 유지하고, 구조·서식·이미지는 그 위에 추가되는 정보로 취급한다.

## 최상위 문서

| 필드        | 타입·계약                                                | 필수 여부                    |
| ----------- | -------------------------------------------------------- | ---------------------------- |
| `text`      | 문서 순서와 공백을 보존한 완전한 추출 문자열             | 필수                         |
| `format`    | 검증 후 `"HWPX"`                                         | 필수                         |
| `version`   | 문자열, 알 수 없으면 `"Unknown"`                         | 필수                         |
| `pageCount` | `null`; 명시적 나눔만으로 실제 페이지 수를 계산하지 않음 | 필수                         |
| `blocks`    | 문서 순서의 `Block[]`                                    | TypeScript 소비자에서는 선택 |
| `images`    | `Record<string, ImageAsset>`                             | 선택                         |
| `warnings`  | 비치명 경고 문자열 배열                                  | 선택                         |

원본 계약은 `docs/document-model.md`, 소비자 타입과 구조 검사는 `src/model.ts`다. 현재 추출 응답의 구조화 본문과 별개로 `ViewerDocument.blocks`는 선택 필드이므로 기존·비호환 응답에 구조가 있다고 가정하지 않는다. 오류 응답은 성공 문서가 아니라 `error`·`message` 형태이며 HTTP 조건은 [문서 추출](api--extraction)에 있다.

`mapLayout`은 문단을 원본 `text`에서 순서대로 찾고 건너뛴 부분과 마지막 잔여 부분이 공백인지 검사한다. 깊이·노드·표 격자도 검사하며, 유효하지 않으면 렌더러는 일부 구조가 아니라 원문 전체로 폴백한다. 근거는 `src/model.ts`, `src/document.tsx`다.

## 블록과 표

| `type`      | 필수 정보                                                      | 선택 정보                                              |
| ----------- | -------------------------------------------------------------- | ------------------------------------------------------ |
| `paragraph` | `text`                                                         | `runs: { text, style? }[]`, `style`, `pageBreakBefore` |
| `table`     | `columnCount`, `caption: Block[]`, `rows: { cells: Cell[] }[]` | `style`, `columnWidths`                                |
| `image`     | 판별자만 필수                                                  | `imageId`, `width`, `height`, `alt`, `warning`         |
| `pageBreak` | 판별자만 존재                                                  | 없음                                                   |

`Cell`의 필수 필드는 `column`, `rowSpan`, `colSpan`, `blocks`이며 `style`은 선택이다. `column`은 0부터 시작한다. caption과 셀 내부에도 블록이 들어가므로 여러 문단·중첩 표를 보존하며, span과 좌표로 병합·희소 배치를 표현한다. 근거는 `src/model.ts`, `parser/src/table.rs`다.

run은 문자열을 합쳤을 때 문단 `text`와 공백까지 같아야 한다. 렌더러는 일치하지 않는 run 목록 대신 문단 전체를 사용한다. `pageBreakBefore`와 `pageBreak`는 서식 보기의 시각 경계이며 원본 `text`에 새 문자를 삽입하지 않는다. 근거는 `docs/document-model.md`, `src/document.tsx`다.

## 서식 단위와 타입

구조 응답의 기하 수치는 **문서 확대 100% 기준 CSS px**다. 단, `lineHeight`는 무단위 배수이고 `lineHeightPx`는 px다. 확대는 렌더러가 문서 영역에 적용하며 앱 컨트롤이나 브라우저 확대와 구분한다. 근거는 `docs/document-model.md`, `src/document.tsx`다.

| 타입             | 지원 필드                                                                                                                                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TextStyle`      | `fontFamily`, `fontSize`, `bold`, `italic`, `underline`, `color`                                                                                     |
| `ParagraphStyle` | `textAlign`(`left`·`center`·`right`·`justify`), `marginLeft`, `marginRight`, `marginTop`, `marginBottom`, `textIndent`, `lineHeight`, `lineHeightPx` |
| `BoxStyle`       | `width`, `backgroundColor`, 네 방향 `padding*`·`border*`, `verticalAlign`(`top`·`middle`·`bottom`)                                                   |
| `Border`         | 필수 `width`, `color`, `style`(`solid`·`dashed`·`dotted`·`double`·`none`)                                                                            |

각 스타일 필드는 선택이며 누락 시 기본 표시와 설치 글꼴 폴백을 사용한다. 문서가 제공한 CSS 선언문을 받는 모델이 아니라 개별 타입 값이며, 렌더링 시 재검증한다. 근거는 `src/model.ts`, `src/styles.ts`; HWPX 내부 참조 해석은 `parser/src/formatting.rs`다. [서식과 레이아웃](features--formatting)도 참고한다.

## 이미지 자원

`images[imageId]`의 `ImageAsset`은 필수 `mimeType`, `data`, `width`, `height`로 구성된다. MIME은 `image/png`·`image/jpeg`·`image/bmp` 중 하나이고 `data`는 **URL이 아닌 base64 바이트**다. 이때 크기는 원본 픽셀 치수이고, image 블록의 `width`·`height`는 표시 치수다.

동일한 내장 자원은 한 번 직렬화하고 블록이 ID로 참조한다. 자원이 누락되거나 거부되면 사용 가능한 `imageId` 없이 경고·대체 표시를 사용하며 원래 href를 외부에서 가져오지 않는다. 선택 자원의 경고와 안전 예산 초과로 인한 열기 실패를 혼동하지 않는다. 근거는 `docs/document-model.md`, `parser/src/images.rs`, `src/images.ts`다. 예산·경로 검증은 [이미지 파서](packages--parser--images)에 있다.

## 최근 파일 저장 모델

`RecentFile`은 필수 `id: string`, `name: string`, `size: number`, `lastModified: number`, `bytes: ArrayBuffer`다. `id`는 `JSON.stringify([name, size, lastModified])`이므로 내용 해시나 파일 경로가 아니다. 근거는 `src/recent.ts`다.

IndexedDB 이름은 `hwpx-reader`, 버전은 1, object store는 `recent`, 목록 key는 `files`다. 읽을 때 최대 5개, 50 MiB 이하의 안전한 정수 크기, 바이트 길이 일치, ID 일치를 검증한다. 성공한 최근 열기 목록을 `src/main.tsx`가 갱신하고 직렬 저장한다. 서버의 메모리 전용 업로드 처리와 달리 실제 문서 바이트가 브라우저·Qt 프로필에 남으므로 [열기와 최근 파일](features--open-and-recent)을 참고한다.

## 검색 좌표와 결과

| 타입·상수        | 계약                                                                             |
| ---------------- | -------------------------------------------------------------------------------- |
| `Match`          | `{ start, end }`, 원본 `text`의 UTF-16 코드 유닛 기준 반열린 구간 `[start, end)` |
| `SearchOptions`  | `ignoreCase`, `ignoreSpace` 불리언                                               |
| `SearchResult`   | `matches`, 정확한 전체 건수 `total`, 저장 상한 도달 여부 `limited`               |
| `MAX_QUERY`      | 정규화 전 검색어 최대 2,048 UTF-16 코드 유닛                                     |
| `MAX_HIGHLIGHTS` | 강조·이동용 저장 결과 최대 10,000개; 전체 건수 계산은 계속                       |

`src/search.ts`는 소문자 확장·서로게이트 쌍을 원본 Unicode 스칼라의 시작과 끝에 다시 매핑하고, 원문에서 겹치지 않는 결과를 반환한다. `ignoreSpace`는 양쪽의 Unicode 공백과 `U+FEFF`를 제거하며 NFC/NFKC 정규화나 정규식 검색을 뜻하지 않는다. 표 caption·셀·문단 사이를 포함한 검색의 기준은 항상 원본 `text`이고 이미지 픽셀은 검색하지 않는다. 자세한 취소·응답성 흐름은 [문서 검색](features--search)에 있다.
