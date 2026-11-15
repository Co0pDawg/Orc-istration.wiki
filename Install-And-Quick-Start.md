# Install And Quick Start

The generator and installer is one Node script, `tools/orc.mjs`, with no dependencies. This page lists the exact commands to build, check and install the agent files for a tool, and to start the local board.

## Prerequisites

- Node 22 or later.
- A clone of [Orc-istration](https://github.com/Co0pDawg/Orc-istration).
- For a board: a clone of [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard).

Run every command from the root of the Orc-istration clone. `node tools/orc.mjs` with no arguments prints `usage: node tools/orc.mjs build|check|sync|install|models [options]`.

## Build and check

```
node tools/orc.mjs build --tool all
node tools/orc.mjs check
npm test
```

`build` writes `dist/<tool>/...` (untracked) and prints each file's size and the tool's gaps. `check` regenerates every tool's files, compares the checked-in ones, and fails if a rulebook is over its tool's size cap. `npm test` runs the golden-file and install tests, including `check`.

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
- `--apply` copies each replaced file to `<file>.orc-backup-<stamp>` first.
- A file the installer did not generate is refused. `--force` replaces it, with a backup.
- `--board` and `--board-repo` go together or not at all; without them `install` warns.
- `--home <dir>` installs into another folder, for example a test home.
- `install` never deletes a file.

## Models

Copy the tier mapping you want to change from `models.json` into `models.local.json` (untracked) and edit it. Cursor and GitHub Copilot need real model ids there.

Antigravity models depend on the account. Print a fragment from the account's model list:

```
agy models | node tools/orc.mjs models --tool antigravity --from-stdin
```

Save the printed fragment as `models.local.json`.

## Claude Code

This repo is designed to be checked out as `~/.claude`, so for Claude Code its checked-in files are used directly and there is nothing to install. `install --tool claude-code` is refused without `--home`. After editing `AGENTS.md`, `roles/` or `adapters/`:

```
node tools/orc.mjs sync
npm test
```

`sync` regenerates `CLAUDE.md` and `agents/*.md`. Restoring the repo into an existing `~/.claude` is described in the repo README under "Restore on a new machine".

## Start the local board

From the root of the Orc-Dashboard clone:

```
node local/board.js serve
```

Open http://localhost:8377/. `--port N` or `ORC_BOARD_PORT` changes the port; `ORC_BOARD_DATA` changes the data folder (default `~/.orc-board/data`). `node local/board.js help` prints every command. See [[The Board]].

Next: [[Cost Tracking]]
