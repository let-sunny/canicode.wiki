CanICode's rule scores and severity levels are continuously validated against actual code conversion difficulty through automated pipelines.

---

# Why Calibrate?

Initial rule scores were intuition-based estimates. A rule flagged as "blocking" with score -10 might turn out to be trivial to work around in practice (overscored), or a "suggestion" at -2 might actually cause significant conversion difficulty (underscored).

The calibration pipeline validates scores by:
1. Implementing the entire scoped design as one HTML page
2. Measuring pixel-level similarity against the Figma screenshot (`visual-compare`)
3. Analyzing diff images to categorize pixel gaps
4. Proposing score adjustments when predicted and actual difficulty diverge

---

# Pipeline Structure

```
/calibrate-loop <fixture>

Step 1 — Analysis (CLI)
  Run canicode calibrate-analyze to identify issues and group by node.

Step 2 — Converter (Subagent)
  Implement the ENTIRE scoped design as one HTML page.
  Run visual-compare for pixel-level similarity against Figma screenshot.

Step 3 — Gap Analyzer (Subagent)
  Analyze the diff image between Figma screenshot and generated code.
  Categorize each pixel difference (spacing, color, typography, layout, etc.).
  Append uncovered gaps to data/discovery-evidence.json.

Step 4 — Evaluation (CLI)
  Compare predicted difficulty (from rule scores) vs actual difficulty.
  Generate score adjustment proposals.
  Append overscored/underscored findings to data/calibration-evidence.json.

Step 5 — Critic (Subagent)
  Challenge each proposal against rejection rules:
  - Rule 1: Low confidence + fewer than 2 supporting cases → reject
  - Rule 2: Change exceeds 50% of current value → cap at midpoint
  - Rule 3: Severity change without high confidence → reject

Step 6 — Arbitrator (Subagent)
  Make final decisions:
  - Both approve → apply Runner's value
  - Critic rejects → keep current score
  - Critic revises → apply Critic's conservative value
  Commits approved changes to rule-config.ts.

Step 6.5 — Prune Evidence
  Remove evidence for rules that were just adjusted from
  data/calibration-evidence.json (applied rules) and
  data/discovery-evidence.json (covered gaps).
```

## Tiered Approach

Not all fixtures go through the full pipeline. The tier is determined by `calibrate-analyze` CLI and output as `calibrationTier` in `analysis.json`:

| Tier | Grade | Pipeline | Rationale |
|------|-------|----------|-----------|
| `full` | A+ and above (≥90%) | Converter + Gap Analysis | High-quality designs benefit from gap analysis |
| `visual-only` | Below A (<90%) | Converter + visual-compare only | Low-scoring designs need score validation the most |

**Always run the Converter** regardless of tier.

## Agents

| Agent | Role | Can edit rule-config.ts? |
|-------|------|------------------------|
| **Runner** | Runs analysis, extracts proposals | No |
| **Converter** | Implements entire design as HTML, runs visual-compare | No |
| **Gap Analyzer** | Categorizes pixel differences from diff image | No |
| **Evaluator** | Compares predicted vs actual difficulty | No |
| **Critic** | Applies rejection heuristics, caps excessive changes | No |
| **Arbitrator** | Makes final decisions, commits changes | Yes |

---

# Running Calibration

## Single Fixture

```
/calibrate-loop fixtures/material3-kit-1
```

| Step | Agent | Output | Description |
|------|-------|--------|-------------|
| 0 | Orchestrator | Run directory created | `logs/calibration/<name>--<timestamp>/` |
| 1 | CLI | `analysis.json` | Rule analysis — which rules flagged what |
| 2 | Converter | `output.html`, `figma.png`, `code.png`, `diff.png`, `conversion.json` | Implements the entire design as HTML, runs visual-compare |
| 3 | Gap Analyzer | `gaps.json` | Categorizes pixel differences, appends uncovered gaps to `data/discovery-evidence.json` |
| 4 | Evaluator | `summary.md` | Score vs actual impact comparison, appends to `data/calibration-evidence.json` |
| 5 | Critic | `debate.json` | Reviews proposals: APPROVE / REJECT / REVISE |
| 6 | Arbitrator | `debate.json` (appended), `rule-config.ts` | Makes final decisions, applies approved changes, commits, prunes evidence |

