# Experiment 01: Ablation Pilot — Are Thinking Tokens a Signal?

> OAT Sensitivity Analysis Pilot
> Date: 2026-03-26 | Cost: ~$5 | Model: claude-sonnet-4-6

---

## Background

canicode analyzes Figma designs with 29 rules, but calibration relied solely on pixel diff. Component/behavior rules are invisible to pixel comparison.

**Approach**: Remove rule-related info from design tree (ablation) and measure impact on AI implementation. Based on [OAT Sensitivity Analysis](https://en.wikipedia.org/wiki/Sensitivity_analysis) (Daniel, 1973).

## Design

3 rules × 2 reps = 8 runs. Fixture: Material3 Time Picker (50-100 nodes).

| Rule | Category | What's stripped | Role |
|---|---|---|---|
| `no-auto-layout` | structure | flex-direction, gap, align-items | positive control |
| `missing-component` | component | `[component: ...]` annotations | target |
| `default-name` | naming | names → "Frame 1", "Group 2" | negative control |

## Baseline

| Figma original | AI generated | Pixel diff |
|---|---|---|
| <img src="images/01-pilot/baseline-figma.png" width="250" /> | <img src="images/01-pilot/baseline-code.png" width="250" /> | <img src="images/01-pilot/baseline-diff.png" width="250" /> |

## Results

| Condition | thinking avg | output avg | ΔT | ΔO | ΔV |
|---|---|---|---|---|---|
| **baseline** | 488 | 29,682 | — | — | — |
| no-auto-layout | 471 | 27,099 | -17 | -2,583 (-9%) | -0.5% |
| missing-component | 184 | **39,159** | -304 | **+9,477 (+32%)** | -0.5% |
| default-name | 32 | **39,394** | -456 | **+9,712 (+33%)** | -0.5% |

## Findings

1. **ΔT (thinking) is noise** — 40%+ variance between runs
2. **ΔO (output tokens) is the signal** — component +32%, naming +33%
3. **Naming matters more than expected** — output +33%

## Limitations

These conclusions were **reversed in Experiment 02** at larger scale. The pilot fixture (Time Picker) was a specialty UI with unusual repetition patterns. **Pilot fixtures must represent the target use case.**

## References

- Daniel (1973). *One-at-a-Time Plans*. JASA.
- Newell (1975). Ablation study — first AI application
- Morris (1991). *Factorial Sampling Plans*. Technometrics.
- Shapley (1953). *A Value for n-Person Games*. Princeton.
- Lundberg & Lee (2017). *SHAP*. NeurIPS.
