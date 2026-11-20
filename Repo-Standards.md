A repo's coding standards are one file, `STANDARDS.md` at its root. Builders follow it, and refuters check each diff against its review checklists. `node tools/orc.mjs standards` composes it from a cited archive, from the team's own files, or both.

## Terms

- **The archive** is `standards/` in the setup checkout: one file per stack, each rule paraphrased and cited to a primary source, ending in a `## Review checklist`. The format is `standards/README.md`.
- **The setup checkout** is the Orc-istration clone on this machine. It is found through the `ORC_HOME` environment variable, else the "Setup checkout (this machine)" line that `install` writes into the rulebook, else `~/.claude` when it holds `tools/orc.mjs`, else by asking the user.
- **The marker** is line 1 of a generated `STANDARDS.md`: the stacks and imports it was built from and a hash of the rest of the file.

## The archive

Eleven entries today (`node tools/orc.mjs standards list`): `aspnet-core`, `csharp`, `go`, `java`, `playwright`, `powershell`, `python`, `react`, `rust`, `sql`, `typescript`. `check` validates every entry: id, kind, detect globs, citations in range, and a checklist with at least one item.

## When it runs

Before the first orchestrated build in a repo without `STANDARDS.md`, the orchestrator runs the setup in `orchestration/standards.md`. It also runs when the user asks, and `install` ends by printing a pointer to it.

## The setup, step by step

1. **Detect.** `standards detect --repo <repo> --json` lists the archive ids whose file patterns match, with counts and example paths, and what an existing marker records.
2. **Ask once.** One several-picks question: which stacks to cover (detected ones marked recommended), and whether the team has its own standards to import (a file, a folder or a URL). If `STANDARDS.md` exists, the same ask first offers to keep it, re-apply it or add stacks.
3. **Missing stacks.** A stack not in the archive gets a researcher, who writes an entry in the archive format; it is validated with `check` and imported with `--from`.
4. **Imports.** A local file or folder is passed as `--from <path>`. A URL is fetched and saved as Markdown first; the command itself never fetches.
5. **Apply.** `standards apply --repo <repo> --stack <ids> [--from <path>]` is a dry run that prints the target's state and the section list. The same command with `--apply` writes it. The file is left uncommitted for the task's branch.

## Edits are safe

The dry run names the state: `create`, `unchanged`, `replace`, `REPLACE DROPS` (the new set leaves out a stack or import the marker records), `REPLACE EDITED` (the team edited the file) or `REPLACE HAND-WRITTEN` (no marker). `--apply` refuses the last three with exit 1. `--force` overrides, only when the user agrees, and first copies the file to `STANDARDS.md.orc-backup-<stamp>`.

## How it is used

- Builder briefs list `STANDARDS.md` under Known. The builder follows the sections for the stacks it touches and says which it applied.
- Refuter briefs name its review checklists. The refuter checks the diff against every touched stack's checklist and lists each failed item as a finding.

Claude Code also gets the procedure as the `repo-standards` skill, where `~/.claude/skills` has a copy.

The Orc-istration repo has a `STANDARDS.md` of its own, composed from the `powershell` and `typescript` archive entries.

Next: [[Workflows]]
