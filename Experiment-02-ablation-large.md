# Experiment 02: Large-scale Ablation — Pilot Conclusions Reversed

> OAT Sensitivity Analysis, Large Fixtures
> Date: 2026-03-27 | Cost: ~$10 | Model: claude-sonnet-4-6

---

## Question

Do pilot conclusions hold at 270+ node scale? **No — they all reversed.**

## Fixture Design

Built from Figma's official Simple Design System (Community). One "good" design duplicated and broken per category.

| Fixture | Nodes | Components | What's broken |
|---|---|---|---|
| good | 291 | 39 | nothing |
| bad-structure | 270 | 31 | auto-layout removed |
| bad-token | 273 | 35 | styles detached |
| bad-component | 273 | 16 | instances detached |
| bad-naming | 273 | 35 | names → defaults |
| bad-behavior | 273 | 35 | truncation/overflow removed |
| all-bad | 270 | 1 | everything |

## Results

### Good (baseline) — 94%

| Figma | AI code | Diff |
|---|---|---|
| <img src="images/02-ablation-large/good-figma.png" width="250" /> | <img src="images/02-ablation-large/good-code.png" width="250" /> | <img src="images/02-ablation-large/good-diff.png" width="250" /> |

### Bad-structure — 84% (ΔV = -10%)

| Figma | AI code | Diff |
|---|---|---|
| <img src="images/02-ablation-large/bad-structure-figma.png" width="250" /> | <img src="images/02-ablation-large/bad-structure-code.png" width="250" /> | <img src="images/02-ablation-large/bad-structure-diff.png" width="250" /> |

### Bad-token — 90% (ΔV = -4%)

| Figma | AI code | Diff |
|---|---|---|
| <img src="images/02-ablation-large/bad-token-figma.png" width="250" /> | <img src="images/02-ablation-large/bad-token-code.png" width="250" /> | <img src="images/02-ablation-large/bad-token-diff.png" width="250" /> |

### All-bad — 84% (ΔV = -10%)

| Figma | AI code | Diff |
|---|---|---|
| <img src="images/02-ablation-large/all-bad-figma.png" width="250" /> | <img src="images/02-ablation-large/all-bad-code.png" width="250" /> | <img src="images/02-ablation-large/all-bad-diff.png" width="250" /> |

## Full Data

| Fixture | thinking | output | ΔT | ΔO% | similarity | ΔV |
|---|---|---|---|---|---|---|
| **good** | 24 | 17,397 | — | — | **94%** | — |
| bad-structure | **1,068** | 17,245 | **+1,044** | -1% | **84%** | **-10%** |
| bad-token | 24 | 16,430 | 0 | -6% | **90%** | **-4%** |
| bad-component | 22 | 16,837 | -2 | -3% | **91%** | **-3%** |
| bad-naming | 24 | 16,443 | 0 | -5% | **94%** | **0%** |
| bad-behavior | 24 | 16,704 | 0 | -4% | **94%** | **0%** |
| **all-bad** | **372** | **22,416** | **+348** | **+29%** | **84%** | **-10%** |

## Pilot vs Large — Conclusions Reversed

| Signal | Pilot (50-100 nodes) | Large (270+ nodes) |
|---|---|---|
| ΔT | noise (CV 40%+) | **structure valid** (+44x) |
| ΔO | component +32%, naming +33% | individual bads ≈0, all-bad +29% |
| ΔV | all -0.5% (useless) | **structure -10%, token -4%** |

## Key Findings

1. **"Partial info is hardest"** — bad-structure (1,068 thinking) > all-bad (372). With some info present, AI tries to infer layout; with nothing, it just generates defaults.
2. **Structure dominates** — `no-auto-layout` score of -10 empirically validated
3. **Naming/behavior are pixel-invisible** — ΔV = 0%
