# Experiment 04: Viewport Test — Structure's True Value is Responsive

> 375px → 500px viewport change
> Date: 2026-03-27 | Cost: $0 (reused existing builds) | Ground truth: Figma 500px capture

---

## Question

At 375px, MCP renders bad-structure (98%) better than good (94%). **What happens when viewport changes to 500px?**

## Ground Truth

Figma design captured at 500px viewport width.

<img src="images/04-viewport-test/figma-500px-ground-truth.png" width="250" />

## MCP Results @500px

### MCP good — 92%

MCP also uses hardcoded values (`w-[375px]`), so it doesn't actually stretch. 92% comes from whitespace around the 375px content matching the Figma capture.

| Render | Diff |
|---|---|
| <img src="images/04-viewport-test/mcp-vite-good-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-vite-good-500-diff.png" width="250" /> |

### MCP bad-structure — 75%

Also hardcoded, but absolute positioning causes overlap and overflow at 500px.

| Render | Diff |
|---|---|
| <img src="images/04-viewport-test/mcp-bad-structure-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-bad-structure-500-diff.png" width="250" /> |

Footer area overflows — bottom section is entirely red in diff.

## MCP 375px Hardcoding Analysis

MCP code has `w-[375px]` hardcoded in root AND child elements (Header, Page Product, etc.). CSS variable `--sds-responsive-device-width` exists but child hardcodes override it.

| MCP original @500 (92%) | MCP CSS var only (91%) | MCP all 375 removed (95%) |
|---|---|---|
| <img src="images/04-viewport-test/mcp-good-original-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-good-cssvar-500-code.png" width="250" /> | <img src="images/04-viewport-test/mcp-good-all375removed-500-code.png" width="250" /> |

Original and CSS-var versions look **identical** — nothing stretches. Only full removal makes content expand to 500px. **MCP requires LLM post-processing for responsive.**

## design-tree @500px — 95%

design-tree HTML has flex-based internals with `width: 100%`. Only the root `width: 375px` needs removal.

| Render | Diff |
|---|---|
| <img src="images/04-viewport-test/dt-good-no375-500-code.png" width="250" /> | <img src="images/04-viewport-test/dt-good-no375-500-diff.png" width="250" /> |

## Full @500px Comparison

| Fixture | design-tree @375 | design-tree @500 | Change | MCP @500 |
|---|---|---|---|---|
| **good** | 94% | **95%** | **+1%p** | 92% |
| **bad-structure** | 84% | **63%** | **-21%p** | 75% |
| bad-token | 90% | **92%** | +2%p | — |
| bad-component | 91% | **92%** | +1%p | — |
| bad-naming | 94% | **95%** | +1%p | — |

**Only bad-structure drops at 500px** (-21%p). All other categories improve slightly.

## Key Findings

### 1. Auto-layout's value is revealed in responsive

375px: bad-structure (98%) > good (94%). 500px: good (95%) >> bad-structure (63%). **Designs without auto-layout only work at the exact design viewport.**

### 2. MCP is hardcoded — responsive requires LLM

MCP generates fixed-width code. Making it responsive requires AI to replace all `w-[375px]` with `w-full`. **MCP depends on LLM for responsive.**

### 3. design-tree is inherently responsive

Root-only width removal → 95%. Internal flex structure stretches naturally. **design-tree does not depend on LLM for responsive.**

### 4. Structure is the only category that affects responsive

Token, component, naming all **improved** at 500px (+1-2%p). Only structure dropped (-21%p). **Auto-layout is the single factor for responsive quality.**
