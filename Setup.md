How to install canicode and register the bundled Claude Code skills so the analyze → gotcha → roundtrip flow works end-to-end.

# Install

```bash
npx canicode init --token figd_xxx
```

This single command does two things:

1. Persists the Figma MCP token (`figd_xxx`) so `mcp__figma__*` calls work without re-prompting.
2. Copies the three bundled Claude Code skills into your `.claude/skills/` directory so Claude Code auto-discovers them.

That's it — no `cp -r`, no postinstall hook, no marketplace lookup. See [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) for the reasoning.

# What gets installed

| Skill | Purpose | Files |
|---|---|---|
| `canicode-roundtrip` | Orchestration: analyze → gotcha survey → apply answers back to Figma → re-analyze | `SKILL.md` + `helpers.js` |
| `canicode-gotchas` | Standalone gotcha survey for a Figma node | `SKILL.md` |
| `canicode` | Lightweight CLI wrapper skill (`/canicode <figma-url>`) | `SKILL.md` |

`canicode-roundtrip` ships both `SKILL.md` (the skill definition Claude Code reads) and `helpers.js` (the bundled Plugin-API helpers — see [ADR-011](Decision-Log#true-roundtrip-gotcha-answers--figma-design-281) for the three-tier write policy these helpers implement). Both files must live in the same skill directory; the skill will not load correctly with only `SKILL.md`.

# Flags

| Flag | Behavior |
|---|---|
| `--token <figd_xxx>` | Persist the Figma MCP token. Required for the Figma MCP integration. |
| `--global` | Install skills to `~/.claude/skills/` (visible across all projects) instead of the default project-local `./.claude/skills/`. |
| `--no-skills` | Token-only mode — write the token but do not copy any skill files. Use this if you maintain skills manually. |
| `--force` | Skip the overwrite prompt when a skill file already exists at the destination. Use this on upgrade. |

# Where skills land

| Mode | Location |
|---|---|
| Default | `./.claude/skills/<skill-name>/` (project-local — only this project sees the skills) |
| `--global` | `~/.claude/skills/<skill-name>/` (visible to Claude Code across every project on this machine) |

Claude Code only auto-discovers skills in those two directories. Skills under `node_modules/canicode/skills/` are not scanned, which is the whole reason `canicode init` exists rather than relying on auto-discovery from the install (see [ADR-009](Decision-Log) and [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319)).

# Upgrading

When a new canicode release ships updated `SKILL.md` or `helpers.js` content, re-run:

```bash
npx canicode init --force
```

`--force` skips the per-file overwrite prompt and replaces the previously installed skill files with the bundled versions from the new release. Token configuration is preserved across re-runs.

# References

- [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) — distribution decision (npm + explicit init, no marketplace, no postinstall)
- [ADR-009](Decision-Log) — Claude Code skill auto-discovery scope (why `node_modules` is invisible)
- [#318](https://github.com/let-sunny/canicode/issues/318) — implementation (CLI, build, README)
- [README install section](https://github.com/let-sunny/canicode#installation) — short-form entry point; this page is the deeper reference
