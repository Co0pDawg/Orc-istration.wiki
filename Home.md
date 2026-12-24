# Orc-istration

Orc-istration is a method and toolkit for running a team of AI coding agents the way a lead runs a small engineering team. One orchestrator plans and reviews, cheap agents search, expensive agents build, and an adversarial reviewer tries to break each built change before a person sees it.

## What it is

- **The orchestrator** is the main chat session. It writes specs, dispatches agents, reads their reports and makes the judgment calls. It does not do bulk reading or bulk editing itself.
- **A subagent** is a separate agent the orchestrator starts with a written brief. It works in its own context and returns a short report.
- **A tier** (Low, Mid, High) says how capable, and how costly, a subagent's model is. Each tool maps tiers to its own models.
- **The marching orders** are the eleven-item brief every dispatch carries.
- **The refuter** is the reviewer whose task is to prove a change wrong.
- **The board** is a live status page with one card per task.
- **The review panel** is the Full pre-PR review: read-only explorer agents run checklists over the diff.
- **The setup checkout** is the standalone Orc-istration clone on a machine, which installs into each tool's home folder.

One tool-neutral rulebook (`core/AGENTS.md`) and eleven role files (`core/roles/*.md`: five core roles and six review-panel roles) are turned into native agent files for seven tools by `tools/orc.mjs`. Around the loop sit portable workflows (take a ticket, open a draft PR, fix CI), per-repo coding standards, and a timeboxed sprint mode with a one-command kit for a borrowed machine. It is MIT-licensed.

## The loop at a glance

```mermaid
flowchart LR
  S["Scout: locations"] --> O
  R["Researcher: cited facts"] --> O
  O["Orchestrator writes spec"] --> B["Builder implements"]
  B --> F["Refuter tries to break it"]
  F -- "REWORK" --> B
  F -- "ACCEPT" --> D["Orchestrator reads diff"]
  D --> P["Pre-PR review"]
  P --> PR["Pull request"]
```

## Start here

- **Two minutes, want the idea:** [[How It Works]], then [[Review And Quality]] and [[Review Panel]].
- **Want to know what it costs and whether it pays off:** [[Cost Tracking]].
- **Want to try it:** [[Install And Quick Start]], then [[Supported Tools]] and [[Repo Standards]].
- **Want to know what stops an agent committing to `main`:** [[The Git Guard]].
- **Want to use it on a team's tickets:** [[Workflows]].
- **Building against a clock:** [[Sprint Mode]].
- **Want to write briefs for agents:** [[Marching Orders]] and [[The Roster]].
- **Want the reasoning behind the rules:** [[Design Decisions]] and [[Limits And Roadmap]].

## Page index

| Page | What it covers |
|---|---|
| [[How It Works]] | The orchestrator's role, the tiers, the build loop, what "done" means |
| [[The Roster]] | The five core roles and the six review-panel roles: what each does and must not do |
| [[Marching Orders]] | The eleven-item brief, why each item exists, the untrusted-content rule, a worked example |
| [[Review And Quality]] | Adversarial review, mutation checks, pre-PR review tiers |
| [[Review Panel]] | The Full review: explorers, lanes, leads, finding verification, run logs, calibration, the regression corpus, metrics |
| [[The Board]] | The live status board: what it shows, its backends and data model |
| [[Supported Tools]] | The seven tools: generated files, model mapping, gaps, verification |
| [[Install And Quick Start]] | Exact commands to build, check and install, the hook scripts, the sprint kit and fewer permission prompts |
| [[Shared State And Routing]] | `~/.orc/config.json`, `~/.orc/models.json`, routed `dispatch`, `doctor`, `sync` / `--all`, the `setupCheckout` guard and `~/.orc/log` |
| [[The Git Guard]] | The hook that denies or asks on risky git commands: what it reads, what it misses |
| [[Repo Standards]] | `STANDARDS.md`: the cited archive, design principles for every project, the setup, how builders and refuters use it |
| [[Workflows]] | `/start`, `/grill`, `/draft-pr`, `/peer-review`, `/create`, `/fix-ci`, the tracker helper and helper commands |
| [[Bench And Queue]] | The Claude Code replay benchmark (`bench`) and unattended GitHub issue queue (`queue`), guard rails and dry-run defaults |
| [[Sprint Mode]] | A timeboxed build: requirements, slices, the polish ladder, the live view on the board, the bug hunt for existing code, what it waives, and the sprint kit |
| [[Cost Tracking]] | The cost log, statistics across tasks (`orc stats`), value labels, the first review and the anomaly log |
| [[Design Decisions]] | Decisions, the alternatives, and why |
| [[Limits And Roadmap]] | What is not verified and what is not done |

## Repositories

- [Orc-istration](https://github.com/Co0pDawg/Orc-istration): the rulebook, roles, adapters, generator, review panel, workflows and standards archive.
- [Orc-Dashboard](https://github.com/Co0pDawg/Orc-Dashboard): the board page (named Orc-istrator) and its local backend.

Next: [[How It Works]]
