# 누구랑 이미지 제작 PRD

> 동행 유형별 공방·클래스·체험·강의 예약 사이트 **누구랑**에 들어갈 이미지 1,205장을 AI 이미지 생성 도구로 만들기 위한 요구사항 문서

| 항목 | 내용 |
|---|---|
| 문서 버전 | v1.0 (2026-12-12) |
| 작성 | 이도현 (2235020) · Claude |
| 대상 사이트 | https://dohyeon2235020.github.io/final-web/ |
| 제작 방식 | AI 이미지 생성 도구 (ChatGPT, Gemini, Midjourney 등) — 프롬프트 1개 = 이미지 1장 |
| 제작 수량 | 상품 사진 1,200장 (400개 × 3장) + 공통 이미지 5장 = **1,205장** |
| 스타일 | 따뜻한 실사 사진풍 · 작품과 손 위주 · 얼굴 없음 |

---

## 1. 배경 — 왜 이미지를 새로 만드나요?

지금 사이트의 상품 사진은 디자인 시안 사진 9장과 Openverse(CC 라이선스 공유 사진) 검색 사진 1,191장이에요. 제작 중 이미지 관련 문제가 가장 많았어요.

| 문제 | 내용 |
|---|---|
| 같은 사진 반복 | 시안 사진이 9장뿐이라 상품 400개가 돌려 썼음 → '같은 이미지 절대 금지' 규칙이 생김 |
| 상품과 맞지 않는 사진 | 검색 결과에 관계없는 사진이 섞임 (예: 치즈 클래스에 돼지 사진) |
| 열리지 않는 사진 | 1차 검색 사진 중 39장이 깨짐 |
| 사진 부족 | 옹기처럼 드문 주제는 검색 결과가 모자람 |
| 느린 로딩 | 외부 서버가 썸네일을 처음 만들 때 몇 초씩 걸림 |
| 출처 표시 부담 | CC 라이선스라 상세 페이지마다 출처·라이선스를 표시해야 함 |
| 분위기 불일치 | 사진마다 색감·구도가 달라 사이트 디자인(따뜻한 테라코타 톤)과 어울리지 않음 |

## 2. 목표와 성공 기준

- **목표:** 상품 내용과 정확히 맞고, 사이트 디자인과 같은 분위기이며, 서로 하나도 겹치지 않는 이미지를 사이트 안에 직접 넣는다.
- **성공 기준**
  1. 1,205장 모두 파일명 규칙대로 납품 (빠진 파일 0개)
  2. 같은 이미지·거의 같은 이미지 0장 (받은 뒤 이미지 비교 프로그램으로 전수 검사)
  3. 각 사진이 해당 상품의 제목·카테고리와 맞음 (검수표 기준)
  4. 얼굴·글자·로고·워터마크 0장
  5. 사이트 반영 후 외부 사진 서버 의존 0, 상품 카드 사진이 1초 안에 표시

## 3. 범위

| 구분 | 수량 | 들어가는 곳 |
|---|---|---|
| 상품 대표 사진 (`-1`) | 400장 | 목록 카드, 메인 추천·인기 상품, 상세 첫 사진, 관심 목록, 예약·완료·일정 화면 |
| 상품 과정 사진 (`-2`) | 400장 | 상세 페이지 갤러리 두 번째, 예약 완료 화면 장소 사진 |
| 상품 디테일·공간 사진 (`-3`) | 400장 | 상세 페이지 갤러리 세 번째 |
| 체험 페이지 상단 이미지 | 3장 | 체험 목록 상단 모자이크 (가족 수확 체험 · 서촌 필름 스냅 · 제주 선셋 카약) |
| 링크 공유 미리보기 | 1장 | 카카오톡·SNS에 주소를 붙였을 때 보이는 이미지 |
| 사이트 아이콘 | 1장 | 브라우저 탭 아이콘, 홈 화면 아이콘 |
| **합계** | **1,205장** | |

**범위 밖:** 로고 글자, 후기 사진(이용자가 직접 올리는 사진), 사람 얼굴이 나오는 사진

## 4. 공통 스타일 가이드