## Multiple Fixtures (Nightly)

```
/calibrate-night fixtures/
```

Auto-discovers active fixtures (`fixtures/*/data.json`). Runs `/calibrate-loop` per fixture sequentially.

- `applied=0` means the fixture has converged (scores are stable) → moved to `fixtures/done/`
- Next run automatically skips converged fixtures
- To re-calibrate a converged fixture, move it back from `fixtures/done/` to `fixtures/`

## Reviewing the Report

Open `logs/calibration/REPORT.md` the next morning. Key sections:

| Section | What to look for | Action |
|---------|-----------------|--------|
| **Similarity per run** | Low similarity = hard design | Consider adding more rules for that pattern |
| **Repeating patterns** | Same gap in 3+ fixtures | Strong candidate for `/add-rule` |
| **Rule score vs impact** | Overscored or underscored | Score will auto-adjust in next calibration |
| **New rule candidates** | Pattern in 4/6 fixtures | Run `/add-rule` |
| **Never flagged rules** | Rule never triggered | Consider `enabled: false` in `rule-config.ts` |

---

# Rule Discovery Pipeline

New rules are added through a 6-agent pipeline (`/add-rule`):

```
/add-rule "concept" fixtures/path

Step 1 — Researcher: explore fixture data + data/discovery-evidence.json
Step 2 — Designer: propose rule spec (ID, category, severity, score)
Step 3 — Implementer: write rule code + tests
Step 4 — A/B Visual Validation: implement design with/without the rule's data, compare similarity
Step 5 — Evaluator: measure impact, false positives, visual improvement
Step 6 — Critic: decide KEEP / ADJUST / DROP
```

After KEEP or ADJUST, discovery evidence for the rule's category is pruned from `data/discovery-evidence.json`.

## Known Limitations

1. **A/B validation requires AI to generate "missing" data.** For metadata rules (e.g., component descriptions), Test B needs AI-generated descriptions as proxy.
2. **Test fixtures with both positive and negative cases needed.** Current fixtures tend to be all-or-nothing.
3. **Font rendering differences.** Playwright uses system fonts; Figma renders with embedded fonts. This creates a baseline similarity gap (~3-5%).

---

# Cross-Run Evidence

Evidence accumulates across calibration sessions in `data/`:

- **`data/calibration-evidence.json`** — Overscored/underscored rules. Fed back to the Evaluator in subsequent runs.
- **`data/discovery-evidence.json`** — Uncovered gaps not covered by existing rules. Fed to the `/add-rule` Researcher.

Discovery evidence is filtered to exclude environment/tooling noise (font CDN differences, retina/DPI scaling, network artifacts, CI constraints). Evidence is pruned after rules are applied (calibration) or new rules are created (discovery).

---

# Scoring Weights

## Density vs Diversity (0.7 / 0.3)

```
Final Score = (Density × 0.7) + (Diversity × 0.3)
```

- **Density (70%)** — How many issues per node? A file with 100 issues across 10 nodes is worse than 100 issues across 1000 nodes.
- **Diversity (30%)** — How many different rule types are violated? Failing 5 different rules is worse than failing the same rule 5 times.

## Density Weighting

Density now uses per-rule `calculatedScore` (absolute value of `score × depthWeight`) from the rule engine, not flat severity weights. This means `no-auto-layout` (score: -10, depthWeight: 1.5) contributes 15 to density at root, while `non-semantic-name` (score: -1) contributes 1. Calibration loop score adjustments flow directly through to user-facing scores.

---

# Score Adjustment History

Rule scores in `src/core/rules/rule-config.ts` have been adjusted through multiple calibration cycles across different fixture files.

Each adjustment requires:
- Minimum 2 supporting cases at medium+ confidence
- Change magnitude within 50% of current value per cycle
- Severity changes require high confidence
- All changes committed with fixture source and reasoning

