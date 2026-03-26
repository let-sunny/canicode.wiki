# canicode Experiment Lab

Figma 디자인의 AI 구현 품질을 측정하는 실험 기록.

## Experiments

| # | 제목 | 핵심 발견 | 날짜 |
|---|---|---|---|
| [01](Experiment-01-pilot) | Ablation Pilot | ΔT는 noise, ΔO가 시그널 (소규모 한정) | 2026-03-26 |
| [02](Experiment-02-ablation-large) | 대규모 Ablation | Pilot 결론 뒤집힘. Structure가 압도적. ΔV가 최강 시그널 | 2026-03-27 |
| [03](Experiment-03-input-comparison) | 입력 방식 비교 | design-tree >> raw JSON. MCP 직접 렌더 = 94% | 2026-03-27 |

## Key Numbers

- **design-tree + AI**: 94% similarity (11K tokens, $0.30/run)
- **MCP Vite build**: 94-98% similarity (0 tokens, $0/run)
- **Figma raw JSON + AI**: 78% similarity (59K tokens, $0.80/run)
- **Structure** is the most important category: ΔV -10%, ΔT +44x

## Methodology

[OAT (One-at-a-Time) Sensitivity Analysis](https://en.wikipedia.org/wiki/Sensitivity_analysis) — 입력 정보를 하나씩 제거하고 AI 구현 결과의 변화를 측정.

## Related Issues

- [#108](https://github.com/let-sunny/canicode/issues/108) — Ablation calibration signals
- [#115](https://github.com/let-sunny/canicode/issues/115) — Fixture design spec
- [#117](https://github.com/let-sunny/canicode/issues/117) — Input method comparison
- [#118](https://github.com/let-sunny/canicode/issues/118) — design-tree only for implement
- [#119](https://github.com/let-sunny/canicode/issues/119) — Category weight adjustment
