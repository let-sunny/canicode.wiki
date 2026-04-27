Every major decision with context and rationale. For when you ask "why did we do that?"

# Summary

| Decision | Key takeaway | Date |
|---|---|---|
| [ADR-022: `unmapped-component` annotation opt-out via the existing ack channel + standalone-analyze gated by REST private-beta annotations](#adr-022-unmapped-component-annotation-opt-out-via-the-existing-ack-channel--standalone-analyze-gated-by-rest-private-beta-annotations-526-sub-task-2--540) | Opt-out for "intentionally unmapped" components piggybacks on the existing acknowledgment read-back pipeline (#371) — roundtrip writes a `canicode:intentionally-unmapped` annotation, `readCanicodeAcknowledgments` harvests it, the rule short-circuits when the ack carries the opt-out intent. New ack semantic: existing acks **mark** issues `acknowledged: true`; this ADR adds **suppression** when the intent is explicit opt-out. **Standalone `npx canicode analyze` cannot apply the opt-out** because Figma's REST `annotations` field has been "available in private beta" since [2024-01-25](https://developers.figma.com/docs/rest-api/changelog/) and is still not GA as of 2026-04 (verified against `@figma/rest-api-spec` where `AnnotationsTrait` is a stub `type AnnotationsTrait = object`). When Figma promotes annotations to GA, the limitation lifts cleanly without further canicode design work. Config-based opt-out registry (`figma.config.json` `intentionallyUnmapped: [...]`) was rejected — splits user-vetted intent across two surfaces and doesn't generalise to other ack-driven rules. | 04-28 |
| [ADR-021: handoff carriers and conflict resolution between canicode-roundtrip and `figma-implement-design`](#adr-021-handoff-carriers-and-conflict-resolution-between-canicode-roundtrip-and-figma-implement-design-510-concern-a--528--529) | Empirical evidence ([#528](https://github.com/let-sunny/canicode/issues/528), Experiment 10) that both handoff carriers actually reach `figma-implement-design`: Figma annotation (primary, auto-fetched via Figma MCP design-context) + memo file grep (supplementary, requires explicit instruction in roundtrip Step 6 handoff text). Conflict rule: when both reference the same property, **memo wins** — the model treats memo as the more authoritative source because it holds the longer designer-vetted Q&A. No code change; ADR records the contract so Step 6's dual-carrier guidance isn't silently stripped as dead code. Closes [#510](https://github.com/let-sunny/canicode/issues/510) Concern A. | 04-27 |
| [Phase 1 Code Connect bootstrap shipped: `note` severity tier + roundtrip close-out + unmapped-component rule](#phase-1-code-connect-bootstrap-shipped-note-severity-tier--roundtrip-close-out--unmapped-component-rule-509-512520) | Three-part landing for the Code Connect bootstrap (#509): (1) zero-score `note` severity tier (#519/#523) so annotation-primary rules fire without distorting the grade — `missing-prototype` / `missing-interaction-state` / `missing-size-constraint` backfilled out of their apologetic `score: -1` workaround; (2) `canicode-roundtrip` extended with Step 1.5 (soft-warn pre-check) + Step 7 (hard close-out: doctor recheck → satisfaction prompt → `add_code_connect_map` + `send_code_connect_mappings`) (#515/#516) — supersedes the standalone componentize skill that would have asked users to pick a candidate before any code existed; (3) `unmapped-component` analyze rule (#520/#524) using the new `note` tier. Live evidence motivated each step (web-app showed `missing-prototype` deducting points despite being annotation-only). | 04-27 |
| [Componentization bootstrap reframe: cross-file library matching → in-file promote/swap/Code Connect](#componentization-bootstrap-reframe-cross-file-library-matching--in-file-promoteswapcode-connect-508-supersedes-328) | Closed #328 (suggest similar main component from same file). Reframed as in-file componentization bootstrap (#508): analyze duplicates → promote → swap → optional Code Connect handoff. Avoids Enterprise-tier API dependency, base rate ≈ 100% when duplicates exist, and ships the full value (not ⅓) by chaining promote + swap + handoff in one flow. | 04-27 |
| [`isReadyForCodeGen` is a recommendation, not a flow gate](#isreadyforcodegen-is-a-recommendation-not-a-flow-gate-481--482) | The skill prose was auto-skipping the gotcha survey when `isReadyForCodeGen` was `true`, but the flag was meant as a hint, not a gate. A real user observed an A-grade design silently bypass questions she wanted to see. Skills now branch on `questions[]` (the actual signal) and always ask the user before skipping. | 04-25 |
| [Codegen-ready grade threshold becomes user-configurable](#codegen-ready-grade-threshold-becomes-user-configurable-480--483) | `isReadyForCodeGen` was hardcoded at grade ≥ A (≥ 85%). Real users want both directions — tighten to S-only for high-stakes screens, loosen to B+ for exploratory work. Threshold moves into config, default unchanged. | 04-25 |
| [Server-level `instructions` + `docs channels` topic for skill discovery](#server-level-instructions--docs-channels-topic-for-skill-discovery-477--479) | Agents asked to "run canicode-roundtrip" enumerate MCP tools, miss the skill, and propose to re-implement. Surface the channel matrix (MCP tools vs skills vs CLI) at the server-level `instructions` field and via a new `docs(topic="channels")` so the skill-vs-tool boundary reaches the agent before the wrong inference fires. | 04-25 |
| [`server.json` metadata sync check in CI](#serverjson-metadata-sync-check-in-ci-476--478) | `server.json` (MCP registry manifest) had stale "39 rules" + v0.5.2 since v0.11.0 release; an agent surfaced the wrong rule count to a user during a real session. Added `pnpm check:server-json` to CI that compares server.json to package.json + RULE_ID_CATEGORY count, fails on drift. | 04-25 |
| [ADR-019: annotation payload carries user intent; scene-write outcome is metadata](#adr-019-annotation-payload-carries-user-intent-scene-write-outcome-is-metadata-444--445) | If we couldn't write the value, the annotation must tell code-gen what the user intended — that is the annotation's whole purpose. Extends `AcknowledgmentSchema` from `{nodeId, ruleId}` to include structured `intent` + `sceneWriteOutcome` fields; canvas text leads with the answer, not the fallback. | 04-22 |
| [v0.11.0 release + lint-first deepens into skill prose](#v0110-release--lint-first-deepens-into-skill-prose-423) | Live post-release smoke (fresh-agent, 2 hosts) confirmed 0.11.0's new CLI/skill surface; 23 followup issues filed. Durable decision: extend the 04-20 "Score → Lint" identity shift into `canicode-roundtrip/SKILL.md` itself — remove grade-movement promises, reframe success signal as "gotchas closed / annotated / remaining". | 04-22 |
| [ADR-017: rule-score vs gotcha-annotation channel split](#adr-017-rule-score-vs-gotcha-annotation-channel-split-402--409) | Same rule fires, two outputs: score (transient, best-practice signal) + annotation (durable, code-gen context). Typed channel vocabulary makes downstream treatment of the two outputs unambiguous. | 04-21 |
| [info-collection rule purpose + `missing-prototype` re-enable](#info-collection-rule-purpose--missing-prototype-re-enable-406--410) | Classify rules as `violation` (score-primary) vs `info-collection` (annotation-primary). Re-enable `missing-prototype` at -1 — empirically validated 0/24 grade shifts across calibration fixtures. | 04-21 |
| [ADR-018: analysis scope — `page` vs `component`](#adr-018-analysis-scope--page-vs-component-404--411) | Detect once per run from root node type, thread through every `RuleContext`. CLI `--scope` + MCP param override when heuristic mis-detects. One run, one scope. | 04-21 |
| [Calibration `--scope page` policy + `.scope` override](#calibration---scope-page-policy--scope-override-411) | Orchestrator injects `--scope page` for every fixture because 24/24 are COMPONENT-rooted design-system variants that would auto-detect as component. Empirically verified: without injection, #403 would silently regress 24 grades. | 04-21 |
| [Predict-the-fallback design pattern](#predict-the-fallback-design-pattern--probedefinitionwritability-357) | Pre-flight probe mirrors runtime fallback so the picker can't promise something the runtime would silently rewrite to annotation; avoids "I opted in, why did I get annotations?" | 04-20 |
| [Identity copy: "Score" → "Lint and roundtrip"](#identity-copy-score--lint-and-roundtrip-package--readme--repo-description) | Drops score-centric framing from package description, README Step 4, and GitHub repo description; aligns external surface with the post-roundtrip direction | 04-20 |
| [Probe gate: assert from evidence, not absence](#probe-gate-assert-missing-variant-from-evidence-not-absence-354) | `missing-interaction-state` now requires positive data evidence; absence of `componentPropertyDefinitions` AND absence from `componentDefinitions` → unknown verdict, skip | 04-20 |
| [ADR-015: gotcha SKILL.md lifecycle](#adr-015-gotchas-skillmd-lifecycle--workflow-at-top-accumulating-per-design-sections-340--346) | One-file `canicode-gotchas/SKILL.md` with frozen workflow region on top + numbered per-design sections appended below; replaces the destructive overwrite contract | 04-19 |
| [Onboarding execution test on v0.10.0](#onboarding-execution-test-on-v0100--4-frictions-filed-332) | Dual-agent methodology surfaced 4 first-run frictions (#338 npx, #339 MCP restart, #340 skill overwrite, #341 grade-only message); all filed for 0.10.1 | 04-19 |
| [ADR-014: npm-bundled skill distribution](#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) | Skills ship inside the npm package; `canicode init` installs them into the user's `.claude/skills/`; no marketplace, no postinstall hook | 04-18 |
| [ADR-012: annotate-by-default, definition write opt-in](#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in-295) | Instance-override throws route to annotation instead of propagating to source definition; definition write becomes opt-in per-run flag | 04-18 |
| [True roundtrip: gotcha answers → Figma design](#true-roundtrip-gotcha-answers--figma-design-281) | gotcha 답변을 use_figma로 디자인에 적용 (속성 수정 8룰 + 구조 수정 4룰 + 어노테이션 4룰) | 04-17 |
| [Calibration pipeline: delegated → explicit orchestration](#calibration-pipeline-delegated--explicit-claude--p-orchestration-245) | TypeScript script with `claude -p` for judgment steps; parallel strip ablation; delete orchestrator.ts | 04-16 |
| [Round-trip pivot: diagnosis + gotcha elicitation](#round-trip-pivot-diagnosis--gotcha-elicitation-241) | Diagnose + help write gotchas via survey; score = gotcha burden predictor; save as skill file | 04-09 |
| [Project direction pivot](#project-direction-pivot-121) | "Help teams implement exactly as designed, zero unnecessary token cost" | 03-27 |
| [design-tree > figma-raw](#design-tree--figma-raw--information-curation--information-abundance) | 94% vs 79% — curation beats abundance | 03-27 |
| [Remove Figma MCP as analysis input](#remove-figma-mcp-as-analysis-input-not-canicode-mcp-server) | MCP returns 1 node vs CLI 291 — MCP analysis meaningless | 03-27 |
| [Unify report UI](#unify-report-ui--single-source-template-functions-164) | 3 independent UIs → single template functions | 03-29 |
| [OAT ablation for calibration](#adopted-oat-ablation-for-calibration-108) | Established methodology, cancels run-to-run variance | 03-26 |
| [Survey → Targeted Ablation](#score-calibration-methodology-survey--targeted-ablation-130) | LLM self-report unreliable — use objective measurement | 03-27 |
| [Ablation redesign](#ablation-experiment-redesign-pr-147) | 12→6 strip types, multi-metric, prune trivial tests | 03-27 |
| [ΔV is the strongest signal](#v-is-the-strongest-signal-reversed-from-pilot) | Structure -10%, token -4%, component -3% | 03-27 |
| [Viewport test: structure = responsive](#viewport-test-structures-true-value-is-responsive) | good 95% vs bad-structure 63% at 500px | 03-27 |
| [Rule condition review — 16 rules](#rule-condition-review--16-rules-finalized-pr-163) | 8 rules changed, default-name merged into non-semantic-name | 03-29 |
| [Interaction detection pipeline](#interaction-detection-pipeline-naming--state--prototype-pr-154-158-162) | naming → state → prototype, cross-platform standard names | 03-29 |
| [Extract deterministic logic from prompts](#extract-deterministic-logic-from-orchestrator-prompts-into-cli-144-145) | "What here can be code?" — conditional branching → code | 03-29 |
| [Opus vs Sonnet](#opus-vs-sonnet-for-design-to-code-implementation-1) | Opus = pixel-perfect, Sonnet for ablation (relative ΔV) | 03-29 |
| [REST API CAN access hover data](#figma-rest-api-can-access-hoverinteraction-data-pr-136) | "Can't be done" assumption was wrong — nobody had checked | 03-27 |
| [Variable references: IDs only](#design-tree-variable-references-ids-only-not-names-128) | Names need Enterprise API; IDs still enable CSS variable grouping | 03-27 |
| [Subagent vs API](#subagent-vs-api-when-to-use-which-182) | Subagent for judgment + token measurement, API for reproducibility + batch | 03-29 |
| [Figma DS scores D — no adjustment](#figma-official-ds-scoring-d-grade--no-artificial-adjustment) | If score reasons are valid, don't flatter famous designs | 03-27 |
| [Remove CATEGORY_WEIGHT](#remove-category_weight-keep-original-scores-pr-201-196) | Remove double-weighting, keep ablation-validated scores | 03-30 |
| [Penalty → future bonus](#penalty-only--future-bonus-scoring-200-202) | Can't distinguish omission vs intent → accumulate as bonus, not penalty | 03-30 |
| [minor → semantic](#rename-category-minor--semantic-200) | "minor" contradicts elevated severity — rename to match content | 03-30 |
| [Scoring: accuracy vs efficiency?](#should-scoring-separate-pixel-accuracy-from-token-efficiency-215) | Grade D but 95% pixel match — is the grade misleading? | 03-31 |
| [Sqrt damping for density](#sqrt-damping-for-density-scoring-227) | raw-value ×79 = 316 → 36 weight, prevents Grade D/F saturation | 03-31 |
| [Interaction: -1 instead of disable](#interaction-score--1-instead-of-disabling-210) | No calibration metric → minimal score, not disable | 03-31 |
| [Remove Rule Discovery pipeline](#remove-rule-discovery-pipeline-218) | Automated rule creation → manual implementation + calibration | 03-31 |
| [Separate Converter from measurements](#separate-converter-from-measurements-218) | Converter generates HTML only, orchestrator runs all measurements | 03-31 |

---

# 2026-04-28

## ADR-022: `unmapped-component` annotation opt-out via the existing ack channel + standalone-analyze gated by REST private-beta annotations ([#526](https://github.com/let-sunny/canicode/issues/526) sub-task 2 / [#540](https://github.com/let-sunny/canicode/pull/540))

**Before**: `unmapped-component` v1 (#520) fired for every COMPONENT / COMPONENT_SET when Code Connect was set up in the consuming repo, with no escape hatch for designers who deliberately do not map (marketing-only banners, library deps, prototype scratch components, etc.). v1.5 (#526) closed two of three sub-tasks: parser to skip already-mapped components and a coverage metric. The third — annotation-driven opt-out — was deferred without a documented design, leaving the next session at risk of re-litigating "where does the opt-out signal live and how does it reach analyze".

**Decision**: Codified in [ADR-022](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-022). Opt-out piggybacks on the existing acknowledgment read-back pipeline ([#371](https://github.com/let-sunny/canicode/pull/371)), no new analyze-side annotation reader, no parallel registry. Three steps in the existing carrier:

1. **Apply (Plugin API)** — when the user answers an `unmapped-component` gotcha with "this is intentional", `canicode-roundtrip` Step 4 writes a `canicode:intentionally-unmapped` annotation with the canicode-json fenced payload extended by an opt-out variant inside the existing ADR-019 `intent` shape.
2. **Read-back (Plugin API)** — `readCanicodeAcknowledgments` (Step 5a) recognises the marker and emits an acknowledgment carrying the new field.
3. **Analyze consumes the ack** — the rule gains a check: when the analysis context's `acknowledgments` set contains an opt-out marker for `(nodeId, "unmapped-component")`, the rule short-circuits and emits no issue.

This is a **new acknowledgment semantic**: today's acks only **mark** issues `acknowledged: true` for half-weight density; ADR-022 adds **suppression** for ack entries that carry an explicit opt-out intent. One schema field plus a four-line rule check, all surface-area covered by the existing `(nodeId, ruleId)` ack-matching tests.

**The standalone-analyze limitation, and why it's acceptable**: Opt-out only takes effect when analyze is invoked through the roundtrip pipeline (so the `acknowledgments` parameter is populated from a fresh Plugin-API harvest). Standalone `npx canicode analyze <url>` (or the MCP `analyze` tool when called outside a roundtrip session) cannot see annotations and continues to fire the rule on opt-out-marked components. This is **intentional**, gated entirely by Figma's REST API: the `annotations` field has been "available in private beta" since the [2024-01-25 changelog entry](https://developers.figma.com/docs/rest-api/changelog/) and as of 2026-04 has not transitioned to GA. The OpenAPI spec at `@figma/rest-api-spec` defines `AnnotationsTrait` as a stub (`type AnnotationsTrait = object`) — placeholder for the GA shape, no public field exposed yet. When Figma promotes annotations to GA, `figma-client.ts`'s `getFile` response will carry the field directly; standalone analyze can then read annotations off the REST file and parity with roundtrip lifts without further canicode design work. Documenting the gating timeline in the ADR means the migration is a known-shape change when it lands rather than a rediscovery.

**Why not a `figma.config.json` opt-out registry**: A config array (`canicode.intentionallyUnmapped: ["3384:3"]`) would make standalone analyze work today without waiting for REST GA. Rejected for three reasons. (1) **Splits user-vetted intent across two surfaces** — Figma annotation + repo config — and the reconciliation cost across a team is not zero. (2) **Wrong actor maintains it**: the developer hand-editing JSON, not the designer who knows the design intent. (3) **Doesn't generalise**: the same UX gap (missing standalone-analyze visibility) would exist for every future ack-driven rule, so the config workaround would either grow into a parallel suppression registry or stay one-rule-only — strictly worse than reusing the channel that already knows how to durably store designer intent on the file (the file IS the source of truth, ADR-017).

**Why this is a real ADR, not just an implementation detail**: Three forces meet at this opt-out: ADR-012's annotation-by-default safer-write policy, ADR-019's annotation intent payload schema, and #371's acknowledgment read-back pipeline. The opt-out is not a feature — it is **the smallest possible extension of an existing channel** plus an admission that Figma's API gates standalone parity. Anyone seeing `unmapped-component` opt-out in isolation in six months would reasonably ask "why isn't this in `figma.config.json` like every other repo-side option" without the ADR explaining the channel decision. Anyone seeing the standalone-analyze limitation without the REST-private-beta context would file it as a bug rather than a known external dependency. ADR-022 freezes both decisions so they survive the next maintainer rotation.

**Impact**: Documentation-only — landed as a 26-line addition in [#540](https://github.com/let-sunny/canicode/pull/540). No code change yet; implementation can ship in a separate small PR when prioritised. The ADR captures the design so the next session doesn't re-litigate the carrier choice or the standalone-analyze limitation.

**References**: ADR-012 (annotation-by-default), ADR-015 (memo lifecycle — sibling channel), ADR-017 (annotation as the durable channel and the file as source of truth), ADR-019 (annotation intent payload — the `intent` field this ADR extends), [#371](https://github.com/let-sunny/canicode/pull/371) (acknowledgment read-back pipeline this piggybacks on), [#526](https://github.com/let-sunny/canicode/issues/526) sub-task 2 (the user-facing requirement), [Figma REST API changelog — annotations entry](https://developers.figma.com/docs/rest-api/changelog/) (gating timeline).

---

# 2026-04-27

## ADR-021: handoff carriers and conflict resolution between `canicode-roundtrip` and `figma-implement-design` ([#510](https://github.com/let-sunny/canicode/issues/510) Concern A / [#528](https://github.com/let-sunny/canicode/issues/528) / [#529](https://github.com/let-sunny/canicode/pull/529))

**Before**: `canicode-roundtrip` SKILL.md Step 6 advertised two routes for the user-curated context to reach `figma-implement-design` — Figma annotations on the node (primary, ADR-019 payload) and a memo-grep pointer at `.claude/skills/canicode-gotchas/SKILL.md` (ADR-015). Both were written on faith. No record committed which is primary, whether the downstream skill actually consumed either, or what should happen on contradiction. [#510](https://github.com/let-sunny/canicode/issues/510) Phase 2 epic Concern A surfaced the gap explicitly while auditing what `figma-implement-design` "actually picks up" from canicode's output.

**Decision**: Codified in [ADR-021](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-021-handoff-carriers-and-conflict-resolution-between-canicode-roundtrip-and-figma-implement-design). The handoff has two complementary carriers: (1) **primary** — Figma annotation, reaches `figma-implement-design` automatically via the Figma MCP design-context fetch, no instruction needed; (2) **supplementary** — `.claude/skills/canicode-gotchas/SKILL.md` per-design section, reaches `figma-implement-design` **only when** roundtrip Step 6 instructs the grep. **Conflict rule**: when both carriers reference the same property, the memo entry wins — the model treats memo as authoritative because it holds the longer designer-vetted Q&A while the annotation is a one-line canvas marker. No code change; the carriers already exist (ADR-019, ADR-015). The ADR formalizes which is primary and how conflicts resolve so future maintainers do not silently strip Step 6's memo-grep guidance assuming it is dead code, and so a `figma-implement-design`-side change that breaks either carrier surfaces as a contract regression rather than an opaque output diff.

**Why this is a real ADR, not just a SKILL.md edit**: Pre-ADR, the contract was implicit in three places — Step 6 (advertised both carriers), ADR-019 (defined the annotation payload schema), ADR-015 (defined the memo file lifecycle) — but no document said how the three intersect at the boundary. Anyone removing the Step 6 memo-grep guidance for clarity would have been technically correct against the local prose and would have broken a load-bearing channel. ADR-021 ties the three together at the contract level so the boundary is a stated agreement, not an emergent property.

**How this was empirically validated** ([Experiment 10](https://github.com/let-sunny/canicode/wiki/Experiment-10-handoff-attribution-2026-04-27), [#528](https://github.com/let-sunny/canicode/issues/528)): A small fixture button received an annotation (`hover background = #FF00FF`) and a memo entry (`disabled opacity = 0.3`) on **disjoint** state/property combinations. A single `figma-implement-design` invocation with the explicit memo-grep instruction emitted both directives in the generated CSS — `background: #FF00FF` for hover and `opacity: 0.3` for disabled. A prior rev with overlapping properties (annotation hover/background magenta + memo hover/border lime) produced the conflict-resolution evidence: the model **explicitly cited the annotation text** ("Figma annotation의 #FF00FF 배경 지시와 충돌하지만") then chose the memo answer with the rationale "gotchas memo는 권위적인 답변". That sentence is the experiment — model citing one channel proves it was read, model applying the other proves the other was read, model articulating the priority proves the conflict rule.

**Impact**: Documentation-only — landed as the 24-line addition in [#529](https://github.com/let-sunny/canicode/pull/529). Roundtrip behavior, annotation schema, memo file shape are all unchanged. The downstream signal — if `figma-implement-design` ever ships a revision that breaks one carrier — is now a flaggable contract regression rather than an opaque output diff.

## Phase 1 Code Connect bootstrap shipped: `note` severity tier + roundtrip close-out + `unmapped-component` rule ([#509](https://github.com/let-sunny/canicode/issues/509), [#512](https://github.com/let-sunny/canicode/issues/512)–[#520](https://github.com/let-sunny/canicode/issues/520))

**Before**: canicode's role in Code Connect was zero. The roundtrip handed off to `figma-implement-design` and ended; no mapping was registered. Annotation-primary rules (`missing-prototype`, `missing-interaction-state`, `missing-size-constraint`) carried `score: -1` with apologetic comments ("kept minimal so fixtures don't skew calibration") because the severity model had no zero-score option. Live web report deducted points for `missing-prototype` even though its purpose was annotation-only.

**After**: three coordinated landings under one Phase 1 epic ([#509](https://github.com/let-sunny/canicode/issues/509)).

1. **`note` severity tier** ([#519](https://github.com/let-sunny/canicode/issues/519) → [#523](https://github.com/let-sunny/canicode/pull/523)) — new severity whose score is **always 0** by convention. Wired through `Severity` schema, `SEVERITY_WEIGHT`, `SEVERITY_LABELS`, MCP response `bySeverity`, scoring engine summary + switch + `bySeverity` init + `getSeverityLabel`, CLI text formatter, HTML report `renderSummaryDot` + sort, `app/shared/styles.css` (`.sev-note` + `.rpt-issue-score.sev-note`). Survey-generator filter rewritten: any severity + `purpose === info-collection` surfaces, so backfilled rules keep generating gotchas. The three info-collection rules backfilled to `severity: note` + `score: 0`; apologetic comments stripped.

2. **`canicode-roundtrip` Code Connect close-out** ([#515](https://github.com/let-sunny/canicode/issues/515) → [#516](https://github.com/let-sunny/canicode/pull/516)) — added Step 1.5 (soft-warn pre-check, runs `canicode doctor` after analyze; if prereqs missing, prints remediation + `Continue anyway? (Y/n)` defaulting to Y) and Step 7 (hard close-out, runs after `figma-implement-design` returns; re-checks doctor, asks satisfaction `(y/N)` defaulting to N — the inverse of Step 1.5 because mapping is a permanent claim, checks existing mapping via `get_code_connect_map`, then `add_code_connect_map` + `send_code_connect_mappings`). Wrap-up rubric extended with `Code Connect: <outcome>` line. Step 7 entry condition reads the analyze response's top-level node `type` so screen-level roundtrips fall back to the Step 6 wrap-up cleanly.

3. **`unmapped-component` analyze rule** ([#520](https://github.com/let-sunny/canicode/issues/520) → [#524](https://github.com/let-sunny/canicode/pull/524)) — fires once per `COMPONENT` / `COMPONENT_SET` when `figma.config.json` is present in the consuming repo's cwd; skips inside `INSTANCE` ancestors. Existence check cached per-analysis. Severity `note` (score 0), strategy `annotation`. Drives users into the roundtrip's Step 7 close-out.

Additional supporting work: `canicode doctor` ([#512](https://github.com/let-sunny/canicode/issues/512) → [#513](https://github.com/let-sunny/canicode/pull/513)) detects `@figma/code-connect` install + `figma.config.json` presence; Documentation pass ([#517](https://github.com/let-sunny/canicode/issues/517) → [#518](https://github.com/let-sunny/canicode/pull/518)) added README Step 6, Optional Code Connect blockquote, `ONBOARDING-TEST.md` rows 5b + 9b. Initial standalone-componentize-skill attempt ([#514](https://github.com/let-sunny/canicode/issues/514)) closed and superseded by the in-roundtrip close-out — match-confirmation UX is unnecessary because the just-generated code IS the canonical mapping.

**Why**:

- *Score model honesty*: `score: -1 + apologetic comment` is a smell. The web-app deduction on `missing-prototype` made the misframing visible to users. A first-class zero-score tier replaces the workaround and frees future annotation-primary rules to ship without nagging.
- *Mapping at the point of code-gen*: registering Code Connect mappings *after* `figma-implement-design` returns means the match is exact (the just-generated code IS the implementation), no candidate-picking UX needed, and the roundtrip becomes cumulative — every successful run leaves a permanent mapping behind for future screens to reuse.
- *Score-impact-zero gotchas have actionable home*: the `unmapped-component` rule shows up in `canicode analyze` reports without distorting the grade, and routes users to `/canicode-roundtrip` for resolution. Designers who deliberately leave components unmapped (marketing banners, library deps, pre-mapping intent) are not penalised.

**Impact**:

- The four sub-tasks in [#509](https://github.com/let-sunny/canicode/issues/509)'s body are all checked. The epic is functionally complete; promotion of `WORKFLOWS.md` Workflow 1 from 🚧 to ✅ is gated on a single end-to-end live verification on a real Figma component with Code Connect set up.
- Calibration baselines need a re-snapshot (`/calibrate --all`) — the three backfilled rules each contributed -1 before and 0 now, so fixtures that triggered them will report slightly higher uniform-positive grades.
- Three follow-ups tracked: [#521](https://github.com/let-sunny/canicode/issues/521) report-presentation UX (closed as status-quo for now), [#522](https://github.com/let-sunny/canicode/issues/522) wiki + ancillary docs sweep (this entry), v1.5 mapping-declaration parser + `canicode:intentionally-unmapped` annotation opt-out for `unmapped-component` (left in #520's body as v1.5 limitations).
- Pattern: when a model-level apology comment ("kept minimal so X") shows up, that's evidence the model is missing a tier — fix the model, not the workaround. Reusable lesson for future severity / scoring decisions.

## Componentization bootstrap reframe: cross-file library matching → in-file promote/swap/Code Connect ([#508](https://github.com/let-sunny/canicode/issues/508) supersedes [#328](https://github.com/let-sunny/canicode/issues/328))

**Before**: Issue #328 framed similarity matching as *"surface a likely main component candidate from the same file"* so the gotcha survey could ask the designer "is this frame meant to be an instance of `<MainComponent>`?" The plan was deferred to backlog with three named revisit conditions: post-launch user demand, base-rate telemetry, and an auto-swap follow-up issue (without which the work captured only ⅓ of the value).

**After**: Closed #328, opened #508 with a different framing. canicode itself becomes the bootstrap tool for building a component library inside the file:

```
analyze (missing-component Stage 3 — already detects N free-floating frames with identical structure)
  → batched gotcha: "Promote frame_1 to main, replace others with instances?"
  → roundtrip Strategy B: createComponentFromNode(frame_1) + replace-with-instance for the rest
  → re-analyze: duplicate-frame issues drop to 0
  → [NEW] Code Connect handoff (opt-in): mcp__figma__get_code_connect_suggestions → add_code_connect_map
  → figma-implement-design uses the mapping for accurate code
```

**Why**: the original framing assumed main components live in the same file as the analyzed scope. In practice they live in a **separate library file**, and matching across files requires Enterprise-tier API access (`figma.teamLibrary.*`, `GET /v1/teams/:team_id/components`) — excluding most users. The bootstrap framing sidesteps that entirely:

- **Enterprise API not required** — every step is in-file
- **Base rate ≈ 100% when duplicates exist** — no probabilistic library lookup that might fire 1-in-50 designs
- **Closes the half-value gap** — promote + swap + Code Connect ship as one flow, not ⅓ of the value (which was #328's deferral concern #3)
- **Aligns with canicode's mission** — *make the file information-complete*. Building the component vocabulary inside the file IS information curation; library lookup is external information import.

**Impact**: #508 is the new home; #328's three deferral conditions carry over and concern H ("base-rate measurement on existing fixtures") explicitly gates the heaviest step (Code Connect handoff). Code-side findings logged in the issue: `missing-component` Stage 3 already detects sibling duplicates via `buildFingerprint`; `Strategy B` is the only Strategy without a code-side primitive (currently only inline JS in `roundtrip-protocol.md:314-319`); `mcp__figma__add_code_connect_map` exists but is unused. The 7-step decomposition in #508 lets us land base-rate audit + decision doc before any code, then build primitive → swap → cross-parent → batched gotcha → handoff in order, gating the final step on whether earlier ones prove valuable.

# 2026-04-22

## `isReadyForCodeGen` is a recommendation, not a flow gate ([#481](https://github.com/let-sunny/canicode/issues/481) / [#482](https://github.com/let-sunny/canicode/pull/482))

**Before**: Both `canicode-roundtrip` and `canicode-gotchas` skills branched on `isReadyForCodeGen` to decide whether to run the gotcha survey at all. If the flag was `true` (default ≥ A), the skill told the user "ready for code generation with no gotchas needed" and skipped to code-gen. The core (`generateGotchaSurvey`) always returned the full `questions[]` array regardless of grade — the auto-skip was purely a skill-prose decision. A real user yesterday watched her A-grade design bypass questions she wanted to see, and asked "is this cut adjustable?" — the deeper question turned out to be "why is the cut a cut at all?"

**Decision**: `isReadyForCodeGen` was always meant as a hint ("this design has fewer required questions, you can probably ship") — not a gate ("we will skip the survey for you"). The skill prose ossified the hint into a gate. Both SKILL.md files now:

1. Surface the grade as a banner only — purely informational, never a flow control.
2. Branch on `questions[]` (the actual signal — empty means nothing to survey), not on `isReadyForCodeGen`.
3. Always ask the user before skipping to code-gen, even when the survey is empty (`"No gotchas surfaced. Continue?"`).
4. When `isReadyForCodeGen=true` AND `questions[]` is non-empty, present the questions as **optional** and let the user choose to review or skip.

The Step 1 description of the flag in both SKILL.md files was also reframed from `"boolean gate for gotcha skip"` / `"whether the design can be implemented without gotchas"` to `"recommendation flag — true suggests the survey can be skipped, but the user always confirms"`.

**Why this surfaced now**: The original skill prose was written when `isReadyForCodeGen` was the only signal — a binary "ship it" verdict from the grade. After the [04-20 identity shift](#identity-copy-score--lint-and-roundtrip-package--readme--repo-description) (score → lint signal, gotcha annotations carry the durable contract), `isReadyForCodeGen` no longer means "done", just "fewer required questions". But the skill prose hadn't been updated, so it kept executing the old "ship it" semantics. The user's question crystallized the gap: **the cut shouldn't exist at all in a flow-control sense; the user should always see what's there and decide.**

**Why two PRs (#481 prose, #480 threshold)**: Initially the threshold-config issue ([#480](https://github.com/let-sunny/canicode/issues/480)) was framed as "let users tighten/loosen the grade cut". When the user heard the framing, she clarified that her real intent was deeper — `isReadyForCodeGen` should be informational regardless of grade, never auto-skip. So the two concerns separated: [#481](https://github.com/let-sunny/canicode/issues/481) removes the gate behavior from the skill (this entry); [#480](https://github.com/let-sunny/canicode/issues/480--483) makes the recommendation threshold itself configurable for users who want stricter or looser hints. Both ship together but address different layers (consumption vs. computation).

**Impact**: Skill-prose-only change — no TS source touched (the core was already correct). The fix sits at exactly the layer where the wrong behavior was defined. ADR-016 stays compliant: the new prose branches on pre-computed server-side fields (no skill-side counting / parsing). Forward-compatible — any future surfaces that consume `isReadyForCodeGen` should treat it as a recommendation, not a gate.

## Codegen-ready grade threshold becomes user-configurable ([#480](https://github.com/let-sunny/canicode/issues/480) / [#483](https://github.com/let-sunny/canicode/pull/483))

**Before**: `isReadyForCodeGen(grade)` in `src/core/engine/scoring.ts:153-155` returned `true` for grades S, A+, and A — a hardcoded ≥ 85% cut. The flag is the primary signal `gotcha-survey` uses to decide whether to surface questions or skip them ("ready for code generation"). A user running a real roundtrip yesterday saw an A-grade design auto-pass the survey and asked whether the cut is configurable. It is not.

**Decision**: Move the threshold into rule-config and surface it through every entry point (CLI flag, MCP parameter, `configPath` JSON). Default stays at grade A (≥ 85%) so existing behavior is preserved. The function signature changes from `isReadyForCodeGen(grade)` to `isReadyForCodeGen(grade, threshold)`; all call sites have the score report in scope so the threshold is cheap to thread through. Surface naming: `codegenReadyMinGrade` (discrete grade values match user mental model — `S | A+ | A | B+ | …` — rather than a percentage that maps to grade boundaries anyway).

**Why this surfaced now**: The original hardcoded cut was inherited from the early "Score → grade" framing where A meant "the design is good, ship it". After the [04-20 identity shift](#identity-copy-score--lint-and-roundtrip-package--readme--repo-description) — score is a lint signal, gotcha annotations carry the durable contract — A is no longer "done", it just means "fewer required questions". Two real-world needs both broke against the hardcoded cut: a high-stakes screen team wanted S-only ("even one missing-info answer matters") and an exploratory team wanted B+ ("generate now, refine later"). The threshold being a single global constant became the bottleneck.

**Impact**: Implementation is small (one threshold field + signature change + three surface plumbings + tests on grade boundaries). No score recalibration, no rule-config breakage, no annotation contract change — the cut is a pure consumer of the existing grade. Wiki Decision Log entry pre-records the rationale so the next user who asks "why is the default A?" can read it without spelunking through git history.

## Server-level `instructions` + `docs channels` topic for skill discovery ([#477](https://github.com/let-sunny/canicode/issues/477) / [#479](https://github.com/let-sunny/canicode/pull/479))

**Before**: A user asked their agent to "run canicode-roundtrip" during a real session. The agent enumerated the canicode MCP tools (`analyze`, `gotcha-survey`, `visual-compare`, `list-rules`, `docs`, `version`), did **not** see `canicode-roundtrip`, and concluded it must be re-implemented as an MCP tool — proposing to compose it from the existing analysis tools. The agent eventually self-corrected to "ah, it's a skill, install via OpenClaw / `npx canicode init`", but the detour wasted turns and confused the user. README and SKILL.md both correctly label roundtrip as a skill, but those documents were never reached: the first signal the agent consulted was the MCP tool list, which gave no channel hint at all.

**Decision**: Surface the channel matrix at two MCP-server-level entry points so it lands in the agent's context **before** it can make the wrong inference:

1. **`McpServer` `instructions` field**. Most modern MCP clients (Claude Code, Cursor) feed this to the agent on connect. The instructions explicitly state which features are MCP tools vs skills vs CLI, and that skills require `npx canicode init` (or `--cursor-skills`). They also include the directive: "Don't try to compose roundtrip out of MCP tools; the write-back orchestration lives inside the skill."
2. **New `docs(topic="channels")` topic**. For agents that bypass the connect-time instructions or want to double-check, `docs channels` returns a full channel matrix table.

**Why this layering**: README and SKILL.md are correct but invisible to an agent that already thinks it has a complete picture from the MCP tool list. The fix has to intercept at the same surface where the wrong inference happens — server-level `instructions` is exactly that surface (it's part of the MCP handshake response, not a separate tool the agent has to think to call). The `channels` docs topic is the fallback for repeat-confirm cases.

**Impact**: One file changed (`src/mcp/server.ts`). No schema changes, no breaking changes for existing clients (clients that ignore `instructions` continue to work). Forward-compatible — when more channels are added (e.g. a desktop GUI), the matrix is a single edit point. Acceptance criterion: an agent told "run canicode-roundtrip on $URL" against a fresh canicode-MCP install should reach the skill in one turn (or instruct the user to `npx canicode init` if not installed) without proposing to re-implement.

## `server.json` metadata sync check in CI ([#476](https://github.com/let-sunny/canicode/issues/476) / [#478](https://github.com/let-sunny/canicode/pull/478))

**Before**: `server.json` is the MCP registry manifest — what package registries surface as the canicode server's description. It declared "39 rules" (untrue since the rule registry was reorganized to 16) and version `0.5.2` (versus the actual `0.11.2`). Last touched at the v0.11.0 release commit and never updated since. An agent reading the file during a real roundtrip session relayed "39 rules" to the user. The drift class is structural: the file lives in the repo root and looks meta-data-ish, so it falls outside the day-to-day rule + scoring change loop, and the release workflow had no step that touched it.

**Decision**: Two-part fix:

1. Bump the immediate values to match `package.json` + the rule registry (`16 rules`, `0.11.2`).
2. Add `pnpm check:server-json` — a tsx script that imports `RULE_ID_CATEGORY` from the live source, reads `server.json` and `package.json`, and asserts: (a) `server.json.version` matches `package.json.version`, (b) the same for `packages[0].version`, (c) the rule count claimed in the description matches `Object.keys(RULE_ID_CATEGORY).length`. Wired into CI alongside the existing `check:skill-determinism` step so any future drift trips a PR check before merge.

**Why a CI guard, not a release-time fix-up**: A release-time auto-bumper would silently rewrite the description; the CI guard keeps the description authored (intentional copy) but prevents drift in the structured fields. It also catches the same drift class — the rule count — which a version-only bumper would miss. The guard is cheap (one tsx invocation, milliseconds) and the failure mode is loud and self-explanatory.

**Impact**: Two stale strings fixed; one file added (`scripts/check-server-json.ts`); one CI step added. No behavior change for end users — the affected fields are only read by registries and by curious agents. The CI guard prevents a recurrence and is reusable as a template for any other "canonical version reference" that drifts (mirror in CLI banner, plugin manifest, etc.).

## ADR-019: annotation payload carries user intent; scene-write outcome is metadata ([#444](https://github.com/let-sunny/canicode/issues/444) / [#445](https://github.com/let-sunny/canicode/pull/445))

**Before**: `AcknowledgmentSchema` was `{nodeId, ruleId}` — a boolean-ack signal sufficient for [#371](https://github.com/let-sunny/canicode/pull/371) half-weight density scoring, but nothing more. Live v0.11.0 smoke surfaced the gap concretely: a Button FILL gotcha on an instance child fell back to annotation (ADR-012 default), and the annotation's headline read "The fix below could not be applied on this instance child — the property silently ignored the write or the override was rejected." The user's actual answer ("FILL") was not the primary payload. A code-gen LLM reading that annotation would conclude "skip this, it failed" rather than "use FILL" — silent data loss at the most load-bearing hop of the roundtrip.

**Decision**: Codified in [ADR-019](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-019-annotation-payload-carries-user-intent-scene-write-outcome-is-metadata). An annotation is the contract between roundtrip and code-generation, not a memo about what the roundtrip couldn't do. Every annotation produced from a gotcha answer must carry the user's answer as its primary structured payload:

```
{ nodeId, ruleId, intent: { field, value, scope }, sceneWriteOutcome: { result, reason }, codegenDirective }
```

Two surfaces, same fields: structured payload (`readCanicodeAcknowledgments` → `figma-implement-design`) reads `intent` first; canvas text (human-readable Figma annotation) leads with the answer ("User answered: FILL"), then the caveat — never leads with "could not be applied". Intent is authoritative when scene value and intent disagree: code-gen trusts the annotation over the Figma scene property.

**Why this was codified as an ADR, not just a bug fix**: The data-loss surface was a schema gap, not a wording problem. Five open issues ([#444](https://github.com/let-sunny/canicode/issues/444), [#443](https://github.com/let-sunny/canicode/issues/443), [#423](https://github.com/let-sunny/canicode/issues/423), [#427](https://github.com/let-sunny/canicode/issues/427), [#440](https://github.com/let-sunny/canicode/issues/440)) converge on the same contract — writing them separately without fixing the shared contract first would produce inconsistent surface treatments. ADR-019 is a strict extension of the existing annotation stack: [ADR-010](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-010-roundtrip--gotcha-answers-applied-back-to-figma-design) committed canicode to carrying the answer back to Figma somewhere; [ADR-012](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-012-safer-write-default--instance-override--annotation-by-default-definition-write-opt-in) explained the "somewhere" is often annotation rather than scene property; [ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017-rulegotcha-output-channels--rule-based-best-practice-detection-gotcha-as-annotation-output) framed annotation as the durable channel. ADR-019 completes the stack by specifying what must actually be on the durable payload so the handoff is lossless.

**Impact**: Implementation fans out across ≥4 follow-up PRs (schema extension [#444](https://github.com/let-sunny/canicode/issues/444); Step-4 canvas text rewrite [#443](https://github.com/let-sunny/canicode/issues/443); per-rule `annotationValueSchema`; `computeRoundtripTally.intentRecorded` [#423](https://github.com/let-sunny/canicode/issues/423)/[#427](https://github.com/let-sunny/canicode/issues/427)). Legacy annotations migrate in place — reader treats missing `intent` as `undefined` (still valid for density scoring) and surfaces a warning, re-running `/canicode-roundtrip` upgrades the annotation on that design. Category-weight, scoring, and ADR-012 write policy are unchanged. Success metric for the roundtrip itself stops being grade drift and becomes "intent captured on every answered gotcha" — directly closing out the "grade is no longer a success metric" thread below.

## v0.11.0 release + lint-first deepens into skill prose ([#423](https://github.com/let-sunny/canicode/issues/423))

**Before**: v0.11.0 shipped with new CLI surface (`init --cursor-skills`), new rule subtype (info-collection), scope-aware rule behavior, and split rule-score/gotcha-annotation channels. The "Score → Lint and roundtrip" identity shift (see [2026-04-20 entry](#identity-copy-score--lint-and-roundtrip-package--readme--repo-description)) had updated the package description, README Step 4, and repo description — but `canicode-roundtrip/SKILL.md` still promised "half-weight density now produces a small visible movement when annotations are recognised."

**Release smoke method**: Fresh-agent onboarding test against the published 0.11.0 — two hosts (Claude Code + Cursor), both given only the GitHub URL and a "my friend recommended this" framing, no pre-briefing. Both agents successfully onboarded (installed skills, registered MCPs, ran `/canicode-roundtrip`) without prompt engineering — strong signal that README + `docs setup` reach the AI onboarding bar the release was targeting.

**What the smoke measured that the pipeline can't**: full roundtrip against a live Figma file (Simple Design System community fixture) exercised the ADR-012 default path, the ADR-017 channel split at read-side (annotations recognised in re-analyze), and the instance-child silent-ignore fix from [#401](https://github.com/let-sunny/canicode/pull/401). All worked in live as designed.

**After**: 23 followup issues filed ([#420–#442](https://github.com/let-sunny/canicode/issues?q=is%3Aissue+created%3A2026-04-22)). Durable reframe captured in [#423](https://github.com/let-sunny/canicode/issues/423): **grade movement is no longer a roundtrip success metric**. Roundtrip SKILL.md will be rewritten to signal success as "N gotchas closed, M annotated, K remaining — ready for code-gen" rather than grade drift. Two channels confirmed stale for the same reason: grade is a best-practice snapshot (transient, per ADR-017), not a completion metric. Also triggers ripple edits in `canicode-gotchas/SKILL.md` and README "Roundtrip Workflow".

**Rationale**: The 04-20 identity shift stopped at external surface (package, README, repo description) because internal prose hadn't been audited yet. Live smoke surfaced the stale promise in the skill's own prose within one roundtrip run. Fixing it now prevents a recurring "why didn't the grade move?" confusion for every future roundtrip user, and aligns the skill with the lint-first direction that rule-based channel work ([ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017-rule-based-best-practice-detection-and-annotation-output-402--406)) already codified at the code layer.

**Other high-signal findings (for 0.11.1 patch)**: helpers.js `walk()` crashes on TEXT/VECTOR nodes because `node.children` is a throwing getter that the existing try/catch doesn't cover ([#421](https://github.com/let-sunny/canicode/issues/421)); `upsert-gotcha-section --section -` fails cac parsing ([#420](https://github.com/let-sunny/canicode/issues/420)); agent-setup flow leaks the Figma token into chat transcripts ([#442](https://github.com/let-sunny/canicode/issues/442)). None block 0.11.0 but together justify a fast 0.11.1 patch rather than rolling into 0.12.

---

# 2026-04-21

Four decisions shipped across a single review thread ([#409](https://github.com/let-sunny/canicode/pull/409) → [#410](https://github.com/let-sunny/canicode/pull/410) → [#411](https://github.com/let-sunny/canicode/pull/411)). They stack: channel vocabulary first ([ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017-rule-based-best-practice-detection-and-annotation-output-402--406)), rule-purpose classification next ([#406](https://github.com/let-sunny/canicode/issues/406)), scope contract after ([ADR-018](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-018-analysis-scope-selection--page-vs-component)), and an orchestration-level policy that turned a latent calibration landmine into a tested contract.

## ADR-017: rule-score vs gotcha-annotation channel split ([#402](https://github.com/let-sunny/canicode/issues/402) / [#409](https://github.com/let-sunny/canicode/pull/409))

**Before**: `GOTCHA_QUESTIONS` was keyed 1:1 by `RuleId`, which led to the (wrong) reading that the rule system and the gotcha system were the same system. When a rule fired, both a score penalty and a gotcha question were emitted, and there was no contract separating them. Downstream consumers (report UI, LLMs reading MCP output, roundtrip apply step) had to guess whether a given emission was "this design is wrong, fix it" or "we need more information to code this."

**After**: Introduced a typed channel vocabulary in `contracts/channels.ts` that every rule output now carries: `detection` ("rule-based"), `outputChannel` ("score" | "annotation"), `persistenceIntent` ("transient" | "durable"). Rule issues surface as `(rule-based, score, transient)`; gotcha questions surface as `(rule-based, annotation, durable)`. Detection is unified (a single rule pass produces both); treatment is separated (score is a side-effect of a best-practice violation; annotation is durable context for code generation and must survive even when the rule eventually stops firing).

**Rationale**: The two outputs serve different purposes. A rule score represents "this design violates a best practice" — it's transient and should disappear when the design improves. A gotcha answer represents "the designer told us what they meant here" — it's durable and should persist even after the triggering rule gets fixed (the canonical `no-auto-layout` example: once the user adds Auto Layout, the rule stops firing, but the gotcha answer about direction/gap remains valuable context for code-gen). Encoding both as the same "rule output" erased the distinction. The channel vocabulary makes it explicit at the type level.

**Implementation**: Shared schemas in `src/core/contracts/channels.ts` with `.extract()` narrowing per consumer (`OutputChannelSchema.extract(["score"])` for `McpIssueSchema`, `extract(["annotation"])` for `GotchaSurveyQuestionSchema`). `buildResultJson` and `mapToQuestion` stamp the literals at the production site; producers can't emit without them. Audited in-repo: no `McpAnalyzeResponseSchema.parse|safeParse` callers, no cached JSON pinned to the pre-change schema — additive at the external boundary.

**Crossref**: [ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017-rule-based-best-practice-detection-and-annotation-output-402--406) documents the framing. Prepared the ground for [#406](https://github.com/let-sunny/canicode/issues/406) (info-collection subtype, next entry) by giving "purpose" a place to land in the contract.

---

## info-collection rule purpose + `missing-prototype` re-enable ([#406](https://github.com/let-sunny/canicode/issues/406) / [#410](https://github.com/let-sunny/canicode/pull/410))

**Before**: Every rule was treated as a violation — fire counts directly mapped to score penalties. For rules like `missing-prototype` and `missing-interaction-state`, that framing fell apart: Figma cannot natively encode "what happens on click" or "which interaction states exist," so these rules fire not because the design is wrong but because the format itself is silent on information the code needs. `missing-prototype` had been disabled outright ([#139](https://github.com/let-sunny/canicode/issues/139)) because its score (-3) swung grades on fixtures whose Figma exports lacked `interactionDestinations`. The severity framing ("blocking," "risk") also conflated "you must fix this" with "please tell us what you meant."

**After**: Added `RulePurpose` to the channel vocabulary (`violation` | `info-collection`). `missing-prototype` and `missing-interaction-state` are now classified as `info-collection`, meaning the gotcha annotation IS the primary output and the score is a deliberately minimal trigger (-1) whose job is to surface the question, not punish the design. Survey generator lets `missing-info` severity through only for `info-collection` rules, keeping `raw-value` and other violation-rule `missing-info` out. `missing-prototype` is re-enabled at score -1.

**Rationale**: The re-enable hinged on empirical proof that -1 × N fires could not swing grades. Measured all 24 `fixtures/done/*` with and without `missing-prototype`: **0/24 grade shifts**. Maximum impact was -1 percentage point on three fixtures where the rule fires 40–42 times (`desktop-shop`, `mobile-shop`, `mobile-slot`). The sqrt density damping (2026-03-31) absorbs high fire counts into sub-1-point swings, well under the 5-point grade boundary. This is the first time a score-impact claim in the decision log is backed by a full-matrix before/after table rather than spot checks.

**Implementation**: `RULE_PURPOSE: Record<RuleId, RulePurpose>` sibling map in `rule-config.ts` (mirrors `RULE_ID_CATEGORY` — keeps existing `RuleDefinition` call sites untouched and gives custom rules a safe default via `getRulePurpose(string)` returning `"violation"`). SKILL prose in `canicode-gotchas` and `canicode-roundtrip` was updated so info-collection `missing-info` questions are framed as annotation-primary context, not violations to fix. Cross-run answer persistence (using `nodeId + questionType` as a dedupe key) was deliberately scoped out of this PR — it touches `upsertGotchaSection` and the SKILL workflow and deserves its own change surface.

**Crossref**: Builds on [ADR-017](#adr-017-rule-score-vs-gotcha-annotation-channel-split-402--409). The empirical validation method (24-fixture before/after table) will be the template for future score changes that risk grade regression — the value of recording it is process, not just outcome.

---

## ADR-018: analysis scope — `page` vs `component` ([#404](https://github.com/let-sunny/canicode/issues/404) / [#411](https://github.com/let-sunny/canicode/pull/411))

**Before**: Rules had no notion of what they were analyzing. A FILL root on a standalone component is the design contract (the parent decides the bounds); the same FILL root on a page container is a missing bound. Without scope context, responsive-critical rules like `missing-size-constraint` either over-fire on components (false positives) or under-fire on pages (missed responsive bugs). This became a hard blocker for [#403](https://github.com/let-sunny/canicode/issues/403) (`missing-size-constraint` redesign) because the rule can't branch on "is the root a page or a component?" without the engine passing it down.

**After**: One `AnalysisScope` ("page" | "component") resolved per analysis run and threaded through every `RuleContext`. Detection is deterministic from the analysis root's node type: `COMPONENT` / `COMPONENT_SET` / `INSTANCE` → `component`; `FRAME` / `SECTION` / `CANVAS` / `DOCUMENT` / `GROUP` / etc. → `page`. CLI `--scope` flag and MCP `scope` parameter override the heuristic when callers know better. Scope is constant per analysis — whether a current node happens to descend from a `COMPONENT` is already signalled by `componentDepth`, not by re-deriving scope per node.

**Rationale**: Option A (interactive prompt at analysis start) was rejected because canicode's primary call sites are CLI/MCP automation, not interactive shells. Option B (auto-detect from root node type) plus an override handles the ambiguous cases without adding friction. Multi-scope analysis (one run covering both a page and its inner components) was explicitly scoped out — "one run, one scope" keeps rules simple and keeps downstream consumers from having to re-walk the tree to figure out which regime applies. Rules are intentionally not modified in this PR; the contract lets follow-up rule redesigns ship without a second round of plumbing.

**Implementation**: New contract in `src/core/contracts/analysis-scope.ts` with `AnalysisScopeSchema` + `detectAnalysisScope`. `RuleContext.scope`, `AnalysisResult.scope`, `buildResultJson(...).scope`, and `McpAnalyzeResponseSchema.scope` surface the resolved value so the report UI, `figma-implement-design`, and the gotcha UI can all branch the same way rules will. `ruleRegistry.unregister` was added for tests that register a throwaway rule and need to restore the registry afterwards (used in the scope-injection test with `try/finally`). All seven `AnalysisResult`/`RuleContext` test-fixture constructors were migrated in one sweep.

**Crossref**: [ADR-018](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-018-analysis-scope-selection--page-vs-component). Extends the rule-context vocabulary begun in [ADR-017](#adr-017-rule-score-vs-gotcha-annotation-channel-split-402--409). First consumer: [#403](https://github.com/let-sunny/canicode/issues/403) (`missing-size-constraint` redesign).

---

## Calibration `--scope page` policy + `.scope` override ([#411](https://github.com/let-sunny/canicode/pull/411))

**Before**: ADR-018 by itself was latent. 24 of 24 `fixtures/done/*` have `COMPONENT` as their root (the "Simple Design System (Community)" packages each screen as a `Platform=Desktop`/`Platform=Mobile` variant). Under the ADR-018 heuristic, they all auto-detect as `component` scope. Because no rule currently branches on scope, grades don't change *today* — but the moment [#403](https://github.com/let-sunny/canicode/issues/403) landed with scope-aware `missing-size-constraint` logic, 24 fixtures would silently regress without a single code change to the rule in question. A reviewer concern became a hard requirement: the scope PR needed an orchestration-level defense, not just a doc note.

**After**: `scripts/calibrate.ts` resolves a per-fixture scope via `resolveCalibrationScope(fixturePath)` — defaults to `"page"`, overridden by a `<fixture-dir>/.scope` plain-text file if present (enum-validated). Resolved scope is passed to `calibrate-analyze --scope` and surfaced in the run's `analysis.json` so any future grade-diff audit can tell at a glance which scope each run used. CLI `calibrate-analyze --scope` stays a neutral pass-through so ad-hoc runs behave the same as production; the policy lives in the orchestrator.

**Rationale**: Empirical validation made the landmine real, not theoretical. Spot-checked two fixtures: running without `--scope` produced `"scope": "component"` (auto-detect); running with `--scope page` produced `"scope": "page"`. Grade (B 75%) was identical in both because no rule consumes scope yet, but the scope field in the JSON output flipped — which is exactly the signal a scope-aware rule redesign would see. The defense against regression is therefore not "trust the ADR" but "the orchestrator injects `--scope page` 100% of the time, and if that ever stops being true, the `auto-fallback` test in `calibration-compute.test.ts` fails immediately."

**Implementation**: `CalibrationConfigSchema.scope` + `runCalibrationAnalyze` passes it through to `analyzeFile`. `scripts/calibrate.ts` injects `--scope ${scope}` into every ANALYZE step; verified with `ls fixtures/done/*/.scope` → 0 override files today, so all 24 run as `page`. Three new tests in `calibration-compute.test.ts` cover `page` override, `component` override, and the auto-fallback case (which intentionally asserts `"component"` for the COMPONENT-rooted fixture — this is the canary test: if it ever flips, the orchestrator policy has lost its teeth). README Customization table records `--scope` at the user-facing surface; `CUSTOMIZATION.md` is left alone because it documents config-file surface only.

**Crossref**: The separation between CLI-neutral pass-through and orchestration-level policy mirrors the [Calibration pipeline: delegated → explicit orchestration](#calibration-pipeline-delegated--explicit-claude--p-orchestration-245) decision from 2026-04-16 — the orchestrator owns policy; the CLI stays a primitive. The "canary test asserts today's fixture shape" pattern (encoding "root is COMPONENT" as a test so it breaks loudly if fixtures change) is new enough to borrow for future calibration-adjacent PRs.

---

# 2026-04-20

Three decisions shipped in [v0.10.3](Release-0.10.3) — all fed by the v0.10.2 onboarding regression walkthrough ([#342](https://github.com/let-sunny/canicode/issues/342)).

## Predict-the-fallback design pattern — `probeDefinitionWritability` ([#357](https://github.com/let-sunny/canicode/issues/357))

**Before**: The Definition-write picker presented "annotate vs propagate" as an open binary, then the runtime fallback in `applyWithInstanceFallback` quietly rewrote propagate-on-remote-source to annotate when the live `getMainComponentAsync()` returned `remote === true` (Experiment 10) or `null` (Experiment 11). The user had no way to know which branch they were about to land in. Live walkthrough on Simple Design System (Community) under v0.10.2 surfaced the failure mode: the user opted in, every write fell through to annotation, the close message read like the opt-in had been ignored.

**After**: A read-only pre-flight `probeDefinitionWritability(questions)` runs in a small `use_figma` batch BEFORE the picker is shown. It walks every distinct `sourceChildId` once and classifies it using the *same* writability detection as the runtime fallback — so the probe verdict and the runtime behaviour cannot diverge. Three branches feed the picker:
- **`allUnwritable === true`** → drop the opt-in option entirely, offer "annotate / cancel".
- **`partiallyUnwritable === true`** → show the split count and the unwritable source names, then ask for confirm.
- **neither** → existing picker prose.

**Rationale**: The pattern worth recording is *"if a runtime path silently rewrites a user choice, predict the rewrite up-front and hide the option that wouldn't survive."* The picker is the contract; the runtime fallback exists for inflight writes mid-batch (e.g. one source flips remote during a long batch), not for upgrading silent rewrites into the user-visible flow. This also retroactively justifies why the runtime fallback in [ADR-011](#adr-011-three-tier-write-policy--orchestrator-confirms-once-helper-stays-quiet-shipped-in-303--ships-in-310) and [ADR-012](#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in-295) was always a *fallback*, never a primary path — a primary path always asks first.

**Implementation**: [#361](https://github.com/let-sunny/canicode/pull/361) added the helper (TS source + bundled `helpers.js` IIFE export), 9 unit tests covering all branches + dedup-by-`sourceChildId` + name-dedup-for-picker-copy + first-seen ordering, and the SKILL.md picker prose for both new branches. Available as `CanICodeRoundtrip.probeDefinitionWritability(questions)` inside any `use_figma` batch.

**Crossref**: Mirrors the runtime detection in `apply-with-instance-fallback.ts` exactly (Experiment 10 `mainComponent.remote === true`, Experiment 11 `mainComponent === null`) — drift would re-introduce the "I opted in, why did I get annotations?" failure mode this decision was meant to remove. Locked by tests on both sides of the mirror.

---

## Identity copy: "Score" → "Lint and roundtrip" (package + README + repo description)

**Before**: External-facing surfaces still introduced canicode as "Score your Figma designs with AI-calibrated rules" (`package.json`) and "Analyze Figma designs for development & AI readiness. 16 rules, density-based scoring (S~F), HTML reports..." (GitHub repo description). README Step 4 said "verify the grade improved." All three were holdovers from the pre-roundtrip identity (lint > score, [Round-Trip Pivot](#round-trip-pivot-diagnosis--gotcha-elicitation-241) on 2026-04-09, [ADR-013](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-013-canicode-as-design-augmentation--code-generation-belongs-to-figma-implement-design) on 2026-04-17). The internal direction had moved; the marketing copy hadn't followed.

**After**: All three surfaces now lead with roundtrip framing.
- `package.json` description: `"Lint Figma designs for AI code-gen and roundtrip the answers back into the file. CLI + MCP server."`
- README Step 4: *"Re-analyze — verify the gotchas were addressed (grade movement is a side-effect)."*
- GitHub repo description: `"Lint Figma designs for AI code-gen and roundtrip the answers back into the file. Diagnose gotchas, capture answers from the designer, write fixes back via the Figma Plugin API, then hand off to figma-implement-design. CLI + MCP server + Claude Code skills."*

**Rationale**: Same framing as the [ADR-012](#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in-295) wrap-up rubric ([#341](https://github.com/let-sunny/canicode/issues/341), [#352](https://github.com/let-sunny/canicode/issues/352)) — the value canicode delivers is the gotcha-answer carry into code-gen, not score movement. Score still appears (as a footnote in close messages, as `latestRelease`'s detail), but it stops being the headline. Out-of-scope for this round: changing the npm keywords or the "16 rules, scoring (S~F)" repo Topics — those are infra metadata, not product positioning.

**Implementation**: [#362](https://github.com/let-sunny/canicode/pull/362) (the v0.10.3 release PR) bundled the package + README change with the version bump in one commit so the npm description shipping for 0.10.3 already matches the new identity.

---

## Probe gate: assert missing variant from evidence, not absence ([#354](https://github.com/let-sunny/canicode/issues/354))

**Before**: `missing-interaction-state` fired on any INSTANCE whose master had no `state` variant axis visible. But the Figma REST API does not consistently mirror `componentPropertyDefinitions` onto deeply-nested INSTANCE children, and `context.file.componentDefinitions` only contains masters the loader actually fetched — external-library masters stay null even after extra component-definition passes. When BOTH paths were empty, the rule was asserting a missing variant from the absence of evidence. Live regression on Simple Design System surfaced a State=Disabled instance where the rule false-positived on a master that already had the disabled variant.

**After**: A new helper `canDetermineVariants(node, context)` runs at the top of `missingInteractionStateCheck` and returns `false` when the node is an INSTANCE with neither own `componentPropertyDefinitions` nor a fetched master in `context.file.componentDefinitions`. The verdict is treated as unknown and the rule skips that node. COMPONENT nodes are special-cased — a COMPONENT IS the master, so absence of propDefs on a COMPONENT is itself meaningful evidence (designer never added variants), and the rule still fires.

**Rationale**: This is the lint-vs-score framing playing out in rule logic. A false-positive in lint mode is a worse failure than a missed flag — the user has to prove the rule wrong against a master they may not even own. The data-availability gate moves the rule from "fire by default" to "fire only when we can see what we're asserting against."

**Implementation**: [#358](https://github.com/let-sunny/canicode/pull/358) shipped the gate with 3 new test cases (the #354 repro, a regression guard for the positive path, and an empty-propDefs edge case) and updated 5 existing tests to seed the master into `componentDefinitions` (because pre-#354 they relied on the rule firing without that seed).

**Pattern note**: Same shape as the predict-the-fallback decision above — both are about *adding evidence requirements before asserting*. Worth watching whether other rules (`missing-component`, `low-component-coverage`) have similar absence-of-evidence assertions that should be gated.

---

# 2026-04-19

## ADR-015: Gotchas SKILL.md lifecycle — workflow at top, accumulating per-design sections ([#340](https://github.com/let-sunny/canicode/issues/340) / [#346](https://github.com/let-sunny/canicode/pull/346))

**Before**: `canicode-roundtrip` Step 3 wrote gotcha answers to `.claude/skills/canicode-gotchas/SKILL.md` with the explicit instruction *"Always overwrite any existing file — each run produces a fresh file"*. The overwrite destroyed the workflow region installed by `canicode init`, so `/canicode-gotchas <new-url>` re-invocation broke (Claude loaded stale per-design answers as the workflow), multi-design history was unsupported, and recovery required re-running `canicode init`. Live repro on Experiment 09 — fresh Claude correctly diagnosed the broken state and surfaced a 3-option recovery menu.

**After**: One file with two regions separated by the `# Collected Gotchas` heading. The frontmatter + workflow prose above that heading is the skill loader contract — written once by `canicode init` and never modified by `/canicode-gotchas` or `/canicode-roundtrip` runs. Per-design gotcha answers live in numbered sections below, identified by a `Design key` bullet (`<fileKey>#<nodeId>` for Figma URLs; absolute fixture path otherwise). Re-running on the same design replaces that section in place (preserving its `#NNN` number). A different design appends a new section. No auto-prune — history grows until the user manually edits.

**Rationale**:
- **Single file (not per-design folders)** — keeps `canicode init` install simple, no folder enumeration, one audit surface. Per-design folders were rejected as too heavy.
- **Append, not overwrite** — `/canicode-gotchas` re-invocation must keep working, multi-design history must accumulate, overwrite breaks both.
- **Workflow at top, sections below** — workflow is the skill loader's contract; per-design data is payload. Same shape as `.claude/docs/ADR.md` itself, so the lookup pattern is familiar (`figma-implement-design` greps for the matching `## #NNN — …` section by `Design key`).
- **Structural markers, not heading literals** — Step 4b detection keys off YAML frontmatter (discriminates pre-#340 clobber from valid installs) + `# Collected Gotchas` heading (discriminates post-#340 from older-workflow installs). Heading literals like `# Workflow` were rejected as fragile across SKILL.md revisions.

**Implementation**: [#340](https://github.com/let-sunny/canicode/issues/340) tracked the design discussion. [#346](https://github.com/let-sunny/canicode/pull/346) shipped the upsert-by-designKey contract in both `canicode-gotchas/SKILL.md` (Step 4) and `canicode-roundtrip/SKILL.md` (Step 3) atomically with the bundled-helper rebuild, plus the ADR record itself. Recovery from a pre-#340 clobbered state is `canicode init --force` (no separate restore command — see ADR-014).

**Canonical record**: [ADR-015 in `.claude/docs/ADR.md`](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-015-gotchas-skillmd-lifecycle--workflow-at-top-accumulating-per-design-sections) — single-source-of-truth for the decision; this Decision Log entry is the chronological pointer. (The ADR shipped originally as ADR-016 due to an off-by-one suggestion; renumbered to ADR-015 in [#347](https://github.com/let-sunny/canicode/pull/347) with no other downstream cleanup needed.)

---

## Onboarding execution test on v0.10.0 — 4 frictions filed ([#332](https://github.com/let-sunny/canicode/issues/332))

**Before**: ADR-014 (#318/#319, 2026-04-18) shipped `canicode init` and the bundled-skill install path. The decision was validated end-to-end on the maintainer's machine. No fresh-user replay had been run against the published 0.10.0 npm artifact.

**After**: Ran a dual-agent onboarding execution test on freshly-published `canicode@0.10.0` — a fresh Claude Code session role-played a brand-new user from a realistic first-message; the host session moderated. Captured 4 frictions (all 0.10.1 milestone) and 4 positive validations (rows 5, 6, 7, 10 of the walkthrough). Full walkthrough: [Experiment 09](Experiment-09-onboarding-execution-2026-04-19).

**Findings**:

- **[#338](https://github.com/let-sunny/canicode/issues/338)** — README install line shows bare `canicode init` without `npx`; fresh shell hits exit 127. AI subject auto-recovered with `npx -y`; human user would not. Fix shipped in PR [#343](https://github.com/let-sunny/canicode/pull/343).
- **[#339](https://github.com/let-sunny/canicode/issues/339)** — Figma MCP just-in-time `claude mcp add` writes `.mcp.json` but tools are not loaded until Claude Code restart. `canicode-roundtrip` Step 0 has no precheck, so users complete analyze + ~5–15 min gotcha survey before Step 4 fails with *"use_figma not loaded"*. Fix: add Step 0 precheck verifying `mcp__figma__use_figma` is callable before any user-facing work.
- **[#340](https://github.com/let-sunny/canicode/issues/340)** — `canicode-roundtrip` Step 3 writes gotcha answers to `.claude/skills/canicode-gotchas/SKILL.md`, overwriting the source workflow that `canicode init` had installed. Live repro: subsequent `/canicode-gotchas` invocation showed a 3-option recovery menu — the menu IS the friction. Proposed fix: ADR-style append (workflow at top, per-design answer sections accumulate as numbered sections). Cross-cuts [ADR-014](#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) — the init install path is now also a recovery path.
- **[#341](https://github.com/let-sunny/canicode/issues/341)** — Step 5's "Design improved from C to C" reads as failure under [ADR-012](#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in-295). Annotations don't move the rule-engine score, but they ARE the value (gotcha answers captured as design-embedded context for code-gen). Fix: replace grade-only message with `X resolved / Y annotated / Z remaining` issues-delta breakdown.

**Methodology — Dual-agent observation**: Two Claude Code sessions on different working directories. The subject (fresh, empty context) gets the realistic first-message. The moderator observes every tool call, file write, and skill invocation. Captures friction in real time without contaminating subject behavior. AI subjects are more tolerant of cryptic errors than humans, so observed failure rates are a lower bound on human friction. N=1 subject is the main limitation; replication with different first-messages would strengthen attribution. Worth codifying as a release-gate for minor/major versions if 0.10.1 re-test holds up.

---

# 2026-04-18

## ADR-014: Skill distribution via npm package + explicit `canicode init` install ([#318](https://github.com/let-sunny/canicode/issues/318) / [#319](https://github.com/let-sunny/canicode/issues/319))

**Before**: Claude Code skill files lived only inside the canicode repo at `.claude/skills/`. The README install section instructed users to manually `cp -r .claude/skills/canicode ~/.claude/skills/` to register the lightweight wrapper skill, and the more capable `canicode-roundtrip` skill was effectively unreachable for end users — it was never copied or documented as part of setup. Token configuration was a separate step.

**After**: Single command — `npx canicode init --token figd_xxx` — saves the Figma MCP token and installs all three skills (`canicode-roundtrip`, `canicode-gotchas`, `canicode`) into the user's `.claude/skills/` directory. Flags: `--global` (install to `~/.claude/skills/` instead of the project-local `./.claude/skills/`), `--no-skills` (preserve the pre-#318 token-only behavior), `--force` (overwrite existing skill files without prompting). The skill files (including `canicode-roundtrip`'s `SKILL.md` + `helpers.js`) are bundled inside the published npm tarball via `package.json`'s `files` array.

> **Subsequent change ([#505](https://github.com/let-sunny/canicode/issues/505), 2026-04-27)**: `--no-skills` was removed. Token-only management now lives under a separate surface — `canicode config set-token` — so `init` always means "install skills (and persist a token if one is supplied or prompted)." Bare `npx canicode init` in a TTY now prompts for the token interactively; the non-TTY fallback prints the setup guide. `--cursor-skills` was added to also install Cursor copies under `.cursor/skills/`. See the [Setup](Setup) page for the current flag set.

**Rationale**:
- **Auto-discovery scope** — Claude Code only scans `<project>/.claude/skills/` and `~/.claude/skills/`; files under `node_modules/canicode/skills/` are invisible. Installation has to land skills in one of the two scanned directories.
- **No marketplace exists** — there is no first-party Claude Code skill marketplace today. npm is already where canicode users install canicode itself, so bundling skills alongside the package removes a whole second distribution channel.
- **Postinstall is a security / UX antipattern** — a postinstall hook would silently write files outside the package on every `npm install`, which users cannot meaningfully audit and which surprises CI environments expecting `npm install` to be side-effect-free outside `node_modules`.
- **Explicit init = user-initiated + idempotent** — `canicode init` only runs when the user asks, prints what it is about to install, and can be re-run safely (`--force` to overwrite). Upgrades after a `canicode` release are just a second `canicode init` invocation.

**Implementation**: [#318](https://github.com/let-sunny/canicode/issues/318) ships the CLI, build, README, and bundled skill files. [#319](https://github.com/let-sunny/canicode/issues/319) (this entry's companion) ships ADR-014, the Decision Log entry, and the new Wiki [Setup](Setup) page.

**Canonical record**: [ADR-014 in `.claude/docs/ADR.md`](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install) — single-source-of-truth for the decision; this Decision Log entry is the chronological pointer.

---

## ADR-012: Safer write default — annotate by default, definition write opt-in ([#295](https://github.com/let-sunny/canicode/issues/295))

**Before** (ADR-011, shipped in [#303](https://github.com/let-sunny/canicode/pull/303)): Three-tier write policy — scene write first → on override throw, propagate to source definition after one batch-level confirmation → annotate only on external-library / remote read-only failure. A single "yes" covers the whole batch, but the propagation set is not shown to the user ahead of time. [Experiment 10](https://github.com/let-sunny/canicode/wiki/Roundtrip-Experiment-2026-04-17) confirmed one definition write fans out to every non-overridden instance of that component in the file in a single readback cycle.

**After** (ADR-012, [#304](https://github.com/let-sunny/canicode/pull/304)): Scene / instance-child write stays first. On override throws **or** silent-ignore paths, the default becomes annotate-the-scene-node. Definition writes become opt-in via a per-run flag (`allowDefinitionWrite`, default `false`) set by the orchestrator only for runs where the user has explicitly accepted the reshape-every-non-overridden-instance trade-off. Local components and external published libraries behave the same by default — removes the annotate-when-external / propagate-when-local asymmetry that #295 called hard to reason about.

**Rationale**: canicode is positioned as a checker / linter-style tool. A missed fix (annotation on the scene node + no write) is recoverable in the next roundtrip pass. A mis-propagated definition edit requires the designer to manually revert in Figma and re-inspect every instance. Batch-level confirmation never surfaces the propagation set, so "yes" means "yes, I trust the tool" rather than "yes, I accept reshaping these N instances." Flipping the default keeps the safe path safe and makes the powerful path something a user opts into with eyes open.

**Q1–Q5 resolved in-ADR** (all against Experiment 08/09/10 data already captured in ADR-011's Verification blocks — no new experiment required):

- **Q1 Which properties accept instance overrides**: `itemSpacing`, `paddingTop/R/B/L`, alignment props, `cornerRadius`, `opacity`, `fills`, `layoutSizing*` accept direct writes on instance children. `minWidth` / `maxWidth` / `minHeight` / `maxHeight` throw — route to annotation under the new default. `layoutMode` has silent-ignore cases — also route to annotation. Variable binding via `setBoundVariable` bypasses the override gate entirely and is still attempted **before** annotation whenever the answer names a token, so bound-variable answers apply as before; only raw-value answers on the ❌ subset land as annotations.
- **Q2 Confirmation granularity**: per-run flag for v1, not per-rule or per-instance. `use_figma` runs one JavaScript batch and cannot pause mid-batch for user input — per-instance prompting is infeasible without splitting the batch (explicitly out of scope per #295). Per-rule tables are a plausible v2 once opt-in usage data exists.
- **Q3 Fallback annotation UX**: `labelMarkdown` names the source component (`instanceContext.sourceComponentName`) and states the recommended target (e.g. *"Apply `itemSpacing: 16` on the source component **Card** to share across all instances."*). Exact propagation counts are a stretch goal — walking every instance of a component in-file is not free in a batch and we lack measured cost data.
- **Q4 Library vs local default**: same default for both. ADR-011 required the asymmetry only because the external path was physically blocked by remote read-only errors; unifying under annotate-by-default removes the split-brain.
- **Q5 Rules that keep propagating**: defer. `non-semantic-name` is the strongest candidate (low visual risk, high automation value, renamed component obvious in layer tree), but a per-rule table before v1 opt-in usage data would be premature.

**Docs-only scope**: PR #304 ships only the ADR + a one-line SKILL.md callout retitle. The actual flag wiring, three-tier prose flip, and `resolveGotchaApplyTarget` rename ship in a follow-up issue opened after ADR-012 lands. SKILL.md's three-tier policy prose intentionally stays aligned with current bundled-helper behavior until that atomic code+prose change ships — avoids the "doc says X, helper does Y" drift that motivated #303.

**Implementation follow-up**: [#305](https://github.com/let-sunny/canicode/issues/305) tracks the four deferred items — `allowDefinitionWrite` option on `applyWithInstanceFallback` (default `false`), atomic SKILL.md three-tier prose flip + bundled-helper update, `resolveGotchaApplyTarget.shouldPreferDefinitionForLayoutProps` rename/demote to opt-in-hint semantics, telemetry counter for skipped definition writes. #295 closed on 2026-04-18 after #305 was opened — the discussion role is complete; the implementation lives in #305.

---

# 2026-04-17

## True roundtrip: gotcha answers → Figma design ([#281](https://github.com/let-sunny/canicode/issues/281))

**Before**: One-way flow — analyze → gotcha survey → answers passed as code generation context. Design itself never improves. Next time the same gotchas are needed again.

**After**: True roundtrip — analyze → gotcha survey → answers applied back to Figma design via `use_figma` (Plugin API). Re-analyze passes without gotchas → clean code generation.

**PoC results** (tested on [Simple Design System](https://www.figma.com/design/PUNBNLflVnbxKwCSSb6BvK/)):

| Test | Plugin API | Result |
|---|---|---|
| Node name change | `node.name = "..."` | ✅ |
| Auto-layout spacing | `node.itemSpacing = 24` | ✅ |
| Variable binding | `node.setBoundVariable("itemSpacing", var)` | ✅ |
| Sizing mode | `child.layoutSizingHorizontal = "FILL"` | ✅ |
| Annotation (markdown) | `node.annotations = [{ labelMarkdown: "..." }]` | ✅ |
| Revert all changes | Restore original values | ✅ |

**Three strategies for 16 rules**:

| Strategy | Rules | Method |
|---|---|---|
| Property modification (8) | naming ×3, spacing, raw-value, sizing ×2, auto-layout | `use_figma` direct property set |
| Structural modification (4) | deep-nesting, missing-component, detached-instance, non-layout-container | `use_figma` after user confirmation |
| Annotation (4) | absolute-position, variant-structure, interaction-state, prototype | `node.annotations` with gotcha answer |

**Key insight**: Annotations serve as designer communication channel — issues that can't be auto-fixed get gotcha answers recorded directly on the Figma node. Designer sees them in Dev Mode without needing external docs.

**Requirements**: Full seat + file edit permission for `use_figma`.

---

# 2026-04-16

## Calibration pipeline: delegated → explicit `claude -p` orchestration ([#245](https://github.com/let-sunny/canicode/issues/245))

**Before**: Single Claude session orchestrates all subagents (`orchestrator.ts`). Context accumulates across steps, individual steps can't be retried, and flow logic lives in Claude's head rather than in visible code.

**After**: TypeScript script (`scripts/calibrate.ts`) explicitly calls CLI commands for deterministic steps and `claude -p` for judgment steps (converter, gap-analyzer, critic, arbitrator). Strip ablation runs 7 parallel sessions.

**Rationale**:
- **Transparency**: Orchestration logic is in visible, reviewable TypeScript code instead of implicit in a prompt
- **Debuggability**: Individual steps can be retried without re-running the entire pipeline
- **Fresh context**: Each `claude -p` call starts with a clean context window — no accumulated noise from prior steps
- **Per-step tracking**: Timing and artifacts tracked via `index.json` for each step

**Key decisions**:
- TypeScript for the orchestration script (reuses existing Zod schemas and types)
- Strip ablation runs 7 parallel sessions (one per info type) for speed
- Delete `orchestrator.ts` entirely — no backward compatibility layer
- LLM agents used only for judgment steps (converter, gap-analyzer, critic, arbitrator); all deterministic steps run as plain CLI commands

---

# 2026-03-31

## Should scoring separate pixel accuracy from token efficiency? ([#215](https://github.com/let-sunny/canicode/issues/215))

**Status**: Open

**Context**: The 2026-03-31 calibration revealed a 26-44pp gap between analysis grade (D, 51-61%) and actual pixel similarity (78-97%). Designs that AI can implement near-perfectly still receive low grades because token-management (raw-value: 17%) and interaction (39%) categories dominate the score despite having zero pixel impact. Strip ablation confirms: component-references and variable-references strips show 0pp pixel delta but 7-13% token reduction.

**Options**:
- A) Separate scores — pixel accuracy (primary grade) + token efficiency (secondary indicator)
- B) Weighted categories — increase pixel-critical weight, decrease token-management
- C) Status quo — D is correct; AI-friendliness includes efficiency, not just accuracy

**Arguments for separation**: Users see "Grade D" and think "AI can't implement this" when reality is 95% pixel match. The grade is misleading for the primary use case (can AI reproduce this design?).

**Arguments for status quo**: canicode's goal is "zero unnecessary AI token cost." Teams with 300+ node pages care about token budget. A design with 39 raw values IS more expensive to implement repeatedly, even if the first render looks fine.

**Decision**: Pending discussion in [#215](https://github.com/let-sunny/canicode/issues/215).

## Sqrt damping for density scoring ([#227](https://github.com/let-sunny/canicode/pull/227))

**Problem**: Density scoring used linear weighting — each issue contributed `|score|` to the weighted sum. A rule triggering N times contributed N × |score|. This over-penalized designs with many instances of the same issue (e.g., raw-value ×79 = 316 weight), causing most real files to score Grade D/F with no differentiation.

**After**: Same rule triggered N times contributes `|score| × sqrt(N)` instead of `|score| × N`. raw-value ×79 = 4 × sqrt(79) ≈ 36 instead of 316.

**Rationale**: 79 raw-value issues represent one systemic problem, not 79× the difficulty. The first few occurrences identify the problem; subsequent ones have diminishing marginal impact. At low counts sqrt ≈ linear (sqrt(1)=1, sqrt(4)=2), preserving sensitivity for rare issues. At high counts the curve flattens — 79th occurrence adds ~0.2 vs 1st adding 4.

**Result**: Real fixture scores spread across the full grade range instead of clustering at D/F.

## Interaction score -1 instead of disabling ([#210](https://github.com/let-sunny/canicode/issues/210))

**Problem**: `missing-interaction-state` had no valid calibration metric — strip ablation's token delta can't measure "AI guesses wrong hover style" cost. Original plan was to disable the rule entirely.

**But**: Disabling both interaction rules removes the entire interaction category from the UI, breaking the 6-gauge grid layout (5 gauges in a 6-column grid looks unbalanced).

**Decision**: Keep `missing-interaction-state` enabled at `score: -1, severity: suggestion`. The rule still fires and the interaction category stays visible. Score is minimal to reflect uncalibrated status. Once a proper calibration metric is found, the score can be raised via the normal calibration pipeline.

**`missing-prototype`** remains disabled — fixture data doesn't include `interactionDestinations` ([#139](https://github.com/let-sunny/canicode/issues/139)).

## Remove Rule Discovery pipeline ([#218](https://github.com/let-sunny/canicode/issues/218), PR [#220](https://github.com/let-sunny/canicode/pull/220))

**Before**: `/add-rule` command with 5 subagents (Researcher → Designer → Implementer → Evaluator → Critic) + A/B visual validation + `data/discovery-evidence.json` accumulation.

**After**: Removed entirely. New rules are implemented manually and validated via the calibration pipeline.

**Rationale**: The automated pipeline was complex (5 agents, evidence accumulation, filtering) but never produced a rule that survived the full pipeline. Manual implementation is faster and produces higher-quality rules — the developer understands context better than a multi-agent chain. Calibration (`/calibrate-loop`) remains the validation mechanism.

**Removed**: `/add-rule` command, 5 agent definitions, `discovery-evidence.json`, `discovery-prune-evidence`, `discovery-filter-evidence`, `rule-apply-decision`, `calibrate-collect-gap-evidence` CLI commands, related schemas/types/tests.

## Separate Converter from measurements ([#218](https://github.com/let-sunny/canicode/issues/218), PR [#221](https://github.com/let-sunny/canicode/pull/221), [#222](https://github.com/let-sunny/canicode/pull/222))

**Before**: Converter subagent did everything — generate HTML, run `visual-compare`, compute code-metrics, run responsive comparison, compute strip deltas, assemble `conversion.json`.

**After**: Converter generates HTML only (baseline + 6 strip variants) + writes `converter-assessment.json` (ruleImpactAssessment, uncoveredStruggles). Orchestrator runs all measurements deterministically via CLI (`html-postprocess`, `visual-compare`, `code-metrics`) and assembles the final `conversion.json`.

**Rationale**: Measurement is deterministic — same HTML + same screenshot = same similarity score. No LLM judgment needed. Moving measurements to the orchestrator:
- Reduces Converter token consumption (no CLI output parsing)
- Makes measurement reproducible (same CLI, same result)
- Follows the "extract deterministic logic" principle from [#144](https://github.com/let-sunny/canicode/issues/144)

**New CLI commands**: `html-postprocess` (sanitize + inject local fonts), `code-metrics` (htmlBytes, htmlLines, cssClassCount, cssVariableCount).

---

# 2026-03-26

## Removed custom rules feature (PR [#113](https://github.com/let-sunny/canicode/pull/113), -1,465 lines)

- **Before**: `--custom-rules` option for JSON-based custom analysis rules
- **After**: Removed entirely. Only `--config` for score/severity overrides
- **Rationale**: "If a check is worth having, it should be a built-in rule." Custom rules added complexity (diversity denominator issue) without clear value.

## Adopted OAT ablation for calibration ([#108](https://github.com/let-sunny/canicode/issues/108))

- **Evolution**: Token consumption signal → AI thinking tokens → Ablation delta
- **Why ablation won**: It's an established methodology (OAT, Daniel 1973). Delta measurement cancels run-to-run variance. Direct attribution.
- **Lesson**: Research existing methodologies before inventing new approaches.

## Added Step 0 pilot before full experiment

- **Before**: Run all 29 rules (~$225)
- **After**: 3-rule pilot first (~$40) to validate signal stability
- **Result**: Pilot proved ΔT is noise at small scale → saved $225 on invalid experiment
- **Lesson**: Validate measurement methodology before scaling

---

# 2026-03-27

## ΔT signal: dead at small scale, alive at large scale

- **Pilot (50-100 nodes)**: ΔT noise (CV 40%+, direction unpredictable)
- **Large (270+ nodes)**: ΔT +1,044 for structure (44x increase)
- **Why**: Small designs → AI can guess layout. Large designs → layout inference is genuinely hard.
- **Lesson**: Fixture scale fundamentally changes which signals are valid.

## ΔV is the strongest signal (reversed from pilot)

- **Pilot**: All -0.5% (useless)
- **Large**: Structure -10%, token -4%, component -3%
- **Lesson**: Pilot on specialty UI (Time Picker) gave misleading results.

## Disabled unnecessary-node and prototype-link-in-design rules

- **unnecessary-node**: False positives on icon SVG wrappers and intentional layout wrappers. User: "layout wrappers are good, not unnecessary."
- **prototype-link-in-design**: REST API can't access prototype data (private beta). Always penalizes → unfair.
- **Result**: Good fixture score 53% → 59%

## Figma's official design system scores D (59%)

- **Finding**: Figma's own Simple Design System gets D grade with canicode
- **Decision**: Our scoring baseline is too harsh. Needs recalibration ([#119](https://github.com/let-sunny/canicode/issues/119)).
- **User**: "If the best design is D grade, our scoring is wrong."

## design-tree > figma-raw — "information curation > information abundance"

- **Data**: design-tree 94% vs figma-raw 79% (v2 with fair prompt)
- **User hypothesis confirmed**: "design-tree curates info, AI works better with less noise"
- **Why raw is worse**: Noisy JSON overwhelms AI. Image refs have no URLs → AI invents SVGs.
- **Decision**: Never feed raw Figma JSON directly to AI ([#118](https://github.com/let-sunny/canicode/issues/118))

## figma-raw re-experiment (v2) after unfair prompt discovery

- **User caught it**: "figma-raw didn't miss key info — it couldn't hit 375px width. The right side is cropped."
- **Fix**: Added "CRITICAL: root must be 375px" to prompt
- **Result**: bad-structure 3% → 55% (prompt was partly at fault)
- **Lesson**: When results seem extreme, check prompt fairness first

## MCP direct render — don't convert React to HTML via AI

- **Before**: MCP React+Tailwind → AI → HTML (82%)
- **User**: "Why convert? Just build it with React."
- **After**: Vite + React + Tailwind build → 94%
- **Lesson**: Use tools as intended. MCP gives React code → render with React.

## MCP blank page incident (87% was invalid)

- CDN Babel couldn't parse TypeScript → blank white page
- 87% similarity was white-on-white matching → meaningless
- **Lesson**: Always visually inspect render images. Don't trust similarity numbers alone.

## Viewport test: structure's true value is responsive

- **User insight**: "Auto-layout is for responsive. Testing at same viewport won't show difference."
- **User**: "Give 375px design, render at 500px"
- **Result**: good 95% vs bad-structure 63% at 500px (-32%p gap)
- **Before this test**: bad-structure scored HIGHER than good at 375px (98% vs 94%)

## MCP is hardcoded — responsive requires LLM

- **Discovery**: MCP code has `w-[375px]` hardcoded in root AND child elements
- CSS variable `--sds-responsive-device-width` exists but child hardcodes override it
- CSS var change: 91% (no visual difference from 92% original)
- All 375 removed: 95% (actually stretches)
- **User conclusion**: "MCP outputs fixed values. Making it responsive requires LLM post-processing. MCP depends on LLM."

## design-tree root-only fix = responsive

- **Finding**: design-tree HTML internals are all `width: 100%` + flex
- Root `width: 375px` → `width: 100%` = only change needed → 95% at 500px
- **User conclusion**: "design-tree can be responsive without LLM. It distinguishes fixed-width cards from flexible areas."

## Project direction pivot ([#121](https://github.com/let-sunny/canicode/issues/121))

- **Before**: "Can AI implement this design pixel-perfectly?"
- **After**: "Help teams implement Figma designs exactly as designed, with zero unnecessary AI token cost."
- **Key differentiator**: design-tree enables responsive without AI dependency. MCP requires LLM for responsive.
- **Scoring direction**: pixel accuracy + responsive readiness + token cost

## design-tree trade-offs (honest assessment)

**Advantages**: Quality control, responsive without LLM, token efficient, noise-free
**Disadvantages**: REST API dependency (needs FIGMA_TOKEN), transformation logic maintenance, asset placeholders only, limited variant info
**Core trade-off**: Quality control (design-tree) vs Convenience (MCP)

---

# 2026-03-27 (Issue cleanup)

## Closed [#118](https://github.com/let-sunny/canicode/issues/118) — implement already uses design-tree only

- **Issue claimed**: `canicode implement` outputs raw JSON alongside design-tree
- **Reality**: Code review showed implement outputs `design-tree.txt` + `analysis.json` + assets + `PROMPT.md`. No raw fixture JSON.
- **Decision**: Closed as already implemented. No code change needed.

## Closed [#97](https://github.com/let-sunny/canicode/issues/97) — Figma plugin JSON copy feature cancelled

- **Before**: Planned feature to copy analysis JSON from Figma plugin
- **After**: Cancelled
- **Rationale**: Experiment [#117](https://github.com/let-sunny/canicode/issues/117) proved raw JSON (79%) << design-tree (94%). Exporting raw JSON from plugin is counterproductive. Users should use CLI (`canicode implement` or `canicode analyze`) instead.

## Closed [#108](https://github.com/let-sunny/canicode/issues/108), [#117](https://github.com/let-sunny/canicode/issues/117), [#115](https://github.com/let-sunny/canicode/issues/115) — experiments completed

- **#108** (ablation signals): All 4 experiments done. Conclusions absorbed into [#121](https://github.com/let-sunny/canicode/issues/121) (direction).
- **#117** (input comparison): Results in wiki Experiment 03. design-tree wins.
- **#115** (fixture design): Large fixtures completed. Small fixtures unnecessary — pilot showed small-scale results mislead.

## Disabled unnecessary-node and prototype-link-in-design (applied to main)

- **Previous**: Both rules enabled, included in experiment branch only
- **Now**: Both rules fully removed from codebase. `prototype-link-in-design` was later superseded by `missing-prototype` (separate rule with proper interaction detection).
- **unnecessary-node**: False positives on icon SVG wrappers and intentional layout wrappers. Icons and images shouldn't be penalized. Layout wrappers are intentional design choices.
- **prototype-link-in-design**: REST API can't access prototype interaction data (private beta). Rule always penalizes regardless of actual prototype state.
- **Result**: Figma official DS score improved 53% → 59%

## Restored calibration loop docs in SCORING.md

- **Concern**: "Did we remove calibration? Is it no longer valuable?"
- **Answer**: No — calibration loop (`/calibrate-loop`) is still the primary calibration method. Ablation experiments are an additional validation layer. Both documented in SCORING.md.

## MCP limitations documented, not fixed ([#120](https://github.com/let-sunny/canicode/issues/120) → [#123](https://github.com/let-sunny/canicode/issues/123))

- **Decision**: Option D — accept the quality difference, document it
- **Rationale**: MCP path depends on LLM for responsive, CLI/design-tree doesn't. We can't control MCP's behavior, so we document the limitation instead of trying to work around it.

## Figma official DS scoring D grade — no artificial adjustment

- **Discussion**: Figma's own Simple Design System scores 59% (D grade). Should we adjust scoring to make it higher?
- **Decision**: No. D grade is accurate — the design has 61 raw colors (no design tokens), which is genuinely improvable. If the reasons for a low score are valid, the score is correct. Don't adjust scoring to flatter well-known design systems.

## Remove Figma MCP as analysis input (NOT canicode MCP server)

- **Evidence**: MCP `get_metadata` returns 1 node (collapsed `<symbol/>`). CLI returns 291 nodes. Same design: CLI = D (59%), MCP = S (100%). Figma MCP analysis is meaningless.
- **Root cause**: Figma MCP reinterprets data rather than providing raw structure. Instance internals are collapsed.
- **Misunderstanding caught by user**: AI initially proposed removing the entire canicode MCP server. User corrected: "I said stop analyzing Figma MCP data, not stop serving canicode as MCP."
- **Decision**: Remove Figma MCP adapters and analysis path. Keep canicode-mcp server (REST API based).
- **Remove**: `figma-mcp-adapter.ts`, `tailwind-parser.ts`, `design-data-parser.ts` (MCP parts), `designData`/`designContext` params from MCP server, Figma MCP references in docs/skill.
- **Keep**: `src/mcp/server.ts` (canicode MCP server), `canicode-mcp` bin, REST API `input` param.
## Prompt doesn't use component/token info ([#127](https://github.com/let-sunny/canicode/issues/127))

- **Finding**: design-tree provides `[component: ...]` annotations and color values, but PROMPT.md doesn't instruct AI to create reusable structures or CSS variables from them. AI outputs flat HTML with duplicated inline styles.
- **Decision**: Add component/token usage instructions to PROMPT.md FIRST, then validate via [#119](https://github.com/let-sunny/canicode/issues/119) survey whether it actually helped.
- **Sequence**: Improve prompt → run survey → "helped" = keep / "didn't help" = revert.
- **Note**: Component descriptions are missing from most designs, so survey should ask "if descriptions were available, would you have used them?".

## Design-tree variable references: IDs only, not names ([#128](https://github.com/let-sunny/canicode/issues/128))

- **What**: design-tree now outputs `/* var:VariableID:9:11259 */` alongside CSS values for padding, gap, border-radius, colors, fonts
- **Limitation**: Variable names (`--spacing-sm`) require Enterprise-only API (`GET /v1/files/:key/variables/local`). We can only access variable IDs from `boundVariables` on all plans.
- **Decision**: Output IDs for now. Same ID = same token, so AI can still group values into CSS variables. Enterprise name resolution can be added later as opt-in flag.
- **Also added**: overflow: hidden, opacity, min/max width/height, text style names — all from existing Figma data that design-tree was ignoring.

## Figma REST API CAN access hover/interaction data (PR [#136](https://github.com/let-sunny/canicode/pull/136))

- **Previous assumption**: "REST API doesn't expose hover/transition CSS" (stated in [#119](https://github.com/let-sunny/canicode/issues/119) comments)
- **Actual finding**: `interactions` field already exists in node data with `ON_HOVER → CHANGE_TO destinationId`. Fetching destinationId via `getFileNodes` returns the hover variant's complete visual data (fills, strokes, etc.)
- **Verified**: desktop-product-detail has 7 nodes with interaction data, 5 hover destinations resolved successfully
- **Decision**: Added `resolveInteractionDestinations()` to component-resolver, design-tree now outputs `[hover]:` blocks with style diffs
- **Lesson**: "It can't be done" assumptions must be verified with actual API calls. This wasn't a plan/tier issue — nobody had checked.

## Score calibration methodology: Survey → Targeted Ablation ([#130](https://github.com/let-sunny/canicode/issues/130))

- **Before**: Post-implementation survey — ask AI "which of 12 information types helped you?" via self-report (confidence_with/without, counterfactual). Cost ~$5.
- **After**: Targeted ablation — strip each information type from design-tree, re-implement, measure pixel accuracy delta via visual-compare. Cost ~$19.50.

**Why the switch**: Academic research shows LLM self-report is fundamentally unreliable for input contribution assessment. Key findings:

| Bias | Impact on survey | Severity | Source |
|---|---|---|---|
| Self-serving attribution | AI overvalues inputs it actually used, undervalues ignored inputs. GPT-4 prefers own output 87.76% of the time | CRITICAL | [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/html/2404.13076v1) (NeurIPS 2024) |
| Counterfactual reasoning weakness | "What if this info was missing?" questions have 25-40% accuracy drop | HIGH | [On the Eligibility of LLMs for Counterfactual Reasoning](https://arxiv.org/html/2505.11839v1) |
| Post-hoc rationalization | Plausible explanations ≠ actual decision process. Self-explanations don't reliably reflect model internals | HIGH | [Evaluating Reliability of Self-Explanations in LLMs](https://arxiv.org/html/2407.14487) |
| Overconfidence (Dunning-Kruger) | Confidence scores poorly calibrated with actual accuracy. One model: ECE 0.726, accuracy 23.3% | MEDIUM | [The Dunning-Kruger Effect in LLMs](https://arxiv.org/html/2603.09985) |
| Anchoring bias | Initial info disproportionately influences judgment. CoT and reflection do NOT mitigate | MEDIUM | [Anchoring Bias in LLMs: An Experimental Study](https://arxiv.org/html/2412.06593v1) |
| Sycophancy | Agrees with question framing. Root cause: RLHF reward hacking | MEDIUM | [Sycophancy in LLMs: Causes and Mitigations](https://arxiv.org/html/2411.15287v1) |

**Comprehensive survey**: [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) (2024)

**Ablation design**:
- 12 information types × 3 fixtures = 36 implementations + 3 baselines = 39 API calls
- Each type stripped from design-tree text → re-implement → `visual-compare` → ΔV = baseline - stripped
- `coverage` (% of nodes using each info type) computed programmatically, not by AI
- `importance = ΔV × coverage`
- Decision thresholds: ΔV < 1% = remove candidate, 1-5% = suggestion, 5-15% = risk, ≥15% = blocking

**Lesson**: When the measurement subject (AI) is also the measurement instrument (self-report), results are inherently biased. Use objective measurement (ablation + visual-compare) whenever possible.

## Ablation experiment redesign (PR [#147](https://github.com/let-sunny/canicode/pull/147))

- **Before**: 12 strip types, pixel similarity only, single-fixture dry-run showed most types at ΔV ≈ 0%
- **After**: 6 experiment types + 2 condition experiments, multi-metric measurement

**Pruned types (trivially obvious)**: color-values, typography, shadows-effects, overflow-text-behavior — removing raw data obviously breaks pixels. These test "does data exist" not "does AI infer correctly."

**Pruned types (no-op)**: position-stacking, component-descriptions — design-tree doesn't emit these.

**Split**: `design-token-references` → `variable-references` (/* var:... */) + `style-references` (/* text-style:... */). Variables and text styles serve different purposes and should be measured separately.

**Experiment types (6 strip + 2 condition)**:

| # | Type | What it tests | Key metric |
|---|---|---|---|
| 1 | layout-direction-spacing | Can AI infer layout without flex/gap? | pixel, output tokens |
| 2 | size-constraints | Does responsive sizing matter? | pixel (at 1920px viewport) |
| 3 | component-references | Does component hint improve code reuse? | code size, CSS classes, output tokens |
| 4 | node-names-hierarchy | Does meaningful naming help AI? | output tokens, CSS class names |
| 5 | variable-references | Does variable hint improve tokenization? | CSS variable count |
| 6 | style-references | Does text-style hint improve reuse? | CSS class count |
| 7 | size-constraints (condition) | 1200px design → 1920px render | pixel |
| 8 | hover-interaction (condition) | "implement hover" + [hover]: data presence | pixel, code |

**Metrics (all recorded)**: pixel similarity, input/output tokens, HTML size (bytes/lines), CSS class count, CSS variable count

**Key insight from dry-run**: pixel similarity alone is insufficient — component-references showed ΔV=0% but code quality (class reuse, output size) likely differs significantly. Multi-metric measurement is essential.

**Lesson**: Don't test things that are trivially obvious. "Does removing all colors change pixels?" is not a useful experiment. Test whether the *organization/hints* (variables, styles, components, naming) improve AI output quality.

---

# 2026-03-29

## Interaction detection pipeline: naming → state → prototype (PR [#154](https://github.com/let-sunny/canicode/pull/154), [#158](https://github.com/let-sunny/canicode/pull/158), [#162](https://github.com/let-sunny/canicode/pull/162))

Three-stage pipeline designed to maximize interaction state detection reliability.

**Problem**: `missing-interaction-state` matches variant option names against known state patterns. If designers use non-standard names (e.g., "Clicked" instead of "pressed"), the rule fails to detect the state — false negative.

**Solution**: Fix naming first, then detect states, then detect prototypes.

```
1. non-standard-naming (state-name)
   → "Clicked" is non-standard, suggest "pressed"
   ↓ designer fixes
2. missing-interaction-state (hover/active/disabled/focus)
   → now "Pressed" matches correctly
   ↓
3. missing-prototype (button/navigation/tab/overlay/carousel/input/toggle)
   → detect click/drag prototype presence
```

**Standard state names — cross-platform coverage**:

| Name | Source | Reference |
|---|---|---|
| `default` | Common (implicit base state) | — |
| `hover` | CSS `:hover` | [MDN Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes) |
| `active` | CSS `:active` | [MDN :active](https://developer.mozilla.org/en-US/docs/Web/CSS/:active) |
| `focus`, `focused` | CSS `:focus`, UIKit `.focused` | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes), [Apple](https://developer.apple.com/documentation/uikit/uicontrol/state/1618204-focused) |
| `disabled` | CSS `:disabled`, UIKit `.disabled` | [W3C](https://www.w3.org/wiki/CSS/Selectors/pseudo-classes/:disabled), [Apple](https://developer.apple.com/documentation/uikit/uicontrol/state-swift.struct/disabled) |
| `enabled` | CSS `:enabled`, UIKit `.isEnabled` | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes) |
| `pressed` | Material Design 3 | [m3.material.io](https://m3.material.io/foundations/interaction/states) |
| `dragged` | Material Design 3 | [m3.material.io](https://m3.material.io/foundations/interaction/states) |
| `highlighted` | UIKit `.highlighted` | [Apple](https://developer.apple.com/documentation/uikit/uicontrol/state/1618220-highlighted) |
| `selected` | UIKit `.selected`, Material | [Apple](https://developer.apple.com/documentation/uikit/uicontrol/state-swift.struct/selected) |

**Principle**: "Standard" is not platform-specific. We accept web (CSS), Android (Material Design 3), and iOS (UIKit) names equally. Only names outside this set (On, Clicked, Tapped, Inactive, etc.) are flagged as non-standard, with the closest standard name suggested.

**Key design decisions**:
- `missing-interaction-state` and `missing-prototype` are separate rules — variants define visual state, prototypes define behavior. Different concerns.
- StatefulComponent (button/link/tab/input/toggle) vs Overlay/Carousel — different classifications. Stateful components have CSS states; overlays/carousels are behavior triggers.
- Interaction category is the only "should exist but doesn't" detection — all other categories flag "shouldn't exist but does." Bonus scoring under consideration ([#144](https://github.com/let-sunny/canicode/issues/144)).

## Rule condition review — 16 rules finalized (PR [#163](https://github.com/let-sunny/canicode/pull/163))

Reviewed all rules one by one, documenting detection conditions, exemptions, and subTypes. Key changes:

| Rule | Change | Rationale |
|---|---|---|
| `non-layout-container` | Section: removed children check | Section in UI tree is always wrong use, regardless of children |
| `fixed-size-in-auto-layout` | Removed 48px threshold | Content-based (`isVisualOnlyNode`) is more accurate than size-based |
| `missing-size-constraint` | Added wrap/grid subTypes, removed over-generous exemptions | Wrap/grid contexts NEED size constraints (ablation: ΔV +46%). Removed: 200px, sibling-FILL, TEXT, grid, wrap exemptions |
| `missing-component` | minRepetitions 3→2 | 2 identical frames should already be a component |
| `detached-instance` | `includes()` → word boundary regex, exact case | "Card" shouldn't match "Discard". Case mismatches handled by naming rules |
| `raw-value` | opacity 1.0 no longer flagged | 100% opacity is default, not a raw value problem |
| `irregular-spacing` | gridBase 4→2 | Design systems vary widely — 2px base is more universal |
| `default-name` + `non-semantic-name` | Merged into `non-semantic-name` | Same core issue: "name has no semantic meaning" |

Full rule reference: [Rule Reference](Rule-Reference)

## Unify report UI — single source template functions ([#164](https://github.com/let-sunny/canicode/issues/164))

**Problem**: Report UI was implemented 3 times independently:

| Target | File | Lines | Method |
|---|---|---|---|
| CLI HTML report | `src/core/report-html/index.ts` | 369 | TypeScript string concat |
| Web app | `app/web/src/index.html` | 447 | Inline JS + HTML |
| Figma plugin | `app/figma-plugin/src/ui.template.html` | 383 | Inline JS + HTML |

Same components (gauge, issue list, category sections, Figma comment button) duplicated across all three. Any UI change required updating 3 files — easy to miss, causing inconsistencies. `app/shared/` only shared utilities (gauge SVG, escape HTML), not rendering logic.

**Inspiration**: [let-sunny/tetris-party](https://github.com/let-sunny/tetris-party) — `src/components/` is the single source, widget imports and uses it. Same pattern applied here.

**Solution**: Extract rendering into pure template functions in `src/core/report-html/render.ts`:

```
src/core/report-html/render.ts    ← Single source (template functions)
  renderReportBody(data): string  ← Main render
  renderCategory(): string
  renderIssueRow(): string
  renderSummaryDot(): string
  ...

src/core/report-html/index.ts     ← CLI: wraps with <html> shell
src/browser.ts                    ← Exports as CanICode.renderReportBody()

app/web/src/index.html            ← CanICode.renderReportBody(data) → innerHTML
app/figma-plugin/src/             ← CanICode.renderReportBody(data) → innerHTML
```

**Data flow** — each target only differs in how data is acquired:

```
[CLI]     analyzeFile() → scores → renderReportBody(data) → HTML file
[Web]     Figma API fetch → scores → renderReportBody(data) → innerHTML
[Plugin]  Figma Plugin API → scores → renderReportBody(data) → innerHTML
```

**Benefits**:
- UI changes in one place only — guaranteed consistency across all targets
- Testing one function covers all targets — if template function produces correct HTML, all consumers are correct
- #155 (message/suggestion/guide) becomes 1/3 the work — change template once instead of 3 times
- `app/shared/` shim files can be removed — rendering goes through `CanICode.*` globals directly

**Approach**: Pure template functions (not React/Web Components). Returns HTML strings. Matches existing codebase pattern, zero new dependencies. All targets already consume HTML strings.

## Interaction scoring: bonus → penalty confirmed, missing-prototype disabled (#170)

- **Original idea**: Interaction category should use bonus (additive) scoring — designs with rich interactions get >100% to offset structural weaknesses (e.g., landing pages with weak structure but rich interactions).
- **After discussion**: Both `missing-interaction-state` and `missing-prototype` detect "should exist but doesn't" — these are design flaws, not opportunities for bonus. Penalty (deduction) is correct.
- **missing-prototype disabled**: `interactionDestinations` data is missing from all fixtures (#139 rebuild pending). Without data, the rule always fires → every interactive component gets penalized unfairly.
- **Blocked**: Re-enable after fixture rebuild (#139) provides real interaction data for validation.
- **Lesson**: Don't change scoring mechanics when the underlying data isn't available to validate the change.

## Extract deterministic logic from orchestrator prompts into CLI (#144, #145)

**Context**: During #144 calibration pipeline work, we noticed the orchestrator (LLM) was performing evidence gathering for Critic, early-stop checks, and stoppingReason decisions inline — all purely deterministic. Review feedback: "These don't need LLM judgment."

**Before**: Orchestrator reads files → extracts data → evaluates conditions → writes files, all via prompt instructions
**After**: Deterministic tasks as CLI commands; LLM only runs CLI commands + spawns agents

**Scope**:

| Pipeline | CLI Command | Before (LLM) | After (code) |
|---|---|---|---|
| calibrate-loop | `calibrate-gather-evidence` | Read 3 files, extract Critic data | Precise JSON extraction + filtering |
| calibrate-loop | `calibrate-finalize-debate` | Evaluate early-stop conditions + decide stoppingReason | Same input → always same output |
| calibrate-loop | `calibrate-enrich-evidence` | Write Critic pro/con back to evidence | Fixture-scoped matching guaranteed |
| add-rule | `discovery-filter-evidence` | Filter discovery evidence by category | Keyword matching (substring + word-level) |
| add-rule | `rule-apply-decision` | KEEP/ADJUST/DROP branching | Deterministic JSON → action mapping |

**Principles**:
- Conditional branching LLM can misjudge → code (same input = same result, always)
- File I/O + data transformation → code (precise filtering/matching guaranteed)
- Judgment, reasoning, code generation → keep in LLM (Converter, Gap Analyzer, Critic, Arbitrator)

**Internal CLI convention**: `console.log` + exit 0 (subagents parse stdout). `console.error` + exit 1 for user-facing CLI only.

**Model selection**: Upgraded Critic/Arbitrator from Sonnet to Opus. These are the most judgment-critical steps in the pipeline — reasoning quality matters most here.

**Lesson**: When an orchestrator prompt grows long, ask "what here can be code?" first. Any conditional branching in a prompt carries the risk of LLM misevaluating the condition.

## Opus vs Sonnet for design-to-code implementation

- **Finding**: Subagent dry-run (Opus) produces near pixel-perfect HTML. API script (Sonnet) produces noticeably lower quality — layout misalignment, incorrect sizing.
- **Same prompt, same design-tree** — only the model differs.
- **Decision**: Keep Sonnet for ablation experiments despite lower quality. Cost difference is ~5x. Ablation measures *relative* ΔV between conditions, so absolute quality matters less. As long as the same model is used for baseline and stripped, the delta is valid.

## Subagent vs API: when to use which ([#182](https://github.com/let-sunny/canicode/issues/182))

**Discovery**: Claude Code subagents report `total_tokens`, `tool_uses`, `duration_ms` in usage metadata. No need to use the API directly for token measurement in calibration.

**Subagent limitations (verified)**:
- No `temperature` parameter — unsupported in Agent tool, frontmatter, and Agent SDK ([Agent SDK #464](https://github.com/anthropics/claude-agent-sdk-python/issues/464))
- Non-deterministic output — same input can produce different results each run
- Model cost — Opus-tier (~5x vs Sonnet)

**Decision: separate by use case**

| Use case | Method | Reason |
|----------|--------|--------|
| **Calibration Converter** | Subagent | Single run, token measurement available, judgment needed (Opus) |
| **Ablation experiments** | Direct API call | temperature=0 reproducibility, 39+ batch runs, Sonnet for cost |
| **Critic/Arbitrator** | Subagent | Judgment quality is top priority, deterministic output not needed |
| **Evidence collection/filtering** | CLI code | Must be deterministic, no LLM needed |

**Metrics recorded in calibration conversion.json**:
- `similarity`, `responsiveDelta` — pixel accuracy + responsive verification
- `htmlBytes`, `cssClassCount`, `cssVariableCount` — code quality/complexity
- `converterTokens`, `converterToolUses`, `converterDurationMs` — AI cost (measured directly from subagent usage)

## Calibration Night Phase 1 — 10/24 fixtures (2026-03-30)

First full calibration run. First score validation after 16-rule / 6-category restructuring.

**Results**: 10 fixtures completed, rule-config.ts changes: **0**. All proposals rejected by Critic.

| Metric | Desktop (8) | Mobile (2) |
|--------|-------------|------------|
| Original similarity | 91-97% (avg 95%) | 84-93% |
| Responsive delta | -1%p ~ 44%p | 45-50%p |
| AI inference success rate | 3/8 (38%) | 0/2 (0%) |

**Responsive inference patterns**:
- Success: AI spontaneously applied `width:100%; min-width:1200px` pattern (home-page, landing-page, pricing)
- Failure: AI used design-tree's `width: 1200px` literally (about, ai-chat, article, contact-us)
- Mobile: 375→768px requires layout transformation (1-col→2-col), inference not feasible

**Why 0 score changes**:
1. First calibration — only 1-2 evidence cases per rule (Rule 1 threshold not met)
2. Proposals including severity changes require high confidence (Rule 3)
3. Responsive-critical rules: contradictory evidence (mixed success/failure)
4. Converter rated nearly all rules as LOW impact → weak underscored justification

**Design issue discovered**: Critic's contradictory evidence handling is overly conservative. "Contradiction = reject" should instead compute expected difficulty from success/failure ratio. E.g., 3/8 success → ~60% probability of responsive failure → difficulty "moderate-hard" range.

**Hover experiment reconfirmed**: Ablation results show AI generates zero :hover CSS rules without hover data (3 fixtures, 0 hover CSS rules). No hover comparison needed in calibration.

## Remove CATEGORY_WEIGHT, keep original scores (PR [#201](https://github.com/let-sunny/canicode/pull/201), [#196](https://github.com/let-sunny/canicode/issues/196))

**Before**: Two-layer weighting — per-rule `score` + per-category `CATEGORY_WEIGHT` (pixel-critical ×2.5, responsive-critical ×3.0, code-quality ×1.0, token-management ×1.0, interaction ×0.5, minor ×0.3). Overall = weighted average.

**After**: `CATEGORY_WEIGHT` removed. Scores remain at original values (-10 scale). Overall = simple average.

**First attempt**: Bake weights into scores (score = base × weight, e.g. -10 → -25). But the density formula was designed for -10 scale, causing overflow — category scores exceeded 100%. Would require full density/scoring redesign.

**Final decision**: Remove CATEGORY_WEIGHT entirely instead of baking into scores. Scores keep their ablation-validated values. Categories serve as report grouping tags only.

**Rationale**: CATEGORY_WEIGHT aimed to express category importance differences, but scores already reflect importance via ablation deltas. Double-weighting also made `DIFFICULTY_SCORE_RANGES` validation impossible (raw vs effective score mismatch, 42% match rate).

## Penalty-only → future bonus scoring ([#200](https://github.com/let-sunny/canicode/issues/200), [#202](https://github.com/let-sunny/canicode/issues/202))

**Finding**: AI implementation interview revealed signals that significantly reduce AI token consumption (explicit textAutoResize, applied text styles, intent-named hidden nodes). However, these cannot be penalty rules — Figma responses alone cannot distinguish intentional omission from oversight. False positive risk is too high.

**Decision**: Accumulate these signals as **bonus (additive) scoring** candidates. Currently maintained as backlog ([#202](https://github.com/let-sunny/canicode/issues/202)). Will implement bonus scoring when enough candidates accumulate and meaningful differentiation is possible.

**Principles**:
- Penalty: "this makes implementation harder" — design flaw detection
- Bonus: "this makes implementation easier" — design quality reward
- Signals already covered by penalties (e.g., Variable binding → `raw-value` rule) are excluded from bonus to prevent double-counting

## Rename category "minor" → "semantic" ([#200](https://github.com/let-sunny/canicode/issues/200))

**Before**: `non-semantic-name`, `non-standard-naming`, `inconsistent-naming-convention` grouped under "minor" category.

**Problem**: `non-semantic-name` severity was elevated from `suggestion` → `risk` and score from -1 → -4 per interview findings. Category name "minor" implies low importance, contradicting the elevated severity.

**Decision**: Rename "minor" → "semantic". All 3 rules are naming/semantics-related, so "semantic" accurately describes the category content. Also allows future expansion with other semantic-related rules.

---

# 2026-04-09

## Round-trip pivot: diagnosis + gotcha elicitation ([#241](https://github.com/let-sunny/canicode/issues/241))

**Trigger**: Figma × Anthropic livestream ([From Claude Code to Figma — and Back Again](https://fig-events.figma.com/claude-to-figma/), 2026-04) revealed round-trip workflows waste tokens when design quality is low — AI generates bad code, user adds gotchas, regenerates, repeats.

### Core value

**Run analysis before code generation to prevent token waste.** canicode's role in the round-trip is exactly two things: (1) diagnose where design info is lacking, (2) help users write gotchas for those points via guided survey.

### canicode vs gotchas — different layers

Gotchas are general implementation know-how Skills accumulated by humans ("use touch target ≥44px on mobile"). canicode rules detect structural issues in a specific design ("this frame has no auto-layout"). **Different layers.**

```
Figma MCP Skills:
├── figma-use           (foundation — "how to operate Figma")
├── gotchas             (implementation know-how — human-accumulated)
├── custom skills       (team-level)
└── canicode            (design diagnosis + gotcha elicitation)
```

### Key insight: analysis score = gotcha burden predictor

```
S-grade → near-zero gotchas needed → AI implements directly
D-grade → many gotchas needed → humans must write them all manually
```

canicode does NOT auto-generate gotchas. It **finds where gotchas are needed** and **helps users write them** through a survey derived from analysis results. Gotchas are saved as Figma MCP skill files (`.claude/skills/canicode-gotchas/SKILL.md`).

### What canicode does NOT do in the round-trip

- Does not orchestrate the round-trip loop
- Does not verify code output (user looks at it themselves)
- Does not iterate on code generation
- visual-compare remains internal (calibration) only

### What doesn't change

- Core goal ("implement exactly as designed, zero unnecessary token cost") — still valid
- `analyze` engine, rules, scoring logic — all unchanged
- Existing channels (report, web, plugin) — work as-is, no breaking changes

### Open design question

Figma MCP skills are not guaranteed to auto-load. The agent routes based on `description` field matching. How to ensure gotcha skill is read during code generation needs prototyping.

**Sub-issues**: #236 (gotcha survey + skill storage), #238 (Figma annotation), #239 (design-tree research), #240 (code→Figma research), #242 (CLI reorganization)

---

## Automated development pipeline via harness (#247)

**Date**: 2026-04-16
**Status**: Planned
**Trigger**: Calibration pipeline (#245) proved the pattern — CLI for deterministic steps, `claude -p` for judgment steps, `index.json` for state tracking. Apply the same pattern to automate feature development itself.

### Decision

Create `scripts/develop.ts` that takes a GitHub issue number and runs: Plan (task decomposition) → Implement → Test → Review → Fix → Verify → PR creation. Same harness pattern as `scripts/calibrate.ts`.

### Why

- Calibration pipeline (#245) validated the explicit orchestration pattern: each step is an independent `claude -p` session with fresh context, deterministic CLI for quality gates, `index.json` for resume
- Feature development follows the same structure: judgment steps (design, implementation, review) + deterministic steps (lint, test, build, git)
- The round-trip epic (#241) has multiple sub-issues (#236, #238, #242) that can serve as first customers for this pipeline

### Key difference from calibration

Calibration has a **fixed pipeline** (14 steps, same every time). Development has **variable steps** — the first `claude -p` (Plan) decomposes the issue into tasks, and the pipeline adapts. This makes the Plan step's judgment quality critical.

### Open questions

- How to pass sufficient context between independent `claude -p` sessions (CLAUDE.md + issue + previous step results)
- Max retry count for Test → Fix loops
- Whether to support multi-issue sequencing (like `calibrate-night` runs multiple fixtures)
