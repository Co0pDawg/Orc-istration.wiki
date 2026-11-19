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
- **Why:** the repo is designed to be checked out as `~/.claude`, so Claude Code reads the checked-in `CLAUDE.md`, `agents/*.md` and generated `commands/*.md` directly. `check` regenerates them and fails if they drift from the sources. (`CONTRIBUTING.md`, `tools/orc.mjs`)

## A rulebook size cap

- **Alternative:** let the rulebook grow.
- **Why:** Antigravity reads at most 24,000 bytes of rules. The incident notes behind each rule moved to `docs/rulebook-notes.md` to stay under it, and `check` fails over the cap and warns under 1,000 bytes of headroom. (`docs/rulebook-notes.md`, `tools/orc.mjs`)

## The installer refuses hand-written files

- **Alternative:** overwrite whatever is at the target path.
- **Why:** a user's own rules file must not be lost. `install` replaces only files it generated, requires `--force` (with a backup) for anything else, and deletes only an untouched file it installed for a role that no longer exists. (`tools/orc.mjs`)

## Full test suites run once, at the end

- **Alternative:** each builder and refuter runs the full suite.
- **Why:** on one loop about three of seven hours went to re-running suites. Builders run filtered tests; the orchestrator runs each full project once after the fix round. (`docs/rulebook-notes.md`)

## A Light pre-PR review tier

- **Alternative:** the full review panel on every change.
- **Why:** review took about a third of agent tokens, and on seven refuter-accepted, test-only changes the full panel found one doc-wording issue and otherwise nits. Changes with product code still get Full. (`docs/rulebook-notes.md`)

## Inline accept of a small rework

- **Alternative:** a fresh refuter after every REWORK round.
- **Why:** when the must-fixes were two missing tests and one path guard, rerunning the tests and both surviving mutants proved the fix and saved about 175k tokens. (`docs/rulebook-notes.md`)

## Review leads are verified, never dropped

- **Alternative:** explorers report only what they are sure of, or ask doubts as questions.
- **Why:** a lead costs one verification; a dropped real defect ships. Leads go to the owning explorer or a verifier, and a refuted one leaves the report. (`review/contract.md`, `review/PROCEDURE.md`)

## Workflows read the target repo's settings

- **Alternative:** one copy of each workflow per repo, with its commands written in.
- **Why:** a workflow is written once and reads the tracker, base branch and commands from the repo's Project settings, then git, then one question; a step missing a setting stops and names it. (`workflows/README.md`)

## The checkout is found at run time

- **Alternative:** write this machine's path into the generated commands.
- **Why:** generated files are checked in and shared, so they carry no machine path. The commands, skills and procedures look for `ORC_HOME`, then the rulebook's "Setup checkout" line, then `~/.claude`, which also lets a development clone serve as the setup. (`adapters/claude-code.mjs`, `orchestration/standards.md`)

## Standards come from a cited archive, and never overwrite edits

- **Alternative:** hand-written standards per repo, or a generator that overwrites.
- **Why:** each archive rule is paraphrased and cited to a primary source, with no company names, since the archive is public. `apply` refuses an edited or hand-written file, or one whose stacks it would drop, unless forced, and then keeps a backup. (`CONTRIBUTING.md`, `orchestration/standards.md`)

## Sprint mode cuts ceremony, not agents

- **Alternative:** the normal loop under a clock.
- **Why:** agent runs take minutes, but one multi-slice task took 3h 40m, mostly rework chains, a review stage and a long fix round. Sprint mode waives those for one task and keeps the diff read and a real run. (`orchestration/sprint.md`)

## Local board writes go through one CLI with JSON on stdin

- **Alternative:** agents call the HTTP API or write files directly.
- **Why:** quoting JSON on a PowerShell command line is unreliable, so the CLI reads it from `--stdin`. `append` is atomic in the server, so progress lines need no version pin. (Orc-Dashboard `README.md`, "Local board")

## The local board server is localhost-only

- **Alternative:** listen on all interfaces, or allow cross-origin writes.
- **Why:** to block other web pages and DNS rebinding. The server binds 127.0.0.1, rejects foreign `Host` headers, requires a custom header on every write, and sends no CORS headers. (Orc-Dashboard `README.md`, "Local board")

Next: [[Limits And Roadmap]]
