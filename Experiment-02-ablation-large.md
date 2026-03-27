# 실험 02: 대규모 Ablation — Pilot의 결론이 뒤집히다

> canicode 프로젝트 | OAT Sensitivity Analysis, Large Fixtures
> 날짜: 2026-03-27 | 비용: ~$10 | Model: claude-sonnet-4-6

---

## 질문

Pilot(50-100 nodes)에서 나온 결론이 **대형 fixture(270+ nodes)**에서도 맞는가?

**결론부터: 다 틀렸다.**

---

## 실험 설계

Figma의 공식 Simple Design System(Community)에서 하나의 페이지를 "good"으로 설정하고, 복제해서 카테고리별로 하나씩 망가뜨렸다.

| Fixture | Nodes | Components | 뭘 망가뜨렸나 |
|---|---|---|---|
| good | 291 | 39 | 없음 |
| bad-structure | 270 | 31 | auto-layout 제거 |
| bad-token | 273 | 35 | 색상/폰트 스타일 detach |
| bad-component | 273 | 16 | instance 전부 detach |
| bad-naming | 273 | 35 | 이름 "Frame 1" 등으로 |
| bad-behavior | 273 | 35 | truncation/overflow 제거 |
| all-bad | 270 | 1 | 전부 |

---

## 결과

### Good (기준선) — 94% similarity

| Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|
| <img src="images/02-ablation-large/good-figma.png" width="250" /> | <img src="images/02-ablation-large/good-code.png" width="250" /> | <img src="images/02-ablation-large/good-diff.png" width="250" /> |

### Bad-structure — 84% similarity (ΔV = -10%)

auto-layout을 제거하니 레이아웃이 무너졌다.

| Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|
| <img src="images/02-ablation-large/bad-structure-figma.png" width="250" /> | <img src="images/02-ablation-large/bad-structure-code.png" width="250" /> | <img src="images/02-ablation-large/bad-structure-diff.png" width="250" /> |

### Bad-token — 90% similarity (ΔV = -4%)

색상/폰트가 달라져서 pixel 차이 발생.

| Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|
| <img src="images/02-ablation-large/bad-token-figma.png" width="250" /> | <img src="images/02-ablation-large/bad-token-code.png" width="250" /> | <img src="images/02-ablation-large/bad-token-diff.png" width="250" /> |

### Bad-component — 91% similarity (ΔV = -3%)

| Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|
| <img src="images/02-ablation-large/bad-component-figma.png" width="250" /> | <img src="images/02-ablation-large/bad-component-code.png" width="250" /> | <img src="images/02-ablation-large/bad-component-diff.png" width="250" /> |

### All-bad — 84% similarity (ΔV = -10%)

모든 정보를 망가뜨린 최악의 경우.

| Figma 원본 | AI 생성 코드 | Pixel diff |
|---|---|---|
| <img src="images/02-ablation-large/all-bad-figma.png" width="250" /> | <img src="images/02-ablation-large/all-bad-code.png" width="250" /> | <img src="images/02-ablation-large/all-bad-diff.png" width="250" /> |

---

## 전체 데이터

| Fixture | thinking | output | ΔT | ΔO% | similarity | ΔV |
|---|---|---|---|---|---|---|
| **good** | 24 | 17,397 | — | — | **94%** | — |
| bad-structure | **1,068** | 17,245 | **+1,044** | -1% | **84%** | **-10%** |
| bad-token | 24 | 16,430 | 0 | -6% | **90%** | **-4%** |
| bad-component | 22 | 16,837 | -2 | -3% | **91%** | **-3%** |
| bad-naming | 24 | 16,443 | 0 | -5% | **94%** | **0%** |
| bad-behavior | 24 | 16,704 | 0 | -4% | **94%** | **0%** |
| **all-bad** | **372** | **22,416** | **+348** | **+29%** | **84%** | **-10%** |

---

## Pilot 결론이 뒤집힌 것들

### 1. "ΔT는 죽었다" → 대형에서는 살아났다

| | Pilot (50-100 nodes) | Large (270+ nodes) |
|---|---|---|
| ΔT | noise (CV 40%+) | **structure에서 +1,044 (44배)** |

소형에서는 AI가 대충 추론 가능. 270개 노드의 레이아웃을 정보 없이 잡는 건 진짜 어렵다.

### 2. "ΔV는 무용하다" → 가장 안정적인 시그널

| | Pilot | Large |
|---|---|---|
| ΔV | 전부 -0.5% | **structure -10%, token -4%, component -3%** |

### 3. "ΔO가 유일한 시그널" → 개별 bad에서 미미

| | Pilot | Large |
|---|---|---|
| ΔO | component +32%, naming +33% | 개별 -1~-6%, **all-bad만 +29%** |

Pilot의 +32%는 Time Picker의 숫자 반복 때문. 일반 페이지에서는 재현 안 됨.

---

## 새로운 발견

### "부분 정보가 가장 어렵다"

| Fixture | thinking | 상태 |
|---|---|---|
| good | 24 | 모든 정보 있음 → 바로 생성 |
| bad-structure | **1,068** | 레이아웃만 없고 나머지 있음 → **추론 부담 최대** |
| all-bad | 372 | 아무것도 없음 → 포기하고 기본값 |

직관과 반대로 all-bad(372)보다 **bad-structure(1,068)가 3배 더 어렵다.**

### Structure가 압도적으로 중요하다

`no-auto-layout` 룰의 score **-10** (최고점)이 데이터로 검증되었다.

### Naming/Behavior는 pixel level에서 투명

ΔV = 0%. 하지만 pilot에서 naming의 ΔO +33%를 기억하면 — **pixel에는 안 보이지만 AI 비용에는 영향**이 있을 수 있다.

---

## 시행착오

1. **bad-behavior가 good보다 점수 높은 역설** — behavior 룰은 "설정 없는 것"을 잡아서, 빼면 오히려 점수 상승
2. **Figma 공식 DS가 D등급(59%)** — 우리 점수 기준이 너무 가혹
3. **`unnecessary-node`, `prototype-link-in-design` 비활성화** — 아이콘 오탐 + REST API 한계

---

## 참조

- Pilot 실험: `../01-pilot/`
- 데이터: `../experiment-large--2026-03-27/results.json`
- Issue: github.com/let-sunny/canicode/issues/108, #115
