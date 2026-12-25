One folder, `~/.orc/` (or the path in `ORC_DATA_DIR`), holds this machine's shared configuration and local data for every tool. Both configuration files (`config.json` and `models.json`) are optional: `orc` reads them and never creates them, and without them every command works from the checkout alone. `build`, `check` and `golden` never read `~/.orc`, so their output depends on the checkout only. The full reference is [docs/shared-state.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/shared-state.md) and [docs/cli.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/cli.md#shared-state-orc).

## `~/.orc/config.json`

Only `version` is required. Because `~/.orc` is shared by every checkout on the machine, an entry the current checkout does not know (an unknown top-level key, tool id or role name) is skipped with a `WARN ... (ignored; this checkout does not know it)` line rather than failing. Any other problem (invalid JSON, wrong type or `version`, duplicate entries, empty list, or an unreadable file) is an error that exits 1, except for commands that only read `binaries` (`dispatch --tool`, `bench run`, `queue run`) or a single-tool `install`/`status` that does not fall back to `board` in `config.json`, which warn and continue without it.

| Key | Purpose |
|---|---|
| `version` | Required; must be `1`. |
| `activeTools` | Ordered list of tool ids that `sync`, `install --all`, `status --all` and `doctor` work through. |
| `setupCheckout` | Path to the Orc-istration checkout that owns installs on this machine. |
| `board` | `{ "url", "repo" }` default board for `install`, `status` and `sync` when neither flags nor the manifest set or clear one (`repo` is required for a local board, not an artifact one; `~` is not expanded). |
| `binaries` | Map of tool id to absolute executable path, checked by `dispatch`, `doctor`, `bench` and `queue` after `ORC_TOOL_BIN_<TOOL>` and before `PATH`. A `.js`/`.mjs` path runs under Node; a `.cmd`/`.bat` shim is refused. |
| `fallback` | Tool id tried after a role's own `routing` entry. |
| `routing` | Map of role name to one tool id or a list of tool ids tried in order by routed `dispatch`. |
| `autoMerge` | `{ "tier": "light", "limit": 10 }`: opt-in for `node tools/orc.mjs automerge` (off when absent). `tier` must be `"light"`; optional `limit` is a whole number from 1 to 1000 (default 10) capping `pending` and `merged` rows in `~/.orc/log/automerge.md`. |
| `sprint` | `{ "reviewer": { "tool": "codex", "model": "<slug>" } }`: the tool, and optionally the model, that reviews in [[Sprint Mode]]. The tool needs a headless recipe; otherwise the sprint reviews in-session and `doctor` warns. |

Example:

```json
{
  "version": 1,
  "activeTools": ["claude-code", "antigravity", "codex"],
  "setupCheckout": "/path/to/Orc-istration",
  "board": { "url": "http://localhost:8377", "repo": "/path/to/.orc/board" },
  "binaries": { "codex": "/path/to/bin/codex" },
  "fallback": "claude-code",
  "routing": { "builder": ["antigravity", "claude-code"], "refuter": ["claude-code", "codex"] }
}
```

### Board default and the board reminder

`install --apply` saves the resolved board in each tool's manifest, so a later edit to `board` in `config.json` reaches an already-installed tool only when you pass `--board`/`--board-repo` or `--no-board`. `install --apply --no-board` records that clear so the `config.json` board does not come back. An artifact board address in `config.json` applies to `claude-code` only: other tools get no Board line and one notice saying so (passing an artifact `--board` flag to another tool is refused).

