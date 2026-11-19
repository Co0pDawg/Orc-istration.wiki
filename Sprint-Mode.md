Sprint mode is a timeboxed build: something working and reviewed inside a fixed clock, 45 minutes by default, such as a live AI-assisted interview exercise or a spike. It keeps the core of the build loop (a spec, a builder, an adversarial read, the orchestrator's own diff read) and drops the ceremony that dominates wall clock on normal tasks. The procedure is `orchestration/sprint.md`.

Why: in the cost logs, agent runs take 2 to 7 minutes each, but tasks take hours. One multi-slice task ran 3h 40m, most of it rework chains, a three-reviewer pre-PR stage and a long fix round. Sprint mode cuts those, not the agents.

## When it applies

Only when the user explicitly asks for a timeboxed build: "sprint mode", "a 45-minute sprint", "sprint 45 min", or the `sprint` skill in Claude Code. The number is the clock in minutes. A sprint as an iteration name ("put this in sprint 45") does not trigger it. It lasts for that one task. It overrides the `Orc orchestration: lite` and `Orc review: lite` modes, and on a `/start` run it skips Step 12 (the review panel).

## The clock

| By | State |
|---|---|
| Minute 0 to 5 | Goal and demo restated, at most 3 vertical slices planned, a branch created |
| ~15 min | Slice 1, the thinnest end-to-end path, runs and is committed |
| T-10 | Feature freeze: only fixes to what exists |
| T-5 | Final diff read done, app run once, committed |

A slice that misses its mark loses scope; the mark does not move. Every status line carries the elapsed time, such as `[12/45 min]`.

## The loop, shrunk

- **Inline first:** the orchestrator does a slice itself when it takes under about ten tool calls.
- **One builder,** resumed for each slice so it keeps its context. The brief needs only items 1 to 5.
- **Pipelining:** while the builder works on the next slice, a Mid-tier refuter reviews the last slice from its commit, reporting only must-fixes in at most 15 lines.
- **One rework round** per slice. Whatever is left after it, the orchestrator fixes inline or cuts.
- **A commit per green slice,** so there is always a demoable state.
- **Smoke tests** that prove the demo; a full suite only at the end, and only if it takes under 2 minutes.

## Waived for the sprint

The board, the standards setup, scouts and researchers, marching-orders items 6 to 10, the Light/Full pre-PR review (run `/pre-pr-review` after the clock if the work will ship), the second rework round, the separate live-app builder, the cost log, the durable-rules question and the handoff doc.

## Never waived

- The orchestrator reads the final diff.
- The app runs once, for real, before the deadline.
- No commits to `main` or `develop`; PRs are drafts.
- Anything destructive or outward-facing is confirmed first.
- No migrations against a non-local database, and no secrets in the code.

The finish is a report under 10 lines: what works, what was cut, known defects, the branch and last commit, and the elapsed time.

Next: [[Cost Tracking]]
