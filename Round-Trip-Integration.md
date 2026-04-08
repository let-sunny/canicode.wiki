# Round-Trip Integration

> **Epic**: [#241 — canicode as quality gate in Figma MCP round-trip workflow](https://github.com/let-sunny/canicode/issues/241)

## Background

The Figma MCP livestream ([From Claude Code to Figma — and Back Again](https://fig-events.figma.com/claude-to-figma/), 2026-04) demonstrated a round-trip workflow: Design → Code → Modify → Design. However, three limitations were observed:

| Timestamp | Limitation | Description |
|-----------|-----------|-------------|
| 23:19 | Imperfect initial output | Card component icons and image placement rendered incorrectly |
| 27:28 | Manual iteration | No objective measure of code-design match; repeated manual comparison |
| 49:06 | Manual gotcha accumulation | Trial-and-error knowledge must be hand-written into Skills documents |

canicode already has the core capabilities to address these gaps — `analyze` for pre-flight checks and `visual-compare` for pixel-level verification. The goal is to integrate these into the Figma MCP round-trip as **quality gates**.

## End-to-End Flow

```mermaid
flowchart TD
    A["① Pre-flight<br/>(canicode analyze)"] -->|NG: blocking issues| D["④ Annotate<br/>(write issues to Figma canvas)<br/>#238"]
    D --> F["Designer fixes in Figma"]
    F --> A
    A -->|"OK + auto-generate gotchas"| B["② Code Gen<br/>(Figma MCP get_design_context<br/>+ canicode gotchas)<br/>#236"]
    B --> C["③ Verify<br/>(canicode visual-compare)<br/>#237"]
    C -->|"OK (≥90%)"| E["✅ Done"]
    C -->|"NG (<90%)"| G["⑤ Iterate<br/>(diff feedback)"]
    G --> B
```

### Step Details

#### ① Pre-flight — Is the design AI-ready?

- **Tool**: `canicode analyze`
- **Role**: Run analysis before code generation. If blocking issues exist (no auto-layout, missing tokens, etc.), stop and provide feedback to the designer.
- **Gotcha generation**: Convert detected issues into actionable hints injected into the code generation prompt:
  - `no-auto-layout` → "No layout info; infer flex direction from screenshot"
  - `raw-value` → "No design tokens; use hardcoded color values as-is"
  - `missing-component` → "No component definition; implement inline"
- **Issue**: [#236](https://github.com/let-sunny/canicode/issues/236)

#### ② Code Gen — Generate with context

- **Tool**: Figma MCP `get_design_context` + canicode gotchas
- **Role**: Gotchas from ① are injected as Skills-compatible hints, improving first-pass quality and reducing iteration count.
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

Figma MCP uses a layered Skills system to extend agent expertise:

```
Figma MCP Skills:
├── figma-use           (foundation — "how to operate Figma")
├── custom skills       (team-level — "our design system rules")
└── canicode gotchas    (per-design — "what to watch out for in THIS design")
```

- **figma-use** is the "driver's license" — teaches the agent how to interact with Figma via Plugin API
- **canicode gotchas** are the "road hazard warnings" — auto-generated per-design hints based on structural analysis
- **visual-compare** is the "destination check" — objective verification that the code matches the design

canicode gotchas must be designed to **complement, not conflict with** figma-use. figma-use teaches *how*; canicode teaches *what to watch out for*.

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

- [#236](https://github.com/let-sunny/canicode/issues/236) — Pre-flight quality gate + gotcha auto-generation
- [#237](https://github.com/let-sunny/canicode/issues/237) — Visual drift detection + iteration convergence
- [#238](https://github.com/let-sunny/canicode/issues/238) — Figma canvas annotation write-back
- [#239](https://github.com/let-sunny/canicode/issues/239) — design-tree vs get_design_context research
- [#240](https://github.com/let-sunny/canicode/issues/240) — Code→Figma automation research
