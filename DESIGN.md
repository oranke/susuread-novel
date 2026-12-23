---
version: alpha
name: SusuRead Novel
description: 수수리드 샘플 작품을 소개하고 내려받게 하는 정적 페이지 한 장. 색과 모서리는 수수리드 앱의 테마에서 가져왔다.
colors:
  # 밝은 테마 — 앱의 밝은 테마와 같은 값
  primary: "#68548E"
  on-primary: "#FFFFFF"
  primary-container: "#EBDDFF"
  on-primary-container: "#4F3D74"
  tertiary-container: "#FFD9E1"
  on-tertiary-container: "#643B46"
  surface: "#FEF7FF"
  on-surface: "#1D1B20"
  on-surface-variant: "#49454E"
  surface-container-low: "#F8F1FA"
  outline: "#7A757F"
  outline-variant: "#CBC4CF"
  # 어두운 테마 — 앱의 어두운 테마와 같은 값
  dark:
    primary: "#D3BCFD"
    on-primary: "#38265C"
    primary-container: "#4F3D74"
    on-primary-container: "#EBDDFF"
    tertiary-container: "#643B46"
    on-tertiary-container: "#FFD9E1"
    surface: "#151218"
    on-surface: "#E7E0E8"
    on-surface-variant: "#CBC4CF"
    surface-container-low: "#1D1B20"
    outline: "#948F99"
    outline-variant: "#49454E"
  # 앱 아이콘의 색 — 두 테마에서 같다
  brand:
    deep: "#351E61"
    edge: "#5B3F97"
    mark: "#FFFFFF"
    quote: "#FAAC4B"
typography:
  page-title:
    fontFamily: system-ui
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
  section-title:
    fontFamily: system-ui
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.3
  card-title:
    fontFamily: system-ui
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
  body:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  meta:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  button:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  badge:
    fontFamily: system-ui
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.33
rounded:
  badge: 4px
  cover: 10px
  card: 12px
  button: 24px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
motion:
  hover:
    duration: 150ms
    timingFunction: ease-out
components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body}"
    width: 960px
  page-dark:
    backgroundColor: "{colors.dark.surface}"
    textColor: "{colors.dark.on-surface}"
  app-icon:
    backgroundColor: "{colors.brand.deep}"
    textColor: "{colors.brand.mark}"
    rounded: "{rounded.card}"
    size: 56px
  work-card:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.md}"
  work-card-dark:
    backgroundColor: "{colors.dark.surface-container-low}"
    textColor: "{colors.dark.on-surface}"
  work-card-meta:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.meta}"
  work-card-meta-dark:
    backgroundColor: "{colors.dark.surface-container-low}"
    textColor: "{colors.dark.on-surface-variant}"
  cover:
    rounded: "{rounded.cover}"
    width: 112px
  download-button:
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.on-primary-container}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    height: 48px
    padding: 0 24px
  download-button-dark:
    backgroundColor: "{colors.dark.primary-container}"
    textColor: "{colors.dark.on-primary-container}"
  download-button-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  download-button-hover-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
  app-button:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    height: 48px
    padding: 0 24px
  app-button-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
  text-link:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.primary}"
  text-link-dark:
    backgroundColor: "{colors.dark.surface-container-low}"
    textColor: "{colors.dark.primary}"
  badge-unproofed:
    backgroundColor: "{colors.tertiary-container}"
    textColor: "{colors.on-tertiary-container}"
    typography: "{typography.badge}"
    rounded: "{rounded.badge}"
    padding: 4px 8px
  badge-unproofed-dark:
    backgroundColor: "{colors.dark.tertiary-container}"
    textColor: "{colors.dark.on-tertiary-container}"
---

# 수수리드 샘플 작품 페이지

## Overview

수수리드 앱의 「내 서재」를 웹으로 옮긴 듯한 조용한 책장이다. 바탕은 옅은 보랏빛 흰색이고, 화면에서 가장 화려한 것은 표지 그림이다. 나머지는 표지가 돋보이도록 물러선다.

방문자가 할 일은 둘이다 — 어떤 작품인지 알아보고, 내려받는다. 그 밖의 장식은 넣지 않는다.

## Colors

