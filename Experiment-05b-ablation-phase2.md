# Experiment 05b: Ablation Phase 2 — Generalization

## Overview

Verify Phase 1 findings (desktop 3 fixtures) across 6 additional fixtures including mobile viewports.

- **Model**: Claude Sonnet 4 (temperature=0, max_tokens=32000, streaming)
- **Fixtures**: mobile-product-detail (291), mobile-landing-page (246), mobile-shop (318), mobile-pricing (266), desktop-pricing (273), desktop-shop (310)

## Baseline Results

| Fixture | Sim | Input | Output | Total | HTML | Classes | Vars | Cost |
|---|---|---|---|---|---|---|---|---|
| mobile-product-detail | **98%** | - | 19,069 | - | 52,940B | 17 | 14 | - |
| mobile-landing-page | **97%** | - | 13,956 | - | 38,067B | 31 | 14 | - |
| mobile-shop | **82%** | - | 11,671 | - | 31,688B | 14 | 12 | - |
| mobile-pricing | **98%** | - | 16,979 | - | 48,837B | 30 | 13 | - |
| desktop-pricing | **88%** | - | 16,731 | - | 47,644B | 23 | 13 | - |
| desktop-shop | **99%** | - | 19,624 | - | 58,531B | 19 | 14 | - |

## Strip Experiment Rankings (6 fixtures)

| Rank | Type | ΔV% | ΔOutput | ΔHTML | ΔClasses | ΔVars |
|---|---|---|---|---|---|---|
| 1 | **layout-direction-spacing** | **+7.5%** | -4,081 | -14,709B | -1 | 0 |
| 2 | **style-references** | **+3.5%** | +791 | +1,071B | **-8** | +1 |
| 3 | variable-references | +1.5% | -587 | -2,446B | -2 | -1 |
| 4 | component-references | 0.0% | +397 | +560B | **-15** | +2 |
| 5 | node-names-hierarchy | -1.0% | +49 | +380B | -3 | 0 |

## Phase 1 vs Phase 2 Comparison

| Type | Phase 1 (3 desktop) | Phase 2 (6 mixed) | Trend |
|---|---|---|---|
| layout-direction-spacing | +3.3% | **+7.5%** | ↑ Stronger with more fixtures |
| style-references | -1.7% | **+3.5%** | ↑↑ Noise in P1, significant in P2 |
| variable-references | -1.3% | +1.5% | ~ Borderline |
| component-references | -2.3% | 0.0% | ~ No pixel impact |
| node-names-hierarchy | -1.7% | -1.0% | ~ No impact |

### Key insight

**style-references emerged as significant in Phase 2** (+3.5% ΔV) despite appearing as noise in Phase 1 (-1.7%). This validates the decision to run generalization — Phase 1 with only 3 desktop fixtures underestimated the impact of text style hints.

## Updated Summary (Phase 1 + Phase 2 combined)

| Information Type | Pixel Impact | Code Efficiency Impact | Category |
|---|---|---|---|
| **layout-direction-spacing** | ✅ **+5.4% avg** (P1: +3.3%, P2: +7.5%) | Code decreases -14KB | **Critical** |
| **style-references** | ✅ **+3.5%** (Phase 2 only) | CSS classes -8, code +1KB | **Significant** |
| **size-constraints** | ✅ **+7% at 1920px** (responsive only) | Minor | **Significant for responsive** |
| variable-references | Borderline (+1.5%) | Input savings, HTML -2.4KB | Minor |
| component-references | ❌ No pixel impact | CSS classes -15, code +560B | Code quality only |
| node-names-hierarchy | ❌ No impact | Negligible | Negligible |

## Condition Experiment: Size-constraints (Responsive)

*Results pending — running 6 fixtures at expanded viewports (mobile: 768px, desktop: 1920px)*

## Cost

| Item | API Calls | Cost |
|---|---|---|
| Baseline (6 fixtures) | 6 | ~$2.00 |
| Strip (5 types × 6 fixtures) | 30 | $9.03 |
| Size-constraints responsive | 12 | ~$4.00 (estimated) |
| **Total** | **48** | **~$15.03** |
