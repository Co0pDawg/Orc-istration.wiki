Every orchestrated task writes one cost record: what each dispatch cost and whether it earned its keep. After a few records, the roster and the marching orders are tuned on that data rather than on impressions.

## Where records go

`~/.orc/log/<date>-<project>-<slug>.md` (under `ORC_DATA_DIR` when set), outside every project repo, because the roster applies to all of them. The records are local data: not tracked, and not written by `install`. Start each one from `orchestration/log/TEMPLATE.md` in the setup checkout; the format is in `orchestration/README.md`.

`node tools/orc.mjs costlog --session <id>` drafts a record from the board: one row per dispatch event, with card tokens in their own table. It reads a local board (`--board <http://localhost:port> --board-repo <dir>`) or a board export file (`--board-export <file>`). It fills REWORK rounds and first-pass ACCEPT from the verdict lines on the cards. Model, value, orchestrator context, spec misses and the rest of the loop signal are left as `TODO` for the orchestrator. With the artifact board, export the session doc and its cards to a file as `{"sessions": {...}, "cards": {...}}`, keyed by bare ids, and pass it as `--board-export`.

In Claude Code, the `wrap-up` skill runs the whole finish of a task: the full test projects once, the diff read, the pre-PR review tier, the docs check, this draft, an anomaly-log line when something odd happened, the handoff note, removing only the worktrees the task created (a fully clean one directly; any other only after you say yes in one question), and the board marked Done.

A dispatch's report, a run that ended with no report, and a process proven gone are three different things: only a report settles a dispatch, and a quiet or timed-out agent may still be running, so nothing else writes in its tree until it is proven stopped.

## Record format

Header lines: date, project, branch, task, outcome (shipped, partial or abandoned, and what verification passed).

One row per dispatch, in order. The table is mandatory, because `stats` reads it by column name. A continued agent gets its own row with its token delta, not the cumulative figure.

| Column | Meaning |
|---|---|
| # | Dispatch order |
| Agent | Roster name, or the orchestrator for inline work |
| Model | As run |
| Purpose | One line |
| Card | The board card it worked on, or `-` |
| Tokens | From the completion notice |
| Tools | Tool uses |
| Time | Minutes |
| Result | Starts with a status word, then free text: ACCEPT, REWORK, DONE, BLOCKED, PARTIAL, QUESTION, rows located; or how a dispatch ended without a report: `no report (exited)`, `no report (timed out)`, `unknown (may still run)` |
| Value | `earned`, `marginal` or `waste`, with the reason |

Below the table: **Totals** (tokens, wall clock, and the orchestrator's own context size at start and end), **Loop signal** (what the builder and refuter loop caught, including REWORK rounds, first-pass ACCEPTs and SPEC VS INTENT entries, each line starting with a number), and **Spec misses** (anything the marching orders got wrong that cost a dispatch).

The Loop signal carries an **Escaped defects** line: a count, `none`, or `not yet known` while a review or live check has still to run. Under it goes one line per defect found after the loop accepted: `found by <who>; lane <lane>: <what>; missed because <why>`. It is the evidence the tier rules are tuned on, and it is the recall side of the loop: the refuter's must-fixes show what it caught, and this line shows what it did not. `costlog` drafts it as a `TODO` for the orchestrator.

## Statistics across tasks

`node tools/orc.mjs stats` turns the records into one report on how the loop is doing. It only reads, and prints markdown (`--out <file>` saves it).

| Source | Default | What it gives |
|---|---|---|
| Cost logs | `~/.orc/log` | Dispatches by role and engine, builder and refuter results, the loop signal |
| The board | the board in `~/.orc/config.json` | First-pass ACCEPT and REWORK per task |
| Review run logs | `.orc/reviews` in the current repo | Leads, verification, and escaped defects by who caught them |
| Review metrics | `.orc/metrics` in the current repo | Panel agents, each counted once per session, with API-equivalent cost |

Narrow it with `--since` and `--until` (dates), and `--include` and `--exclude` (patterns matched against log and session names):

```
node tools/orc.mjs stats --since 2026-12-01 --include my-project
```

Read the **Coverage** table first. A source it cannot find is skipped with a note, not an error, so a mistyped folder shows up there. A line it cannot read is counted as unparsed, never as zero, and the appendix names the logs to fix. Metrics reports are never filtered. For precision and recall per review lane, use `calibration` (see [[Review Panel]]).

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

## How often the refuter catches something

A tally of the records from 2026-11-15 to 2026-11-23: 20 tasks that used a refuter, in this repo, its board and private projects.

- 19 of the 20 tasks had at least one REWORK. Of 61 recorded refuter verdicts, 42 were REWORK and 19 ACCEPT.
- The records name 72 defects behind those REWORKs: 32 logic or behaviour bugs, 17 missing or weak tests (mostly mutants no test killed), 8 doc inaccuracies, 2 spec defects, 2 other and 11 of unrecorded kind.
- One must-fix was rejected as wrong; 12 records say none were.
- Refuters took about 21% of subagent tokens (3.5M of 16.8M, over the 18 records that separate them).
- In at least 7 tasks the pre-PR review still found real issues after the refuter rounds, and CI, a live install or the owner caught a few more.

Limits: only 4 records state outright that the builder's tests were green when the refuter found its defect; the Escaped defects line exists only since 2026-11-19, so escapes are a lower bound; the value labels reward a catch by definition, so "earned" is not independent evidence; and no task has yet been run twice, with and without the refuter. The per-record table stays local because most records name private projects.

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

## The anomaly log

Something that went wrong or behaved oddly, and that no existing rule covers, needs a holding place: otherwise it is either lost or turned into a rule on one sighting. The cost log takes only orchestrated tasks, the review calibration log only review-panel findings, and `docs/rulebook-notes.md` an incident only once it has a rule. So any session, orchestrated, inline or sprint, adds one line to `anomalies.md` beside the cost logs (local and untracked):

`<date> | <project> | <what happened> | <what was expected> | <how it was caught> | <status>`

Status is `open`, `ruled` (naming the rule), `tooled` (naming the guard, tool or skill), `memory` or `dropped`. Something an existing rule already covers is not an anomaly: it goes in the cost log's Spec misses or Escaped defects.

Before adding a line, search the file for the same cause. A second occurrence is promoted, and what it becomes depends on what repeated:

| The repeat is | It becomes |
|---|---|
| A constraint ("never do X") | A rulebook line, with its incident in `docs/rulebook-notes.md` |
| Something a script can check | A guard or a tool |
| A multi-step procedure the user explains a third time | A skill |
| A personal preference | A memory or a standing preference |

A procedure is the exception: it becomes a skill on the third explanation, so one explained twice stays `open`. A single occurrence is promoted at once only when the consequence was severe: lost data or work, or something that left the session (a push, a post, a message). A repeated one-line instruction becomes a rule or a memory, not a skill, because every skill's description loads into every session. The format is in `orchestration/README.md`.

Next: [[Design Decisions]]