색은 수수리드 앱과 같다. 앱은 씨앗색 `#673AB7` 하나에서 Material 3(tonal spot)의 색을 계산하고, 여기에는 그 결과를 적었다. 앱의 씨앗색이 바뀌면 이 값도 다시 뽑는다. 새 색을 눈대중으로 더하지 않는다.

- **Primary:** 링크, 초점 테두리, 앱으로 가는 버튼. 누를 수 있는 것에만 쓴다.
- **Primary container:** 내려받기 버튼.
- **Tertiary container:** 「교정하지 않음」 표시에만 쓴다. 오류가 아니라 안내라서 빨강을 쓰지 않는다.
- **Surface / Surface container low:** 페이지 바탕 / 작품 카드.
- **On surface variant:** 작가, 분량, 출처 같은 딸린 정보.
- **Outline variant:** 구역을 나누는 선. 글자에는 쓰지 않는다.
- **Brand:** 앱 아이콘의 색이다. 주황 `quote` 는 아이콘의 따옴표에만 쓴다. 밝은 바탕에서는 대비가 1.8 : 1 이라 글자나 버튼에 쓸 수 없다.

어두운 테마는 방문자의 기기 설정(`prefers-color-scheme`)을 따른다. 전환 단추는 두지 않는다. `dark` 묶음의 같은 이름으로 바꾸고, 표지와 앱 아이콘은 그대로 둔다.

## Typography

앱처럼 기기의 글꼴을 쓴다. 웹 글꼴을 내려받지 않는다 — 한글 글꼴은 파일이 커서 목록 한 장보다 무거워진다.

```css
font-family: system-ui, -apple-system, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
```

- 굵기는 제목 700, 버튼과 표시 500, 나머지 400 이다.
- 한글은 낱말 가운데에서 줄을 바꾸지 않는다(`word-break: keep-all`). 긴 주소는 넘치지 않게 끊는다(`overflow-wrap: anywhere`).
- 자간은 건드리지 않는다.
- 크기는 구현할 때 `rem` 으로 옮긴다(16px = 1rem). 방문자가 글자를 키우면 함께 커져야 한다.

## Layout

위에서 아래로 여섯 구역이다.

1. **머리:** 앱 아이콘, 페이지 제목, 무엇을 위한 작품인지 한두 문장.
2. **단편:** 작품 네 편.
3. **장편:** 작품 세 편. 제목 아래에 교정 상태를 한 문장으로 알린다.
4. **앱에 포함된 작품:** 앱을 설치하면 서재에 들어 있는 두 편. 제목 아래에 무엇인지, 지웠다면 다시 받을 수 있다는 것을 알린다. 새로 받을 작품이 먼저 보이도록 단편 · 장편 뒤에 둔다. 릴리스에 그런 작품이 없으면 구역을 두지 않는다.
5. **앱에서 여는 법:** 내려받은 ZIP 을 앱에서 여는 차례.
6. **꼬리:** 권리, 표지 안내, 출처 안내.

- 내용의 최대 너비는 960px 이고 가운데에 놓는다. 좌우 여백은 16px, 600px 부터 24px.
- 카드는 한 줄에 하나, 너비 840px 부터 둘. 사이는 16px.
- 카드 안은 왼쪽이 표지, 오른쪽이 글이다. 너비 600px 미만에서는 표지 옆에 제목 · 작가 · 분량만 두고, 소개 글과 버튼은 그 아래에 카드 너비대로 놓는다 — 옆에 다 두면 글 칸이 좁아 소개 글이 길게 늘어지고 버튼 글자가 꺾인다.
- 구역 사이는 48px, 구역 제목과 카드 사이는 16px.
- 너비 320px 에서 가로로 넘치지 않아야 한다.

## Elevation & Depth

층은 그림자가 아니라 바탕색의 차이로 나눈다. 카드는 `surface-container-low` 이고 그림자가 없다.

표지에만 옅은 그림자를 둔다(`0 1px 3px rgb(0 0 0 / 0.3)`). 종이책이 놓인 느낌을 내고, 표지 가장자리가 카드 바탕에 묻히지 않게 한다.

## Shapes

- 표지의 모서리는 앱과 같은 10px 이다.
- 카드는 12px, 버튼은 높이의 절반(24px)인 알약 꼴, 표시는 4px.

