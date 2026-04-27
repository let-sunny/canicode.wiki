Complete reference for all 17 analysis rules — auto-generated from rule-config.ts + rule registry.

> **This page is auto-generated** by `scripts/sync-rule-docs.ts`. Do not edit manually — changes will be overwritten.

---

# Pixel Critical

## `no-auto-layout` (score: -10, blocking)

**Why:** Without Auto Layout, AI must guess positioning from absolute coordinates instead of reading explicit layout rules

**Impact:** Generated code uses hardcoded positions that break on any content or screen size change

**Fix:** Apply Auto Layout to create clear, explicit structure — enables AI to generate flexbox/grid instead of absolute positioning

## `absolute-position-in-auto-layout` (score: -7, blocking)

**Why:** Absolute positioning inside Auto Layout contradicts the parent's layout rules — AI sees conflicting instructions

**Impact:** AI must decide whether to follow the parent's flexbox or the child's absolute position — often gets it wrong

**Fix:** Remove absolute positioning or use proper Auto Layout alignment

## `non-layout-container` (score: -8, blocking)

**Why:** Groups and Sections lack proper layout rules — AI sees children with absolute coordinates but no container logic

**Impact:** AI wraps elements in a plain div with no spacing/alignment, producing fragile layouts

**Fix:** Convert to Frame with Auto Layout so AI can generate proper flex/grid containers

---

# Responsive Critical

## `fixed-size-in-auto-layout` (score: -6, risk)

**Why:** Fixed sizing inside Auto Layout contradicts the flexible layout intent

**Impact:** AI generates a rigid element inside a flex container — the layout won't respond to content changes

**Fix:** Use 'Hug' or 'Fill' for at least one axis. Both-axes FIXED → layout completely rigid; horizontal-only FIXED → width won't adapt to parent resize

## `missing-size-constraint` (score: 0, note)

**Why:** Width sizing without explicit bounds (FIXED root or FILL chained to a bounded ancestor) is structurally indistinguishable from missing information — AI cannot tell whether the designer intended responsive stretching, a fixed cap, or simply forgot to set min/max

**Impact:** Generated code either guesses hard-coded widths or omits responsive constraints; either way the runtime layout drifts from the design intent at viewports the designer never explicitly considered

**Fix:** Answer the gotcha to declare intent (responsive vs. fixed-by-design vs. instance override), then encode the answer in Figma sizing — FILL/HUG with min/max for responsive bounds, FIXED only when intentionally non-responsive

---

# Code Quality

## `deep-nesting` (score: -3, risk)

**Why:** Deep nesting consumes AI context exponentially — each level adds indentation and structural overhead

**Impact:** AI may lose track of parent-child relationships in deeply nested trees, producing wrong layout hierarchy

**Fix:** Flatten the structure by extracting deeply nested groups into sub-components

**Options:**
- `maxDepth`: `5`

## `missing-component` (score: -7, risk)

**Why:** Repeated structures, unused components, and divergent instance overrides indicate missing or underutilized components. This inflates AI token consumption and forces manual maintenance.

**Impact:** AI code generators reproduce each repeated frame independently instead of emitting a reusable component. Divergent instance overrides produce inconsistent implementations.

**Fix:** Create components from repeated structures, use instances instead of duplicated frames, and create variants for instances with significantly different overrides.

**Options:**
- `minRepetitions`: `2`
- `structureMinRepetitions`: `2`
- `maxFingerprintDepth`: `3`

## `detached-instance` (score: -4, risk)

**Why:** Detached instances lose component relationship — AI sees a one-off frame instead of a reusable component reference

**Impact:** AI generates duplicate code instead of reusing the component, inflating output and causing inconsistencies

**Fix:** Reset the instance or create a new variant if customization is needed

## `variant-structure-mismatch` (score: -6, risk)

**Why:** Variants with different child structures prevent AI from creating a unified component template

**Impact:** AI must generate separate implementations for each variant instead of a single parameterized component

**Fix:** Ensure all variants share the same child structure, using visibility toggles for optional elements

## `unmapped-component` (score: 0, note)

**Why:** Without a Code Connect mapping, figma-implement-design regenerates the same markup every time this component appears in a screen — wasting tokens and risking drift.

**Impact:** Future roundtrips on screens containing this component cannot reuse your existing code; they regenerate markup that may not match the canonical implementation.

**Fix:** Run /canicode-roundtrip on this component to register a mapping. Figma's get_code_connect_map will skip if a mapping already exists.

---

# Token Management

## `raw-value` (score: -4, missing-info)

**Why:** Values without design tokens or variables must be reproduced exactly per node — one typo means a visible difference

**Impact:** AI cannot reference a shared token, so each raw value is an independent source of error across large pages

**Fix:** Use design tokens or variables (color styles, text styles, effect styles, opacity/spacing variables) so values are referenceable

## `irregular-spacing` (score: -5, risk)

**Why:** Off-grid or arbitrary spacing values force AI to handle many unique values instead of a predictable pattern

**Impact:** Higher chance of pixel-level differences when AI substitutes nearby round values

**Fix:** Align spacing to the design system grid (e.g., 4pt/8pt increments) for predictable implementation

**Options:**
- `gridBase`: `2`

---

# Semantic

## `non-semantic-name` (score: -4, risk)

**Why:** Default or shape names give AI no semantic context — it cannot choose appropriate HTML tags or class names

**Impact:** AI generates generic <div> wrappers instead of semantic elements like <header>, <nav>, <article>

**Fix:** Rename with a descriptive, purpose-driven name (e.g., 'Header', 'ProductCard', 'Divider')

## `inconsistent-naming-convention` (score: -1, suggestion)

**Why:** Mixed naming conventions (camelCase + kebab-case + Title Case) at the same level confuse AI pattern recognition

**Impact:** AI generates inconsistent class/component names, making the codebase harder to maintain

**Fix:** Pick one convention for sibling elements (e.g., kebab-case: 'product-card', or PascalCase: 'ProductCard') — AI maps names to CSS classes and component names, so mixed conventions produce inconsistent code

## `non-standard-naming` (score: -3, suggestion)

**Why:** Non-standard state names prevent interaction rules from detecting state variants — AI cannot generate correct :hover/:active/:disabled styles

**Impact:** Interaction state detection fails, resulting in static UI with no state transitions

**Fix:** Use platform-standard state names: default, hover, active, pressed, selected, highlighted, disabled, enabled, focus, focused, dragged

---

# Interaction

## `missing-interaction-state` (score: 0, note)

**Why:** Interactive components without state variants force AI to guess hover/focus/disabled appearances — or skip them entirely

**Impact:** Generated code has no :hover, :focus, or :disabled styles, making the UI feel static and unresponsive

**Fix:** Add state variants (Hover, Disabled, Focus, Active) to interactive components in Figma

## `missing-prototype` (score: 0, note)

**Why:** Interactive elements without prototype interactions give AI no information about navigation or behavior

**Impact:** AI cannot generate interaction handlers, routing, or state changes — interactive elements become static

**Fix:** Add prototype interactions (ON_CLICK, ON_DRAG) to define navigation targets or state changes
