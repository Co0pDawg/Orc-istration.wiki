Every orchestrated task writes one cost record: what each dispatch cost and whether it earned its keep. After a few records, the roster and the marching orders are tuned on that data rather than on impressions.

## Where records go

`~/.claude/orchestration/log/<date>-<project>-<slug>.md`, outside every project repo, because the roster applies to all of them. The records are local data: not tracked, and not written by `install`. The format is in `orchestration/README.md`. The rulebook also names a `log/TEMPLATE.md` beside the records; it is local too, not in the repo, so a new machine writes its own from that format.

`node tools/orc.mjs costlog --session <id>` drafts a record from the board: one row per dispatch event, with card tokens in their own table. It reads a local board (`--board <http://localhost:port> --board-repo <dir>`) or a board export file (`--board-export <file>`). Model, value, orchestrator context, loop signal and spec misses are left as `TODO` for the orchestrator. With the artifact board, export the session doc and its cards to a file as `{"sessions": {...}, "cards": {...}}`, keyed by bare ids, and pass it as `--board-export`.

In Claude Code, the `wrap-up` skill runs the whole finish of a task: the full test projects once, the diff read, the pre-PR review tier, the docs check, this draft, the handoff note and the board marked Done.

## Record format

Header lines: date, project, branch, task, outcome (shipped, partial or abandoned, and what verification passed).

One row per dispatch, in order. A continued agent gets its own row with its token delta, not the cumulative figure.

| Column | Meaning |
|---|---|
| # | Dispatch order |
| Agent | Roster name, or the orchestrator for inline work |
| Model | As run |
| Purpose | One line |
| Tokens | From the completion notice |
| Tools | Tool uses |
| Time | Minutes |
| Result | ACCEPT, REWORK, DONE, rows located |
| Value | `earned`, `marginal` or `waste`, with the reason |

Below the table: **Totals** (tokens, wall clock, and the orchestrator's own context size at start and end), **Loop signal** (what the builder and refuter loop caught, including SPEC VS INTENT entries and REWORK rounds, and which pre-PR review tier was used), and **Spec misses** (anything the marching orders got wrong that cost a dispatch).

The Loop signal carries an **Escaped defects** line: one line per defect found after the loop accepted, giving what it was, who caught it (review panel, teammate, live run or owner) and why the loop missed it, or `none`. It is the evidence the tier rules are tuned on, and it is the recall side of the loop: the refuter's must-fixes show what it caught, and this line shows what it did not. `costlog` drafts it as a `TODO` for the orchestrator.

## The value labels

- **earned**: the output changed what the orchestrator did next, or caught a real defect.
- **marginal**: correct, but the orchestrator could have done it in under five tool calls.
- **waste**: wrong, ignored or duplicated.

## The first review

From 13 records (`orchestration/README.md`):

- About 14.5M subagent tokens over about 110 dispatches.
- Of the dispatches the review labelled: 80 earned, 9 marginal, 4 waste.
- The High tier took about 75% of the spend.
- Refuters earned in 6 of 7 runs, but twice missed requirement-level defects that pre-PR review agents caught.
- Scouts were half marginal: overlapping briefs, and design questions sent to a locator.
- All 4 wastes were rate-limit failures or a dispatch started in the wrong folder.

## What changed because of it

| Finding | Change |
|---|---|
| Rate-limit failures | At most three High-tier agents in flight |
| Scouts half marginal | Scouts for locations only; one question per scout |
| Requirement defects past the loop | A data-precondition item in the marching orders |
| Orchestrator share unmeasurable | A mandatory orchestrator-context line in every record |

The first week's 13 records all said "unmeasured" for the orchestrator's context, which left the main question unanswerable; that is why the line became mandatory.

## The target

The orchestrator should stay under 20% of a task's total tokens. The second review compares the orchestrator-context deltas with subagent tokens per task to test that.

## Review questions

`orchestration/README.md` lists ten yes-or-no or numeric questions for each review, among them whether the rate-limit guard held, whether scouts are worth keeping, refuter precision, and where builder tokens went. Each answer is written as a dated section, with a note of which questions led to a change.

The review panel keeps its own numbers: run logs, per-lane precision and recall, and per-run metrics (see [[Review Panel]]). Question 3 of the review questions counts the Escaped defects lines and asks, for each, whether the marching orders carried the data precondition and the intent: if they did, the refuter missed it; if not, the spec did.

Next: [[Design Decisions]]
