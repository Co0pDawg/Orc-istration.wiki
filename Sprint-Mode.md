Sprint mode is a timeboxed build: something working and reviewed inside a fixed clock, 45 minutes by default, such as a live AI-assisted interview exercise or a spike. It keeps the core of the build loop (a spec, a builder, an adversarial read, the orchestrator's own diff read) and drops the ceremony that dominates wall clock on normal tasks. The sprint delivers a package, not only a build: agreed requirements, the working app, and whatever polish the clock allows. You can follow it live on [[The Board]] while it runs. The procedure is `orchestration/sprint.md`.

Why: in the cost logs, agent runs take 2 to 7 minutes each, but tasks take hours. One multi-slice task ran 3h 40m, most of it rework chains, a three-reviewer pre-PR stage and a long fix round. Sprint mode cuts those, not the agents.

## When it applies

Only when the user explicitly asks for a timeboxed build: "sprint mode", "a 45-minute sprint", "sprint 45 min", or the `sprint` skill in Claude Code. The number is the clock in minutes. A sprint as an iteration name ("put this in sprint 45") does not trigger it. It lasts for that one task. It overrides the `Orc orchestration: lite` and `Orc review: lite` modes, and on a `/start` run it skips Step 12 (the review panel).

## The project folder

Before the clock starts, the sprint gets a place of its own, so you see its files and nothing else. A folder you named or opened for the sprint is used as it is. A new build started anywhere else gets a new folder with its own git repository. Work on an existing code base uses that repo, or a separate checkout of it when it is your own. When your app shows files per project (such as Orca), the folder is added there and you are asked to open a session in it, which runs the sprint and starts the clock.

## Start

1. Note the start time and the deadline. Every status line carries the elapsed time, such as `[12/45 min]`.
2. Create a branch (never `main` or `develop`) and start the sprint record (below). With a local board, you get its address and the sprint is live there.
3. Say who does the work: which model builds, which model reviews, and why.
4. Run Discover, or take the given brief and grill it.
5. Restate the goal in one sentence and the demo to show at the end.
6. Copy `orchestration/sprint/theme/` from the setup checkout into the project (for example `src/theme/`), for the story page and any UI.
7. Plan at most 3 vertical slices, each runnable on its own and each naming the acceptance criteria it delivers. Slice 1 is the thinnest end-to-end path (a walking skeleton).

## Discover: the requirements phase

The sprint starts by finding out what the client needs, on the clock. The user leads it in one of two modes:

- **Live.** The interviewer or stakeholder is the client and the user asks the questions. The AI may suggest questions and turn the user's notes into the document, but never invents a requirement the client did not state. An assumption is written as one, then confirmed or left open.
- **Practice.** The AI plays the client from a brief it keeps hidden: one the user has not read, or one it writes for the user's chosen stack. It answers in character and only what is asked. The hidden brief stays out of every file an agent can see until core complete, when the AI reveals the full list and the score (hidden criteria found out of the total). Missed criteria are not built afterwards.

The output is `REQUIREMENTS.md`: the client's goal, who uses it, numbered testable acceptance criteria (`AC-1`, `AC-2`, ...), assumptions marked confirmed or open, out of scope, and open questions. The client agrees to it, and it is the first commit ("Requirements agreed").

With a finished brief instead, discovery is skipped: the brief is copied into `REQUIREMENTS.md` marked "as given" and committed as "Requirements as given", then grilled. A given brief is never presented as discovered.

**Traceability.** Each slice names its ACs, test names carry the AC id they prove (`AC-2: rejects an end time before the start`), and the sprint report maps each AC to its code and test. A change request mid-sprint updates `REQUIREMENTS.md` with when and why, and gets a decision: in scope or deferred.

## Grill the brief

A finished brief still has gaps. Before any feature code, the AI reads it against how the domain normally works and asks one round of at most 4 questions, only those whose answer would change the code, each with a recommended answer. Work that no answer can change (the project skeleton, the install) starts in the background first, so the clock keeps moving. Skipping a question accepts the recommendation. In a live sprint, the questions meant for the interviewer are marked and worded to be read aloud. Answers go into `REQUIREMENTS.md` as settled decisions; smaller gaps become open assumptions.

## The sprint record

`orchestration/sprint/sprint-log.mjs` records the sprint as it happens, so the story is never rebuilt from memory. It is one command per moment, run by the orchestrator only:

| Command | Records |
|---|---|
| `start` | The title, clock, kind (`build` or `bug-hunt`) and branch |
| `acs`, `met`, `unmet` | The requirements from `REQUIREMENTS.md`, and which are met |
| `item` | A slice or a bug, its stages and its commit; `--cut --note <why>` for one dropped |
| `event` | A `requirement`, `decision`, `build`, `review`, `correction` or `milestone` |
| `tests` | Passed and total |
| `core`, `hidden` | Core complete, then the practice score (refused before core complete) |
| `finish` | The end; later writes are refused |
| `sync` | Sends the record to the board again |

It writes `sprint-events.json` and `story-meta.json` in the project root, or in the folder `--dir` names, and stamps every entry from the clock. A `correction` also says what caught it (`--caught-by`), how it was fixed (`--fix`) and the guard added (`--guard`, such as a regression test). Something noticed late takes `--late`, never a back-dated time. If the tests missed a defect a reviewer caught, the entry says so. `--stdin` takes the text as JSON, for quotes and backticks a shell would change.

### Live on the board

When `~/.orc/config.json` names a local board, each command also updates it: a session with the clock, the requirements met, the tests and the catches, and one card per slice or bug. The **Timeline** button on [[The Board]] shows the main moments, with "Found bug" for each correction.

The local files are the source of truth and the board is a copy, so a board problem never holds up the sprint: the record is saved, one line says the board was not updated, and the next command that reaches the board brings it up to date. A board that hangs or fails slowly is left alone for two minutes. With no board, only the files are written.

## The clock

| By (45-minute clock) | State |
|---|---|
| ~8 min | `REQUIREMENTS.md` agreed and committed (a given brief: copied and grilled by ~5 min); the slice plan written |
| ~20 min | Slice 1 runs end to end and is committed (~15 min with a given brief) |
| Core done | The last slice is committed: the time is noted, and in practice mode the hidden list and score are revealed; then the walkthrough, and the polish ladder starts |
| T-10 | Feature freeze: no new slices or code rungs, only fixes to what exists |
| T-5 | Walkthrough up to date, final diff read done, app run once, committed |

The marks scale with the clock. A slice that misses its mark loses scope; the mark does not move. At T-10, anything unfinished is reverted or left behind a clear "not done" note, never shipped half-wired.

## The walkthrough

The agents can finish long before you understand the result, and you are the one who has to explain it. As soon as the core is complete, the orchestrator writes `WALKTHROUGH.md` from the committed code and shows it in the chat in full: a one-minute summary, one run followed with real values, the 2 to 4 focus points where a mistake would cost the most (with `file:line`), the catches, the decisions, the limits, and how to see it yourself. It takes about 5 minutes to read. It then offers 3 questions to check that it landed. Practice questions and coaching stay in the chat, never in the file.

## The loop, shrunk

- **Inline first:** the orchestrator does a slice itself when it takes under about ten tool calls.
- **One builder,** resumed for each slice so it keeps its context. The brief needs only items 1 to 5.
- **Pipelining:** while the builder works on the next slice, a Mid-tier refuter reviews the last slice from its commit, never from the working tree the builder is editing, reporting only must-fixes in at most 15 lines. Should-fixes are logged for the polish ladder.
- **A reviewer on another tool (optional):** `sprint.reviewer` in `~/.orc/config.json`, such as `{ "tool": "codex", "model": "<model>" }`, sends the reviews there. If that run cannot start, times out or returns no verdict, the in-session refuter reviews instead and you are told why.
- **One rework round** per slice. Whatever is left after it, the orchestrator fixes inline or cuts.
- **A commit per green slice,** so there is always a demoable state.
- **Smoke tests** that prove the demo; edge cases wait for the polish ladder, and a full suite runs only at the end, only if it takes under 2 minutes.

## Leftover time: the polish ladder

Finishing the slices early is not the end of the sprint: the time left goes into making the work presentable. The rungs are climbed in order, one commit each, so stopping at any rung leaves a demoable state. A rung that does not fit the project is skipped.

1. **Review fixes:** the refuters' logged should-fixes, each with a test.
2. **Edge-case tests:** the bad inputs and boundaries the refuters probed by hand.
3. **Break it on purpose** (mutation testing): 10 to 20 single-line changes to the rules that guard money, data, access and concurrency, each in a throwaway copy. A change no test notices is a gap.
4. **Test it from outside:** generated requests against a web API's own schema, or one end-to-end run of a UI's main flow.
5. **API and usage docs:** OpenAPI for a web API, `--help` for a command-line tool, or a `.http` file or curl demo.
6. **A small UI or mockup,** when it shows the work better, styled with the copied theme.
7. **README:** what it does, how to run and test it, the design decisions and what would come next.
8. **Sprint report:** requirements discovered or given, each AC mapped to code and test, the ACs met, the practice score, a timeline from `git log`, the refuters' verdicts, the self-corrections, what was cut, and a plain statement of how AI was used and who drove.
9. **The review panel,** only with 30 minutes or more left and your yes, since it is the most expensive rung. It starts after rung 4 and runs while the docs rungs are written.

Polish never changes behaviour the brief defines unless a test covers it. Code rungs (1 to 6) get a refuter like a slice and stop at T-10; the docs-only rungs may be written between T-10 and T-5.

## The story page

`docs/story.html`, "How this was built", is an optional export of the sprint record, for a reader who cannot see your board (an interviewer, someone reading the repo), when there is no board, or when you ask for it. Run it after `finish`:

```
node <setup>/orchestration/sprint/make-story.mjs --events sprint-events.json --meta story-meta.json --out docs/story.html
```

`make-story.mjs` checks every event and the meta, exits 1 naming the first bad field (such as `events[3].at`), and warns about a correction missing its `caughtBy`, `fix` or `guard`. The page loads nothing else, so it works opened from disk. It is styled with the shared theme in `orchestration/sprint/theme/`, whose README also describes a hidden look picker.

## Bug hunt: a sprint in an existing code base

Ask for "a 60-minute bug hunt sprint" when the job is to trace and fix bugs in code that already exists, such as an interview round on a legacy code base. The procedure is `orchestration/sprint/bug-hunt.md`; everything on this page still holds except what that file replaces.

1. **Baseline.** Check what the app and its tests connect to before running anything, and point it at local or throwaway services. Then build, run the existing tests and record what was already red.
2. **Map and rank.** Half a page on how the code flows, then the bugs ordered by the harm they do. You confirm the order.
3. **One bug at a time.** Reproduce it, trace the root cause, and get your confirmation of the cause before any fix. Then a failing test, the smallest fix, a search for the same mistake elsewhere, and one commit. A bug that will not reproduce within about an eighth of the clock is parked.
4. **End-to-end tests** for the bugs a user would see, each confirmed able to fail.

| By | 45 min | 60 min | 90 min | State |
|---|---|---|---|---|
| a fifth | 9 | 12 | 18 | Baseline recorded, map written, bugs ranked |
| 70% | 31 | 42 | 63 | Last bug fixed and committed; no new bug after this |
| five sixths | 37 | 50 | 75 | Freeze: reviews and end-to-end tests in, then a full run |
| T-5 | 40 | 55 | 85 | Final diff read, app run once, `NOTES.md` up to date |

Up to 3 debuggers can trace other bugs read-only in the meantime; each returns a lead, which stays a lead until it is reproduced. Fixes are made one at a time, and each is reviewed from its commit. One `NOTES.md` (the map, the bug table, baseline against final run, what was left alone) replaces `REQUIREMENTS.md`, `WALKTHROUGH.md` and the sprint report; you still go through each fix together in the chat. The sprint record is kept outside the repo, under `~/.orc/sprints/`, because the repo belongs to someone else, and the board shows one card per bug. The theme is skipped, and the story page is optional.

## Waived for the sprint

The full board protocol (the sprint record replaces it), the standards setup, scouts and researchers, marching-orders items 6 to 11, the Light/Full pre-PR review (run `/pre-pr-review` after the clock if the work will ship, or as the ladder's last rung), the second rework round, the separate live-app builder, the cost log, the durable-rules question and the handoff doc.

## Never waived

- The orchestrator reads the final diff.
- You get the walkthrough, even when the core finishes late.
- The app runs once, for real, before the deadline.
- No commits to `main` or `develop`; PRs open as drafts.
- Anything destructive or outward-facing is confirmed first.
- No migrations against a non-local database, and no secrets in the code.

## Finish

The sprint ends at T-5, not when the slices land. If every rung is done before T-5, it may end then, after the final diff read, the real run and the commit. The report is under 10 lines: what works, the ACs met out of the total, the practice score, the polish rungs done, what was cut, known defects, the branch and last commit, when the core was complete and the total elapsed time. It points to the package: the walkthrough and whichever of the README, the sprint report, the story page and a UI exist. `finish` closes the record, and the board shows the sprint as Done.

## On a borrowed machine: the sprint kit

For an interviewer's laptop or any machine you do not own, `docs/interview-machine.md` walks Claude Code through installing a sprint kit in under 5 minutes and removing it afterwards. The starter prompt is in `docs/example-prompts.md`.

```
node <clone>/tools/orc.mjs install --tool claude-code --sprint-kit --home <home>
```

Without `--apply` it is a dry run. The kit is the roster agents, the generated rulebook, the three review commands, the `sprint` skill (so `/sprint` works), the Node git guard hook and a permission preset for the project's stack: its build, test, run and package-restore commands, and no git commands. `--stack dotnet`, `node` or `python` picks the preset; without it the stack is detected in the current folder. The preset rules run the project's own code with any flags, so they are for an exercise you trust, not a safety boundary. The kit leaves out the board, the cost log, the worklog and peon hooks, plugins, the status line and model and effort settings, and puts nothing personal on the machine. Everything goes under `<home>/.claude` and each replaced file is backed up. Afterwards, `uninstall --tool claude-code --home <home> --apply` removes the kit's files and `settings.json` entries and restores what it replaced; a kit file edited during the sprint is kept unless `--force` is added. Permission prompts cost minutes under a clock, so on your own machine pre-approve the stack's commands before a timed session; the [[Install And Quick Start]] page covers the `orc-permissions` skill.

Next: [[Cost Tracking]]