| 항목 | 기준 |
|---|---|
| 사진 느낌 | 실제로 찍은 듯한 라이프스타일 사진 (일러스트·3D 렌더링 느낌 금지) |
| 색감 | 크림(#fff8f5) 바탕 + 테라코타(#963f25)·우드·리넨 톤. 채도는 자연스럽게, 형광색 금지 |
| 빛 | 자연광 위주 (아침 창가빛, 늦은 오후 햇살, 흐린 날의 부드러운 빛 등). 강한 플래시 금지 |
| 구도 | 주제가 화면 가운데 60% 안에 들어오게. 카드에서 가장자리가 잘려도 주제가 보여야 함 |
| 사람 | **얼굴이 보이면 안 됨.** 손, 뒷모습, 멀리 있는 실루엣만 허용 |
| 동행 표현 | 손의 개수와 모습으로 표현 (아래 6장) |
| 장소 | 상품의 지역 분위기를 배경에 반영 (예: 제주 = 현무암 돌담, 북촌 = 한옥 창호) |
| 금지 | 글자·숫자·간판·로고·워터마크·실제 브랜드 제품, 얼굴, 과장된 효과(빛 번짐 과다, HDR) |

## 5. 컷 구성 규칙 — 상품 하나에 3장

| 컷 | 파일 | 공방·클래스(만들기) | 체험 | 강의 |
|---|---|---|---|---|
| ① 대표 | `{id}-1.jpg` | 완성 작품이 돋보이는 사진 | 체험 장소·장면 전체 | 강의 공간과 주제 소품 |
| ② 과정 | `{id}-2.jpg` | 동행의 손이 만드는 장면 | 사람들이 뒷모습으로 즐기는 장면 | 수강생 뒷모습·손으로 배우는 장면 |
| ③ 디테일·공간 | `{id}-3.jpg` | 재료·도구 클로즈업, 공방 분위기 | 장비·소품 클로즈업 | 책상 위 소품 클로즈업 |

같은 아이템(예: '퓨징 글라스 접시')이 여러 지역에 있어도 **지역 배경, 빛, 각도, 소품이 모두 다르게** 프롬프트를 짰어요. 1,200개 프롬프트는 문장이 하나도 같지 않아요.

## 6. 동행 표현 규칙

| 동행 | 화면 속 표현 |
|---|---|
| 2인 데이트 | 두 사람의 손이 나란히 작업, 소매 색을 맞춤 |
| 친구 모임 | 세 사람의 손이 한 테이블을 공유 |
| 가족·부모님 | 나이 든 손과 젊은 손이 함께 |
| 어린이 동반 | 아이의 작은 손을 어른 손이 도와줌 (아이 얼굴은 절대 나오지 않게) |

## 7. 기술 규격

| 항목 | 기준 |
|---|---|
| 비율·크기 | 상품·체험 이미지 **4:3 가로, 1600×1200px 이상** (도구가 다른 크기를 주면 4:3에 가장 가까운 크기로) · 공유 이미지 1200×630 · 아이콘 512×512 |
| 형식 | JPG (아이콘만 PNG, 배경 투명 또는 크림색) |
| 색 공간 | sRGB |
| 용량 | 원본 그대로 주세요. 사이트용 압축(장당 약 200KB 이하, WebP 변환)은 받은 뒤 제가 해요 |
| 파일명 | `{상품ID}-{컷번호}.jpg` (예: `ws-001-1.jpg`, `ws-001-2.jpg`, `ws-001-3.jpg`) · 공통 이미지는 부록 A의 이름 |
| 폴더 | `products/workshop/`, `products/class/`, `products/experience/`, `products/lecture/`, `common/` |

## 8. AI 도구 사용 방법

1. **프롬프트 1개로 1장만** 만들어요. 한 번에 여러 장(그리드)으로 나오면 가장 맞는 1장만 고르고 나머지는 쓰지 않아요.
2. 프롬프트는 부록의 영어 문장을 **그대로 복사**해요. 문장 끝의 금지 문구(No faces, no text…)를 지우지 마세요.
3. 도구에서 비율을 고를 수 있으면 **4:3**(공유 이미지는 1.91:1 또는 16:9, 아이콘은 1:1)으로 맞춰요.
4. 얼굴·글자·로고가 생기거나 상품과 다르게 나오면 **같은 프롬프트로 다시 생성**해요. 두 번 넘게 실패하면 그 파일명을 따로 적어 주세요. 제가 프롬프트를 고쳐 드릴게요.
5. 비슷한 상품을 연달아 만들 때 이전 결과를 참고 이미지로 넣지 마세요. 서로 닮아져 '같은 이미지 금지'에 걸릴 수 있어요.
6. **이용 약관 확인:** 쓰는 도구가 만든 이미지를 웹사이트·과제 발표에 써도 되는지 확인해 주세요. 도구 이름은 README와 사이트 하단에 'AI 생성 이미지(도구명)'로 표시할게요.

## 9. 우선순위와 일정

발표 PPT 캡처와 시연 영상에 먼저 나오는 상품부터 만들면 좋아요.

| 순서 | 대상 | 수량 |
|---|---|---|
| 1순위 | 공통 이미지 5장 + 메인 대표·추천·인기 상품, 데모 계정 예약 상품 17개: `ws-001`, `ws-002`, `ws-003`, `ws-004`, `ws-005`, `ws-006`, `cl-001`, `cl-002`, `ex-001`, `cl-007`, `cl-065`, `ex-033`, `ex-031`, `lc-032`, `ex-019`, `lc-020`, `cl-031` | 5 + 51장 |
| 2순위 | 나머지 공방·클래스 | 약 150개 × 3 |
| 3순위 | 나머지 체험·강의 | 약 230개 × 3 |

1순위만 먼저 보내 주셔도 제가 바로 사이트에 반영하고, 나머지는 받는 대로 이어서 넣을게요. 나머지 상품은 기존 Openverse 사진이 그대로 보이다가 새 사진으로 바뀌어요.

## 10. 검수 기준

**보내기 전 (직접 확인)**
- [ ] 파일명과 폴더가 규칙대로인가
- [ ] 얼굴, 글자, 로고, 워터마크가 없는가
- [ ] 사진이 상품 제목·카테고리와 맞는가 (예: 도자기 상품인데 유리 작품이 나오지 않았는가)
- [ ] 손가락 수·손 모양이 자연스러운가 (AI가 자주 틀리는 부분)
- [ ] 4:3 가로 비율인가

**받은 뒤 (제가 자동 검사)**
- 개수·파일명 대조 (1,205개 목록과 비교)
- 크기·비율·형식 확인
- 이미지 비교 프로그램으로 같은 사진·거의 같은 사진 전수 검사 → 걸리면 해당 파일명을 알려 드림
- 사이트에 넣은 뒤 카드·상세·완료 화면에서 잘림 확인

## 11. 납품 방법

- 7장의 폴더 구조 그대로 **zip 파일**로 묶어 이 대화에 올려 주세요. 용량이 크면 1순위 / 공방·클래스 / 체험·강의로 나눠도 돼요.
- 다시 만들어야 하는 파일이 있으면 파일명만 목록으로 알려 주세요.

## 12. 사이트 반영 계획 (받은 뒤 제가 할 일)

1. 이미지 압축(WebP + JPG 대체 파일)과 크기 맞춤 → 저장소 `images/products/…` 에 넣기
2. `data.js`의 사진 주소를 사이트 안 파일로 바꾸기 (Openverse 주소·출처 데이터 제거)
3. 상세 페이지의 'Openverse 출처' 표시를 'AI 생성 이미지' 안내로 바꾸고, 푸터·README 사진 설명 수정
4. 체험 페이지 상단 3장, 공유 미리보기(og:image), 사이트 아이콘(favicon) 연결
5. 상품 DB(엑셀·마크다운)의 사진 칸 갱신
6. 전체 화면 확인 → GitHub에 올리기 → 실제 사이트 확인

---

## 부록 A. 공통 이미지 프롬프트 (5장)

### `common/exp-banner-farm.jpg`
- 용도: 체험 페이지 상단 모자이크 ① '가족 수확 체험'
- 크기: 1600×1200
```
A sunlit Korean strawberry greenhouse with rows of ripe red strawberries and a rustic wooden harvest box half full, a family seen only from behind in the distance, warm morning light, cinematic editorial tone. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
```

### `common/exp-banner-film.jpg`
- 용도: 체험 페이지 상단 모자이크 ② '서촌 필름 스냅'
- 크기: 1600×1200
```
A vintage film camera and two rolls of film on a low wooden table inside a traditional hanok room in Seochon, Seoul, paper doors and warm linen textures, soft earthy palette, afternoon light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
```

### `common/exp-banner-kayak.jpg`
- 용도: 체험 페이지 상단 모자이크 ③ '제주 선셋 카약'
- 크기: 1600×1200
```
A clear transparent kayak floating on calm emerald water off the basalt coast of Aewol, Jeju at golden sunset, warm amber reflections and gentle ripples, nobody in the kayak. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
```

### `common/og-share.jpg`
- 용도: 링크 공유 미리보기(카카오톡·SNS) 배경 — 글자는 나중에 사이트에서 얹음
- 크기: 1200×630
```
A warm flat lay of four handmade crafts arranged in a row on a cream linen table: a small ceramic cup, a silver ring, a sprig of flowers and a wooden spoon, generous empty space on the left half for a title, soft daylight, terracotta accents, photorealistic, 1.91:1 wide landscape. No faces, no text, no letters, no logos, no watermark.
```

### `common/icon-512.png`
- 용도: 사이트 아이콘(파비콘·앱 아이콘) 원본
- 크기: 512×512
```
A simple flat vector app icon: two overlapping rounded speech-bubble shapes forming a heart in the middle, terracotta (#963f25) and soft coral on a cream (#fff8f5) background, minimal, centered, generous padding, no gradients, no text, no letters.
```

## 부록 B. 상품별 프롬프트 (400개 × 3장 = 1,200장)

각 상품 아래 세 줄을 순서대로 AI 도구에 넣고, 결과를 표시된 파일명으로 저장해 주세요. ⭐ 표시는 1순위 상품이에요.

### B-1. 공방 (100개 · `products/workshop/`)

#### 공방 · 도자기

**ws-001 ⭐ — [성수] 백자 물레 성형 커플 도자기 클래스** · 2인 데이트 · 서울 성수

- `ws-001-1.jpg` (대표): A pair of freshly thrown white porcelain cups and a small vase drying on a wooden ware board on a pale concrete tabletop with a stack of kraft paper, eye-level close view, in an industrial red-brick loft studio in Seongsu, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-001-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, shaping wet white porcelain clay on a spinning potter's wheel, candid documentary angle, for two, in an industrial red-brick loft studio in Seongsu, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-001-3.jpg` (디테일·공간): Wet clay, wooden ribs, sponges and a wire cutter beside a potter's wheel, corner view of the room, workshop details in an industrial red-brick loft studio in Seongsu, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-003 ⭐ — [연남] 1:1 밀착 핸드빌딩 & 전동 물레 원데이 2개 작품 완성반** · 2인 데이트·친구 모임 · 서울 연남

- `ws-003-1.jpg` (대표): Two handmade ceramic pieces, a textured hand-built bowl and a wheel-thrown mug on a white ceramic tile counter with a sprig of eucalyptus, side view with negative space on the left, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-003-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pinching and coiling clay into a bowl on a small banding wheel, over-the-shoulder view, for two, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-003-3.jpg` (디테일·공간): A cut block of grey stoneware clay, a rolling pin and texture stamps, flat lay arrangement, workshop details in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-007 — [판교] 입문 분청 화분 만들기** · 가족·부모님 · 경기 판교

- `ws-007-1.jpg` (대표): A buncheong-style ceramic plant pot with white slip brushwork holding a small succulent on a light oak table with a stack of kraft paper, top-down flat lay, in a modern bright studio in Pangyo with large glass windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-007-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, brushing white slip onto a grey clay plant pot, side view, for parents and grown-up children, in a modern bright studio in Pangyo with large glass windows, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-007-3.jpg` (디테일·공간): White slip, wide hake brushes and leather-hard clay pots, corner view of the room, workshop details in a modern bright studio in Pangyo with large glass windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-013 — [보정동] 소규모 백자 찻잔 빚기** · 어린이 동반·2인 데이트 · 경기 보정동

- `ws-013-1.jpg` (대표): A set of minimalist white porcelain teacups beside a teapot on a pale concrete tabletop with a stack of kraft paper, slightly elevated angle, in a cafe-street studio in Bojeong-dong with white walls, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-013-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, shaping a small porcelain teacup on the wheel, candid documentary angle, for a child and parent, in a cafe-street studio in Bojeong-dong with white walls, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-013-3.jpg` (디테일·공간): Porcelain clay, a trimming tool and small teacups waiting to be fired, wide shot of the space, workshop details in a cafe-street studio in Bojeong-dong with white walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-019 — [신사] 힐링 캐릭터 도자기 소품** · 2인 데이트 · 서울 신사

- `ws-019-1.jpg` (대표): Cute handmade ceramic character figurines and a small dish on a cream linen cloth with a sprig of dried lavender, side view with negative space on the left, in a chic minimal studio near Sinsa-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-019-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, sculpting a tiny clay animal figurine with a modeling tool, over-the-shoulder view, for two, in a chic minimal studio near Sinsa-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-019-3.jpg` (디테일·공간): Small clay balls, modeling tools and underglaze paints, close-up with blurred background, workshop details in a chic minimal studio near Sinsa-dong, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-025 — [영도] 원데이 백자 찻잔 빚기** · 가족·부모님·어린이 동반 · 부산 영도

- `ws-025-1.jpg` (대표): A set of minimalist white porcelain teacups beside a teapot on a natural canvas apron spread on the table with a stack of kraft paper, low angle hero shot, in a harbor-view studio in Yeongdo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-025-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, shaping a small porcelain teacup on the wheel, side view, for a child and parent, in a harbor-view studio in Yeongdo, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-025-3.jpg` (디테일·공간): Porcelain clay, a trimming tool and small teacups waiting to be fired, close-up with blurred background, workshop details in a harbor-view studio in Yeongdo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-031 — [헤이리] 오후 커플 도자기 접시** · 2인 데이트·친구 모임 · 경기 헤이리

- `ws-031-1.jpg` (대표): Two hand-painted ceramic plates with matching patterns on a cream linen cloth with a sprig of dried lavender, eye-level close view, in an artistic village studio in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-031-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, painting a pattern onto a bisque ceramic plate with underglaze, side view, for two, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-031-3.jpg` (디테일·공간): Bisque plates, underglaze colors and fine brushes, wide shot of the space, workshop details in an artistic village studio in Heyri with concrete architecture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-037 — [안동] 힐링 백자 찻잔 빚기** · 친구 모임·어린이 동반 · 경북 안동

- `ws-037-1.jpg` (대표): A set of minimalist white porcelain teacups beside a teapot on a rattan placemat with a folded linen napkin, slightly elevated angle, in a traditional studio in Andong with old wooden furniture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-037-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, shaping a small porcelain teacup on the wheel, over-the-shoulder view, for a child and parent, in a traditional studio in Andong with old wooden furniture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-037-3.jpg` (디테일·공간): Porcelain clay, a trimming tool and small teacups waiting to be fired, corner view of the room, workshop details in a traditional studio in Andong with old wooden furniture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-043 — [판교] 오후 캐릭터 도자기 소품** · 친구 모임 · 경기 판교

- `ws-043-1.jpg` (대표): Cute handmade ceramic character figurines and a small dish on a natural canvas apron spread on the table with a sprig of dried lavender, side view with negative space on the left, in a modern bright studio in Pangyo with large glass windows, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-043-2.jpg` (과정): Close view of three friends' hands sharing the table, sculpting a tiny clay animal figurine with a modeling tool, close-up on the hands, for a group of friends, in a modern bright studio in Pangyo with large glass windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-043-3.jpg` (디테일·공간): Small clay balls, modeling tools and underglaze paints, shelf-level view, workshop details in a modern bright studio in Pangyo with large glass windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-049 — [평창] 스페셜 커플 도자기 접시** · 2인 데이트·어린이 동반 · 강원 평창

- `ws-049-1.jpg` (대표): Two hand-painted ceramic plates with matching patterns on a pale concrete tabletop with a ceramic bud vase, low angle hero shot, in a mountain cabin studio in Pyeongchang with pine trees outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-049-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a pattern onto a bisque ceramic plate with underglaze, close-up on the hands, for a child and parent, in a mountain cabin studio in Pyeongchang with pine trees outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-049-3.jpg` (디테일·공간): Bisque plates, underglaze colors and fine brushes, flat lay arrangement, workshop details in a mountain cabin studio in Pyeongchang with pine trees outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-055 — [양평] 소규모 커플 도자기 접시** · 2인 데이트·어린이 동반 · 경기 양평

- `ws-055-1.jpg` (대표): Two hand-painted ceramic plates with matching patterns on a terracotta-colored tray with a sprig of dried lavender, slightly elevated angle, in a countryside studio in Yangpyeong by the river, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-055-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a pattern onto a bisque ceramic plate with underglaze, candid documentary angle, for a child and parent, in a countryside studio in Yangpyeong by the river, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-055-3.jpg` (디테일·공간): Bisque plates, underglaze colors and fine brushes, corner view of the room, workshop details in a countryside studio in Yangpyeong by the river, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-061 — [군산] 원데이 캐릭터 도자기 소품** · 어린이 동반 · 전북 군산

- `ws-061-1.jpg` (대표): Cute handmade ceramic character figurines and a small dish on a rattan placemat with a stack of kraft paper, slightly elevated angle, in a modern-history street studio in Gunsan with old wooden windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-061-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, sculpting a tiny clay animal figurine with a modeling tool, candid documentary angle, for a child and parent, in a modern-history street studio in Gunsan with old wooden windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-061-3.jpg` (디테일·공간): Small clay balls, modeling tools and underglaze paints, corner view of the room, workshop details in a modern-history street studio in Gunsan with old wooden windows, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-067 — [전포] 스페셜 핸드빌딩 그릇 세트** · 2인 데이트·가족·부모님 · 부산 전포

- `ws-067-1.jpg` (대표): A set of hand-built stoneware bowls in earthy glazes on a white ceramic tile counter with a sprig of dried lavender, three-quarter view, in a trendy cafe-street studio in Jeonpo, Busan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-067-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, rolling a clay slab and forming a bowl, close-up on the hands, for two, in a trendy cafe-street studio in Jeonpo, Busan, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-067-3.jpg` (디테일·공간): A rolling pin, slab guides and paper templates on canvas, shelf-level view, workshop details in a trendy cafe-street studio in Jeonpo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-073 — [제주 애월] 원데이 분청 화분 만들기** · 어린이 동반 · 제주 제주 애월

- `ws-073-1.jpg` (대표): A buncheong-style ceramic plant pot with white slip brushwork holding a small succulent on a terracotta-colored tray with a sprig of dried lavender, low angle hero shot, in a Jeju Aewol studio with ocean view and basalt stone walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-073-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, brushing white slip onto a grey clay plant pot, top-down view of the work surface, for a child and parent, in a Jeju Aewol studio with ocean view and basalt stone walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-073-3.jpg` (디테일·공간): White slip, wide hake brushes and leather-hard clay pots, flat lay arrangement, workshop details in a Jeju Aewol studio with ocean view and basalt stone walls, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-079 — [순천] 정규 분청 화분 만들기** · 친구 모임 · 전남 순천

- `ws-079-1.jpg` (대표): A buncheong-style ceramic plant pot with white slip brushwork holding a small succulent on a terracotta-colored tray with a ceramic bud vase, three-quarter view, in a garden-side studio in Suncheon with reeds, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-079-2.jpg` (과정): Close view of three friends' hands sharing the table, brushing white slip onto a grey clay plant pot, medium shot across the table, for a group of friends, in a garden-side studio in Suncheon with reeds, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-079-3.jpg` (디테일·공간): White slip, wide hake brushes and leather-hard clay pots, corner view of the room, workshop details in a garden-side studio in Suncheon with reeds, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-085 — [속초] 정규 캐릭터 도자기 소품** · 2인 데이트 · 강원 속초

- `ws-085-1.jpg` (대표): Cute handmade ceramic character figurines and a small dish on a rattan placemat with a ceramic bud vase, eye-level close view, in a seaside studio in Sokcho with mountains behind, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-085-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, sculpting a tiny clay animal figurine with a modeling tool, top-down view of the work surface, for two, in a seaside studio in Sokcho with mountains behind, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-085-3.jpg` (디테일·공간): Small clay balls, modeling tools and underglaze paints, shelf-level view, workshop details in a seaside studio in Sokcho with mountains behind, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-091 — [삼산] 입문 캐릭터 도자기 소품** · 어린이 동반 · 울산 삼산

- `ws-091-1.jpg` (대표): Cute handmade ceramic character figurines and a small dish on a pale concrete tabletop with a sprig of dried lavender, top-down flat lay, in a contemporary studio in Samsan, Ulsan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-091-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, sculpting a tiny clay animal figurine with a modeling tool, medium shot across the table, for a child and parent, in a contemporary studio in Samsan, Ulsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-091-3.jpg` (디테일·공간): Small clay balls, modeling tools and underglaze paints, corner view of the room, workshop details in a contemporary studio in Samsan, Ulsan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-097 — [보정동] 원데이 분청 화분 만들기** · 친구 모임·어린이 동반 · 경기 보정동

- `ws-097-1.jpg` (대표): A buncheong-style ceramic plant pot with white slip brushwork holding a small succulent on a pale concrete tabletop with a terracotta pot plant, side view with negative space on the left, in a cafe-street studio in Bojeong-dong with white walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-097-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, brushing white slip onto a grey clay plant pot, medium shot across the table, for a child and parent, in a cafe-street studio in Bojeong-dong with white walls, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-097-3.jpg` (디테일·공간): White slip, wide hake brushes and leather-hard clay pots, corner view of the room, workshop details in a cafe-street studio in Bojeong-dong with white walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 공방 · 향수·캔들

**ws-002 ⭐ — [성수] 프라이빗 나만의 니치 향수 & 디퓨저 시그니처 조향 클래스** · 2인 데이트 · 서울 성수

- `ws-002-1.jpg` (대표): An elegant set of a niche perfume bottle and a reed diffuser with amber liquid on a cream linen cloth with a sprig of dried lavender, side view with negative space on the left, in an industrial red-brick loft studio in Seongsu, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-002-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, dropping fragrance oils from glass pipettes into a beaker, close-up on the hands, for two, in an industrial red-brick loft studio in Seongsu, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-002-3.jpg` (디테일·공간): Rows of small amber essential-oil bottles, paper scent strips and glass pipettes, flat lay arrangement, workshop details in an industrial red-brick loft studio in Seongsu, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-009 — [보정동] 스페셜 젤 캔들 데코** · 가족·부모님 · 경기 보정동

- `ws-009-1.jpg` (대표): A clear gel candle in a glass with seashell and sand decorations on a pale concrete tabletop with a sprig of dried lavender, low angle hero shot, in a cafe-street studio in Bojeong-dong with white walls, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-009-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, arranging tiny shells and dried flowers inside a glass before pouring clear gel wax, top-down view of the work surface, for parents and grown-up children, in a cafe-street studio in Bojeong-dong with white walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-009-3.jpg` (디테일·공간): Clear gel wax, wicks, dried flowers and small seashells, corner view of the room, workshop details in a cafe-street studio in Bojeong-dong with white walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-015 — [동성로] 힐링 시그니처 향수 조향** · 친구 모임 · 대구 동성로

- `ws-015-1.jpg` (대표): A small signature perfume bottle with a handwritten blank tag on a light oak table with a stack of kraft paper, top-down flat lay, in a lively downtown studio in Dongseong-ro, Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-015-2.jpg` (과정): Close view of three friends' hands sharing the table, smelling paper scent strips while blending a perfume, over-the-shoulder view, for a group of friends, in a lively downtown studio in Dongseong-ro, Daegu, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-015-3.jpg` (디테일·공간): A perfumer's organ of essential-oil bottles and a glass beaker, close-up with blurred background, workshop details in a lively downtown studio in Dongseong-ro, Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-021 — [강릉] 스페셜 젤 캔들 데코** · 친구 모임 · 강원 강릉

- `ws-021-1.jpg` (대표): A clear gel candle in a glass with seashell and sand decorations on a weathered walnut workbench with a sprig of eucalyptus, side view with negative space on the left, in a seaside studio in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-021-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging tiny shells and dried flowers inside a glass before pouring clear gel wax, close-up on the hands, for a group of friends, in a seaside studio in Gangneung with a coffee street feel, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-021-3.jpg` (디테일·공간): Clear gel wax, wicks, dried flowers and small seashells, macro detail shot, workshop details in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-027 — [잠실] 입문 커플 향수 페어링** · 친구 모임 · 서울 잠실

- `ws-027-1.jpg` (대표): Two perfume bottles with complementary scents, one amber and one pale pink on a light oak table with a wooden tray, top-down flat lay, in a bright city studio in Jamsil, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-027-2.jpg` (과정): Close view of three friends' hands sharing the table, blending perfume side by side with pipettes, over-the-shoulder view, for a group of friends, in a bright city studio in Jamsil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-027-3.jpg` (디테일·공간): Scent strips labeled only with color dots, pipettes and two beakers, close-up with blurred background, workshop details in a bright city studio in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-033 — [유성] 주말 젤 캔들 데코** · 2인 데이트 · 대전 유성

- `ws-033-1.jpg` (대표): A clear gel candle in a glass with seashell and sand decorations on a terracotta-colored tray with a sprig of eucalyptus, slightly elevated angle, in a calm studio in Yuseong, Daejeon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-033-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, arranging tiny shells and dried flowers inside a glass before pouring clear gel wax, top-down view of the work surface, for two, in a calm studio in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-033-3.jpg` (디테일·공간): Clear gel wax, wicks, dried flowers and small seashells, close-up with blurred background, workshop details in a calm studio in Yuseong, Daejeon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-039 — [연남] 입문 커플 향수 페어링** · 가족·부모님 · 서울 연남

- `ws-039-1.jpg` (대표): Two perfume bottles with complementary scents, one amber and one pale pink on a natural canvas apron spread on the table with a sprig of eucalyptus, top-down flat lay, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-039-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, blending perfume side by side with pipettes, candid documentary angle, for parents and grown-up children, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-039-3.jpg` (디테일·공간): Scent strips labeled only with color dots, pipettes and two beakers, close-up with blurred background, workshop details in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-045 — [대흥동] 정규 시그니처 향수 조향** · 가족·부모님 · 대전 대흥동

- `ws-045-1.jpg` (대표): A small signature perfume bottle with a handwritten blank tag on a white ceramic tile counter with a ceramic bud vase, low angle hero shot, in a vintage-building studio in Daeheung-dong, Daejeon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-045-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, smelling paper scent strips while blending a perfume, candid documentary angle, for parents and grown-up children, in a vintage-building studio in Daeheung-dong, Daejeon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-045-3.jpg` (디테일·공간): A perfumer's organ of essential-oil bottles and a glass beaker, flat lay arrangement, workshop details in a vintage-building studio in Daeheung-dong, Daejeon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-051 — [전주 한옥마을] 주말 왁스 타블렛 만들기** · 2인 데이트 · 전북 전주 한옥마을

- `ws-051-1.jpg` (대표): Scented wax tablets decorated with dried flowers hanging on ribbons on a cream linen cloth with a wooden tray, three-quarter view, in a hanok studio in Jeonju Hanok Village with paper doors, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-051-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pressing dried flowers into soft soy wax in a mold, side view, for two, in a hanok studio in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-051-3.jpg` (디테일·공간): Soy wax flakes, silicone molds, dried flowers and ribbons, shelf-level view, workshop details in a hanok studio in Jeonju Hanok Village with paper doors, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-057 — [연남] 소규모 커플 향수 페어링** · 2인 데이트·친구 모임 · 서울 연남

- `ws-057-1.jpg` (대표): Two perfume bottles with complementary scents, one amber and one pale pink on a terracotta-colored tray with a small cup of tea, side view with negative space on the left, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-057-2.jpg` (과정): Close view of two people's hands blending perfume side by side with pipettes, close-up on the hands, for two, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-057-3.jpg` (디테일·공간): Scent strips labeled only with color dots, pipettes and two beakers, wide shot of the space, workshop details in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-063 — [서귀포] 프라이빗 젤 캔들 데코** · 2인 데이트 · 제주 서귀포

- `ws-063-1.jpg` (대표): A clear gel candle in a glass with seashell and sand decorations on a natural canvas apron spread on the table with a small cup of tea, side view with negative space on the left, in a Jeju Seogwipo studio with tangerine trees and basalt walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-063-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, arranging tiny shells and dried flowers inside a glass before pouring clear gel wax, top-down view of the work surface, for two, in a Jeju Seogwipo studio with tangerine trees and basalt walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-063-3.jpg` (디테일·공간): Clear gel wax, wicks, dried flowers and small seashells, shelf-level view, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-069 — [북촌] 소규모 커플 향수 페어링** · 친구 모임 · 서울 북촌

- `ws-069-1.jpg` (대표): Two perfume bottles with complementary scents, one amber and one pale pink on a natural canvas apron spread on the table with a stack of kraft paper, top-down flat lay, in a hanok studio in Bukchon, Seoul with a small courtyard, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-069-2.jpg` (과정): Close view of three friends' hands sharing the table, blending perfume side by side with pipettes, over-the-shoulder view, for a group of friends, in a hanok studio in Bukchon, Seoul with a small courtyard, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-069-3.jpg` (디테일·공간): Scent strips labeled only with color dots, pipettes and two beakers, flat lay arrangement, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-075 — [샤로수길] 원데이 왁스 타블렛 만들기** · 2인 데이트 · 서울 샤로수길

- `ws-075-1.jpg` (대표): Scented wax tablets decorated with dried flowers hanging on ribbons on a natural canvas apron spread on the table with a wooden tray, three-quarter view, in a lively small studio on Sharosu-gil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-075-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pressing dried flowers into soft soy wax in a mold, close-up on the hands, for two, in a lively small studio on Sharosu-gil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-075-3.jpg` (디테일·공간): Soy wax flakes, silicone molds, dried flowers and ribbons, close-up with blurred background, workshop details in a lively small studio on Sharosu-gil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-081 — [남해] 입문 커플 향수 페어링** · 2인 데이트 · 경남 남해

- `ws-081-1.jpg` (대표): Two perfume bottles with complementary scents, one amber and one pale pink on a white ceramic tile counter with a sprig of dried lavender, slightly elevated angle, in a terraced-field-view studio in Namhae by the sea, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-081-2.jpg` (과정): Close view of two people's hands blending perfume side by side with pipettes, candid documentary angle, for two, in a terraced-field-view studio in Namhae by the sea, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-081-3.jpg` (디테일·공간): Scent strips labeled only with color dots, pipettes and two beakers, macro detail shot, workshop details in a terraced-field-view studio in Namhae by the sea, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-087 — [판교] 감성 디퓨저 조향 클래스** · 2인 데이트 · 경기 판교

- `ws-087-1.jpg` (대표): A reed diffuser in a ribbed glass bottle with rattan sticks on a rattan placemat with a sprig of eucalyptus, low angle hero shot, in a modern bright studio in Pangyo with large glass windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-087-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, measuring fragrance oil into a diffuser bottle, top-down view of the work surface, for two, in a modern bright studio in Pangyo with large glass windows, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-087-3.jpg` (디테일·공간): Rattan reeds, diffuser base and fragrance oil bottles, flat lay arrangement, workshop details in a modern bright studio in Pangyo with large glass windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-093 — [남해] 원데이 시그니처 향수 조향** · 가족·부모님·2인 데이트 · 경남 남해

- `ws-093-1.jpg` (대표): A small signature perfume bottle with a handwritten blank tag on a weathered walnut workbench with a ceramic bud vase, three-quarter view, in a terraced-field-view studio in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-093-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, smelling paper scent strips while blending a perfume, side view, for parents and grown-up children, in a terraced-field-view studio in Namhae by the sea, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-093-3.jpg` (디테일·공간): A perfumer's organ of essential-oil bottles and a glass beaker, macro detail shot, workshop details in a terraced-field-view studio in Namhae by the sea, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-099 — [동명동] 입문 시그니처 향수 조향** · 친구 모임·가족·부모님 · 광주 동명동

- `ws-099-1.jpg` (대표): A small signature perfume bottle with a handwritten blank tag on a cream linen cloth with a wooden tray, slightly elevated angle, in a warm alley studio in Dongmyeong-dong, Gwangju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-099-2.jpg` (과정): Close view of three friends' hands sharing the table, smelling paper scent strips while blending a perfume, candid documentary angle, for a group of friends, in a warm alley studio in Dongmyeong-dong, Gwangju, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-099-3.jpg` (디테일·공간): A perfumer's organ of essential-oil bottles and a glass beaker, shelf-level view, workshop details in a warm alley studio in Dongmyeong-dong, Gwangju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 공방 · 반지·액세서리

**ws-004 ⭐ — [한남] 925 실버 커플링 & 우정링 각인 원데이 클래스** · 2인 데이트 · 서울 한남

- `ws-004-1.jpg` (대표): Two polished sterling silver rings with hand-stamped initials on a linen cloth on a white ceramic tile counter with a ceramic bud vase, top-down flat lay, in a refined gallery-like studio in Hannam-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-004-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, hammering a silver ring band on a steel ring mandrel, top-down view of the work surface, for two, in a refined gallery-like studio in Hannam-dong, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-004-3.jpg` (디테일·공간): A jeweler's bench pin, saw frame, ring sizer and silver wire, macro detail shot, workshop details in a refined gallery-like studio in Hannam-dong, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-011 — [수성못] 스페셜 우정링 각인 클래스** · 친구 모임 · 대구 수성못

- `ws-011-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a weathered walnut workbench with a sprig of dried lavender, low angle hero shot, in a lakeside studio near Suseong Lake in Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-011-2.jpg` (과정): Close view of three friends' hands sharing the table, engraving a pattern onto a silver ring with a hand engraving tool, medium shot across the table, for a group of friends, in a lakeside studio near Suseong Lake in Daegu, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-011-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, flat lay arrangement, workshop details in a lakeside studio near Suseong Lake in Daegu, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-017 — [여수] 주말 레진 귀걸이 만들기** · 친구 모임 · 전남 여수

- `ws-017-1.jpg` (대표): Pairs of resin earrings with pressed flowers and gold flakes on a white ceramic tile counter with a sprig of eucalyptus, top-down flat lay, in a seaside studio in Yeosu with ocean view, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-017-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring tinted epoxy resin into small silicone earring molds, candid documentary angle, for a group of friends, in a seaside studio in Yeosu with ocean view, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-017-3.jpg` (디테일·공간): Silicone molds, pressed flowers, gold leaf and earring hooks, close-up with blurred background, workshop details in a seaside studio in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-023 — [판교] 원데이 우정링 각인 클래스** · 친구 모임 · 경기 판교

- `ws-023-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a natural canvas apron spread on the table with a ceramic bud vase, slightly elevated angle, in a modern bright studio in Pangyo with large glass windows, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-023-2.jpg` (과정): Close view of three friends' hands sharing the table, engraving a pattern onto a silver ring with a hand engraving tool, close-up on the hands, for a group of friends, in a modern bright studio in Pangyo with large glass windows, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-023-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, shelf-level view, workshop details in a modern bright studio in Pangyo with large glass windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-029 — [전포] 정규 14K 반지 클래스** · 2인 데이트 · 부산 전포

- `ws-029-1.jpg` (대표): A delicate 14k gold ring on a velvet ring holder on a light oak table with a sprig of dried lavender, low angle hero shot, in a trendy cafe-street studio in Jeonpo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-029-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, polishing a gold ring with a buffing wheel, medium shot across the table, for two, in a trendy cafe-street studio in Jeonpo, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-029-3.jpg` (디테일·공간): A jeweler's loupe, ring mandrel, files and a small torch, flat lay arrangement, workshop details in a trendy cafe-street studio in Jeonpo, Busan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-035 — [청주] 원데이 실버 커플링 만들기** · 2인 데이트 · 충북 청주

- `ws-035-1.jpg` (대표): A pair of hammered silver couple rings on a wooden ring cone on a rattan placemat with a folded linen napkin, slightly elevated angle, in a craft studio in Cheongju with clean white shelves, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-035-2.jpg` (과정): Close view of two people's hands sizing silver ring bands on a mandrel, close-up on the hands, for two, in a craft studio in Cheongju with clean white shelves, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-035-3.jpg` (디테일·공간): Silver strips, ring sizers, a jeweler's saw and a file, macro detail shot, workshop details in a craft studio in Cheongju with clean white shelves, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-041 — [평창] 스페셜 우정링 각인 클래스** · 2인 데이트 · 강원 평창

- `ws-041-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a terracotta-colored tray with a ceramic bud vase, low angle hero shot, in a mountain cabin studio in Pyeongchang with pine trees outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-041-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, engraving a pattern onto a silver ring with a hand engraving tool, side view, for two, in a mountain cabin studio in Pyeongchang with pine trees outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-041-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, flat lay arrangement, workshop details in a mountain cabin studio in Pyeongchang with pine trees outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-047 — [송도] 원데이 14K 반지 클래스** · 2인 데이트 · 인천 송도

- `ws-047-1.jpg` (대표): A delicate 14k gold ring on a velvet ring holder on a terracotta-colored tray with a folded linen napkin, slightly elevated angle, in a modern high-rise view studio in Songdo, Incheon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-047-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, polishing a gold ring with a buffing wheel, over-the-shoulder view, for two, in a modern high-rise view studio in Songdo, Incheon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-047-3.jpg` (디테일·공간): A jeweler's loupe, ring mandrel, files and a small torch, close-up with blurred background, workshop details in a modern high-rise view studio in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-053 — [개항로] 주말 우정링 각인 클래스** · 친구 모임 · 인천 개항로

- `ws-053-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a terracotta-colored tray with a wooden tray, slightly elevated angle, in a retro port-town studio on Gaehang-ro, Incheon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-053-2.jpg` (과정): Close view of three friends' hands sharing the table, engraving a pattern onto a silver ring with a hand engraving tool, close-up on the hands, for a group of friends, in a retro port-town studio on Gaehang-ro, Incheon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-053-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, corner view of the room, workshop details in a retro port-town studio on Gaehang-ro, Incheon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-059 — [포항] 힐링 우정링 각인 클래스** · 2인 데이트 · 경북 포항

- `ws-059-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a light oak table with a wooden tray, top-down flat lay, in a seaside studio in Pohang with sea breeze, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-059-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, engraving a pattern onto a silver ring with a hand engraving tool, top-down view of the work surface, for two, in a seaside studio in Pohang with sea breeze, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-059-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, corner view of the room, workshop details in a seaside studio in Pohang with sea breeze, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-065 — [북촌] 정규 실버 커플링 만들기** · 친구 모임 · 서울 북촌

- `ws-065-1.jpg` (대표): A pair of hammered silver couple rings on a wooden ring cone on a terracotta-colored tray with a sprig of eucalyptus, eye-level close view, in a hanok studio in Bukchon, Seoul with a small courtyard, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-065-2.jpg` (과정): Close view of three friends' hands sharing the table, sizing silver ring bands on a mandrel, candid documentary angle, for a group of friends, in a hanok studio in Bukchon, Seoul with a small courtyard, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-065-3.jpg` (디테일·공간): Silver strips, ring sizers, a jeweler's saw and a file, shelf-level view, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-071 — [행궁동] 원데이 레진 귀걸이 만들기** · 친구 모임 · 경기 행궁동

- `ws-071-1.jpg` (대표): Pairs of resin earrings with pressed flowers and gold flakes on a white ceramic tile counter with a terracotta pot plant, top-down flat lay, in a mural-alley studio in Haenggung-dong, Suwon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-071-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring tinted epoxy resin into small silicone earring molds, medium shot across the table, for a group of friends, in a mural-alley studio in Haenggung-dong, Suwon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-071-3.jpg` (디테일·공간): Silicone molds, pressed flowers, gold leaf and earring hooks, flat lay arrangement, workshop details in a mural-alley studio in Haenggung-dong, Suwon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-077 — [창원] 정규 실버 커플링 만들기** · 2인 데이트 · 경남 창원

- `ws-077-1.jpg` (대표): A pair of hammered silver couple rings on a wooden ring cone on a pale concrete tabletop with a stack of kraft paper, low angle hero shot, in a tidy studio in Changwon with large windows, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-077-2.jpg` (과정): Close view of two people's hands sizing silver ring bands on a mandrel, over-the-shoulder view, for two, in a tidy studio in Changwon with large windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-077-3.jpg` (디테일·공간): Silver strips, ring sizers, a jeweler's saw and a file, macro detail shot, workshop details in a tidy studio in Changwon with large windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-083 — [판교] 소규모 우정링 각인 클래스** · 2인 데이트 · 경기 판교

- `ws-083-1.jpg` (대표): Three matching silver friendship rings with engraved patterns on a rattan placemat with a small cup of tea, top-down flat lay, in a modern bright studio in Pangyo with large glass windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-083-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, engraving a pattern onto a silver ring with a hand engraving tool, medium shot across the table, for two, in a modern bright studio in Pangyo with large glass windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-083-3.jpg` (디테일·공간): Letter stamps, a small brass hammer and ring blanks on a steel block, close-up with blurred background, workshop details in a modern bright studio in Pangyo with large glass windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-089 — [송도] 오후 실버 커플링 만들기** · 친구 모임·2인 데이트 · 인천 송도

- `ws-089-1.jpg` (대표): A pair of hammered silver couple rings on a wooden ring cone on a terracotta-colored tray with a folded linen napkin, low angle hero shot, in a modern high-rise view studio in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-089-2.jpg` (과정): Close view of three friends' hands sharing the table, sizing silver ring bands on a mandrel, medium shot across the table, for a group of friends, in a modern high-rise view studio in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-089-3.jpg` (디테일·공간): Silver strips, ring sizers, a jeweler's saw and a file, macro detail shot, workshop details in a modern high-rise view studio in Songdo, Incheon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-095 — [제주 애월] 오후 14K 반지 클래스** · 2인 데이트 · 제주 제주 애월

- `ws-095-1.jpg` (대표): A delicate 14k gold ring on a velvet ring holder on a pale concrete tabletop with a wooden tray, eye-level close view, in a Jeju Aewol studio with ocean view and basalt stone walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-095-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, polishing a gold ring with a buffing wheel, top-down view of the work surface, for two, in a Jeju Aewol studio with ocean view and basalt stone walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-095-3.jpg` (디테일·공간): A jeweler's loupe, ring mandrel, files and a small torch, close-up with blurred background, workshop details in a Jeju Aewol studio with ocean view and basalt stone walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 공방 · 유리

**ws-005 ⭐ — [판교] 감성 빛을 담은 스테인드글라스 도어벨 & 썬캐쳐 공방** · 친구 모임·2인 데이트 · 경기 판교

- `ws-005-1.jpg` (대표): A colorful stained glass suncatcher and a glass door chime glowing in a sunny window on a white ceramic tile counter with a sprig of dried lavender, side view with negative space on the left, in a modern bright studio in Pangyo with large glass windows, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-005-2.jpg` (과정): Close view of three friends' hands sharing the table, soldering copper-foiled pieces of colored glass together, over-the-shoulder view, for a group of friends, in a modern bright studio in Pangyo with large glass windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-005-3.jpg` (디테일·공간): Sheets of colored cathedral glass, a glass cutter and copper foil tape, flat lay arrangement, workshop details in a modern bright studio in Pangyo with large glass windows, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-012 — [서귀포] 힐링 유리 모자이크 트레이** · 친구 모임 · 제주 서귀포

- `ws-012-1.jpg` (대표): A finished glass mosaic tray in sea-blue and white tiles on a white ceramic tile counter with a terracotta pot plant, eye-level close view, in a Jeju Seogwipo studio with tangerine trees and basalt walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-012-2.jpg` (과정): Close view of three friends' hands sharing the table, placing small glass tiles onto a wooden tray with tweezers, side view, for a group of friends, in a Jeju Seogwipo studio with tangerine trees and basalt walls, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-012-3.jpg` (디테일·공간): Trays of colorful glass mosaic tiles, tile nippers and grout, corner view of the room, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-018 — [서촌] 소규모 퓨징 글라스 접시** · 친구 모임 · 서울 서촌

- `ws-018-1.jpg` (대표): A fused glass plate with swirls of turquoise and amber on a terracotta-colored tray with a stack of kraft paper, slightly elevated angle, in a hanok-style studio in Seochon, Seoul with wooden beams, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-018-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging cut glass pieces on a clear glass base before kiln firing, medium shot across the table, for a group of friends, in a hanok-style studio in Seochon, Seoul with wooden beams, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-018-3.jpg` (디테일·공간): Glass frit, stringers and cut glass squares, close-up with blurred background, workshop details in a hanok-style studio in Seochon, Seoul with wooden beams, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-024 — [헤이리] 소규모 퓨징 글라스 접시** · 가족·부모님·친구 모임 · 경기 헤이리

- `ws-024-1.jpg` (대표): A fused glass plate with swirls of turquoise and amber on a pale concrete tabletop with a stack of kraft paper, eye-level close view, in an artistic village studio in Heyri with concrete architecture, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-024-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, arranging cut glass pieces on a clear glass base before kiln firing, top-down view of the work surface, for parents and grown-up children, in an artistic village studio in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-024-3.jpg` (디테일·공간): Glass frit, stringers and cut glass squares, shelf-level view, workshop details in an artistic village studio in Heyri with concrete architecture, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-030 — [안동] 오후 글라스 도어벨 만들기** · 2인 데이트 · 경북 안동

- `ws-030-1.jpg` (대표): A glass door chime with colorful glass pieces hanging by a wooden door on a weathered walnut workbench with a wooden tray, side view with negative space on the left, in a traditional studio in Andong with old wooden furniture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-030-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, threading colored glass pieces onto a door chime cord, close-up on the hands, for two, in a traditional studio in Andong with old wooden furniture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-030-3.jpg` (디테일·공간): Colored glass pieces, fishing line and a driftwood bar, close-up with blurred background, workshop details in a traditional studio in Andong with old wooden furniture, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-036 — [순천] 스페셜 램프워킹 유리구슬** · 가족·부모님 · 전남 순천

- `ws-036-1.jpg` (대표): Colorful handmade lampwork glass beads strung as a bracelet on a terracotta-colored tray with a sprig of dried lavender, eye-level close view, in a garden-side studio in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-036-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, melting a glass rod in a torch flame to wind a bead, side view, for parents and grown-up children, in a garden-side studio in Suncheon with reeds, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-036-3.jpg` (디테일·공간): Glass rods in many colors, a torch and bead mandrels, close-up with blurred background, workshop details in a garden-side studio in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-042 — [신사] 소규모 램프워킹 유리구슬** · 2인 데이트 · 서울 신사

- `ws-042-1.jpg` (대표): Colorful handmade lampwork glass beads strung as a bracelet on a natural canvas apron spread on the table with a folded linen napkin, top-down flat lay, in a chic minimal studio near Sinsa-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-042-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, melting a glass rod in a torch flame to wind a bead, over-the-shoulder view, for two, in a chic minimal studio near Sinsa-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-042-3.jpg` (디테일·공간): Glass rods in many colors, a torch and bead mandrels, wide shot of the space, workshop details in a chic minimal studio near Sinsa-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-048 — [유성] 스페셜 램프워킹 유리구슬** · 친구 모임·가족·부모님 · 대전 유성

- `ws-048-1.jpg` (대표): Colorful handmade lampwork glass beads strung as a bracelet on a terracotta-colored tray with a wooden tray, low angle hero shot, in a calm studio in Yuseong, Daejeon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-048-2.jpg` (과정): Close view of three friends' hands sharing the table, melting a glass rod in a torch flame to wind a bead, close-up on the hands, for a group of friends, in a calm studio in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-048-3.jpg` (디테일·공간): Glass rods in many colors, a torch and bead mandrels, wide shot of the space, workshop details in a calm studio in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-054 — [삼산] 소규모 램프워킹 유리구슬** · 친구 모임 · 울산 삼산

- `ws-054-1.jpg` (대표): Colorful handmade lampwork glass beads strung as a bracelet on a terracotta-colored tray with a small cup of tea, slightly elevated angle, in a contemporary studio in Samsan, Ulsan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-054-2.jpg` (과정): Close view of three friends' hands sharing the table, melting a glass rod in a torch flame to wind a bead, candid documentary angle, for a group of friends, in a contemporary studio in Samsan, Ulsan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-054-3.jpg` (디테일·공간): Glass rods in many colors, a torch and bead mandrels, corner view of the room, workshop details in a contemporary studio in Samsan, Ulsan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-060 — [연남] 소규모 유리 모자이크 트레이** · 2인 데이트·친구 모임 · 서울 연남

- `ws-060-1.jpg` (대표): A finished glass mosaic tray in sea-blue and white tiles on a white ceramic tile counter with a ceramic bud vase, eye-level close view, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-060-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, placing small glass tiles onto a wooden tray with tweezers, over-the-shoulder view, for two, in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-060-3.jpg` (디테일·공간): Trays of colorful glass mosaic tiles, tile nippers and grout, corner view of the room, workshop details in a cozy alley studio in Yeonnam-dong, Seoul with plants by the window, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-066 — [공주] 힐링 유리 모자이크 트레이** · 2인 데이트 · 충남 공주

- `ws-066-1.jpg` (대표): A finished glass mosaic tray in sea-blue and white tiles on a cream linen cloth with a small cup of tea, top-down flat lay, in a quiet historic-town studio in Gongju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-066-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, placing small glass tiles onto a wooden tray with tweezers, medium shot across the table, for two, in a quiet historic-town studio in Gongju, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-066-3.jpg` (디테일·공간): Trays of colorful glass mosaic tiles, tile nippers and grout, macro detail shot, workshop details in a quiet historic-town studio in Gongju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-072 — [양평] 프라이빗 유리 펜던트 조명** · 가족·부모님 · 경기 양평

- `ws-072-1.jpg` (대표): A hand-crafted glass pendant lamp glowing warmly on a weathered walnut workbench with a small cup of tea, three-quarter view, in a countryside studio in Yangpyeong by the river, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-072-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, fitting colored glass panels into a pendant lamp frame, side view, for parents and grown-up children, in a countryside studio in Yangpyeong by the river, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-072-3.jpg` (디테일·공간): A lamp frame, glass panels, pliers and a light bulb socket, corner view of the room, workshop details in a countryside studio in Yangpyeong by the river, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-078 — [통영] 소규모 퓨징 글라스 접시** · 2인 데이트 · 경남 통영

- `ws-078-1.jpg` (대표): A fused glass plate with swirls of turquoise and amber on a cream linen cloth with a sprig of eucalyptus, eye-level close view, in a harbor studio in Tongyeong with boats outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-078-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, arranging cut glass pieces on a clear glass base before kiln firing, top-down view of the work surface, for two, in a harbor studio in Tongyeong with boats outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-078-3.jpg` (디테일·공간): Glass frit, stringers and cut glass squares, wide shot of the space, workshop details in a harbor studio in Tongyeong with boats outside, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-084 — [나성동] 소규모 유리 모자이크 트레이** · 가족·부모님·친구 모임 · 세종 나성동

- `ws-084-1.jpg` (대표): A finished glass mosaic tray in sea-blue and white tiles on a weathered walnut workbench with a terracotta pot plant, low angle hero shot, in a new-town modern studio in Naseong-dong, Sejong, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-084-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, placing small glass tiles onto a wooden tray with tweezers, medium shot across the table, for parents and grown-up children, in a new-town modern studio in Naseong-dong, Sejong, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-084-3.jpg` (디테일·공간): Trays of colorful glass mosaic tiles, tile nippers and grout, corner view of the room, workshop details in a new-town modern studio in Naseong-dong, Sejong, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-090 — [한남] 오후 스테인드글라스 썬캐쳐** · 가족·부모님 · 서울 한남

- `ws-090-1.jpg` (대표): A round stained glass suncatcher casting colored light on a wall on a cream linen cloth with a sprig of dried lavender, low angle hero shot, in a refined gallery-like studio in Hannam-dong, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-090-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, cutting a curved piece of colored glass with a glass cutter, medium shot across the table, for parents and grown-up children, in a refined gallery-like studio in Hannam-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-090-3.jpg` (디테일·공간): Colored glass sheets, a pattern sketch and grozing pliers, shelf-level view, workshop details in a refined gallery-like studio in Hannam-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-096 — [순천] 힐링 램프워킹 유리구슬** · 친구 모임·2인 데이트 · 전남 순천

- `ws-096-1.jpg` (대표): Colorful handmade lampwork glass beads strung as a bracelet on a rattan placemat with a wooden tray, slightly elevated angle, in a garden-side studio in Suncheon with reeds, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-096-2.jpg` (과정): Close view of three friends' hands sharing the table, melting a glass rod in a torch flame to wind a bead, candid documentary angle, for a group of friends, in a garden-side studio in Suncheon with reeds, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-096-3.jpg` (디테일·공간): Glass rods in many colors, a torch and bead mandrels, macro detail shot, workshop details in a garden-side studio in Suncheon with reeds, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 공방 · 목공

**ws-006 ⭐ — [서촌] 호두나무 원목 수저 & 버터나이프 우드카빙 힐링 클래스** · 가족·부모님 · 서울 서촌

- `ws-006-1.jpg` (대표): A hand-carved walnut wood spoon, chopsticks and a butter knife on a cutting board on a terracotta-colored tray with a ceramic bud vase, slightly elevated angle, in a hanok-style studio in Seochon, Seoul with wooden beams, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-006-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, carving a walnut spoon blank with a hook knife, candid documentary angle, for parents and grown-up children, in a hanok-style studio in Seochon, Seoul with wooden beams, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-006-3.jpg` (디테일·공간): Carving knives, walnut wood blanks and curled wood shavings, wide shot of the space, workshop details in a hanok-style studio in Seochon, Seoul with wooden beams, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-010 — [가평] 프라이빗 버터나이프 깎기** · 어린이 동반 · 경기 가평

- `ws-010-1.jpg` (대표): A set of smooth hand-carved wooden butter knives with a jar of butter on a pale concrete tabletop with a wooden tray, side view with negative space on the left, in a lakeside studio in Gapyeong surrounded by greenery, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-010-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, whittling a wooden butter knife with a small carving knife, over-the-shoulder view, for a child and parent, in a lakeside studio in Gapyeong surrounded by greenery, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-010-3.jpg` (디테일·공간): A carving knife, sandpaper and a cherry wood blank with pencil lines, close-up with blurred background, workshop details in a lakeside studio in Gapyeong surrounded by greenery, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-016 — [성수] 소규모 미니 원목 선반** · 친구 모임 · 서울 성수

- `ws-016-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a pale concrete tabletop with a ceramic bud vase, top-down flat lay, in an industrial red-brick loft studio in Seongsu, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-016-2.jpg` (과정): Close view of three friends' hands sharing the table, sanding the edge of a small pine shelf, close-up on the hands, for a group of friends, in an industrial red-brick loft studio in Seongsu, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-016-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, shelf-level view, workshop details in an industrial red-brick loft studio in Seongsu, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-022 — [동명동] 입문 원목 스피커 만들기** · 어린이 동반 · 광주 동명동

- `ws-022-1.jpg` (대표): A handmade wooden smartphone amplifier speaker with a phone resting in it on a cream linen cloth with a sprig of eucalyptus, eye-level close view, in a warm alley studio in Dongmyeong-dong, Gwangju, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-022-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, assembling a wooden passive speaker box, side view, for a child and parent, in a warm alley studio in Dongmyeong-dong, Gwangju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-022-3.jpg` (디테일·공간): Hardwood pieces, wood glue, clamps and sandpaper, close-up with blurred background, workshop details in a warm alley studio in Dongmyeong-dong, Gwangju, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-028 — [경주 황리단길] 프라이빗 미니 원목 선반** · 가족·부모님 · 경북 경주 황리단길

- `ws-028-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a pale concrete tabletop with a wooden tray, eye-level close view, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-028-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, sanding the edge of a small pine shelf, side view, for parents and grown-up children, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-028-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, corner view of the room, workshop details in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-034 — [평창] 원데이 미니 원목 선반** · 가족·부모님·친구 모임 · 강원 평창

- `ws-034-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a weathered walnut workbench with a folded linen napkin, three-quarter view, in a mountain cabin studio in Pyeongchang with pine trees outside, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-034-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, sanding the edge of a small pine shelf, top-down view of the work surface, for parents and grown-up children, in a mountain cabin studio in Pyeongchang with pine trees outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-034-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, corner view of the room, workshop details in a mountain cabin studio in Pyeongchang with pine trees outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-040 — [잠실] 정규 버터나이프 깎기** · 어린이 동반 · 서울 잠실

- `ws-040-1.jpg` (대표): A set of smooth hand-carved wooden butter knives with a jar of butter on a rattan placemat with a folded linen napkin, eye-level close view, in a bright city studio in Jamsil, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-040-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, whittling a wooden butter knife with a small carving knife, close-up on the hands, for a child and parent, in a bright city studio in Jamsil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-040-3.jpg` (디테일·공간): A carving knife, sandpaper and a cherry wood blank with pencil lines, close-up with blurred background, workshop details in a bright city studio in Jamsil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-046 — [전포] 정규 버터나이프 깎기** · 가족·부모님 · 부산 전포

- `ws-046-1.jpg` (대표): A set of smooth hand-carved wooden butter knives with a jar of butter on a light oak table with a sprig of eucalyptus, eye-level close view, in a trendy cafe-street studio in Jeonpo, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-046-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, whittling a wooden butter knife with a small carving knife, candid documentary angle, for parents and grown-up children, in a trendy cafe-street studio in Jeonpo, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-046-3.jpg` (디테일·공간): A carving knife, sandpaper and a cherry wood blank with pencil lines, flat lay arrangement, workshop details in a trendy cafe-street studio in Jeonpo, Busan, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-052 — [보정동] 스페셜 원목 도마 만들기** · 어린이 동반 · 경기 보정동

- `ws-052-1.jpg` (대표): A handmade walnut and maple cutting board with a handle on a weathered walnut workbench with a stack of kraft paper, low angle hero shot, in a cafe-street studio in Bojeong-dong with white walls, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-052-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, oiling a wooden cutting board with a cloth, medium shot across the table, for a child and parent, in a cafe-street studio in Bojeong-dong with white walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-052-3.jpg` (디테일·공간): Hardwood strips, a planer, sandpaper and food-safe oil, macro detail shot, workshop details in a cafe-street studio in Bojeong-dong with white walls, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-058 — [담양] 감성 원목 스피커 만들기** · 친구 모임 · 전남 담양

- `ws-058-1.jpg` (대표): A handmade wooden smartphone amplifier speaker with a phone resting in it on a natural canvas apron spread on the table with a terracotta pot plant, low angle hero shot, in a bamboo-forest studio in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-058-2.jpg` (과정): Close view of three friends' hands sharing the table, assembling a wooden passive speaker box, medium shot across the table, for a group of friends, in a bamboo-forest studio in Damyang, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-058-3.jpg` (디테일·공간): Hardwood pieces, wood glue, clamps and sandpaper, macro detail shot, workshop details in a bamboo-forest studio in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-064 — [안동] 오후 우드카빙 수저 세트** · 친구 모임 · 경북 안동

- `ws-064-1.jpg` (대표): A hand-carved wooden spoon and chopsticks set on a linen napkin on a cream linen cloth with a terracotta pot plant, eye-level close view, in a traditional studio in Andong with old wooden furniture, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-064-2.jpg` (과정): Close view of three friends' hands sharing the table, carving the bowl of a wooden spoon with a hook knife, side view, for a group of friends, in a traditional studio in Andong with old wooden furniture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-064-3.jpg` (디테일·공간): A hook knife, straight knife and wood blanks with pencil outlines, corner view of the room, workshop details in a traditional studio in Andong with old wooden furniture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-070 — [북촌] 정규 버터나이프 깎기** · 가족·부모님 · 서울 북촌

- `ws-070-1.jpg` (대표): A set of smooth hand-carved wooden butter knives with a jar of butter on a cream linen cloth with a wooden tray, low angle hero shot, in a hanok studio in Bukchon, Seoul with a small courtyard, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-070-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, whittling a wooden butter knife with a small carving knife, close-up on the hands, for parents and grown-up children, in a hanok studio in Bukchon, Seoul with a small courtyard, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-070-3.jpg` (디테일·공간): A carving knife, sandpaper and a cherry wood blank with pencil lines, wide shot of the space, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-076 — [여수] 소규모 미니 원목 선반** · 어린이 동반·가족·부모님 · 전남 여수

- `ws-076-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a terracotta-colored tray with a wooden tray, side view with negative space on the left, in a seaside studio in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-076-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, sanding the edge of a small pine shelf, medium shot across the table, for a child and parent, in a seaside studio in Yeosu with ocean view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-076-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, macro detail shot, workshop details in a seaside studio in Yeosu with ocean view, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-082 — [춘천] 감성 우드카빙 수저 세트** · 친구 모임 · 강원 춘천

- `ws-082-1.jpg` (대표): A hand-carved wooden spoon and chopsticks set on a linen napkin on a natural canvas apron spread on the table with a terracotta pot plant, low angle hero shot, in a riverside studio in Chuncheon with soft mist outside, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-082-2.jpg` (과정): Close view of three friends' hands sharing the table, carving the bowl of a wooden spoon with a hook knife, side view, for a group of friends, in a riverside studio in Chuncheon with soft mist outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-082-3.jpg` (디테일·공간): A hook knife, straight knife and wood blanks with pencil outlines, close-up with blurred background, workshop details in a riverside studio in Chuncheon with soft mist outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-088 — [보정동] 원데이 우드카빙 수저 세트** · 친구 모임·가족·부모님 · 경기 보정동

- `ws-088-1.jpg` (대표): A hand-carved wooden spoon and chopsticks set on a linen napkin on a terracotta-colored tray with a stack of kraft paper, top-down flat lay, in a cafe-street studio in Bojeong-dong with white walls, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-088-2.jpg` (과정): Close view of three friends' hands sharing the table, carving the bowl of a wooden spoon with a hook knife, top-down view of the work surface, for a group of friends, in a cafe-street studio in Bojeong-dong with white walls, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-088-3.jpg` (디테일·공간): A hook knife, straight knife and wood blanks with pencil outlines, macro detail shot, workshop details in a cafe-street studio in Bojeong-dong with white walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-094 — [해운대] 소규모 미니 원목 선반** · 친구 모임 · 부산 해운대

- `ws-094-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a weathered walnut workbench with a ceramic bud vase, eye-level close view, in a beachside studio in Haeundae, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-094-2.jpg` (과정): Close view of three friends' hands sharing the table, sanding the edge of a small pine shelf, medium shot across the table, for a group of friends, in a beachside studio in Haeundae, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-094-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, shelf-level view, workshop details in a beachside studio in Haeundae, Busan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-100 — [수성못] 입문 미니 원목 선반** · 친구 모임 · 대구 수성못

- `ws-100-1.jpg` (대표): A small handmade pine wall shelf holding a plant and a candle on a pale concrete tabletop with a sprig of eucalyptus, low angle hero shot, in a lakeside studio near Suseong Lake in Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-100-2.jpg` (과정): Close view of three friends' hands sharing the table, sanding the edge of a small pine shelf, top-down view of the work surface, for a group of friends, in a lakeside studio near Suseong Lake in Daegu, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-100-3.jpg` (디테일·공간): A hand saw, wood clamps, a measuring square and pine boards, macro detail shot, workshop details in a lakeside studio near Suseong Lake in Daegu, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 공방 · 가죽

**ws-008 — [평창] 주말 카드지갑 만들기** · 2인 데이트 · 강원 평창

- `ws-008-1.jpg` (대표): A handmade vegetable-tanned leather card wallet with neat saddle stitching on a cream linen cloth with a folded linen napkin, eye-level close view, in a mountain cabin studio in Pyeongchang with pine trees outside, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-008-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, saddle-stitching a leather card wallet with two needles, close-up on the hands, for two, in a mountain cabin studio in Pyeongchang with pine trees outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-008-3.jpg` (디테일·공간): Leather pieces, a stitching chisel, waxed thread and a mallet, shelf-level view, workshop details in a mountain cabin studio in Pyeongchang with pine trees outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-014 — [춘천] 입문 카드지갑 만들기** · 2인 데이트 · 강원 춘천

- `ws-014-1.jpg` (대표): A handmade vegetable-tanned leather card wallet with neat saddle stitching on a weathered walnut workbench with a terracotta pot plant, side view with negative space on the left, in a riverside studio in Chuncheon with soft mist outside, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-014-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, saddle-stitching a leather card wallet with two needles, close-up on the hands, for two, in a riverside studio in Chuncheon with soft mist outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-014-3.jpg` (디테일·공간): Leather pieces, a stitching chisel, waxed thread and a mallet, wide shot of the space, workshop details in a riverside studio in Chuncheon with soft mist outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-020 — [태안] 감성 커플 키링 각인** · 2인 데이트 · 충남 태안

- `ws-020-1.jpg` (대표): Two matching engraved leather and brass keyrings on a weathered walnut workbench with a small cup of tea, top-down flat lay, in a coastal studio in Taean near pine forest and beach, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-020-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, stamping letters into a leather keyring tag, candid documentary angle, for two, in a coastal studio in Taean near pine forest and beach, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-020-3.jpg` (디테일·공간): Brass keyring hardware, leather tags and letter punches, flat lay arrangement, workshop details in a coastal studio in Taean near pine forest and beach, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-026 — [속초] 소규모 카드지갑 만들기** · 친구 모임·2인 데이트 · 강원 속초

- `ws-026-1.jpg` (대표): A handmade vegetable-tanned leather card wallet with neat saddle stitching on a weathered walnut workbench with a folded linen napkin, slightly elevated angle, in a seaside studio in Sokcho with mountains behind, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-026-2.jpg` (과정): Close view of three friends' hands sharing the table, saddle-stitching a leather card wallet with two needles, top-down view of the work surface, for a group of friends, in a seaside studio in Sokcho with mountains behind, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-026-3.jpg` (디테일·공간): Leather pieces, a stitching chisel, waxed thread and a mallet, shelf-level view, workshop details in a seaside studio in Sokcho with mountains behind, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-032 — [가평] 입문 미니 크로스백** · 친구 모임·2인 데이트 · 경기 가평

- `ws-032-1.jpg` (대표): A small handmade leather crossbody bag with a long strap on a natural canvas apron spread on the table with a ceramic bud vase, low angle hero shot, in a lakeside studio in Gapyeong surrounded by greenery, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-032-2.jpg` (과정): Close view of three friends' hands sharing the table, edge-burnishing a leather crossbody bag strap, close-up on the hands, for a group of friends, in a lakeside studio in Gapyeong surrounded by greenery, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-032-3.jpg` (디테일·공간): Leather cutouts, an edge beveler, burnishing tool and rivets, wide shot of the space, workshop details in a lakeside studio in Gapyeong surrounded by greenery, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-038 — [대흥동] 감성 손바느질 명함지갑** · 2인 데이트 · 대전 대흥동

- `ws-038-1.jpg` (대표): A hand-stitched leather business card holder on a terracotta-colored tray with a sprig of eucalyptus, top-down flat lay, in a vintage-building studio in Daeheung-dong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-038-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, hand-sewing the edge of a leather card holder, close-up on the hands, for two, in a vintage-building studio in Daeheung-dong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-038-3.jpg` (디테일·공간): Leather, harness needles, linen thread and a stitching pony, flat lay arrangement, workshop details in a vintage-building studio in Daeheung-dong, Daejeon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-044 — [문래] 주말 에어팟 케이스** · 친구 모임 · 서울 문래

- `ws-044-1.jpg` (대표): A handmade leather earbuds case with a small keyring on a light oak table with a small cup of tea, top-down flat lay, in a metal-workshop alley studio in Mullae, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-044-2.jpg` (과정): Close view of three friends' hands sharing the table, molding wet leather around an earbuds case form, candid documentary angle, for a group of friends, in a metal-workshop alley studio in Mullae, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-044-3.jpg` (디테일·공간): Leather pieces, a snap setter and a small mold, corner view of the room, workshop details in a metal-workshop alley studio in Mullae, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-050 — [수성못] 소규모 미니 크로스백** · 친구 모임·2인 데이트 · 대구 수성못

- `ws-050-1.jpg` (대표): A small handmade leather crossbody bag with a long strap on a weathered walnut workbench with a wooden tray, three-quarter view, in a lakeside studio near Suseong Lake in Daegu, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-050-2.jpg` (과정): Close view of three friends' hands sharing the table, edge-burnishing a leather crossbody bag strap, over-the-shoulder view, for a group of friends, in a lakeside studio near Suseong Lake in Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-050-3.jpg` (디테일·공간): Leather cutouts, an edge beveler, burnishing tool and rivets, macro detail shot, workshop details in a lakeside studio near Suseong Lake in Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-056 — [청주] 오후 미니 크로스백** · 친구 모임 · 충북 청주

- `ws-056-1.jpg` (대표): A small handmade leather crossbody bag with a long strap on a terracotta-colored tray with a small cup of tea, eye-level close view, in a craft studio in Cheongju with clean white shelves, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-056-2.jpg` (과정): Close view of three friends' hands sharing the table, edge-burnishing a leather crossbody bag strap, candid documentary angle, for a group of friends, in a craft studio in Cheongju with clean white shelves, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-056-3.jpg` (디테일·공간): Leather cutouts, an edge beveler, burnishing tool and rivets, shelf-level view, workshop details in a craft studio in Cheongju with clean white shelves, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-062 — [태안] 감성 카드지갑 만들기** · 2인 데이트·친구 모임 · 충남 태안

- `ws-062-1.jpg` (대표): A handmade vegetable-tanned leather card wallet with neat saddle stitching on a terracotta-colored tray with a ceramic bud vase, three-quarter view, in a coastal studio in Taean near pine forest and beach, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-062-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, saddle-stitching a leather card wallet with two needles, over-the-shoulder view, for two, in a coastal studio in Taean near pine forest and beach, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-062-3.jpg` (디테일·공간): Leather pieces, a stitching chisel, waxed thread and a mallet, shelf-level view, workshop details in a coastal studio in Taean near pine forest and beach, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-068 — [순천] 정규 손바느질 명함지갑** · 친구 모임·2인 데이트 · 전남 순천

- `ws-068-1.jpg` (대표): A hand-stitched leather business card holder on a natural canvas apron spread on the table with a terracotta pot plant, three-quarter view, in a garden-side studio in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-068-2.jpg` (과정): Close view of three friends' hands sharing the table, hand-sewing the edge of a leather card holder, close-up on the hands, for a group of friends, in a garden-side studio in Suncheon with reeds, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-068-3.jpg` (디테일·공간): Leather, harness needles, linen thread and a stitching pony, macro detail shot, workshop details in a garden-side studio in Suncheon with reeds, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-074 — [일산] 감성 에어팟 케이스** · 친구 모임 · 경기 일산

- `ws-074-1.jpg` (대표): A handmade leather earbuds case with a small keyring on a cream linen cloth with a stack of kraft paper, side view with negative space on the left, in a lake-park-side studio in Ilsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-074-2.jpg` (과정): Close view of three friends' hands sharing the table, molding wet leather around an earbuds case form, candid documentary angle, for a group of friends, in a lake-park-side studio in Ilsan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-074-3.jpg` (디테일·공간): Leather pieces, a snap setter and a small mold, close-up with blurred background, workshop details in a lake-park-side studio in Ilsan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-080 — [일산] 프라이빗 커플 키링 각인** · 친구 모임 · 경기 일산

- `ws-080-1.jpg` (대표): Two matching engraved leather and brass keyrings on a pale concrete tabletop with a stack of kraft paper, low angle hero shot, in a lake-park-side studio in Ilsan, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-080-2.jpg` (과정): Close view of three friends' hands sharing the table, stamping letters into a leather keyring tag, close-up on the hands, for a group of friends, in a lake-park-side studio in Ilsan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-080-3.jpg` (디테일·공간): Brass keyring hardware, leather tags and letter punches, wide shot of the space, workshop details in a lake-park-side studio in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-086 — [안동] 입문 에어팟 케이스** · 친구 모임 · 경북 안동

- `ws-086-1.jpg` (대표): A handmade leather earbuds case with a small keyring on a light oak table with a wooden tray, slightly elevated angle, in a traditional studio in Andong with old wooden furniture, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-086-2.jpg` (과정): Close view of three friends' hands sharing the table, molding wet leather around an earbuds case form, medium shot across the table, for a group of friends, in a traditional studio in Andong with old wooden furniture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-086-3.jpg` (디테일·공간): Leather pieces, a snap setter and a small mold, close-up with blurred background, workshop details in a traditional studio in Andong with old wooden furniture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-092 — [망원] 힐링 미니 크로스백** · 2인 데이트 · 서울 망원

- `ws-092-1.jpg` (대표): A small handmade leather crossbody bag with a long strap on a cream linen cloth with a wooden tray, slightly elevated angle, in a cozy neighborhood studio in Mangwon-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-092-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, edge-burnishing a leather crossbody bag strap, candid documentary angle, for two, in a cozy neighborhood studio in Mangwon-dong, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-092-3.jpg` (디테일·공간): Leather cutouts, an edge beveler, burnishing tool and rivets, flat lay arrangement, workshop details in a cozy neighborhood studio in Mangwon-dong, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ws-098 — [해운대] 오후 카드지갑 만들기** · 2인 데이트 · 부산 해운대

- `ws-098-1.jpg` (대표): A handmade vegetable-tanned leather card wallet with neat saddle stitching on a cream linen cloth with a small cup of tea, top-down flat lay, in a beachside studio in Haeundae, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-098-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, saddle-stitching a leather card wallet with two needles, top-down view of the work surface, for two, in a beachside studio in Haeundae, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ws-098-3.jpg` (디테일·공간): Leather pieces, a stitching chisel, waxed thread and a mallet, wide shot of the space, workshop details in a beachside studio in Haeundae, Busan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

### B-2. 클래스 (100개 · `products/class/`)

#### 클래스 · 커피·음료

**cl-001 ⭐ — [북촌] 부모님과 함께하는 전통 한옥 다도 명상 & 계절 화과자 빚기** · 가족·부모님 · 서울 북촌

- `cl-001-1.jpg` (대표): A traditional korean tea set with seasonal flower-shaped rice cakes on a low wooden table on a weathered walnut workbench with a wooden tray, three-quarter view, in a hanok studio in Bukchon, Seoul with a small courtyard, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-001-2.jpg` (과정): Close view of an older adult's hands and a younger adult's hands shaping flower-shaped sweets, candid documentary angle, for parents and grown-up children, in a hanok studio in Bukchon, Seoul with a small courtyard, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-001-3.jpg` (디테일·공간): A celadon tea bowl, bamboo whisk and colorful bean paste, flat lay arrangement, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-004 — [동성로] 원데이 라떼아트 원데이** · 친구 모임 · 대구 동성로

- `cl-004-1.jpg` (대표): A cup of latte with a perfect rosetta latte art on a terracotta-colored tray with a folded linen napkin, side view with negative space on the left, in a lively downtown studio in Dongseong-ro, Daegu, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-004-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring steamed milk into espresso to draw latte art, candid documentary angle, for a group of friends, in a lively downtown studio in Dongseong-ro, Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-004-3.jpg` (디테일·공간): A milk pitcher, espresso machine group head and a tamper, wide shot of the space, workshop details in a lively downtown studio in Dongseong-ro, Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-009 — [샤로수길] 프라이빗 한옥 다도 명상** · 친구 모임·2인 데이트 · 서울 샤로수길

- `cl-009-1.jpg` (대표): A calm tea ceremony setting in a hanok room with paper doors on a cream linen cloth with a sprig of eucalyptus, side view with negative space on the left, in a lively small studio on Sharosu-gil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-009-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring green tea from a ceramic teapot into small cups, over-the-shoulder view, for a group of friends, in a lively small studio on Sharosu-gil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-009-3.jpg` (디테일·공간): A tea tray, celadon cups, loose tea leaves and a kettle, macro detail shot, workshop details in a lively small studio on Sharosu-gil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-014 — [순천] 입문 전통주 빚기** · 가족·부모님 · 전남 순천

- `cl-014-1.jpg` (대표): Traditional korean rice wine in an earthenware jar with a gourd ladle on a white ceramic tile counter with a ceramic bud vase, low angle hero shot, in a garden-side studio in Suncheon with reeds, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-014-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, mixing steamed rice with nuruk in a large bowl, candid documentary angle, for parents and grown-up children, in a garden-side studio in Suncheon with reeds, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-014-3.jpg` (디테일·공간): Nuruk starter, steamed rice, an onggi jar and a wooden paddle, flat lay arrangement, workshop details in a garden-side studio in Suncheon with reeds, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-019 — [경주 황리단길] 정규 전통주 빚기** · 2인 데이트·친구 모임 · 경북 경주 황리단길

- `cl-019-1.jpg` (대표): Traditional korean rice wine in an earthenware jar with a gourd ladle on a light oak table with a terracotta pot plant, top-down flat lay, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-019-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, mixing steamed rice with nuruk in a large bowl, medium shot across the table, for two, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-019-3.jpg` (디테일·공간): Nuruk starter, steamed rice, an onggi jar and a wooden paddle, flat lay arrangement, workshop details in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-024 — [창원] 주말 핸드드립 커피 클래스** · 2인 데이트·가족·부모님 · 경남 창원

- `cl-024-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a natural canvas apron spread on the table with a wooden tray, top-down flat lay, in a tidy studio in Changwon with large windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-024-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring hot water over coffee grounds in a dripper, medium shot across the table, for two, in a tidy studio in Changwon with large windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-024-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, corner view of the room, workshop details in a tidy studio in Changwon with large windows, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-029 — [영도] 주말 한옥 다도 명상** · 가족·부모님 · 부산 영도

- `cl-029-1.jpg` (대표): A calm tea ceremony setting in a hanok room with paper doors on a weathered walnut workbench with a ceramic bud vase, side view with negative space on the left, in a harbor-view studio in Yeongdo, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-029-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, pouring green tea from a ceramic teapot into small cups, over-the-shoulder view, for parents and grown-up children, in a harbor-view studio in Yeongdo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-029-3.jpg` (디테일·공간): A tea tray, celadon cups, loose tea leaves and a kettle, wide shot of the space, workshop details in a harbor-view studio in Yeongdo, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-034 — [헤이리] 오후 라떼아트 원데이** · 2인 데이트 · 경기 헤이리

- `cl-034-1.jpg` (대표): A cup of latte with a perfect rosetta latte art on a white ceramic tile counter with a ceramic bud vase, low angle hero shot, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-034-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring steamed milk into espresso to draw latte art, side view, for two, in an artistic village studio in Heyri with concrete architecture, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-034-3.jpg` (디테일·공간): A milk pitcher, espresso machine group head and a tamper, wide shot of the space, workshop details in an artistic village studio in Heyri with concrete architecture, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-039 — [서귀포] 소규모 핸드드립 커피 클래스** · 친구 모임 · 제주 서귀포

- `cl-039-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a cream linen cloth with a wooden tray, three-quarter view, in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-039-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring hot water over coffee grounds in a dripper, side view, for a group of friends, in a Jeju Seogwipo studio with tangerine trees and basalt walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-039-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, wide shot of the space, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-044 — [서귀포] 감성 수제청 담그기** · 2인 데이트·친구 모임 · 제주 서귀포

- `cl-044-1.jpg` (대표): Glass jars of homemade fruit syrup with lemon, grapefruit and passion fruit on a cream linen cloth with a small cup of tea, low angle hero shot, in a Jeju Seogwipo studio with tangerine trees and basalt walls, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-044-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, layering sliced citrus and sugar into a glass jar, over-the-shoulder view, for two, in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-044-3.jpg` (디테일·공간): Sliced lemons, sugar, a cutting board and clean jars, wide shot of the space, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-049 — [일산] 주말 수제청 담그기** · 2인 데이트·가족·부모님 · 경기 일산

- `cl-049-1.jpg` (대표): Glass jars of homemade fruit syrup with lemon, grapefruit and passion fruit on a terracotta-colored tray with a ceramic bud vase, top-down flat lay, in a lake-park-side studio in Ilsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-049-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, layering sliced citrus and sugar into a glass jar, over-the-shoulder view, for two, in a lake-park-side studio in Ilsan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-049-3.jpg` (디테일·공간): Sliced lemons, sugar, a cutting board and clean jars, flat lay arrangement, workshop details in a lake-park-side studio in Ilsan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-054 — [서귀포] 정규 한옥 다도 명상** · 2인 데이트 · 제주 서귀포

- `cl-054-1.jpg` (대표): A calm tea ceremony setting in a hanok room with paper doors on a weathered walnut workbench with a wooden tray, slightly elevated angle, in a Jeju Seogwipo studio with tangerine trees and basalt walls, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-054-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring green tea from a ceramic teapot into small cups, over-the-shoulder view, for two, in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-054-3.jpg` (디테일·공간): A tea tray, celadon cups, loose tea leaves and a kettle, flat lay arrangement, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-059 — [보정동] 프라이빗 핸드드립 커피 클래스** · 가족·부모님 · 경기 보정동

- `cl-059-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a natural canvas apron spread on the table with a small cup of tea, side view with negative space on the left, in a cafe-street studio in Bojeong-dong with white walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-059-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, pouring hot water over coffee grounds in a dripper, close-up on the hands, for parents and grown-up children, in a cafe-street studio in Bojeong-dong with white walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-059-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, shelf-level view, workshop details in a cafe-street studio in Bojeong-dong with white walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-064 — [해운대] 스페셜 칵테일 홈바 클래스** · 가족·부모님·친구 모임 · 부산 해운대

- `cl-064-1.jpg` (대표): Colorful cocktails on a home bar counter with garnishes on a rattan placemat with a sprig of eucalyptus, three-quarter view, in a beachside studio in Haeundae, Busan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-064-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, shaking a cocktail shaker over a bar counter, close-up on the hands, for parents and grown-up children, in a beachside studio in Haeundae, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-064-3.jpg` (디테일·공간): A jigger, shaker, citrus garnishes and glassware, wide shot of the space, workshop details in a beachside studio in Haeundae, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-069 — [잠실] 감성 핸드드립 커피 클래스** · 가족·부모님·친구 모임 · 서울 잠실

- `cl-069-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a pale concrete tabletop with a terracotta pot plant, eye-level close view, in a bright city studio in Jamsil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-069-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, pouring hot water over coffee grounds in a dripper, top-down view of the work surface, for parents and grown-up children, in a bright city studio in Jamsil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-069-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, flat lay arrangement, workshop details in a bright city studio in Jamsil, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-074 — [수성못] 감성 핸드드립 커피 클래스** · 2인 데이트 · 대구 수성못

- `cl-074-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a pale concrete tabletop with a small cup of tea, top-down flat lay, in a lakeside studio near Suseong Lake in Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-074-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring hot water over coffee grounds in a dripper, candid documentary angle, for two, in a lakeside studio near Suseong Lake in Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-074-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, corner view of the room, workshop details in a lakeside studio near Suseong Lake in Daegu, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-079 — [수성못] 소규모 라떼아트 원데이** · 2인 데이트·친구 모임 · 대구 수성못

- `cl-079-1.jpg` (대표): A cup of latte with a perfect rosetta latte art on a cream linen cloth with a terracotta pot plant, slightly elevated angle, in a lakeside studio near Suseong Lake in Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-079-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring steamed milk into espresso to draw latte art, top-down view of the work surface, for two, in a lakeside studio near Suseong Lake in Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-079-3.jpg` (디테일·공간): A milk pitcher, espresso machine group head and a tamper, close-up with blurred background, workshop details in a lakeside studio near Suseong Lake in Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-084 — [여수] 소규모 전통주 빚기** · 가족·부모님 · 전남 여수

- `cl-084-1.jpg` (대표): Traditional korean rice wine in an earthenware jar with a gourd ladle on a pale concrete tabletop with a sprig of dried lavender, low angle hero shot, in a seaside studio in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-084-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, mixing steamed rice with nuruk in a large bowl, side view, for parents and grown-up children, in a seaside studio in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-084-3.jpg` (디테일·공간): Nuruk starter, steamed rice, an onggi jar and a wooden paddle, corner view of the room, workshop details in a seaside studio in Yeosu with ocean view, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-089 — [문래] 입문 핸드드립 커피 클래스** · 2인 데이트 · 서울 문래

- `cl-089-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a weathered walnut workbench with a wooden tray, top-down flat lay, in a metal-workshop alley studio in Mullae, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-089-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, pouring hot water over coffee grounds in a dripper, over-the-shoulder view, for two, in a metal-workshop alley studio in Mullae, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-089-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, flat lay arrangement, workshop details in a metal-workshop alley studio in Mullae, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-094 — [헤이리] 입문 라떼아트 원데이** · 가족·부모님 · 경기 헤이리

- `cl-094-1.jpg` (대표): A cup of latte with a perfect rosetta latte art on a pale concrete tabletop with a terracotta pot plant, side view with negative space on the left, in an artistic village studio in Heyri with concrete architecture, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-094-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, pouring steamed milk into espresso to draw latte art, over-the-shoulder view, for parents and grown-up children, in an artistic village studio in Heyri with concrete architecture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-094-3.jpg` (디테일·공간): A milk pitcher, espresso machine group head and a tamper, shelf-level view, workshop details in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-099 — [순천] 스페셜 핸드드립 커피 클래스** · 친구 모임 · 전남 순천

- `cl-099-1.jpg` (대표): A pour-over coffee setup with a glass server and fresh brew on a rattan placemat with a wooden tray, three-quarter view, in a garden-side studio in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-099-2.jpg` (과정): Close view of three friends' hands sharing the table, pouring hot water over coffee grounds in a dripper, over-the-shoulder view, for a group of friends, in a garden-side studio in Suncheon with reeds, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-099-3.jpg` (디테일·공간): A gooseneck kettle, hand grinder, dripper and coffee beans, shelf-level view, workshop details in a garden-side studio in Suncheon with reeds, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 클래스 · 쿠킹·베이킹

**cl-002 ⭐ — [망원] 쫀득한 프렌치 마카롱 16구 완성 & 캐릭터 데코 베이킹** · 친구 모임 · 서울 망원

- `cl-002-1.jpg` (대표): A box of sixteen pastel french macarons with cute decorated faces on a pale concrete tabletop with a small cup of tea, three-quarter view, in a cozy neighborhood studio in Mangwon-dong, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-002-2.jpg` (과정): Close view of three friends' hands sharing the table, piping macaron batter onto a baking mat, over-the-shoulder view, for a group of friends, in a cozy neighborhood studio in Mangwon-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-002-3.jpg` (디테일·공간): Piping bags, pastel macaron shells and food coloring pens, macro detail shot, workshop details in a cozy neighborhood studio in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-006 — [춘천] 소규모 마카롱 16구 베이킹** · 어린이 동반 · 강원 춘천

- `cl-006-1.jpg` (대표): A tray of sixteen colorful macarons in neat rows on a natural canvas apron spread on the table with a terracotta pot plant, low angle hero shot, in a riverside studio in Chuncheon with soft mist outside, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-006-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, sandwiching macaron shells with buttercream, close-up on the hands, for a child and parent, in a riverside studio in Chuncheon with soft mist outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-006-3.jpg` (디테일·공간): Almond flour, a sifter, piping bags and macaron shells, wide shot of the space, workshop details in a riverside studio in Chuncheon with soft mist outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-011 — [강릉] 힐링 수제 피자 쿠킹** · 가족·부모님 · 강원 강릉

- `cl-011-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a cream linen cloth with a stack of kraft paper, three-quarter view, in a seaside studio in Gangneung with a coffee street feel, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-011-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, stretching pizza dough and adding toppings, top-down view of the work surface, for parents and grown-up children, in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-011-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, close-up with blurred background, workshop details in a seaside studio in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-016 — [개항로] 오후 휘낭시에·마들렌 굽기** · 친구 모임 · 인천 개항로

- `cl-016-1.jpg` (대표): Golden financiers and madeleines on a cooling rack on a light oak table with a folded linen napkin, eye-level close view, in a retro port-town studio on Gaehang-ro, Incheon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-016-2.jpg` (과정): Close view of three friends' hands sharing the table, piping batter into a madeleine pan, over-the-shoulder view, for a group of friends, in a retro port-town studio on Gaehang-ro, Incheon, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-016-3.jpg` (디테일·공간): Browned butter, almond flour, a madeleine pan and a whisk, corner view of the room, workshop details in a retro port-town studio on Gaehang-ro, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-021 — [수성못] 힐링 수제 피자 쿠킹** · 친구 모임 · 대구 수성못

- `cl-021-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a weathered walnut workbench with a stack of kraft paper, eye-level close view, in a lakeside studio near Suseong Lake in Daegu, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-021-2.jpg` (과정): Close view of three friends' hands sharing the table, stretching pizza dough and adding toppings, candid documentary angle, for a group of friends, in a lakeside studio near Suseong Lake in Daegu, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-021-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, macro detail shot, workshop details in a lakeside studio near Suseong Lake in Daegu, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-026 — [단양] 소규모 휘낭시에·마들렌 굽기** · 친구 모임 · 충북 단양

- `cl-026-1.jpg` (대표): Golden financiers and madeleines on a cooling rack on a pale concrete tabletop with a ceramic bud vase, top-down flat lay, in a riverside studio in Danyang with limestone cliffs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-026-2.jpg` (과정): Close view of three friends' hands sharing the table, piping batter into a madeleine pan, over-the-shoulder view, for a group of friends, in a riverside studio in Danyang with limestone cliffs, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-026-3.jpg` (디테일·공간): Browned butter, almond flour, a madeleine pan and a whisk, shelf-level view, workshop details in a riverside studio in Danyang with limestone cliffs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-031 ⭐ — [강릉] 정규 수제 피자 쿠킹** · 친구 모임 · 강원 강릉

- `cl-031-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a weathered walnut workbench with a sprig of eucalyptus, top-down flat lay, in a seaside studio in Gangneung with a coffee street feel, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-031-2.jpg` (과정): Close view of three friends' hands sharing the table, stretching pizza dough and adding toppings, over-the-shoulder view, for a group of friends, in a seaside studio in Gangneung with a coffee street feel, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-031-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, close-up with blurred background, workshop details in a seaside studio in Gangneung with a coffee street feel, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-036 — [헤이리] 스페셜 수제 쿠키 데코** · 어린이 동반·가족·부모님 · 경기 헤이리

- `cl-036-1.jpg` (대표): Decorated sugar cookies with pastel royal icing on a rattan placemat with a terracotta pot plant, three-quarter view, in an artistic village studio in Heyri with concrete architecture, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-036-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, piping royal icing onto shaped cookies, over-the-shoulder view, for a child and parent, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-036-3.jpg` (디테일·공간): Cookie cutters, icing bags and sprinkles, macro detail shot, workshop details in an artistic village studio in Heyri with concrete architecture, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-041 — [청주] 프라이빗 휘낭시에·마들렌 굽기** · 어린이 동반·친구 모임 · 충북 청주

- `cl-041-1.jpg` (대표): Golden financiers and madeleines on a cooling rack on a white ceramic tile counter with a terracotta pot plant, top-down flat lay, in a craft studio in Cheongju with clean white shelves, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-041-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, piping batter into a madeleine pan, over-the-shoulder view, for a child and parent, in a craft studio in Cheongju with clean white shelves, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-041-3.jpg` (디테일·공간): Browned butter, almond flour, a madeleine pan and a whisk, macro detail shot, workshop details in a craft studio in Cheongju with clean white shelves, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-046 — [담양] 정규 수제 피자 쿠킹** · 친구 모임 · 전남 담양

- `cl-046-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a pale concrete tabletop with a sprig of dried lavender, low angle hero shot, in a bamboo-forest studio in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-046-2.jpg` (과정): Close view of three friends' hands sharing the table, stretching pizza dough and adding toppings, candid documentary angle, for a group of friends, in a bamboo-forest studio in Damyang, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-046-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, flat lay arrangement, workshop details in a bamboo-forest studio in Damyang, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-051 — [군산] 힐링 레터링 케이크 만들기** · 친구 모임 · 전북 군산

- `cl-051-1.jpg` (대표): A pastel lettering cake decorated with piped flowers, any lettering abstract and unreadable on a white ceramic tile counter with a terracotta pot plant, three-quarter view, in a modern-history street studio in Gunsan with old wooden windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-051-2.jpg` (과정): Close view of three friends' hands sharing the table, piping buttercream decorations onto a cake on a turntable, side view, for a group of friends, in a modern-history street studio in Gunsan with old wooden windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-051-3.jpg` (디테일·공간): A cake turntable, palette knife, piping tips and buttercream, macro detail shot, workshop details in a modern-history street studio in Gunsan with old wooden windows, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-056 — [신사] 스페셜 레터링 케이크 만들기** · 친구 모임 · 서울 신사

- `cl-056-1.jpg` (대표): A pastel lettering cake decorated with piped flowers, any lettering abstract and unreadable on a natural canvas apron spread on the table with a sprig of dried lavender, low angle hero shot, in a chic minimal studio near Sinsa-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-056-2.jpg` (과정): Close view of three friends' hands sharing the table, piping buttercream decorations onto a cake on a turntable, candid documentary angle, for a group of friends, in a chic minimal studio near Sinsa-dong, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-056-3.jpg` (디테일·공간): A cake turntable, palette knife, piping tips and buttercream, wide shot of the space, workshop details in a chic minimal studio near Sinsa-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-061 — [양평] 힐링 수제 피자 쿠킹** · 친구 모임 · 경기 양평

- `cl-061-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a natural canvas apron spread on the table with a sprig of dried lavender, side view with negative space on the left, in a countryside studio in Yangpyeong by the river, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-061-2.jpg` (과정): Close view of three friends' hands sharing the table, stretching pizza dough and adding toppings, close-up on the hands, for a group of friends, in a countryside studio in Yangpyeong by the river, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-061-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, close-up with blurred background, workshop details in a countryside studio in Yangpyeong by the river, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-066 — [전주 한옥마을] 소규모 마카롱 16구 베이킹** · 2인 데이트·친구 모임 · 전북 전주 한옥마을

- `cl-066-1.jpg` (대표): A tray of sixteen colorful macarons in neat rows on a terracotta-colored tray with a small cup of tea, three-quarter view, in a hanok studio in Jeonju Hanok Village with paper doors, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-066-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, sandwiching macaron shells with buttercream, over-the-shoulder view, for two, in a hanok studio in Jeonju Hanok Village with paper doors, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-066-3.jpg` (디테일·공간): Almond flour, a sifter, piping bags and macaron shells, flat lay arrangement, workshop details in a hanok studio in Jeonju Hanok Village with paper doors, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-071 — [공주] 입문 수제 피자 쿠킹** · 친구 모임 · 충남 공주

- `cl-071-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a pale concrete tabletop with a folded linen napkin, top-down flat lay, in a quiet historic-town studio in Gongju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-071-2.jpg` (과정): Close view of three friends' hands sharing the table, stretching pizza dough and adding toppings, side view, for a group of friends, in a quiet historic-town studio in Gongju, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-071-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, macro detail shot, workshop details in a quiet historic-town studio in Gongju, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-076 — [전주 한옥마을] 프라이빗 수제 피자 쿠킹** · 2인 데이트 · 전북 전주 한옥마을

- `cl-076-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a cream linen cloth with a sprig of dried lavender, eye-level close view, in a hanok studio in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-076-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, stretching pizza dough and adding toppings, side view, for two, in a hanok studio in Jeonju Hanok Village with paper doors, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-076-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, wide shot of the space, workshop details in a hanok studio in Jeonju Hanok Village with paper doors, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-081 — [해운대] 스페셜 수제 피자 쿠킹** · 가족·부모님 · 부산 해운대

- `cl-081-1.jpg` (대표): A freshly baked handmade pizza with basil on a wooden peel on a rattan placemat with a ceramic bud vase, slightly elevated angle, in a beachside studio in Haeundae, Busan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-081-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, stretching pizza dough and adding toppings, close-up on the hands, for parents and grown-up children, in a beachside studio in Haeundae, Busan, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-081-3.jpg` (디테일·공간): Flour, dough balls, tomato sauce, mozzarella and basil, shelf-level view, workshop details in a beachside studio in Haeundae, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-086 — [동성로] 주말 휘낭시에·마들렌 굽기** · 어린이 동반·친구 모임 · 대구 동성로

- `cl-086-1.jpg` (대표): Golden financiers and madeleines on a cooling rack on a cream linen cloth with a sprig of eucalyptus, side view with negative space on the left, in a lively downtown studio in Dongseong-ro, Daegu, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-086-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, piping batter into a madeleine pan, medium shot across the table, for a child and parent, in a lively downtown studio in Dongseong-ro, Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-086-3.jpg` (디테일·공간): Browned butter, almond flour, a madeleine pan and a whisk, macro detail shot, workshop details in a lively downtown studio in Dongseong-ro, Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-091 — [남해] 감성 한식 집밥 쿠킹** · 어린이 동반·친구 모임 · 경남 남해

- `cl-091-1.jpg` (대표): A homemade korean meal table with rice, soup and side dishes on a rattan placemat with a wooden tray, low angle hero shot, in a terraced-field-view studio in Namhae by the sea, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-091-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, cooking Korean side dishes in a pan, close-up on the hands, for a child and parent, in a terraced-field-view studio in Namhae by the sea, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-091-3.jpg` (디테일·공간): Fresh vegetables, gochujang, sesame oil and ceramic bowls, macro detail shot, workshop details in a terraced-field-view studio in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-096 — [담양] 감성 한식 집밥 쿠킹** · 어린이 동반 · 전남 담양

- `cl-096-1.jpg` (대표): A homemade korean meal table with rice, soup and side dishes on a rattan placemat with a sprig of dried lavender, three-quarter view, in a bamboo-forest studio in Damyang, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-096-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, cooking Korean side dishes in a pan, top-down view of the work surface, for a child and parent, in a bamboo-forest studio in Damyang, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-096-3.jpg` (디테일·공간): Fresh vegetables, gochujang, sesame oil and ceramic bowls, shelf-level view, workshop details in a bamboo-forest studio in Damyang, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 클래스 · 플라워

**cl-003 — [망원] 입문 센터피스 플라워** · 2인 데이트 · 서울 망원

- `cl-003-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a terracotta-colored tray with a stack of kraft paper, eye-level close view, in a cozy neighborhood studio in Mangwon-dong, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-003-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, inserting fresh flowers into floral foam, side view, for two, in a cozy neighborhood studio in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-003-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, wide shot of the space, workshop details in a cozy neighborhood studio in Mangwon-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-008 — [담양] 스페셜 플라워 박스 만들기** · 친구 모임 · 전남 담양

- `cl-008-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a terracotta-colored tray with a folded linen napkin, top-down flat lay, in a bamboo-forest studio in Damyang, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-008-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging fresh flowers into a round flower box, medium shot across the table, for a group of friends, in a bamboo-forest studio in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-008-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, wide shot of the space, workshop details in a bamboo-forest studio in Damyang, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-013 — [강릉] 입문 센터피스 플라워** · 친구 모임 · 강원 강릉

- `cl-013-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a weathered walnut workbench with a wooden tray, top-down flat lay, in a seaside studio in Gangneung with a coffee street feel, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-013-2.jpg` (과정): Close view of three friends' hands sharing the table, inserting fresh flowers into floral foam, candid documentary angle, for a group of friends, in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-013-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, wide shot of the space, workshop details in a seaside studio in Gangneung with a coffee street feel, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-018 — [해운대] 입문 센터피스 플라워** · 친구 모임 · 부산 해운대

- `cl-018-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a terracotta-colored tray with a stack of kraft paper, slightly elevated angle, in a beachside studio in Haeundae, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-018-2.jpg` (과정): Close view of three friends' hands sharing the table, inserting fresh flowers into floral foam, candid documentary angle, for a group of friends, in a beachside studio in Haeundae, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-018-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, close-up with blurred background, workshop details in a beachside studio in Haeundae, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-023 — [망원] 정규 꽃다발 핸드타이드** · 2인 데이트 · 서울 망원

- `cl-023-1.jpg` (대표): A hand-tied bouquet wrapped in kraft paper on a pale concrete tabletop with a terracotta pot plant, eye-level close view, in a cozy neighborhood studio in Mangwon-dong, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-023-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, spiraling flower stems into a hand-tied bouquet, close-up on the hands, for two, in a cozy neighborhood studio in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-023-3.jpg` (디테일·공간): Fresh flowers, twine, kraft paper and floral scissors, wide shot of the space, workshop details in a cozy neighborhood studio in Mangwon-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-028 — [전포] 주말 플라워 박스 만들기** · 가족·부모님 · 부산 전포

- `cl-028-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a light oak table with a wooden tray, eye-level close view, in a trendy cafe-street studio in Jeonpo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-028-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, arranging fresh flowers into a round flower box, side view, for parents and grown-up children, in a trendy cafe-street studio in Jeonpo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-028-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, close-up with blurred background, workshop details in a trendy cafe-street studio in Jeonpo, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-033 — [유성] 감성 플라워 박스 만들기** · 친구 모임 · 대전 유성

- `cl-033-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a rattan placemat with a small cup of tea, eye-level close view, in a calm studio in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-033-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging fresh flowers into a round flower box, medium shot across the table, for a group of friends, in a calm studio in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-033-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, corner view of the room, workshop details in a calm studio in Yuseong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-038 — [속초] 오후 드라이플라워 리스** · 가족·부모님·2인 데이트 · 강원 속초

- `cl-038-1.jpg` (대표): A dried flower wreath hanging on a wooden door on a terracotta-colored tray with a sprig of eucalyptus, slightly elevated angle, in a seaside studio in Sokcho with mountains behind, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-038-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, wiring dried flowers onto a grapevine wreath base, side view, for parents and grown-up children, in a seaside studio in Sokcho with mountains behind, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-038-3.jpg` (디테일·공간): Dried flowers, a wreath base, floral wire and scissors, flat lay arrangement, workshop details in a seaside studio in Sokcho with mountains behind, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-043 — [유성] 오후 플라워 박스 만들기** · 2인 데이트·가족·부모님 · 대전 유성

- `cl-043-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a light oak table with a folded linen napkin, top-down flat lay, in a calm studio in Yuseong, Daejeon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-043-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, arranging fresh flowers into a round flower box, close-up on the hands, for two, in a calm studio in Yuseong, Daejeon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-043-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, corner view of the room, workshop details in a calm studio in Yuseong, Daejeon, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-048 — [창원] 소규모 부케 클래스** · 2인 데이트 · 경남 창원

- `cl-048-1.jpg` (대표): A romantic round bridal-style bouquet with white and blush flowers on a rattan placemat with a stack of kraft paper, low angle hero shot, in a tidy studio in Changwon with large windows, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-048-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, binding a round bouquet with ribbon, over-the-shoulder view, for two, in a tidy studio in Changwon with large windows, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-048-3.jpg` (디테일·공간): Garden roses, lisianthus, satin ribbon and pins, shelf-level view, workshop details in a tidy studio in Changwon with large windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-053 — [헤이리] 정규 센터피스 플라워** · 가족·부모님 · 경기 헤이리

- `cl-053-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a white ceramic tile counter with a sprig of eucalyptus, low angle hero shot, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-053-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, inserting fresh flowers into floral foam, top-down view of the work surface, for parents and grown-up children, in an artistic village studio in Heyri with concrete architecture, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-053-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, shelf-level view, workshop details in an artistic village studio in Heyri with concrete architecture, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-058 — [샤로수길] 감성 플라워 박스 만들기** · 친구 모임 · 서울 샤로수길

- `cl-058-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a light oak table with a sprig of eucalyptus, side view with negative space on the left, in a lively small studio on Sharosu-gil, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-058-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging fresh flowers into a round flower box, medium shot across the table, for a group of friends, in a lively small studio on Sharosu-gil, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-058-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, macro detail shot, workshop details in a lively small studio on Sharosu-gil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-063 — [가평] 스페셜 플라워 박스 만들기** · 가족·부모님 · 경기 가평

- `cl-063-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a weathered walnut workbench with a sprig of eucalyptus, low angle hero shot, in a lakeside studio in Gapyeong surrounded by greenery, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-063-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, arranging fresh flowers into a round flower box, over-the-shoulder view, for parents and grown-up children, in a lakeside studio in Gapyeong surrounded by greenery, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-063-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, corner view of the room, workshop details in a lakeside studio in Gapyeong surrounded by greenery, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-068 — [헤이리] 정규 드라이플라워 리스** · 2인 데이트·가족·부모님 · 경기 헤이리

- `cl-068-1.jpg` (대표): A dried flower wreath hanging on a wooden door on a cream linen cloth with a small cup of tea, top-down flat lay, in an artistic village studio in Heyri with concrete architecture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-068-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, wiring dried flowers onto a grapevine wreath base, close-up on the hands, for two, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-068-3.jpg` (디테일·공간): Dried flowers, a wreath base, floral wire and scissors, corner view of the room, workshop details in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-073 — [수성못] 소규모 플라워 박스 만들기** · 가족·부모님 · 대구 수성못

- `cl-073-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a cream linen cloth with a stack of kraft paper, low angle hero shot, in a lakeside studio near Suseong Lake in Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-073-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, arranging fresh flowers into a round flower box, close-up on the hands, for parents and grown-up children, in a lakeside studio near Suseong Lake in Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-073-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, macro detail shot, workshop details in a lakeside studio near Suseong Lake in Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-078 — [전주 한옥마을] 소규모 플라워 박스 만들기** · 친구 모임 · 전북 전주 한옥마을

- `cl-078-1.jpg` (대표): A hat box filled with fresh roses and ranunculus on a cream linen cloth with a sprig of eucalyptus, slightly elevated angle, in a hanok studio in Jeonju Hanok Village with paper doors, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-078-2.jpg` (과정): Close view of three friends' hands sharing the table, arranging fresh flowers into a round flower box, candid documentary angle, for a group of friends, in a hanok studio in Jeonju Hanok Village with paper doors, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-078-3.jpg` (디테일·공간): Flower boxes, wet foam, ribbons and fresh stems, shelf-level view, workshop details in a hanok studio in Jeonju Hanok Village with paper doors, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-083 — [해운대] 프라이빗 부케 클래스** · 가족·부모님 · 부산 해운대

- `cl-083-1.jpg` (대표): A romantic round bridal-style bouquet with white and blush flowers on a light oak table with a wooden tray, slightly elevated angle, in a beachside studio in Haeundae, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-083-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, binding a round bouquet with ribbon, medium shot across the table, for parents and grown-up children, in a beachside studio in Haeundae, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-083-3.jpg` (디테일·공간): Garden roses, lisianthus, satin ribbon and pins, wide shot of the space, workshop details in a beachside studio in Haeundae, Busan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-088 — [공주] 원데이 드라이플라워 리스** · 가족·부모님 · 충남 공주

- `cl-088-1.jpg` (대표): A dried flower wreath hanging on a wooden door on a cream linen cloth with a terracotta pot plant, slightly elevated angle, in a quiet historic-town studio in Gongju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-088-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, wiring dried flowers onto a grapevine wreath base, side view, for parents and grown-up children, in a quiet historic-town studio in Gongju, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-088-3.jpg` (디테일·공간): Dried flowers, a wreath base, floral wire and scissors, close-up with blurred background, workshop details in a quiet historic-town studio in Gongju, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-093 — [단양] 프라이빗 센터피스 플라워** · 2인 데이트·친구 모임 · 충북 단양

- `cl-093-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a cream linen cloth with a ceramic bud vase, top-down flat lay, in a riverside studio in Danyang with limestone cliffs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-093-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, inserting fresh flowers into floral foam, over-the-shoulder view, for two, in a riverside studio in Danyang with limestone cliffs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-093-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, macro detail shot, workshop details in a riverside studio in Danyang with limestone cliffs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-098 — [남해] 프라이빗 센터피스 플라워** · 가족·부모님·2인 데이트 · 경남 남해

- `cl-098-1.jpg` (대표): A lush low flower centerpiece arrangement on a dining table on a light oak table with a stack of kraft paper, low angle hero shot, in a terraced-field-view studio in Namhae by the sea, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-098-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, inserting fresh flowers into floral foam, medium shot across the table, for parents and grown-up children, in a terraced-field-view studio in Namhae by the sea, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-098-3.jpg` (디테일·공간): Fresh roses, eucalyptus, floral scissors and a shallow vase, close-up with blurred background, workshop details in a terraced-field-view studio in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 클래스 · 댄스·운동

**cl-005 — [동명동] 입문 K-POP 댄스 클래스** · 가족·부모님·친구 모임 · 광주 동명동

- `cl-005-1.jpg` (대표): A bright dance studio with a mirror wall and wooden floor, low angle hero shot, in Dongmyeong-dong, Gwangju, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-005-2.jpg` (과정): Dancers from behind practicing a choreography in front of a mirror, high angle view, in Dongmyeong-dong, Gwangju, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-005-3.jpg` (디테일·공간): Sneakers on a wooden dance floor and a portable speaker, shelf-level view, in Dongmyeong-dong, Gwangju, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-010 — [대흥동] 스페셜 라인댄스 원데이** · 2인 데이트 · 대전 대흥동

- `cl-010-1.jpg` (대표): A cheerful dance hall with polished floor ready for a line dance class, eye-level close view, in Daeheung-dong, Daejeon, warm lamp light mixed with daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-010-2.jpg` (과정): A line of dancers seen from behind stepping in sync, eye-level view, in Daeheung-dong, Daejeon, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-010-3.jpg` (디테일·공간): Cowboy boots and sneakers lined up on a dance floor, macro detail shot, in Daeheung-dong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-015 — [샤로수길] 감성 커플 살사 입문** · 2인 데이트 · 서울 샤로수길

- `cl-015-1.jpg` (대표): A warm dance studio with soft lights for a salsa class, eye-level close view, in Sharosu-gil, Seoul, gentle overcast daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-015-2.jpg` (과정): A couple from behind dancing salsa, only legs and hands visible, wide shot from behind, in Sharosu-gil, Seoul, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-015-3.jpg` (디테일·공간): Dance shoes on a wooden floor with a soft spotlight, wide shot of the space, in Sharosu-gil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-020 — [가평] 정규 K-POP 댄스 클래스** · 가족·부모님 · 경기 가평

- `cl-020-1.jpg` (대표): A bright dance studio with a mirror wall and wooden floor, low angle hero shot, in Gapyeong surrounded by greenery, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-020-2.jpg` (과정): Dancers from behind practicing a choreography in front of a mirror, candid documentary angle, in Gapyeong surrounded by greenery, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-020-3.jpg` (디테일·공간): Sneakers on a wooden dance floor and a portable speaker, shelf-level view, in Gapyeong surrounded by greenery, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-025 — [망원] 주말 커플 살사 입문** · 가족·부모님 · 서울 망원

- `cl-025-1.jpg` (대표): A warm dance studio with soft lights for a salsa class, top-down flat lay, in Mangwon-dong, Seoul, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-025-2.jpg` (과정): A couple from behind dancing salsa, only legs and hands visible, distant wide view, in Mangwon-dong, Seoul, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-025-3.jpg` (디테일·공간): Dance shoes on a wooden floor with a soft spotlight, shelf-level view, in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-030 — [동성로] 소규모 커플 살사 입문** · 친구 모임 · 대구 동성로

- `cl-030-1.jpg` (대표): A warm dance studio with soft lights for a salsa class, three-quarter view, in Dongseong-ro, Daegu, warm late-afternoon sunlight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-030-2.jpg` (과정): A couple from behind dancing salsa, only legs and hands visible, wide shot from behind, in Dongseong-ro, Daegu, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-030-3.jpg` (디테일·공간): Dance shoes on a wooden floor with a soft spotlight, close-up with blurred background, in Dongseong-ro, Daegu, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-035 — [문래] 힐링 요가 힐링 클래스** · 친구 모임 · 서울 문래

- `cl-035-1.jpg` (대표): A serene yoga studio with mats, blocks and sunlight, three-quarter view, in Mullae, Seoul, golden hour light through the window, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-035-2.jpg` (과정): A person from behind in a gentle yoga stretch on a mat, high angle view, in Mullae, Seoul, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-035-3.jpg` (디테일·공간): Rolled yoga mats, cork blocks and a singing bowl, shelf-level view, in Mullae, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-040 — [전포] 스페셜 필라테스 원데이** · 친구 모임·가족·부모님 · 부산 전포

- `cl-040-1.jpg` (대표): A bright pilates studio with reformer machines, side view with negative space on the left, in Jeonpo, Busan, warm lamp light mixed with daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-040-2.jpg` (과정): A person from behind exercising on a pilates reformer, high angle view, in Jeonpo, Busan, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-040-3.jpg` (디테일·공간): Pilates rings, small balls and mats on a wooden floor, flat lay arrangement, in Jeonpo, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-045 — [춘천] 프라이빗 커플 살사 입문** · 가족·부모님 · 강원 춘천

- `cl-045-1.jpg` (대표): A warm dance studio with soft lights for a salsa class, slightly elevated angle, in Chuncheon with soft mist outside, warm lamp light mixed with daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-045-2.jpg` (과정): A couple from behind dancing salsa, only legs and hands visible, wide shot from behind, in Chuncheon with soft mist outside, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-045-3.jpg` (디테일·공간): Dance shoes on a wooden floor with a soft spotlight, wide shot of the space, in Chuncheon with soft mist outside, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-050 — [개항로] 소규모 요가 힐링 클래스** · 친구 모임 · 인천 개항로

- `cl-050-1.jpg` (대표): A serene yoga studio with mats, blocks and sunlight, three-quarter view, in Gaehang-ro, Incheon, clean north-facing window light, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-050-2.jpg` (과정): A person from behind in a gentle yoga stretch on a mat, candid documentary angle, in Gaehang-ro, Incheon, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-050-3.jpg` (디테일·공간): Rolled yoga mats, cork blocks and a singing bowl, corner view of the room, in Gaehang-ro, Incheon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-055 — [송도] 원데이 필라테스 원데이** · 2인 데이트 · 인천 송도

- `cl-055-1.jpg` (대표): A bright pilates studio with reformer machines, slightly elevated angle, in Songdo, Incheon, warm late-afternoon sunlight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-055-2.jpg` (과정): A person from behind exercising on a pilates reformer, candid documentary angle, in Songdo, Incheon, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-055-3.jpg` (디테일·공간): Pilates rings, small balls and mats on a wooden floor, shelf-level view, in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-060 — [강릉] 원데이 요가 힐링 클래스** · 친구 모임·2인 데이트 · 강원 강릉

- `cl-060-1.jpg` (대표): A serene yoga studio with mats, blocks and sunlight, side view with negative space on the left, in Gangneung with a coffee street feel, bright diffused daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-060-2.jpg` (과정): A person from behind in a gentle yoga stretch on a mat, eye-level view, in Gangneung with a coffee street feel, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-060-3.jpg` (디테일·공간): Rolled yoga mats, cork blocks and a singing bowl, shelf-level view, in Gangneung with a coffee street feel, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-065 ⭐ — [잠실] 소규모 라인댄스 원데이** · 친구 모임 · 서울 잠실

- `cl-065-1.jpg` (대표): A cheerful dance hall with polished floor ready for a line dance class, top-down flat lay, in Jamsil, Seoul, bright diffused daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-065-2.jpg` (과정): A line of dancers seen from behind stepping in sync, distant wide view, in Jamsil, Seoul, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-065-3.jpg` (디테일·공간): Cowboy boots and sneakers lined up on a dance floor, macro detail shot, in Jamsil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-070 — [양평] 힐링 K-POP 댄스 클래스** · 가족·부모님 · 경기 양평

- `cl-070-1.jpg` (대표): A bright dance studio with a mirror wall and wooden floor, eye-level close view, in Yangpyeong by the river, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-070-2.jpg` (과정): Dancers from behind practicing a choreography in front of a mirror, eye-level view, in Yangpyeong by the river, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-070-3.jpg` (디테일·공간): Sneakers on a wooden dance floor and a portable speaker, corner view of the room, in Yangpyeong by the river, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-075 — [태안] 주말 필라테스 원데이** · 가족·부모님 · 충남 태안

- `cl-075-1.jpg` (대표): A bright pilates studio with reformer machines, top-down flat lay, in Taean near pine forest and beach, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-075-2.jpg` (과정): A person from behind exercising on a pilates reformer, high angle view, in Taean near pine forest and beach, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-075-3.jpg` (디테일·공간): Pilates rings, small balls and mats on a wooden floor, flat lay arrangement, in Taean near pine forest and beach, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-080 — [대흥동] 정규 K-POP 댄스 클래스** · 2인 데이트 · 대전 대흥동

- `cl-080-1.jpg` (대표): A bright dance studio with a mirror wall and wooden floor, eye-level close view, in Daeheung-dong, Daejeon, clean north-facing window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-080-2.jpg` (과정): Dancers from behind practicing a choreography in front of a mirror, medium shot from behind, in Daeheung-dong, Daejeon, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-080-3.jpg` (디테일·공간): Sneakers on a wooden dance floor and a portable speaker, close-up with blurred background, in Daeheung-dong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-085 — [개항로] 프라이빗 커플 살사 입문** · 친구 모임 · 인천 개항로

- `cl-085-1.jpg` (대표): A warm dance studio with soft lights for a salsa class, three-quarter view, in Gaehang-ro, Incheon, golden hour light through the window, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-085-2.jpg` (과정): A couple from behind dancing salsa, only legs and hands visible, high angle view, in Gaehang-ro, Incheon, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-085-3.jpg` (디테일·공간): Dance shoes on a wooden floor with a soft spotlight, corner view of the room, in Gaehang-ro, Incheon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-090 — [강릉] 입문 실내 클라이밍 체험** · 친구 모임·가족·부모님 · 강원 강릉

- `cl-090-1.jpg` (대표): A colorful indoor climbing wall with holds, eye-level close view, in Gangneung with a coffee street feel, golden hour light through the window, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-090-2.jpg` (과정): A climber seen from behind reaching for a hold, medium shot from behind, in Gangneung with a coffee street feel, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-090-3.jpg` (디테일·공간): Climbing shoes, a chalk bag and colorful holds, macro detail shot, in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-095 — [통영] 입문 요가 힐링 클래스** · 친구 모임 · 경남 통영

- `cl-095-1.jpg` (대표): A serene yoga studio with mats, blocks and sunlight, side view with negative space on the left, in Tongyeong with boats outside, warm late-afternoon sunlight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-095-2.jpg` (과정): A person from behind in a gentle yoga stretch on a mat, candid documentary angle, in Tongyeong with boats outside, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-095-3.jpg` (디테일·공간): Rolled yoga mats, cork blocks and a singing bowl, flat lay arrangement, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-100 — [헤이리] 원데이 라인댄스 원데이** · 친구 모임 · 경기 헤이리

- `cl-100-1.jpg` (대표): A cheerful dance hall with polished floor ready for a line dance class, side view with negative space on the left, in Heyri with concrete architecture, dappled sunlight through leaves, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-100-2.jpg` (과정): A line of dancers seen from behind stepping in sync, medium shot from behind, in Heyri with concrete architecture, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-100-3.jpg` (디테일·공간): Cowboy boots and sneakers lined up on a dance floor, corner view of the room, in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 클래스 · 드로잉·캘리그라피

**cl-007 ⭐ — [행궁동] 정규 캘리그라피 엽서 쓰기** · 친구 모임 · 경기 행궁동

- `cl-007-1.jpg` (대표): Hand-lettered korean calligraphy postcards with abstract brush strokes and no readable text on a white ceramic tile counter with a stack of kraft paper, three-quarter view, in a mural-alley studio in Haenggung-dong, Suwon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-007-2.jpg` (과정): Close view of three friends' hands sharing the table, writing brush strokes with a calligraphy brush pen on a postcard, side view, for a group of friends, in a mural-alley studio in Haenggung-dong, Suwon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-007-3.jpg` (디테일·공간): Brush pens, ink, blank postcards and a ceramic water dish, flat lay arrangement, workshop details in a mural-alley studio in Haenggung-dong, Suwon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-012 — [동명동] 프라이빗 캘리그라피 엽서 쓰기** · 친구 모임 · 광주 동명동

- `cl-012-1.jpg` (대표): Hand-lettered korean calligraphy postcards with abstract brush strokes and no readable text on a light oak table with a ceramic bud vase, eye-level close view, in a warm alley studio in Dongmyeong-dong, Gwangju, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-012-2.jpg` (과정): Close view of three friends' hands sharing the table, writing brush strokes with a calligraphy brush pen on a postcard, side view, for a group of friends, in a warm alley studio in Dongmyeong-dong, Gwangju, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-012-3.jpg` (디테일·공간): Brush pens, ink, blank postcards and a ceramic water dish, corner view of the room, workshop details in a warm alley studio in Dongmyeong-dong, Gwangju, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-017 — [송도] 오후 수채화 풍경 그리기** · 2인 데이트 · 인천 송도

- `cl-017-1.jpg` (대표): A watercolor landscape painting in progress on a desk on a light oak table with a terracotta pot plant, top-down flat lay, in a modern high-rise view studio in Songdo, Incheon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-017-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, painting a soft watercolor landscape with a round brush, medium shot across the table, for two, in a modern high-rise view studio in Songdo, Incheon, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-017-3.jpg` (디테일·공간): A watercolor palette, brushes, water jar and cotton paper, corner view of the room, workshop details in a modern high-rise view studio in Songdo, Incheon, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-022 — [서귀포] 프라이빗 수채화 풍경 그리기** · 2인 데이트 · 제주 서귀포

- `cl-022-1.jpg` (대표): A watercolor landscape painting in progress on a desk on a terracotta-colored tray with a small cup of tea, side view with negative space on the left, in a Jeju Seogwipo studio with tangerine trees and basalt walls, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-022-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, painting a soft watercolor landscape with a round brush, candid documentary angle, for two, in a Jeju Seogwipo studio with tangerine trees and basalt walls, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-022-3.jpg` (디테일·공간): A watercolor palette, brushes, water jar and cotton paper, shelf-level view, workshop details in a Jeju Seogwipo studio with tangerine trees and basalt walls, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-027 — [문래] 힐링 커플 초상화 드로잉** · 친구 모임 · 서울 문래

- `cl-027-1.jpg` (대표): Two simple abstract line-art portrait sketches side by side on paper, faces not detailed on a light oak table with a folded linen napkin, low angle hero shot, in a metal-workshop alley studio in Mullae, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-027-2.jpg` (과정): Close view of three friends' hands sharing the table, drawing with pencils on sketchbooks, top-down view of the work surface, for a group of friends, in a metal-workshop alley studio in Mullae, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-027-3.jpg` (디테일·공간): Pencils, charcoal, an eraser and a sketchbook, macro detail shot, workshop details in a metal-workshop alley studio in Mullae, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-032 — [강릉] 힐링 오일파스텔 드로잉** · 어린이 동반·친구 모임 · 강원 강릉

- `cl-032-1.jpg` (대표): A vivid oil pastel drawing of flowers on textured paper on a natural canvas apron spread on the table with a ceramic bud vase, side view with negative space on the left, in a seaside studio in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-032-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, blending oil pastel colors with fingertips, close-up on the hands, for a child and parent, in a seaside studio in Gangneung with a coffee street feel, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-032-3.jpg` (디테일·공간): A box of oil pastels, paper blending stumps and drawing paper, flat lay arrangement, workshop details in a seaside studio in Gangneung with a coffee street feel, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-037 — [여수] 오후 캘리그라피 엽서 쓰기** · 친구 모임·어린이 동반 · 전남 여수

- `cl-037-1.jpg` (대표): Hand-lettered korean calligraphy postcards with abstract brush strokes and no readable text on a rattan placemat with a wooden tray, top-down flat lay, in a seaside studio in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-037-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, writing brush strokes with a calligraphy brush pen on a postcard, over-the-shoulder view, for a child and parent, in a seaside studio in Yeosu with ocean view, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-037-3.jpg` (디테일·공간): Brush pens, ink, blank postcards and a ceramic water dish, close-up with blurred background, workshop details in a seaside studio in Yeosu with ocean view, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-042 — [여수] 감성 커플 초상화 드로잉** · 어린이 동반 · 전남 여수

- `cl-042-1.jpg` (대표): Two simple abstract line-art portrait sketches side by side on paper, faces not detailed on a rattan placemat with a small cup of tea, eye-level close view, in a seaside studio in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-042-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, drawing with pencils on sketchbooks, medium shot across the table, for a child and parent, in a seaside studio in Yeosu with ocean view, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-042-3.jpg` (디테일·공간): Pencils, charcoal, an eraser and a sketchbook, close-up with blurred background, workshop details in a seaside studio in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-047 — [통영] 입문 캘리그라피 엽서 쓰기** · 가족·부모님 · 경남 통영

- `cl-047-1.jpg` (대표): Hand-lettered korean calligraphy postcards with abstract brush strokes and no readable text on a terracotta-colored tray with a wooden tray, side view with negative space on the left, in a harbor studio in Tongyeong with boats outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-047-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, writing brush strokes with a calligraphy brush pen on a postcard, side view, for parents and grown-up children, in a harbor studio in Tongyeong with boats outside, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-047-3.jpg` (디테일·공간): Brush pens, ink, blank postcards and a ceramic water dish, shelf-level view, workshop details in a harbor studio in Tongyeong with boats outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-052 — [광안리] 오후 민화 그리기** · 어린이 동반 · 부산 광안리

- `cl-052-1.jpg` (대표): A korean folk painting (minhwa) of peonies in progress on a cream linen cloth with a folded linen napkin, three-quarter view, in a studio in Gwangalli, Busan with a bridge view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-052-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a peony minhwa with fine brushes and mineral colors, close-up on the hands, for a child and parent, in a studio in Gwangalli, Busan with a bridge view, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-052-3.jpg` (디테일·공간): Korean paper, mineral pigments, fine brushes and a sketch, shelf-level view, workshop details in a studio in Gwangalli, Busan with a bridge view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-057 — [전주 한옥마을] 소규모 캘리그라피 엽서 쓰기** · 어린이 동반·2인 데이트 · 전북 전주 한옥마을

- `cl-057-1.jpg` (대표): Hand-lettered korean calligraphy postcards with abstract brush strokes and no readable text on a cream linen cloth with a stack of kraft paper, slightly elevated angle, in a hanok studio in Jeonju Hanok Village with paper doors, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-057-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, writing brush strokes with a calligraphy brush pen on a postcard, candid documentary angle, for a child and parent, in a hanok studio in Jeonju Hanok Village with paper doors, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-057-3.jpg` (디테일·공간): Brush pens, ink, blank postcards and a ceramic water dish, corner view of the room, workshop details in a hanok studio in Jeonju Hanok Village with paper doors, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-062 — [일산] 힐링 아이패드 드로잉 원데이** · 친구 모임 · 경기 일산

- `cl-062-1.jpg` (대표): A tablet showing a colorful digital illustration with a stylus on a white ceramic tile counter with a stack of kraft paper, eye-level close view, in a lake-park-side studio in Ilsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-062-2.jpg` (과정): Close view of three friends' hands sharing the table, drawing on a tablet with a stylus, side view, for a group of friends, in a lake-park-side studio in Ilsan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-062-3.jpg` (디테일·공간): A tablet, stylus, color swatches on paper and a coffee cup, shelf-level view, workshop details in a lake-park-side studio in Ilsan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-067 — [성수] 프라이빗 아이패드 드로잉 원데이** · 가족·부모님·어린이 동반 · 서울 성수

- `cl-067-1.jpg` (대표): A tablet showing a colorful digital illustration with a stylus on a white ceramic tile counter with a sprig of eucalyptus, low angle hero shot, in an industrial red-brick loft studio in Seongsu, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-067-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, drawing on a tablet with a stylus, over-the-shoulder view, for a child and parent, in an industrial red-brick loft studio in Seongsu, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-067-3.jpg` (디테일·공간): A tablet, stylus, color swatches on paper and a coffee cup, shelf-level view, workshop details in an industrial red-brick loft studio in Seongsu, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-072 — [행궁동] 입문 오일파스텔 드로잉** · 2인 데이트 · 경기 행궁동

- `cl-072-1.jpg` (대표): A vivid oil pastel drawing of flowers on textured paper on a white ceramic tile counter with a sprig of eucalyptus, slightly elevated angle, in a mural-alley studio in Haenggung-dong, Suwon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-072-2.jpg` (과정): Close view of two people's hands working side by side, matching sleeves, blending oil pastel colors with fingertips, medium shot across the table, for two, in a mural-alley studio in Haenggung-dong, Suwon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-072-3.jpg` (디테일·공간): A box of oil pastels, paper blending stumps and drawing paper, shelf-level view, workshop details in a mural-alley studio in Haenggung-dong, Suwon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-077 — [가평] 감성 수채화 풍경 그리기** · 가족·부모님·어린이 동반 · 경기 가평

- `cl-077-1.jpg` (대표): A watercolor landscape painting in progress on a desk on a weathered walnut workbench with a stack of kraft paper, top-down flat lay, in a lakeside studio in Gapyeong surrounded by greenery, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-077-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a soft watercolor landscape with a round brush, over-the-shoulder view, for a child and parent, in a lakeside studio in Gapyeong surrounded by greenery, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-077-3.jpg` (디테일·공간): A watercolor palette, brushes, water jar and cotton paper, macro detail shot, workshop details in a lakeside studio in Gapyeong surrounded by greenery, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-082 — [경주 황리단길] 정규 민화 그리기** · 친구 모임 · 경북 경주 황리단길

- `cl-082-1.jpg` (대표): A korean folk painting (minhwa) of peonies in progress on a white ceramic tile counter with a sprig of dried lavender, slightly elevated angle, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-082-2.jpg` (과정): Close view of three friends' hands sharing the table, painting a peony minhwa with fine brushes and mineral colors, top-down view of the work surface, for a group of friends, in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-082-3.jpg` (디테일·공간): Korean paper, mineral pigments, fine brushes and a sketch, wide shot of the space, workshop details in a hanok studio on Hwangridan-gil, Gyeongju with tiled roofs, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-087 — [여수] 스페셜 수채화 풍경 그리기** · 어린이 동반 · 전남 여수

- `cl-087-1.jpg` (대표): A watercolor landscape painting in progress on a desk on a rattan placemat with a folded linen napkin, three-quarter view, in a seaside studio in Yeosu with ocean view, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-087-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a soft watercolor landscape with a round brush, top-down view of the work surface, for a child and parent, in a seaside studio in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-087-3.jpg` (디테일·공간): A watercolor palette, brushes, water jar and cotton paper, corner view of the room, workshop details in a seaside studio in Yeosu with ocean view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-092 — [수성못] 입문 수채화 풍경 그리기** · 어린이 동반 · 대구 수성못

- `cl-092-1.jpg` (대표): A watercolor landscape painting in progress on a desk on a rattan placemat with a folded linen napkin, eye-level close view, in a lakeside studio near Suseong Lake in Daegu, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-092-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a soft watercolor landscape with a round brush, side view, for a child and parent, in a lakeside studio near Suseong Lake in Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-092-3.jpg` (디테일·공간): A watercolor palette, brushes, water jar and cotton paper, wide shot of the space, workshop details in a lakeside studio near Suseong Lake in Daegu, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**cl-097 — [단양] 감성 오일파스텔 드로잉** · 친구 모임·2인 데이트 · 충북 단양

- `cl-097-1.jpg` (대표): A vivid oil pastel drawing of flowers on textured paper on a rattan placemat with a stack of kraft paper, top-down flat lay, in a riverside studio in Danyang with limestone cliffs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-097-2.jpg` (과정): Close view of three friends' hands sharing the table, blending oil pastel colors with fingertips, side view, for a group of friends, in a riverside studio in Danyang with limestone cliffs, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `cl-097-3.jpg` (디테일·공간): A box of oil pastels, paper blending stumps and drawing paper, shelf-level view, workshop details in a riverside studio in Danyang with limestone cliffs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

### B-3. 체험 (100개 · `products/experience/`)

#### 체험 · 어린이 체험

**ex-001 ⭐ — [일산] 알러지프리 어린이 배쓰밤 & 젤리비누 4종 키즈 클래스** · 어린이 동반·가족·부모님 · 경기 일산

- `ex-001-1.jpg` (대표): Colorful bath bombs and jiggly jelly soaps in fun shapes on a rattan placemat with a folded linen napkin, low angle hero shot, in a lake-park-side studio in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-001-2.jpg` (과정): Close view of a child's small hands pressing bath bomb mixture into a mold, candid documentary angle, for a child and parent, in a lake-park-side studio in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-001-3.jpg` (디테일·공간): Bath bomb molds, natural colorants and jelly soap cubes, flat lay arrangement, workshop details in a lake-park-side studio in Ilsan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-003 — [평창] 원데이 어린이 도예 놀이** · 가족·부모님·어린이 동반 · 강원 평창

- `ex-003-1.jpg` (대표): Small colorful clay creations made by children on a table on a light oak table with a folded linen napkin, slightly elevated angle, in a mountain cabin studio in Pyeongchang with pine trees outside, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-003-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, candid documentary angle, for a child and parent, in a mountain cabin studio in Pyeongchang with pine trees outside, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-003-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, corner view of the room, workshop details in a mountain cabin studio in Pyeongchang with pine trees outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-008 — [일산] 스페셜 젤리비누 키즈 클래스** · 어린이 동반 · 경기 일산

- `ex-008-1.jpg` (대표): Rows of colorful jiggly jelly soaps in fun shapes on a pale concrete tabletop with a sprig of eucalyptus, low angle hero shot, in a lake-park-side studio in Ilsan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-008-2.jpg` (과정): Close view of a child's small hands pouring jelly soap into molds, side view, for a child and parent, in a lake-park-side studio in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-008-3.jpg` (디테일·공간): Jelly soap molds, color drops and small cups, macro detail shot, workshop details in a lake-park-side studio in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-013 — [개항로] 오후 어린이 도예 놀이** · 어린이 동반 · 인천 개항로

- `ex-013-1.jpg` (대표): Small colorful clay creations made by children on a table on a cream linen cloth with a sprig of dried lavender, slightly elevated angle, in a retro port-town studio on Gaehang-ro, Incheon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-013-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, over-the-shoulder view, for a child and parent, in a retro port-town studio on Gaehang-ro, Incheon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-013-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, shelf-level view, workshop details in a retro port-town studio on Gaehang-ro, Incheon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-018 — [순천] 소규모 어린이 도예 놀이** · 어린이 동반 · 전남 순천

- `ex-018-1.jpg` (대표): Small colorful clay creations made by children on a table on a terracotta-colored tray with a folded linen napkin, three-quarter view, in a garden-side studio in Suncheon with reeds, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-018-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, over-the-shoulder view, for a child and parent, in a garden-side studio in Suncheon with reeds, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-018-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, corner view of the room, workshop details in a garden-side studio in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-023 — [공주] 오후 어린이 도예 놀이** · 가족·부모님·어린이 동반 · 충남 공주

- `ex-023-1.jpg` (대표): Small colorful clay creations made by children on a table on a cream linen cloth with a stack of kraft paper, eye-level close view, in a quiet historic-town studio in Gongju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-023-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, over-the-shoulder view, for a child and parent, in a quiet historic-town studio in Gongju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-023-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, wide shot of the space, workshop details in a quiet historic-town studio in Gongju, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-028 — [청주] 주말 곤충 관찰 체험** · 가족·부모님·어린이 동반 · 충북 청주

- `ex-028-1.jpg` (대표): A magnifying glass over a beetle on a leaf in a forest, slightly elevated angle, in Cheongju with clean white shelves, clean north-facing window light, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-028-2.jpg` (과정): A child's hands holding a magnifying glass over leaves, eye-level view, in Cheongju with clean white shelves, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-028-3.jpg` (디테일·공간): A bug viewer box, magnifying glass and field notebook, corner view of the room, in Cheongju with clean white shelves, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-033 ⭐ — [북촌] 소규모 슬라임 만들기** · 어린이 동반 · 서울 북촌

- `ex-033-1.jpg` (대표): Bowls of colorful glossy slime with glitter on a cream linen cloth with a sprig of dried lavender, side view with negative space on the left, in a hanok studio in Bukchon, Seoul with a small courtyard, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-033-2.jpg` (과정): Close view of a child's small hands stretching rainbow slime, close-up on the hands, for a child and parent, in a hanok studio in Bukchon, Seoul with a small courtyard, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-033-3.jpg` (디테일·공간): Slime ingredients, glitter, cups and spatulas, flat lay arrangement, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-038 — [안동] 힐링 어린이 과학 실험** · 어린이 동반·가족·부모님 · 경북 안동

- `ex-038-1.jpg` (대표): Colorful science experiment beakers bubbling on a table, low angle hero shot, in Andong with old wooden furniture, warm late-afternoon sunlight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-038-2.jpg` (과정): A child's small hands mixing colored liquids in a beaker, distant wide view, in Andong with old wooden furniture, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-038-3.jpg` (디테일·공간): Beakers, safety goggles, droppers and baking soda, macro detail shot, in Andong with old wooden furniture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-043 — [통영] 입문 곤충 관찰 체험** · 가족·부모님·어린이 동반 · 경남 통영

- `ex-043-1.jpg` (대표): A magnifying glass over a beetle on a leaf in a forest, slightly elevated angle, in Tongyeong with boats outside, warm lamp light mixed with daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-043-2.jpg` (과정): A child's hands holding a magnifying glass over leaves, wide shot from behind, in Tongyeong with boats outside, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-043-3.jpg` (디테일·공간): A bug viewer box, magnifying glass and field notebook, flat lay arrangement, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-048 — [보정동] 힐링 어린이 도예 놀이** · 가족·부모님·어린이 동반 · 경기 보정동

- `ex-048-1.jpg` (대표): Small colorful clay creations made by children on a table on a weathered walnut workbench with a sprig of dried lavender, slightly elevated angle, in a cafe-street studio in Bojeong-dong with white walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-048-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, side view, for a child and parent, in a cafe-street studio in Bojeong-dong with white walls, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-048-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, flat lay arrangement, workshop details in a cafe-street studio in Bojeong-dong with white walls, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-053 — [문래] 원데이 젤리비누 키즈 클래스** · 가족·부모님·어린이 동반 · 서울 문래

- `ex-053-1.jpg` (대표): Rows of colorful jiggly jelly soaps in fun shapes on a weathered walnut workbench with a terracotta pot plant, three-quarter view, in a metal-workshop alley studio in Mullae, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-053-2.jpg` (과정): Close view of a child's small hands pouring jelly soap into molds, close-up on the hands, for a child and parent, in a metal-workshop alley studio in Mullae, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-053-3.jpg` (디테일·공간): Jelly soap molds, color drops and small cups, shelf-level view, workshop details in a metal-workshop alley studio in Mullae, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-058 — [일산] 오후 어린이 도예 놀이** · 어린이 동반 · 경기 일산

- `ex-058-1.jpg` (대표): Small colorful clay creations made by children on a table on a white ceramic tile counter with a terracotta pot plant, low angle hero shot, in a lake-park-side studio in Ilsan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-058-2.jpg` (과정): Close view of a child's small hands squishing clay into a little bowl, close-up on the hands, for a child and parent, in a lake-park-side studio in Ilsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-058-3.jpg` (디테일·공간): Soft clay, child-safe tools and aprons, close-up with blurred background, workshop details in a lake-park-side studio in Ilsan, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-063 — [속초] 스페셜 키즈 쿠키 만들기** · 어린이 동반 · 강원 속초

- `ex-063-1.jpg` (대표): Cute animal-shaped cookies decorated by children on a weathered walnut workbench with a wooden tray, top-down flat lay, in a seaside studio in Sokcho with mountains behind, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-063-2.jpg` (과정): Close view of a child's small hands pressing cookie cutters into dough, close-up on the hands, for a child and parent, in a seaside studio in Sokcho with mountains behind, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-063-3.jpg` (디테일·공간): Cookie cutters, dough and colorful sprinkles, shelf-level view, workshop details in a seaside studio in Sokcho with mountains behind, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-068 — [헤이리] 힐링 슬라임 만들기** · 가족·부모님·어린이 동반 · 경기 헤이리

- `ex-068-1.jpg` (대표): Bowls of colorful glossy slime with glitter on a natural canvas apron spread on the table with a sprig of dried lavender, slightly elevated angle, in an artistic village studio in Heyri with concrete architecture, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-068-2.jpg` (과정): Close view of a child's small hands stretching rainbow slime, candid documentary angle, for a child and parent, in an artistic village studio in Heyri with concrete architecture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-068-3.jpg` (디테일·공간): Slime ingredients, glitter, cups and spatulas, flat lay arrangement, workshop details in an artistic village studio in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-073 — [신사] 감성 곤충 관찰 체험** · 가족·부모님·어린이 동반 · 서울 신사

- `ex-073-1.jpg` (대표): A magnifying glass over a beetle on a leaf in a forest, slightly elevated angle, in Sinsa-dong, Seoul, bright diffused daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-073-2.jpg` (과정): A child's hands holding a magnifying glass over leaves, candid documentary angle, in Sinsa-dong, Seoul, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-073-3.jpg` (디테일·공간): A bug viewer box, magnifying glass and field notebook, shelf-level view, in Sinsa-dong, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-078 — [샤로수길] 프라이빗 곤충 관찰 체험** · 어린이 동반 · 서울 샤로수길

- `ex-078-1.jpg` (대표): A magnifying glass over a beetle on a leaf in a forest, top-down flat lay, in Sharosu-gil, Seoul, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-078-2.jpg` (과정): A child's hands holding a magnifying glass over leaves, candid documentary angle, in Sharosu-gil, Seoul, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-078-3.jpg` (디테일·공간): A bug viewer box, magnifying glass and field notebook, corner view of the room, in Sharosu-gil, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-083 — [담양] 오후 슬라임 만들기** · 가족·부모님·어린이 동반 · 전남 담양

- `ex-083-1.jpg` (대표): Bowls of colorful glossy slime with glitter on a white ceramic tile counter with a folded linen napkin, three-quarter view, in a bamboo-forest studio in Damyang, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-083-2.jpg` (과정): Close view of a child's small hands stretching rainbow slime, close-up on the hands, for a child and parent, in a bamboo-forest studio in Damyang, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-083-3.jpg` (디테일·공간): Slime ingredients, glitter, cups and spatulas, wide shot of the space, workshop details in a bamboo-forest studio in Damyang, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-088 — [망원] 감성 곤충 관찰 체험** · 어린이 동반 · 서울 망원

- `ex-088-1.jpg` (대표): A magnifying glass over a beetle on a leaf in a forest, slightly elevated angle, in Mangwon-dong, Seoul, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-088-2.jpg` (과정): A child's hands holding a magnifying glass over leaves, high angle view, in Mangwon-dong, Seoul, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-088-3.jpg` (디테일·공간): A bug viewer box, magnifying glass and field notebook, flat lay arrangement, in Mangwon-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-093 — [행궁동] 힐링 어린이 과학 실험** · 어린이 동반·가족·부모님 · 경기 행궁동

- `ex-093-1.jpg` (대표): Colorful science experiment beakers bubbling on a table, top-down flat lay, in Haenggung-dong, Suwon, soft morning window light, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-093-2.jpg` (과정): A child's small hands mixing colored liquids in a beaker, candid documentary angle, in Haenggung-dong, Suwon, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-093-3.jpg` (디테일·공간): Beakers, safety goggles, droppers and baking soda, wide shot of the space, in Haenggung-dong, Suwon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-098 — [공주] 프라이빗 젤리비누 키즈 클래스** · 가족·부모님·어린이 동반 · 충남 공주

- `ex-098-1.jpg` (대표): Rows of colorful jiggly jelly soaps in fun shapes on a pale concrete tabletop with a sprig of eucalyptus, slightly elevated angle, in a quiet historic-town studio in Gongju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-098-2.jpg` (과정): Close view of a child's small hands pouring jelly soap into molds, candid documentary angle, for a child and parent, in a quiet historic-town studio in Gongju, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-098-3.jpg` (디테일·공간): Jelly soap molds, color drops and small cups, close-up with blurred background, workshop details in a quiet historic-town studio in Gongju, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 체험 · 가족 나들이

**ex-002 — [양평] 힐링 가족 캠핑 쿠킹** · 가족·부모님 · 경기 양평

- `ex-002-1.jpg` (대표): A campsite cooking scene with a cast iron skillet over a fire, slightly elevated angle, in Yangpyeong by the river, soft morning window light, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-002-2.jpg` (과정): A family seen from behind grilling skewers at a campsite, candid documentary angle, in Yangpyeong by the river, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-002-3.jpg` (디테일·공간): A camping stove, skewers, vegetables and enamel mugs, flat lay arrangement, in Yangpyeong by the river, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-007 — [전주 한옥마을] 감성 갯벌 체험** · 가족·부모님·어린이 동반 · 전북 전주 한옥마을

- `ex-007-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, top-down flat lay, in Jeonju Hanok Village with paper doors, soft morning window light, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-007-2.jpg` (과정): People seen from behind digging clams on a mudflat, eye-level view, in Jeonju Hanok Village with paper doors, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-007-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, wide shot of the space, in Jeonju Hanok Village with paper doors, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-012 — [공주] 프라이빗 갯벌 체험** · 가족·부모님 · 충남 공주

- `ex-012-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, low angle hero shot, in Gongju, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-012-2.jpg` (과정): People seen from behind digging clams on a mudflat, medium shot from behind, in Gongju, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-012-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, macro detail shot, in Gongju, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-017 — [안동] 주말 치즈 만들기 목장** · 어린이 동반 · 경북 안동

- `ex-017-1.jpg` (대표): Fresh handmade cheese on a board at a dairy farm on a terracotta-colored tray with a small cup of tea, three-quarter view, in a traditional studio in Andong with old wooden furniture, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-017-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, stretching fresh mozzarella curds in warm water, top-down view of the work surface, for a child and parent, in a traditional studio in Andong with old wooden furniture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-017-3.jpg` (디테일·공간): Milk pails, cheese molds and curds, flat lay arrangement, workshop details in a traditional studio in Andong with old wooden furniture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-022 — [여수] 힐링 고구마 캐기 체험** · 가족·부모님 · 전남 여수

- `ex-022-1.jpg` (대표): Freshly dug sweet potatoes in a field, three-quarter view, in Yeosu with ocean view, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-022-2.jpg` (과정): Hands pulling sweet potatoes out of the soil, high angle view, in Yeosu with ocean view, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-022-3.jpg` (디테일·공간): A small hoe, gloves and a basket of sweet potatoes, macro detail shot, in Yeosu with ocean view, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-027 — [청주] 주말 전통 떡메치기** · 어린이 동반 · 충북 청주

- `ex-027-1.jpg` (대표): Freshly pounded korean rice cakes coated with bean powder, eye-level close view, in Cheongju with clean white shelves, dappled sunlight through leaves, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-027-2.jpg` (과정): Pounding rice dough with a wooden mallet in a trough, distant wide view, in Cheongju with clean white shelves, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-027-3.jpg` (디테일·공간): A wooden mallet, rice dough and bean powder, corner view of the room, in Cheongju with clean white shelves, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-032 — [가평] 오후 고구마 캐기 체험** · 어린이 동반 · 경기 가평

- `ex-032-1.jpg` (대표): Freshly dug sweet potatoes in a field, slightly elevated angle, in Gapyeong surrounded by greenery, gentle overcast daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-032-2.jpg` (과정): Hands pulling sweet potatoes out of the soil, distant wide view, in Gapyeong surrounded by greenery, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-032-3.jpg` (디테일·공간): A small hoe, gloves and a basket of sweet potatoes, wide shot of the space, in Gapyeong surrounded by greenery, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-037 — [영도] 프라이빗 갯벌 체험** · 어린이 동반 · 부산 영도

- `ex-037-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, top-down flat lay, in Yeongdo, Busan, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-037-2.jpg` (과정): People seen from behind digging clams on a mudflat, eye-level view, in Yeongdo, Busan, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-037-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, corner view of the room, in Yeongdo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-042 — [담양] 주말 갯벌 체험** · 어린이 동반 · 전남 담양

- `ex-042-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, low angle hero shot, in Damyang, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-042-2.jpg` (과정): People seen from behind digging clams on a mudflat, distant wide view, in Damyang, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-042-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, close-up with blurred background, in Damyang, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-047 — [속초] 감성 갯벌 체험** · 어린이 동반 · 강원 속초

- `ex-047-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, top-down flat lay, in Sokcho with mountains behind, clean north-facing window light, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-047-2.jpg` (과정): People seen from behind digging clams on a mudflat, medium shot from behind, in Sokcho with mountains behind, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-047-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, flat lay arrangement, in Sokcho with mountains behind, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-052 — [군산] 소규모 고구마 캐기 체험** · 가족·부모님 · 전북 군산

- `ex-052-1.jpg` (대표): Freshly dug sweet potatoes in a field, low angle hero shot, in Gunsan with old wooden windows, dappled sunlight through leaves, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-052-2.jpg` (과정): Hands pulling sweet potatoes out of the soil, distant wide view, in Gunsan with old wooden windows, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-052-3.jpg` (디테일·공간): A small hoe, gloves and a basket of sweet potatoes, close-up with blurred background, in Gunsan with old wooden windows, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-057 — [제주 애월] 주말 전통 떡메치기** · 가족·부모님 · 제주 제주 애월

- `ex-057-1.jpg` (대표): Freshly pounded korean rice cakes coated with bean powder, side view with negative space on the left, in a Jeju Aewol with ocean view and basalt stone walls, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-057-2.jpg` (과정): Pounding rice dough with a wooden mallet in a trough, high angle view, in a Jeju Aewol with ocean view and basalt stone walls, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-057-3.jpg` (디테일·공간): A wooden mallet, rice dough and bean powder, macro detail shot, in a Jeju Aewol with ocean view and basalt stone walls, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-062 — [태안] 소규모 갯벌 체험** · 가족·부모님 · 충남 태안

- `ex-062-1.jpg` (대표): A wide tidal mudflat at low tide with small channels, slightly elevated angle, in Taean near pine forest and beach, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-062-2.jpg` (과정): People seen from behind digging clams on a mudflat, distant wide view, in Taean near pine forest and beach, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-062-3.jpg` (디테일·공간): Rubber boots, a small rake and a bucket of clams, close-up with blurred background, in Taean near pine forest and beach, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-067 — [유성] 프라이빗 전통 떡메치기** · 가족·부모님 · 대전 유성

- `ex-067-1.jpg` (대표): Freshly pounded korean rice cakes coated with bean powder, eye-level close view, in Yuseong, Daejeon, dappled sunlight through leaves, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-067-2.jpg` (과정): Pounding rice dough with a wooden mallet in a trough, candid documentary angle, in Yuseong, Daejeon, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-067-3.jpg` (디테일·공간): A wooden mallet, rice dough and bean powder, corner view of the room, in Yuseong, Daejeon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-072 — [강릉] 소규모 가족 캠핑 쿠킹** · 가족·부모님 · 강원 강릉

- `ex-072-1.jpg` (대표): A campsite cooking scene with a cast iron skillet over a fire, side view with negative space on the left, in Gangneung with a coffee street feel, warm late-afternoon sunlight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-072-2.jpg` (과정): A family seen from behind grilling skewers at a campsite, high angle view, in Gangneung with a coffee street feel, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-072-3.jpg` (디테일·공간): A camping stove, skewers, vegetables and enamel mugs, wide shot of the space, in Gangneung with a coffee street feel, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-077 — [행궁동] 정규 가족 캠핑 쿠킹** · 가족·부모님 · 경기 행궁동

- `ex-077-1.jpg` (대표): A campsite cooking scene with a cast iron skillet over a fire, slightly elevated angle, in Haenggung-dong, Suwon, warm lamp light mixed with daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-077-2.jpg` (과정): A family seen from behind grilling skewers at a campsite, wide shot from behind, in Haenggung-dong, Suwon, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-077-3.jpg` (디테일·공간): A camping stove, skewers, vegetables and enamel mugs, macro detail shot, in Haenggung-dong, Suwon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-082 — [제주 애월] 오후 딸기 따기 농장 체험** · 어린이 동반 · 제주 제주 애월

- `ex-082-1.jpg` (대표): Ripe red strawberries in a greenhouse farm, slightly elevated angle, in a Jeju Aewol with ocean view and basalt stone walls, gentle overcast daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-082-2.jpg` (과정): Hands picking strawberries into a small basket, wide shot from behind, in a Jeju Aewol with ocean view and basalt stone walls, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-082-3.jpg` (디테일·공간): A strawberry basket, scissors and rows of strawberry plants, wide shot of the space, in a Jeju Aewol with ocean view and basalt stone walls, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-087 — [행궁동] 프라이빗 딸기 따기 농장 체험** · 어린이 동반 · 경기 행궁동

- `ex-087-1.jpg` (대표): Ripe red strawberries in a greenhouse farm, low angle hero shot, in Haenggung-dong, Suwon, dappled sunlight through leaves, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-087-2.jpg` (과정): Hands picking strawberries into a small basket, distant wide view, in Haenggung-dong, Suwon, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-087-3.jpg` (디테일·공간): A strawberry basket, scissors and rows of strawberry plants, flat lay arrangement, in Haenggung-dong, Suwon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-092 — [영도] 스페셜 전통 떡메치기** · 어린이 동반·가족·부모님 · 부산 영도

- `ex-092-1.jpg` (대표): Freshly pounded korean rice cakes coated with bean powder, top-down flat lay, in Yeongdo, Busan, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-092-2.jpg` (과정): Pounding rice dough with a wooden mallet in a trough, candid documentary angle, in Yeongdo, Busan, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-092-3.jpg` (디테일·공간): A wooden mallet, rice dough and bean powder, macro detail shot, in Yeongdo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-097 — [개항로] 오후 고구마 캐기 체험** · 가족·부모님·어린이 동반 · 인천 개항로

- `ex-097-1.jpg` (대표): Freshly dug sweet potatoes in a field, side view with negative space on the left, in Gaehang-ro, Incheon, dappled sunlight through leaves, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-097-2.jpg` (과정): Hands pulling sweet potatoes out of the soil, high angle view, in Gaehang-ro, Incheon, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-097-3.jpg` (디테일·공간): A small hoe, gloves and a basket of sweet potatoes, close-up with blurred background, in Gaehang-ro, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 체험 · 여행 체험

**ex-004 — [여수] 스페셜 섬 카약 투어** · 친구 모임·가족·부모님 · 전남 여수

- `ex-004-1.jpg` (대표): Sea kayaks paddling along a green island coastline, low angle hero shot, in Yeosu with ocean view, soft morning window light, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-004-2.jpg` (과정): Kayakers seen from behind paddling on calm sea, wide shot from behind, in Yeosu with ocean view, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-004-3.jpg` (디테일·공간): Kayak paddles, life jackets and a dry bag on the beach, corner view of the room, in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-009 — [춘천] 정규 별 보기 투어** · 가족·부모님 · 강원 춘천

- `ex-009-1.jpg` (대표): A starry night sky over a dark field with a telescope, three-quarter view, in Chuncheon with soft mist outside, late dusk blue hour, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-009-2.jpg` (과정): People seen from behind looking through a telescope at night, eye-level view, in Chuncheon with soft mist outside, night with soft lantern light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-009-3.jpg` (디테일·공간): A telescope, red flashlight and star map, wide shot of the space, in Chuncheon with soft mist outside, late dusk blue hour. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-014 — [창원] 감성 자전거 투어** · 친구 모임 · 경남 창원

- `ex-014-1.jpg` (대표): Rental bicycles on a scenic riverside path, top-down flat lay, in Changwon with large windows, warm late-afternoon sunlight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-014-2.jpg` (과정): Cyclists seen from behind riding along a path, medium shot from behind, in Changwon with large windows, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-014-3.jpg` (디테일·공간): A bicycle helmet, water bottle and route map, shelf-level view, in Changwon with large windows, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-019 ⭐ — [강릉] 힐링 서핑 입문 강습** · 가족·부모님 · 강원 강릉

- `ex-019-1.jpg` (대표): Surfboards lined up on a sandy beach with gentle waves, low angle hero shot, in Gangneung with a coffee street feel, clean north-facing window light, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-019-2.jpg` (과정): Beginner surfers seen from behind carrying boards into the sea, medium shot from behind, in Gangneung with a coffee street feel, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-019-3.jpg` (디테일·공간): A surfboard, leash and wetsuit on the sand, flat lay arrangement, in Gangneung with a coffee street feel, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-024 — [안동] 스페셜 패러글라이딩 체험** · 가족·부모님 · 경북 안동

- `ex-024-1.jpg` (대표): A colorful paraglider soaring over green mountains, eye-level close view, in Andong with old wooden furniture, bright diffused daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-024-2.jpg` (과정): A tandem paraglider seen from far away launching from a hill, wide shot from behind, in Andong with old wooden furniture, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-024-3.jpg` (디테일·공간): A paraglider wing laid out on grass and a helmet, shelf-level view, in Andong with old wooden furniture, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-029 — [평창] 힐링 자전거 투어** · 가족·부모님 · 강원 평창

- `ex-029-1.jpg` (대표): Rental bicycles on a scenic riverside path, top-down flat lay, in Pyeongchang with pine trees outside, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-029-2.jpg` (과정): Cyclists seen from behind riding along a path, distant wide view, in Pyeongchang with pine trees outside, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-029-3.jpg` (디테일·공간): A bicycle helmet, water bottle and route map, shelf-level view, in Pyeongchang with pine trees outside, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-034 — [한남] 주말 해녀 체험** · 가족·부모님 · 서울 한남

- `ex-034-1.jpg` (대표): Jeju haenyeo diving gear and a buoy on a basalt shore, slightly elevated angle, in Hannam-dong, Seoul, clean north-facing window light, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-034-2.jpg` (과정): A person seen from behind snorkeling near the rocky shore, wide shot from behind, in Hannam-dong, Seoul, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-034-3.jpg` (디테일·공간): A net bag, a buoy (tewak) and diving fins, flat lay arrangement, in Hannam-dong, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-039 — [문래] 오후 섬 카약 투어** · 2인 데이트 · 서울 문래

- `ex-039-1.jpg` (대표): Sea kayaks paddling along a green island coastline, eye-level close view, in Mullae, Seoul, gentle overcast daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-039-2.jpg` (과정): Kayakers seen from behind paddling on calm sea, medium shot from behind, in Mullae, Seoul, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-039-3.jpg` (디테일·공간): Kayak paddles, life jackets and a dry bag on the beach, shelf-level view, in Mullae, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-044 — [제주 애월] 감성 별 보기 투어** · 가족·부모님·2인 데이트 · 제주 제주 애월

- `ex-044-1.jpg` (대표): A starry night sky over a dark field with a telescope, eye-level close view, in a Jeju Aewol with ocean view and basalt stone walls, a moonlit night, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-044-2.jpg` (과정): People seen from behind looking through a telescope at night, eye-level view, in a Jeju Aewol with ocean view and basalt stone walls, night with soft lantern light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-044-3.jpg` (디테일·공간): A telescope, red flashlight and star map, corner view of the room, in a Jeju Aewol with ocean view and basalt stone walls, a starry night. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-049 — [여수] 스페셜 해녀 체험** · 친구 모임·가족·부모님 · 전남 여수

- `ex-049-1.jpg` (대표): Jeju haenyeo diving gear and a buoy on a basalt shore, slightly elevated angle, in Yeosu with ocean view, dappled sunlight through leaves, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-049-2.jpg` (과정): A person seen from behind snorkeling near the rocky shore, medium shot from behind, in Yeosu with ocean view, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-049-3.jpg` (디테일·공간): A net bag, a buoy (tewak) and diving fins, wide shot of the space, in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-054 — [전주 한옥마을] 소규모 해녀 체험** · 2인 데이트·친구 모임 · 전북 전주 한옥마을

- `ex-054-1.jpg` (대표): Jeju haenyeo diving gear and a buoy on a basalt shore, side view with negative space on the left, in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-054-2.jpg` (과정): A person seen from behind snorkeling near the rocky shore, wide shot from behind, in Jeonju Hanok Village with paper doors, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-054-3.jpg` (디테일·공간): A net bag, a buoy (tewak) and diving fins, corner view of the room, in Jeonju Hanok Village with paper doors, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-059 — [전주 한옥마을] 원데이 패러글라이딩 체험** · 친구 모임·2인 데이트 · 전북 전주 한옥마을

- `ex-059-1.jpg` (대표): A colorful paraglider soaring over green mountains, three-quarter view, in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-059-2.jpg` (과정): A tandem paraglider seen from far away launching from a hill, high angle view, in Jeonju Hanok Village with paper doors, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-059-3.jpg` (디테일·공간): A paraglider wing laid out on grass and a helmet, close-up with blurred background, in Jeonju Hanok Village with paper doors, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-064 — [가평] 스페셜 별 보기 투어** · 친구 모임 · 경기 가평

- `ex-064-1.jpg` (대표): A starry night sky over a dark field with a telescope, top-down flat lay, in Gapyeong surrounded by greenery, blue hour with glowing lights, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-064-2.jpg` (과정): People seen from behind looking through a telescope at night, wide shot from behind, in Gapyeong surrounded by greenery, night with soft lantern light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-064-3.jpg` (디테일·공간): A telescope, red flashlight and star map, close-up with blurred background, in Gapyeong surrounded by greenery, a clear night with a deep blue sky. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-069 — [군산] 스페셜 해녀 체험** · 친구 모임 · 전북 군산

- `ex-069-1.jpg` (대표): Jeju haenyeo diving gear and a buoy on a basalt shore, side view with negative space on the left, in Gunsan with old wooden windows, bright diffused daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-069-2.jpg` (과정): A person seen from behind snorkeling near the rocky shore, wide shot from behind, in Gunsan with old wooden windows, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-069-3.jpg` (디테일·공간): A net bag, a buoy (tewak) and diving fins, macro detail shot, in Gunsan with old wooden windows, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-074 — [속초] 원데이 섬 카약 투어** · 친구 모임 · 강원 속초

- `ex-074-1.jpg` (대표): Sea kayaks paddling along a green island coastline, three-quarter view, in Sokcho with mountains behind, warm late-afternoon sunlight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-074-2.jpg` (과정): Kayakers seen from behind paddling on calm sea, candid documentary angle, in Sokcho with mountains behind, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-074-3.jpg` (디테일·공간): Kayak paddles, life jackets and a dry bag on the beach, macro detail shot, in Sokcho with mountains behind, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-079 — [공주] 주말 자전거 투어** · 2인 데이트 · 충남 공주

- `ex-079-1.jpg` (대표): Rental bicycles on a scenic riverside path, slightly elevated angle, in Gongju, clean north-facing window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-079-2.jpg` (과정): Cyclists seen from behind riding along a path, candid documentary angle, in Gongju, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-079-3.jpg` (디테일·공간): A bicycle helmet, water bottle and route map, flat lay arrangement, in Gongju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-084 — [대흥동] 소규모 해녀 체험** · 친구 모임 · 대전 대흥동

- `ex-084-1.jpg` (대표): Jeju haenyeo diving gear and a buoy on a basalt shore, side view with negative space on the left, in Daeheung-dong, Daejeon, warm lamp light mixed with daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-084-2.jpg` (과정): A person seen from behind snorkeling near the rocky shore, medium shot from behind, in Daeheung-dong, Daejeon, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-084-3.jpg` (디테일·공간): A net bag, a buoy (tewak) and diving fins, corner view of the room, in Daeheung-dong, Daejeon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-089 — [통영] 스페셜 별 보기 투어** · 2인 데이트·친구 모임 · 경남 통영

- `ex-089-1.jpg` (대표): A starry night sky over a dark field with a telescope, top-down flat lay, in Tongyeong with boats outside, a clear night with a deep blue sky, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-089-2.jpg` (과정): People seen from behind looking through a telescope at night, distant wide view, in Tongyeong with boats outside, night with soft lantern light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-089-3.jpg` (디테일·공간): A telescope, red flashlight and star map, wide shot of the space, in Tongyeong with boats outside, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-094 — [청주] 스페셜 패러글라이딩 체험** · 가족·부모님 · 충북 청주

- `ex-094-1.jpg` (대표): A colorful paraglider soaring over green mountains, side view with negative space on the left, in Cheongju with clean white shelves, gentle overcast daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-094-2.jpg` (과정): A tandem paraglider seen from far away launching from a hill, high angle view, in Cheongju with clean white shelves, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-094-3.jpg` (디테일·공간): A paraglider wing laid out on grass and a helmet, macro detail shot, in Cheongju with clean white shelves, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-099 — [대흥동] 오후 자전거 투어** · 친구 모임 · 대전 대흥동

- `ex-099-1.jpg` (대표): Rental bicycles on a scenic riverside path, low angle hero shot, in Daeheung-dong, Daejeon, dappled sunlight through leaves, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-099-2.jpg` (과정): Cyclists seen from behind riding along a path, medium shot from behind, in Daeheung-dong, Daejeon, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-099-3.jpg` (디테일·공간): A bicycle helmet, water bottle and route map, macro detail shot, in Daeheung-dong, Daejeon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 체험 · 지역체험

**ex-005 — [한남] 입문 시장 투어 & 쿠킹** · 어린이 동반 · 서울 한남

- `ex-005-1.jpg` (대표): A lively korean traditional market stall with fresh produce, eye-level close view, in Hannam-dong, Seoul, golden hour light through the window, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-005-2.jpg` (과정): Picking fresh vegetables at a market stall, hands only, medium shot from behind, in Hannam-dong, Seoul, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-005-3.jpg` (디테일·공간): A woven basket with market vegetables and a recipe card, flat lay arrangement, in Hannam-dong, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-010 — [강릉] 입문 전통 매듭 체험** · 어린이 동반 · 강원 강릉

- `ex-010-1.jpg` (대표): Colorful korean traditional knot ornaments (maedeup) on a terracotta-colored tray with a stack of kraft paper, side view with negative space on the left, in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-010-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, tying a traditional Korean knot with silk cords, close-up on the hands, for a child and parent, in a seaside studio in Gangneung with a coffee street feel, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-010-3.jpg` (디테일·공간): Silk cords in bright colors and finished knot tassels, wide shot of the space, workshop details in a seaside studio in Gangneung with a coffee street feel, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-015 — [나성동] 감성 시장 투어 & 쿠킹** · 어린이 동반·친구 모임 · 세종 나성동

- `ex-015-1.jpg` (대표): A lively korean traditional market stall with fresh produce, top-down flat lay, in Naseong-dong, Sejong, warm lamp light mixed with daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-015-2.jpg` (과정): Picking fresh vegetables at a market stall, hands only, eye-level view, in Naseong-dong, Sejong, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-015-3.jpg` (디테일·공간): A woven basket with market vegetables and a recipe card, corner view of the room, in Naseong-dong, Sejong, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-020 — [담양] 오후 전통 매듭 체험** · 가족·부모님·친구 모임 · 전남 담양

- `ex-020-1.jpg` (대표): Colorful korean traditional knot ornaments (maedeup) on a rattan placemat with a stack of kraft paper, three-quarter view, in a bamboo-forest studio in Damyang, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-020-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, tying a traditional Korean knot with silk cords, medium shot across the table, for parents and grown-up children, in a bamboo-forest studio in Damyang, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-020-3.jpg` (디테일·공간): Silk cords in bright colors and finished knot tassels, close-up with blurred background, workshop details in a bamboo-forest studio in Damyang, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-025 — [통영] 오후 시장 투어 & 쿠킹** · 친구 모임 · 경남 통영

- `ex-025-1.jpg` (대표): A lively korean traditional market stall with fresh produce, low angle hero shot, in Tongyeong with boats outside, bright diffused daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-025-2.jpg` (과정): Picking fresh vegetables at a market stall, hands only, high angle view, in Tongyeong with boats outside, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-025-3.jpg` (디테일·공간): A woven basket with market vegetables and a recipe card, close-up with blurred background, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-030 — [수성못] 스페셜 전통 장 담그기** · 친구 모임·가족·부모님 · 대구 수성못

- `ex-030-1.jpg` (대표): Traditional earthenware jars (onggi) of soybean paste in a yard, eye-level close view, in Suseong Lake in Daegu, warm lamp light mixed with daylight, inviting atmosphere for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-030-2.jpg` (과정): Placing meju blocks into a large onggi jar with brine, high angle view, in Suseong Lake in Daegu, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-030-3.jpg` (디테일·공간): Meju blocks, coarse salt, dried chili and charcoal, wide shot of the space, in Suseong Lake in Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-035 — [망원] 정규 탈 만들기 체험** · 어린이 동반 · 서울 망원

- `ex-035-1.jpg` (대표): Hand-painted korean traditional masks drying on a table on a light oak table with a wooden tray, side view with negative space on the left, in a cozy neighborhood studio in Mangwon-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-035-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a paper Korean mask with bright colors, candid documentary angle, for a child and parent, in a cozy neighborhood studio in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-035-3.jpg` (디테일·공간): Blank paper masks, paints and brushes, wide shot of the space, workshop details in a cozy neighborhood studio in Mangwon-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-040 — [강릉] 소규모 탈 만들기 체험** · 어린이 동반·가족·부모님 · 강원 강릉

- `ex-040-1.jpg` (대표): Hand-painted korean traditional masks drying on a table on a terracotta-colored tray with a sprig of eucalyptus, three-quarter view, in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-040-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a paper Korean mask with bright colors, candid documentary angle, for a child and parent, in a seaside studio in Gangneung with a coffee street feel, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-040-3.jpg` (디테일·공간): Blank paper masks, paints and brushes, shelf-level view, workshop details in a seaside studio in Gangneung with a coffee street feel, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-045 — [서촌] 감성 향토 음식 만들기** · 친구 모임·어린이 동반 · 서울 서촌

- `ex-045-1.jpg` (대표): A table of regional korean home dishes in brass bowls on a terracotta-colored tray with a sprig of dried lavender, three-quarter view, in a hanok-style studio in Seochon, Seoul with wooden beams, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-045-2.jpg` (과정): Close view of hands folding traditional Korean dumplings, side view, for a child and parent, in a hanok-style studio in Seochon, Seoul with wooden beams, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-045-3.jpg` (디테일·공간): Dumpling wrappers, local vegetables and brass bowls, corner view of the room, workshop details in a hanok-style studio in Seochon, Seoul with wooden beams, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-050 — [포항] 소규모 한지 공예 체험** · 친구 모임·가족·부모님 · 경북 포항

- `ex-050-1.jpg` (대표): Korean hanji paper lamps and small boxes on a light oak table with a stack of kraft paper, side view with negative space on the left, in a seaside studio in Pohang with sea breeze, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-050-2.jpg` (과정): Close view of three friends' hands sharing the table, gluing colorful hanji paper onto a small box, candid documentary angle, for a group of friends, in a seaside studio in Pohang with sea breeze, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-050-3.jpg` (디테일·공간): Hanji sheets, glue brushes and a paper box frame, macro detail shot, workshop details in a seaside studio in Pohang with sea breeze, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-055 — [신사] 입문 전통 장 담그기** · 어린이 동반 · 서울 신사

- `ex-055-1.jpg` (대표): Traditional earthenware jars (onggi) of soybean paste in a yard, top-down flat lay, in Sinsa-dong, Seoul, warm lamp light mixed with daylight, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-055-2.jpg` (과정): Placing meju blocks into a large onggi jar with brine, medium shot from behind, in Sinsa-dong, Seoul, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-055-3.jpg` (디테일·공간): Meju blocks, coarse salt, dried chili and charcoal, shelf-level view, in Sinsa-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-060 — [가평] 주말 한지 공예 체험** · 친구 모임 · 경기 가평

- `ex-060-1.jpg` (대표): Korean hanji paper lamps and small boxes on a light oak table with a small cup of tea, top-down flat lay, in a lakeside studio in Gapyeong surrounded by greenery, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-060-2.jpg` (과정): Close view of three friends' hands sharing the table, gluing colorful hanji paper onto a small box, top-down view of the work surface, for a group of friends, in a lakeside studio in Gapyeong surrounded by greenery, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-060-3.jpg` (디테일·공간): Hanji sheets, glue brushes and a paper box frame, corner view of the room, workshop details in a lakeside studio in Gapyeong surrounded by greenery, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-065 — [연남] 스페셜 전통 장 담그기** · 어린이 동반·친구 모임 · 서울 연남

- `ex-065-1.jpg` (대표): Traditional earthenware jars (onggi) of soybean paste in a yard, eye-level close view, in Yeonnam-dong, Seoul with plants by the window, dappled sunlight through leaves, inviting atmosphere for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-065-2.jpg` (과정): Placing meju blocks into a large onggi jar with brine, eye-level view, in Yeonnam-dong, Seoul with plants by the window, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-065-3.jpg` (디테일·공간): Meju blocks, coarse salt, dried chili and charcoal, macro detail shot, in Yeonnam-dong, Seoul with plants by the window, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-070 — [해운대] 스페셜 탈 만들기 체험** · 어린이 동반 · 부산 해운대

- `ex-070-1.jpg` (대표): Hand-painted korean traditional masks drying on a table on a white ceramic tile counter with a wooden tray, top-down flat lay, in a beachside studio in Haeundae, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-070-2.jpg` (과정): Close view of a small child's hands guided by an adult's hand, painting a paper Korean mask with bright colors, candid documentary angle, for a child and parent, in a beachside studio in Haeundae, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-070-3.jpg` (디테일·공간): Blank paper masks, paints and brushes, corner view of the room, workshop details in a beachside studio in Haeundae, Busan, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-075 — [담양] 스페셜 전통 장 담그기** · 가족·부모님·친구 모임 · 전남 담양

- `ex-075-1.jpg` (대표): Traditional earthenware jars (onggi) of soybean paste in a yard, low angle hero shot, in Damyang, warm lamp light mixed with daylight, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-075-2.jpg` (과정): Placing meju blocks into a large onggi jar with brine, wide shot from behind, in Damyang, soft morning window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-075-3.jpg` (디테일·공간): Meju blocks, coarse salt, dried chili and charcoal, close-up with blurred background, in Damyang, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-080 — [나성동] 소규모 한지 공예 체험** · 친구 모임·가족·부모님 · 세종 나성동

- `ex-080-1.jpg` (대표): Korean hanji paper lamps and small boxes on a light oak table with a small cup of tea, three-quarter view, in a new-town modern studio in Naseong-dong, Sejong, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-080-2.jpg` (과정): Close view of three friends' hands sharing the table, gluing colorful hanji paper onto a small box, side view, for a group of friends, in a new-town modern studio in Naseong-dong, Sejong, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-080-3.jpg` (디테일·공간): Hanji sheets, glue brushes and a paper box frame, wide shot of the space, workshop details in a new-town modern studio in Naseong-dong, Sejong, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-085 — [망원] 오후 전통 장 담그기** · 가족·부모님 · 서울 망원

- `ex-085-1.jpg` (대표): Traditional earthenware jars (onggi) of soybean paste in a yard, side view with negative space on the left, in Mangwon-dong, Seoul, clean north-facing window light, inviting atmosphere for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-085-2.jpg` (과정): Placing meju blocks into a large onggi jar with brine, medium shot from behind, in Mangwon-dong, Seoul, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-085-3.jpg` (디테일·공간): Meju blocks, coarse salt, dried chili and charcoal, close-up with blurred background, in Mangwon-dong, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-090 — [태안] 스페셜 탈 만들기 체험** · 가족·부모님·친구 모임 · 충남 태안

- `ex-090-1.jpg` (대표): Hand-painted korean traditional masks drying on a table on a terracotta-colored tray with a small cup of tea, slightly elevated angle, in a coastal studio in Taean near pine forest and beach, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-090-2.jpg` (과정): Close view of an older adult's hands next to a younger adult's hands, painting a paper Korean mask with bright colors, top-down view of the work surface, for parents and grown-up children, in a coastal studio in Taean near pine forest and beach, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-090-3.jpg` (디테일·공간): Blank paper masks, paints and brushes, macro detail shot, workshop details in a coastal studio in Taean near pine forest and beach, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-095 — [북촌] 오후 향토 음식 만들기** · 어린이 동반·친구 모임 · 서울 북촌

- `ex-095-1.jpg` (대표): A table of regional korean home dishes in brass bowls on a rattan placemat with a ceramic bud vase, low angle hero shot, in a hanok studio in Bukchon, Seoul with a small courtyard, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-095-2.jpg` (과정): Close view of hands folding traditional Korean dumplings, side view, for a child and parent, in a hanok studio in Bukchon, Seoul with a small courtyard, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-095-3.jpg` (디테일·공간): Dumpling wrappers, local vegetables and brass bowls, corner view of the room, workshop details in a hanok studio in Bukchon, Seoul with a small courtyard, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-100 — [여수] 원데이 향토 음식 만들기** · 친구 모임 · 전남 여수

- `ex-100-1.jpg` (대표): A table of regional korean home dishes in brass bowls on a light oak table with a wooden tray, low angle hero shot, in a seaside studio in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-100-2.jpg` (과정): Close view of hands folding traditional Korean dumplings, over-the-shoulder view, for a group of friends, in a seaside studio in Yeosu with ocean view, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-100-3.jpg` (디테일·공간): Dumpling wrappers, local vegetables and brass bowls, macro detail shot, workshop details in a seaside studio in Yeosu with ocean view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 체험 · 2인 데이트

**ex-006 — [경주 황리단길] 소규모 보드게임 카페 투어** · 2인 데이트 · 경북 경주 황리단길

- `ex-006-1.jpg` (대표): A cozy board game cafe table with colorful games, low angle hero shot, in Hwangridan-gil, Gyeongju with tiled roofs, golden hour light through the window, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-006-2.jpg` (과정): Friends' hands moving pieces on a board game, wide shot from behind, in Hwangridan-gil, Gyeongju with tiled roofs, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-006-3.jpg` (디테일·공간): Dice, game tokens and cards on a wooden table, flat lay arrangement, in Hwangridan-gil, Gyeongju with tiled roofs, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-011 — [광안리] 프라이빗 보드게임 카페 투어** · 2인 데이트 · 부산 광안리

- `ex-011-1.jpg` (대표): A cozy board game cafe table with colorful games, eye-level close view, in Gwangalli, Busan with a bridge view, dappled sunlight through leaves, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-011-2.jpg` (과정): Friends' hands moving pieces on a board game, wide shot from behind, in Gwangalli, Busan with a bridge view, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-011-3.jpg` (디테일·공간): Dice, game tokens and cards on a wooden table, flat lay arrangement, in Gwangalli, Busan with a bridge view, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-016 — [수성못] 오후 커플 향수 & 와인 체험** · 2인 데이트 · 대구 수성못

- `ex-016-1.jpg` (대표): Two wine glasses beside two perfume bottles on a table, slightly elevated angle, in Suseong Lake in Daegu, bright diffused daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-016-2.jpg` (과정): Two people's hands clinking wine glasses near perfume samples, high angle view, in Suseong Lake in Daegu, clean north-facing window light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-016-3.jpg` (디테일·공간): Wine aroma kit vials, perfume strips and a wine bottle, wide shot of the space, in Suseong Lake in Daegu, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-021 — [망원] 스페셜 야경 요트 투어** · 2인 데이트 · 서울 망원

- `ex-021-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, low angle hero shot, in Mangwon-dong, Seoul, a starry night, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-021-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, distant wide view, in Mangwon-dong, Seoul, a moonlit night, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-021-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, close-up with blurred background, in Mangwon-dong, Seoul, blue hour with glowing lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-026 — [신사] 정규 야경 요트 투어** · 2인 데이트 · 서울 신사

- `ex-026-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, slightly elevated angle, in Sinsa-dong, Seoul, night with warm city lights, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-026-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, eye-level view, in Sinsa-dong, Seoul, night with warm city lights, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-026-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, close-up with blurred background, in Sinsa-dong, Seoul, a clear night with a deep blue sky. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-031 ⭐ — [잠실] 오후 실내 양궁 데이트** · 2인 데이트 · 서울 잠실

- `ex-031-1.jpg` (대표): An indoor archery range with colorful targets, low angle hero shot, in Jamsil, Seoul, soft morning window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-031-2.jpg` (과정): Two archers seen from behind drawing bows, medium shot from behind, in Jamsil, Seoul, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-031-3.jpg` (디테일·공간): A recurve bow, arrows and a target face, wide shot of the space, in Jamsil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-036 — [나성동] 소규모 야경 요트 투어** · 2인 데이트 · 세종 나성동

- `ex-036-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, slightly elevated angle, in Naseong-dong, Sejong, night with warm city lights, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-036-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, distant wide view, in Naseong-dong, Sejong, a clear night with a deep blue sky, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-036-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, flat lay arrangement, in Naseong-dong, Sejong, night with warm city lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-041 — [해운대] 정규 야경 요트 투어** · 2인 데이트 · 부산 해운대

- `ex-041-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, top-down flat lay, in Haeundae, Busan, a moonlit night, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-041-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, wide shot from behind, in Haeundae, Busan, night with soft lantern light, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-041-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, wide shot of the space, in Haeundae, Busan, late dusk blue hour. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-046 — [청주] 정규 한복 커플 산책** · 2인 데이트 · 충북 청주

- `ex-046-1.jpg` (대표): Two colorful hanbok outfits on a historic palace path, low angle hero shot, in Cheongju with clean white shelves, golden hour light through the window, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-046-2.jpg` (과정): A couple in hanbok seen from behind walking through a traditional alley, distant wide view, in Cheongju with clean white shelves, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-046-3.jpg` (디테일·공간): Hanbok accessories, a norigae and embroidered pouch, macro detail shot, in Cheongju with clean white shelves, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-051 — [잠실] 주말 한복 커플 산책** · 2인 데이트 · 서울 잠실

- `ex-051-1.jpg` (대표): Two colorful hanbok outfits on a historic palace path, slightly elevated angle, in Jamsil, Seoul, warm lamp light mixed with daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-051-2.jpg` (과정): A couple in hanbok seen from behind walking through a traditional alley, wide shot from behind, in Jamsil, Seoul, warm late-afternoon sunlight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-051-3.jpg` (디테일·공간): Hanbok accessories, a norigae and embroidered pouch, flat lay arrangement, in Jamsil, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-056 — [경주 황리단길] 스페셜 커플 사진 스튜디오** · 2인 데이트 · 경북 경주 황리단길

- `ex-056-1.jpg` (대표): A cozy self-photo studio set with soft lights and props, top-down flat lay, in Hwangridan-gil, Gyeongju with tiled roofs, soft morning window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-056-2.jpg` (과정): Two people's hands holding a printed photo strip with blurred images, wide shot from behind, in Hwangridan-gil, Gyeongju with tiled roofs, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-056-3.jpg` (디테일·공간): A camera on a tripod, a remote shutter and props, flat lay arrangement, in Hwangridan-gil, Gyeongju with tiled roofs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-061 — [유성] 힐링 야경 요트 투어** · 2인 데이트 · 대전 유성

- `ex-061-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, slightly elevated angle, in Yuseong, Daejeon, blue hour with glowing lights, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-061-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, distant wide view, in Yuseong, Daejeon, late dusk blue hour, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-061-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, macro detail shot, in Yuseong, Daejeon, late dusk blue hour. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-066 — [수성못] 감성 커플 사진 스튜디오** · 2인 데이트 · 대구 수성못

- `ex-066-1.jpg` (대표): A cozy self-photo studio set with soft lights and props, side view with negative space on the left, in Suseong Lake in Daegu, bright diffused daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-066-2.jpg` (과정): Two people's hands holding a printed photo strip with blurred images, distant wide view, in Suseong Lake in Daegu, golden hour light through the window, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-066-3.jpg` (디테일·공간): A camera on a tripod, a remote shutter and props, shelf-level view, in Suseong Lake in Daegu, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-071 — [판교] 정규 한복 커플 산책** · 2인 데이트 · 경기 판교

- `ex-071-1.jpg` (대표): Two colorful hanbok outfits on a historic palace path, low angle hero shot, in Pangyo with large glass windows, clean north-facing window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-071-2.jpg` (과정): A couple in hanbok seen from behind walking through a traditional alley, candid documentary angle, in Pangyo with large glass windows, bright diffused daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-071-3.jpg` (디테일·공간): Hanbok accessories, a norigae and embroidered pouch, close-up with blurred background, in Pangyo with large glass windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-076 — [성수] 스페셜 야경 요트 투어** · 2인 데이트 · 서울 성수

- `ex-076-1.jpg` (대표): A sailing yacht on the sea with city lights at dusk, eye-level close view, in Seongsu, Seoul, a starry night, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-076-2.jpg` (과정): Passengers seen from behind on a yacht deck at night, high angle view, in Seongsu, Seoul, blue hour with glowing lights, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-076-3.jpg` (디테일·공간): A yacht steering wheel, rope and deck lights, shelf-level view, in Seongsu, Seoul, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-081 — [평창] 힐링 보드게임 카페 투어** · 2인 데이트 · 강원 평창

- `ex-081-1.jpg` (대표): A cozy board game cafe table with colorful games, top-down flat lay, in Pyeongchang with pine trees outside, bright diffused daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-081-2.jpg` (과정): Friends' hands moving pieces on a board game, eye-level view, in Pyeongchang with pine trees outside, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-081-3.jpg` (디테일·공간): Dice, game tokens and cards on a wooden table, close-up with blurred background, in Pyeongchang with pine trees outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-086 — [태안] 주말 한복 커플 산책** · 2인 데이트 · 충남 태안

- `ex-086-1.jpg` (대표): Two colorful hanbok outfits on a historic palace path, low angle hero shot, in Taean near pine forest and beach, gentle overcast daylight, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-086-2.jpg` (과정): A couple in hanbok seen from behind walking through a traditional alley, candid documentary angle, in Taean near pine forest and beach, warm lamp light mixed with daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-086-3.jpg` (디테일·공간): Hanbok accessories, a norigae and embroidered pouch, corner view of the room, in Taean near pine forest and beach, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-091 — [송도] 오후 보드게임 카페 투어** · 2인 데이트 · 인천 송도

- `ex-091-1.jpg` (대표): A cozy board game cafe table with colorful games, low angle hero shot, in Songdo, Incheon, soft morning window light, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-091-2.jpg` (과정): Friends' hands moving pieces on a board game, wide shot from behind, in Songdo, Incheon, dappled sunlight through leaves, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-091-3.jpg` (디테일·공간): Dice, game tokens and cards on a wooden table, close-up with blurred background, in Songdo, Incheon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**ex-096 — [전포] 프라이빗 실내 양궁 데이트** · 2인 데이트 · 부산 전포

- `ex-096-1.jpg` (대표): An indoor archery range with colorful targets, three-quarter view, in Jeonpo, Busan, dappled sunlight through leaves, inviting atmosphere for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-096-2.jpg` (과정): Two archers seen from behind drawing bows, candid documentary angle, in Jeonpo, Busan, gentle overcast daylight, people only from behind or far away. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `ex-096-3.jpg` (디테일·공간): A recurve bow, arrows and a target face, wide shot of the space, in Jeonpo, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

### B-4. 강의 (100개 · `products/lecture/`)

#### 강의 · 취미·교양

**lc-001 — [춘천] 정규 인문학 북토크** · 친구 모임 · 강원 춘천

- `lc-001-1.jpg` (대표): A cozy bookshop event corner with chairs and stacks of books, three-quarter view, in Chuncheon with soft mist outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-001-2.jpg` (과정): Attendees seen from behind listening in a bookshop talk, wide shot from behind, in Chuncheon with soft mist outside, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-001-3.jpg` (디테일·공간): Open books, reading glasses and a cup of tea on a terracotta-colored tray with a wooden tray, corner view of the room, in Chuncheon with soft mist outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-005 — [행궁동] 원데이 식물 키우기 강의** · 가족·부모님 · 경기 행궁동

- `lc-005-1.jpg` (대표): Houseplants and small pots arranged on a table for a class, eye-level close view, in Haenggung-dong, Suwon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-005-2.jpg` (과정): Hands repotting a small houseplant, candid documentary angle, in Haenggung-dong, Suwon, bright diffused daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-005-3.jpg` (디테일·공간): Potting soil, small pots, a trowel and a watering can on a natural canvas apron spread on the table with a stack of kraft paper, close-up with blurred background, in Haenggung-dong, Suwon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-009 — [유성] 정규 클래식 음악 감상** · 가족·부모님·친구 모임 · 대전 유성

- `lc-009-1.jpg` (대표): A cozy listening room with a record player and speakers, top-down flat lay, in Yuseong, Daejeon, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-009-2.jpg` (과정): Listeners seen from behind in a small concert room, wide shot from behind, in Yuseong, Daejeon, bright diffused daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-009-3.jpg` (디테일·공간): Vinyl records, headphones and sheet music on a pale concrete tabletop with a ceramic bud vase, corner view of the room, in Yuseong, Daejeon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-013 — [행궁동] 원데이 와인 입문 강의** · 가족·부모님 · 경기 행궁동

- `lc-013-1.jpg` (대표): A wine tasting table with several glasses and bottles, top-down flat lay, in Haenggung-dong, Suwon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-013-2.jpg` (과정): Hands swirling red wine in a glass, side view, in Haenggung-dong, Suwon, bright diffused daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-013-3.jpg` (디테일·공간): Wine glasses, a corkscrew and grapes on a weathered walnut workbench with a stack of kraft paper, corner view of the room, in Haenggung-dong, Suwon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-017 — [판교] 입문 세계 차 문화 강의** · 친구 모임 · 경기 판교

- `lc-017-1.jpg` (대표): Teas from around the world in small cups and tins, slightly elevated angle, in Pangyo with large glass windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-017-2.jpg` (과정): Pouring tea from a glass teapot into a cup, over-the-shoulder view, in Pangyo with large glass windows, clean north-facing window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-017-3.jpg` (디테일·공간): Tea tins, a glass teapot and loose leaves on a cream linen cloth with a sprig of dried lavender, wide shot of the space, in Pangyo with large glass windows, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-021 — [전포] 힐링 미술사 산책 강의** · 친구 모임·가족·부모님 · 부산 전포

- `lc-021-1.jpg` (대표): An art history lecture room with framed classic paintings, low angle hero shot, in Jeonpo, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-021-2.jpg` (과정): Attendees seen from behind looking at framed artworks, candid documentary angle, in Jeonpo, Busan, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-021-3.jpg` (디테일·공간): Art books, a postcard of a painting and notes on a light oak table with a wooden tray, flat lay arrangement, in Jeonpo, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-025 — [서귀포] 입문 인문학 북토크** · 가족·부모님 · 제주 서귀포

- `lc-025-1.jpg` (대표): A cozy bookshop event corner with chairs and stacks of books, low angle hero shot, in a Jeju Seogwipo with tangerine trees and basalt walls, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-025-2.jpg` (과정): Attendees seen from behind listening in a bookshop talk, wide shot from behind, in a Jeju Seogwipo with tangerine trees and basalt walls, golden hour light through the window, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-025-3.jpg` (디테일·공간): Open books, reading glasses and a cup of tea on a pale concrete tabletop with a sprig of dried lavender, shelf-level view, in a Jeju Seogwipo with tangerine trees and basalt walls, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-029 — [포항] 소규모 미술사 산책 강의** · 2인 데이트 · 경북 포항

- `lc-029-1.jpg` (대표): An art history lecture room with framed classic paintings, low angle hero shot, in Pohang with sea breeze, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-029-2.jpg` (과정): Attendees seen from behind looking at framed artworks, high angle view, in Pohang with sea breeze, warm late-afternoon sunlight, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-029-3.jpg` (디테일·공간): Art books, a postcard of a painting and notes on a cream linen cloth with a sprig of eucalyptus, macro detail shot, in Pohang with sea breeze, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-033 — [행궁동] 스페셜 인문학 북토크** · 가족·부모님 · 경기 행궁동

- `lc-033-1.jpg` (대표): A cozy bookshop event corner with chairs and stacks of books, eye-level close view, in Haenggung-dong, Suwon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-033-2.jpg` (과정): Attendees seen from behind listening in a bookshop talk, eye-level view, in Haenggung-dong, Suwon, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-033-3.jpg` (디테일·공간): Open books, reading glasses and a cup of tea on a terracotta-colored tray with a ceramic bud vase, corner view of the room, in Haenggung-dong, Suwon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-037 — [수성못] 입문 클래식 음악 감상** · 친구 모임 · 대구 수성못

- `lc-037-1.jpg` (대표): A cozy listening room with a record player and speakers, eye-level close view, in Suseong Lake in Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-037-2.jpg` (과정): Listeners seen from behind in a small concert room, distant wide view, in Suseong Lake in Daegu, dappled sunlight through leaves, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-037-3.jpg` (디테일·공간): Vinyl records, headphones and sheet music on a weathered walnut workbench with a sprig of eucalyptus, close-up with blurred background, in Suseong Lake in Daegu, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-041 — [송도] 힐링 클래식 음악 감상** · 친구 모임 · 인천 송도

- `lc-041-1.jpg` (대표): A cozy listening room with a record player and speakers, three-quarter view, in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-041-2.jpg` (과정): Listeners seen from behind in a small concert room, distant wide view, in Songdo, Incheon, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-041-3.jpg` (디테일·공간): Vinyl records, headphones and sheet music on a terracotta-colored tray with a wooden tray, shelf-level view, in Songdo, Incheon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-045 — [해운대] 오후 클래식 음악 감상** · 2인 데이트·가족·부모님 · 부산 해운대

- `lc-045-1.jpg` (대표): A cozy listening room with a record player and speakers, top-down flat lay, in Haeundae, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-045-2.jpg` (과정): Listeners seen from behind in a small concert room, candid documentary angle, in Haeundae, Busan, dappled sunlight through leaves, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-045-3.jpg` (디테일·공간): Vinyl records, headphones and sheet music on a rattan placemat with a sprig of eucalyptus, flat lay arrangement, in Haeundae, Busan, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-049 — [통영] 스페셜 와인 입문 강의** · 친구 모임·가족·부모님 · 경남 통영

- `lc-049-1.jpg` (대표): A wine tasting table with several glasses and bottles, eye-level close view, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-049-2.jpg` (과정): Hands swirling red wine in a glass, medium shot across the table, in Tongyeong with boats outside, dappled sunlight through leaves, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-049-3.jpg` (디테일·공간): Wine glasses, a corkscrew and grapes on a pale concrete tabletop with a stack of kraft paper, shelf-level view, in Tongyeong with boats outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-053 — [잠실] 소규모 식물 키우기 강의** · 가족·부모님·친구 모임 · 서울 잠실

- `lc-053-1.jpg` (대표): Houseplants and small pots arranged on a table for a class, slightly elevated angle, in Jamsil, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-053-2.jpg` (과정): Hands repotting a small houseplant, top-down view of the work surface, in Jamsil, Seoul, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-053-3.jpg` (디테일·공간): Potting soil, small pots, a trowel and a watering can on a pale concrete tabletop with a wooden tray, shelf-level view, in Jamsil, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-057 — [강릉] 원데이 미술사 산책 강의** · 친구 모임 · 강원 강릉

- `lc-057-1.jpg` (대표): An art history lecture room with framed classic paintings, slightly elevated angle, in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-057-2.jpg` (과정): Attendees seen from behind looking at framed artworks, candid documentary angle, in Gangneung with a coffee street feel, dappled sunlight through leaves, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-057-3.jpg` (디테일·공간): Art books, a postcard of a painting and notes on a terracotta-colored tray with a sprig of dried lavender, shelf-level view, in Gangneung with a coffee street feel, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-061 — [잠실] 정규 세계 차 문화 강의** · 2인 데이트 · 서울 잠실

- `lc-061-1.jpg` (대표): Teas from around the world in small cups and tins, top-down flat lay, in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-061-2.jpg` (과정): Pouring tea from a glass teapot into a cup, top-down view of the work surface, in Jamsil, Seoul, golden hour light through the window, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-061-3.jpg` (디테일·공간): Tea tins, a glass teapot and loose leaves on a natural canvas apron spread on the table with a wooden tray, wide shot of the space, in Jamsil, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-065 — [삼산] 오후 미술사 산책 강의** · 2인 데이트·친구 모임 · 울산 삼산

- `lc-065-1.jpg` (대표): An art history lecture room with framed classic paintings, eye-level close view, in Samsan, Ulsan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-065-2.jpg` (과정): Attendees seen from behind looking at framed artworks, high angle view, in Samsan, Ulsan, gentle overcast daylight, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-065-3.jpg` (디테일·공간): Art books, a postcard of a painting and notes on a weathered walnut workbench with a folded linen napkin, shelf-level view, in Samsan, Ulsan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-069 — [대흥동] 원데이 식물 키우기 강의** · 2인 데이트 · 대전 대흥동

- `lc-069-1.jpg` (대표): Houseplants and small pots arranged on a table for a class, slightly elevated angle, in Daeheung-dong, Daejeon, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-069-2.jpg` (과정): Hands repotting a small houseplant, side view, in Daeheung-dong, Daejeon, clean north-facing window light, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-069-3.jpg` (디테일·공간): Potting soil, small pots, a trowel and a watering can on a light oak table with a sprig of eucalyptus, macro detail shot, in Daeheung-dong, Daejeon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-073 — [망원] 힐링 세계 차 문화 강의** · 2인 데이트 · 서울 망원

- `lc-073-1.jpg` (대표): Teas from around the world in small cups and tins, eye-level close view, in Mangwon-dong, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-073-2.jpg` (과정): Pouring tea from a glass teapot into a cup, close-up on the hands, in Mangwon-dong, Seoul, bright diffused daylight, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-073-3.jpg` (디테일·공간): Tea tins, a glass teapot and loose leaves on a weathered walnut workbench with a stack of kraft paper, flat lay arrangement, in Mangwon-dong, Seoul, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-077 — [북촌] 주말 와인 입문 강의** · 2인 데이트 · 서울 북촌

- `lc-077-1.jpg` (대표): A wine tasting table with several glasses and bottles, three-quarter view, in Bukchon, Seoul with a small courtyard, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-077-2.jpg` (과정): Hands swirling red wine in a glass, close-up on the hands, in Bukchon, Seoul with a small courtyard, golden hour light through the window, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-077-3.jpg` (디테일·공간): Wine glasses, a corkscrew and grapes on a cream linen cloth with a stack of kraft paper, macro detail shot, in Bukchon, Seoul with a small courtyard, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-081 — [강릉] 입문 미술사 산책 강의** · 친구 모임·2인 데이트 · 강원 강릉

- `lc-081-1.jpg` (대표): An art history lecture room with framed classic paintings, three-quarter view, in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-081-2.jpg` (과정): Attendees seen from behind looking at framed artworks, medium shot from behind, in Gangneung with a coffee street feel, soft morning window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-081-3.jpg` (디테일·공간): Art books, a postcard of a painting and notes on a cream linen cloth with a stack of kraft paper, shelf-level view, in Gangneung with a coffee street feel, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-085 — [단양] 감성 클래식 음악 감상** · 가족·부모님·친구 모임 · 충북 단양

- `lc-085-1.jpg` (대표): A cozy listening room with a record player and speakers, eye-level close view, in Danyang with limestone cliffs, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-085-2.jpg` (과정): Listeners seen from behind in a small concert room, candid documentary angle, in Danyang with limestone cliffs, gentle overcast daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-085-3.jpg` (디테일·공간): Vinyl records, headphones and sheet music on a light oak table with a stack of kraft paper, close-up with blurred background, in Danyang with limestone cliffs, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-089 — [군산] 정규 식물 키우기 강의** · 2인 데이트 · 전북 군산

- `lc-089-1.jpg` (대표): Houseplants and small pots arranged on a table for a class, low angle hero shot, in Gunsan with old wooden windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-089-2.jpg` (과정): Hands repotting a small houseplant, close-up on the hands, in Gunsan with old wooden windows, soft morning window light, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-089-3.jpg` (디테일·공간): Potting soil, small pots, a trowel and a watering can on a weathered walnut workbench with a stack of kraft paper, macro detail shot, in Gunsan with old wooden windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-093 — [안동] 힐링 세계 차 문화 강의** · 친구 모임 · 경북 안동

- `lc-093-1.jpg` (대표): Teas from around the world in small cups and tins, top-down flat lay, in Andong with old wooden furniture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-093-2.jpg` (과정): Pouring tea from a glass teapot into a cup, top-down view of the work surface, in Andong with old wooden furniture, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-093-3.jpg` (디테일·공간): Tea tins, a glass teapot and loose leaves on a white ceramic tile counter with a sprig of eucalyptus, macro detail shot, in Andong with old wooden furniture, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-097 — [나성동] 원데이 인문학 북토크** · 가족·부모님 · 세종 나성동

- `lc-097-1.jpg` (대표): A cozy bookshop event corner with chairs and stacks of books, three-quarter view, in Naseong-dong, Sejong, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-097-2.jpg` (과정): Attendees seen from behind listening in a bookshop talk, eye-level view, in Naseong-dong, Sejong, soft morning window light, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-097-3.jpg` (디테일·공간): Open books, reading glasses and a cup of tea on a terracotta-colored tray with a small cup of tea, close-up with blurred background, in Naseong-dong, Sejong, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 강의 · 사진·영상

**lc-002 — [영도] 감성 야경 사진 출사** · 2인 데이트 · 부산 영도

- `lc-002-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, slightly elevated angle, in Yeongdo, Busan, a moonlit night. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-002-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, distant wide view, in Yeongdo, Busan, night with warm city lights, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-002-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a rattan placemat with a wooden tray, close-up with blurred background, in Yeongdo, Busan, blue hour with glowing lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-006 — [속초] 프라이빗 야경 사진 출사** · 가족·부모님 · 강원 속초

- `lc-006-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, side view with negative space on the left, in Sokcho with mountains behind, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-006-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, medium shot from behind, in Sokcho with mountains behind, twilight just after sunset, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-006-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a cream linen cloth with a stack of kraft paper, flat lay arrangement, in Sokcho with mountains behind, night with soft lantern light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-010 — [헤이리] 스페셜 스마트폰 사진 강의** · 친구 모임·가족·부모님 · 경기 헤이리

- `lc-010-1.jpg` (대표): A smartphone photographing a styled table scene, side view with negative space on the left, in Heyri with concrete architecture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-010-2.jpg` (과정): Hands holding a smartphone to photograph flowers, close-up on the hands, in Heyri with concrete architecture, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-010-3.jpg` (디테일·공간): A smartphone, mini tripod and reflector on a light oak table with a sprig of eucalyptus, wide shot of the space, in Heyri with concrete architecture, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-014 — [영도] 정규 야경 사진 출사** · 2인 데이트 · 부산 영도

- `lc-014-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, low angle hero shot, in Yeongdo, Busan, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-014-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, candid documentary angle, in Yeongdo, Busan, night with soft lantern light, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-014-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a light oak table with a folded linen napkin, macro detail shot, in Yeongdo, Busan, a starry night. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-018 — [신사] 프라이빗 인물 사진 촬영법** · 가족·부모님 · 서울 신사

- `lc-018-1.jpg` (대표): A portrait photography studio with softbox lights, side view with negative space on the left, in Sinsa-dong, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-018-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, high angle view, in Sinsa-dong, Seoul, soft morning window light, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-018-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a pale concrete tabletop with a stack of kraft paper, wide shot of the space, in Sinsa-dong, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-022 — [순천] 주말 스마트폰 사진 강의** · 친구 모임·가족·부모님 · 전남 순천

- `lc-022-1.jpg` (대표): A smartphone photographing a styled table scene, low angle hero shot, in Suncheon with reeds, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-022-2.jpg` (과정): Hands holding a smartphone to photograph flowers, close-up on the hands, in Suncheon with reeds, bright diffused daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-022-3.jpg` (디테일·공간): A smartphone, mini tripod and reflector on a rattan placemat with a sprig of dried lavender, macro detail shot, in Suncheon with reeds, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-026 — [통영] 원데이 필름카메라 입문** · 2인 데이트 · 경남 통영

- `lc-026-1.jpg` (대표): A vintage film camera with film rolls on a table, eye-level close view, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-026-2.jpg` (과정): Loading a roll of film into a film camera, side view, in Tongyeong with boats outside, bright diffused daylight, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-026-3.jpg` (디테일·공간): Film rolls, a vintage camera and lens cap on a rattan placemat with a wooden tray, close-up with blurred background, in Tongyeong with boats outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-030 — [망원] 감성 야경 사진 출사** · 가족·부모님·친구 모임 · 서울 망원

- `lc-030-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, slightly elevated angle, in Mangwon-dong, Seoul, a clear night with a deep blue sky. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-030-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, eye-level view, in Mangwon-dong, Seoul, night with soft lantern light, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-030-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a pale concrete tabletop with a terracotta pot plant, macro detail shot, in Mangwon-dong, Seoul, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-034 — [통영] 오후 야경 사진 출사** · 친구 모임·가족·부모님 · 경남 통영

- `lc-034-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, three-quarter view, in Tongyeong with boats outside, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-034-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, wide shot from behind, in Tongyeong with boats outside, a moonlit night, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-034-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a pale concrete tabletop with a sprig of eucalyptus, flat lay arrangement, in Tongyeong with boats outside, night with soft lantern light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-038 — [담양] 스페셜 필름카메라 입문** · 친구 모임·2인 데이트 · 전남 담양

- `lc-038-1.jpg` (대표): A vintage film camera with film rolls on a table, top-down flat lay, in Damyang, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-038-2.jpg` (과정): Loading a roll of film into a film camera, side view, in Damyang, bright diffused daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-038-3.jpg` (디테일·공간): Film rolls, a vintage camera and lens cap on a weathered walnut workbench with a stack of kraft paper, close-up with blurred background, in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-042 — [통영] 주말 인물 사진 촬영법** · 가족·부모님·친구 모임 · 경남 통영

- `lc-042-1.jpg` (대표): A portrait photography studio with softbox lights, slightly elevated angle, in Tongyeong with boats outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-042-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, medium shot from behind, in Tongyeong with boats outside, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-042-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a natural canvas apron spread on the table with a stack of kraft paper, close-up with blurred background, in Tongyeong with boats outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-046 — [샤로수길] 프라이빗 스마트폰 사진 강의** · 친구 모임 · 서울 샤로수길

- `lc-046-1.jpg` (대표): A smartphone photographing a styled table scene, eye-level close view, in Sharosu-gil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-046-2.jpg` (과정): Hands holding a smartphone to photograph flowers, close-up on the hands, in Sharosu-gil, Seoul, warm lamp light mixed with daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-046-3.jpg` (디테일·공간): A smartphone, mini tripod and reflector on a weathered walnut workbench with a folded linen napkin, corner view of the room, in Sharosu-gil, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-050 — [담양] 원데이 필름카메라 입문** · 2인 데이트·친구 모임 · 전남 담양

- `lc-050-1.jpg` (대표): A vintage film camera with film rolls on a table, three-quarter view, in Damyang, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-050-2.jpg` (과정): Loading a roll of film into a film camera, close-up on the hands, in Damyang, warm lamp light mixed with daylight, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-050-3.jpg` (디테일·공간): Film rolls, a vintage camera and lens cap on a natural canvas apron spread on the table with a small cup of tea, corner view of the room, in Damyang, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-054 — [전포] 입문 인물 사진 촬영법** · 친구 모임 · 부산 전포

- `lc-054-1.jpg` (대표): A portrait photography studio with softbox lights, low angle hero shot, in Jeonpo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-054-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, candid documentary angle, in Jeonpo, Busan, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-054-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a rattan placemat with a wooden tray, corner view of the room, in Jeonpo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-058 — [신사] 주말 스마트폰 사진 강의** · 친구 모임 · 서울 신사

- `lc-058-1.jpg` (대표): A smartphone photographing a styled table scene, slightly elevated angle, in Sinsa-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-058-2.jpg` (과정): Hands holding a smartphone to photograph flowers, medium shot across the table, in Sinsa-dong, Seoul, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-058-3.jpg` (디테일·공간): A smartphone, mini tripod and reflector on a cream linen cloth with a terracotta pot plant, close-up with blurred background, in Sinsa-dong, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-062 — [송도] 정규 브이로그 촬영 편집** · 2인 데이트 · 인천 송도

- `lc-062-1.jpg` (대표): A vlog filming setup with a camera, ring light and laptop editing timeline, low angle hero shot, in Songdo, Incheon, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-062-2.jpg` (과정): Hands editing a video on a laptop, close-up on the hands, in Songdo, Incheon, dappled sunlight through leaves, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-062-3.jpg` (디테일·공간): A gimbal, mirrorless camera and microphone on a pale concrete tabletop with a stack of kraft paper, corner view of the room, in Songdo, Incheon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-066 — [성수] 주말 야경 사진 출사** · 2인 데이트 · 서울 성수

- `lc-066-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, top-down flat lay, in Seongsu, Seoul, blue hour with glowing lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-066-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, wide shot from behind, in Seongsu, Seoul, twilight just after sunset, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-066-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a cream linen cloth with a terracotta pot plant, flat lay arrangement, in Seongsu, Seoul, night with soft lantern light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-070 — [행궁동] 정규 야경 사진 출사** · 2인 데이트 · 경기 행궁동

- `lc-070-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, top-down flat lay, in Haenggung-dong, Suwon, late dusk blue hour. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-070-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, medium shot from behind, in Haenggung-dong, Suwon, blue hour with glowing lights, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-070-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a weathered walnut workbench with a sprig of eucalyptus, close-up with blurred background, in Haenggung-dong, Suwon, twilight just after sunset. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-074 — [헤이리] 정규 브이로그 촬영 편집** · 2인 데이트 · 경기 헤이리

- `lc-074-1.jpg` (대표): A vlog filming setup with a camera, ring light and laptop editing timeline, top-down flat lay, in Heyri with concrete architecture, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-074-2.jpg` (과정): Hands editing a video on a laptop, over-the-shoulder view, in Heyri with concrete architecture, clean north-facing window light, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-074-3.jpg` (디테일·공간): A gimbal, mirrorless camera and microphone on a pale concrete tabletop with a small cup of tea, wide shot of the space, in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-078 — [동성로] 힐링 인물 사진 촬영법** · 가족·부모님 · 대구 동성로

- `lc-078-1.jpg` (대표): A portrait photography studio with softbox lights, slightly elevated angle, in Dongseong-ro, Daegu, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-078-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, high angle view, in Dongseong-ro, Daegu, warm late-afternoon sunlight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-078-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a cream linen cloth with a small cup of tea, flat lay arrangement, in Dongseong-ro, Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-082 — [담양] 프라이빗 인물 사진 촬영법** · 가족·부모님 · 전남 담양

- `lc-082-1.jpg` (대표): A portrait photography studio with softbox lights, slightly elevated angle, in Damyang, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-082-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, wide shot from behind, in Damyang, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-082-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a pale concrete tabletop with a ceramic bud vase, shelf-level view, in Damyang, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-086 — [공주] 정규 야경 사진 출사** · 가족·부모님·친구 모임 · 충남 공주

- `lc-086-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, slightly elevated angle, in Gongju, night with warm city lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-086-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, eye-level view, in Gongju, a clear night with a deep blue sky, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-086-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a natural canvas apron spread on the table with a wooden tray, corner view of the room, in Gongju, night with warm city lights. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-090 — [유성] 감성 인물 사진 촬영법** · 가족·부모님 · 대전 유성

- `lc-090-1.jpg` (대표): A portrait photography studio with softbox lights, slightly elevated angle, in Yuseong, Daejeon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-090-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, wide shot from behind, in Yuseong, Daejeon, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-090-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a rattan placemat with a stack of kraft paper, flat lay arrangement, in Yuseong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-094 — [개항로] 오후 인물 사진 촬영법** · 2인 데이트·가족·부모님 · 인천 개항로

- `lc-094-1.jpg` (대표): A portrait photography studio with softbox lights, side view with negative space on the left, in Gaehang-ro, Incheon, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-094-2.jpg` (과정): A photographer seen from behind adjusting a camera on set, medium shot from behind, in Gaehang-ro, Incheon, dappled sunlight through leaves, for two. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-094-3.jpg` (디테일·공간): A camera, softbox, reflector and light stand on a natural canvas apron spread on the table with a small cup of tea, close-up with blurred background, in Gaehang-ro, Incheon, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-098 — [개항로] 소규모 야경 사진 출사** · 친구 모임·2인 데이트 · 인천 개항로

- `lc-098-1.jpg` (대표): A city night skyline with light trails photographed from a viewpoint, top-down flat lay, in Gaehang-ro, Incheon, a moonlit night. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-098-2.jpg` (과정): A photographer seen from behind with a camera on a tripod at night, candid documentary angle, in Gaehang-ro, Incheon, a starry night, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-098-3.jpg` (디테일·공간): A camera, tripod, remote shutter and lens on a natural canvas apron spread on the table with a small cup of tea, corner view of the room, in Gaehang-ro, Incheon, a moonlit night. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 강의 · 자기계발

**lc-003 — [순천] 입문 퍼스널 컬러 진단** · 가족·부모님 · 전남 순천

- `lc-003-1.jpg` (대표): A personal color draping kit with fabric swatches, eye-level close view, in Suncheon with reeds, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-003-2.jpg` (과정): Hands holding color fabric swatches against a mirror, over-the-shoulder view, in Suncheon with reeds, clean north-facing window light, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-003-3.jpg` (디테일·공간): Color fabric drapes, a mirror and lipstick shades on a pale concrete tabletop with a sprig of eucalyptus, wide shot of the space, in Suncheon with reeds, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-007 — [전포] 오후 부모 대화법 강의** · 친구 모임·가족·부모님 · 부산 전포

- `lc-007-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, three-quarter view, in Jeonpo, Busan, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-007-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, high angle view, in Jeonpo, Busan, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-007-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a white ceramic tile counter with a stack of kraft paper, close-up with blurred background, in Jeonpo, Busan, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-011 — [샤로수길] 주말 부모 대화법 강의** · 친구 모임 · 서울 샤로수길

- `lc-011-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, three-quarter view, in Sharosu-gil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-011-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, wide shot from behind, in Sharosu-gil, Seoul, clean north-facing window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-011-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a light oak table with a wooden tray, shelf-level view, in Sharosu-gil, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-015 — [잠실] 프라이빗 시간 관리 노트 쓰기** · 친구 모임 · 서울 잠실

- `lc-015-1.jpg` (대표): An open planner notebook with colored pens and a clock, eye-level close view, in Jamsil, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-015-2.jpg` (과정): Writing a schedule in a planner with a pen, side view, in Jamsil, Seoul, bright diffused daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-015-3.jpg` (디테일·공간): A planner, sticky notes, highlighters and a desk clock on a terracotta-colored tray with a small cup of tea, corner view of the room, in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-019 — [가평] 스페셜 시간 관리 노트 쓰기** · 가족·부모님 · 경기 가평

- `lc-019-1.jpg` (대표): An open planner notebook with colored pens and a clock, slightly elevated angle, in Gapyeong surrounded by greenery, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-019-2.jpg` (과정): Writing a schedule in a planner with a pen, side view, in Gapyeong surrounded by greenery, bright diffused daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-019-3.jpg` (디테일·공간): A planner, sticky notes, highlighters and a desk clock on a pale concrete tabletop with a terracotta pot plant, flat lay arrangement, in Gapyeong surrounded by greenery, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-023 — [샤로수길] 감성 퍼스널 컬러 진단** · 가족·부모님 · 서울 샤로수길

- `lc-023-1.jpg` (대표): A personal color draping kit with fabric swatches, low angle hero shot, in Sharosu-gil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-023-2.jpg` (과정): Hands holding color fabric swatches against a mirror, side view, in Sharosu-gil, Seoul, golden hour light through the window, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-023-3.jpg` (디테일·공간): Color fabric drapes, a mirror and lipstick shades on a weathered walnut workbench with a small cup of tea, shelf-level view, in Sharosu-gil, Seoul, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-027 — [판교] 감성 시간 관리 노트 쓰기** · 친구 모임·가족·부모님 · 경기 판교

- `lc-027-1.jpg` (대표): An open planner notebook with colored pens and a clock, three-quarter view, in Pangyo with large glass windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-027-2.jpg` (과정): Writing a schedule in a planner with a pen, side view, in Pangyo with large glass windows, warm late-afternoon sunlight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-027-3.jpg` (디테일·공간): A planner, sticky notes, highlighters and a desk clock on a rattan placemat with a small cup of tea, corner view of the room, in Pangyo with large glass windows, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-031 — [대흥동] 입문 부모 대화법 강의** · 친구 모임·가족·부모님 · 대전 대흥동

- `lc-031-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, eye-level close view, in Daeheung-dong, Daejeon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-031-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, wide shot from behind, in Daeheung-dong, Daejeon, soft morning window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-031-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a light oak table with a terracotta pot plant, shelf-level view, in Daeheung-dong, Daejeon, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-035 — [헤이리] 주말 글쓰기 원데이 강의** · 친구 모임·가족·부모님 · 경기 헤이리

- `lc-035-1.jpg` (대표): A writing class desk with notebooks and fountain pens, side view with negative space on the left, in Heyri with concrete architecture, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-035-2.jpg` (과정): Hands writing in a notebook with a fountain pen, over-the-shoulder view, in Heyri with concrete architecture, soft morning window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-035-3.jpg` (디테일·공간): A fountain pen, manuscript paper and coffee on a terracotta-colored tray with a folded linen napkin, wide shot of the space, in Heyri with concrete architecture, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-039 — [통영] 원데이 기초 재테크 강의** · 친구 모임 · 경남 통영

- `lc-039-1.jpg` (대표): A finance class desk with a notebook, calculator and charts, side view with negative space on the left, in Tongyeong with boats outside, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-039-2.jpg` (과정): Hands writing budget notes beside a calculator, medium shot across the table, in Tongyeong with boats outside, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-039-3.jpg` (디테일·공간): A calculator, notebook and simple bar chart printout on a terracotta-colored tray with a sprig of dried lavender, flat lay arrangement, in Tongyeong with boats outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-043 — [통영] 힐링 부모 대화법 강의** · 친구 모임 · 경남 통영

- `lc-043-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, top-down flat lay, in Tongyeong with boats outside, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-043-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, wide shot from behind, in Tongyeong with boats outside, clean north-facing window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-043-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a light oak table with a small cup of tea, close-up with blurred background, in Tongyeong with boats outside, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-047 — [가평] 힐링 글쓰기 원데이 강의** · 친구 모임 · 경기 가평

- `lc-047-1.jpg` (대표): A writing class desk with notebooks and fountain pens, three-quarter view, in Gapyeong surrounded by greenery, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-047-2.jpg` (과정): Hands writing in a notebook with a fountain pen, medium shot across the table, in Gapyeong surrounded by greenery, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-047-3.jpg` (디테일·공간): A fountain pen, manuscript paper and coffee on a natural canvas apron spread on the table with a folded linen napkin, wide shot of the space, in Gapyeong surrounded by greenery, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-051 — [전포] 소규모 시간 관리 노트 쓰기** · 친구 모임 · 부산 전포

- `lc-051-1.jpg` (대표): An open planner notebook with colored pens and a clock, top-down flat lay, in Jeonpo, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-051-2.jpg` (과정): Writing a schedule in a planner with a pen, over-the-shoulder view, in Jeonpo, Busan, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-051-3.jpg` (디테일·공간): A planner, sticky notes, highlighters and a desk clock on a cream linen cloth with a small cup of tea, corner view of the room, in Jeonpo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-055 — [수성못] 프라이빗 기초 재테크 강의** · 친구 모임 · 대구 수성못

- `lc-055-1.jpg` (대표): A finance class desk with a notebook, calculator and charts, side view with negative space on the left, in Suseong Lake in Daegu, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-055-2.jpg` (과정): Hands writing budget notes beside a calculator, over-the-shoulder view, in Suseong Lake in Daegu, warm late-afternoon sunlight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-055-3.jpg` (디테일·공간): A calculator, notebook and simple bar chart printout on a cream linen cloth with a sprig of dried lavender, flat lay arrangement, in Suseong Lake in Daegu, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-059 — [광안리] 스페셜 말하기 스피치 강의** · 친구 모임 · 부산 광안리

- `lc-059-1.jpg` (대표): A small stage with a microphone stand and soft lights, eye-level close view, in Gwangalli, Busan with a bridge view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-059-2.jpg` (과정): A speaker seen from behind facing a small audience, eye-level view, in Gwangalli, Busan with a bridge view, golden hour light through the window, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-059-3.jpg` (디테일·공간): A microphone, cue cards and a stopwatch on a cream linen cloth with a small cup of tea, flat lay arrangement, in Gwangalli, Busan with a bridge view, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-063 — [전주 한옥마을] 프라이빗 퍼스널 컬러 진단** · 친구 모임 · 전북 전주 한옥마을

- `lc-063-1.jpg` (대표): A personal color draping kit with fabric swatches, side view with negative space on the left, in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-063-2.jpg` (과정): Hands holding color fabric swatches against a mirror, medium shot across the table, in Jeonju Hanok Village with paper doors, warm late-afternoon sunlight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-063-3.jpg` (디테일·공간): Color fabric drapes, a mirror and lipstick shades on a terracotta-colored tray with a small cup of tea, flat lay arrangement, in Jeonju Hanok Village with paper doors, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-067 — [해운대] 정규 퍼스널 컬러 진단** · 가족·부모님·친구 모임 · 부산 해운대

- `lc-067-1.jpg` (대표): A personal color draping kit with fabric swatches, eye-level close view, in Haeundae, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-067-2.jpg` (과정): Hands holding color fabric swatches against a mirror, over-the-shoulder view, in Haeundae, Busan, warm late-afternoon sunlight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-067-3.jpg` (디테일·공간): Color fabric drapes, a mirror and lipstick shades on a pale concrete tabletop with a ceramic bud vase, flat lay arrangement, in Haeundae, Busan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-071 — [창원] 스페셜 부모 대화법 강의** · 가족·부모님 · 경남 창원

- `lc-071-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, eye-level close view, in Changwon with large windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-071-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, eye-level view, in Changwon with large windows, warm late-afternoon sunlight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-071-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a weathered walnut workbench with a wooden tray, flat lay arrangement, in Changwon with large windows, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-075 — [샤로수길] 입문 시간 관리 노트 쓰기** · 가족·부모님 · 서울 샤로수길

- `lc-075-1.jpg` (대표): An open planner notebook with colored pens and a clock, eye-level close view, in Sharosu-gil, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-075-2.jpg` (과정): Writing a schedule in a planner with a pen, top-down view of the work surface, in Sharosu-gil, Seoul, warm lamp light mixed with daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-075-3.jpg` (디테일·공간): A planner, sticky notes, highlighters and a desk clock on a weathered walnut workbench with a ceramic bud vase, flat lay arrangement, in Sharosu-gil, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-079 — [경주 황리단길] 주말 부모 대화법 강의** · 가족·부모님 · 경북 경주 황리단길

- `lc-079-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, side view with negative space on the left, in Hwangridan-gil, Gyeongju with tiled roofs, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-079-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, distant wide view, in Hwangridan-gil, Gyeongju with tiled roofs, warm lamp light mixed with daylight, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-079-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a rattan placemat with a terracotta pot plant, wide shot of the space, in Hwangridan-gil, Gyeongju with tiled roofs, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-083 — [영도] 입문 퍼스널 컬러 진단** · 친구 모임 · 부산 영도

- `lc-083-1.jpg` (대표): A personal color draping kit with fabric swatches, slightly elevated angle, in Yeongdo, Busan, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-083-2.jpg` (과정): Hands holding color fabric swatches against a mirror, candid documentary angle, in Yeongdo, Busan, soft morning window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-083-3.jpg` (디테일·공간): Color fabric drapes, a mirror and lipstick shades on a terracotta-colored tray with a ceramic bud vase, corner view of the room, in Yeongdo, Busan, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-087 — [단양] 입문 기초 재테크 강의** · 가족·부모님 · 충북 단양

- `lc-087-1.jpg` (대표): A finance class desk with a notebook, calculator and charts, low angle hero shot, in Danyang with limestone cliffs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-087-2.jpg` (과정): Hands writing budget notes beside a calculator, side view, in Danyang with limestone cliffs, golden hour light through the window, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-087-3.jpg` (디테일·공간): A calculator, notebook and simple bar chart printout on a weathered walnut workbench with a wooden tray, close-up with blurred background, in Danyang with limestone cliffs, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-091 — [춘천] 프라이빗 글쓰기 원데이 강의** · 가족·부모님 · 강원 춘천

- `lc-091-1.jpg` (대표): A writing class desk with notebooks and fountain pens, top-down flat lay, in Chuncheon with soft mist outside, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-091-2.jpg` (과정): Hands writing in a notebook with a fountain pen, top-down view of the work surface, in Chuncheon with soft mist outside, dappled sunlight through leaves, for parents and grown-up children. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-091-3.jpg` (디테일·공간): A fountain pen, manuscript paper and coffee on a light oak table with a ceramic bud vase, corner view of the room, in Chuncheon with soft mist outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-095 — [헤이리] 감성 부모 대화법 강의** · 친구 모임 · 경기 헤이리

- `lc-095-1.jpg` (대표): A warm small classroom with chairs in a circle and notebooks, slightly elevated angle, in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-095-2.jpg` (과정): Attendees seen from behind writing notes in a workshop, candid documentary angle, in Heyri with concrete architecture, gentle overcast daylight, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-095-3.jpg` (디테일·공간): Notebooks, pens and a cup of tea on a table on a light oak table with a ceramic bud vase, shelf-level view, in Heyri with concrete architecture, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-099 — [창원] 소규모 기초 재테크 강의** · 친구 모임 · 경남 창원

- `lc-099-1.jpg` (대표): A finance class desk with a notebook, calculator and charts, side view with negative space on the left, in Changwon with large windows, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-099-2.jpg` (과정): Hands writing budget notes beside a calculator, close-up on the hands, in Changwon with large windows, clean north-facing window light, for a group of friends. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-099-3.jpg` (디테일·공간): A calculator, notebook and simple bar chart printout on a pale concrete tabletop with a terracotta pot plant, shelf-level view, in Changwon with large windows, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

#### 강의 · 어린이 교육

**lc-004 — [남해] 입문 어린이 역사 탐험** · 가족·부모님·어린이 동반 · 경남 남해

- `lc-004-1.jpg` (대표): A children's history class with old maps and replicas, top-down flat lay, in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-004-2.jpg` (과정): Children seen from behind looking at a history exhibit, candid documentary angle, in Namhae by the sea, golden hour light through the window, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-004-3.jpg` (디테일·공간): A replica old map, magnifier and worksheet on a light oak table with a stack of kraft paper, wide shot of the space, in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-008 — [대흥동] 오후 어린이 영어 놀이** · 가족·부모님·어린이 동반 · 대전 대흥동

- `lc-008-1.jpg` (대표): A playful kids classroom with picture cards and toys, side view with negative space on the left, in Daeheung-dong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-008-2.jpg` (과정): A child's small hands sorting picture cards, close-up on the hands, in Daeheung-dong, Daejeon, warm lamp light mixed with daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-008-3.jpg` (디테일·공간): Picture cards, alphabet blocks and crayons on a pale concrete tabletop with a terracotta pot plant, close-up with blurred background, in Daeheung-dong, Daejeon, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-012 — [일산] 주말 어린이 경제 교실** · 가족·부모님·어린이 동반 · 경기 일산

- `lc-012-1.jpg` (대표): A kids economics class table with play money and a piggy bank, top-down flat lay, in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-012-2.jpg` (과정): A child's small hands counting toy coins, top-down view of the work surface, in Ilsan, soft morning window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-012-3.jpg` (디테일·공간): Toy coins, a piggy bank and a simple worksheet on a natural canvas apron spread on the table with a ceramic bud vase, macro detail shot, in Ilsan, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-016 — [담양] 정규 어린이 천문 교실** · 가족·부모님·어린이 동반 · 전남 담양

- `lc-016-1.jpg` (대표): A children's astronomy class with a planet model and telescope, low angle hero shot, in Damyang, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-016-2.jpg` (과정): A child's small hands holding a planet model, medium shot across the table, in Damyang, warm late-afternoon sunlight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-016-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a natural canvas apron spread on the table with a folded linen napkin, macro detail shot, in Damyang, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-020 ⭐ — [남해] 입문 어린이 천문 교실** · 가족·부모님·어린이 동반 · 경남 남해

- `lc-020-1.jpg` (대표): A children's astronomy class with a planet model and telescope, three-quarter view, in Namhae by the sea, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-020-2.jpg` (과정): A child's small hands holding a planet model, close-up on the hands, in Namhae by the sea, bright diffused daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-020-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a natural canvas apron spread on the table with a sprig of dried lavender, macro detail shot, in Namhae by the sea, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-024 — [순천] 입문 어린이 천문 교실** · 어린이 동반 · 전남 순천

- `lc-024-1.jpg` (대표): A children's astronomy class with a planet model and telescope, three-quarter view, in Suncheon with reeds, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-024-2.jpg` (과정): A child's small hands holding a planet model, side view, in Suncheon with reeds, bright diffused daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-024-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a rattan placemat with a terracotta pot plant, flat lay arrangement, in Suncheon with reeds, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-028 — [나성동] 주말 어린이 경제 교실** · 가족·부모님·어린이 동반 · 세종 나성동

- `lc-028-1.jpg` (대표): A kids economics class table with play money and a piggy bank, top-down flat lay, in Naseong-dong, Sejong, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-028-2.jpg` (과정): A child's small hands counting toy coins, side view, in Naseong-dong, Sejong, bright diffused daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-028-3.jpg` (디테일·공간): Toy coins, a piggy bank and a simple worksheet on a rattan placemat with a sprig of eucalyptus, shelf-level view, in Naseong-dong, Sejong, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-032 ⭐ — [양평] 입문 어린이 영어 놀이** · 어린이 동반 · 경기 양평

- `lc-032-1.jpg` (대표): A playful kids classroom with picture cards and toys, top-down flat lay, in Yangpyeong by the river, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-032-2.jpg` (과정): A child's small hands sorting picture cards, over-the-shoulder view, in Yangpyeong by the river, warm lamp light mixed with daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-032-3.jpg` (디테일·공간): Picture cards, alphabet blocks and crayons on a pale concrete tabletop with a ceramic bud vase, wide shot of the space, in Yangpyeong by the river, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-036 — [단양] 입문 어린이 코딩 로봇** · 어린이 동반 · 충북 단양

- `lc-036-1.jpg` (대표): A small educational robot on a table with coding cards, low angle hero shot, in Danyang with limestone cliffs, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-036-2.jpg` (과정): A child's small hands placing coding cards next to a robot, close-up on the hands, in Danyang with limestone cliffs, soft morning window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-036-3.jpg` (디테일·공간): A toy robot, coding blocks and a tablet on a pale concrete tabletop with a folded linen napkin, shelf-level view, in Danyang with limestone cliffs, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-040 — [한남] 입문 어린이 천문 교실** · 어린이 동반·가족·부모님 · 서울 한남

- `lc-040-1.jpg` (대표): A children's astronomy class with a planet model and telescope, side view with negative space on the left, in Hannam-dong, Seoul, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-040-2.jpg` (과정): A child's small hands holding a planet model, top-down view of the work surface, in Hannam-dong, Seoul, clean north-facing window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-040-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a terracotta-colored tray with a folded linen napkin, flat lay arrangement, in Hannam-dong, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-044 — [북촌] 프라이빗 그림책 읽기 수업** · 가족·부모님·어린이 동반 · 서울 북촌

- `lc-044-1.jpg` (대표): Colorful picture books displayed in a cozy reading corner, top-down flat lay, in Bukchon, Seoul with a small courtyard, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-044-2.jpg` (과정): A child's small hands turning a picture book page, side view, in Bukchon, Seoul with a small courtyard, warm late-afternoon sunlight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-044-3.jpg` (디테일·공간): Picture books, cushions and a reading lamp on a pale concrete tabletop with a ceramic bud vase, flat lay arrangement, in Bukchon, Seoul with a small courtyard, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-048 — [평창] 감성 어린이 역사 탐험** · 어린이 동반 · 강원 평창

- `lc-048-1.jpg` (대표): A children's history class with old maps and replicas, eye-level close view, in Pyeongchang with pine trees outside, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-048-2.jpg` (과정): Children seen from behind looking at a history exhibit, distant wide view, in Pyeongchang with pine trees outside, gentle overcast daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-048-3.jpg` (디테일·공간): A replica old map, magnifier and worksheet on a natural canvas apron spread on the table with a small cup of tea, flat lay arrangement, in Pyeongchang with pine trees outside, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-052 — [잠실] 프라이빗 어린이 코딩 로봇** · 가족·부모님·어린이 동반 · 서울 잠실

- `lc-052-1.jpg` (대표): A small educational robot on a table with coding cards, side view with negative space on the left, in Jamsil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-052-2.jpg` (과정): A child's small hands placing coding cards next to a robot, medium shot across the table, in Jamsil, Seoul, warm lamp light mixed with daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-052-3.jpg` (디테일·공간): A toy robot, coding blocks and a tablet on a terracotta-colored tray with a wooden tray, shelf-level view, in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-056 — [서촌] 스페셜 그림책 읽기 수업** · 가족·부모님·어린이 동반 · 서울 서촌

- `lc-056-1.jpg` (대표): Colorful picture books displayed in a cozy reading corner, three-quarter view, in Seochon, Seoul with wooden beams, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-056-2.jpg` (과정): A child's small hands turning a picture book page, over-the-shoulder view, in Seochon, Seoul with wooden beams, clean north-facing window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-056-3.jpg` (디테일·공간): Picture books, cushions and a reading lamp on a natural canvas apron spread on the table with a sprig of eucalyptus, shelf-level view, in Seochon, Seoul with wooden beams, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-060 — [연남] 주말 어린이 역사 탐험** · 가족·부모님·어린이 동반 · 서울 연남

- `lc-060-1.jpg` (대표): A children's history class with old maps and replicas, eye-level close view, in Yeonnam-dong, Seoul with plants by the window, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-060-2.jpg` (과정): Children seen from behind looking at a history exhibit, eye-level view, in Yeonnam-dong, Seoul with plants by the window, warm lamp light mixed with daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-060-3.jpg` (디테일·공간): A replica old map, magnifier and worksheet on a terracotta-colored tray with a wooden tray, macro detail shot, in Yeonnam-dong, Seoul with plants by the window, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-064 — [여수] 프라이빗 어린이 경제 교실** · 어린이 동반 · 전남 여수

- `lc-064-1.jpg` (대표): A kids economics class table with play money and a piggy bank, eye-level close view, in Yeosu with ocean view, soft morning window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-064-2.jpg` (과정): A child's small hands counting toy coins, side view, in Yeosu with ocean view, gentle overcast daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-064-3.jpg` (디테일·공간): Toy coins, a piggy bank and a simple worksheet on a pale concrete tabletop with a folded linen napkin, shelf-level view, in Yeosu with ocean view, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-068 — [공주] 프라이빗 어린이 경제 교실** · 가족·부모님·어린이 동반 · 충남 공주

- `lc-068-1.jpg` (대표): A kids economics class table with play money and a piggy bank, side view with negative space on the left, in Gongju, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-068-2.jpg` (과정): A child's small hands counting toy coins, medium shot across the table, in Gongju, warm late-afternoon sunlight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-068-3.jpg` (디테일·공간): Toy coins, a piggy bank and a simple worksheet on a white ceramic tile counter with a folded linen napkin, macro detail shot, in Gongju, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-072 — [유성] 주말 어린이 천문 교실** · 가족·부모님·어린이 동반 · 대전 유성

- `lc-072-1.jpg` (대표): A children's astronomy class with a planet model and telescope, eye-level close view, in Yuseong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-072-2.jpg` (과정): A child's small hands holding a planet model, side view, in Yuseong, Daejeon, golden hour light through the window, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-072-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a weathered walnut workbench with a ceramic bud vase, corner view of the room, in Yuseong, Daejeon, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-076 — [태안] 원데이 어린이 경제 교실** · 어린이 동반 · 충남 태안

- `lc-076-1.jpg` (대표): A kids economics class table with play money and a piggy bank, side view with negative space on the left, in Taean near pine forest and beach, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-076-2.jpg` (과정): A child's small hands counting toy coins, over-the-shoulder view, in Taean near pine forest and beach, gentle overcast daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-076-3.jpg` (디테일·공간): Toy coins, a piggy bank and a simple worksheet on a pale concrete tabletop with a ceramic bud vase, shelf-level view, in Taean near pine forest and beach, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-080 — [광안리] 입문 어린이 천문 교실** · 가족·부모님·어린이 동반 · 부산 광안리

- `lc-080-1.jpg` (대표): A children's astronomy class with a planet model and telescope, slightly elevated angle, in Gwangalli, Busan with a bridge view, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-080-2.jpg` (과정): A child's small hands holding a planet model, over-the-shoulder view, in Gwangalli, Busan with a bridge view, clean north-facing window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-080-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a weathered walnut workbench with a folded linen napkin, macro detail shot, in Gwangalli, Busan with a bridge view, warm lamp light mixed with daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-084 — [잠실] 소규모 어린이 코딩 로봇** · 어린이 동반 · 서울 잠실

- `lc-084-1.jpg` (대표): A small educational robot on a table with coding cards, eye-level close view, in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-084-2.jpg` (과정): A child's small hands placing coding cards next to a robot, side view, in Jamsil, Seoul, warm late-afternoon sunlight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-084-3.jpg` (디테일·공간): A toy robot, coding blocks and a tablet on a pale concrete tabletop with a sprig of eucalyptus, wide shot of the space, in Jamsil, Seoul, golden hour light through the window. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-088 — [서촌] 주말 어린이 역사 탐험** · 어린이 동반 · 서울 서촌

- `lc-088-1.jpg` (대표): A children's history class with old maps and replicas, top-down flat lay, in Seochon, Seoul with wooden beams, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-088-2.jpg` (과정): Children seen from behind looking at a history exhibit, candid documentary angle, in Seochon, Seoul with wooden beams, soft morning window light, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-088-3.jpg` (디테일·공간): A replica old map, magnifier and worksheet on a light oak table with a stack of kraft paper, macro detail shot, in Seochon, Seoul with wooden beams, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-092 — [잠실] 스페셜 어린이 천문 교실** · 가족·부모님·어린이 동반 · 서울 잠실

- `lc-092-1.jpg` (대표): A children's astronomy class with a planet model and telescope, slightly elevated angle, in Jamsil, Seoul, dappled sunlight through leaves. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-092-2.jpg` (과정): A child's small hands holding a planet model, side view, in Jamsil, Seoul, dappled sunlight through leaves, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-092-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a weathered walnut workbench with a wooden tray, corner view of the room, in Jamsil, Seoul, bright diffused daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-096 — [여수] 오후 어린이 천문 교실** · 어린이 동반 · 전남 여수

- `lc-096-1.jpg` (대표): A children's astronomy class with a planet model and telescope, top-down flat lay, in Yeosu with ocean view, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-096-2.jpg` (과정): A child's small hands holding a planet model, over-the-shoulder view, in Yeosu with ocean view, warm lamp light mixed with daylight, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-096-3.jpg` (디테일·공간): A solar system model, star chart and toy telescope on a rattan placemat with a ceramic bud vase, macro detail shot, in Yeosu with ocean view, clean north-facing window light. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

**lc-100 — [잠실] 입문 어린이 역사 탐험** · 가족·부모님·어린이 동반 · 서울 잠실

- `lc-100-1.jpg` (대표): A children's history class with old maps and replicas, eye-level close view, in Jamsil, Seoul, gentle overcast daylight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-100-2.jpg` (과정): Children seen from behind looking at a history exhibit, high angle view, in Jamsil, Seoul, dappled sunlight through leaves, for a child and parent. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.
- `lc-100-3.jpg` (디테일·공간): A replica old map, magnifier and worksheet on a terracotta-colored tray with a small cup of tea, wide shot of the space, in Jamsil, Seoul, warm late-afternoon sunlight. Photorealistic lifestyle photography, warm cream and terracotta color palette, shallow depth of field, 4:3 landscape. No faces visible, no text, no letters, no logos, no watermark.

---

## 부록 C. 파일 체크리스트 요약

| 폴더 | 파일 수 | 파일 이름 범위 |
|---|---|---|
| `products/workshop/` | 300 | `ws-001-1.jpg` ~ `ws-100-3.jpg` |
| `products/class/` | 300 | `cl-001-1.jpg` ~ `cl-100-3.jpg` |
| `products/experience/` | 300 | `ex-001-1.jpg` ~ `ex-100-3.jpg` |
| `products/lecture/` | 300 | `lc-001-1.jpg` ~ `lc-100-3.jpg` |
| `common/` | 5 | 부록 A |
| **합계** | **1,205** | |
