# 실험 04: 뷰포트 변경 — 반응형에서 structure의 진짜 가치

> canicode 프로젝트 | 375px → 500px 뷰포트 변경 테스트
> 날짜: 2026-03-27 | 비용: $0 (기존 빌드 재사용) | Ground truth: Figma 500px 캡처

---

## 질문

375px에서는 MCP가 bad-structure(98%)를 good(94%)보다 잘 만들었다. auto-layout 없어도 absolute positioning으로 찍으면 되니까.

**뷰포트가 500px로 바뀌면 어떻게 되는가?**

---

## Ground truth

Figma에서 같은 디자인을 500px 뷰포트로 직접 캡처한 이미지.

![Figma 500px 캡처](images/04-viewport-test/figma-500px-ground-truth.png)

---

## 결과

### MCP good @500px — 92%

MCP도 고정값(w-[375px])으로 구현했기 때문에 실제로는 늘어나지 않음. 92%가 나온 건 375px 컨텐츠 주변의 여백이 Figma 캡처와 유사하기 때문.

| 렌더 결과 | Pixel diff |
|---|---|
| ![](images/04-viewport-test/mcp-vite-good-500-code.png) | ![](images/04-viewport-test/mcp-vite-good-500-diff.png) |

### MCP bad-structure @500px — 75%

good과 마찬가지로 고정값 구현. 하지만 bad-structure는 absolute positioning이라 500px에서 겹치고 넘침.

| 렌더 결과 | Pixel diff |
|---|---|
| ![](images/04-viewport-test/mcp-bad-structure-500-code.png) | ![](images/04-viewport-test/mcp-bad-structure-500-diff.png) |

푸터 영역이 absolute positioning이라 500px에서 겹치고 넘침. 하단 전체가 빨간색.

### design-tree good (375px 제거) @500px — 95%

design-tree로 AI가 생성한 HTML의 루트 `width: 375px`만 `width: 100%`로 변경. 내부 flex 구조가 자연스럽게 500px에 맞게 늘어남.

| 렌더 결과 | Pixel diff |
|---|---|
| ![](images/04-viewport-test/dt-good-no375-500-code.png) | ![](images/04-viewport-test/dt-good-no375-500-diff.png) |

---

## 비교 테이블

| Method | @375px | @500px | 하락 |
|---|---|---|---|
| **design-tree good (375px 제거)** | 94% | **95%** | **+1%p** |
| MCP good | 94% | 92% | -2%p |
| MCP bad-structure | 98% | **75%** | **-23%p** |

---

## 핵심 발견

### 1. auto-layout의 가치는 반응형에서 드러난다

375px에서는 bad-structure(98%)가 good(94%)보다 높았다. 하지만 500px에서는 **good(92%) >> bad-structure(75%)**.

**auto-layout 없는 디자인은 특정 뷰포트에서만 작동하고, 다른 뷰포트에서 깨진다.**

### 2. MCP의 375px 하드코딩 문제

MCP 코드에는 `w-[375px]`이 루트뿐 아니라 Header, Page Product 등 **하위 요소에도 하드코딩**되어 있다. CSS 변수 `--sds-responsive-device-width`를 500px로 바꿔도 하드코딩된 `w-[375px]`은 안 바뀐다.

| MCP 원본 @500px (92%) | MCP CSS변수만 변경 (91%) | MCP 375 전부 제거 (95%) |
|---|---|---|
| <img src="images/04-viewport-test/mcp-good-original-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-good-cssvar-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-good-all375removed-500-code.png" width="250" /> |

원본과 CSS변수 변경은 **거의 차이 없음** — 안 늘어남. 375 전부 제거해야 버튼, 카드, 폼 필드가 500px에 맞게 확장.

**MCP 코드는 CSS 변수만으로 반응형이 안 되고, 하위 요소의 하드코딩을 직접 수정해야 한다.**

### 3. design-tree의 flex 구조는 자연스럽게 반응형

design-tree → AI가 생성한 HTML은 내부가 전부 `width: 100%` + flex 기반. **루트 하나만** `width: 375px` → `width: 100%`로 바꾸면 500px에서 **95%**.

design-tree는 CSS flex 속성을 명시적으로 전달하고 하위 요소에 고정 width를 넣지 않기 때문.

| design-tree @500px (루트만 수정, 95%) |
|---|
| <img src="images/04-viewport-test/dt-good-no375-500-code.png" width="250" /> |

### 4. 루트 width 하드코딩 문제

design-tree에서 루트 노드가 `(COMPONENT, 375x3258)`로 크기를 명시하고, AI가 이걸 `width: 375px`로 변환. 이걸 제거하거나 `max-width`로 바꾸면 반응형이 자연스럽게 작동.

→ design-tree 생성 시 루트 width 처리 방식 개선 필요 (이슈 #118 관련)

### 4. canicode의 가치 = 반응형 gap 예측

375px에서만 보면 "auto-layout 없어도 98%인데 뭐가 문제야?" 하지만 뷰포트 바뀌면 -23%p 폭락. **canicode가 이 gap을 미리 알려줘야 한다.**

---

## 시행착오

1. **Ground truth 해상도 불일치** — Figma 캡처가 @1x(500x3236), Playwright가 @2x(1000x6572)로 설정돼서 similarity 19%가 나옴. scale을 1x로 맞춰서 해결.

---

## 참조

- Ground truth: Figma 500px 뷰포트 직접 캡처
- MCP good build: `/tmp/mcp-renderer/dist/`
- Experiment 02: `../02-ablation-large/`
- Issue: #108, #119, #120
