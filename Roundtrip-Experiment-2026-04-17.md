# Roundtrip Experiment: Apply Gotcha Answers to Figma Design

**Date**: 2026-04-17  
**Design**: [Simple Design System (Community) — Platform=Mobile](https://www.figma.com/design/PUNBNLflVnbxKwCSSb6BvK/Simple-Design-System--Community-?node-id=348-15902)  
**Node count**: 17 (max depth: 4)  
**Related**: #281 (true roundtrip), #283 (skill update), ADR-010

## Purpose

Validate the true roundtrip flow end-to-end: analyze → gotcha survey → apply answers to Figma → re-analyze → measure improvement. First full-cycle test of the updated `canicode-roundtrip` SKILL.md.

## Step 1: Initial Analysis

| Metric | Value |
|--------|-------|
| **Grade** | D (62%) |
| **Issues** | 17 |
| **Blocking** | 0 |
| **Risk** | 7 |
| **Missing Info** | 5 |
| **Suggestion** | 5 |

Issues by rule:

| Rule | Count | Severity |
|------|-------|----------|
| raw-value | 5 | missing-info |
| missing-size-constraint | 4 | risk |
| missing-interaction-state | 3 | suggestion |
| non-semantic-name | 2 | risk |
| inconsistent-naming-convention | 2 | suggestion |
| fixed-size-in-auto-layout | 1 | risk |

## Step 2: Gate

`isReadyForCodeGen: false` (grade D) — proceed to gotcha survey.

## Step 3: Gotcha Survey

Survey filters to blocking + risk severity only → 7 risk issues → after sibling deduplication → **4 questions**.

### Questions and Answers

| # | Rule | Node | Question | User Answer |
|---|------|------|----------|-------------|
| 1 | missing-size-constraint | Title | "Title" uses FILL width without max-width. What are the size boundaries? | min-width 320px, max-width 1200px |
| 2 | fixed-size-in-auto-layout | Button Group | "Button Group" has fixed size inside Auto Layout. Should it be responsive? | Width should FILL the parent, height can stay fixed |
| 3 | missing-size-constraint | Button | "Button" uses FILL width without max-width. What are the size boundaries? | min-width 320px, max-width 1200px |
| 4 | non-semantic-name | Star | "Star" is a non-semantic name. What is the purpose of this element? | **skipped** (false positive — Star is a star icon, semantic name is correct) |

## Step 4: Apply to Figma

### Strategy A: Property Modification

| Node | Action | Result | Reason |
|------|--------|--------|--------|
| Title (I348:15903;2153:7840) | `minWidth=320, maxWidth=1200` | **FAILED** | Instance child — property override not allowed |
| Button Group (348:15904) | `layoutSizingHorizontal="FILL"` | **SUCCESS** | Instance-level node, parent is COMPONENT |
| Button (I348:15904;2072:9460) | `minWidth=320, maxWidth=1200` | **NOT ATTEMPTED** | Same instance child constraint as Title |

**Key finding**: `minWidth`/`maxWidth` cannot be set on nodes inside instances. Only the source component can be modified. `layoutSizingHorizontal` works on INSTANCE nodes directly.

### Strategy D: Auto-fix Lower-Severity Issues

| Node | Action | Result |
|------|--------|--------|
| X → Close (Button 1) | Rename to PascalCase (inconsistent-naming-convention) | **SUCCESS** |
| X → Close (Button 2) | Rename to PascalCase (inconsistent-naming-convention) | **SUCCESS** |

**Finding**: `node.name` CAN be set on instance children, even though `minWidth` cannot. Property override restrictions are per-property, not per-node.

### Annotation Fallback + Strategy D Annotations

| Node | Annotation Content | Result |
|------|-------------------|--------|
| Title | missing-size-constraint — could not auto-fix, apply to source component | **SUCCESS** |
| Button | missing-size-constraint — could not auto-fix, apply to source component | **SUCCESS** |
| Platform=Mobile | raw-value — raw gap/colors need token binding | **SUCCESS** |
| Button Group | missing-interaction-state — missing Hover variants | **SUCCESS** |

**Finding**: Annotations can always be added to any node, including instance children. Good fallback for failed property modifications.

## Step 5: Re-analyze

| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| **Grade** | D (62%) | C (65%) | **+3pp** |
| **Issues** | 17 | 14 | **-3** |
| **Rules hit** | 6 | 4 | **-2** |

### Resolved Rules

| Rule | Before | After | How |
|------|--------|-------|-----|
| fixed-size-in-auto-layout | 1 | 0 | Strategy A: property mod |
| inconsistent-naming-convention | 2 | 0 | Strategy D: auto-fix rename |

### Unchanged Rules

| Rule | Count | Why unchanged |
|------|-------|---------------|
| missing-size-constraint | 4 | Instance child — can't set minWidth/maxWidth |
| raw-value | 5 | Annotation only — no token binding applied |
| missing-interaction-state | 3 | Annotation only — variants need source component |
| non-semantic-name | 2 | User skipped (false positive) |

## Key Findings

### 1. Instance Child Property Limitation (Critical)

**Problem**: Many analysis issues target nodes inside instances (`I`-prefix nodeIds). These nodes have restricted property overrides via Plugin API.

| Property | Settable on instance child? |
|----------|---------------------------|
| `node.name` | YES |
| `layoutSizingHorizontal` | YES (on INSTANCE node) |
| `minWidth` / `maxWidth` | **NO** — "This property cannot be overridden in an instance" |
| `itemSpacing` | Not tested (PoC tested on COMPONENT node, not instance) |
| `annotations` | YES |

**Impact**: The roundtrip SKILL.md needs a "source component resolution" step — when a node is inside an instance, navigate to the source component to apply property changes. This adds complexity but is necessary for real-world designs where most nodes are inside instances.

### 2. False Positive: non-semantic-name on Icon Names

**Problem**: "Star" flagged as non-semantic (shape-name pattern match), but it's actually a star icon where the name IS semantic.

**Impact**: The `non-semantic-name` rule's shape-name detection (`star`, `rectangle`, `ellipse`, etc.) produces false positives on icon instances. Consider exempting INSTANCE nodes with these names, or adding an icon name allowlist.

### 3. Gotcha Questions on Unreachable Nodes

**Problem**: Questions about deeply nested instance children (e.g., `Platform=Mobile > Button Group > Button > Star`) are confusing because:
- Users can't easily locate these nodes in Figma
- Users can't directly modify them (instance children)
- The fix must be applied to the source component, not the instance

**Impact**: The gotcha survey should either (a) resolve to source component before asking, or (b) indicate that the fix goes to the source component in the question text.

### 4. Annotation as Universal Fallback

**Finding**: `node.annotations` works on ALL node types including instance children. This makes annotations a reliable fallback for any failed property modification.

### 5. Grade Improvement is Modest

**Finding**: D (62%) → C (65%) with only 2 out of 6 rules resolved. The biggest impact rules (`missing-size-constraint`, `raw-value`) couldn't be fixed due to instance limitations. Real improvement requires source component access.

## Cleanup

All experiment changes were reverted:
- Button Group: FILL → FIXED (restored)
- Close → X (restored, x2)
- All `[canicode]` and `[test]` annotations removed

## Next Steps

1. **Instance → source component resolution**: Add logic to navigate from instance child to source component before applying property changes (#281)
2. **Annotation capability deep-dive**: Test `properties` field, label rendering, update behavior (#284)
3. **non-semantic-name false positive**: Consider exempting INSTANCE nodes from shape-name pattern
4. **Gotcha UX for instance nodes**: Show source component path in gotcha questions
5. **MCP/CLI unification**: Add `gotcha-survey` CLI command for MCP-free workflows (#285)
