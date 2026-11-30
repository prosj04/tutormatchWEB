---
name: concord-deck
description: Concord 브랜드의 발표·제출용 문서(IR 덱, 사업/제안서, 앱 설명서, 원페이저, 가이드북)를 HTML→PDF로 만들 때 사용한다. branding/의 pitch-deck·brand-guidelines·ir-one-pager와 동일한 비주얼 언어(Pretendard·Concord Green·웜 아이보리·다크 커버·카드/그리드·print @page)를 재현하는 디자인 시스템과 제작·PDF 변환 방법론. 스크린샷을 넣은 제품 설명 자료를 만들 때도 활성화한다.
---

# Concord 프레젠테이션 디자인 시스템 (concord-deck)

Concord의 모든 발표·제출용 문서는 **하나의 비주얼 언어**를 공유한다. 정본 3종이 `branding/`에 있다:

- `branding/pitch-deck.html` — **16:9 슬라이드 덱**(가로 338.67×190.5mm). IR·제안·설명 자료의 기본 양식.
- `branding/brand-guidelines.html` — **A4 가로**(297×210mm) 가이드북. 여러 섹션의 긴 문서용.
- `branding/ir-one-pager.html` — **A4 세로**(210×297mm) 한 장 요약본.

새 문서는 **정본을 복제해 시작**한다. 처음부터 CSS를 쓰지 말고, 목적에 맞는 정본의 `<style>` 블록과 슬라이드 구조를 그대로 가져와 내용만 교체한다. 복붙용 보일러플레이트는 [TEMPLATE.html](TEMPLATE.html).

## 절대 원칙 (이걸 어기면 브랜드가 무너진다)

