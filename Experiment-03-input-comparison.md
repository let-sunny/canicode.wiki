# 실험 03: 입력 방식 비교 — AI에게 뭘 줘야 가장 잘 만드는가?

> canicode 프로젝트 | design-tree vs Figma raw JSON vs Figma MCP
> 날짜: 2026-03-27 | 비용: ~$7 | Model: claude-sonnet-4-6

---

## 질문

같은 Figma 디자인을 AI에게 주는 방식이 3가지 있다. **어떤 형태로 줘야 가장 좋은 코드를 만드는가?**

| Method | 내용 | Token 규모 | 만드는 곳 |
|---|---|---|---|
| **design-tree** | CSS-like 텍스트 트리 | ~11K | canicode 내부 변환 |
| **figma-mcp** | React+Tailwind 코드 | ~21K | Figma MCP API |
| **figma-raw** | REST API JSON (compact) | ~59K | Figma REST API |

### 가설

**H1 (사용자)**: design-tree가 최고. 정제된 정보가 AI한테 더 낫다.
**H2**: figma-raw가 최고. 정보가 가장 많으니까.
**H3**: figma-mcp가 최고. 이미 코드니까.

---

## Figma 원본 디자인

<img src="images/03-input-comparison/figma-original.png" width="250" />

Simple Design System (Community) — Figma 공식 디자인 시스템의 상품 상세 페이지. 291 nodes.

---

## 결과: good fixture 3-way 비교

### design-tree → AI → HTML (94%)

5배 적은 토큰으로 가장 높은 정확도.

| AI 생성 코드 | Pixel diff |
|---|---|
| <img src="images/03-input-comparison/design-tree-code.png" width="250" /> | <img src="images/03-input-comparison/design-tree-diff.png" width="250" /> |

### figma-raw → AI → HTML (78%)

노이즈가 많아서 AI가 핵심을 놓친다.

| AI 생성 코드 | Pixel diff |
|---|---|
| <img src="images/03-input-comparison/figma-raw-code.png" width="250" /> | <img src="images/03-input-comparison/figma-raw-diff.png" width="250" /> |

### figma-mcp → Vite build → 직접 렌더

MCP가 React+Tailwind 코드를 주니까, **React+Tailwind로 빌드해서 렌더하는 게 올바른 사용법**이다. Vite + React + Tailwind 빌드 환경을 세팅하고 MCP 코드를 그대로 빌드 + 렌더했다.

| Vite 빌드 렌더 결과 | Pixel diff |
|---|---|
| <img src="images/03-input-comparison/mcp-vite-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-diff.png" width="250" /> |

---

## 수치 비교

| Method | Input tokens | Thinking | Output tokens | Similarity | 비용/회 |
|---|---|---|---|---|---|
| **figma-mcp** (Vite build) | **0** | **0** | **0** | **94%** | **$0** |
| **design-tree** (AI) | 11,000 | 24 | 17,397 | **94%** | ~$0.30 |
| figma-raw (AI) | 58,898 | 615 | 10,944 | 78% | ~$0.80 |

---

## bad-structure에서 극단적 차이

같은 "auto-layout 없는" 디자인을 design-tree vs figma-raw로 줬을 때:

| | design-tree (84%) | figma-raw (3%) |
|---|---|---|
| | bad-structure를 어느 정도 구현 | 완전히 망가짐 |

<img src="images/03-input-comparison/figma-raw-bad-structure-code.png" width="250" alt="figma-raw로 bad-structure를 구현한 결과 — 3% similarity" />

**design-tree는 인덴테이션과 구조로 레이아웃 힌트를 제공**하지만, raw JSON은 500개 필드 속에서 "layoutMode가 없다"는 걸 파악하는 게 불가능하다.

---

## MCP Vite 렌더 결과 (전체)

Figma MCP 코드를 Vite로 빌드 + 직접 렌더한 결과. AI 변환 없이 Figma가 만든 코드 그대로.