## Motion & Micro-interaction

버튼에 포인터를 올리면 색만 바뀐다(150ms). 카드가 떠오르거나 표지가 커지는 움직임은 넣지 않는다. `prefers-reduced-motion` 이면 색 전환도 끈다.

## Voice & Content Strategy

- 「~합니다」로 쓴다. 감탄이나 광고 문구를 쓰지 않는다.
- 작품의 소개 글은 `index.json` 의 `description` 을 그대로 쓴다. 페이지에서 새로 짓지 않는다.
- 장 수는 `5장`, 글자 수는 `11,025자`, 용량은 `155 KB` 로 적는다. 용량은 앱과 같이 1,024 로 나누어 반올림한다.
- 장편은 사람이 처음부터 끝까지 교정하지 않았음을 숨기지 않는다.
- 앱에 포함된 작품은 「본문은 앱에 포함된 것과 같습니다」라고 알린다. 표시를 따로 달지 않는다 — 구역의 제목과 안내 글이 그 일을 한다.
- 표지는 「생성형 AI 로 만든 그림입니다」라고만 알린다.
- 저작권은 「대한민국에서 보호기간이 만료되었습니다」까지만 말한다. 다른 나라에서도 그렇다고 읽힐 말을 쓰지 않는다.

## Components

**작품 카드** (`work-card`)
위에서부터 제목, 작가와 발표 연도, 분량(장 수 · 글자 수), 소개 글, 내려받기 버튼, 원문 출처 링크. 카드 전체를 링크로 만들지 않는다 — 누를 곳이 둘(내려받기 · 출처)이다.

**표지** (`cover`)
너비 112px, 비율 720 : 1053. 자르지 않고 전체를 보인다. 비율이 다른 표지(앱에 포함된 두 편 — 720 : 1080 · 720 : 1063)도 같은 칸에 맞춘다. 세로가 2.5% 까지 납작해지나 눈에 띄지 않는다. 대체 글은 「「봄봄」 표지」처럼 쓴다. 자리가 밀리지 않도록 `width` 와 `height` 를 HTML 에 적는다.

**내려받기 버튼** (`download-button`)
글은 「내려받기 · 155 KB」. 한 화면에 아홉 개가 놓이므로 진한 `primary` 대신 옅은 `primary-container` 를 쓴다. 화면 낭독기에는 작품 이름까지 읽어 준다(「봄봄 내려받기, 155 KB」).

**앱 버튼** (`app-button`)
페이지에서 유일하게 진한 버튼이다. 앱을 받을 수 있는 주소가 생기면 머리 구역에 하나만 둔다. 그전에는 버튼 없이 앱 이름만 적는다. 「출시 예정」 같은 빈 버튼을 만들지 않는다.

**교정 표시** (`badge-unproofed`)
글은 「교정하지 않음」. 장편 카드의 제목 옆에 둔다. 색만으로 알리지 않고 반드시 글로 적는다.

**링크** (`text-link`)
밑줄을 긋는다.

**초점**
키보드로 옮겨 간 자리에 `primary` 색 2px 테두리를 2px 띄워 보인다. 없애지 않는다.

## Do's and Don'ts

- **Do:** 표지를 화면에서 가장 눈에 띄는 것으로 둔다.
- **Do:** 글자와 바탕의 대비를 4.5 : 1 이상으로 지킨다. 두 테마 모두 확인한다.
- **Do:** 누르는 곳의 높이를 48px 이상으로 한다. 글 속의 링크는 예외다.
- **Do:** JavaScript 없이도 모든 내용이 보이고 내려받을 수 있게 한다.
- **Don't:** 표지를 자르거나 위에 글자와 그늘을 얹지 않는다. 표지 그림에 이미 제목이 있다.
- **Don't:** 그라데이션 바탕, 장식용 아이콘, 이모지를 넣지 않는다.
- **Don't:** 바깥의 글꼴 · 스크립트 · 방문 분석 도구를 불러오지 않는다.
- **Don't:** 색 값을 CSS 에서 따로 고치지 않는다. 이 문서를 먼저 고치고 `tools/site/style.css` 에 옮긴다.
