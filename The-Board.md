The board is a live status page for orchestrated work: one block per session, with an activity log and one card per task moving through its stages. The person running the agents can see what each agent is doing, what it last reported and how long it has been quiet, without reading transcripts.

The page code lives in [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard) (the page is named Orc-istrator). The page only reads; the orchestrator and its agents write the data.

## What it shows

![The board in its Sleek skin: a session with its activity log on the left and task cards showing stages and progress lines, using demo data](https://raw.githubusercontent.com/Co0pDawg/Orc-Dashboard/main/docs/screenshots/board-sleek.png)

- A session block per orchestrated task, with its status, its current step and an activity log of dispatches and reports.
- A card per task, with its stages (for example Build, Refute, Commit), the agent working it, its last progress lines, its note, tokens and commit.
- A **Timeline** button on the activity log. It switches every log to its main moments, each with a badge such as "Builder started", "Refuter found 3" or "Found bug". A line the page cannot place is a note behind "Show N notes".
- A sprint panel for a timed build or bug hunt: the clock, requirements met, tests passing and the mistakes caught on the way (see [[Sprint Mode]]).
- Token totals: the day's in the top bar (each card counts once, on the day it was last updated) and each session's in its header.
- A "quiet" timer since the newest event or progress line, which turns amber after 45 minutes.
- Two skins: Sleek (light and dark) and 1337 (a terminal screen), with built-in color themes and a theme editor (Settings > Customize colors).

![The same board in the 1337 terminal skin, using demo data](https://raw.githubusercontent.com/Co0pDawg/Orc-Dashboard/main/docs/screenshots/board-leet.png)

Session search finds any session on any day:

![Session search popover listing matching sessions, using demo data](https://raw.githubusercontent.com/Co0pDawg/Orc-Dashboard/main/docs/screenshots/search.png)

## Two backends

| Backend | Address | Who can write | How |
|---|---|---|---|
| Artifact | a private claude.ai artifact URL | Claude Code only | The ArtifactData tool, pinned with `if_version` |
| Local | `http://localhost:8377/` | Any tool that runs a shell | `node <board repo>/local/board.js` |

A machine picks its backend by the Board line `install` writes into the rulebook, from `board.url` (and `board.repo` for a local board) in `~/.orc/config.json` or from `--board` (the old `board.local.md` file is retired). `install --apply` saves that board for the tool, so a later `config.json` change reaches an installed tool only with `--board` or `--no-board`. Both take the same data, and `export` and `import` move it between them. On Claude Code only roles with every capability (builder, debugger) keep the ArtifactData tool, so on the artifact backend the orchestrator moves the refuter's stage. The local server binds 127.0.0.1, rejects foreign `Host` headers and requires a custom header on every write, so another web page cannot write to it.

## Data model

| Collection | One document per | Main fields |
|---|---|---|
| `sessions/<date>-<project>-<slug>` | orchestrated task | title, ticket, branch, status, started, updated, now, completed, ado, github, pr, sprint, events[] |
| `cards/<id>` | task or builder round | session, order, title, agent, stages[], progress[], note, tokens, commit |
| `timeline/<yyyy-MM-dd>` | day (Time page) | events, blocks, notes; written only by the worklog sync |

`stages` is an array of `{label, state, started}` with state `done`, `active`, `rework`, `pending` or `skipped`. `progress` is a list of `{at, text}` lines posted by agents; each refuter round adds one that begins `verdict ACCEPT` or `verdict REWORK`, which `costlog` and `stats` count (see [[Cost Tracking]]). A session's `github` (`"owner/repo"`) makes its ticket and task links open GitHub issues instead of Azure DevOps work items; `pr` is `{id, url, status}` for the PR, with status `draft` or `ready`.

Every `at` and `started` comes from the clock at the moment of the write (`date -Iseconds`), never an estimate: estimated times once ran 30 minutes ahead.

## When the board is written

| Moment | Who writes | What |
|---|---|---|
| Start | orchestrator | The session doc and one card per task, in one batch |
| Dispatch | orchestrator, agent | The card's agent; an event naming the card; the agent turns its stage active |
| Check-in, heartbeat | orchestrator | A sub-line on the dispatch event when something changed |
| Report | agent, orchestrator | The stage turns done or rework, the note is set; the orchestrator sets tokens and logs the outcome |
| Bug found | orchestrator | An event with `--kind correction`, which the Timeline shows as "Found bug" |
| Commit, PR opened | orchestrator | The card's commit; the session's PR and its status |
| Finish | orchestrator | Status Done, `completed`, a closing event |

Agents write only their own card: progress lines, note and the one stage their brief names. The session doc and `tokens` are orchestrator work. A failed board write is reported once and never blocks the task.

The authority is the ["Writing protocol" section of the Orc-Dashboard README](https://github.com/Co0pDawg/Orc-Dashboard#writing-protocol-the-orchestrator-and-its-agents). This table is a summary.

In Claude Code and Antigravity, `install` generates the `board` skill (from `orchestration/board.md`), which walks these writes for either backend: the times from the clock and the pinned versions. On Claude Code's artifact backend the orchestrator writes the refuter's stage, since a refuter's tools cannot reach that board; on a local board the refuter writes its own card.

## Running it locally

```
node local/board.js serve
node local/board.js help
```

Open http://localhost:8377/. Any other CLI command starts the server by itself when nothing answers (`--no-start` turns that off). The port is `--port`, else `ORC_BOARD_PORT`, else 8377; the data folder is `ORC_BOARD_DATA`, else `~/.orc-board/data`. `node tools/orc.mjs costlog` drafts a cost record from a session (see [[Cost Tracking]]).

Next: [[Supported Tools]]
