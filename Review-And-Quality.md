Every change that goes through the build loop gets an independent adversarial review before a person sees it: a refuter, who did not write the code, tries to prove it wrong. After that, the orchestrator picks a pre-PR review tier sized to what the diff touches. Small fixes the orchestrator makes inline (a one-line change, anything under about five tool calls) skip the loop.

## The refuter's review

A builder does not review its own work. The refuter gets the spec, the diff and the builder's report, and its brief says to find the reason the change should not ship. It:

1. Starts from the intent (the ticket brief or acceptance criteria in its orders) and the diff, and writes down its candidate findings before it reads the builder's report, so the report does not anchor it.
2. Reads each changed file in full, not only the changed lines.
3. Searches for sibling implementations and other callers of anything changed. Reading too little is the most common way a review goes wrong.
4. Reruns the build and the tests itself. The builder's "tests pass" is a claim, not evidence.
5. Checks the spec line by line. An unmet requirement is a must-fix.
6. Checks the spec against the intent. A requirement the intent states that the spec dropped, narrowed or contradicted goes under SPEC VS INTENT, not must-fix, and makes the verdict REWORK addressed to the orchestrator's spec.
7. Checks the project's rulebook against the diff.
8. Reports defects, not style preferences. Each must-fix names the file, the line, the failure scenario and the fix.
9. Checks the diff against the review checklists of the repo's `STANDARDS.md` (see [[Repo Standards]]).

REWORK needs a named failure scenario (input or state, then the wrong result), an unmet spec line or a SPEC VS INTENT entry. Doubt without one goes under should-fix as a question, because a must-fix the builder cannot reproduce costs a round and fixes nothing. It never edits the reviewed tree. When the must-fixes are only tests plus one small guard, the orchestrator may accept inline after rerunning the tests and the surviving mutants (see [[How It Works]]).

## Two real catches

- **Claude Code, this repo's installer (2026-11-15, commit `3799303`).** The spec said `--home` overrides the home folder. The builder's 25 tests were green and an earlier High-tier refuter had passed over it, but a Mid-tier refuter ran the installer against an isolated home and returned "REWORK: `--home=<dir>` ignored". The parser read the `=` form as an unknown flag, so the install fell back to the real home. The fix parses `--key=value` and makes unknown options an error, with tests for both, and the record notes the spec miss: never fall back to the real home when a home option was attempted.
- **Codex CLI, practice builds.** The first implementation passed all three tests; the refuter, in its own session, reproduced a lost update when two `add` processes overlapped, and the rework serialized the write with a concurrent-write test. In a later run with the roles dispatched by name, a refuter returned REWORK on a green suite for a rounding error (an average of 1.75 shown as 1.7) (see [[Supported Tools]]).

Across the cost records from 2026-11-15 to 2026-11-23, 19 of 20 tasks that used a refuter had at least one REWORK, and the review panel still found issues after the refuter rounds in at least 7 (see [[Cost Tracking]]).

## Mutation checks, for a newcomer

A test that cannot fail proves nothing. A mutation check makes sure a test can fail:

1. Break the code the test covers on purpose, for example change `>=` to `>` or delete a validation line.
2. Run the test and confirm it goes red.
3. Restore the code exactly and confirm the test goes green again.

The builder mutation-checks at least one new or extended test per batch and says which. The refuter reruns its own targeted tests in the reviewed tree and runs mutation tests in a throwaway git worktree, so the tree it accepts is exactly the one the builder left. It runs the test once unmutated there first, so a failure that comes from the worktree itself is not read as a kill. For a test that claims something did not happen, the refuter also tries a timing mutation (the action delayed a few hundred milliseconds), because a logic mutation alone can miss a race.

## Pre-PR review tiers

After the loop, the orchestrator picks one tier before launching review.

