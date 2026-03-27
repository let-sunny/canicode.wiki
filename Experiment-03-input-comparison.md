# Experiment 03: Input Method Comparison — What to Feed the AI?

> design-tree vs Figma raw JSON vs Figma MCP
> Date: 2026-03-27 | Cost: ~$7 | Model: claude-sonnet-4-6

---

## Question

Same Figma design, 3 input formats. Which produces the best AI-generated code?

| Method | Content | Tokens |
|---|---|---|
| **design-tree** | CSS-like text tree (canicode) | ~11K |
| **figma-mcp** | React+Tailwind code (Figma MCP) | ~21K |
| **figma-raw** | REST API JSON (compact) | ~59K |

## MCP Vite Render Results (all fixtures)

MCP code built with Vite + React + Tailwind, rendered directly. No AI involved.

| good (94%) | bad-structure (98%) | bad-token (94%) |
|---|---|---|
| <img src="images/03-input-comparison/mcp-vite-good-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-structure-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-token-code.png" width="250" /> |

| bad-component (94%) | bad-naming (94%) | bad-behavior (94%) |
|---|---|---|
| <img src="images/03-input-comparison/mcp-vite-bad-component-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-naming-code.png" width="250" /> | <img src="images/03-input-comparison/mcp-vite-bad-behavior-code.png" width="250" /> |

94-98% regardless of design quality. Figma generates its own code, so it's always accurate. **However, MCP still can't properly align slot areas.**

## 3-way Comparison (good fixture)

| Method | Input tokens | Thinking | Output | Similarity | Cost |
|---|---|---|---|---|---|
| **figma-mcp** (Vite build) | **0** | **0** | **0** | **94%** | **$0** |
| **design-tree** (AI) | 11,000 | 24 | 17,397 | **94%** | ~$0.30 |
| figma-raw (AI) | 58,898 | 615 | 10,944 | 78% | ~$0.80 |

## Full 6-fixture Comparison

| Fixture | MCP Vite | design-tree (AI) | figma-raw (AI) |
|---|---|---|---|
| good | **94%** | **94%** | 78% |
| bad-structure | **98%** | 84% | 3% |
| bad-token | **94%** | 90% | 69% |
| bad-component | **94%** | 91% | 66% |
| bad-naming | **94%** | **94%** | 78% |
| bad-behavior | **94%** | **94%** | 80% |

## Re-experiment: figma-raw v2 (375px prompt fix)

User discovered figma-raw's low similarity was partly caused by unfair prompt — no 375px width instruction. After adding "root must be 375px wide":

| Fixture | raw v1 | raw v2 (fixed) | design-tree |
|---|---|---|---|
| good | 78% | **79%** | 94% |
| bad-structure | 3% | **55%** | 84% |
| bad-token | 69% | **78%** | 90% |
| bad-component | 66% | **77%** | 91% |

v1's extreme results (3%) were partly a prompt fairness issue. **But design-tree still leads by ~15%p even after fix.**

## Why figma-raw generates its own images

Raw JSON contains `imageRef: "abc123"` but no actual URL. AI has no way to fetch the image, so it **creates its own SVG icons and placeholders**. design-tree marks images as `[IMAGE]` and instructs "use placeholder" — avoiding this problem.

## Key Findings

1. **"Information curation" > "information abundance"** — 5× fewer tokens, 16%p higher similarity
2. **design-tree is a competitive advantage** — not a convenience layer, but a quality multiplier
3. **Raw JSON should never be fed directly to AI** — always transform first