The full calibration log is auto-generated via `/calibrate-loop` and stored in `logs/calibration/<name>--<timestamp>/activity.jsonl`.

---

# Inspecting a Run

Every run is a self-contained directory:

```
logs/calibration/material3-kit-1--2026-03-24-0800/
├── analysis.json       # Which rules flagged what
├── conversion.json     # Conversion result + similarity score
├── output.html         # Generated HTML (open in browser)
├── design-tree.txt     # Design tree used for conversion
├── figma.png           # Original Figma screenshot
├── code.png            # AI-generated code screenshot
├── diff.png            # Pixel diff (red = differences)
├── gaps.json           # Why differences exist, categorized
├── debate.json         # Critic + Arbitrator decisions
├── activity.jsonl      # Step-by-step timeline with durations
└── summary.md          # Human-readable summary
```

For rule discovery:

```
logs/rule-discovery/text-alignment-mismatch--2026-03-25/
├── research.json       # Researcher findings
├── design.json         # Rule specification
├── evaluation.json     # Test results + verdict
├── decision.json       # Critic's KEEP/ADJUST/DROP
├── activity.jsonl      # Timeline
└── summary.md          # Human-readable summary
```

---

# Full Cycle

```
 Prepare fixtures (save-fixture)
         ↓
 Nightly (/calibrate-night) ←────────────────┐
   scan fixtures/*/data.json                  │
   run /calibrate-loop per fixture            │
   converged → fixtures/done/                 │
   generate REPORT.md                         │
         ↓                                    │
 Morning review (REPORT.md)                   │
   repeating gaps → new rule candidates       │
   overscored rules → auto-adjusted next run  │
   never-flagged → disable manually           │
         ↓                                    │
 Rule discovery (/add-rule)                   │
   6-agent pipeline                           │
   KEEP / ADJUST / DROP                       │
         ↓                                    │
 New rule included in next calibration ───────┘
```

---

# Debate Highlights

Real excerpts from calibration debates across 5 fixtures and 7+ rounds.

## deep-nesting: -10 → -4 (over 4 rounds)

**Round 1 — Runner proposed -10 → -2:**
> Converter: "deep-nesting flagged on all 5 nodes but actual impact was easy — depth alone is not the primary conversion barrier."

**Critic rejected (-80% change):**
> "Rule 2: proposed change exceeds 50% cap. Midpoint -6 applied."

**Round 2 — Runner proposed -6 → -2 again:**
> Critic: "Same excessive reduction. Conversion log shows mixed difficulty — easy for well-structured auto-layout, moderate for layout containers. Revised to -4."

**Round 4 — Stabilized at -4 (risk):**
> Arbitrator: "Confirmed at -4. Cross-fixture evidence consistently shows depth adds verbosity but rarely blocks conversion."

## raw-color: -10 → -2 (over 3 rounds) — *now merged into `raw-value` (score: -3)*

**Round 1 — Runner proposed -10 → -2:**
> Converter: "raw-color flagged on 4 nodes with `visible: false` fills — these are Figma ghost layers. Actual impact: easy."

**Critic approved direction, capped magnitude:**
> "High confidence, 4 cases. But -10 → -2 is 80% change. Revised to -6."

**Round 2 — -6 → -4:**
> "4 easy-difficulty cases again. High confidence. Midpoint -4 approved."

**Round 3 — -4 → -2:**
> Runner: "4 cases, all easy. raw-color on invisible fills is noise, not a real conversion difficulty."
> Critic: "Approved. 50% change within limit. Severity to missing-info approved at high confidence."

## no-auto-layout: oscillation between -5 and -8

**The problem:** Icon nodes scored "easy" (overscored), but layout containers scored "hard" (underscored). Same rule, opposite signals.

**Round 3 — Critic caught the conflict:**
> "Runner proposes -2 (overscored) and -10 (underscored) for the same rule simultaneously. Both rejected — contradictory evidence."

