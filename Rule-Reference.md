Complete reference for all 17 analysis rules. Each rule includes detection conditions, subTypes, exemptions, and rationale.

> **Maintenance**: This page must be updated manually when rules change. `scripts/sync-rule-docs.ts` only syncs the rule table in `docs/CUSTOMIZATION.md` — it does NOT update this wiki page. After any rule change, verify this page matches the current codebase.

---

# Pixel Critical

Rules that directly affect pixel accuracy. Ablation experiment: ΔV ≥ 5%.

## `no-auto-layout` (score: -10, blocking)

**Detects**: Container nodes (FRAME/GROUP/COMPONENT/INSTANCE) without auto-layout.

**SubTypes**:
| SubType | Condition |
|---|---|
| `overlapping` | 2+ visible children with overlapping bounds |
| `nested` | 2+ nested containers without layout |
| `basic` | FRAME without auto-layout (with direction hint) |

**Exemptions**: Children are all visual leaf types (icon wrapper).

**Rationale**: Without auto-layout, AI must guess positioning from absolute coordinates. Ablation: ΔV +5.4%.

## `absolute-position-in-auto-layout` (score: -7, blocking)

**Detects**: Child with `layoutPositioning: "ABSOLUTE"` inside auto-layout parent.

**Exemptions**:
- `isVisualOnlyNode` — shapes, image fills, visual-leaf-only frames
- `isExcludedName` — badge, close, overlay, icon, fab, tooltip, toast, etc.

**Rationale**: Absolute positioning contradicts parent's flex layout. AI sees conflicting instructions.

## `non-layout-container` (score: -8, blocking)

**Detects**: Group or Section nodes used in UI tree.

**SubTypes**:
| SubType | Condition |
|---|---|
| `group` | `node.type === "GROUP"` — always flagged |
| `section` | `node.type === "SECTION"` — always flagged (Section in UI tree is semantic misuse) |

**Exemptions**: None.

**Rationale**: Groups have no layout rules. Sections are for canvas organization, not UI layout.

---

# Responsive Critical

Rules for issues that break at different viewports. Ablation: ΔV ≥ 15% at expanded viewport.

## `fixed-size-in-auto-layout` (score: -6, risk)

**Detects**: Container with fixed sizing inside auto-layout parent.

**SubTypes**:
| SubType | Condition |
|---|---|
| `both-axes` | Both horizontal and vertical are FIXED (no own auto-layout) |
| `horizontal` | Horizontal FIXED only |

**Exemptions**:
- `isVisualOnlyNode` — shapes, images, icon frames (content-based, not size-based)
- `isExcludedName` — nav, header, etc.

**Rationale**: Fixed sizing in flex container breaks responsive behavior.

## `missing-size-constraint` (score: -5, risk)

**Detects**: Missing size constraints in layout context.

**SubTypes**:
| SubType | Condition | Priority |
|---|---|---|
| `wrap` | Parent has `layoutWrap: "WRAP"`, child missing `minWidth` | 1st |
| `grid` | Parent has `layoutMode: "GRID"`, child missing both `minWidth` and `maxWidth` | 2nd |
| `max-width` | FILL container missing `maxWidth` | 3rd |

**Exemptions** (max-width only):
- Already has `maxWidth`
- Parent has `maxWidth`
- Root-level frames (depth ≤ 1)

**Rationale**: Ablation: ΔV +15.9% responsive, mobile-shop ΔV +46%.

---

# Code Quality

Structural issues affecting code reuse. Ablation: ΔV ≈ 0%, CSS classes -8~15.

## `missing-component` (score: -7, risk)

**Detects**: Repeated structures that should be components.

**SubTypes**:
| SubType | Condition |
|---|---|
| `unused-component` | FRAME name matches component in file + 2+ same-name frames |
| `name-repetition` | 2+ FRAMEs with same name (minRepetitions: 2) |
| `structure-repetition` | 2+ sibling FRAMEs with same structural fingerprint (depth 3) |
| `style-override` | INSTANCE with style overrides vs component master |

**Options**: `minRepetitions: 2`, `structureMinRepetitions: 2`, `maxFingerprintDepth: 3`

## `detached-instance` (score: -4, risk)

**Detects**: FRAME whose name matches a component (word boundary, case-sensitive).

