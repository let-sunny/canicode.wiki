Two automated pipelines continuously improve canicode's analysis accuracy by measuring actual AI implementation difficulty against predicted scores.

# Overview

```
 Ablation experiments (one-time)
   Establish category weights + baseline signals
         ↓
 Calibration loop (per fixture)          Rule Discovery (planned)
   Validate existing rule scores    ←→   Create new rules from gaps
   data/calibration-evidence.json        data/discovery-evidence.json
         ↓                                        ↓
 rule-config.ts updated                  New rule added to codebase
```

The key insight: **rules and scores should be empirically grounded**, not intuition-based. Calibration closes the feedback loop between "what we predict is hard" and "what actually causes pixel differences." Discovery will extend this by identifying gaps not covered by any existing rule.

# Calibration → Score Tuning

The [Calibration](Calibration) pipeline takes a real Figma fixture, implements it as HTML via AI, and compares pixel-level accuracy against the Figma screenshot. When predicted difficulty (from rule scores) diverges from actual difficulty (from pixel comparison), it proposes score adjustments.

## Calibration Tiers

The pipeline selects a tier based on the analysis grade (percentage score):

| Tier | Condition | Pipeline Steps |
|------|-----------|----------------|
| `"full"` | grade >= 90% | Converter + Measurements + Gap Analysis + Evaluation + Debate |
| `"visual-only"` | grade < 90% | Converter + Measurements only (Gap Analysis + Debate skipped) |

The rationale: designs with low analysis grades have too many issues for meaningful score calibration — the pixel differences are dominated by structural problems, not score inaccuracies. Running the full debate loop on these would produce noisy, unreliable proposals.

Tier thresholds are defined in `CALIBRATION_TIER_THRESHOLDS` in `src/agents/orchestrator.ts`.

## Flow

```
Fixture → Analysis (CLI) → Converter (LLM) → Measurements (CLI)
                                                     ↓
                                        [if tier=full] Gap Analysis (LLM)
                                                     ↓
                                        Evaluation (CLI) → Score proposals
                                                     ↓
                                        Critic (LLM) → Arbitrator (LLM) → rule-config.ts
                                                     ↓
                                        Evidence enrich → Evidence prune
```

### Steps

1. **Analysis** — Run `canicode calibrate-analyze` on the fixture to produce rule analysis and score report
2. **Converter** — LLM implements the full scoped design as one HTML page + 6 stripped variants
3. **Measurements** — CLI runs `html-postprocess` + `visual-compare` + `code-metrics` on baseline and all 6 stripped variants. This step includes **strip ablation**: for each of the 6 `DESIGN_TREE_INFO_TYPES` (`layout-direction-spacing`, `size-constraints`, `component-references`, `node-names-hierarchy`, `variable-references`, `style-references`), the design-tree is stripped of that info type, converted to HTML, and measured. Metrics include similarity delta vs baseline, token delta, HTML bytes/lines, CSS class count, and CSS variable count. These deltas provide objective difficulty measurements per rule category.
4. **Gap Analysis** (full tier only) — LLM examines the diff image, categorizes pixel differences, writes `gaps.json`
5. **Evaluation** — CLI compares predicted vs actual difficulty, strip deltas override Converter self-assessment, proposes score adjustments
6. **Critic** — LLM receives structured evidence (proposals, impact assessments, gaps, prior evidence) and outputs pro/con arguments + confidence per proposal
7. **Arbitrator** — LLM makes final accept/reject decisions, applies accepted changes to `rule-config.ts`
8. **Evidence enrich** — Evaluation appends overscored/underscored findings to `data/calibration-evidence.json`
9. **Evidence prune** — After Arbitrator applies changes, evidence for applied rules is pruned

Evidence accumulates in `data/calibration-evidence.json` across runs, enabling stronger proposals over time.

## Calibration Run Output Files

Each run creates a self-contained directory: `logs/calibration/<fixture>--<timestamp>/`

| File | Description |
|------|-------------|
| `analysis.json` | Rule analysis result |
| `conversion.json` | HTML conversion + similarity + stripDeltas + ruleImpactAssessment + uncoveredStruggles |
| `stripped/<type>.txt` | Stripped design-tree (6 types) |
| `stripped/<type>.html` | HTML from stripped design-tree |
| `gaps.json` | Pixel gap analysis (full tier only) |
| `proposed-rules.json` | List of ruleIds proposed for debate (written by Evaluator) |
| `critic-evidence.json` | Gathered evidence for Critic (impact assessments, gaps, prior evidence) |
| `converter-assessment.json` | Converter's ruleImpactAssessment + uncoveredStruggles (merged into conversion.json by orchestrator) |
| `debate.json` | Critic + Arbitrator decisions |
| `activity.jsonl` | Agent step-by-step timeline |
| `summary.md` | Human-readable summary |
| `output.html` | Generated HTML page |
| `design-tree.txt` | Design tree (structure) |
| `figma.png` | Figma screenshot |
| `code.png` | Code rendering screenshot |
| `diff.png` | Pixel diff image |

# Discovery → New Rules (Planned — not yet implemented)

When implemented, the Discovery pipeline will identify pixel differences **not covered by any existing rule** and create new rules from recurring patterns. The planned design:

```
Gap Analyzer finds uncovered gap → discovery-evidence.json
                                          ↓
/add-rule reads evidence → Researcher → Designer → Implementer
                                                        ↓
                                          A/B Visual Validation → Evaluator → Critic
                                                                                ↓
                                                                    KEEP / ADJUST / DROP
```

The Gap Analyzer will append findings to `data/discovery-evidence.json`, and the `/add-rule` pipeline will read this evidence to find recurring patterns worth codifying as new rules.

# Evidence Flow

| File | Written by | Read by | Pruned when |
|------|-----------|---------|-------------|
| `data/calibration-evidence.json` | Evaluator → enriched by Critic | Critic (next run) | Score adjustment applied |

Evidence is filtered to exclude environment/tooling noise (font CDN, retina/DPI, network artifacts).

# Why Two Pipelines?

**Calibration** (implemented) answers: "Are existing rule scores accurate?"
- Compares predicted vs actual difficulty
- Adjusts scores up or down
- Bounded by existing rules

**Discovery** (planned) will answer: "What are we missing?"
- Will identify gaps not covered by any rule
- Will create entirely new rules
- Unbounded — can discover novel patterns

They are designed to complement each other: calibration ensures existing rules are well-tuned, while discovery will ensure coverage grows over time.

# Ablation Foundation

Both pipelines rest on ablation experiments ([01](Experiment-01-pilot)–[05b](Experiment-05b-ablation-phase2)) that established:

- **Category weights**: structure is dominant (ΔV -10%), token secondary (-4%)
- **Input method**: design-tree >> raw JSON for AI implementation
- **Responsive signal**: structure is the only category affecting viewport changes
- **Fixture requirements**: 270+ nodes needed for reliable signals

These findings are baked into `CATEGORY_WEIGHT` in `scoring.ts` and inform how both pipelines interpret results.

# Related

- [Calibration](Calibration) — Full pipeline details, agents, debate highlights
- [Scoring Model](Scoring-Model) — How scores are calculated
- [Figma MCP vs REST API](Figma-MCP-vs-REST-API) — Data source comparison
- [Decision Log](Decision-Log) — Why we built it this way
