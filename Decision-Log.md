# Decision Log

Every major decision with context and rationale. For when you ask "why did we do that?"

---

## 2026-03-26

### Removed custom rules feature (PR #113, -1,465 lines)

- **Before**: `--custom-rules` option for JSON-based custom analysis rules
- **After**: Removed entirely. Only `--config` for score/severity overrides
- **Rationale**: "If a check is worth having, it should be a built-in rule." Custom rules added complexity (diversity denominator issue) without clear value.

### Adopted OAT ablation for calibration (#108)

- **Evolution**: Token consumption signal → AI thinking tokens → Ablation delta
- **Why ablation won**: It's an established methodology (OAT, Daniel 1973). Delta measurement cancels run-to-run variance. Direct attribution.
- **Lesson**: Research existing methodologies before inventing new approaches.

### Added Step 0 pilot before full experiment

- **Before**: Run all 29 rules (~$225)
- **After**: 3-rule pilot first (~$40) to validate signal stability
- **Result**: Pilot proved ΔT is noise at small scale → saved $225 on invalid experiment
- **Lesson**: Validate measurement methodology before scaling

---

## 2026-03-27

### ΔT signal: dead at small scale, alive at large scale

- **Pilot (50-100 nodes)**: ΔT noise (CV 40%+, direction unpredictable)
- **Large (270+ nodes)**: ΔT +1,044 for structure (44x increase)
- **Why**: Small designs → AI can guess layout. Large designs → layout inference is genuinely hard.
- **Lesson**: Fixture scale fundamentally changes which signals are valid.

### ΔV is the strongest signal (reversed from pilot)

- **Pilot**: All -0.5% (useless)
- **Large**: Structure -10%, token -4%, component -3%
- **Lesson**: Pilot on specialty UI (Time Picker) gave misleading results.

### Disabled unnecessary-node and prototype-link-in-design rules

- **unnecessary-node**: False positives on icon SVG wrappers and intentional layout wrappers. User: "layout wrappers are good, not unnecessary."
- **prototype-link-in-design**: REST API can't access prototype data (private beta). Always penalizes → unfair.
- **Result**: Good fixture score 53% → 59%

### Figma's official design system scores D (59%)