**Resolution:** After applying the node filter to exclude icons from conversion candidates, the rule stabilized at -5 → -7. Only layout containers were evaluated, giving consistent "hard" signals.

## Critic rejection patterns

Most rejections fell into two categories:

**1. Insufficient evidence (Rule 1) — 70% of rejections:**
> "Low confidence + 1 case. Minimum threshold is 2 cases at medium confidence."

**2. Excessive change (Rule 2) — 25% of rejections:**
> "Proposed change of 67% exceeds the 50% per-round cap. Midpoint applied."

The Critic's conservatism prevented score whiplash — without it, `no-auto-layout` would have oscillated between -2 and -10 indefinitely.

---

# Gap Analysis

The Gap Analyzer (Step 3) examines the diff image between Figma screenshot and AI-generated code. Each gap is categorized (spacing, color, typography, layout, etc.) and assessed:
- **Covered by existing rule?** — validates that rule's relevance
- **Actionable but no rule?** — candidate for rule discovery (appended to `data/discovery-evidence.json`)
- **Rendering artifact?** — not actionable (font smoothing, anti-aliasing, retina/DPI)

Gap data is also saved per run in `logs/calibration/*/gaps.json`.

---

# Pipeline Feedback (2026-03-24)

Architectural review of the calibration pipeline with improvement suggestions.

## Critical Issues

1. **Evaluation agent has systematic overscoring bias** — When a flagged rule has no corresponding `ruleRelatedStruggle` from the Converter and overall difficulty is easy/moderate, it's classified as "overscored" with `actualDifficulty: "easy"`. Missing mention ≠ no impact. Suggestion: Classify as "validated" when no struggle, only "overscored" when Converter explicitly says easy.

2. **Size mismatch kills similarity score** — When Figma and code screenshots have different dimensions, similarity is forced to 0%. Suggestion: After resizing, use actual pixelmatch result with a small penalty for size mismatch.

## Moderate Issues

3. **Convergence check too aggressive** — A fixture is moved to `done/` when `applied=0`, but this can mean the Critic rejected valid proposals. Suggestion: Require `applied=0 AND rejected=0 AND revised=0`.

4. **No regression detection across multi-fixture runs** — Sequential fixtures can modify `rule-config.ts`, breaking earlier calibration. Suggestion: Re-run evaluation on all fixtures with final config.

5. **Tuning agent only uses mode for difficulty aggregation** — With 2 "easy" and 1 "hard", the hard case is ignored. Suggestion: Use worst-case or weighted average.

6. **Critic's 50% change rule creates unnecessary iterations** — A -10 → -2 change takes 3+ rounds. Suggestion: Allow large changes with high confidence + 3+ cases.

7. **Gap Analyzer output lacks schema validation** — Free-form LLM JSON with inconsistent field names. Suggestion: Define Zod schema.

## Minor Issues

8. **Grade threshold cliff** — Below threshold, visual comparison is skipped entirely. Suggestion: Gradual degradation.
9. **Duplicate Playwright browser management** — `code-renderer.ts` and `visual-compare.ts` both launch Chromium independently.

---

# Fixture Analysis Validity

Subjective engineering judgment on whether `canicode analyze` results oversell or undersell AI implementation difficulty.

## Cross-cutting Patterns

- **Invisible layers + raw color clusters** — Grade can look decent while tree carries noise. AI may mis-order or mis-style visible content.
- **Unscoped large trees** — Low grades from mixing many screens. Single scoped frame might be much higher in isolation.
- **Design-system spacing spam** — Systematic issues look worse than they are for template-aware AI. But many pixel drift opportunities for first-try AI.
- **Numeric / generic naming** — Bad names matter less for vision-heavy codegen. Separate semantic naming from implementation difficulty.

## Raising Validity

1. Always pair headline grade with visual-compare on the same scoped node
2. Publish whether the run was scoped and node count (provenance)
3. Calibrate rule weights using pixel delta categories, not issue count alone
4. Two summaries in reports: "handoff / DS hygiene" vs "likely first visual-compare (AI)"
