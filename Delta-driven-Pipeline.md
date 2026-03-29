Two automated pipelines continuously improve canicode's analysis accuracy by measuring actual AI implementation difficulty against predicted scores.

# Overview

```
 Ablation experiments (one-time)
   Establish category weights + baseline signals
         ���
 Calibration loop (per fixture)          Rule Discovery (on demand)
   Validate existing rule scores    ←→   Create new rules from gaps
   data/calibration-evidence.json        data/discovery-evidence.json
         ↓                                        ↓
 rule-config.ts updated                  New rule added to codebase
```

The key insight: **rules and scores should be empirically grounded**, not intuition-based. Both pipelines close the feedback loop between "what we predict is hard" and "what actually causes pixel differences."

# Calibration → Score Tuning

The [Calibration](Calibration) pipeline takes a real Figma fixture, implements it as HTML via AI, and compares pixel-level accuracy against the Figma screenshot. When predicted difficulty (from rule scores) diverges from actual difficulty (from pixel comparison), it proposes score adjustments.

```
Fixture → Analysis → AI Implementation → Visual Compare → Gap Analysis
                                                              ↓
                                              Score proposals (over/underscored)
                                                              ↓
                                              Critic → Arbitrator → rule-config.ts
```

Evidence accumulates in `data/calibration-evidence.json` across runs, enabling stronger proposals over time.

# Discovery → New Rules

When the Gap Analyzer identifies pixel differences **not covered by any existing rule**, it appends findings to `data/discovery-evidence.json`. The `/add-rule` pipeline reads this evidence to find recurring patterns worth codifying.

```
Gap Analyzer finds uncovered gap → discovery-evidence.json
                                          ↓
/add-rule reads evidence → Researcher → Designer → Implementer
                                                        ↓
                                          A/B Visual Validation → Evaluator → Critic
                                                                                ↓
                                                                    KEEP / ADJUST / DROP
```

# Evidence Flow

| File | Written by | Read by | Pruned when |
|------|-----------|---------|-------------|
| `data/calibration-evidence.json` | Evaluator (calibration) | Critic (next calibration run) | Score adjustment applied |
| `data/discovery-evidence.json` | Gap Analyzer (calibration) | Researcher (`/add-rule`) | New rule created |

Both evidence files are filtered to exclude environment/tooling noise (font CDN, retina/DPI, network artifacts).

# Why Two Pipelines?

**Calibration** answers: "Are existing rule scores accurate?"
- Compares predicted vs actual difficulty
- Adjusts scores up or down
- Bounded by existing rules

**Discovery** answers: "What are we missing?"
- Identifies gaps not covered by any rule
- Creates entirely new rules
- Unbounded — can discover novel patterns

They complement each other: calibration ensures existing rules are well-tuned, discovery ensures coverage grows over time.

# Ablation Foundation

Both pipelines rest on ablation experiments ([01](Experiment-01-pilot)–[05b](Experiment-05b-ablation-phase2)) that established:

- **Category weights**: structure is dominant (ΔV -10%), token secondary (-4%)
- **Input method**: design-tree >> raw JSON for AI implementation
- **Responsive signal**: structure is the only category affecting viewport changes
- **Fixture requirements**: 270+ nodes needed for reliable signals

These findings are baked into `CATEGORY_WEIGHT` in `rule-config.ts` and inform how both pipelines interpret results.

# Related

- [Calibration](Calibration) — Full pipeline details, agents, debate highlights
- [Scoring Model](Scoring-Model) — How scores are calculated
- [Decision Log](Decision-Log) — Why we built it this way
