Release notes for canicode v0.10.3 (2026-04-20).

# Summary

Patch release — bundles four follow-ups from the v0.10.2 onboarding regression test ([#332](https://github.com/let-sunny/canicode/issues/332) / [#342](https://github.com/let-sunny/canicode/issues/342)) plus copy alignment with the post-roundtrip identity. No breaking changes; existing roundtrip files remain compatible.

| Area | PR | Change |
|---|---|---|
| Rule | [#358](https://github.com/let-sunny/canicode/pull/358) | `missing-interaction-state` no longer fires on nested INSTANCE children whose master was not fetched into `componentDefinitions` ([#354](https://github.com/let-sunny/canicode/issues/354)). |
| Survey | [#360](https://github.com/let-sunny/canicode/pull/360) | N instance-child questions sharing `(sourceComponentId, sourceNodeId, ruleId)` collapse into one question with `replicas` / `replicaNodeIds` ([#356](https://github.com/let-sunny/canicode/issues/356)). |
| Roundtrip apply | [#359](https://github.com/let-sunny/canicode/pull/359) | Annotation labelMarkdown drops `**[canicode] <ruleId>**` prefix → italic `— *<ruleId>*` footer; `canicode:auto-fix` category renamed to `canicode:flag`; Step 5 / Stop / post-handoff messages lead with the issues-delta block, grade as a footnote ([#352](https://github.com/let-sunny/canicode/issues/352), [#353](https://github.com/let-sunny/canicode/issues/353), [#355](https://github.com/let-sunny/canicode/issues/355)). |
| Roundtrip apply | [#361](https://github.com/let-sunny/canicode/pull/361) | Pre-flight `probeDefinitionWritability` runs before the Definition write picker; when every candidate source is remote / unresolved, the opt-in branch is dropped from the picker entirely ([#357](https://github.com/let-sunny/canicode/issues/357)). |
| Copy | [#362](https://github.com/let-sunny/canicode/pull/362) | `package.json` description switched from "Score your Figma designs" to "Lint Figma designs for AI code-gen and roundtrip the answers back into the file". README Step 4 reframed: re-analyze checks gotchas were addressed; grade movement is a side-effect. GitHub repo description updated separately. |

# Highlights

## Pre-flight writability probe ([#361](https://github.com/let-sunny/canicode/pull/361))

The Definition-write picker now runs `CanICodeRoundtrip.probeDefinitionWritability(questions)` in a small `use_figma` batch BEFORE the user sees the choice. The probe walks every distinct `sourceChildId` once and classifies it using the same detection as the runtime fallback (Experiment 10 `mainComponent.remote === true`, Experiment 11 `mainComponent === null`). Two new picker branches:

- **`allUnwritable === true`** — every candidate is in an external library (or unresolved). Opting in would be structurally a no-op (every write would throw "Cannot write to internal and read-only node" and fall through to scene annotation regardless). The picker drops the opt-in option and offers only "annotate / cancel".
- **`partiallyUnwritable === true`** — some sources are local, some remote. The picker surfaces the split count and the remote source names so the user knows what propagates and what falls through.

Removes the "I opted in, why did I get annotations?" wasted-decision moment that [#342](https://github.com/let-sunny/canicode/issues/342) surfaced live on Simple Design System (Community).

## Source-component dedupe ([#360](https://github.com/let-sunny/canicode/pull/360))

When N instance-child questions share the same `(sourceComponentId, sourceNodeId, ruleId)` tuple, they collapse into a single question. Example: 7 FILL children of `Platform=Desktop` all needing the same max-width was 7 separate questions pre-#356 — now it's 1 question that names the source component, with `replicas: 7` and `replicaNodeIds` carrying the other 6 instance scene node ids. The apply step iterates the merged set so every replica still gets the answer.

The user-facing question text rebuilds the `{nodeName}` placeholder with the source component name instead of the first instance's name (falls back to the first instance name when the source component is unresolved).

## `canicode:flag` rename + footer-only ruleId ([#359](https://github.com/let-sunny/canicode/pull/359))

Two cosmetic-but-load-bearing changes for Figma annotations:

- The annotation `categoryId` `canicode:auto-fix` reads as "canicode auto-fixed something", but the category actually means "canicode flagged something it could not fix" (rules in the `annotation` strategy bucket have no auto-fix path). Renamed to `canicode:flag`. Pre-rename files keep their `canicode:auto-fix` category — `ensureCanicodeCategories` exposes its id as `legacyAutoFix` so Step 5 cleanup still sweeps old annotations.
- The `labelMarkdown` body no longer leads with `**[canicode] <ruleId>**`. The category badge above the annotation already brands it; the prefix duplicated the brand and stole 14 characters of body real estate. The body now leads with the recommendation directly and ends with an italic `— *<ruleId>*` footer. The footer survives prose edits as a stable upsert dedup marker AND a grep target for tooling. Pre-#353 entries with the old prefix are still detected on rerun and replaced in place.

## Issues-delta wrap-up ([#352](https://github.com/let-sunny/canicode/issues/352))

The Step 5 / Stop / post-handoff close messages now lead with the issues-delta block — `✅ X / 📝 Y / 🌐 Z / ⏭️ W / V remaining` — and demote grade movement to a footnote line. Under [ADR-012](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in)'s annotate-by-default, score movement understates the value the roundtrip delivered: the annotations themselves are the carry into code-gen.

## `missing-interaction-state` probe gate ([#358](https://github.com/let-sunny/canicode/pull/358))

The rule used to fire on any INSTANCE whose master had no `state` variant axis visible. But for nested INSTANCE children the Figma REST API does not consistently mirror `componentPropertyDefinitions` onto the child, and `context.file.componentDefinitions` only carries masters the loader actually fetched (external-library masters stay null even after extra passes). When BOTH paths are empty the rule was asserting a missing variant from the absence of evidence — false positive.

`canDetermineVariants(node, context)` now returns `false` for INSTANCE nodes with no own propDefs and no master in `componentDefinitions`; the verdict is treated as unknown and the rule skips. COMPONENT nodes are special-cased — a COMPONENT IS the master, so absence of propDefs on a COMPONENT is itself meaningful evidence (designer never added variants).

# Closed without action

- **[#336](https://github.com/let-sunny/canicode/issues/336)** (telemetry PostHog wiring) — closed. The pickup conditions ("ADR-012 default re-evaluation", "annotate-by-default complaints") are structurally invalidated by [#357](https://github.com/let-sunny/canicode/issues/357)'s picker, which asks the user every batch instead of relying on a silent default. The metric `ROUNDTRIP_DEFINITION_WRITE_SKIPPED` would have collapsed default-off + user-off + probe-pruned into one count, which is no longer a meaningful aggregate. Future picker UX measurement (probe-branch distribution, picker selection rate, opt-in fallback rate) can ship as a different metric in a different issue.

# Deferred

- **[#333](https://github.com/let-sunny/canicode/issues/333)** (pre-launch smoke checklist) — requires manual live-Figma verification across 5 channels (CLI · MCP · Skills · Web · Plugin). Not autonomous — sits in 0.10.4+ until walkthrough capacity is available.

# Verification

- 884/884 vitest tests pass on `release/0.10.3` (54 files, 0 lint errors)
- GitHub Actions release workflow [run 24635784289](https://github.com/let-sunny/canicode/actions/runs/24635784289) — SUCCESS
- npm: `latest: 0.10.3`
- Live regression on Simple Design System (Community) — pending follow-up

# Methodology note — Dual-agent UAT continues

Both v0.10.1 and v0.10.2 were validated via the dual-agent onboarding execution methodology established in [Experiment 09](Experiment-09-onboarding-execution-2026-04-19) — a fresh Claude Code session role-plays a brand-new user from a realistic first-message; the host session moderates and captures friction. The four PRs in this release came directly from the v0.10.2 walkthrough. Same methodology will run again on v0.10.3 to test that the new picker, dedupe, and label changes hold up live before any further release.
