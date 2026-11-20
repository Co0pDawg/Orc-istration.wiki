The generator and installer is one Node script, `tools/orc.mjs`, with no dependencies. This page lists the exact commands to build, check and install the agent files for a tool, and to start the local board.

## Prerequisites

- Node 22 or later.
- A clone of [Orc-istration](https://github.com/Co0pDawg/Orc-istration).
- For a board: a clone of [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard).

Run every command from the root of the Orc-istration clone. `node tools/orc.mjs help` lists the eighteen commands (`build`, `check`, `sync`, `golden`, `install`, `uninstall`, `status`, `models`, `brief`, `review-tier`, `costlog`, `calibration`, `corpus`, `metrics`, `dispatch`, `hooks`, `standards`, `help`), and `help <command>` lists its options. The full reference is `docs/cli.md`.

## Build and check

```
node tools/orc.mjs build --tool all
node tools/orc.mjs check
npm test
```

`build` writes `dist/<tool>/...` (untracked) and prints each file's size and the tool's gaps. `check` regenerates every tool's files, compares the checked-in ones, validates `models.json` and the standards archive, and fails if a rulebook is over its tool's size cap. `npm test` runs every test file in `tests/`: goldens, install, tooling, standards and review-panel tools.

## Install for a tool

Dry run first. It prints what it would do with each file (create, replace or unchanged) and writes nothing:

```
node tools/orc.mjs install --tool antigravity
```

Then write, with this machine's board address so the installed rulebook names it:

```
node tools/orc.mjs install --tool antigravity --apply --board http://localhost:8377/ --board-repo <path to Orc-Dashboard>
```

- Tool ids: `claude-code`, `antigravity`, `gemini-cli`, `codex`, `cursor`, `copilot`, `opencode`.
- `--apply` copies each replaced file to `<file>.orc-backup-<stamp>` first, and records every file it wrote, with its hash, in a manifest in the tool folder.
- A file edited by hand since install, or one the installer did not generate, is refused. `--force` replaces it, with a backup.
- `--board` and `--board-repo` go together for a local board. An artifact address is for Claude Code only and needs no `--board-repo`. Without a board, `install` warns.
- `--profile <name>` appends `profiles/<name>.md`. The `--profile` and `--board` values are recorded and reused on the next `install` or `status`; `--no-profile` and `--no-board` clear them.
- `--home <dir>` installs into another folder, for example a test home.
- `install` adds a "Setup checkout (this machine)" line, naming this clone, to the installed rulebook, so any tool can find the standards procedure, the review panel and the workflows. It ends by pointing at the per-project standards setup (see [[Repo Standards]]).
- `install` deletes only a file it installed for a role that no longer exists, and only when untouched.

`status --tool <id>` compares an installed copy with what would be generated now, without writing. `uninstall --tool <id>` deletes exactly the files the manifest records that still match their hash; it is a dry run without `--apply`.

For `--tool claude-code`, `install` also copies the scripts the example hooks run (`guard.ps1`, `guard.mjs`, `board-reminder.ps1` and `board-reminder.mjs`) into `<home>/.claude/tools/`. They are recorded in the manifest and `status` compares them like the generated files. A differing copy there that you made by hand before is kept and reported as `kept (hand-copied hook script ...)`; `--force` replaces it, with a backup. `uninstall` deletes the scripts but leaves their entries in `settings.json`: remove those hook entries by hand, or every Bash and PowerShell call reports a failing hook.

## Models

Copy the tier mapping you want to change from `models.json` into `models.local.json` (untracked) and edit it. Cursor and GitHub Copilot need real model ids there.

Antigravity models depend on the account. Print a fragment from the account's model list:

```
agy models | node tools/orc.mjs models --tool antigravity --from-stdin
```

Save the printed fragment as `models.local.json`.

## Claude Code

Two ways to set it up:

- **Checked out as `~/.claude`.** Claude Code reads the checked-in files directly, so there is nothing to install. Restoring the repo into an existing `~/.claude` is described in the repo README under "Restore on a new machine".
- **A development clone elsewhere.** Install from the clone: `install --tool claude-code --home <your home>` (a dry run; add `--apply`). `--tool claude-code` always needs `--home`. `status --tool claude-code --home <your home>` shows whether the live copy matches. Set `ORC_HOME` to the clone, or rely on the "Setup checkout" line `install` writes, so the slash commands and skills find it. See "Development clone vs the live setup" in `CONTRIBUTING.md`.

After editing `AGENTS.md`, `roles/` or `adapters/`:

```
node tools/orc.mjs sync
npm test
```

`sync` regenerates `CLAUDE.md`, `agents/*.md` and the review panel's three `commands/*.md`. `node tools/orc.mjs hooks --home <your home>` shows the hook entries it would merge into `settings.json` (add `--apply`; `--node` for the board reminder and the git guard without PowerShell). `hooks` prints `WARN hook script not found` for each script it wires that is not on disk, so run `install --tool claude-code --apply` first or copy the script by hand. `hooks --apply` merges only the `hooks` block: copy the `permissions` block by hand (see [[The Git Guard]]). From a development clone, `install` writes only generated files: copy the skills in `skills/` (`repo-standards`, `sprint`, `board`, `brief`, `wrap-up`) into `~/.claude/skills`, and the six hand-written workflow commands in `commands/` into `~/.claude/commands`, by hand.

## Start the local board

From the root of the Orc-Dashboard clone:

```
node local/board.js serve
```

Open http://localhost:8377/. `--port N` or `ORC_BOARD_PORT` changes the port; `ORC_BOARD_DATA` changes the data folder (default `~/.orc-board/data`). `node local/board.js help` prints every command. See [[The Board]].

## Then, per project

Set up the project's coding standards before its first build (see [[Repo Standards]]). To use the workflows on its tickets, start its rulebook from `templates/AGENTS.md` (see [[Workflows]]).

Next: [[The Git Guard]]
