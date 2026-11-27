One adapter per tool (`adapters/<tool>.mjs`) turns the tool-neutral rulebook and the eleven roles into that tool's native files. The full loop runs live on Claude Code, on the generated files since 2026-11-18. Codex CLI has run the build loop live, both in separate sessions and with the generated roles dispatched by name, and Antigravity CLI has had one live run of a generated agent; the other four are verified by golden-file tests against each tool's documented format.

Each adapter also lists its gaps. `node tools/orc.mjs build` prints them and appends them to the generated rulebook, so agents on that tool read what their tool cannot do.

## Summary

| Tool | Rulebook | Agents | Verified |
|---|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` + `AGENTS.md`, `commands/*.md` (6 workflow + 3 review), `skills/` (5 routine + `orc-permissions`) | `~/.claude/agents/` | Live: developed here; sessions run on the generated files since 2026-11-18 |
| Antigravity CLI | `~/.gemini/AGENTS.md`, plus `config/skills/` (14 routine, workflow and review skills) | `~/.gemini/config/agents/` | One headless live run of the generated builder on a throwaway project (agy 1.5.16), 2026-11-24 |
| Gemini CLI | `~/.gemini/GEMINI.md` | `~/.gemini/agents/` | Tests only |
| Codex CLI | `~/.codex/AGENTS.md` | `~/.codex/agents/*.toml` | Golden-file tests; live practice builds through builder, refuter, rework and accept, in separate sessions and with named-role dispatch; workspace-write with MXC on native Windows |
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
| Codex CLI | gpt-6-luna | gpt-6.2-sol (high) | gpt-6.2-astra (high) |
| Cursor | inherit | inherit | inherit |
| GitHub Copilot CLI | none set | none set | none set |
| OpenCode | one documented id for all three tiers | | |

In the shipped `models.json`, some tools collapse tiers to one model. Antigravity and Gemini CLI share one model between Low and Mid, so a per-dispatch tier override between them changes nothing (outside a headless run on Antigravity). Cursor, GitHub Copilot CLI and OpenCode give all three tiers the same model (`inherit`, no model set, or the one documented id), so an override changes nothing until `models.local.json` sets real ids. Each adapter lists this in its gaps.

Antigravity headless runs (`agy -p`) take a separate `headless` slug per tier; refresh them for your account with the `agy models` helper on [[Install And Quick Start]]. Every role is generated as a main agent as well as a subagent, because `agy --agent <name>` selects only main agents.

## Gaps and workarounds

**Claude Code.** A role with every capability gets no tool allowlist, so it keeps MCP tools such as the board writer; only those roles can write the artifact board. For the read-only refuter, read-only rests on its role body. The board-reminder hook, the worklog, sound alerts and review metrics work here only; generated slash commands and skills are Claude Code and Antigravity only, and [[The Git Guard]] runs on both. `install` also copies the hook scripts into `<home>/.claude/tools/`.

**Antigravity CLI.** Per-agent model is only `inherit`, `flash` or `pro`, so Low and Mid share `flash`. No per-agent effort (headless runs take `--effort`). No subagent-stop hook, so the board update after a report is a build-loop step. Read-only is enforced by the tool allowlist, but the shell tool can still change files, so the role body forbids edits. Listing, searching and URL fetching have no dedicated tool on Antigravity (agy 1.5.16 retired them), so roles do those through the shell tool or web search. The rulebook must stay under a 24,000-byte cap.

**Gemini CLI.** No reasoning-effort key. Subagents cannot dispatch subagents, and parallel subagents are not documented: dispatch one at a time. No subagent-stop hook. Read-only as for Antigravity. No user-level `AGENTS.md`, so the rulebook installs as `GEMINI.md`. Needs a paid API key or an enterprise licence.

**Codex CLI.** No per-agent tool allowlist, sandbox or approval setting: read-only rests on the role body. No imports in `AGENTS.md`, so the rulebook is one file (32 KiB default cap). No hook system in the documentation.

*The live trial.* On `c5a690a`, `build --tool codex` generated the roles, and a practice exercise (a small Node.js 22 command-line tool that records attempts and reports totals, completions and average minutes) ran through the loop with the generated builder and refuter instructions, each in its own Codex CLI session. The first implementation passed all three of its tests. The independent refuter still returned REWORK after reproducing a lost update: two overlapping `add` processes could both exit successfully while one record disappeared. The builder serialized the read-modify-write and added a concurrent-write regression test; the refuter then returned ACCEPT with all four tests passing. A separate replay confirmed eight overlapping writes persisted in a store seeded with 100,000 records, and a deliberate break in the completion count made the suite fail as it should. The brief, with its four acceptance criteria, is in `docs/example-prompts.md` ("Codex practice exercise"), to rerun the trial.

*Named-role dispatch.* A second trial on standalone Codex CLI 0.172.0 loaded both generated roles from a trusted project's `.codex/agents/`. With `multi_agent_v2` and `multi_agent_v2_dynamic_tools` enabled, `collaboration.spawn_agent` selected `builder` and `refuter` by exact `agent_type`. Pass `fork_turns: "none"` so each role starts in a fresh context, and put the spec path in each brief; forking the ephemeral parent failed. In that session a second named refuter ran the green suite and still returned REWORK for an AC-3 rounding error (an exact average of 1.75 displayed as 1.7). The named builder switched to integer arithmetic with a regression test, and a fresh named refuter accepted the fix.

*Fallback: one session per role.* Where named dispatch is unavailable, run each role as its own session. Generate the adapter (`build --tool codex` or `install --tool codex`). Start a Codex session with the `developer_instructions` from `agents/builder.toml` and a written spec with its acceptance criteria. When it reports done, start a fresh session with `agents/refuter.toml`'s instructions, the spec and the diff; it reruns the tests and returns ACCEPT or REWORK with evidence. After a rework, review again in a fresh refuter session, and read the final diff yourself. This is a manual path; `orc dispatch --tool codex` runs one role headlessly.

*Native Windows.* Codex documents Windows support through WSL2. On one Windows 11 host, the bundled CLI (0.171.0-alpha.13) failed to start a workspace-write shell (its app runtime provisioning service was unavailable), and the standalone CLI's unelevated sandbox failed at shell startup, so the first runs used the sandbox off. Standalone Codex CLI 0.172.0 then passed with Microsoft Execution Containers (MXC): `codex exec --ephemeral --sandbox workspace-write -c windows.sandbox=mxc`, which could write inside the exercise folder and was denied writing to its parent. Point the test process's `TEMP` and `TMP` inside the exercise folder, since the default temp location gave rename errors in the sandbox. The probe command and the full results are in `docs/example-prompts.md` ("Native Windows execution checks"). The results cover that MXC configuration only.

**Cursor.** No global rulebook file: copy the built `project/AGENTS.md` into each project or paste it into User Rules. Model ids are unverified, so every tier is `inherit` until set in `models.local.json`. Read-only roles get `readonly: true`.

**GitHub Copilot CLI.** Model ids are unverified: agents carry no model until set in `models.local.json`. Tools are coarse aliases (`read`, `search`, `execute`, `edit`, `web`); no agent gets `agent`. Read-only leaves out `edit`, but `execute` can still change files. Agent bodies are capped at 30,000 characters.

**OpenCode.** One model id is documented, so every tier uses it until others are set. Read-only roles deny `edit` only; the shell stays allowed. Hooks are TypeScript plugins, not shell commands.

**All tools but Claude Code** use the local board backend only and write no review metrics; all tools but Claude Code and Antigravity follow `review/PROCEDURE.md`, `workflows/*.md` and the `orchestration/` procedures by hand (no generated commands or skills). `node tools/orc.mjs dispatch` runs a role headlessly on Claude Code, Antigravity and Codex; the other four have no documented headless recipe.

## The sprint kit (Claude Code only)

For a timed build on a machine you do not own, `install --tool claude-code --sprint-kit [--stack dotnet|node|python] [--home <home>]` (a dry run; add `--apply`) installs a sprint kit: the roster agents, the generated rulebook, the three review commands, the `sprint` skill, the Node git guard hook and a permission preset for the stack's build, test, run and package-restore commands. It leaves out the board, the cost log, the worklog and peon hooks, plugins, the status line, and model and effort settings, and `uninstall` restores everything it replaced. The kit is Claude Code only: it writes Claude Code's `settings.json`, and no other adapter takes `--sprint-kit`. The step-by-step guide is [`docs/interview-machine.md`](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/interview-machine.md); see also [[Sprint Mode]].

## Shared `~/.gemini`

Antigravity and Gemini CLI both use `~/.gemini`. Installing both leaves two rulebooks there, which Antigravity may both load. `install` warns in both cases: when the other rulebook is orc-generated it names the file to remove (unless you use both tools), and when it is hand-written it asks you to review the two files, not to remove yours.

Next: [[Install And Quick Start]]
