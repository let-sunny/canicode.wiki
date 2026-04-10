# Round-Trip Integration

> **Epic**: [#241 — canicode as quality gate in Figma MCP round-trip workflow](https://github.com/let-sunny/canicode/issues/241)

## Core Value

**Reduce token waste by running analysis before code generation.**

```
Without canicode:
  Design → Code gen (tokens) → bad result → add gotcha → regen (tokens) → repeat...

With canicode:
  Design → Analyze → Gotcha survey → Gotchas ready → Code gen (tokens ×1) → good result
```

## canicode's Role — Two Things Only

| Role | Description | Status |
|------|-------------|--------|
| **Diagnosis** | Find where design info is lacking | Done (analyze) |
| **Gotcha elicitation** | Ask users about lacking points, save as gotcha | To implement (#236) |

Post-implementation verification, iteration, and round-trip loops are the user's natural workflow. canicode does NOT orchestrate the round-trip loop.

## canicode vs Gotchas — Different Layers

- **Gotchas**: General implementation know-how — accumulated by humans ("use touch target ≥44px on mobile", "use linear-gradient for gradients")
- **canicode rules**: Structural issue detection for a specific design ("this frame has no auto-layout")
- **Analysis score = gotcha burden predictor**: Lower score = more manual gotchas needed

```
S-grade → near-zero gotchas needed → AI implements directly
D-grade → many gotchas needed → humans must write each one manually
```

canicode does NOT generate gotchas automatically. It **finds where gotchas are needed** and **helps users write them** through guided survey questions.

## End-to-End Flow

```mermaid
flowchart TD
    A["① Analyze\n(canicode analyze)"] -->|"S/A grade: no gotchas needed"| C["③ Code gen\n(Figma MCP + AI)"]
    A -->|"C/D grade: high gotcha burden"| B["② Gotcha survey\n(question per issue → user answers)"]
    B -->|"Save as skill file"| C
    C --> D["User reviews result\n(not canicode's job)"]
```

## Gotcha Storage — Figma MCP Skills System

Figma MCP skills are **markdown files** read by the agent as context. No API, no server, no registration.

```
.claude/skills/
├── figma-use/                      ← Figma built-in (foundation)
├── figma-implement-design/         ← Figma built-in (code gen)
├── canicode/                       ← Existing (run analysis)
└── canicode-gotchas/               ← NEW (survey results saved here)
    └── SKILL.md
```

**Important**: Skills are NOT guaranteed to auto-load. The agent routes based on the `description` field in frontmatter. The connection mechanism between canicode analysis and gotcha skill needs design — options:
- A) canicode analysis skill explicitly references gotcha skill
- B) Gotchas included directly in analysis skill output
- C) User explicitly invokes gotcha skill before code gen

## Position in Figma MCP Skills Hierarchy

```
Figma MCP Skills:
├── figma-use           (foundation — "how to operate Figma")
├── gotchas             (implementation know-how — human-accumulated)
├── custom skills       (team-level — "we use Tailwind")
└── canicode            (design diagnosis + gotcha elicitation)
```

canicode is a **diagnosis layer**, not a gotcha layer. It helps create designs (or prepare gotchas) so that code generation succeeds on the first try.

## Sub-issues

**Core**
- [#236](https://github.com/let-sunny/canicode/issues/236) — Gotcha survey generation + skill file storage

**Supporting**
- [#238](https://github.com/let-sunny/canicode/issues/238) — Figma canvas annotation write-back
- [#242](https://github.com/let-sunny/canicode/issues/242) — CLI internal/external command reorganization

**Research**
- [#239](https://github.com/let-sunny/canicode/issues/239) — design-tree vs get_design_context token efficiency
- [#240](https://github.com/let-sunny/canicode/issues/240) — Code→Figma automation

## Implementation Order

1. **#236** (High) — Core. Gotcha survey design + skill file mechanism
2. **#238** (Medium) — Deliver analysis results to designers inside Figma
3. **#239 + #240** (Low) — Research
