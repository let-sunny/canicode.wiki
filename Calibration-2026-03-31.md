# Calibration 2026-03-31 — size-constraints responsive strip 첫 실행

## 1. 개요

| 항목 | 내용 |
|------|------|
| 날짜 | 2026-03-31 |
| 대상 디자인 시스템 | Simple Design System (Community) |
| 완료 fixture | 6/24 (desktop-about, mobile-about, desktop-ai-chat, mobile-ai-chat(skipped), desktop-article, mobile-article) |
| 목적 | [#181](https://github.com/let-sunny/canicode/issues/181) — rule score 캘리브레이션 |
| 선행 작업 | [#205](https://github.com/let-sunny/canicode/issues/205) size-constraints strip responsive visual-compare 구현 |
| 파이프라인 | Analysis → Converter (baseline + 6 strip ablation) → Evaluation → Critic → Arbitrator |

이번 캘리브레이션은 #205에서 size-constraints strip에 반응형 비교 기능을 추가한 후 첫 전체 실행이다. 기존 캘리브레이션(Calibration-01)에서는 size-constraints의 반응형 영향을 측정할 수 없었으나, 이번부터 desktop fixture는 1920px, mobile fixture는 768px에서 반응형 비교가 자동으로 수행된다.

---

## 2. 점수 변경 결과

| Rule | Before | After | 변경 | 적용 fixture | 근거 |
|------|--------|-------|------|-------------|------|
| **missing-size-constraint** | -5 | **-8** | +3 (60%) | mobile-about | 45pp pixel delta (strip ablation) |
| **raw-value** | -3 | **-4** | +1 (33%) | mobile-about | 2개 fixture 연속 8-9% token reduction |
| missing-interaction-state | -5 | -5 | 변경 없음 | - | 5회 연속 reject (methodology bias) |
| non-semantic-name | -4 | -4 | 변경 없음 | - | #200 인터뷰 근거 유지 |
| fixed-size-in-auto-layout | -6 | -6 | 변경 없음 | - | strip evidence 2:2:1 mixed |

- 두 변경 모두 mobile-about (2번째 fixture)에서 Arbitrator가 적용
- 이후 4개 fixture에서 추가 변경 없이 수렴

---

## 3. Fixture별 결과 요약

| Fixture | Nodes | Grade | Similarity | Responsive | Resp Delta | Proposals | Applied | Converter Tokens |
|---------|-------|-------|-----------|------------|------------|-----------|---------|-----------------|
| desktop-about | 301 | D (52%) | 78% | 50% | 28pp | 5 | 0 | 144,732 |
| mobile-about | 291 | D (52%) | 94% | 41% | 53pp | 5 | 2 revised | 114,976 |
| desktop-ai-chat | 177 | D (53%) | 95% | 59% | 36pp | 5 | 0 | 117,219 |
| mobile-ai-chat | 167 | D (55%) | 85% | 94% | -9pp | Skipped | - | 117,942 |
| desktop-article | 122 | D (53%) | 94% | 57% | 37pp | 5 | 0 | 104,820 |
| mobile-article | 112 | D (61%) | 97% | 97% | 0pp | 6 | 0 | 107,229 |

**참고**: mobile-ai-chat은 배경색과 컨텐츠색이 동일하여 responsive 비교 의미 없음 → debate 스킵

**관찰 포인트**:
- desktop-about만 78%로 유독 낮음 — slot placeholder 배경색(#CFF7D3, #EBFFEE)과 opacity:0.8 문제
- mobile fixture가 desktop보다 baseline similarity가 높음 (mobile 평균 92% vs desktop 평균 89%)
- responsive similarity는 mobile이 더 낮음 (fixed 375px root width 때문)
- mobile-article이 97%/97%로 최고 — width:100% root + 단순 수직 스택

---

## 4. Strip Ablation 상세 결과

### 4.1 layout-direction-spacing

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 58% | 20 | 50% | 47% | 3 | 15,427 | 11,559 | 3,868 | 25.1% | 32,187 | 29,566 | 2,621 | 19→19 | 15→15 | hard |
| mobile-about | 94% | 58% | 36 | - | - | - | 14,059 | 10,568 | 3,491 | 24.8% | 30,888 | 23,158 | 7,730 | 17→7 | 12→12 | failed |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 10,533 | 2,895 | 21.6% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 81% | 4 | - | - | - | 11,096 | 8,923 | 2,173 | 19.6% | 32,322 | 24,695 | 7,627 | 11→0 | 16→11 | easy |
| desktop-article | 94% | 62% | 32 | - | - | - | 8,745 | 6,612 | 2,133 | 24.4% | 23,555 | 15,664 | 7,891 | 11→0 | 9→0 | failed |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 5,696 | 1,816 | 24.2% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **평균** | **90.5%** | **75.0%** | **15.5** | - | - | - | **11,711** | **8,982** | **2,729** | **23.3%** | **29,139** | **24,828** | **4,312** | - | - | - |

### 4.2 size-constraints

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | 50% | 50% | 0 | 15,427 | 15,002 | 425 | 2.8% | 32,187 | 31,938 | 249 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 49% | 45 | 41% | 71% | -30 | 14,059 | 13,650 | 409 | 2.9% | 30,888 | 27,572 | 3,316 | 17→8 | 12→12 | easy |
| desktop-ai-chat | 95% | 86% | 9 | 59% | 83% | -24 | 13,428 | 13,240 | 188 | 1.4% | 35,615 | 34,350 | 1,265 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | 94% | 95% | -1 | 11,096 | 10,967 | 129 | 1.2% | 32,322 | 28,192 | 4,130 | 11→0 | 16→11 | easy |
| desktop-article | 94% | 28% | 66 | 57% | 27% | 30 | 8,745 | 8,619 | 126 | 1.4% | 23,555 | 19,626 | 3,929 | 11→0 | 9→0 | hard |
| mobile-article | 97% | 41% | 56 | 97% | 44% | 53 | 7,512 | 7,395 | 117 | 1.6% | 20,269 | 19,379 | 890 | 25→25 | 15→10 | failed |
| **평균** | **90.5%** | **61.2%** | **29.3** | **66.3%** | **61.7%** | **4.7** | **11,711** | **11,479** | **232** | **1.9%** | **29,139** | **26,843** | **2,297** | - | - | - |

### 4.3 component-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 12,873 | 2,554 | 16.6% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | moderate |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 11,821 | 2,238 | 15.9% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 11,926 | 1,502 | 11.2% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | moderate |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 9,974 | 1,122 | 10.1% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | moderate |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 7,557 | 1,188 | 13.6% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | moderate |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 6,641 | 871 | 11.6% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | moderate |
| **평균** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **10,132** | **1,579** | **13.2%** | **29,139** | **29,139** | **0** | - | - | - |

### 4.4 node-names-hierarchy

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 15,065 | 362 | 2.3% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 13,710 | 349 | 2.5% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 12,988 | 440 | 3.3% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,682 | 414 | 3.7% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,620 | 125 | 1.4% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | easy |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,402 | 110 | 1.5% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **평균** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **11,411** | **300** | **2.5%** | **29,139** | **29,139** | **0** | - | - | - |

### 4.5 variable-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 13,996 | 1,431 | 9.3% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | moderate |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 12,893 | 1,166 | 8.3% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 12,435 | 993 | 7.4% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | moderate |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,517 | 579 | 5.2% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,042 | 703 | 8.0% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | moderate |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,029 | 483 | 6.4% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | moderate |
| **평균** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **10,819** | **893** | **7.4%** | **29,139** | **29,139** | **0** | - | - | - |

### 4.6 style-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 14,969 | 458 | 3.0% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 13,707 | 352 | 2.5% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 13,064 | 364 | 2.7% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,900 | 196 | 1.8% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,473 | 272 | 3.1% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | easy |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,345 | 167 | 2.2% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **평균** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **11,410** | **302** | **2.6%** | **29,139** | **29,139** | **0** | - | - | - |

### 4.7 Strip Type 종합 요약

| Strip Type | Avg Delta px | Avg Delta Resp | Avg Token % | 해석 |
|-----------|-------------|---------------|-------------|------|
| **layout-direction-spacing** | **15.5pp** | 3pp (1건) | **23.3%** | 가장 큰 pixel/token 영향. flex 방향, gap, padding 정보가 레이아웃 재현의 핵심. no-auto-layout(-10) 점수 정당화. |
| **size-constraints** | **29.3pp** | 4.7pp (4건 평균) | 1.9% | pixel delta 최대이나 방향이 양면적. 일부 fixture에서 제거 시 반응형 개선. 토큰 영향은 미미. |
| **component-references** | 0.2pp | - | **13.2%** | pixel 영향 거의 없으나 토큰 절약 효과 큼. 코드 조직화/유지보수 가치. |
| **variable-references** | 0.2pp | - | **7.4%** | pixel 영향 없음. 토큰 관리 가치가 주된 존재 이유 (CSS variable 생성에 기여). |
| **node-names-hierarchy** | 0.2pp | - | 2.5% | 모든 측면에서 영향 미미. 의미 있는 클래스 이름 생성에만 기여. |
| **style-references** | 0.2pp | - | 2.6% | node-names와 유사하게 영향 미미. 디자인 토큰 시스템과의 연결 역할. |

**핵심 발견**: layout-direction-spacing과 size-constraints가 pixel accuracy의 거의 전부를 차지. 나머지 4개 strip type은 pixel에 영향 없이 토큰 효율성만 담당.

---

## 5. size-constraints 심층 분석

size-constraints strip은 이번 캘리브레이션에서 가장 흥미로운 결과를 보여주었다. 6개 fixture의 반응형 delta 방향이 3가지로 갈렸다.

### 5.1 반응형 Delta 분류

| 분류 | Fixture | Pixel Delta | Resp Delta | 방향 |
|------|---------|-------------|------------|------|
| **HURT** | desktop-article | 66pp | **+30pp** | 제거 시 반응형 악화 |
| **HURT** | mobile-article | 56pp | **+53pp** | 제거 시 반응형 악화 |
| **IMPROVED** | mobile-about | 45pp | **-30pp** | 제거 시 반응형 개선 |
| **IMPROVED** | desktop-ai-chat | 9pp | **-24pp** | 제거 시 반응형 개선 |
| **NEUTRAL** | desktop-about | 0pp | **0pp** | 영향 없음 |
| **NEUTRAL** | mobile-ai-chat | 0pp | **-1pp** | 영향 없음 |

### 5.2 HURT 케이스 분석 (제거 시 악화)

**desktop-article** (+30pp resp, 66pp pixel):
- Section 이미지 높이(400px)와 Panel Image 높이(350px)가 고정값으로 지정되어 있음
- size-constraints를 제거하면 이미지가 자연 크기로 렌더링 → 레이아웃 붕괴
- 1920px 확대 뷰포트에서 이미지 비율 유지 불가 → 반응형 품질 급락

**mobile-article** (+53pp resp, 56pp pixel):
- 동일한 이미지 높이 의존 패턴
- 768px 뷰포트에서 이미지 높이 정보 없이는 aspect ratio 추론 불가
- CSS class와 CSS variable 수가 25→25, 15→10으로 변화 — variable 일부 소실

### 5.3 IMPROVED 케이스 분석 (제거 시 개선)

**mobile-about** (-30pp resp, 45pp pixel):
- Root container가 375px 고정 width → 768px에서 컨텐츠가 가운데 좁게 렌더링
- size-constraints 제거 시 root width 제약 해제 → 자연스럽게 768px 전체 너비로 확장
- 41% → 71%로 반응형 크게 개선 (단, design viewport 94% → 49%로 pixel은 크게 악화)

**desktop-ai-chat** (-24pp resp, 9pp pixel):
- Root component 1200px 고정 width → 1920px에서 확장 안 됨
- 제거 시 min-width/max-width 제약 해제 → 자연스럽게 확장
- 59% → 83%로 반응형 개선

### 5.4 NEUTRAL 케이스

**desktop-about** (0pp/0pp): size constraint 정보량 자체가 적음 (token delta 425 = 2.8%)
**mobile-ai-chat** (0pp/-1pp): 대부분 width:100% + flex-grow 패턴이라 고정값 의존도 낮음

### 5.5 결론: size constraint 정보의 양면성

size constraint 정보는 **종류에 따라 도움이 되기도, 방해가 되기도** 한다:

- **도움이 되는 경우**: 이미지/패널의 고정 높이, 컨텐츠 영역의 비율 — 이 정보가 없으면 레이아웃 붕괴
- **방해가 되는 경우**: root container의 고정 width — 반응형 확장을 물리적으로 차단
- **무관한 경우**: 이미 flex-grow/width:100%로 유동적인 노드 — 고정값이 있어도 무시됨

이 양면성 때문에 missing-size-constraint 룰의 점수를 단순히 올리거나 내리기 어렵다. -8로 조정된 현재 점수는 "이미지 높이 같은 핵심 constraint 누락"의 위험도를 반영하면서도, 모든 size constraint가 동등하게 중요하지 않다는 점을 인정한 타협점이다.

---

## 6. Debate 상세 기록

### 6.1 desktop-about (1번째 fixture)

| Rule | 제안 | Critic | Confidence | Arbitrator | 최종 |
|------|------|--------|------------|------------|------|
| non-semantic-name | -4→-2 + severity 변경 | REJECT | medium | rejected | -4 유지 |
| missing-interaction-state | -5→-2 (60% 감소) | REJECT | medium | rejected | -5 유지 |
| missing-size-constraint | -5→-10 | REJECT | high | rejected | -5 유지 |
| fixed-size-in-auto-layout | -6→-10 | REJECT | high | rejected | -6 유지 |
| raw-value | -3→-5 → **-4로 수정** | REVISE | low | **hold** | -3 유지 (보류) |

**핵심 논점**:
- missing-size-constraint: strip ablation이 0pp delta → "28pp baseline responsive delta는 size constraint 탓이 아니라 misattribution"
- raw-value: 9.28% token reduction으로 moderate 시그널이 있지만, 1개 fixture로는 자신감 부족 → hold
- 첫 fixture이므로 모든 제안이 "Only 1 fixture" (Rule 1)에 걸림

### 6.2 mobile-about (2번째 fixture) — 점수 변경 발생

| Rule | 제안 | Critic | Confidence | Arbitrator | 최종 |
|------|------|--------|------------|------------|------|
| non-semantic-name | severity 변경 | REJECT | medium | rejected | -4 유지 |
| missing-interaction-state | -5→-2 (60% 감소) | REJECT | medium | rejected | -5 유지 |
| **missing-size-constraint** | -5→-8 | **REVISE (-8)** | medium | **revised** | **-5→-8** |
| **raw-value** | -3→-5 → -4 수정 | **REVISE (-4)** | medium | **revised** | **-3→-4** |
| fixed-size-in-auto-layout | -6→-10 (67% 증가) | REJECT | medium | rejected | -6 유지 |

**핵심 논점**:
- missing-size-constraint: **45pp pixel delta** (strip ablation)가 결정적 증거. 단, responsive delta는 -30pp (개선)이라 모순적 신호 → -10이 아닌 -8로 보수적 조정
- raw-value: 2개 fixture 연속 8-9% token reduction → 일관된 moderate 신호 → -4 적용
- fixed-size-in-auto-layout: 67% 변경이 Rule 2 (medium confidence 50% 제한) 위반

### 6.3 desktop-ai-chat (3번째 fixture)

| Rule | 제안 | Critic | Confidence | Arbitrator | 최종 |
|------|------|--------|------------|------------|------|
| missing-interaction-state | -5→-2 | REJECT | **high** | rejected | -5 유지 |
| non-semantic-name | severity 변경 | REJECT | medium | rejected | -4 유지 |
| fixed-size-in-auto-layout | -6→-11 | REJECT | **high** | rejected | -6 유지 |
| missing-size-constraint | -8→추가 증가 | REJECT | **high** | rejected | -8 유지 |
| raw-value | -4→severity 변경 | REJECT → hold | medium | **hold** | -4 유지 |

**핵심 논점**:
- missing-interaction-state: 3번째 fixture에서 high confidence reject 등장 — "methodology가 구조적으로 interaction을 측정할 수 없다"는 확신
- fixed-size-in-auto-layout: strip이 -24pp responsive (개선) → "3개 fixture 연속 제거 시 neutral 또는 개선"
- missing-size-constraint: 방금 -8로 변경 → 추가 변경에 validation 필요

### 6.4 desktop-article (4번째 fixture)

| Rule | 제안 | Critic | Confidence | Arbitrator | 최종 |
|------|------|--------|------------|------------|------|
| missing-interaction-state | -5→-2 | REJECT | high | rejected | -5 유지 |
| non-semantic-name | -4→-2 | REJECT | medium | rejected | -4 유지 |
| fixed-size-in-auto-layout | -6→-11 | REJECT | medium | rejected | -6 유지 |
| missing-size-constraint | 추가 증가 | REJECT | medium | rejected | -8 유지 |
| raw-value | severity 변경 | REVISE (-4, 변경 없음) | low | rejected | -4 유지 |

**핵심 논점**:
- fixed-size-in-auto-layout: 첫 번째 positive strip responsive delta (+30pp) 등장 — 이제 데이터가 3 neutral/improved : 1 hurt
- missing-size-constraint: 66pp pixel delta (failed)와 +30pp responsive가 있지만, "Score just changed, needs validation"과 "strip 3:1 against" 적용
- Critic가 raw-value를 -4로 "REVISE"했지만 이미 -4이므로 실질적 변경 없음

### 6.5 mobile-article (5번째 fixture)

| Rule | 제안 | Critic | Confidence | Arbitrator | 최종 |
|------|------|--------|------------|------------|------|
| missing-size-constraint (overscored) | -8→-2 (75% 감소) | REJECT | medium | rejected | -8 유지 |
| missing-interaction-state | disable 제안 | REJECT | high | rejected | -5 유지 |
| non-semantic-name | severity 변경 | REJECT | medium | rejected | -4 유지 |
| fixed-size-in-auto-layout | -6→-11 | REJECT | medium | **hold** | -6 유지 |
| missing-size-constraint (underscored) | 추가 증가 | REJECT | medium | rejected | -8 유지 |
| raw-value | severity 변경 | REJECT | medium | rejected | -4 유지 |

**핵심 논점**:
- 6개 제안 중 0개 적용 — 완전 수렴 상태
- missing-size-constraint가 overscored(-8→-2)와 underscored(추가 증가) **양방향으로** 동시 제안됨 → 양면성의 증거
- fixed-size-in-auto-layout: strip evidence가 2:2:1 mixed (HURT 2, IMPROVED 2, NEUTRAL 1) → hold로 추가 데이터 대기
- missing-interaction-state: 5번째 연속 reject, "DISABLE especially dangerous"라는 극단적 제안까지 등장 후 기각

---

## 7. 반복 Reject 패턴 분석

5개 fixture의 debate를 통해 반복적으로 제안되고 reject되는 패턴이 명확히 드러났다.

### 7.1 missing-interaction-state (-5): 5회 연속 reject

**제안 이력**: -5→-2 (1회), -5→-2 (2회), -5→-2 (3회), -5→-2 (4회), disable (5회)

**reject 이유**: **방법론 편향(methodology bias)**
- 캘리브레이션 파이프라인은 정적 스크린샷 비교 방식
- 인터랙션 상태(hover, focus, active)는 정적 스크린샷에 절대 나타나지 않음
- 따라서 "easy"라는 측정 결과 자체가 structural artifact
- [#200](https://github.com/let-sunny/canicode/issues/200) AI 구현 인터뷰에서 -5로 설정한 근거가 더 유효
- Critic이 3번째 fixture부터 high confidence로 "methodology structurally incapable" 선언

**결론**: 이 룰은 캘리브레이션 파이프라인의 측정 범위 밖. 인터뷰 기반 점수를 신뢰해야 함.

### 7.2 non-semantic-name (-4): 5회 연속 reject

**제안 이력**: severity 변경 + 점수 하향 (매회 반복)

**reject 이유**:
- [#200](https://github.com/let-sunny/canicode/issues/200) 인터뷰에서 의도적으로 upgrade → 캘리브레이션이 이를 override하려면 high confidence 필요 (Rule 3)
- strip ablation node-names-hierarchy가 0pp pixel, 2.5% token (easy) → 과소평가 시그널
- 그러나 네이밍의 가치는 pixel accuracy가 아닌 코드 유지보수성/가독성 → 방법론이 측정 불가
- Critic은 일관되게 medium confidence — high로 올라가지 못함

**결론**: 네이밍 가치는 pixel 비교로 측정할 수 없는 영역. 인터뷰 기반 점수 유지.

### 7.3 fixed-size-in-auto-layout (-6): strip evidence 2:2:1 mixed

**제안 이력**: -6→-10 (1회), -6→-10 (2회), -6→-11 (3-5회)

**reject 이유**:
- Strip responsive delta가 fixture마다 방향이 다름:
  - HURT: desktop-article +30pp, mobile-article +53pp
  - IMPROVED: mobile-about -30pp, desktop-ai-chat -24pp
  - NEUTRAL: desktop-about 0pp
- 2:2:1로 mixed → 방향성이 정해지지 않음
- 다른 디자인 시스템 fixture가 있어야 패턴을 확인 가능
- 5번째 fixture에서 hold로 전환 — 데이터 축적 대기

**결론**: 현재 데이터로는 판단 불가. 다른 디자인 시스템 데이터 필요.

### 7.4 missing-size-constraint (-8): 방금 변경됨

**제안 이력**: -5→-10 (1회 reject), -5→-8 (2회 **적용**), 추가 증가 (3-5회 reject)

**reject 이유** (3번째 이후):
- 2번째 fixture에서 -5→-8로 변경된 직후
- 추가 변경에는 validation 기간 필요 (Rule 2)
- Strip evidence가 양방향 — HURT 2건 vs IMPROVED 2건 vs NEUTRAL 2건
- 5번째 fixture에서는 overscored(-8→-2)와 underscored(추가 증가)가 동시 제안 → 양면성 증명

**결론**: -8이 현재 데이터의 합리적 타협점. 추가 조정은 다른 디자인 시스템 데이터 후.

### 7.5 raw-value (-4): moderate range에서 validated

**제안 이력**: -3→-5 → -4로 수정 (1회 hold), -3→-4 (2회 **적용**), severity 변경 (3-5회 reject)

**reject 이유** (3번째 이후):
- -4가 moderate range에 안착 → 현재 점수가 strip evidence와 일치
- 추가 severity 변경(risk→missing-info)에는 high confidence 필요
- 6개 fixture 평균 7.4% token reduction = moderate → -4가 정확

**결론**: 수렴 완료. 현재 점수가 데이터와 일치.

---

## 8. 결론 및 다음 단계

### 8.1 수렴 상태

- **4회 연속 변경 없음**: mobile-about 이후 4개 fixture에서 추가 점수 변경 0건
- **단일 디자인 시스템 내에서 점수가 수렴**: Simple Design System의 패턴이 일관적
- 두 변경(missing-size-constraint -5→-8, raw-value -3→-4)은 strip ablation의 객관적 데이터에 기반

### 8.2 size-constraints responsive 기능 (#205) 평가

- 6개 fixture 중 4개에서 반응형 delta 측정 성공
- **양면적 결과 발견**: 고정 높이 제거 = 악화, 고정 root width 제거 = 개선
- 이 기능이 없었다면 missing-size-constraint의 반응형 영향을 과소평가했을 것

### 8.3 다음 단계

1. **다른 디자인 시스템 fixture 확보**: Simple Design System 내에서는 수렴 → 새로운 디자인 패턴이 있는 fixture 필요
2. **fixed-size-in-auto-layout 데이터 축적**: 2:2:1 mixed → 다른 디자인 시스템에서 방향성 확인 필요
3. **ai-chat fixture 스크린샷 재캡처**: mobile-ai-chat은 배경색/컨텐츠색 동일 문제로 responsive 비교가 무의미 → 스크린샷 개선 필요
4. **나머지 18개 fixture 실행**: 24개 중 6개만 완료. 같은 디자인 시스템이므로 큰 변동은 없을 것으로 예상되나, article/chat 외 다른 페이지 유형(dashboard, settings 등)에서 새로운 패턴 가능

### 8.4 관련 이슈

- [#181](https://github.com/let-sunny/canicode/issues/181) — 캘리브레이션 마스터 이슈
- [#205](https://github.com/let-sunny/canicode/issues/205) — size-constraints responsive strip 구현
- [#200](https://github.com/let-sunny/canicode/issues/200) — AI 구현 인터뷰 기반 점수 조정
- [#208](https://github.com/let-sunny/canicode/issues/208) — strip ablation 메트릭 강화