| Tier | When | What runs |
|---|---|---|
| **Light** | All three hold: the diff is tests and docs only (test-hook attribute edits count); the refuter returned ACCEPT after mutation checks; the refuter's brief used the repo's test conventions as its checklist | A docs and comment review only (the review panel's `comments` scope, as `/start` runs it), plus the orchestrator's own full diff read |
| **Small** | All three hold: `review-tier` prints `Small-eligible`; the refuter returned ACCEPT after mutation checks; you know of no money, security or schema effect | The panel's `code errors comments` lanes, plus the orchestrator's own full diff read and a check of each acceptance criterion |
| **Full** | Anything else: product code, schema or SQL, config, money or security paths, or no ACCEPT | The [[Review Panel]] (`review/PROCEDURE.md`), its explorers staged three and three |
| **Escalate** | Light review or the orchestrator's diff read finds anything beyond doc wording | Switch to Full |

Why Light exists: on seven refuter-accepted, test-only pull requests the full panel produced one doc-wording warning and otherwise only suggestions and nits, while review took about a third of agent tokens (`docs/rulebook-notes.md`). On changes with product code, the full panel found real issues, so Full stays the default.

`node tools/orc.mjs review-tier [--base <ref>]` checks the first condition: it prints `Light-eligible` when every changed path is a test or a doc, `Small-eligible` for a small product change with no prompt or sensitive path, else `Full` with the deciding paths. Prompts count as product, not docs: `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `core/`, `adapters/<tool>/`, `profiles/`, `review/`, `workflows/`, `commands/`, `standards/`, every procedure file under `orchestration/` and similar paths make it `Full`. The refuter conditions it leaves to the orchestrator. Like `brief lint`, `gate` and `dispatch`, it ends with a `next:` line on stderr naming the step for that outcome: the review panel and then the second reviewer for `Full`, the Light review when the refuter conditions hold for `Light-eligible`.

**Nits** are fixed by the orchestrator inline only when cheap and in a file already in the diff; otherwise they are logged as not actioned. A builder round is never spent on nits alone.

## Stacked pull requests

A stacked pull request targets another feature branch instead of `main`. If its base merges first and the stacked one is then merged without being retargeted, its commits land on a dead branch, and GitHub still shows it as merged. That happened four times before there was a check.

`node tools/orc.mjs stack-check [--repo-dir <dir>] [--base <branch>] [--json]` reads the repo's pull requests through `gh` (the newest 1000) and changes nothing. It prints one line per case:

| Line | Meaning | What to do |
|---|---|---|
| `STRANDED` | Merged after its base had already merged, or into a branch whose own pull request was closed without merging | Re-land the commits with a new pull request into the default branch |
| `RETARGET` | Still open, but its base pull request is already merged or closed | Retarget it to the branch the line names before merging |
| `STACKED` | Open, on an open base pull request | Nothing yet: merge the base first, then retarget this one |

It exits 1 on any `STRANDED` or `RETARGET`, 0 otherwise, and 2 when `gh` is missing or fails.

- **Long-lived branches are never a stacked base:** the default branch, `main`, `master`, `develop`, `release/*`, `hotfix/*` and the names in `ORC_PROTECTED_BRANCHES`. A feature pull request into `develop` is never told to retarget.
- **A re-landed pull request can still show as `STRANDED`.** The check clears it only when the new pull request came from the same head or base branch. One re-landed from a branch with another name stays listed, so confirm by hand that the work is on the default branch.

The wrap-up runs it when a pull request's base is another feature branch, and before calling a stack ready to merge. `/draft-pr` looks up the base pull request itself and adds a `Depends on #<n>` line while it is open.

## Defects are confirmed by reading the code

When a builder or reviewer reports a defect, the orchestrator reads the code before filing it, and the record says how it was confirmed: reproduced live, or verified by code read. When two agents' findings conflict, the orchestrator reads the code and the test fixture itself before writing a fix.

## Test runs

Builders run only the filtered tests for what they touched. The orchestrator runs each full test project once at the end, in the background, while the refuter does its static pass. This rule came from a loop where about three of seven hours went to re-running suites.

Next: [[Review Panel]]