| good (94%) | bad-structure (98%) | bad-token (94%) |
|---|---|---|
| <img src="images/03-input-comparison/mcp-vite-good-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-structure-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-token-code.png" width="250" /> |

| bad-component (94%) | bad-naming (94%) | bad-behavior (94%) |
|---|---|---|
| <img src="images/03-input-comparison/mcp-vite-bad-component-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-naming-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-behavior-code.png" width="250" /> |

디자인 품질(good/bad)에 관계없이 **94-98%로 일관**. Figma가 자기 디자인을 코드로 만들기 때문.

**한계 발견**: MCP도 슬롯(slot) 영역의 정렬을 제대로 구현하지 못하는 것을 확인. Figma MCP의 코드 생성에도 아직 한계가 있다.

---

## 6개 fixture 전체 3-way 비교

| Fixture | MCP Vite (직접 렌더) | design-tree (AI) | figma-raw (AI) |
|---|---|---|---|
| good | **94%** | **94%** | 78% |
| bad-structure | **98%** | 84% | 3% |
| bad-token | **94%** | 90% | 69% |
| bad-component | **94%** | 91% | 66% |
| bad-naming | **94%** | **94%** | 78% |
| bad-behavior | **94%** | **94%** | 80% |

**MCP Vite가 전 카테고리 1위 또는 동률.** Figma가 직접 코드를 만들기 때문에 디자인 품질에 관계없이 94-98%.

bad-structure에서 가장 극적: MCP 98% vs design-tree 84% vs raw 3%.

**design-tree vs figma-raw**: design-tree가 모든 케이스에서 승리. 평균 -26%p.

---

## 가설 검증

| 가설 | 결과 |
|---|---|
| **H1**: design-tree 최고 (정제 효과) | **✅ 확인** — 5× 적은 input, 16%p 높은 similarity |
| **H2**: figma-raw 최고 (정보 풍부) | **❌ 기각** — 노이즈 > 정보량 |
| **H3**: figma-mcp 최고 (이미 코드) | **✅ Vite 직접 빌드 시 94-98%** — 단, AI 변환 불필요 |

---

## 핵심 발견

### 1. "정보 큐레이션" > "정보 풍부"

AI에게는 **적고 명확한 정보**가 **많고 노이즈 있는 정보**보다 낫다. design-tree는 Figma JSON에서 CSS 구현에 필요한 속성만 추출하는 "큐레이션" 레이어다.

### 2. design-tree는 경쟁력이다

편의 레이어가 아니라 **AI 구현 품질을 결정하는 핵심 차별화 요소**:
- 동일 디자인에서 similarity 16%p 차이
- 비용 2.7배 절감
- bad-structure에서 81%p 차이 (84% vs 3%)

### 3. MCP 직접 렌더가 가장 정확 (94-98%)

MCP 코드를 Vite로 빌드하면 **AI 없이 94-98%**. Figma가 자기 디자인을 코드로 만드니까 당연. 하지만 이 시나리오에서는 **canicode가 필요 없다** — Figma MCP가 모든 걸 해결.

### 4. canicode의 가치 = MCP 없을 때

MCP를 쓸 수 없는 환경(CI/CD, 오프라인, REST API only)에서 **design-tree + AI로 94%를 달성**하는 게 canicode의 차별화.

### 5. `canicode implement`에서 raw JSON 대신 design-tree만 제공해야

현재 `canicode implement`는 design-tree + raw fixture JSON을 함께 제공한다. 하지만 실험 결과 raw JSON은 AI 구현 품질을 **16%p 낮춘다** (94% → 78%). raw JSON을 제거하고 design-tree만 제공하는 것이 최적.

### 6. Raw JSON은 절대 직접 AI에게 주지 말 것

어떤 상황에서도 최악의 선택. 반드시 중간 변환 레이어를 거쳐야 한다.

---

## 시행착오

