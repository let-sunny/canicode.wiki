# Plugin API Capability Experiment: Instance Child Property Override, Annotations, Source Component Resolution

**Date**: 2026-04-17  
**Design**: [Simple Design System (Community) -- Platform=Desktop](https://www.figma.com/design/PUNBNLflVnbxKwCSSb6BvK/Simple-Design-System--Community-?node-id=175-8591)  
**Node count**: 301 (max depth: 9)  
**Related**: #284, #286, #281, ADR-010

## Purpose

Comprehensive audit of Figma Plugin API capabilities for the roundtrip workflow. Three areas tested:
- **A**: Which properties can be overridden on instance children (`I`-prefix nodeIds)?
- **B**: Annotation feature capabilities (`properties`, `labelMarkdown`, preservation)
- **C**: Source component resolution — can we navigate from instance child to source component and modify there?

## Part A: Instance Child Property Override

### Summary Matrix

| Property | COMPONENT / direct INSTANCE | Instance child (I-prefix) | Notes |
|----------|---------------------------|--------------------------|-------|
| `node.name` | ✅ | ✅ | Works at all depths |
| `itemSpacing` | ✅ | ✅ | |
| `paddingTop/Bottom/Left/Right` | ✅ | ✅ | |
| `layoutSizingHorizontal` | ✅ | ✅ | |
| `layoutSizingVertical` | ✅ | ✅ | |
| `minWidth` / `maxWidth` | ✅ | **❌** | "This property cannot be overridden in an instance" |
| `minHeight` / `maxHeight` | ✅ | **❌** | Same error |
| `layoutMode` | ✅ | **❌** | Silent fail — no error, value reverts |
| `annotations` | ✅ | ✅ | Works on all node types |

### Key Finding: Layout direction / sizing mode is irrelevant

Tested `minWidth`/`maxWidth` across all layout/sizing combinations:

| Node | Layout | Sizing | minWidth | Why |
|------|--------|--------|----------|-----|
| Header INSTANCE (direct) | HORIZONTAL | FILL | ✅ | Not inside instance |
| Footer INSTANCE (direct) | HORIZONTAL | FIXED | ✅ | Not inside instance |
| Card Grid INSTANCE (direct) | VERTICAL | FIXED | ✅ | Not inside instance |
| Page Newsletter INSTANCE (direct) | VERTICAL | FILL | ✅ | Not inside instance |
| Root COMPONENT | VERTICAL | HUG | ✅ | Not inside instance |
| Block FRAME (I-prefix) | HORIZONTAL | HUG | ❌ | Inside instance |
| Section FRAME (I-prefix) | HORIZONTAL | FILL | ❌ | Inside instance |
| Card Grid FRAME (I-prefix) | HORIZONTAL | FILL | ❌ | Inside instance |
| Nav Pill INSTANCE (I-prefix) | HORIZONTAL | FILL | ❌ | Inside instance |
| Icon Button INSTANCE (I-prefix) | HORIZONTAL | HUG | ❌ | Inside instance |

**Rule**: `I`-prefix = inside instance → `min/max Width/Height` always fails. Layout direction and sizing mode have no effect.

### Finding: SLOT children have different Plugin API IDs

Nodes inside SLOT containers have **different IDs** when accessed via `getNodeById()` vs tree traversal:

| Node | ID from tree traversal | Actual Plugin API ID (via SLOT parent) |
|------|----------------------|--------------------------------------|
| Body | `I175:8313;2236:15977` (NOT FOUND) | `I175:8313;2236:15763;3165:318` |
| Accordion | `I175:8313;375:13573` (NOT FOUND) | `I175:8313;2236:15763;3165:329` |
| Button | `I175:8313;2236:15699` (NOT FOUND) | `I175:8313;2236:15763;3165:328` |

The Plugin API IDs include the SLOT's own ID as an intermediate segment. REST API / analysis IDs use a different scheme that omits the SLOT.

**Workaround**: When `getNodeById()` returns null, traverse from the nearest findable parent (the SLOT node) to reach the child. Properties CAN be set on SLOT children accessed via traversal (verified: `itemSpacing` set successfully on Body via SLOT parent traversal).

**Impact for roundtrip**: Nodes inside SLOTs cannot be directly accessed by the nodeId from analysis results. The SKILL.md must include a traversal fallback strategy.

## Part B: Annotation Capabilities

### Feature Support

| Feature | Result | Notes |
|---------|--------|-------|
| `labelMarkdown` | ✅ | Supports: headings, bold, italic, lists, inline code, code blocks, links, blockquotes |
| `label` (plain text) | ✅ | |
| `label` + `labelMarkdown` together | ❌ | "Only one of label or labelMarkdown should be given" |
| `properties` array | ✅ | Must use valid Figma property enum values |
| Multiple annotations | ✅ | With correct preservation pattern (see below) |
| Annotation on INSTANCE | ✅ | |
| Annotation on I-prefix child | ✅ | |
| Metadata (author, timestamp, ID) | ❌ | Not available — only `label` and `labelMarkdown` keys returned |

### Critical: Annotation Preservation Pattern

When reading annotations back, Figma returns **both** `label` and `labelMarkdown` even if only one was set. Re-setting with both fields causes an error.

**Correct pattern:**
```javascript
const existing = (node.annotations || []).map(a => {
  if (a.labelMarkdown) {
    const { label, ...rest } = a;
    return rest;
  }
  return a;
});
node.annotations = [...existing, newAnnotation];
```

### Properties Validation: Per-Node-Type

`properties` values must be valid for the target node type:

| Property | FRAME | INSTANCE | TEXT |
|----------|-------|----------|------|
| `width`, `height` | ✅ | ✅ | ✅ |
| `itemSpacing` | ✅ | ✅ | — |
| `padding` | ✅ | ✅ | — |
| `layoutMode` | ✅ | ✅ | — |
| `alignItems` | ✅ | ✅ | — |
| `fills` | ❌ | ✅ | ✅ |
| `strokes` | ❌ | ✅ | — |
| `strokeWeight` | ❌ | ✅ | — |
| `cornerRadius` | ❌ | ❌ | — |
| `effects` | ❌ | ❌ | — |
| `opacity` | ❌ | ❌ | ❌ |
| `minWidth`, `maxWidth` | ❌ | ❌ | ❌ |
| `mainComponent` | — | ✅ | — |
| `fontSize`, `fontFamily`, `fontWeight`, `fontStyle` | — | — | ✅ |
| `lineHeight`, `letterSpacing` | — | — | ✅ |
| `textStyleId` | — | — | ✅ |
| `textAlignHorizontal` | — | — | ❌ |

**Impact**: The SKILL.md rule-to-annotation `properties` mapping must account for node type. Use `properties` only when the property is valid for the target node's type; omit when invalid.

### Valid Property Enum Values (Full List from Error)

`width`, `height`, `maxWidth`, `minWidth`, `maxHeight`, `minHeight`, `fills`, `strokes`, `effects`, `strokeWeight`, `cornerRadius`, `textStyleId`, `textAlignHorizontal`, `fontFamily`, `fontStyle`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `itemSpacing`, `padding`, `layoutMode`, `alignItems`, `opacity`, `mainComponent`, `gridRowGap`, `gridColumnGap`, `gridRowCount`, `gridColumnCount`, `gridRowAnchorIndex`, `gridColumnAnchorIndex`, `gridRowSpan`, `gridColumnSpan`

## Part C: Source Component Resolution

### mainComponent Access

| Node type | `mainComponent` accessible? |
|-----------|---------------------------|
| Direct INSTANCE (no I-prefix) | ✅ |
| Nested INSTANCE (I-prefix) | ✅ |
| FRAME / TEXT (I-prefix) | N/A (only INSTANCE has mainComponent) |

All tested instances returned valid `mainComponent` references. All source components were local (same file) with `parent.type === "COMPONENT_SET"`.

### ID Parsing → Source Child Resolution

**The second segment of an instance child ID IS the source component child ID.**

```
Instance child: I175:8312;2299:23057
                 ^^^^^^^^^  ^^^^^^^^^^
                 instanceId  sourceChildId

figma.getNodeById("2299:23057") → source component's "Block" child ✅
```

Verified: `I175:8312;2299:23057` → segment `2299:23057` → source component child Block → ID match confirmed.

### Source Modification → Instance Propagation

```
Source: Block.minWidth = null → set to 777
Instance child: Block.minWidth = null → automatically becomes 777 ✅
Source: restored to null
Instance child: automatically restored to null ✅
```

**Propagation is immediate and automatic.** Modifying the source component child instantly updates all instances.

### Resolution Algorithm

```javascript
function resolveToSource(instanceChildId) {
  // Parse: I{instanceId};{sourceChildId}[;{deeper}...]
  const segments = instanceChildId.replace(/^I/, "").split(";");
  const sourceChildId = segments[1]; // second segment = source child
  return figma.getNodeById(sourceChildId);
}
```

For deeper nesting (3+ segments), the resolution chains:
- `I{a};{b};{c}` → first resolve `{b}` in the source of instance `{a}`, then `{c}` in the source of instance `{b}`

### External Library Components

Not tested in this experiment (all source components were local). When `mainComponent.parent` is null or inaccessible, the source is in an external library file — Plugin API cannot modify it. Annotation fallback required.

## Impact on Roundtrip SKILL.md

### Property Modification Strategy Update

| Rule | Current strategy | Updated strategy |
|------|-----------------|-----------------|
| `missing-size-constraint` (minWidth/maxWidth) | Strategy A: direct set | **Source component resolution required** — parse ID, navigate to source, set there |
| `no-auto-layout` (layoutMode) | Strategy A: direct set | **Source component resolution required** — layoutMode silently fails on instance children |
| `irregular-spacing` (itemSpacing, padding) | Strategy A: direct set | ✅ Works on instance children — no change needed |
| `fixed-size-in-auto-layout` (layoutSizing) | Strategy A: direct set | ✅ Works on instance children — no change needed |
| `non-semantic-name` (node.name) | Strategy A: direct set | ✅ Works on instance children — no change needed |

### New: SLOT Traversal Fallback

When `getNodeById()` returns null for an analysis nodeId:
1. Try to find the nearest SLOT parent by walking up from known findable ancestors
2. Traverse from the SLOT to find the target child by name/path matching
3. Apply property changes on the traversal-found node

### New: Annotation Preservation Pattern

Always sanitize existing annotations before adding:
```javascript
const clean = (node.annotations || []).map(a => 
  a.labelMarkdown ? (({ label, ...rest }) => rest)(a) : a
);
node.annotations = [...clean, newAnnotation];
```

### New: Properties Per Node Type

Annotation `properties` must match node type. Omit `properties` when the property isn't valid for the target node type rather than causing an error.

## Cleanup

All experiment changes were restored within the test code (set → verify → restore pattern). No persistent modifications to the Figma file.

## Next Steps

1. **Update SKILL.md** — Add source component resolution for `missing-size-constraint` and `no-auto-layout` rules (#286)
2. **SLOT traversal fallback** — Add to SKILL.md for nodes unreachable via `getNodeById()`
3. **External library test** — Find a design with cross-file component instances to test `mainComponent` limits
4. **Annotation properties per node type** — Update the rule-to-annotation `properties` mapping table
5. **Re-run roundtrip experiment** — With source component resolution, measure grade improvement delta
