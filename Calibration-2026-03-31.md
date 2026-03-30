# Calibration 2026-03-31 — First Run with size-constraints Responsive Strip

## 1. Overview

| Item | Details |
|------|---------|
| Date | 2026-03-31 |
| Target Design System | Simple Design System (Community) |
| Completed Fixtures | 6/24 (desktop-about, mobile-about, desktop-ai-chat, mobile-ai-chat(skipped), desktop-article, mobile-article) |
| Objective | [#181](https://github.com/let-sunny/canicode/issues/181) — rule score calibration |
| Prerequisite | [#205](https://github.com/let-sunny/canicode/issues/205) size-constraints strip responsive visual-compare implementation |
| Pipeline | Analysis → Converter (baseline + 6 strip ablation) → Evaluation → Critic → Arbitrator |

This calibration is the first full run after [#205](https://github.com/let-sunny/canicode/issues/205) added responsive comparison to the size-constraints strip. In the previous calibration ([Calibration 01](Calibration-01-baseline)), the responsive impact of size-constraints could not be measured. Starting from this run, desktop fixtures are automatically compared at 1920px and mobile fixtures at 768px.

---

## 2. Score Changes

| Rule | Before | After | Change | Applied At | Evidence |
|------|--------|-------|--------|------------|---------|
| **missing-size-constraint** | -5 | **-8** | +3 (60%) | mobile-about | 45pp pixel delta (strip ablation) |
| **raw-value** | -3 | **-4** | +1 (33%) | mobile-about | 8-9% token reduction across 2 fixtures |
| missing-interaction-state | -5 | -5 | No change | - | 5 consecutive rejects (methodology bias) |
| non-semantic-name | -4 | -4 | No change | - | [#200](https://github.com/let-sunny/canicode/issues/200) interview rationale retained |
| fixed-size-in-auto-layout | -6 | -6 | No change | - | Strip evidence 2:2:1 mixed |

- Both changes were applied by the Arbitrator at mobile-about (2nd fixture)
- No further changes across the remaining 4 fixtures — convergence confirmed

---

## 3. Score Change Rationale

### missing-size-constraint: -5 → -8

**Strip ablation evidence**: In mobile-about, stripping size-constraints caused a **45pp pixel drop** (94% → 49%). Removing size information causes massive quality degradation at design viewport.

**Critic reasoning**: The original evaluation proposed -11, but Critic revised to -8:
- **Pro**: 45pp pixel delta is real evidence. 2/2 fixtures showed underscored.
- **Con**: desktop-about showed 0pp delta (no impact), responsive delta was -30pp (actually improved) → ambivalent signal
- **Conclusion**: -8 sits at the moderate→hard boundary. Respects the 45pp pixel evidence while accounting for the contradictory responsive signal.

### raw-value: -3 → -4

**Strip ablation evidence**: variable-references strip showed **9.28% token reduction** (desktop-about) and **8.5%** (mobile-about) → maps to **moderate** via tokenDeltaToDifficulty (6-20% range).

**Critic reasoning**: The original proposal was -5, Critic revised to -4:
- **Pro**: Consistent moderate signal across 2 fixtures. -3 was in the easy range (0 to -3) but strip data says moderate.
- **Con**: 0pp pixel delta (no visual impact), Converter self-assessed as "easy"
- **Conclusion**: -4 is the floor of the moderate range (-4 to -7). Acknowledges the token signal with minimal adjustment. No severity change (stays missing-info).

**Common thread**: Both changes were cases where strip ablation's **objective measurement** overrode the Converter's self-assessment ("easy"). Without strip ablation ([#205](https://github.com/let-sunny/canicode/issues/205)), neither change would have been made.

---

## 4. Fixture Results Summary

| Fixture | Nodes | Grade | Similarity | Responsive | Resp Delta | Proposals | Applied | Converter Tokens |
|---------|-------|-------|-----------|------------|------------|-----------|---------|-----------------|
| desktop-about | 301 | D (52%) | 78% | 50% | 28pp | 5 | 0 | 144,732 |
| mobile-about | 291 | D (52%) | 94% | 41% | 53pp | 5 | 2 revised | 114,976 |
| desktop-ai-chat | 177 | D (53%) | 95% | 59% | 36pp | 5 | 0 | 117,219 |
| mobile-ai-chat | 167 | D (55%) | 85% | 94% | -9pp | Skipped | - | 117,942 |
| desktop-article | 122 | D (53%) | 94% | 57% | 37pp | 5 | 0 | 104,820 |
| mobile-article | 112 | D (61%) | 97% | 97% | 0pp | 6 | 0 | 107,229 |

**Note**: mobile-ai-chat was skipped for debate because the background and content colors are identical, making responsive comparison meaningless.

**Observations**:
- desktop-about has notably low similarity (78%) — caused by slot placeholder colors (#CFF7D3, #EBFFEE) and opacity:0.8 issues
- Mobile fixtures have higher baseline similarity than desktop (mobile avg 92% vs desktop avg 89%)
- Responsive similarity is lower for mobile (due to fixed 375px root width)
- mobile-article scored highest at 97%/97% — width:100% root + simple vertical stack

---

## 5. Strip Ablation Detailed Results

### 5.1 layout-direction-spacing

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 58% | 20 | 50% | 47% | 3 | 15,427 | 11,559 | 3,868 | 25.1% | 32,187 | 29,566 | 2,621 | 19→19 | 15→15 | hard |
| mobile-about | 94% | 58% | 36 | - | - | - | 14,059 | 10,568 | 3,491 | 24.8% | 30,888 | 23,158 | 7,730 | 17→7 | 12→12 | failed |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 10,533 | 2,895 | 21.6% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 81% | 4 | - | - | - | 11,096 | 8,923 | 2,173 | 19.6% | 32,322 | 24,695 | 7,627 | 11→0 | 16→11 | easy |
| desktop-article | 94% | 62% | 32 | - | - | - | 8,745 | 6,612 | 2,133 | 24.4% | 23,555 | 15,664 | 7,891 | 11→0 | 9→0 | failed |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 5,696 | 1,816 | 24.2% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **Average** | **90.5%** | **75.0%** | **15.5** | - | - | - | **11,711** | **8,982** | **2,729** | **23.3%** | **29,139** | **24,828** | **4,312** | - | - | - |

### 5.2 size-constraints

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | 50% | 50% | 0 | 15,427 | 15,002 | 425 | 2.8% | 32,187 | 31,938 | 249 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 49% | 45 | 41% | 71% | -30 | 14,059 | 13,650 | 409 | 2.9% | 30,888 | 27,572 | 3,316 | 17→8 | 12→12 | easy |
| desktop-ai-chat | 95% | 86% | 9 | 59% | 83% | -24 | 13,428 | 13,240 | 188 | 1.4% | 35,615 | 34,350 | 1,265 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | 94% | 95% | -1 | 11,096 | 10,967 | 129 | 1.2% | 32,322 | 28,192 | 4,130 | 11→0 | 16→11 | easy |
| desktop-article | 94% | 28% | 66 | 57% | 27% | 30 | 8,745 | 8,619 | 126 | 1.4% | 23,555 | 19,626 | 3,929 | 11→0 | 9→0 | hard |
| mobile-article | 97% | 41% | 56 | 97% | 44% | 53 | 7,512 | 7,395 | 117 | 1.6% | 20,269 | 19,379 | 890 | 25→25 | 15→10 | failed |
| **Average** | **90.5%** | **61.2%** | **29.3** | **66.3%** | **61.7%** | **4.7** | **11,711** | **11,479** | **232** | **1.9%** | **29,139** | **26,843** | **2,297** | - | - | - |

### 5.3 component-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 12,873 | 2,554 | 16.6% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | moderate |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 11,821 | 2,238 | 15.9% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 11,926 | 1,502 | 11.2% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | moderate |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 9,974 | 1,122 | 10.1% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | moderate |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 7,557 | 1,188 | 13.6% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | moderate |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 6,641 | 871 | 11.6% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | moderate |
| **Average** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **10,132** | **1,579** | **13.2%** | **29,139** | **29,139** | **0** | - | - | - |

### 5.4 node-names-hierarchy

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 15,065 | 362 | 2.3% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 13,710 | 349 | 2.5% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 12,988 | 440 | 3.3% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,682 | 414 | 3.7% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,620 | 125 | 1.4% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | easy |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,402 | 110 | 1.5% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **Average** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **11,411** | **300** | **2.5%** | **29,139** | **29,139** | **0** | - | - | - |

### 5.5 variable-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 13,996 | 1,431 | 9.3% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | moderate |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 12,893 | 1,166 | 8.3% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 12,435 | 993 | 7.4% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | moderate |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,517 | 579 | 5.2% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,042 | 703 | 8.0% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | moderate |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,029 | 483 | 6.4% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | moderate |
| **Average** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **10,819** | **893** | **7.4%** | **29,139** | **29,139** | **0** | - | - | - |

### 5.6 style-references

| Fixture | Base px | Strip px | Delta px | Base resp | Strip resp | Delta resp | Base tok | Strip tok | Tok Delta | Tok % | Base HTML | Strip HTML | HTML Delta | CSS Class | CSS Var | Difficulty |
|---------|---------|----------|----------|-----------|------------|------------|----------|-----------|-----------|-------|-----------|------------|------------|-----------|---------|------------|
| desktop-about | 78% | 78% | 0 | - | - | - | 15,427 | 14,969 | 458 | 3.0% | 32,187 | 32,187 | 0 | 19→19 | 15→15 | easy |
| mobile-about | 94% | 94% | 0 | - | - | - | 14,059 | 13,707 | 352 | 2.5% | 30,888 | 30,888 | 0 | 17→17 | 12→12 | easy |
| desktop-ai-chat | 95% | 95% | 0 | - | - | - | 13,428 | 13,064 | 364 | 2.7% | 35,615 | 35,615 | 0 | 12→12 | 14→14 | easy |
| mobile-ai-chat | 85% | 85% | 0 | - | - | - | 11,096 | 10,900 | 196 | 1.8% | 32,322 | 32,322 | 0 | 11→11 | 16→16 | easy |
| desktop-article | 94% | 94% | 0 | - | - | - | 8,745 | 8,473 | 272 | 3.1% | 23,555 | 23,555 | 0 | 11→11 | 9→9 | easy |
| mobile-article | 97% | 96% | 1 | - | - | - | 7,512 | 7,345 | 167 | 2.2% | 20,269 | 20,269 | 0 | 25→25 | 15→15 | easy |
| **Average** | **90.5%** | **90.3%** | **0.2** | - | - | - | **11,711** | **11,410** | **302** | **2.6%** | **29,139** | **29,139** | **0** | - | - | - |

### 5.7 Strip Type Summary

| Strip Type | Avg Delta px | Avg Delta Resp | Avg Token % | Interpretation |
|-----------|-------------|---------------|-------------|----------------|
| **layout-direction-spacing** | **15.5pp** | 3pp (1 sample) | **23.3%** | Largest pixel/token impact. Flex direction, gap, and padding are the core of layout reproduction. Justifies no-auto-layout (-10) score. |
| **size-constraints** | **29.3pp** | 4.7pp (4 samples avg) | 1.9% | Highest pixel delta but with ambivalent direction. Some fixtures improve responsively when stripped. Minimal token impact. |
| **component-references** | 0.2pp | - | **13.2%** | Nearly zero pixel impact but significant token savings. Value lies in code organization and maintainability. |
| **variable-references** | 0.2pp | - | **7.4%** | No pixel impact. Primary value is token management (contributes to CSS variable generation). |
| **node-names-hierarchy** | 0.2pp | - | 2.5% | Minimal impact across all dimensions. Only contributes to meaningful class name generation. |
| **style-references** | 0.2pp | - | 2.6% | Similar to node-names — minimal impact. Serves as a bridge to design token systems. |

**Key finding**: layout-direction-spacing and size-constraints account for nearly all pixel accuracy impact. The remaining 4 strip types affect only token efficiency, not pixels.

---

## 6. size-constraints Deep Dive

The size-constraints strip produced the most interesting results in this calibration. The responsive delta direction split three ways across 6 fixtures.

### 6.1 Responsive Delta Classification

| Category | Fixture | Pixel Delta | Resp Delta | Direction |
|----------|---------|-------------|------------|-----------|
| **HURT** | desktop-article | 66pp | **+30pp** | Stripping worsens responsive |
| **HURT** | mobile-article | 56pp | **+53pp** | Stripping worsens responsive |
| **IMPROVED** | mobile-about | 45pp | **-30pp** | Stripping improves responsive |
| **IMPROVED** | desktop-ai-chat | 9pp | **-24pp** | Stripping improves responsive |
| **NEUTRAL** | desktop-about | 0pp | **0pp** | No impact |
| **NEUTRAL** | mobile-ai-chat | 0pp | **-1pp** | No impact |

### 6.2 HURT Cases (Stripping Worsens Quality)

**desktop-article** (+30pp resp, 66pp pixel):
- Section image height (400px) and panel image height (350px) are specified as fixed values
- Stripping size-constraints causes images to render at their natural size → layout collapse
- At the 1920px expanded viewport, aspect ratio cannot be maintained → responsive quality drops sharply

**mobile-article** (+53pp resp, 56pp pixel):
- Same image-height dependency pattern
- At the 768px viewport, aspect ratio cannot be inferred without image height information
- CSS class and CSS variable counts changed from 25→25, 15→10 — some variables lost

### 6.3 IMPROVED Cases (Stripping Improves Quality)

**mobile-about** (-30pp resp, 45pp pixel):
- Root container has a fixed 375px width → at 768px the content renders narrow and centered
- Stripping size-constraints removes the root width constraint → naturally expands to full 768px width
- Responsive improved from 41% → 71% (however, design viewport similarity dropped sharply from 94% → 49%)

**desktop-ai-chat** (-24pp resp, 9pp pixel):
- Root component has a fixed 1200px width → does not expand at 1920px
- Stripping removes min-width/max-width constraints → naturally expands
- Responsive improved from 59% → 83%

### 6.4 NEUTRAL Cases

**desktop-about** (0pp/0pp): The amount of size constraint information is small (token delta 425 = 2.8%)
**mobile-ai-chat** (0pp/-1pp): Most nodes use width:100% + flex-grow pattern, so dependency on fixed values is low

### 6.5 Conclusion: The Dual Nature of Size Constraint Information

Size constraint information can **either help or hinder** depending on the type:

- **Helpful**: Fixed heights for images/panels, content area ratios — layout collapses without this information
- **Harmful**: Fixed root container width — physically blocks responsive expansion
- **Irrelevant**: Nodes already using flex-grow/width:100% — fixed values are ignored even when present

This dual nature makes it difficult to simply raise or lower the missing-size-constraint score. The current score of -8 reflects the risk of "missing critical constraints like image heights" while acknowledging that not all size constraints are equally important.

---

## 7. Debate Detailed Record

### 7.1 desktop-about (1st fixture)

| Rule | Proposal | Critic | Confidence | Arbitrator | Final |
|------|----------|--------|------------|------------|-------|
| non-semantic-name | -4→-2 + severity change | REJECT | medium | rejected | -4 retained |
| missing-interaction-state | -5→-2 (60% reduction) | REJECT | medium | rejected | -5 retained |
| missing-size-constraint | -5→-10 | REJECT | high | rejected | -5 retained |
| fixed-size-in-auto-layout | -6→-10 | REJECT | high | rejected | -6 retained |
| raw-value | -3→-5 → **revised to -4** | REVISE | low | **hold** | -3 retained (held) |

**Key arguments**:
- missing-size-constraint: Strip ablation showed 0pp delta → "28pp baseline responsive delta is not attributable to size constraints — misattribution"
- raw-value: 9.28% token reduction indicates a moderate signal, but confidence insufficient with only 1 fixture → hold
- As the 1st fixture, all proposals hit the "Only 1 fixture" barrier (Rule 1)

### 7.2 mobile-about (2nd fixture) — Score Changes Applied

| Rule | Proposal | Critic | Confidence | Arbitrator | Final |
|------|----------|--------|------------|------------|-------|
| non-semantic-name | severity change | REJECT | medium | rejected | -4 retained |
| missing-interaction-state | -5→-2 (60% reduction) | REJECT | medium | rejected | -5 retained |
| **missing-size-constraint** | -5→-8 | **REVISE (-8)** | medium | **revised** | **-5→-8** |
| **raw-value** | -3→-5 → revised to -4 | **REVISE (-4)** | medium | **revised** | **-3→-4** |
| fixed-size-in-auto-layout | -6→-10 (67% increase) | REJECT | medium | rejected | -6 retained |

**Key arguments**:
- missing-size-constraint: **45pp pixel delta** (strip ablation) was the decisive evidence. However, responsive delta was -30pp (improvement) — a contradictory signal → conservative adjustment to -8 rather than -10
- raw-value: 8-9% token reduction across 2 consecutive fixtures → consistent moderate signal → -4 applied
- fixed-size-in-auto-layout: 67% change violates Rule 2 (medium confidence capped at 50%)

### 7.3 desktop-ai-chat (3rd fixture)

| Rule | Proposal | Critic | Confidence | Arbitrator | Final |
|------|----------|--------|------------|------------|-------|
| missing-interaction-state | -5→-2 | REJECT | **high** | rejected | -5 retained |
| non-semantic-name | severity change | REJECT | medium | rejected | -4 retained |
| fixed-size-in-auto-layout | -6→-11 | REJECT | **high** | rejected | -6 retained |
| missing-size-constraint | -8→further increase | REJECT | **high** | rejected | -8 retained |
| raw-value | -4→severity change | REJECT → hold | medium | **hold** | -4 retained |

**Key arguments**:
- missing-interaction-state: First high-confidence reject — "methodology is structurally incapable of measuring interaction"
- fixed-size-in-auto-layout: Strip showed -24pp responsive (improvement) → "3 consecutive fixtures show neutral or improved when stripped"
- missing-size-constraint: Just changed to -8 → validation period needed before further changes

### 7.4 desktop-article (4th fixture)

| Rule | Proposal | Critic | Confidence | Arbitrator | Final |
|------|----------|--------|------------|------------|-------|
| missing-interaction-state | -5→-2 | REJECT | high | rejected | -5 retained |
| non-semantic-name | -4→-2 | REJECT | medium | rejected | -4 retained |
| fixed-size-in-auto-layout | -6→-11 | REJECT | medium | rejected | -6 retained |
| missing-size-constraint | further increase | REJECT | medium | rejected | -8 retained |
| raw-value | severity change | REVISE (-4, no change) | low | rejected | -4 retained |

**Key arguments**:
- fixed-size-in-auto-layout: First positive strip responsive delta (+30pp) appeared — data now stands at 3 neutral/improved : 1 hurt
- missing-size-constraint: 66pp pixel delta (failed) and +30pp responsive, but "Score just changed, needs validation" and "strip 3:1 against" apply
- Critic "REVISED" raw-value to -4, but since it was already -4, effectively no change

### 7.5 mobile-article (5th fixture)

| Rule | Proposal | Critic | Confidence | Arbitrator | Final |
|------|----------|--------|------------|------------|-------|
| missing-size-constraint (overscored) | -8→-2 (75% reduction) | REJECT | medium | rejected | -8 retained |
| missing-interaction-state | disable proposal | REJECT | high | rejected | -5 retained |
| non-semantic-name | severity change | REJECT | medium | rejected | -4 retained |
| fixed-size-in-auto-layout | -6→-11 | REJECT | medium | **hold** | -6 retained |
| missing-size-constraint (underscored) | further increase | REJECT | medium | rejected | -8 retained |
| raw-value | severity change | REJECT | medium | rejected | -4 retained |

**Key arguments**:
- 6 proposals, 0 applied — full convergence
- missing-size-constraint was proposed in **both directions** simultaneously (overscored -8→-2 and underscored for further increase) → proof of the dual nature
- fixed-size-in-auto-layout: Strip evidence is 2:2:1 mixed (HURT 2, IMPROVED 2, NEUTRAL 1) → hold, awaiting more data
- missing-interaction-state: 5th consecutive reject; even the extreme proposal to "DISABLE" was rejected

---

## 8. Repeated Reject Pattern Analysis

Across 5 fixtures of debate, clear patterns of repeated proposals and rejections emerged.

### 8.1 missing-interaction-state (-5): 5 Consecutive Rejects

**Proposal history**: -5→-2 (1st), -5→-2 (2nd), -5→-2 (3rd), -5→-2 (4th), disable (5th)

**Rejection reason**: **Methodology bias**
- The calibration pipeline uses static screenshot comparison
- Interaction states (hover, focus, active) never appear in static screenshots
- Therefore the "easy" measurement result is itself a structural artifact
- The [#200](https://github.com/let-sunny/canicode/issues/200) AI implementation interview rationale for -5 is more valid
- Critic declared "methodology structurally incapable" with high confidence starting from the 3rd fixture

**Conclusion**: This rule falls outside the calibration pipeline's measurement scope. The interview-based score should be trusted.

### 8.2 non-semantic-name (-4): 5 Consecutive Rejects

**Proposal history**: severity change + score reduction (repeated each time)

**Rejection reason**:
- Intentionally upgraded in the [#200](https://github.com/let-sunny/canicode/issues/200) interview → calibration needs high confidence to override (Rule 3)
- Strip ablation node-names-hierarchy showed 0pp pixel, 2.5% token (easy) → underscoring signal
- However, the value of naming lies in code maintainability/readability, not pixel accuracy → methodology cannot measure this
- Critic consistently at medium confidence — never reached high

**Conclusion**: The value of naming cannot be measured by pixel comparison. Interview-based score retained.

### 8.3 fixed-size-in-auto-layout (-6): Strip Evidence 2:2:1 Mixed

**Proposal history**: -6→-10 (1st), -6→-10 (2nd), -6→-11 (3rd-5th)

**Rejection reason**:
- Strip responsive delta varies by fixture:
  - HURT: desktop-article +30pp, mobile-article +53pp
  - IMPROVED: mobile-about -30pp, desktop-ai-chat -24pp
  - NEUTRAL: desktop-about 0pp
- 2:2:1 mixed → no clear direction
- Need fixtures from other design systems to confirm the pattern
- Switched to hold at the 5th fixture — waiting for data accumulation

**Conclusion**: Cannot determine direction with current data. Data from other design systems needed.

### 8.4 missing-size-constraint (-8): Recently Changed

**Proposal history**: -5→-10 (1st reject), -5→-8 (2nd **applied**), further increase (3rd-5th reject)

**Rejection reason** (from 3rd onward):
- Just changed from -5 to -8 at the 2nd fixture
- Validation period required before further changes (Rule 2)
- Strip evidence is bidirectional — HURT 2 vs IMPROVED 2 vs NEUTRAL 2
- At the 5th fixture, overscored (-8→-2) and underscored (further increase) were proposed simultaneously → proof of dual nature

**Conclusion**: -8 is a reasonable compromise given current data. Further adjustments after data from other design systems.

### 8.5 raw-value (-4): Validated in the Moderate Range

**Proposal history**: -3→-5 → revised to -4 (1st hold), -3→-4 (2nd **applied**), severity change (3rd-5th reject)

**Rejection reason** (from 3rd onward):
- -4 is settled in the moderate range → current score matches strip evidence
- Additional severity changes (risk→missing-info) require high confidence
- Average 7.4% token reduction across 6 fixtures = moderate → -4 is accurate

**Conclusion**: Fully converged. Current score matches the data.

---

## 9. Conclusions and Next Steps

### 9.1 Convergence Status

- **4 consecutive runs with no changes**: After mobile-about, 0 additional score changes across 4 fixtures
- **Scores converged within a single design system**: Patterns in Simple Design System are consistent
- Both changes (missing-size-constraint -5→-8, raw-value -3→-4) are based on objective strip ablation data

### 9.2 size-constraints Responsive Feature ([#205](https://github.com/let-sunny/canicode/issues/205)) Evaluation

- Responsive delta measured successfully in 4 of 6 fixtures
- **Dual nature discovered**: Removing fixed heights = worsens quality, removing fixed root width = improves quality
- Without this feature, the responsive impact of missing-size-constraint would have been underestimated

### 9.3 Next Steps

1. **Acquire fixtures from other design systems**: Converged within Simple Design System → need fixtures with different design patterns
2. **Accumulate fixed-size-in-auto-layout data**: 2:2:1 mixed → need directional confirmation from other design systems
3. **Recapture ai-chat fixture screenshots**: mobile-ai-chat has identical background/content colors making responsive comparison meaningless → screenshots need improvement
4. **Run remaining 18 fixtures**: Only 6 of 24 completed. Since they're from the same design system, major changes are unlikely, but other page types (dashboard, settings, etc.) may reveal new patterns

### 9.4 Related Issues

- [#181](https://github.com/let-sunny/canicode/issues/181) — Calibration master issue
- [#205](https://github.com/let-sunny/canicode/issues/205) — size-constraints responsive strip implementation
- [#200](https://github.com/let-sunny/canicode/issues/200) — Score adjustment based on AI implementation interview
- [PR #208](https://github.com/let-sunny/canicode/pull/208) — Strip ablation metric enhancements
- [#194](https://github.com/let-sunny/canicode/issues/194) — Strip ablation pipeline design
- [#139](https://github.com/let-sunny/canicode/issues/139) — Fixture rebuild with interactionDestinations
- [#144](https://github.com/let-sunny/canicode/issues/144) — Structured Critic evidence and early-stop
