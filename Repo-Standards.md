A repo's coding standards are one file, `STANDARDS.md` at its root. Builders follow it, and refuters check each diff against its review checklists. `node tools/orc.mjs standards` composes it from a cited archive, from the team's own files, or both.

## Terms

- **The archive** is `standards/` in the setup checkout: one file per stack, plus general rules for every project, each rule paraphrased and cited to a primary source, ending in a `## Review checklist`. The format is `standards/README.md`.
- **The setup checkout** is the Orc-istration clone on this machine. It is found through the "Setup checkout (this machine)" line that `install` writes into the rulebook, else `setupCheckout` in `config.json` (under `ORC_DATA_DIR` when set, else under `~/.orc/`), else by asking the user.
- **The marker** is line 1 of a generated `STANDARDS.md`: the stacks and imports it was built from and a hash of the rest of the file.

## The archive

Twelve entries today (`node tools/orc.mjs standards list`). One is general, `design-principles`. Eleven are stacks: `aspnet-core`, `csharp`, `go`, `java`, `playwright`, `powershell`, `python`, `react`, `rust`, `sql`, `typescript`. `check` validates every entry: id, kind, detect globs, citations in range, and a checklist with at least one item.

## Design principles, for every project

`design-principles` is not tied to a language. It covers four areas, each rule cited and written so a reviewer can check it against a diff:

- **Responsibilities and boundaries:** one reason to change per class or module, private state, no mutable globals.
- **Duplication and abstraction:** one home for each rule (DRY), and no interface or option before something needs it (YAGNI).
- **Dependencies:** passed in, not fetched from inside, with an abstraction only at a real boundary.
- **Simplicity:** the simplest design that meets the requirement (KISS).

It covers SOLID except open/closed, which is left out for lack of an official source. Where a stack section states a more specific rule, the stack rule wins.

A repo that already has a `STANDARDS.md` does not get it automatically. Ask for the standards setup and pick "Add stacks".

## When it runs

Before the first orchestrated build in a repo without `STANDARDS.md`, the orchestrator runs the setup in `orchestration/standards.md`. It also runs when the user asks, and `install` ends by printing a pointer to it.

## The setup, step by step

1. **Detect.** `standards detect --repo <repo> --json` lists the archive ids whose file patterns match, with counts and example paths, and what an existing marker records. General entries come first and always apply.
2. **Ask once.** One several-picks question: which stacks to cover (general and detected ones marked recommended), and whether the team has its own standards to import (a file, a folder or a URL). If `STANDARDS.md` exists, the same ask first offers to keep it, re-apply it or add stacks.
3. **Missing stacks.** A stack not in the archive gets a researcher, who writes an entry in the archive format; it is validated with `check` and imported with `--from`.
4. **Imports.** A local file or folder is passed as `--from <path>`. A URL is fetched and saved as Markdown first; the command itself never fetches.
5. **Apply.** `standards apply --repo <repo> --stack <ids> [--from <path>]` is a dry run that prints the target's state and the section list. The same command with `--apply` writes it. The file is left uncommitted for the task's branch.

## Edits are safe

The dry run names the state: `create`, `unchanged`, `replace`, `REPLACE DROPS` (the new set leaves out a stack or import the marker records), `REPLACE EDITED` (the team edited the file) or `REPLACE HAND-WRITTEN` (no marker). `--apply` refuses the last three with exit 1. `--force` overrides, only when the user agrees, and first copies the file to `STANDARDS.md.orc-backup-<stamp>`.

## How it is used

- Builder briefs list `STANDARDS.md` under Known. The builder follows the sections for the stacks it touches and every general section, and says which it applied.
- Refuter briefs name its review checklists. The refuter checks the diff against the checklist of every touched stack and every general section, and lists each failed item as a finding.

Claude Code and Antigravity also get the procedure as the generated `repo-standards` skill (`~/.claude/skills/` and `~/.gemini/config/skills/`), installed by `install` and `sync`.

The Orc-istration repo has a `STANDARDS.md` of its own, composed from the `design-principles`, `powershell` and `typescript` archive entries.

Next: [[Workflows]]
