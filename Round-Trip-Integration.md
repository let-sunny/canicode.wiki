# Round-Trip Integration

> **Epic**: [#241 — canicode as quality gate in Figma MCP round-trip workflow](https://github.com/let-sunny/canicode/issues/241)

## Background

The Figma MCP livestream ([From Claude Code to Figma — and Back Again](https://fig-events.figma.com/claude-to-figma/), 2026-04) demonstrated a round-trip workflow: Design → Code → Modify → Design. However, three limitations were observed:

| Timestamp | Limitation | Description |
|-----------|-----------|-------------|
| 23:19 | Imperfect initial output | Card component icons and image placement rendered incorrectly |
| 27:28 | Manual iteration | No objective measure of code-design match; repeated manual comparison |
| 49:06 | Manual gotcha accumulation | Trial-and-error knowledge must be hand-written into Skills documents |

### canicode vs gotchas — different layers

Gotchas are general implementation know-how written by humans as Skills ("use touch target ≥44px on mobile", "use CSS linear-gradient for gradients", etc.). canicode rules detect structural issues in a specific design ("this frame has no auto-layout"). They are different layers.

**Key relationship: canicode analysis score = predictor of gotcha burden.**

```
S-grade design → near-zero gotchas needed → AI implements directly
D-grade design → many gotchas needed → humans must write them manually
                                         "this is flex column"
                                         "this color is #333"
                                         "this gap is 16px" ...
```

canicode does NOT generate gotchas. It **eliminates the need for gotchas** by helping fix the design upfront.

## End-to-End Flow

```mermaid
flowchart TD
    A["① Pre-flight<br/>(canicode analyze)"] -->|"NG: high gotcha burden"| D["④ Annotate<br/>(write issues to Figma canvas)<br/>#238"]
    D --> F["Designer fixes in Figma"]
    F --> A
    A -->|"OK: no gotchas needed"| B["② Code Gen<br/>(Figma MCP get_design_context)<br/>#236"]
    B --> C["③ Verify<br/>(canicode visual-compare)<br/>#237"]
    C -->|"OK (≥90%)"| E["✅ Done"]
    C -->|"NG (<90%)"| G["⑤ Iterate<br/>(diff feedback)"]
    G --> B
```

### Step Details

#### ① Pre-flight — Is the design AI-ready?

- **Tool**: `canicode analyze`
- **Role**: Run analysis before code generation. Predicts gotcha burden based on score.
  - High score → proceed to code gen without gotchas
  - Low score → feedback to designer: "fix these issues and gotchas won't be needed"
- **3 values provided**:
  1. **Gotcha burden prediction**: lower score = more manual gotchas needed
  2. **Problem location**: which frames/components create gotcha burden
  3. **Fix guidance**: "fix the design and gotchas become unnecessary"
- **Issue**: [#236](https://github.com/let-sunny/canicode/issues/236)

#### ② Code Gen — Generate code

- **Tool**: Figma MCP `get_design_context`
- **Role**: Designs that pass ① can be implemented directly by AI without gotchas.
- **Issue**: [#236](https://github.com/let-sunny/canicode/issues/236)

#### ③ Verify — Does the code match the design?

- **Tool**: `canicode visual-compare`
- **Role**: Pixel-level comparison of rendered code vs Figma screenshot. Returns objective similarity % and diff image.
- **Threshold**: ≥90% similarity = pass (threshold TBD based on real-world data)
- **Issue**: [#237](https://github.com/let-sunny/canicode/issues/237)

#### ④ Annotate — Show issues in Figma

- **Tool**: Figma MCP `use_figma` + canicode analysis
- **Role**: Write analysis issues directly to the Figma canvas as visual annotations. Designers see feedback without leaving Figma.
- **Issue**: [#238](https://github.com/let-sunny/canicode/issues/238)

#### ⑤ Iterate — Converge toward the design

- **Tool**: `visual-compare` diff feedback
- **Role**: Feed the diff image and specific mismatch regions back to code generation. Track similarity per iteration to detect convergence or regression.
- **Convergence**: If improvement < 2%p for 2+ consecutive iterations → recommend stop.
- **Issue**: [#237](https://github.com/let-sunny/canicode/issues/237)

## Position in Figma MCP Skills Hierarchy

```
Figma MCP Skills:
├── figma-use           (foundation — "how to operate Figma")
├── gotchas             (implementation know-how — "on mobile, do this")
├── custom skills       (team-level — "we use Tailwind")
└── canicode            (design diagnosis — "this design lacks X here")
```

canicode is NOT in the gotcha layer — it is a **diagnosis layer**. It helps create designs that don't need gotchas in the first place.

## Enhancement Research

| Topic | Issue | Priority |
|-------|-------|----------|
| design-tree vs `get_design_context` token efficiency comparison | [#239](https://github.com/let-sunny/canicode/issues/239) | Low |
| Code→Figma automation via `generate_figma_design` | [#240](https://github.com/let-sunny/canicode/issues/240) | Low |

## Implementation Order

1. **#236 + #237** (High) — Compose existing `analyze` and `visual-compare` into the round-trip. Low implementation cost.
2. **#238** (Medium) — Requires `use_figma` write API integration. Delivers ①'s value directly to designers inside Figma.
3. **#239 + #240** (Low) — Research phase. Results may strengthen the loop.

## Sub-issues

- [#236](https://github.com/let-sunny/canicode/issues/236) — Pre-flight quality gate (gotcha burden prediction + design feedback)
- [#237](https://github.com/let-sunny/canicode/issues/237) — Visual drift detection + iteration convergence
- [#238](https://github.com/let-sunny/canicode/issues/238) — Figma canvas annotation write-back
- [#239](https://github.com/let-sunny/canicode/issues/239) — design-tree vs get_design_context research
- [#240](https://github.com/let-sunny/canicode/issues/240) — Code→Figma automation research
