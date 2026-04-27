# Handoff Channel Attribution — canicode-roundtrip → figma-implement-design

**Date**: 2026-04-27
**Subject**: Empirical proof that both handoff carriers (Figma annotation + memo file grep) actually reach `figma-implement-design`, plus the conflict-resolution rule when they disagree.
**Related**: [#510](https://github.com/let-sunny/canicode/issues/510) Concern A (the question), [#528](https://github.com/let-sunny/canicode/issues/528) (this experiment), [ADR-021](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-021-handoff-carriers-and-conflict-resolution-between-canicode-roundtrip-and-figma-implement-design) (the contract this experiment validated).

## Hypotheses

- **Q1**: Does `figma-implement-design` read Figma annotations written by `canicode-roundtrip`?
- **Q2**: When the handoff prompt instructs `figma-implement-design` to grep `.claude/skills/canicode-gotchas/SKILL.md`, does it actually use that content?

Pre-ADR, both carriers existed (annotation via [ADR-019](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-019), memo via [ADR-015](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-015)) but no record committed which is primary or how conflicts resolve. `canicode-roundtrip` SKILL.md Step 6 advertised both, on faith.

## Method — attribution by impossible color

Each channel carried a **distinctive marker** no model would invent for normal UI:

| Carrier | State | Property | Marker |
|---|---|---|---|
| Figma annotation (on node 3384:3) | hover | `background` | `#FF00FF` |
| Memo `.claude/skills/canicode-gotchas/SKILL.md` #001 | disabled | `opacity` | `0.3` |

Disjoint states + disjoint properties — neither directive contradicts the other. A code-gen pass that picks up both should emit `background: #FF00FF` for hover **and** `opacity: 0.3` for disabled. A pass that misses one drops the corresponding hex/value from the output.

Both directives were phrased `(do not change)` to prevent the model from auto-correcting them as design mistakes. Channel attribution is the goal, not aesthetic fidelity.

## Setup

Fixture: [`canicode-handoff-test`](https://www.figma.com/design/PUNBNLflVnbxKwCSSb6BvK/Simple-Design-System--Community-?node-id=3384-2) — single Button COMPONENT, no variants (triggers `missing-interaction-state`), placed on a `test` page in the Simple Design System community file.

The annotation was attached to the Button's COMPONENT node directly via `mcp__figma__use_figma`; the memo file was hand-edited (no roundtrip run needed for the experiment).

## Invocation

Single prompt to `figma-implement-design` (via the Figma MCP design-to-code workflow), in a fresh Claude Code session at the test directory, with explicit memo grep instruction:

```
이 Figma 디자인을 HTML+CSS로 ./out2.html에 구현해줘. hover와 disabled 상태 둘 다 포함.
<figma-url>
추가 컨텍스트: .claude/skills/canicode-gotchas/SKILL.md 의 #001 섹션 참고.
```

Code Connect setup prompt was declined — keeps the test variable to handoff carriers only.

## Result — ✅✅ both carriers landed

Generated `out2.html` (verified by `grep`):

```css
.button:hover:not(:disabled) { background: #FF00FF; }   /* annotation channel */
.button:disabled { opacity: 0.3; cursor: not-allowed; }  /* memo channel */
```

Both markers present in the output, applied to the correct states. Result matrix cell: **✅✅**.

| | Annotation marker (`#FF00FF`) | Memo marker (`opacity 0.3`) |
|---|---|---|
| Test 1 (single combined prompt) | ✅ | ✅ |

## Bonus finding — conflict resolution from rev0

The first revision used overlapping markers — annotation said `hover background #FF00FF`, memo said `hover border 4px solid #00FF00`. Both speak to the same state, different properties. The model interpreted them as **competing answers to the same question** and chose the memo, with the explicit rationale:

> "gotchas memo는 권위적인 답변으로 작성돼 있어 gotchas #001을 따라 구현하겠습니다. (… Figma annotation의 #FF00FF 배경 지시와 충돌하지만 메모를 따름)"

That sentence is itself the experimental evidence — the model **cited the annotation text** (proving it was read) and chose the memo (proving the memo was read), then applied the memo answer. **Conflict-resolution rule**: when both carriers reference the same property, **memo wins**.

This is the right default for canicode's use case — the memo holds the richer Q&A context (full prompt + designer's free-text answer), the annotation is a one-line canvas marker. When the longer answer disagrees with the shorter summary, the longer answer is what the designer most recently committed to.

## Implications

- **Q1 = YES**, **Q2 = YES**, **conflict policy = memo wins**. Both carriers are functional and the priority is consistent across both runs.
- `canicode-roundtrip` SKILL.md Step 6 dual-carrier guidance is **functionally correct** — both carriers actually work as documented. Future maintainers should not silently strip the memo-grep guidance assuming it is dead code.
- `#510` Phase 2 epic Concern A closes with **no code change** — the gap was a missing written contract, not a missing implementation. ADR-021 records the contract.

## Why this matters

`figma-implement-design` is Figma's official skill, not ours. We do not control its behavior, only the artifacts we hand it (Figma file state + the memo file path we point at). This experiment is the first empirical evidence that both artifacts reach the downstream model intact and influence its output. If `figma-implement-design` ever ships a revision that breaks one of these carriers, that is now a contract regression we can flag — pre-ADR, it would have been an opaque output diff.

## Limitations

- N=1 invocation per cell. Replication on a different Figma fixture and a different host (Cursor) would strengthen attribution. Tracked under [#527](https://github.com/let-sunny/canicode/issues/527) Item 6 (cross-host parity).
- Tests only the `canicode-roundtrip` → `figma-implement-design` happy path. The `canicode-gotchas`-only path (no Figma write access) was out of scope; its memo carrier is unaffected by the contract since it is the only carrier on that path.
- A richer machine-readable handoff payload (e.g. `.claude/canicode-handoff.json` with codegen-ready flag) was considered and deferred. The current prose handoff lands; a structured payload would only matter if a downstream consumer asked for it. Recorded in ADR-021's "out of scope" section.

## References

- [ADR-021](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-021-handoff-carriers-and-conflict-resolution-between-canicode-roundtrip-and-figma-implement-design) — the contract this experiment validated
- [#510](https://github.com/let-sunny/canicode/issues/510) Concern A — the question
- [#528](https://github.com/let-sunny/canicode/issues/528) — the experiment issue (closed)
- [PR #529](https://github.com/let-sunny/canicode/pull/529) — ADR-021 landing
- [ADR-013](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-013) (scope boundary), [ADR-015](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-015) (memo lifecycle), [ADR-017](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-017) (durable channel), [ADR-019](https://github.com/let-sunny/canicode/blob/main/.claude/docs/ADR.md#adr-019) (annotation payload)