- **Finding**: Figma's own Simple Design System gets D grade with canicode
- **Decision**: Our scoring baseline is too harsh. Needs recalibration (#119).
- **User**: "If the best design is D grade, our scoring is wrong."

### design-tree > figma-raw — "information curation > information abundance"

- **Data**: design-tree 94% vs figma-raw 79% (v2 with fair prompt)
- **User hypothesis confirmed**: "design-tree curates info, AI works better with less noise"
- **Why raw is worse**: Noisy JSON overwhelms AI. Image refs have no URLs → AI invents SVGs.
- **Decision**: Never feed raw Figma JSON directly to AI (#118)

### figma-raw re-experiment (v2) after unfair prompt discovery

- **User caught it**: "figma-raw didn't miss key info — it couldn't hit 375px width. The right side is cropped."
- **Fix**: Added "CRITICAL: root must be 375px" to prompt
- **Result**: bad-structure 3% → 55% (prompt was partly at fault)
- **Lesson**: When results seem extreme, check prompt fairness first

### MCP direct render — don't convert React to HTML via AI

- **Before**: MCP React+Tailwind → AI → HTML (82%)
- **User**: "Why convert? Just build it with React."
- **After**: Vite + React + Tailwind build → 94%
- **Lesson**: Use tools as intended. MCP gives React code → render with React.

### MCP blank page incident (87% was invalid)

- CDN Babel couldn't parse TypeScript → blank white page
- 87% similarity was white-on-white matching → meaningless
- **Lesson**: Always visually inspect render images. Don't trust similarity numbers alone.

### Viewport test: structure's true value is responsive

- **User insight**: "Auto-layout is for responsive. Testing at same viewport won't show difference."
- **User**: "Give 375px design, render at 500px"
- **Result**: good 95% vs bad-structure 63% at 500px (-32%p gap)
- **Before this test**: bad-structure scored HIGHER than good at 375px (98% vs 94%)

### MCP is hardcoded — responsive requires LLM

- **Discovery**: MCP code has `w-[375px]` hardcoded in root AND child elements
- CSS variable `--sds-responsive-device-width` exists but child hardcodes override it
- CSS var change: 91% (no visual difference from 92% original)
- All 375 removed: 95% (actually stretches)
- **User conclusion**: "MCP outputs fixed values. Making it responsive requires LLM post-processing. MCP depends on LLM."

### design-tree root-only fix = responsive

- **Finding**: design-tree HTML internals are all `width: 100%` + flex
- Root `width: 375px` → `width: 100%` = only change needed → 95% at 500px
- **User conclusion**: "design-tree can be responsive without LLM. It distinguishes fixed-width cards from flexible areas."

### Project direction pivot (#121)

- **Before**: "Can AI implement this design pixel-perfectly?"
- **After**: "Help teams implement Figma designs exactly as designed, with zero unnecessary AI token cost."
- **Key differentiator**: design-tree enables responsive without AI dependency. MCP requires LLM for responsive.
- **Scoring direction**: pixel accuracy + responsive readiness + token cost

### design-tree trade-offs (honest assessment)

**Advantages**: Quality control, responsive without LLM, token efficient, noise-free
**Disadvantages**: REST API dependency (needs FIGMA_TOKEN), transformation logic maintenance, asset placeholders only, limited variant info
**Core trade-off**: Quality control (design-tree) vs Convenience (MCP)

---

## 2026-03-27 (Issue cleanup)

### Closed #118 — implement already uses design-tree only

- **Issue claimed**: `canicode implement` outputs raw JSON alongside design-tree
- **Reality**: Code review showed implement outputs `design-tree.txt` + `analysis.json` + assets + `PROMPT.md`. No raw fixture JSON.
- **Decision**: Closed as already implemented. No code change needed.

### Closed #97 — Figma plugin JSON copy feature cancelled

- **Before**: Planned feature to copy analysis JSON from Figma plugin
- **After**: Cancelled
- **Rationale**: Experiment #117 proved raw JSON (79%) << design-tree (94%). Exporting raw JSON from plugin is counterproductive. Users should use CLI (`canicode implement` or `canicode analyze`) instead.

### Closed #108, #117, #115 — experiments completed

- **#108** (ablation signals): All 4 experiments done. Conclusions absorbed into #121 (direction).
- **#117** (input comparison): Results in wiki Experiment 03. design-tree wins.
- **#115** (fixture design): Large fixtures completed. Small fixtures unnecessary — pilot showed small-scale results mislead.

### Disabled unnecessary-node and prototype-link-in-design (applied to main)

- **Previous**: Both rules enabled, included in experiment branch only
- **Now**: Disabled in rule-config.ts on main
- **unnecessary-node**: False positives on icon SVG wrappers and intentional layout wrappers. Icons and images shouldn't be penalized. Layout wrappers are intentional design choices.
- **prototype-link-in-design**: REST API can't access prototype interaction data (private beta). Rule always penalizes regardless of actual prototype state.
- **Result**: Figma official DS score improved 53% → 59%

### Restored calibration loop docs in SCORING.md

- **Concern**: "Did we remove calibration? Is it no longer valuable?"
- **Answer**: No — calibration loop (`/calibrate-loop`) is still the primary calibration method. Ablation experiments are an additional validation layer. Both documented in SCORING.md.

### MCP limitations documented, not fixed (#120 → #123)

- **Decision**: Option D — accept the quality difference, document it
- **Rationale**: MCP path depends on LLM for responsive, CLI/design-tree doesn't. We can't control MCP's behavior, so we document the limitation instead of trying to work around it.

### Figma official DS scoring D grade — no artificial adjustment

- **Discussion**: Figma's own Simple Design System scores 59% (D grade). Should we adjust scoring to make it higher?
- **Decision**: No. D grade is accurate — the design has 61 raw colors (no design tokens), which is genuinely improvable. If the reasons for a low score are valid, the score is correct. Don't adjust scoring to flatter well-known design systems.

### Remove Figma MCP as analysis input (NOT canicode MCP server)

- **Evidence**: MCP `get_metadata` returns 1 node (collapsed `<symbol/>`). CLI returns 291 nodes. Same design: CLI = D (59%), MCP = S (100%). Figma MCP analysis is meaningless.
- **Root cause**: Figma MCP reinterprets data rather than providing raw structure. Instance internals are collapsed.
- **Misunderstanding caught by user**: AI initially proposed removing the entire canicode MCP server. User corrected: "I said stop analyzing Figma MCP data, not stop serving canicode as MCP."
- **Decision**: Remove Figma MCP adapters and analysis path. Keep canicode-mcp server (REST API based).
- **Remove**: `figma-mcp-adapter.ts`, `tailwind-parser.ts`, `design-data-parser.ts` (MCP parts), `designData`/`designContext` params from MCP server, Figma MCP references in docs/skill.
- **Keep**: `src/mcp/server.ts` (canicode MCP server), `canicode-mcp` bin, REST API `input` param.
### Prompt doesn't use component/token info (#127)

- **Finding**: design-tree provides `[component: ...]` annotations and color values, but PROMPT.md doesn't instruct AI to create reusable structures or CSS variables from them. AI outputs flat HTML with duplicated inline styles.
- **Decision**: Add component/token usage instructions to PROMPT.md FIRST, then validate via #119 survey whether it actually helped.
- **Sequence**: Improve prompt → run survey → "helped" = keep / "didn't help" = revert.
- **Note**: Component descriptions are missing from most designs, so survey should ask "if descriptions were available, would you have used them?".

### Design-tree variable references: IDs only, not names (#128)

- **What**: design-tree now outputs `/* var:VariableID:9:11259 */` alongside CSS values for padding, gap, border-radius, colors, fonts
- **Limitation**: Variable names (`--spacing-sm`) require Enterprise-only API (`GET /v1/files/:key/variables/local`). We can only access variable IDs from `boundVariables` on all plans.
- **Decision**: Output IDs for now. Same ID = same token, so AI can still group values into CSS variables. Enterprise name resolution can be added later as opt-in flag.
- **Also added**: overflow: hidden, opacity, min/max width/height, text style names — all from existing Figma data that design-tree was ignoring.
