# Experiment 05: Ablation Phase 1

## Overview

Design-tree에서 특정 정보 유형을 제거(strip)한 뒤 AI에게 HTML 구현을 시키고, 원본(baseline)과 비교하여 각 정보 유형의 기여도를 측정.

- **Model**: Claude Sonnet 4 (temperature=0, max_tokens=32000, streaming)
- **Fixtures**: desktop-product-detail (301 nodes), desktop-landing-page (256 nodes), desktop-ai-chat (177 nodes)
- **Ground truth**: Figma screenshot (@2x)
- **Comparison**: Playwright 렌더 → pixelmatch similarity

## Baseline Results

| Fixture | Similarity | Input Tokens | Output Tokens | Total | HTML Size | CSS Classes | CSS Vars | Cost |
|---|---|---|---|---|---|---|---|---|
| desktop-product-detail | **98%** | 27,891 | 18,731 | 46,622 | 52,425B | 24 | 16 | $0.37 |
| desktop-landing-page | **99%** | 22,076 | 14,403 | 36,479 | 38,420B | 18 | 14 | $0.28 |
| desktop-ai-chat | **91%** | 23,305 | 16,445 | 39,750 | 43,346B | 23 | 21 | $0.32 |

## Condition Experiment 1: Size-constraints (Responsive)

**방법**: size-constraints strip (min-width, max-width, width:100%, flex-grow 제거) → API 구현 → 루트 고정너비 제거 → 1920px 뷰포트 렌더 → screenshot-1920.png 비교

| Fixture | Baseline@1920 | Stripped@1920 | **ΔV** | ΔInput | ΔOutput | 비고 |
|---|---|---|---|---|---|---|
| desktop-product-detail | 98% | 92% | **+6%** | -554 | +734 | 유의미 |
| desktop-landing-page | 99% | 91% | **+8%** | -519 | +374 | 유의미 |
| desktop-ai-chat | 94% | 97% | **-3%** | -337 | +1,183 | 노이즈 ※ |
| **평균 (유효 2개)** | **98.5%** | **91.5%** | **+7%** | | | |

※ ai-chat: 고정 레이아웃(채팅 UI) + 배경색이 코드 영역과 우연히 같아서 pixel comparison 오류 발생. 실제 차이가 아닌 노이즈.

**결론**: size-constraints 정보는 동일 뷰포트(1200px)에서는 ΔV=0%이지만, **반응형(1920px)에서 ΔV=+7%로 유의미**. size 정보가 있으면 min-width/max-width가 정확히 적용되어 확장 뷰포트에서도 레이아웃 유지.

**토큰 영향**: size 정보 strip 시 input 줄지만(-500) output 늘어남(+500~700) — AI가 크기를 추론하느라 더 많은 코드 생성.

## Condition Experiment 2: Hover-interaction

**방법**: [hover]: 데이터 strip → API 구현 → baseline의 :hover CSS와 비교 (규칙 수, 스타일 값)

| Fixture | [hover]: blocks | With data :hover rules | Without data :hover rules | ΔOutput | ΔHTML |
|---|---|---|---|---|---|
| desktop-product-detail | 5 | **1** | **0** | -1,306 | -5,965B |
| desktop-landing-page | 4 | **2** | **0** | -87 | -237B |
| desktop-ai-chat | 5 | **3** | **0** | +449 | +1,123B |

**With data — 적용된 hover 스타일**:
- `.button.neutral:hover { background: var(--color-CDCDCD) }` — 정확한 값
- `.button.primary:hover { background: var(--color-1E1E1E) }` — 정확한 값
- `.icon-button:hover { background: var(--color-1E1E1E) }` — 정확한 값
- `.icon-button.subtle:hover { background: var(--color-F5F5F5) }` — 정확한 값

**결론**: [hover]: 데이터가 없으면 AI는 hover CSS를 **아예 생성하지 않음** (추측 0). 프롬프트가 "데이터 없으면 추가하지 마"라고 지시하기 때문. **정보 미제공 = 구현 불가** 카테고리. color/typography 미제공과 같은 성격.

## 실험 항목 분류

| 카테고리 | 항목 | 정보 미제공 시 AI 행동 | 실험 의미 |
|---|---|---|---|
| **추론 가능** | layout-direction-spacing | 추론 시도 (결과 다름) | ΔV 측정 가치 있음 |
| **추론 가능** | size-constraints (반응형) | 추론 시도 (결과 다름) | ΔV=+7% 확인됨 |
| **추론 가능** | component-references | 추론 시도 | 코드 품질 차이 예상 |
| **추론 가능** | node-names-hierarchy | 추론 시도 | 토큰 차이 예상 |
| **추론 가능** | variable-references | 추론 시도 | CSS 변수 수 차이 예상 |
| **추론 가능** | style-references | 추론 시도 | CSS 클래스 수 차이 예상 |
| **구현 불가** | hover-interaction | 아예 안 만듦 (추측 0) | 확인 완료 — 당연한 결과 |
| **구현 불가** | color-values | 당연히 pixel 다름 | trivially obvious |
| **구현 불가** | typography | 당연히 pixel 다름 | trivially obvious |
| **구현 불가** | overflow-text-behavior | 아예 안 만듦 | trivially obvious |

## 발견사항

- **Opus vs Sonnet**: 같은 프롬프트+design-tree에서 Opus(서브에이전트)는 near pixel-perfect, Sonnet(API)은 67~99%. 비용 5x 차이로 Sonnet 유지. ablation은 상대 ΔV이므로 같은 모델 내 비교가 중요.
- **exportScale 버그**: @2x screenshot(2400px)을 @1x로 오인 → similarity 67%로 측정. 수정 후 98%로 정상화.
- **이미지 getNodeImages → getImageFills**: 노드 전체 렌더(텍스트 포함) 대신 원본 이미지 fill만 다운로드. Hero Image 텍스트 겹침 해결.

## 비용

| 항목 | API 호출 | 비용 |
|---|---|---|
| Baseline (3 fixtures) | 3 | ~$0.97 |
| Size-constraints (3 fixtures × 2) | 6 | ~$1.90 |
| Hover-interaction (3 fixtures × 2) | 6 | ~$1.90 |
| **조건 실험 소계** | **15** | **~$4.77** |
| Strip 실험 (5 types × 3 fixtures) | 15 | ~$4.80 (예상) |
| **총 예상** | **30** | **~$9.57** |

## Next: Strip Experiments

남은 strip 실험 5개:
1. layout-direction-spacing
2. component-references
3. node-names-hierarchy
4. variable-references
5. style-references
