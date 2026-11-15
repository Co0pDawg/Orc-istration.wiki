# Supported Tools

One adapter per tool (`adapters/<tool>.mjs`) turns the tool-neutral rulebook and roles into that tool's native files. The full loop has run live only on Claude Code, with the earlier Claude-only rulebook, and Antigravity CLI has had one live run of a generated agent; the other five are verified by golden-file tests against each tool's documented format.

Each adapter also lists its gaps. `node tools/orc.mjs build` prints them and appends them to the generated rulebook, so agents on that tool read what their tool cannot do.

## Summary

| Tool | Rulebook | Agents | Verified |
|---|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` + `AGENTS.md` | `~/.claude/agents/` | The loop has run on the earlier Claude-only rulebook; the generated files keep each agent's model, effort and tools identical (checked by tests) but have not run live yet |
| Antigravity CLI | `~/.gemini/AGENTS.md` | `~/.gemini/config/agents/` | One headless live run of the generated scout, 2026-11-15 |
| Gemini CLI | `~/.gemini/GEMINI.md` | `~/.gemini/agents/` | Tests only |
| Codex CLI | `~/.codex/AGENTS.md` | `~/.codex/agents/*.toml` | Tests only |
| Cursor | none global: `dist/cursor/project/AGENTS.md` into a project | `~/.cursor/agents/` | Tests only |
| GitHub Copilot CLI | `~/.copilot/copilot-instructions.md` | `~/.copilot/agents/*.agent.md` | Tests only |
| OpenCode | `~/.config/opencode/AGENTS.md` | `~/.config/opencode/agents/` | Tests only |

## Tier to model

From `models.json`; `models.local.json` overrides per machine.

| Tool | Low | Mid | High |
|---|---|---|---|
| Claude Code | haiku | sonnet (high effort) | opus (high effort) |
| Antigravity CLI | flash | flash | pro |
| Gemini CLI | gemini-3-flash-preview | gemini-3-flash-preview | gemini-3-pro-preview |
| Codex CLI | gpt-6-luna | gpt-6.1-sol (high) | gpt-6-astra (high) |
| Cursor | inherit | inherit | inherit |
| GitHub Copilot CLI | none set | none set | none set |
| OpenCode | one documented id for all three tiers | | |

Antigravity headless runs (`agy -p`) take a separate `headless` slug per tier; refresh them for your account with the `agy models` helper on [[Install And Quick Start]].

## Gaps and workarounds

**Claude Code.** A role with every capability gets no tool allowlist, so it keeps MCP tools such as the board writer. For the read-only refuter, read-only rests on its role body. Hooks, the worklog and sound alerts work here only.

**Antigravity CLI.** Per-agent model is only `inherit`, `flash` or `pro`, so Low and Mid share `flash`. No per-agent effort (headless runs take `--effort`). No subagent-stop hook, so the board update after a report is a build-loop step. Read-only is enforced by the tool allowlist, but the shell tool can still change files, so the role body forbids edits. The rulebook must stay under a 24,000-byte cap.

**Gemini CLI.** No reasoning-effort key. Subagents cannot dispatch subagents, and parallel subagents are not documented: dispatch one at a time. No subagent-stop hook. Read-only as for Antigravity. No user-level `AGENTS.md`, so the rulebook installs as `GEMINI.md`. Needs a paid API key or an enterprise licence.

**Codex CLI.** No per-agent tool allowlist, sandbox or approval setting: read-only rests on the role body. No imports in `AGENTS.md`, so the rulebook is one file (32 KiB default cap). No hook system in the documentation. Windows support is through WSL2.

**Cursor.** No global rulebook file: copy the built `project/AGENTS.md` into each project or paste it into User Rules. Model ids are unverified, so every tier is `inherit` until set in `models.local.json`. Read-only roles get `readonly: true`.

**GitHub Copilot CLI.** Model ids are unverified: agents carry no model until set in `models.local.json`. Tools are coarse aliases (`read`, `search`, `execute`, `edit`, `web`); no agent gets `agent`. Read-only leaves out `edit`, but `execute` can still change files. Agent bodies are capped at 30,000 characters.

**OpenCode.** One model id is documented, so every tier uses it until others are set. Read-only roles deny `edit` only; the shell stays allowed. Hooks are TypeScript plugins, not shell commands.

**All tools but Claude Code** use the local board backend only.

## Shared `~/.gemini`

Antigravity and Gemini CLI both use `~/.gemini`. Installing both leaves two rulebooks there, which Antigravity may both load. `install` warns and names the file to remove.

Next: [[Install And Quick Start]]
