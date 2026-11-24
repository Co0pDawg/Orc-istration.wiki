Sprint mode is a timeboxed build: something working and reviewed inside a fixed clock, 45 minutes by default, such as a live AI-assisted interview exercise or a spike. It keeps the core of the build loop (a spec, a builder, an adversarial read, the orchestrator's own diff read) and drops the ceremony that dominates wall clock on normal tasks. The sprint delivers a package, not only a build: agreed requirements, the working app, and whatever polish the clock allows, ending in a "How this was built" story page. The procedure is `orchestration/sprint.md`.

Why: in the cost logs, agent runs take 2 to 7 minutes each, but tasks take hours. One multi-slice task ran 3h 40m, most of it rework chains, a three-reviewer pre-PR stage and a long fix round. Sprint mode cuts those, not the agents.

## When it applies

Only when the user explicitly asks for a timeboxed build: "sprint mode", "a 45-minute sprint", "sprint 45 min", or the `sprint` skill in Claude Code. The number is the clock in minutes. A sprint as an iteration name ("put this in sprint 45") does not trigger it. It lasts for that one task. It overrides the `Orc orchestration: lite` and `Orc review: lite` modes, and on a `/start` run it skips Step 12 (the review panel).

## Start

1. Note the start time and the deadline. Every status line carries the elapsed time, such as `[12/45 min]`.
2. Create a branch (never `main` or `develop`) and an empty `sprint-events.json` at the project root.
3. Run Discover, or take the given brief.
4. Restate the goal in one sentence and the demo to show at the end.
5. Copy `skills/sprint/theme/` from the setup checkout into the project (for example `src/theme/`), for the story page and any UI.
6. Plan at most 3 vertical slices, each runnable on its own and each naming the acceptance criteria it delivers. Slice 1 is the thinnest end-to-end path (a walking skeleton).

## Discover: the requirements phase

The sprint starts by finding out what the client needs, on the clock. The user leads it in one of two modes:

- **Live.** The interviewer or stakeholder is the client and the user asks the questions. The AI may suggest questions and turn the user's notes into the document, but never invents a requirement the client did not state. An assumption is written as one, then confirmed or left open.
- **Practice.** The AI plays the client from a brief it keeps hidden: one the user has not read, or one it writes for the user's chosen stack. It answers in character and only what is asked. The hidden brief stays out of every file an agent can see until core complete, when the AI reveals the full list and the score (hidden criteria found out of the total). Missed criteria are not built afterwards.

The output is `REQUIREMENTS.md`: the client's goal, who uses it, numbered testable acceptance criteria (`AC-1`, `AC-2`, ...), assumptions marked confirmed or open, out of scope, and open questions. The client agrees to it, and it is the first commit ("Requirements agreed").

With a finished brief instead, discovery is skipped: the brief is copied into `REQUIREMENTS.md` marked "as given" and committed as "Requirements as given". A given brief is never presented as discovered.

**Traceability.** Each slice names its ACs, test names carry the AC id they prove (`AC-2: rejects an end time before the start`), and the sprint report maps each AC to its code and test. A change request mid-sprint updates `REQUIREMENTS.md` with when and why, and gets a decision: in scope or deferred.

## The events file

`sprint-events.json` records decisions, reviews and self-corrections as they happen, so the story is never rebuilt from memory. Each entry has a time read from the clock (ISO with offset), a `kind` (`requirement`, `decision`, `build`, `review`, `correction` or `milestone`) and a title. A `correction` also says what caught it (`caughtBy`), how it was fixed (`fix`) and the guard added (`guard`, such as a regression test). Something noticed late is written at the time it was noticed with `"late": true`, never back-dated. If the tests missed a defect a reviewer caught, the entry says so.

## The clock

| By (45-minute clock) | State |
|---|---|
| ~8 min | `REQUIREMENTS.md` agreed (or copied as given) and committed; the slice plan written |
| ~20 min | Slice 1 runs end to end and is committed (~15 min with a given brief) |
| Core done | The last slice is committed: the time is noted, and in practice mode the hidden list and score are revealed |
| T-10 | Feature freeze: no new slices or code rungs, only fixes to what exists |
| T-5 | Final diff read done, app run once, committed |

The marks scale with the clock. A slice that misses its mark loses scope; the mark does not move. At T-10, anything unfinished is reverted or left behind a clear "not done" note, never shipped half-wired.

## The loop, shrunk

- **Inline first:** the orchestrator does a slice itself when it takes under about ten tool calls.
- **One builder,** resumed for each slice so it keeps its context. The brief needs only items 1 to 5.
- **Pipelining:** while the builder works on the next slice, a Mid-tier refuter reviews the last slice from its commit, never from the working tree the builder is editing, reporting only must-fixes in at most 15 lines. Should-fixes are logged for the polish ladder.
- **One rework round** per slice. Whatever is left after it, the orchestrator fixes inline or cuts.
- **A commit per green slice,** so there is always a demoable state.
- **Smoke tests** that prove the demo; edge cases wait for the polish ladder, and a full suite runs only at the end, only if it takes under 2 minutes.

## Leftover time: the polish ladder

Finishing the slices early is not the end of the sprint: the time left goes into making the work presentable. The rungs are climbed in order, one commit each, so stopping at any rung leaves a demoable state. A rung that does not fit the project is skipped.

1. **Review fixes:** the refuters' logged should-fixes, each with a test.
2. **Edge-case tests:** the bad inputs and boundaries the refuters probed by hand.
3. **API and usage docs:** OpenAPI for a web API, `--help` for a command-line tool, or a `.http` file or curl demo.
4. **A small UI or mockup,** when it shows the work better, styled with the copied theme.
5. **README:** what it does, how to run and test it, the design decisions and what would come next.
6. **Sprint report:** requirements discovered or given, each AC mapped to code and test, the ACs met, the practice score, a timeline from `git log`, the refuters' verdicts, the self-corrections, what was cut, and a plain statement of how AI was used and who drove.

Polish never changes behaviour the brief defines unless a test covers it. Code rungs (1 to 4) get a refuter like a slice and stop at T-10; the docs-only rungs may be written between T-10 and T-5.

## The story page

The sprint report rung also produces `docs/story.html`, "How this was built". The orchestrator writes `story-meta.json` (title, clock, start, deadline, core-complete time, each AC with `met` or `not met`, tests passed, and the practice score), then runs:

```
node <setup>/skills/sprint/make-story.mjs --events sprint-events.json --meta story-meta.json --out docs/story.html
```

`make-story.mjs` checks every event and the meta, exits 1 naming the first bad field (such as `events[3].at`), and warns about a correction missing its `caughtBy`, `fix` or `guard`. The page loads nothing else, so it works opened from disk. It is styled with the shared theme in `skills/sprint/theme/`, whose README also describes a hidden look picker.

## Waived for the sprint

The board, the standards setup, scouts and researchers, marching-orders items 6 to 11, the Light/Full pre-PR review (run `/pre-pr-review` after the clock if the work will ship), the second rework round, the separate live-app builder, the cost log, the durable-rules question and the handoff doc.

## Never waived

- The orchestrator reads the final diff.
- The app runs once, for real, before the deadline.
- No commits to `main` or `develop`; PRs are drafts.
- Anything destructive or outward-facing is confirmed first.
- No migrations against a non-local database, and no secrets in the code.

## Finish

The sprint ends at T-5, not when the slices land. If every rung is done before T-5, it may end then, after the final diff read, the real run and the commit. The report is under 10 lines: what works, the ACs met out of the total, the practice score, the polish rungs done, what was cut, known defects, the branch and last commit, when the core was complete and the total elapsed time. It points to the package: whichever of the README, the sprint report, the story page and a UI exist.

## On a borrowed machine: the sprint kit

For an interviewer's laptop or any machine you do not own, `docs/interview-machine.md` walks Claude Code through installing a sprint kit in under 5 minutes and removing it afterwards. The starter prompt is in `docs/example-prompts.md`.

```
node <clone>/tools/orc.mjs install --tool claude-code --sprint-kit --home <home>
```

Without `--apply` it is a dry run. The kit is the roster agents, the generated rulebook, the `sprint` skill (so `/sprint` works), the Node git guard hook and a permission preset for the project's stack: its build, test, run and package-restore commands, and no git commands. `--stack dotnet`, `node` or `python` picks the preset; without it the stack is detected in the current folder. The preset rules run the project's own code with any flags, so they are for an exercise you trust, not a safety boundary. The kit leaves out the board, the cost log, the worklog and peon hooks, plugins, the status line and model and effort settings, and puts nothing personal on the machine. Everything goes under `<home>/.claude` and each replaced file is backed up. Afterwards, `uninstall --tool claude-code --home <home> --apply` removes the kit's files and `settings.json` entries and restores what it replaced; a kit file edited during the sprint is kept unless `--force` is added. Permission prompts cost minutes under a clock, so on your own machine pre-approve the stack's commands before a timed session; the [[Install And Quick Start]] page covers the `orc-permissions` skill.

Next: [[Cost Tracking]]
