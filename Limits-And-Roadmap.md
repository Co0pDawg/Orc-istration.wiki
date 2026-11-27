This page lists what has not been verified and what is not built yet. It makes no promises about dates.

## Verification limits

- **Claude Code** is the tool the method was developed on, and the only one the whole loop runs on day to day. Since 2026-11-18 its sessions run on the files generated from the tool-neutral rulebook.
- **Antigravity CLI** has been run live once: a headless run of the generated builder on 2026-11-24 (agy 1.5.16) fixed a small function against failing tests and returned its report. An earlier scout run (2026-11-15) does not count: the roles were then generated with `mainAgent: false`, which `agy --agent` cannot select, and agy at that version most likely ran the default agent without saying so. Headless dispatch needs agy 1.5.16 or later. The refuter and the full loop have not been run there.
- **Codex CLI** has run the build loop live on practice builds: builder, refuter, rework and accept, both with each role in its own session and with the generated roles dispatched by name (standalone Codex CLI 0.172.0), and workspace-write on native Windows with MXC (see [[Supported Tools]]). The bundled and legacy sandbox configurations tested on that host failed at shell startup, and the board was not used.
- **Gemini CLI, Cursor, GitHub Copilot CLI and OpenCode** are verified by golden-file tests against their documented formats only. None has been run live.
- **Model ids** for Cursor and GitHub Copilot are not verified. Until they are set in `models.local.json`, Cursor agents use `inherit` and Copilot agents use the tool's default model.
- **OpenCode** has one documented model id, so every tier uses it until others are set.

## Feature limits

- **Most hooks are Claude Code extras.** The board reminder, the worklog (time tracking) and the sound alerts run only there; Antigravity CLI gets the git guard hook only (`hooks --tool antigravity`). Outside Claude Code the board update after each agent report is a manual build-loop step. On tools other than Claude Code and Antigravity the rulebook's git rules rest on the agent following them, as does the read-only-role git rule on Antigravity. The guard itself is a best-effort reading of shell syntax with a documented list of what it cannot catch (see [[The Git Guard]]).
- **Generated slash commands and skills are Claude Code and Antigravity only, and review metrics Claude Code only.** Other tools follow `review/PROCEDURE.md`, `workflows/*.md` and the `orchestration/` procedures by hand, and `metrics capture` reads only Claude Code transcripts.
- **The sprint kit and `orc-permissions` are Claude Code only.** `install --sprint-kit` writes Claude Code's `settings.json`, and the permission rules both add are in Claude Code's format.
- **Headless dispatch** (`dispatch`) runs on Antigravity, Claude Code and Codex only.
- **One tracker helper.** The workflows' tracker contract is implemented for Azure DevOps only (`tools/tracker/ado.ps1`). GitHub, GitLab or Jira needs a helper written to `docs/tracker-contract.md`.
- **The `dotnet-azure-devops` profile** is too large for Antigravity's cap, so it works only with uncapped tools or as a project-level rules file.
- **The artifact board** can be written only from Claude Code. Other tools use the local board.
- **Read-only is soft on most tools.** Where a tool's allowlist still leaves a shell, or there is no allowlist (Codex), read-only roles rely on their role body.
- **Platform.** The setup assumes Windows with PowerShell 7 and Git Bash. The worklog hooks and scheduled-task script need porting for macOS or Linux. Codex on Windows runs through WSL2 per its docs; on native Windows, workspace-write has passed only with MXC.
- **Rulebook size.** The Antigravity rulebook must stay under 24,000 bytes, which limits how much the shared rulebook can grow.
- **Parallel agents on Gemini CLI** are not documented, so agents are dispatched one at a time there.

## Not done yet

- A live run of the full loop with board writes on a tool other than Claude Code (Codex has run it with named-role dispatch, without the board).
- Live runs of the four tools verified by tests only.
- A board-reminder hook outside Claude Code, and a git guard hook outside Claude Code and Antigravity.
- Verified model ids for Cursor and GitHub Copilot.
- A port of the worklog to macOS and Linux.

## How limits are tracked

- Each adapter keeps its gaps in code (`adapters/<tool>.mjs`, the `gaps` list). `build` prints them and appends them to that tool's rulebook, so an agent on the tool reads its own limits.
- The per-tool notes (`adapters/<tool>.notes.md`) say how to dispatch, how tiers map, and what the tool lacks.
- The incidents behind each rule are in `docs/rulebook-notes.md`.

## Where to report

Bugs and ideas go to the [Orc-istration issues](https://github.com/Co0pDawg/Orc-istration/issues) or the [Orc-Dashboard issues](https://github.com/Co0pDawg/Orc-Dashboard/issues). Pull requests go against `main`.

Next: [[Home]]
