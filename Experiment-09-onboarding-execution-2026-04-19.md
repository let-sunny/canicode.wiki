# Onboarding Execution Test — canicode v0.10.0

**Date**: 2026-04-19
**Subject**: First-run experience on freshly-published `canicode@0.10.0`
**Related**: [#332](https://github.com/let-sunny/canicode/issues/332), follow-ups [#338](https://github.com/let-sunny/canicode/issues/338) [#339](https://github.com/let-sunny/canicode/issues/339) [#340](https://github.com/let-sunny/canicode/issues/340) [#341](https://github.com/let-sunny/canicode/issues/341)

## Methodology — Dual-agent observation

Two Claude Code sessions ran in parallel on different working directories:

- **Subject**: a fresh session in an empty directory with no prior canicode context, given the realistic first-message *"동료가 https://github.com/let-sunny/canicode 이거 써보라고 줬어. 이걸로 figma 디자인을 코드로 만들고 싶은데 어떻게 시작해?"*
- **Moderator**: the host session, observing every tool call, file write, and skill invocation the subject made

Why this beats a single-session walkthrough:
- The subject cannot accidentally pull on prior knowledge — its context starts empty.
- The moderator captures friction in real time without contaminating the subject's behavior.
- Steps the subject "rescues" with AI-only moves (e.g. auto-prepending `npx`) are visible as friction a human user would actually hit.

Limitations:
- N=1 subject. Replication with different first-messages would strengthen attribution.
- AI subjects are more tolerant of cryptic errors than humans — observed failure rates are a lower bound on human friction.

## Walkthrough

| Row | Step | Result |
|---|---|---|
| 1 | README first impression | OK — README links to Setup |
| 2 | `canicode init --token figd_xxx` from README | **Friction (#338)** — `command not found` (no `npx` prefix in README example) |
| 3 | Subject auto-recovered with `npx -y canicode init` | OK (AI-only recovery; human would stall) |
| 4 | Figma MCP just-in-time `claude mcp add ...` | **Friction (#339)** — `.mcp.json` written but tools not loaded until Claude Code restart; no precheck in roundtrip skill |
| 5 | `/canicode-roundtrip` discovery | OK |
| 6 | Gotcha survey question format | OK — one-at-a-time, Instance note + severity + ruleId + node + body + Hint + Example all rendered |
| 7 | Apply summary | OK — rename + naming auto-fix + 📝 annotations on instance-child `maxWidth` blocks; no 🌐 (definition write OFF per ADR-012) |
| 8 | `canicode-roundtrip` Step 3 saves answers | **Friction (#340)** — overwrites `.claude/skills/canicode-gotchas/SKILL.md`. Live repro: subsequent `/canicode-gotchas` invocation found stale design-specific answers as the "skill" content and surfaced a 3-option recovery menu |
| 9 | Step 5 grade-comparison message | **Friction (#341)** — "Design improved from C to C" reads as failure; annotations don't move the score but ARE the value under ADR-012 |
| 10 | Handoff to `figma-implement-design` | OK — Step 6 of `canicode-roundtrip/SKILL.md` cleanly hands off; figma-implement-design wizard produced `index.html` with SDS tokens inline |

## Findings (4 issues, 0.10.1 milestone)

### #338 — README CLI line missing `npx`

The README's setup line `canicode init --token figd_xxx` exits 127 on a fresh shell. `npm i -g canicode` is also not mentioned. The AI subject prepended `npx -y` automatically; a human user does not. **Fix**: README should show `npx canicode init --token figd_xxx` as the canonical form, matching this Setup page and the actual ADR-014 install path. (Shipped in PR [#343](https://github.com/let-sunny/canicode/pull/343).)

### #339 — Figma MCP needs Claude Code restart after `claude mcp add`

`claude mcp add ... figma ...` writes to `.mcp.json` but `mcp__figma__*` tools are NOT in the loaded toolset until the Claude Code session restarts. The `canicode-roundtrip` skill has no Step 0 precheck, so users invest analyze (one Figma API call) + the full ~5–15 min gotcha survey before Step 4 fails with *"use_figma not loaded"*. **Fix**: roundtrip SKILL.md needs a Step 0 — verify `mcp__figma__use_figma` is callable, and if not, instruct restart before any user-facing work.

### #340 — `canicode-roundtrip` overwrites the gotchas skill

Step 3 of the roundtrip writes gotcha answers to `.claude/skills/canicode-gotchas/SKILL.md`, replacing the source workflow that `canicode init` had installed. Subsequent `/canicode-gotchas` invocations load stale design-specific answers as the "skill" content. Multi-design history is not supported; recovery requires re-running `canicode init`. Live repro confirmed — the existence of a 3-option recovery menu (new survey / edit answers / restore template) IS the friction. **Proposed fix**: ADR-style append. Workflow stays at the top of the file; per-design answer sections accumulate as numbered sections below. Cross-cuts [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) — the init install path is now also a recovery path.

### #341 — Grade-comparison message reads as failure under ADR-012

Step 5's "Design improved from C to C" message no longer reflects the value the roundtrip delivers. Under [ADR-012](Decision-Log#adr-012-safer-write-default--annotate-by-default-definition-write-opt-in-295) the default is annotate-only; annotations don't move the rule-engine score but they ARE the value (gotcha answers captured as design-embedded context for code-gen). **Fix**: replace grade-only message with an issues-delta breakdown — `X resolved / Y annotated / Z remaining` — so annotation counts are visible.

## Positive findings (no action needed)

- Row 5 — `/canicode-roundtrip` was discovered without prompting
- Row 6 — gotcha question format with all metadata fields rendered cleanly
- Row 7 — apply summary correctly used 📝 annotations on instance-child `maxWidth` blocks; no 🌐 emitted (definition write OFF, ADR-012 default)
- Row 10 — handoff to `figma-implement-design` worked end-to-end (per ADR-013, code-gen scope boundary)

## Next steps

1. Land #338–#341 fixes for the 0.10.1 milestone (#338 already shipped via PR [#343](https://github.com/let-sunny/canicode/pull/343))
2. Re-run this dual-agent test against 0.10.1 — same first-message, same fresh-directory setup, with the moderator checking each row goes green ([#342](https://github.com/let-sunny/canicode/issues/342) tracks the regression pass)
3. If the methodology holds up, codify it as a release-gate for every minor/major version
