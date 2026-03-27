# 실험 01: Ablation Pilot — Thinking Tokens는 시그널인가?

> canicode 프로젝트 | OAT Sensitivity Analysis Pilot
> 날짜: 2026-03-26 | 비용: ~$5 | Model: claude-sonnet-4-6

---

## 배경

canicode는 29개 룰로 Figma 디자인을 분석하는데, 룰 점수의 캘리브레이션은 pixel diff(visual-compare)에만 의존하고 있었다. component/behavior 룰은 pixel로 검증이 안 되는 구조적 한계가 있었다.

**아이디어**: 룰 관련 정보를 design tree에서 제거(ablation)하고, AI가 구현할 때 "얼마나 더 고민하는지"(thinking tokens delta)를 측정하면 각 룰의 실제 중요도를 알 수 있지 않을까?

이건 [OAT (One-at-a-Time) Sensitivity Analysis](https://en.wikipedia.org/wiki/Sensitivity_analysis) — 1973년 Daniel이 제안한 확립된 방법론과 동일한 접근이다.

---

## 실험 설계

**3개 룰 × 2 rep = 8회 converter 실행**

| 룰 | 카테고리 | 제거할 정보 | 역할 |
|---|---|---|---|
| `no-auto-layout` | structure | flex-direction, gap, align-items 등 | positive control |
| `missing-component` | component | `[component: ...]` annotation | 검증 대상 (blind spot) |
| `default-name` | naming | 이름 → "Frame 1", "Group 2" | negative control |

Fixture: Material3 Time Picker (50-100 nodes)

---

## 시행착오

1. **ANTHROPIC_API_KEY 미설정** → `.env`에 추가
2. **thinking=0** → API에 `thinking_tokens` 필드가 없음. `response.content`에서 `type: "thinking"` 블록 텍스트 길이로 측정하도록 수정
3. **output=16,000 (max_tokens 도달)** → HTML 잘려서 similarity 의미 없음. 64K로 상향
4. **Streaming 필요** → 64K는 10분 넘을 수 있어서 `client.messages.stream()` 전환
5. **비용 추정 오류** → $1 미만 예상했으나 실제 $3+ 소요

---

## 결과

### Baseline (전체 design tree로 구현)

| | Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|---|
| | <img src="images/01-pilot/baseline-figma.png" width="250" /> | <img src="images/01-pilot/baseline-code.png" width="250" /> | <img src="images/01-pilot/baseline-diff.png" width="250" /> |
| similarity | — | 99% (rep-1), 98% (rep-2) | — |

### 수치 데이터

| 조건 | thinking avg | output avg | ΔT | ΔO | ΔV |
|---|---|---|---|---|---|
| **baseline** | 488 | 29,682 | — | — | — |
| no-auto-layout | 471 | 27,099 | -17 | -2,583 (-9%) | -0.5% |
| missing-component | 184 | **39,159** | -304 | **+9,477 (+32%)** | -0.5% |
| default-name | 32 | **39,394** | -456 | **+9,712 (+33%)** | -0.5% |

---

## 가설 검증

| 가설 | 결과 |
|---|---|
| "정보 없으면 AI가 더 고민한다" (ΔT↑) | **기각** — 오히려 감소 |
| "정보 없으면 결과가 나빠진다" (ΔV↓) | **미확인** — 전부 -0.5% |
| "정보 없으면 코드가 비효율적이다" (ΔO↑) | **확인** — component +32%, naming +33% |
| "naming은 영향 없다" (negative control) | **기각** — output +33% |

---

## 핵심 발견

1. **ΔT (thinking delta)는 noise** — baseline에서부터 609 vs 367로 40% 편차
2. **ΔO (output token delta)가 강한 시그널** — component/naming 각 +30%+
3. **Naming이 예상외로 중요** — AI에게 이름은 "의도 설명" 역할

---

## 이 실험의 한계 (다음 실험에서 뒤집힘)

이 pilot의 결론 중 상당수가 실험 02(대형 fixture)에서 뒤집어졌다:
- ΔT가 noise라고 했지만 → **대형에서는 structure에서 44배 증가로 유효**
- ΔV가 무용하다고 했지만 → **대형에서는 -10%로 가장 안정적 시그널**
- ΔO가 유일한 시그널이라고 했지만 → **대형에서는 개별 bad에서 미미**

원인: **pilot fixture(Time Picker)가 특수 UI**라서 결과가 왜곡됨.

**교훈: pilot fixture는 실제 타겟 사용 시나리오를 대표하는 것으로 선택해야 한다.**

---

## 참조한 방법론

| 방법론 | 원 논문 |
|---|---|
| OAT Sensitivity Analysis | Daniel (1973). *One-at-a-Time Plans*. JASA. |
| Ablation Study | Newell (1975). AI에 최초 적용 |
| Morris Method | Morris (1991). *Factorial Sampling Plans*. Technometrics. |
| Shapley Values | Shapley (1953). *A Value for n-Person Games*. Princeton. |
| SHAP | Lundberg & Lee (2017). NeurIPS. |