1. **Raw JSON이 913K tokens** — context window 초과. componentDefinitions 제거 + compact로 43K까지 축소
2. **Output 잘림 가능성** — raw의 input이 커서 output 공간 부족. design-tree의 "적은 input" 자체가 장점
3. **MCP 직접 렌더 시 Babel 에러** — TypeScript 문법 완전 제거 안 됨. 부분 렌더링으로 87%

---

## 재실험: figma-raw v2 (375px 지시 추가)

### 배경

실험 결과를 검토하면서 figma-raw의 렌더 이미지를 확인한 결과, **375px 모바일 크기를 맞추지 못하고 더 넓게 그려서 오른쪽이 잘린 것**을 발견. v1의 낮은 similarity는 "정보를 못 읽어서"가 아니라 **"뷰포트 크기를 못 맞춰서"**일 수 있었다.

→ 프롬프트에 `CRITICAL: The root element MUST be exactly 375px wide` 추가 후 재실험.

### v1 vs v2 프롬프트 차이

| | v1 | v2 |
|---|---|---|
| 375px 지시 | 없음 | "CRITICAL: root must be 375px wide, overflow: hidden" |
| 노드 생략 방지 | 없음 | "Convert ALL nodes. Do not skip any sections" |
| stop_reason 캡처 | 없음 | 추가 (output 잘림 확인) |

### 결과

| Fixture | raw v1 | raw v2 (375px) | 변화 | design-tree |
|---|---|---|---|---|
| good | 78% | **79%** | +1%p | 94% |
| bad-structure | 3% | **55%** | **+52%p** | 84% |
| bad-token | 69% | **78%** | +9%p | 90% |
| bad-component | 66% | **77%** | +11%p | 91% |
| bad-naming | 78% | **79%** | +1%p | 94% |
| bad-behavior | 80% | **79%** | -1%p | 94% |
| all-bad | 73% | **63%** | -10%p | 84% |

모든 stop_reason = `end_turn` → **output 잘림 없음 확인**.

### 발견

1. **v1의 극단적 결과(bad-structure 3%)는 프롬프트 불공정 문제였다** — 375px 지시 추가로 55%까지 회복. v1 실험은 "raw JSON이 나쁘다"가 아니라 "프롬프트가 불공정했다"는 요소가 섞여 있었음.

2. **그래도 design-tree가 여전히 우위** — 375px 맞춰도 평균 ~15%p gap. 이건 프롬프트 문제가 아니라 raw JSON의 노이즈 문제가 맞음.

3. **이미지 자체 생성 문제** — raw JSON에는 `imageRef: "abc123"`만 있고 실제 URL이 없어서, AI가 자체적으로 SVG 아이콘이나 placeholder를 만들어 넣음. design-tree는 `[IMAGE]`로 "여기는 placeholder"라고 명시하니까 이 문제가 없음.

4. **all-bad 오히려 하락** (73%→63%) — "375px로 맞춰라 + overflow hidden"이라는 제약이 이미 구조가 엉망인 디자인에서 오히려 레이아웃을 더 꼬이게 만든 것일 수 있음.

### 수정된 결론

v1에서 "design-tree가 raw보다 26%p 높다"고 했는데, **공정한 비교(v2)에서는 ~15%p 차이**. 여전히 design-tree가 우위지만 차이가 절반으로 줄었다. 핵심 원인은:
- 뷰포트 크기 못 맞춤 → 프롬프트로 해결 가능 (v2)
- 이미지 자체 생성 → design-tree의 `[IMAGE]` 마커가 해결
- 노이즈 속 핵심 정보 추출 어려움 → design-tree의 근본 장점

### 데이터

- v1 데이터: `../figma-raw-all--2026-03-27/results.json`
- v2 데이터: `../figma-raw-v2--2026-03-27/results.json`

---

## 참조

- design-tree 데이터: `../experiment-large--2026-03-27/results.json`
- figma-raw 데이터: `../figma-raw-all--2026-03-27/results.json`
- figma-mcp 데이터: `../mcp-comparison--2026-03-27/results.json`
- Issue: github.com/let-sunny/canicode/issues/117