1. **Concord Green은 5%만** — 배경/텍스트는 뉴트럴(웜 아이보리 70% + 잉크 25%), 그린(#10B981)은 CTA·강조·도트·eyebrow에만. 한 화면에 그린 강조는 원칙적으로 1곳. 그린을 배경으로 넓게 깔지 않는다.
2. **웜 아이보리, 순백 금지** — 배경은 `#FAF9F4`(차가운 흰색 아님). 그림자는 순수 검정이 아니라 잉크톤 `rgba(34,38,30,...)`.
3. **Pretendard 단일 서체** — CDN 링크 필수. 헤드라인은 800/좁은 자간(-.03~-.04em), 본문은 400/행간 1.55~1.6. 숫자는 **반드시** `font-variant-numeric:tabular-nums`.
4. **word-break: keep-all** — 한글이 단어 중간에서 꺾이지 않게. 헤드라인은 의미 단위로 `<br>` 수동 개행("검증된 선생님과 / 완성하는 대면 1:1").
5. **워드마크 = Concord + 그린 도트** — `.wordmark` 구조 고정. 도트 제거·색변경 금지(그린 배경 위에서만 화이트).
6. **커버·마감·Ask 슬라이드는 다크** — `--fg`(#161A16) 배경 + `.grid-bg`(은은한 그리드) + `.glow`(우상단 그린 방사형). 그 외 본문 슬라이드는 아이보리.
7. **라운드·그림자 토큰 고정** — 카드 16~18px, 대형 22px, 컨트롤 12px, 버튼/태그 pill(999px). 그림자는 `sm`/`md` 두 단계만.

## 컬러 토큰 (모든 문서 공통 :root)

```css
--green:#10B981; --green-press:#0CA372; --green-text:#07875A;  /* 텍스트용 그린은 AA대비 확보된 #07875A */
--blue:#2563EB;  /* 웹 테마 스위처 전용 보조. 인쇄물엔 쓰지 않음 */
--bg:#FAF9F4; --panel:#FFFFFF; --panel-2:#F0EFE7;
--fg:#161A16; --mut:#585C53; --mut2:#9AA095;
--line:rgba(34,38,30,.085); --line2:rgba(34,38,30,.15);
/* 다크: --dbg:#181A1B; --dpanel:#202325; --dfg:#ECEEEC; --dmut:#AEB4B0; 다크 전용 그린 #2EA46E / 텍스트 #64C699 */
```
밝은 배경 위 그린 글자는 `#07875A`, 다크 커버의 그린 강조는 `#5EE0AC`.

## 공통 컴포넌트 (정본에서 그대로 가져와 쓴다)

- `.slide` / `.page` — `@page` 크기에 맞춘 고정 캔버스. `page-break-after:always`, `overflow:hidden`, flex column.
- `.sh`(슬라이드 헤더) = `.no`(eyebrow 넘버 "01 — Problem", 그린·대문자·자간 .22em) + `.wm`(워터마크). `.sf`(푸터) = 좌 문서명 / 우 페이지번호.
- `h1.t`(30px/800) + `.lede`(13.5px/mut, 리드문) + `.kw`(그린 강조 스팬).
- `.card`(패널+라인+그림자) · `.eyebrow`(그린 대문자 라벨) · `.grid .c2/.c3/.c4`.
- `table`(th 상단선 1.5px, td 하단선, `tr.hl` 그린 하이라이트 행) — 수치·비교표 표준.
- `.big`(38px/800, `em`은 그린) — 큰 통계 숫자. `.cap`은 그 아래 캡션.
- `.flowrow`/`.fstep` — 6단계 서비스 플로우. `.wordmark`, 다크의 `.grid-bg`+`.glow`.
- **스크린샷은 `.shot`** — `border-radius:14px; border 1px var(--line2); box-shadow:0 14px 34px rgba(34,38,30,.14); width:100%`. 캡션은 `.cap` 중앙정렬.

## 제작 흐름

1. **양식 선택** — 슬라이드형(발표·IR·제안) → pitch-deck 복제. 긴 섹션 문서(설명서·가이드) → brand-guidelines 복제. 한 장 요약 → ir-one-pager 복제.
2. **정본 `<style>` 통째 복사** 후 슬라이드 단위로 내용 작성. 새 CSS는 최소화하고 인라인 style로 미세조정(정본이 그렇게 함).
3. **콘텐츠 규약**: 수치엔 tabular-nums, 헤드라인 수동 개행, 그린 절제, eyebrow로 섹션 라벨링, 근거·출처는 `.cap`으로 각주화.
4. **스크린샷 삽입**: `docs/app-screenshots/{역할}/{desktop|mobile}/*.png`를 `.shot`으로. 데스크톱은 큰 프레임, 모바일은 좁은 폭. 이미지 경로는 출력 HTML 위치 기준 상대경로.
5. **검증**: 브라우저로 열어 페이지 넘침(overflow) 확인 — `.slide` 높이를 넘기면 카드 수/폰트 조정. 흑백 인쇄 대비도 점검.

## PDF 생성 (정본과 동일 파이프라인)

headless Chrome `--print-to-pdf`. `@page` 크기가 HTML에 박혀 있어 배율 걱정 없음:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="branding/Concord-<이름>.pdf" \
  "branding/<이름>.html"
```
(Chrome for Testing 경로: `~/Library/Caches/ms-playwright/chromium-*/chrome-mac-arm64/...` 도 가능.) 이미지가 상대경로면 HTML과 같은 폴더 기준으로 로드되므로, 스크린샷을 많이 쓰는 문서는 출력 HTML을 이미지 폴더 접근이 되는 위치에 두거나 경로를 맞춘다.

## 톤 (보이스 & 톤 규정 요약)

과장하지 않는 확신. "최고/1등/혁신" 대신 **구조로 증명**("맞지 않으면 추가 비용 없이 재매칭합니다"). 느낌표·이모지 지양. 설명·안내는 해요/합니다 혼용, 법적 고지는 합니다체. 표기는 `Concord`(첫 글자만 대문자), 국문 `콩코드`, 법인 `Concord Private Tutoring`, URL `tutormatch-web.vercel.app`. 상세는 `branding/brand-guidelines.html` §08.
