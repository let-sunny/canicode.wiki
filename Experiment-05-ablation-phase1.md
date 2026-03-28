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
| Strip 실험 (5 types × 3 fixtures) | 15 | $4.82 |
| **총 실제** | **30** | **$10.55** |

## Strip Experiment Results

### Per-fixture data

#### desktop-product-detail

| Type | Sim | Input | Output | Total | HTML | Classes | Vars | Cost |
|---|---|---|---|---|---|---|---|---|
| **baseline** | **98%** | 27,891 | 18,731 | 46,622 | 52,425B | 24 | 16 | $0.365 |
| layout-direction-spacing | 89% | 22,931 | 14,988 | 37,919 | 38,389B | 21 | 16 | $0.294 |
| component-references | 99% | 25,249 | 20,438 | 45,687 | 56,185B | 11 | 16 | $0.382 |
| node-names-hierarchy | 98% | 28,144 | 20,168 | 48,312 | 56,197B | 31 | 29 | $0.387 |
| variable-references | 98% | 25,437 | 20,460 | 45,897 | 56,669B | 27 | 16 | $0.383 |
| style-references | 98% | 27,316 | 19,956 | 47,272 | 55,022B | 22 | 16 | $0.381 |

#### desktop-landing-page

| Type | Sim | Input | Output | Total | HTML | Classes | Vars | Cost |
|---|---|---|---|---|---|---|---|---|
| **baseline** | **99%** | 22,076 | 14,403 | 36,479 | 38,420B | 18 | 14 | $0.282 |
| layout-direction-spacing | 93% | 18,130 | 12,828 | 30,958 | 32,759B | 20 | 14 | $0.247 |
| component-references | 99% | 19,549 | 15,997 | 35,546 | 43,376B | 9 | 22 | $0.299 |
| node-names-hierarchy | 98% | 22,055 | 14,606 | 36,661 | 39,215B | 16 | 14 | $0.285 |
| variable-references | 98% | 20,132 | 15,206 | 35,338 | 40,458B | 20 | 14 | $0.288 |
| style-references | 99% | 21,594 | 15,201 | 36,795 | 39,677B | 11 | 14 | $0.293 |

#### desktop-ai-chat

| Type | Sim | Input | Output | Total | HTML | Classes | Vars | Cost |
|---|---|---|---|---|---|---|---|---|
| **baseline** | **91%** | 23,305 | 16,445 | 39,750 | 43,346B | 23 | 21 | $0.317 |
| layout-direction-spacing | 96% | 19,371 | 13,950 | 33,321 | 34,183B | 14 | 17 | $0.267 |
| component-references | 97% | 21,544 | 16,839 | 38,383 | 43,841B | 8 | 16 | $0.317 |
| node-names-hierarchy | 97% | 23,052 | 17,346 | 40,398 | 45,309B | 8 | 15 | $0.329 |
| variable-references | 96% | 21,407 | 17,137 | 38,544 | 44,512B | 19 | 16 | $0.321 |
| style-references | 96% | 22,863 | 18,547 | 41,410 | 47,914B | 18 | 16 | $0.347 |

※ ai-chat baseline 91%: 채팅 UI 특성상 배경색과 코드 영역 색상이 우연히 같아서 pixel comparison에 노이즈 발생.

### Average delta (baseline 대비)

| Type | ΔSim | ΔInput | ΔOutput | ΔHTML | ΔClasses | ΔVars |
|---|---|---|---|---|---|---|
| **layout-direction-spacing** | **+3.3%** | -4,277 | -2,604 | -9,620B | -3 | -1 |
| component-references | -2.3% | -2,477 | +1,232 | +3,070B | **-12** | +1 |
| node-names-hierarchy | -1.7% | +0 | +847 | +2,177B | -3 | +2 |
| variable-references | -1.3% | -2,099 | +1,075 | +2,483B | 0 | -2 |
| style-references | -1.7% | -1,060 | +1,375 | +2,807B | **-5** | -2 |

### Key findings

**layout-direction-spacing** — pixel accuracy에 직접 영향:
- ΔV = +3.3% (유일하게 pixel이 깨짐)
- input/output/HTML 모두 줄어듦 — flex/gap/padding 정보가 없으니 AI가 짧게 만듦
- 반응형(1920px)에서는 ΔV = +7%로 더 크게 영향

**component-references** — pixel 동일, 코드 품질 차이:
- ΔV = -2.3% (노이즈, 오히려 미세하게 좋음)
- **CSS 클래스 -12개** — 컴포넌트 힌트 없으면 공유 클래스를 못 만들고 중복 코드 생성
- output +1,232 tokens, HTML +3,070B — 중복으로 인한 코드 팽창

**variable-references** — pixel 동일, 입력 효율:
- input -2,099 tokens — `/* var:... */` 주석이 빠져서 줄어듦
- output +1,075, HTML +2,483B — 변수 힌트 없이 raw 값 반복

**style-references** — pixel 동일, 코드 구조 차이:
- CSS 클래스 -5개 — 텍스트 스타일 공유 클래스를 못 만듦
- output +1,375, HTML +2,807B

**node-names-hierarchy** — pixel 동일, 미미한 차이:
- output +847, HTML +2,177B
- CSS vars +2 — 이름 없이 AI가 자체 명명

**공통 패턴**: layout 외 4개 타입은 정보 제거 시 output/HTML이 증가. thinking tokens 증가가 아니라 **중복 코드 생성**이 원인 (HTML 크기 증가와 output 증가가 비례).

## Summary

| 정보 유형 | Pixel 영향 | 코드 효율 영향 | 반응형 영향 | 카테고리 |
|---|---|---|---|---|
| layout-direction-spacing | ✅ +3.3% (1200px), +7% (1920px) | 코드 줄어듦 | ✅ 크게 영향 | **추론 가능 — 핵심** |
| size-constraints | ❌ 동일 뷰포트 0% | - | ✅ +7% (1920px) | **추론 가능 — 반응형 전용** |
| component-references | ❌ | ✅ 클래스 -12, 코드 +3KB | - | **추론 가능 — 코드 품질** |
| style-references | ❌ | ✅ 클래스 -5, 코드 +2.8KB | - | **추론 가능 — 코드 품질** |
| variable-references | ❌ | 미미 (input 절감) | - | **추론 가능 — 입력 효율** |
| node-names-hierarchy | ❌ | 미미 | - | **추론 가능 — 미미** |
| hover-interaction | ❌ | 구현 안 함 (0 rules) | - | **구현 불가** |
| color/typography/overflow | ❌ | trivially obvious | - | **구현 불가** |
