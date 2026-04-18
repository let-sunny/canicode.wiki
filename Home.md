Measuring AI implementation quality of Figma designs through controlled experiments.

**[Setup](Setup)** — Install and configure canicode (CLI, MCP token, Claude Code skills)
**[Decision Log](Decision-Log)** — Every major decision with context and rationale
**[Rule Reference](Rule-Reference)** — Complete detection conditions, subTypes, and exemptions for all 16 rules
**[Scoring Model](Scoring-Model)** — How scores are calculated, severity levels, grade thresholds
**[Calibration](Calibration)** — Pipeline structure, agents, debate highlights, fixture analysis
**[Delta-driven Pipeline](Delta-driven-Pipeline)** — How calibration + rule discovery close the feedback loop
**[Calibration 01](Calibration-01-baseline)** — First full calibration: 10/24 fixtures, responsive comparison, avg 93.7% similarity
**[Calibration 02](Calibration-2026-03-31)** — size-constraints responsive strip: 6/24 fixtures, missing-size-constraint -5→-8, raw-value -3→-4

# Experiments

| # | Title | Key Finding | Date |
|---|---|---|---|
| [01](Experiment-01-pilot) | Ablation Pilot | ΔT is noise, ΔO is the signal (small fixture only) | 2026-03-26 |
| [02](Experiment-02-ablation-large) | Large-scale Ablation | Pilot conclusions reversed. Structure is dominant. ΔV is strongest signal | 2026-03-27 |
| [03](Experiment-03-input-comparison) | Input Method Comparison | design-tree >> raw JSON. MCP direct render = 94% | 2026-03-27 |
| [04](Experiment-04-viewport-test) | Viewport Test | Responsive reveals structure's true value. bad-structure drops -23%p at 500px | 2026-03-27 |
| [05](Experiment-05-ablation-phase1) | Ablation Phase 1 | Strip experiments across 3 desktop fixtures | 2026-03-28 |
| [05b](Experiment-05b-ablation-phase2) | Ablation Phase 2 | Generalization across 6 additional fixtures incl. mobile | 2026-03-28 |
| [06](Experiment-06-calibration-data-validity) | Calibration Data Validity | 3 of 6 responsive deltas invalid — size-constraints strip consistently hurts or is neutral | 2026-03-31 |

# Key Numbers

- **design-tree @500px**: 95% similarity (root width fix only, flex expands naturally)
- **MCP Vite @500px**: 92% (good, hardcoded widths), 75% (bad-structure)
- **MCP requires LLM post-processing for responsive** — hardcoded `w-[375px]` in child elements
- **design-tree is inherently responsive** — root width removal is the only change needed
- **Structure (auto-layout) is the only category that affects responsive** — token, component, naming are viewport-independent

# Project Direction

> Help teams implement designer-provided Figma designs exactly as designed, with zero unnecessary AI token cost.

See [#121](https://github.com/let-sunny/canicode/issues/121) for full direction statement.

# Methodology

[OAT (One-at-a-Time) Sensitivity Analysis](https://en.wikipedia.org/wiki/Sensitivity_analysis) — remove one design property at a time and measure the impact on AI implementation quality.

# Related Issues

- [#108](https://github.com/let-sunny/canicode/issues/108) — Ablation calibration signals
- [#115](https://github.com/let-sunny/canicode/issues/115) — Fixture design spec
- [#117](https://github.com/let-sunny/canicode/issues/117) — Input method comparison
- [#118](https://github.com/let-sunny/canicode/issues/118) — design-tree only for implement
- [#119](https://github.com/let-sunny/canicode/issues/119) — Category weight adjustment
- [#120](https://github.com/let-sunny/canicode/issues/120) — MCP get_metadata limitation
- [#121](https://github.com/let-sunny/canicode/issues/121) — Project direction update
