The generator and installer is one Node script, `tools/orc.mjs`, with no dependencies. This page lists the exact commands to build, check and install the agent files for a tool, and to start the local board.

## Prerequisites

- Node 22 or later.
- A clone of [Orc-istration](https://github.com/Co0pDawg/Orc-istration).
- For a board: a clone of [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard).

Run every command from the root of the Orc-istration clone. `node tools/orc.mjs help` lists every command, and `help <command>` lists its options. The full reference is `docs/cli.md`.

## Build and check

```
node tools/orc.mjs build --tool all
node tools/orc.mjs check
npm test
```

`build` writes `dist/<tool>/...` (untracked) and prints each file's size and the tool's gaps. `check` regenerates every tool's files, compares every tool's build with `tests/golden/<tool>/`, validates `models.json` and the standards archive, and fails if a rulebook is over its tool's size cap. `npm test` runs every test file in `tests/`: goldens, install, tooling, standards and review-panel tools, and the sprint tests (theme tokens and contrast, the theme picker, `make-story.mjs` and the story page).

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
- On Codex CLI, named-role dispatch needs the multi-agent features the [[Supported Tools]] page names; where it is unavailable, run each role in its own session (the fallback on the same page).
- `--apply` copies each replaced file to `<file>.orc-backup-<stamp>` first, and records every file it wrote, with its hash, in a manifest in the tool folder.
- A file edited by hand since install, or one the installer did not generate, is refused. `--force` replaces it, with a backup.
- A file already in place and identical to the generated one, but in no manifest (an agent file or hook script you copied by hand), stays yours: the install says `already there and in no orc manifest`, does not record it, and `uninstall` leaves it. An install that stops part way still writes the manifest of what it wrote, so `uninstall --apply` undoes it.
- `--board` and `--board-repo` go together for a local board. An artifact address is for Claude Code only and needs no `--board-repo`. Without a board, `install` warns.
- `--profile <name>` appends `profiles/<name>.md`. The `--profile` and `--board` values are recorded and reused on the next `install` or `status`; `--no-profile` and `--no-board` clear them.
- `--home <dir>` installs into another folder, for example a test home.
- `install` adds a "Setup checkout (this machine)" line, naming this clone, to the installed rulebook, so any tool can find the standards procedure, the review panel and the workflows. It ends by pointing at the per-project standards setup (see [[Repo Standards]]).
- `install` deletes only a file it installed for a role that no longer exists, and only when untouched.

`status --tool <id>` compares an installed copy with what would be generated now, without writing. `uninstall --tool <id>` deletes exactly the files the manifest records that still match their hash; it is a dry run without `--apply`.

For `--tool claude-code`, `install` also copies the scripts the example hooks run (`guard.ps1`, `guard.mjs`, `board-reminder.ps1` and `board-reminder.mjs`) into `<home>/.claude/tools/`. They are recorded in the manifest and `status` compares them like the generated files. A differing copy there that you made by hand before is kept and reported as `kept (hand-copied hook script ...)`; `--force` replaces it, with a backup. `uninstall` deletes the scripts but leaves their entries in `settings.json`: remove those hook entries by hand, or every Bash and PowerShell call reports a failing hook.

**The sprint kit.** On a borrowed machine for a timed build, install the sprint kit instead: `install --tool claude-code --sprint-kit [--stack dotnet|node|python] [--home <your home>]` (a dry run; add `--apply`). It installs only the rulebook, the roster agents, the three review commands, the `sprint` skill, the Node git guard hook and a permission preset for the stack's build, test, run and package-restore commands (no git commands): no other routine skills, no workflow commands, no `orc-permissions` and no board. Without `--stack` it detects the stack in the current folder. The `settings.json` entries are merged, with a backup; `status` includes them, and `uninstall` removes them and restores every file the kit replaced. The step-by-step guide is `docs/interview-machine.md`, and the rest of the story is on [[Sprint Mode]].

## Models

Copy the tier mapping you want to change from `models.json` into `models.local.json` (untracked) and edit it. Cursor and GitHub Copilot need real model ids there.

Antigravity models depend on the account. Print a fragment from the account's model list:

```
agy models | node tools/orc.mjs models --tool antigravity --from-stdin
```

Save the printed fragment as `models.local.json`. Without `--family` the helper picks the Flash slugs. To run the tiers on another family that `agy models` lists, add `--family <name>` (for example `--family neon` gives `gemini-4-neon-low`, `-medium` and `-high`); a family with a tier missing exits 1 and names it, and a family listed in more than one generation must be named with its version (for example `--family 4-neon`).

## Claude Code

Clone this repo anywhere outside `~/.claude`, then install from it (`--home` defaults to your home for every tool, `claude-code` included):

```
node tools/orc.mjs install --tool claude-code           # dry run
node tools/orc.mjs install --tool claude-code --apply   # backs up anything it replaces
```

`install` writes the rulebook (`~/.claude/CLAUDE.md` and `AGENTS.md`), the roster and review-panel `agents/*.md`, the nine generated commands in `~/.claude/commands/` (six workflow and three review, from `core/procedures.mjs`), the five generated routine skills (`board`, `brief`, `wrap-up`, `sprint`, `repo-standards`) and the `orc-permissions` skill (`adapters/claude-code/skills/orc-permissions/`) in `~/.claude/skills/`, and the four hook scripts in `~/.claude/tools/`. Nothing is copied by hand. `status --tool claude-code` shows whether the live copy matches, and `sync --apply` updates every tool listed in `~/.orc/config.json` `activeTools` (`install --all`). The generated skills and commands find this checkout through the rulebook's "Setup checkout (this machine)" line, else `setupCheckout` in `~/.orc/config.json` (`ORC_HOME` is no longer read). See "Standalone checkout and the live install" in `CONTRIBUTING.md`, and "Moving off a `~/.claude` checkout" in `docs/install.md` if you have an older `~/.claude` checkout.

After editing `core/AGENTS.md`, `core/roles/`, `core/procedures.mjs` or `adapters/`:

```
node tools/orc.mjs golden
npm test
node tools/orc.mjs check
```

`golden` regenerates `tests/golden/<tool>/` (nothing generated is checked in at the repo root). `node tools/orc.mjs hooks --home <your home>` shows the hook entries it would merge into `settings.json` (add `--apply`; `--node` for the board reminder and the git guard without PowerShell). `hooks` prints `WARN hook script not found` for each script it wires that is not on disk, so run `install --tool claude-code --apply` first. `hooks --apply` merges only the `hooks` block: copy the `permissions` block by hand (see [[The Git Guard]]).

### Fewer permission prompts

The `orc-permissions` skill adds the allow rules an orchestrated task needs to `~/.claude/settings.json`, so builders and refuters stop pausing on routine commands: the orc CLI, the test runs, scratch-file helpers, and `git worktree add` and `list`. It asks which groups to add, backs the file up first, and never removes or loosens a `deny` or `ask` rule. Two risky rules, `git worktree remove` and a blanket `rm -rf`, are opt-in, each behind its own question. A rule matches the command text, so a path in a rule is not a scope, and a command that uses a shell variable for a path matches no path rule.

### Contributing to this repo

Contributors get `ship-prompts`, a project skill in `.claude/skills/` and `.agents/skills/` that loads only in this repo: golden, tests, check, the tracked-path check, the README, changelog and wiki co-change, and the live install (`sync --apply`). `CONTRIBUTING.md` has the edit loop.

Every user-facing pull request adds a line under `## [Unreleased]` in `CHANGELOG.md`. To cut a release, run `node tools/orc.mjs release <patch|minor|major>` to preview it and add `--apply` to write `package.json` and `CHANGELOG.md` (it never runs git), then open a draft pull request titled `Release vX.Y.Z`. When it merges, a workflow tags the commit that set the version and publishes the GitHub Release from that changelog section. Released sections never change afterwards: CI fails a pull request that edits one. `CONTRIBUTING.md`, "Changelog and releases", has the details.

## Versions and updates

`node tools/orc.mjs --version` prints the version of your checkout. Release notes are in `CHANGELOG.md` and on the [Releases page](https://github.com/Co0pDawg/Orc-istration/releases).

To update, pull the checkout and install again:

```
git pull
node tools/orc.mjs sync --apply                  # every tool in activeTools of ~/.orc/config.json
node tools/orc.mjs install --tool <id> --apply   # or one tool
```

While the version is 0.x, a minor release may break a command, a `~/.orc/config.json` key or the installed layout, and a patch release never does.

## Start the local board

From the root of the Orc-Dashboard clone:

```
node local/board.js serve
```

Open http://localhost:8377/. `--port N` or `ORC_BOARD_PORT` changes the port; `ORC_BOARD_DATA` changes the data folder (default `~/.orc-board/data`). `node local/board.js help` prints every command. See [[The Board]].

## Then, per project

Set up the project's coding standards before its first build (see [[Repo Standards]]). To use the workflows on its tickets, start its rulebook from `templates/AGENTS.md` (see [[Workflows]]).

Next: [[Shared State And Routing]]
