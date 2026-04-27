How to install canicode and register the bundled Claude Code skills so the analyze → gotcha → roundtrip flow works end-to-end.

# Install

```bash
# Interactive (TTY) — prompts for the Figma token
npx canicode init

# Non-interactive (CI / non-TTY)
npx canicode init --token figd_xxx
FIGMA_TOKEN=figd_xxx npx canicode init
```

This single command does two things:

1. Persists the Figma MCP token (`figd_xxx`) so `mcp__figma__*` calls work without re-prompting. In a TTY without `--token`, the CLI prompts for the token interactively (the input is echoed — for sensitive workflows pass `--token` or `FIGMA_TOKEN=…` instead). In a non-TTY without `--token`, the CLI prints the setup guide instead of hanging — pass `--token` or `FIGMA_TOKEN` for CI.
2. Copies the three bundled Claude Code skills into your `.claude/skills/` directory so Claude Code auto-discovers them.

That's it — no `cp -r`, no postinstall hook, no marketplace lookup. See [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319) for the reasoning.

> **Token safety:** Never paste your Figma token into Claude/Cursor (or any agent) chat — session logs can retain it. Use the interactive prompt, the `FIGMA_TOKEN` env var, or `--token` only.

# What gets installed

| Skill | Purpose | Files |
|---|---|---|
| `canicode-roundtrip` | Orchestration: analyze → gotcha survey → apply answers back to Figma → re-analyze | `SKILL.md` + bundled helpers (`helpers.js`, `helpers-installer.js`, `helpers-bootstrap.js`, `canicode-roundtrip-helpers.d.ts`) |
| `canicode-gotchas` | Standalone gotcha survey for a Figma node | `SKILL.md` |
| `canicode` | Lightweight CLI wrapper skill (`/canicode <figma-url>`) | `SKILL.md` |

`canicode-roundtrip` ships both `SKILL.md` (the skill definition Claude Code reads) and the bundled helpers (the Plugin-API helpers — see [ADR-011](Decision-Log#true-roundtrip-gotcha-answers--figma-design-281) for the three-tier write policy these helpers implement). All files must live in the same skill directory; the skill will not load correctly with only `SKILL.md`.

# Flags

| Flag | Behavior |
|---|---|
| `--token <figd_xxx>` | Persist the Figma MCP token non-interactively. Required for CI / non-TTY environments. |
| `--global` | Install skills to `~/.claude/skills/` (visible across all projects) instead of the default project-local `./.claude/skills/`. |
| `--cursor-skills` | Also install Cursor copies of the three skills under `.cursor/skills/`. Without `--token`, installs Claude + Cursor skills without saving a token (run `canicode init --token …` later when you need REST analyze). |
| `--force` | Skip the overwrite prompt when a skill file already exists at the destination. Use this on upgrade. |

# Where skills land

| Mode | Location |
|---|---|
| Default | `./.claude/skills/<skill-name>/` (project-local — only this project sees the skills) |
| `--global` | `~/.claude/skills/<skill-name>/` (visible to Claude Code across every project on this machine) |
| `--cursor-skills` | Adds `./.cursor/skills/<skill-name>/` (Cursor reads these, Claude Code does not) |

Claude Code only auto-discovers skills in `./.claude/skills/` and `~/.claude/skills/`. Skills under `node_modules/canicode/skills/` are not scanned, which is the whole reason `canicode init` exists rather than relying on auto-discovery from the install (see [ADR-009](Decision-Log) and [ADR-014](Decision-Log#adr-014-skill-distribution-via-npm-package--explicit-canicode-init-install-318319)).

# Manage saved configuration

`canicode init` is the first-touch install. Once skills are in place, lighter-weight `canicode config` subcommands manage the saved config without reinstalling anything:

```bash
canicode config set-token    # rotate Figma token (interactive on TTY; --token for CI)
canicode config show         # print masked token + config + reports paths
canicode config path         # print absolute path to ~/.canicode/config.json
canicode config --no-telemetry   # opt out of anonymous telemetry
canicode config --telemetry      # opt back in
```

`config set-token` is the recommended way to rotate a token after the initial install — it never re-copies skill files (use `canicode init --force` if you also want to refresh the bundled skills).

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
- [#505](https://github.com/let-sunny/canicode/issues/505) — interactive `canicode init` + `canicode config set-token/show/path` subcommands
- [README install section](https://github.com/let-sunny/canicode#installation) — short-form entry point; this page is the deeper reference
