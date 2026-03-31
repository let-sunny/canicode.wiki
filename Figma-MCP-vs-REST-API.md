# Figma MCP vs REST API

This page documents practical differences discovered while building canicode, comparing Figma's MCP server (`get_metadata`, `get_design_context`) against the REST API (`/v1/files/:key/nodes`).

## Data Completeness

| Aspect | REST API | Figma MCP |
|--------|----------|-----------|
| Node tree depth | Full tree (all nested children) | Single collapsed node (`get_metadata` returns 1 node vs 291 from REST API for the same design) |
| Component internals | Exposed (instance children traversable) | Collapsed (instance internals hidden) |
| Component definitions | Available via `componentDefinitions` field | Not available |
| Annotations | Private beta (not publicly available) | Not available |
| Prototype/interactions | `interactions` field with `ON_HOVER -> CHANGE_TO destinationId` | Not available |
| Prototype navigation | Private beta (limited access) | Not available |
| Image fills | Available via `/v1/files/:key/images` | Embedded in response |
| Design tokens/variables | Available as raw values | Pre-resolved into CSS |

## Code Generation Quality

Three-way comparison from Experiment 03 (same design, 270+ nodes):

| Method | Input Tokens | Output Tokens | Pixel Similarity |
|--------|-------------|---------------|-----------------|
| design-tree (curated REST API) | ~11,000 | ~17,400 | **94%** |
| Figma MCP (get_design_context) | ~21,265 | ~13,270 | 82% |
| Raw Figma JSON | ~58,898 | ~10,944 | 78% |

Key insight: **Information curation > information abundance.** AI performs better with focused, noise-free input than with more raw data.

## Responsive Behavior

- **REST API -> design-tree**: Emits `width: 100%` for `FILL` sizing mode. Flex/layout properties pre-converted. Responsive by default.
- **Figma MCP**: Hard-codes pixel widths (e.g., `w-[375px]`) at root AND child levels. CSS variables alone cannot override. Requires LLM post-processing to achieve responsiveness.

## Analysis Reliability

When canicode scored the same design via both paths:
- **REST API (CLI)**: D grade (59%) — correctly identified 12 issues
- **Figma MCP**: S grade (100%) — no issues detected (because most nodes were collapsed/hidden)

MCP reinterprets and simplifies the design structure, making it unsuitable for structural analysis. Issues like missing auto-layout, inconsistent spacing, or non-componentized elements are invisible when internals are collapsed.

## Decision: REST API as Primary Data Source

Based on these findings (PR #125, March 2026):
- **Removed**: Figma MCP as analysis data source (`figma-mcp-adapter`, `tailwind-parser`, `design-data-parser` — -1,659 lines)
- **Kept**: canicode's own MCP server (`src/mcp/server.ts`), which uses REST API internally
- **Rationale**: "MCP reinterprets data rather than providing raw Figma structure. Instance internals are collapsed, making analysis unreliable."

## When to Use Each

| Use Case | Recommended |
|----------|-------------|
| Design analysis / scoring | REST API |
| Design-to-code (high fidelity) | REST API -> design-tree |
| Quick prototyping / exploration | Figma MCP (acceptable for rough drafts) |
| Component inventory | REST API (MCP collapses instances) |
| Token-efficient AI implementation | REST API -> design-tree (5x fewer tokens than raw JSON) |

## Known REST API Limitations

- **Annotations**: Private beta — cannot access designer notes programmatically
- **Prototype navigation**: Limited access — `prototype-link-in-design` rule disabled due to this
- **Rate limits**: Requires batched requests for `componentDefinitions` resolution

## Related

- [Experiment 03 — Input Comparison](Experiment-03-input-comparison) — Full experimental data
- [Decision Log](Decision-Log) — 2026-03-27 entry on MCP removal
- [Delta-driven Pipeline](Delta-driven-Pipeline) — How REST API data feeds calibration
