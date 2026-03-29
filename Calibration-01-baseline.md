> 16룰/6카테고리 재구성 후 첫 전면 캘리브레이션
> Date: 2026-03-30 | Fixtures: 10/24 | Applied: 0 | Model: claude-opus-4-6 (Converter), claude-sonnet-4-6 (Critic)

---

# Background

룰 재구성(#154 카테고리 변경, #163 룰 조건 리���, #166 naming fix) 이후 score가 실제 구현 난이도와 맞는지 검증 필요. #182에서 responsive viewport 비교 추가.

# Design

24개 fixture 순차 실행. 각 fixture: Analysis → Converter (HTML 생성 + visual-compare 2회) → Evaluation → Critic → Arbitrator.

# Results (10/24)

## Similarity

| Fixture | Type | Nodes | Sim | Resp | Delta | Tokens |
|---------|------|-------|-----|------|-------|--------|
| desktop-about | desktop | 301 | 96% | 52% | 44%p | 93K |
| desktop-ai-chat | desktop | 177 | 95% | 59% | 36%p | 70K |
| desktop-article | desktop | 122 | 97% | 58% | 39%p | 75K |
| desktop-contact-us | desktop | 154 | 93% | 57% | 36%p | 65K |
| desktop-home-page | desktop | 188 | 95% | 96% | -1%p | 74K |
| desktop-landing-page | desktop | 256 | 97% | 93% | 4%p | 98K |
| mobile-product-detail | mobile | 291 | 84% | 39% | 45%p | 96K |
| desktop-portfolio | desktop | 236 | 96% | 89% | 7%p | 68K |
| mobile-landing-page | mobile | 246 | 93% | 43% | 50%p | 87K |
| desktop-pricing | desktop | 273 | 91% | 92% | -1%p | 77K |

**평균**: 원본 93.7%, responsive 66.8%, delta 26.0%p, tokens 80K

## Responsive 추론 성공/실패

| 결과 | Desktop | Mobile | 비고 |
|------|---------|--------|------|
| 성공 (delta ≤7%p) | 3/8 (38%) | 0/2 | AI가 `width:100%;min-width` 패턴 추론 |
| 실패 (delta >30%p) | 5/8 (62%) | 2/2 | design-tree의 fixed width를 그대로 사용 |

성공 fixture: desktop-home-page, desktop-landing-page, desktop-pricing
실패 fixture: 나머지 전부

**Mobile은 추론 불가** — 375→768px는 1열→2열 레이아웃 변형이라 breakpoint 데이터 없이 재현 불가.

## Score 변경: 0건

모든 proposal이 Critic에 의해 reject. 원인:

| Rejection Rule | 해당 proposals | 설명 |
|---------------|---------------|------|
| Rule 1 (cases 부족) | 대부분 | 첫 캘리브레이션이라 1-2 cases |
| Rule 2 (변경 과도) | minor 룰 | -1 → -5 (400%) 등 |
| Rule 3 (severity change) | 대부분 | severity 변경에 high confidence 필요 |
| Contradictory | responsive-critical | 같은 룰이 성공/실패 혼재 |

## Converter Impact 일관 패턴

| 룰 카테고리 | Converter 평가 | 10개 fixture 일관? |
|------------|---------------|-------------------|
| pixel-critical | 해당 이슈 없음 (모든 fixture) | - |
| responsive-critical | LOW~MEDIUM (fixture 의존) | 비일관 |
| code-quality | LOW | 일관 |
| token-management | LOW (zero pixel impact) | 일관 |
| interaction | LOW (unmeasurable) | 일관 |
| minor | LOW~negligible | 일관 |

# Key Findings

## 1. 원본 similarity는 높다 (avg 93.7%)

design-tree의 CSS-ready 데이터가 AI 구현에 효과적. 대부분 90%+ 달성. Mobile은 font rendering 차이로 약간 낮음 (84-93%).

## 2. Responsive는 AI 추론 능력에 의존

같은 디자인 데이터를 받아도 AI가 `width:100%`를 추론하면 성공 (delta <10%p), 안 하면 실패 (delta >30%p). 이건 **디자인 데이터 품질**이 아니라 **AI 비결정성**의 문제.

서브에이전트에 temperature 제어가 불가하므로 (Agent SDK 미지원), 같은 fixture를 다시 돌리면 결과가 달라질 수 있음.

## 3. Pixel diff로 측정 불가능한 룰들

- **missing-interaction-state**: hover/focus는 static screenshot에 안 나옴. ablation에서 확인: AI는 hover 데이터 없으면 :hover 안 만듦 (0/3).
- **raw-value**: 토큰 관리 문제이지 pixel accuracy 문제 아님. Converter가 항상 LOW.
- **minor 룰** (naming): ablation ΔV < 2%. Converter negligible.

이 룰들의 score는 calibration pipeline으로 검증할 수 없음 — 다른 방법론 필요 (code quality metrics, token count 비교 등).

## 4. Critic의 contradictory evidence 처리가 과보수적

responsive-critical 룰: 3/10 성공, 7/10 실패. "70% 확률로 실패"라는 명확한 시그널인데 Critic은 "모순 = reject"로 처리. ��공/실패 **비율**로 기대 difficulty를 계산하는 방식으로 개선 필요.

# Issues Identified

1. **Critic contradictory evidence 개선** — "모순 = reject" → 비율 기반 difficulty 계산
2. **Pixel diff 한계** — interaction, token-management, minor 룰은 이 파이프라인으로 검증 불가. code metrics (cssClassCount, cssVariableCount) 활용 방안 필요
3. **Mobile responsive** — 375→768px는 레이아웃 변형이라 responsive delta가 항상 높음. mobile fixture의 responsive 비교 의미 재검토 필요
4. **Converter의 자의적 추론** — width:100% 추가는 디자인 데이터에 없는 정보. 이걸 "AI가 잘한 것"으로 볼지 "측정 오염"으로 볼지 정책 결정 필요

# Next Steps

- 나머지 14개 fixture 완료 (Phase 1 마무리)
- Critic contradictory evidence 개선 후 재실행 검토
- Phase 2: discovery evidence 분석 + add-rule
- Phase 3: 전체 재분석 + grade baseline 확보
