# canicode Experiment Lab

Figma 디자인의 AI 구현 품질을 측정하는 실험 기록.

## Experiments

| # | 제목 | 핵심 발견 | 날짜 |
|---|---|---|---|
| [01](Experiment-01-pilot) | Ablation Pilot | ΔT는 noise, ΔO가 시그널 (소규모 한정) | 2026-03-26 |
| [02](Experiment-02-ablation-large) | 대규모 Ablation | Pilot 결론 뒤집힘. Structure가 압도적. ΔV가 최강 시그널 | 2026-03-27 |
| [03](Experiment-03-input-comparison) | 입력 방식 비교 | design-tree >> raw JSON. MCP 직접 렌더 = 94% | 2026-03-27 |
| [04](Experiment-04-viewport-test) | 뷰포트 변경 | 반응형에서 structure의 진짜 가치. bad-structure -23%p 폭락 | 2026-03-27 |

## Key Numbers

- **design-tree @500px**: 95% (375px 제거 후 flex 자연 확장)
- **MCP Vite @500px**: 92% (good), 75% (bad-structure)
- **auto-layout 없으면**: 375px 98% → 500px 75% (-23%p 폭락)
- **Structure만 반응형에 영향**: token, component, naming은 뷰포트 무관

## Methodology

[OAT (One-at-a-Time) Sensitivity Analysis](https://en.wikipedia.org/wiki/Sensitivity_analysis)

## Related Issues

- [#108](https://github.com/let-sunny/canicode/issues/108) — Ablation calibration signals
- [#115](https://github.com/let-sunny/canicode/issues/115) — Fixture design spec
- [#117](https://github.com/let-sunny/canicode/issues/117) — Input method comparison
- [#118](https://github.com/let-sunny/canicode/issues/118) — design-tree only for implement
- [#119](https://github.com/let-sunny/canicode/issues/119) — Category weight adjustment
- [#120](https://github.com/let-sunny/canicode/issues/120) — MCP get_metadata limitation
