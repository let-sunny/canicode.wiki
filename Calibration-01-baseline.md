> First full calibration after 16-rule / 6-category reorganization
> Date: 2026-03-30 | Fixtures: 10/24 | Applied: 0 | Model: claude-opus-4-6 (Converter), claude-sonnet-4-6 (Critic)

---

# Background

After rule reorganization (#154 category change, #163 rule condition review, #166 naming fix), scores need validation against actual implementation difficulty. #182 added responsive viewport comparison to the pipeline.

# Design

24 fixtures run sequentially. Each fixture: Analysis → Converter (HTML generation + visual-compare × 2) → Evaluation → Critic → Arbitrator.

# Results (10/24)

## Similarity

| Fixture | Type | Nodes | Sim | Resp | Delta | Tokens |
|---------|------|-------|-----|------|-------|--------|
| desktop-about | desktop | 301 | 96% | 52% | 44%p | 93K |
| desktop-ai-chat | desktop | 177 | 95% | 59% | 36%p | 70K |
| desktop-article | desktop | 122 | 97% | 58% | 39%p | 75K |
| desktop-contact-us | desktop | 154 | 93% | 57% | 36%p | 65K |
| desktop-home-page | desktop | 188 | 95% | 96% | -1%p | 74K |
| desktop-landing-page | desktop | 256 | 97% | 93% | 4%p | 98K |
| mobile-product-detail | mobile | 291 | 84% | 39% | 45%p | 96K |
| desktop-portfolio | desktop | 236 | 96% | 89% | 7%p | 68K |
| mobile-landing-page | mobile | 246 | 93% | 43% | 50%p | 87K |
| desktop-pricing | desktop | 273 | 91% | 92% | -1%p | 77K |

**Average**: original 93.7%, responsive 66.8%, delta 26.0%p, tokens 80K

## Responsive Inference Success/Failure

| Result | Desktop | Mobile | Notes |
|--------|---------|--------|-------|
| Success (delta ≤7%p) | 3/8 (38%) | 0/2 | AI inferred `width:100%;min-width` pattern |
| Failure (delta >30%p) | 5/8 (62%) | 2/2 | AI used design-tree's fixed width as-is |

Success: desktop-home-page, desktop-landing-page, desktop-pricing
Failure: all others

**Mobile inference impossible** — 375→768px requires layout transformation (1-col → 2-col) that cannot be inferred without breakpoint data.

## Score Changes: 0

All proposals rejected by Critic. Causes:

| Rejection Rule | Affected | Explanation |
|---------------|----------|-------------|
| Rule 1 (insufficient cases) | most | First calibration, only 1-2 cases per rule |
| Rule 2 (excessive change) | minor rules | -1 → -5 (400%) etc. |
| Rule 3 (severity change) | most | Severity changes require high confidence |
| Contradictory | responsive-critical | Same rule overscored in some fixtures, underscored in others |

## Converter Impact Consistency

| Rule Category | Converter Rating | Consistent across 10? |
|--------------|-----------------|----------------------|
| pixel-critical | No issues flagged | - |
| responsive-critical | LOW~MEDIUM (fixture-dependent) | Inconsistent |
| code-quality | LOW | Consistent |
| token-management | LOW (zero pixel impact) | Consistent |
| interaction | LOW (unmeasurable) | Consistent |
| minor | LOW~negligible | Consistent |

# Key Findings

## 1. Original similarity is high (avg 93.7%)

design-tree's CSS-ready data is effective for AI implementation. Most achieve 90%+. Mobile slightly lower (84-93%) due to font rendering differences.

## 2. Responsive depends on AI inference ability

Same design data, different outcomes: AI infers `width:100%` → success (delta <10%p), doesn't → failure (delta >30%p). This is **AI non-determinism**, not design data quality.

Subagent temperature control is unavailable (Agent SDK doesn't support it), so rerunning the same fixture may produce different results.

## 3. Rules unmeasurable by pixel diff

- **missing-interaction-state**: hover/focus don't appear in static screenshots. Ablation confirmed: AI generates 0 `:hover` rules without hover data (0/3 fixtures).
- **raw-value**: token management issue, not pixel accuracy. Converter always rates LOW.
- **minor rules** (naming): ablation ΔV < 2%. Converter negligible.

These rule scores cannot be validated by the calibration pipeline — alternative methodology needed (code quality metrics, token count comparison).

## 4. Critic's contradictory evidence handling is too conservative

responsive-critical rules: 3/10 success, 7/10 failure. "70% failure rate" is a clear signal, but Critic treats contradiction as "direction unknown = reject". Should calculate expected difficulty from success/failure **ratio** instead. See #184.

# Issues Identified

1. **Critic contradictory evidence** (#184) — "contradiction = reject" → ratio-based difficulty calculation
2. **Pixel diff limitation** ��� interaction, token-management, minor rules unmeasurable by this pipeline. Need code metrics (cssClassCount, cssVariableCount) integration
3. **Mobile responsive** — 375→768px is always a layout transformation. Mobile fixture responsive delta is inherently high. Reconsider whether mobile responsive comparison is meaningful
4. **Converter's autonomous inference** �� Adding `width:100%` not present in design data. Is this "AI doing well" or "measurement contamination"? Policy decision needed

# Next Steps

- Complete remaining 14 fixtures (Phase 1)
- Fix Critic contradictory evidence handling (#184) before Phase 2
- Phase 2: discovery evidence analysis + add-rule
- Phase 3: full re-analysis + grade baseline