`~/.claude/board.local.md` is retired: put the address in `~/.orc/config.json` under `board`, reinstall Claude Code, and remove `board.local.md`. The Claude Code board-reminder hook scripts (`tools/board-reminder.ps1` and `tools/board-reminder.mjs`) stay silent unless `~/.claude/CLAUDE.md` contains the `- **Board:** this machine's board address is` line that `install` writes (the sprint kit's `- **Board:** none` line keeps them off).

## `~/.orc/models.json` and layering

`~/.orc/models.json` uses the same format as the checkout's `models.json` and is merged two levels deep (tool, then tier) in this order:

1. Checkout `models.json`
2. `~/.orc/models.json`
3. Checkout `models.local.json`

`~/.orc/models.json` applies to `install`, `sync`, `status`, `dispatch`, `doctor` and `queue`. `models.local.json` applies to those and to `build` (`check` validates it; `golden` never reads it). `bench` reads only the checkout's `models.json` plus any `--models <file>`, never `~/.orc/models.json` or `models.local.json`, so benchmark runs depend only on the checkout and flags. An unknown tool id in `~/.orc/models.json` is skipped with a `WARN`.

For Antigravity headless slugs, `agy models | node tools/orc.mjs models --tool antigravity --from-stdin [--family <name>]` prints a `models.local.json` fragment: Flash slugs without `--family` (`agy models` listed none on 2026-12-22, so pass `--family helium` for the shipped defaults), or one family's `-low`, `-medium` and `-high` slugs with `--family <name>` (name a family listed in more than one generation with its version, such as `--family 4-neon`).

## Routing and `dispatch`

`node tools/orc.mjs dispatch --role <name> --brief <file>` runs a role headlessly at its tier. Without `--tool`, it walks the role's `routing` entry in order and then `fallback`, each tool once.

A tool is available when its adapter has a headless recipe, it has a model for the role's tier, and its executable resolves (not missing and not a `.cmd`/`.bat` shim; with `--via orca`, it needs an Orca agent id, a tier model and a resolving agent CLI). Each skipped tool prints a `falling back to` line on stderr. With no tool available, `dispatch` exits 1 listing each tool and reason and starts nothing.

The tool is chosen before anything starts, so a tool that fails after starting is never retried on another tool (a builder may already have edited files). A `routing` list is a fallback chain, never "run both": to run a second reviewer on another tool, dispatch it with `--tool <other tool>` so it cannot silently fall back to the same tool.

- `--tool <id>`: run that tool only, with no fallback; exits non-zero when unavailable.
- `--prefer <id>`: try that tool first and fall back to the role's `routing` entry and `fallback` if unavailable. Cannot be combined with `--tool`.
- `--model <slug>`: override the first tool's model (effort unchanged); dropped with a stderr note if routing falls back to another tool.
- `--dry-run`, `--timeout <seconds>` (1 to 86400; kills the process tree and exits 124) and `--no-lint` (briefs are linted first by default). `dispatch` sets `ORC_HEADLESS=1` in the child environment (not with `--via orca`) so hooks know nobody can answer a prompt.
- `--via orca` (`builder` role only, from an agent session inside Orca; `--new-worktree <name>`, `--keep-open`; `--timeout` refused) starts a supervised Orca worker and returns once started so Orca wakes the caller on `worker_done`.

Three procedures also act on `routing` directly (sprint mode reads it only to say which tool a sprint is not using):

- `brief lint <file> --role <name> [--from <tool id>]` checks the role's own `routing` entry (`fallback` alone never reroutes; Claude Code is detected from `CLAUDECODE`, other tools pass `--from`). When another available tool comes first, its `next:` line on stderr names `orc dispatch` instead of in-session dispatch (see "Routed dispatch" in [orchestration/brief.md](https://github.com/Co0pDawg/Orc-istration/blob/main/orchestration/brief.md)).
- The review panel (`review/PROCEDURE.md`) dispatches any explorer, `review-cold-reader` or `review-verifier` whose own `routing` entry puts another tool first via `dispatch --tool <tool>`, falling back in-session on failure.
- Wrap-up (`orchestration/wrap-up.md`) runs one second-reviewer refuter on a Full change using the first tool in `routing.refuter` that differs from every tool that ran a refuter in the task, with `--tool` and no same-tool fallback.

### Headless recipes

Three tools have headless recipes; every other tool exits 1 with "no headless recipe".

| Tool | Command shape | Notes |
|---|---|---|
| Antigravity CLI | `agy -p <brief> --agent <role> --model <headless slug> --output-format json --disable-slash-commands [--effort <effort>]` | Brief is passed as one argument (no NUL byte, limit about 32,000 bytes, which is the Windows command-line limit). `dispatch` checks the last result JSON object on stdout and exits 1 on a non-`SUCCESS` status or empty response with `denied_actions`. |
| Claude Code | `claude -p --agent <role> --model <tier model>` | Brief on stdin. |
| Codex CLI | `codex exec --model <tier model> --sandbox <read-only\|workspace-write> [-c model_reasoning_effort="<effort>"] [-c windows.sandbox=mxc] -` | Role body, `---` and brief on stdin. `read-only` for `scout` and `researcher` (must report inline); `workspace-write` for all other roles. `-c windows.sandbox=mxc` is added on Windows. Must run inside a git repo; has no web tool; npm installs on Windows must point `ORC_TOOL_BIN_CODEX` or `binaries.codex` at the real `codex.exe`, not `codex.cmd`. |

## `orc doctor`

`node tools/orc.mjs doctor [--home <dir>] [--json]` runs read-only checks without creating or modifying files, printing `OK`, `WARN` or `FAIL` per check and exiting 1 on any `FAIL` (`--json` prints `{ "ok", "checks" }`). It checks:

- `~/.orc/config.json` and `~/.orc/models.json` (syntax, schema and unknown-entry warnings);
- `setupCheckout` (whether it holds `tools/orc.mjs`);
- each tool in `activeTools`: install state against `--home`, whether it has a headless recipe, low/mid/high models, binary resolution and source, `<binary> --version` (5 s timeout), sign-in status exit code (`claude auth status`, `codex login status`, 5 s timeout, output never printed; Antigravity is not checked), and for Antigravity whether `<home>/.gemini/config/hooks.json` wires `orc-guard` on `PreToolUse` for `run_command`;
- `sprint.reviewer.tool` (`WARN` when it has no headless recipe);
- the routing table (every role's chain and which tool would run; `FAIL` if a routed role has no available tool);
- the board (missing `board.repo` for a local address is `FAIL`; a `localhost` or `127.0.0.1` URL gets one `GET /api/health` with a 3 s timeout and no redirects);
- the logs in `~/.orc/log`: anomaly lines due for promotion or a fix and not closed, and cost logs of the last 7 days that fail `costlog check` (both `WARN`);
- retired `~/.claude/board.local.md`, unrecorded hand-copied `board-reminder.{ps1,mjs}` scripts that differ from the checkout, and unrecorded non-generated files at Claude Code generated skill or command paths.

## `install --all`, `status --all` and `sync`

`install --all`, `status --all` and `sync` work through every tool in `activeTools`, in order, printing a `== <tool> ==` header for each. `sync` is shorthand for `install --all`: it is a dry run without `--apply`, writes nothing into the checkout, and rejects `--tool`, `--all` and `--sprint-kit`.

All refusals are checked across every active tool before anything is written: `install --all --apply` (and `sync --apply`) first dry-runs every tool so an unsafe path, a hand-written file in the way or a bad manifest for one tool stops them all. Once writing starts, one tool's failure does not stop the rest; the exit code is the worst across all tools, and the last stderr line lists every tool that failed.

### The `setupCheckout` install guard

When `--home` is omitted and you run `install`, `uninstall` or `sync` from a checkout other than `setupCheckout` in `~/.orc/config.json`, a dry run prints a `WARN` and `--apply` refuses unless `--force` is passed. This keeps a throwaway worktree or secondary clone from overwriting the live rulebook's setup-checkout path. `hooks` for Claude Code also prints a `WARN` on mismatch (because its worklog and peon hook entries point into the checkout).

## Local data in `~/.orc`

Local machine data lives under `~/.orc/` (or `ORC_DATA_DIR`), outside any tracked repository:

- `~/.orc/log/<date>-<project>-<slug>.md`: task cost logs (see [[Cost Tracking]]).
- `~/.orc/log/anomalies.md`: the anomaly log (see [[Cost Tracking]]).
- `~/.orc/log/automerge.md` and `~/.orc/log/automerge.lock`: trial auto-merge log and exclusive lock written by `automerge --apply`.
- `~/.orc/queue/<owner>/<repo>/`: markers, logs, lock and worktree written by `queue run --apply` (see [[Bench And Queue]]).
- `~/.orc/board/`: suggested clone location for [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard).

Next: [[The Git Guard]]