**Rationale**: Detached instances lose component relationship — AI generates duplicate code.

## `variant-structure-mismatch` (score: -4, risk)

**Detects**: COMPONENT_SET where variant children have different structural fingerprints (depth 2).

**Rationale**: Different structures prevent unified component template. Use visibility toggle instead of adding/removing children across variants.

## `deep-nesting` (score: -3, risk)

**Detects**: Container nodes at componentDepth ≥ 5 (resets at component boundaries).

**Options**: `maxDepth: 5` (adjustable via calibration)

---

# Token Management

Raw values without design tokens.

## `raw-value` (score: -3, missing-info)

**Detects**: Values without design tokens or variables.

**SubTypes** (checked in order, first match returned):
| SubType | Condition |
|---|---|
| `color` | SOLID fill without fill style or fills variable |
| `font` | TEXT without text style, fontFamily OR fontSize unbound |
| `shadow` | DROP_SHADOW/INNER_SHADOW without effect style |
| `opacity` | opacity < 1.0 without opacity variable |
| `spacing` | padding/gap > 0 without variable binding |

## `irregular-spacing` (score: -2, missing-info)

**Detects**: Spacing values not on grid base (default: 2px).

**SubTypes**:
| SubType | Condition |
|---|---|
| `padding` | paddingLeft/Right/Top/Bottom not on grid |
| `gap` | itemSpacing not on grid |

**Exemptions**: Values of 1 (intentional small values).

**Options**: `gridBase: 2` (configurable)

---

# Interaction

Missing state variants and prototypes for interactive components.

## `missing-interaction-state` (score: -3, missing-info)

**Detects**: Stateful components (button/link/tab/input/toggle) missing expected state variants.

**Expected states per type**:
| Component Type | Expected States |
|---|---|
| button | hover, active, disabled |
| link | hover |
| tab | hover, active |
| input | focus, disabled |
| toggle | disabled |

**Standard state names** (web + mobile):
`default`, `hover`, `active`, `focus`, `focused`, `disabled`, `enabled`, `pressed` (Material), `dragged` (Material), `highlighted` (UIKit), `selected`

**Detection sources**: Instance variant properties → Component master variant properties.

## `missing-prototype` (score: -3, missing-info)

**Detects**: Interactive elements without prototype interactions.

**SubTypes**:
| SubType | Name Patterns | Trigger Types |
|---|---|---|
| `button` | btn, button, cta | ON_CLICK |
| `navigation` | link, anchor | ON_CLICK |
| `tab` | tab, nav, menu | ON_CLICK |
| `overlay` | dropdown, modal, drawer, dialog, toast, etc. | ON_CLICK |
| `carousel` | carousel, slider, swiper, gallery | ON_CLICK, ON_DRAG |
| `input` | input, text-field, search-bar | ON_CLICK |
| `toggle` | toggle, switch, checkbox, radio | ON_CLICK |

**Detection**: Checks instance + component master interactions (INSTANCE doesn't inherit from master in REST API).

---

# Minor

Naming issues with negligible impact. Ablation: ΔV < 2%.

## `non-standard-naming` (score: -1, suggestion)

**Detects**: Variant state names that aren't in the platform standard set.

**SubType**: `state-name`

**Non-standard → Suggested mapping**:
| Non-standard | Suggested |
|---|---|
| On | active |
| Off | default |
| Clicked, Tapped | pressed |
| Inactive | disabled |
| Normal, Rest | default |
| Hovered | hover |
| Activated | active |
| Checked | selected |
| Unchecked | default |

## `non-semantic-name` (score: -1, suggestion)

**Detects**: Figma default names and shape-only names.

**SubTypes**:
- Default names (Frame 1, Group 2, etc.) → subType by node type: `frame`, `group`, `vector`, `shape`, `text`, `image`, `component`, `instance`
- Shape names (rectangle, ellipse, polygon, etc.) → subType: `shape-name`

**Exemptions**:
- `isExcludedName` patterns
- Shape names on actual leaf shape primitives (RECTANGLE named "rectangle" → OK)

## `inconsistent-naming-convention` (score: -1, suggestion)

**Detects**: Mixed naming conventions among siblings (e.g., camelCase + kebab-case at same level).

**Requires**: 2+ siblings with detectable conventions, dominant convention has 2+ users.
