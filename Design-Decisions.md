# Design Decisions

Each entry gives a decision, the alternative it was weighed against, and why. The file named at the end of each entry holds the recorded reason, or the code whose behaviour shows it.

## Scouts return locations only

- **Alternative:** let the cheap agent read and summarise code.
- **Why:** in the first cost review, scouts were half marginal, from overlapping briefs and design questions sent to a locator. Locations let the expensive model open only what matters. (`orchestration/README.md`, `roles/scout.md`)

## A separate refuter instead of self-review

- **Alternative:** the builder checks its own work.
- **Why:** the builder role says it does not review its own work. The refuter starts from the diff, reruns the tests and treats "done" as a claim. Refuters earned in 6 of 7 runs in the first review. (`roles/builder.md`, `roles/refuter.md`, `orchestration/README.md`)

## Tiers instead of model names

- **Alternative:** name a model in each role file.
- **Why:** one role file serves seven tools with different model lists. `models.json` maps tiers per tool, and `models.local.json` lets each machine use the ids its account has. (`models.json`, `adapters/*.notes.md`)

## Generated agent files are checked in

- **Alternative:** generate them at install time only.
- **Why:** the repo is designed to be checked out as `~/.claude`, so Claude Code reads the checked-in `CLAUDE.md` and `agents/*.md` directly. `check` regenerates them and fails if they drift from the sources. (`AGENTS.md`, `tools/orc.mjs`)

## A rulebook size cap

- **Alternative:** let the rulebook grow.
- **Why:** Antigravity reads at most 24,000 bytes of rules. The incident notes behind each rule moved to `docs/rulebook-notes.md` to stay under it, and `check` fails over the cap and warns under 1,000 bytes of headroom. (`docs/rulebook-notes.md`, `tools/orc.mjs`)

## The installer refuses hand-written files

- **Alternative:** overwrite whatever is at the target path.
- **Why:** a user's own rules file must not be lost. `install` replaces only files it generated, requires `--force` (with a backup) for anything else, and never deletes. (`tools/orc.mjs`)

## Full test suites run once, at the end

- **Alternative:** each builder and refuter runs the full suite.
- **Why:** on one loop about three of seven hours went to re-running suites. Builders run filtered tests; the orchestrator runs each full project once after the fix round. (`docs/rulebook-notes.md`)

## A Light pre-PR review tier

- **Alternative:** the full review panel on every change.
- **Why:** review took about a third of agent tokens, and on seven refuter-accepted, test-only changes the full panel found one doc-wording issue and otherwise nits. Changes with product code still get Full. (`docs/rulebook-notes.md`)

## Local board writes go through one CLI with JSON on stdin

- **Alternative:** agents call the HTTP API or write files directly.
- **Why:** quoting JSON on a PowerShell command line is unreliable, so the CLI reads it from `--stdin`. `append` is atomic in the server, so progress lines need no version pin. (Orc-Dashboard `README.md`, "Local board")

## The local board server is localhost-only

- **Alternative:** listen on all interfaces, or allow cross-origin writes.
- **Why:** to block other web pages and DNS rebinding. The server binds 127.0.0.1, rejects foreign `Host` headers, requires a custom header on every write, and sends no CORS headers. (Orc-Dashboard `README.md`, "Local board")

Next: [[Limits And Roadmap]]
