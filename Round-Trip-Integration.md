# Round-Trip Integration

> **Epic**: [#241 — canicode as quality gate in Figma MCP round-trip workflow](https://github.com/let-sunny/canicode/issues/241)

Canonical architecture detail lives in-repo: **[ADR-004](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-004-score--gotcha-burden-prediction)** (score ↔ gotcha burden), **[ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017-rulegotcha-output-channels--rule-based-best-practice-detection-gotcha-as-annotation-output)** (rule vs gotcha output channels), **[ADR-009](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-009-gotcha-delivery-via-orchestration-skill)** / **[ADR-010](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-010-roundtrip--gotcha-answers-applied-back-to-figma-design)** (orchestration + apply back to Figma).

## Core Value

**Reduce token waste by running analysis before code generation.**

```
Without canicode:
  Design → Code gen (tokens) → bad result → add gotcha → regen (tokens) → repeat...

With canicode:
  Design → Analyze → Gotcha survey → Answers applied / saved → Code gen (tokens ×1) → good result
```

## canicode's Role

| Role | Description |
|------|-------------|
| **Diagnosis** | `analyze` — rule-based detection on the design tree; readiness score and per-rule issues |
| **Gotcha elicitation** | `gotcha-survey` — questions derived from the same detection pass; answers for downstream implementation or round-trip apply |

Post-implementation verification and iteration are the user's workflow. canicode does not own the final code-generation step — that runs in Figma's **`figma-implement-design`** skill after the design is information-complete (see [ADR-013](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md) scope boundary in the repo Decision Log).

## Score and gotchas — parallel outputs (ADR-004 + ADR-017)

**Analysis score predicts gotcha burden** (ADR-004): a lower grade usually means more manual clarification before implementation is faithful. Score and gotchas are **not** the same mechanism — they are **parallel outputs from the same detection pass**:

| Output | What it represents |
|--------|---------------------|
| **Rule / score channel** | Best-practice readiness — structural and systemic issues that affect the grade |
| **Gotcha / annotation channel** | Missing context Figma cannot encode — surfaced as survey prompts and (with round-trip) annotations for `figma-implement-design` |

So:

```
S/A-grade → few or no survey questions → smoother handoff to implementation
D-grade → more issues and more prompts → higher annotation burden
```

Gotcha **answers** do not erase rule scores: scores reflect design best-practice state; answers improve **annotation completeness**. The two stay correlated but independent (ADR-017).

## Rules — two purposes (ADR-017)

Rules stay **rule-triggered** (every survey item ties to a rule), but rules differ by **primary purpose**:

| Rule purpose | Primary output | Typical score | Example |
|--------------|----------------|---------------|---------|
| **Violation** | Score penalty (best-practice broken) | stronger negatives | `no-auto-layout`, `fixed-size-in-auto-layout` |
| **Info-collection** | Annotation / intent questions | low penalty (−1 or 0) | `missing-prototype`, `missing-size-constraint` (post-#403) |

Info-collection rules exist because **Figma cannot represent the information natively**, not necessarily because the layout is “wrong.” Violation rules flag structural problems; both can still emit gotcha prompts where implementation context is missing.

## Two kinds of “gotcha” in the ecosystem

- **Team / human know-how** — conventions accumulated outside analysis (“we use 8px grid”, brand notes). Not emitted by canicode unless you capture them yourself.
- **Rule-triggered survey** — questions **generated from** `analyze` results (`gotcha-survey` MCP or CLI). These are the annotation-oriented prompts aligned with ADR-017.

canicode **does** generate the **survey** from rule hits; it does not replace human design-process knowledge — the two layers complement each other.

## End-to-End Flow

```mermaid
flowchart TD
    A["① Analyze\n(canicode analyze)"] -->|"Ready / few issues"| C["③ Code gen\n(figma-implement-design)"]
    A -->|"Issues + survey questions"| B["② Gotcha survey\n(answers per rule / node)"]
    B -->|"Skill file +/or round-trip apply"| C
    C --> D["User reviews implementation\n(not canicode's job)"]
```

For **analyze → survey → apply to Figma → re-analyze**, use the **`canicode-roundtrip`** orchestration skill (ADR-009 / ADR-010); standalone survey use **`canicode-gotchas`**.

## Gotcha Storage — Figma MCP Skills

Skills are **markdown** (and bundled helpers where applicable) read by the agent. Typical layout after `canicode init`:

```
.claude/skills/
├── figma-use/                 ← Figma built-in
├── figma-implement-design/    ← Figma built-in (code gen — downstream of canicode)
├── canicode/                  ← Run analysis
├── canicode-gotchas/          ← Survey workflow; per-design answers in SKILL.md
└── canicode-roundtrip/        ← Full round-trip: analyze → survey → apply → re-analyze
```

Skills are not guaranteed to auto-load — routing depends on the skill `description` and user invocation. **`canicode-roundtrip`** is the supported handoff that chains analysis + gotcha + Figma apply; **`figma-implement-design`** does not auto-discover other skills (ADR-009).

## Position in the skills stack (conceptual)

```
Figma MCP skills:
├── figma-use              (operate Figma)
├── figma-implement-design (implementation from design context)
├── canicode               (diagnose design — analyze)
├── canicode-gotchas       (collect answers — survey)
├── canicode-roundtrip     (orchestrate diagnose → gotcha → apply → ready for implement-design)
└── team custom skills     (stack, tokens, etc.)
```

canicode is the **design information gate** upstream of `figma-implement-design`: it closes gaps the codegen skill cannot infer from raw structure alone.

## Historical sub-issues (context)

Older tracking items when the round-trip story was still being split across issues:

**Core**
- [#236](https://github.com/let-sunny/canicode/issues/236) — Gotcha survey generation + skill file storage

**Supporting**
- [#238](https://github.com/let-sunny/canicode/issues/238) — Figma canvas annotation write-back
- [#242](https://github.com/let-sunny/canicode/issues/242) — CLI internal/external command reorganization

**Research**
- [#239](https://github.com/let-sunny/canicode/issues/239) — design-tree vs get_design_context token efficiency
- [#240](https://github.com/let-sunny/canicode/issues/240) — Code→Figma automation

For current behavior and boundaries, prefer **ADR-004, ADR-009, ADR-010, ADR-013, ADR-017** in the repo over this list.
