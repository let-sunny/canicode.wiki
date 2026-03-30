# Experiment 06 — Calibration Data Validity Analysis (2026-03-31)

## Context

During the [2026-03-31 calibration run](Calibration-2026-03-31), we discovered that several responsive comparison measurements were invalid, affecting the reliability of size-constraints strip responsive delta data.

## Finding 1: Responsive Comparison Renders at Fixed Root Width

**Bug**: [#212](https://github.com/let-sunny/canicode/issues/212)

When `visual-compare --width 768` is used for responsive comparison, the browser viewport expands but the HTML's fixed root width (e.g., `width: 375px`) prevents content from expanding. This produces misleading similarity scores.

**Evidence (mobile-about)**:
- `responsive/code.png`: 375x5622px (should be 768px wide)
- `responsive/figma.png`: 768x3997px (correct @1x reference)
- Reported similarity: 41% (misleading)

**Root cause**: The ablation experiment (`run-condition.ts`) applies `removeRootFixedWidth()` before responsive rendering, but the calibration Converter does not.

## Finding 2: ai-chat Fixtures Invalid for Responsive Comparison

The desktop-ai-chat and mobile-ai-chat fixtures have identical background and content colors, making responsive comparison meaningless — any layout at any width produces similar pixel similarity because the color distribution doesn't change.

**Impact**: mobile-ai-chat was skipped entirely; desktop-ai-chat responsive data (-24pp strip delta) is invalid.

## Finding 3: Corrected Size-Constraints Strip Responsive Delta

After excluding invalid data, the actual size-constraints strip responsive delta distribution:

| Fixture | Delta Resp | Valid? | Reason |
|---------|-----------|--------|--------|
| desktop-about | 0pp | Yes | |
| mobile-about | -30pp | No | Code rendered at 375px, not 768px ([#212](https://github.com/let-sunny/canicode/issues/212)) |
| desktop-ai-chat | -24pp | No | Background = content color |
| mobile-ai-chat | -1pp | No | Background = content color |
| desktop-article | +30pp | Yes | |
| mobile-article | +53pp | Yes | |

**Valid data only**: 0, +30, +53 — **hurt 2, neutral 1, improved 0**

This contradicts the earlier "2:2:1 mixed" conclusion from the calibration debate. With valid data, size-constraints strip **consistently hurts or is neutral** for responsive — never improves.

## Implications

1. The Critic's reasoning during calibration ("strip data 2:2:1 mixed, no clear direction") was based on contaminated data
2. With corrected data, raising `fixed-size-in-auto-layout` score may be justified in future calibration
3. `removeRootFixedWidth()` must be applied in calibration pipeline before responsive comparison ([#212](https://github.com/let-sunny/canicode/issues/212))
4. ai-chat fixtures need screenshot recapture with distinct background/content colors

## Methodology Lesson

**Always validate comparison inputs before trusting delta measurements.** Two failure modes discovered:
- **Rendering artifact**: HTML fixed width prevents viewport expansion — false responsive similarity
- **Fixture artifact**: Same-color background/content — meaningless pixel comparison at any viewport

Both produce plausible-looking numbers that can mislead automated debate agents.
