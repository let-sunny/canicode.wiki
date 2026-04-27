canicode scores designs on a 0-100% scale across 6 categories:
**pixel-critical**, **responsive-critical**, **code-quality**, **token-management**, **interaction**, **semantic**.

# What the Score Measures

The score reflects **how well AI can implement this design** — combining pixel accuracy, responsive readiness, and implementation efficiency.

Empirical validation (ablation experiments, 270+ node fixtures, mapped to current categories):

| Category | Ablation finding | Empirical rank |
|---|---|---|
| **responsive-critical** | ΔV -32%p at different viewport (structure strip) | **#1 — dominant** |
| **pixel-critical** | ΔV -10%p when auto-layout stripped | **#2** |
| **code-quality** | ΔV ≈ 0%, but CSS classes -8~15% (component strip) | #3 |
| **token-management** | ΔV -4%p when tokens stripped | #4 |
| **interaction** | Not measurable with static strip experiments | #5 |
| **semantic** | ΔV < 2% (naming strip) | #6 |

See [experiments](https://github.com/let-sunny/canicode/wiki) for full data.

# How Scores Are Calculated

Each category score combines two signals:

## 1. Density (70% weight)

Measures issue volume relative to design size, with **sqrt damping** per rule ([#227](https://github.com/let-sunny/canicode/pull/227)).

```
weighted_issues = sum(|score| × sqrt(count)) for each triggered rule
density_score = 100 - (weighted_issues / node_count) * 100
```

Same rule triggered N times contributes `|score| × sqrt(N)` instead of `|score| × N`. Rationale: 79 raw-value issues represent one systemic problem, not 79× the difficulty. At low counts sqrt ≈ linear (sqrt(1)=1, sqrt(4)=2), preserving sensitivity for rare issues. At high counts the curve flattens — diminishing marginal impact.

## 2. Diversity (30% weight)

Measures how many different rule types triggered, weighted by per-rule base score magnitude.

```text
diversity_ratio = sum(|score| of triggered rules) / sum(|score| of all category rules)
diversity_score = (1 - diversity_ratio) * 100
```

Each triggered rule contributes its absolute `score` value (from `rule-config.ts`), not a flat count. A rule with score -10 penalizes diversity more than one with score -1. Diversity uses base score intentionally — it measures "what types of problems exist", not "where they occur". Depth weight affects density (volume penalty) but not diversity (breadth penalty).

## Combined Score

```
category_score = density * 0.7 + diversity * 0.3
overall_score  = simple average of all 6 category scores
```

Category weights were removed in [#196](https://github.com/let-sunny/canicode/issues/196) — category importance is already encoded in per-rule scores (pixel-critical -10 vs semantic -1), so per-category weighting was redundant.

# Severity Levels

| Severity | Meaning |
|----------|---------|
| **blocking** | Cannot implement correctly without fixing. Direct impact on pixel accuracy. |
| **risk** | Implementable now but will break or increase cost later |
| **missing-info** | Information absent, forcing developers to guess |
| **suggestion** | Not immediately problematic, improves systemization |
| **note** (#519) | Zero-impact tier. Surfaces in the report and (when `purpose === info-collection`) the gotcha survey, but never moves the grade. Canonical home for annotation-primary rules — `missing-prototype`, `missing-interaction-state`, `missing-size-constraint`, `unmapped-component`. |

# Grade Thresholds

| Grade | Threshold | Grade | Threshold |
|-------|-----------|-------|-----------|
| S | >= 95% | C+ | >= 70% |
| A+ | >= 90% | C | >= 65% |
| A | >= 85% | D | >= 50% |
| B+ | >= 80% | F | < 50% |
| B | >= 75% | | |

# Score Floor

Minimum score is **5%**. Any Figma file with visible nodes provides some structural information.

# Calibration

Rule scores are continuously refined through two methods:

## 1. Calibration loop (`/calibrate-loop`)

The primary calibration pipeline — runs within Claude Code:

1. Analyze a real Figma fixture
2. Implement the entire design as one HTML page (Converter — HTML generation only)
3. Orchestrator runs all measurements: `html-postprocess`, `visual-compare`, `code-metrics`, responsive comparison
4. Strip ablation: 6 info types stripped → implement → measure similarity/token/CSS deltas
5. Gap Analyzer examines diff images for pixel-level discrepancies
6. Evaluation → Critic → Arbitrator debate loop

Cross-run evidence accumulates in `data/calibration-evidence.json`. Score adjustments in `rule-config.ts` are always reviewed by the developer.

## 2. Ablation experiments

Controlled experiments that measure the impact of removing specific design information:

- **Strip experiments** (`run-strip.ts`): Remove one info type from design-tree → implement via API → render → compare
- **Condition experiments** (`run-condition.ts`): Test specific conditions (size-constraints at expanded viewport, hover interaction data)

Results are documented in the [Experiment Wiki](https://github.com/let-sunny/canicode/wiki).

# Overriding Scores

Individual rule scores can be overridden via `--config`:

```json
{
  "rules": {
    "no-auto-layout": { "score": -15, "severity": "blocking" },
    "raw-value": { "enabled": false }
  }
}
```

```bash
canicode analyze ./my-design --config ./my-config.json
```

See the [customization guide](https://github.com/let-sunny/canicode/blob/main/docs/CUSTOMIZATION.md) for full options.
