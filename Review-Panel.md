The review panel is the Full pre-PR review: read-only explorer agents run checklists over a branch diff, a verifier settles what they could not, and the orchestrator writes one report and a run log. It is tool-neutral; `review/PROCEDURE.md` in the repo is the procedure and the authority.

## Terms

- **A lane** is one checklist in `review/lanes/`, such as `code-reviewer` or `silent-failure-hunter`.
- **An explorer** is a read-only agent that runs one or more lanes in a single pass.
- **A finding** is a defect or improvement the explorer verified against the code. **A lead** is a suspected defect it could not settle; it is never dropped for doubt. **A question** asks the author about intent, never "is this a bug?".
- **The run log** is one file per review with a row per finding, kept in the reviewed repo's `.orc/reviews/`.

## The agents

| Explorer | Tier | Lanes |
|---|---|---|
| `review-code-explorer` | High | code-reviewer (always), architecture-reviewer, type-design-analyzer, code-simplifier |
| `review-failure-explorer` | High | silent-failure-hunter |
| `review-docs-explorer` | High | comment-analyzer |
| `review-checklist-explorer` | Mid | pr-test-analyzer, ui-test-reviewer, secondary-artifacts, ticket-coverage |
| `review-design-explorer` | High | architecture-reviewer, type-design-analyzer, code-simplifier (large diffs only) |
| `review-verifier` | High | Settles leads and reviews severity |

All six are read-only roles in `roles/review-*.md`, generated and installed with the five core roles. `review/selection.md` picks the lanes from the changed files; scope keywords (`code`, `errors`, `comments`, `types`, `tests`, `simplify`, `ui`, `arch`, `secondary`, `tickets`) narrow them.

The grouping follows the diff size. On a small diff (15 files or fewer and 300 changed lines or fewer) the comment lane runs inside the code explorer. On a large diff (60 files or more, or 2,000 changed lines or more) the design lanes move to `review-design-explorer`, so the code explorer spends its pass on correctness and security.

## A run, step by step

1. **Scope.** Fetch the base, take the diff, and stop if the branch is already merged. A ticket brief, if given, becomes the intent.
2. **Lanes.** Select lanes and group them into explorers.
3. **Agents.** Ask which tiers to use (default: each role's own tier, with `review-checklist-explorer` raised to High when the `ui-test-reviewer` lane is selected), then launch the explorers in parallel, staged under the three-High-tier cap.
4. **Leads.** Each lead goes back to the explorer that owns its lane, or to one `review-verifier` batch. It comes back CONFIRMED, PLAUSIBLE or REFUTED; refuted leads leave the report.
5. **Severity review.** The verifier reads every suggestion, nit and question and may raise one. It never lowers or drops an item.
6. **Report.** One report with must-fix, warning, suggestion and question sections, ticket coverage and a verdict. The review is static: it does not build or run tests.
7. **Run log and metrics.** Write the run log, then capture metrics.
8. **Verdicts.** As the session fixes or rejects each finding, its row gets `confirmed`, `false-positive` or `wont-fix`, with the reason.

**Lite mode** runs the same agents, all on the Mid tier. It is on with the `lite` argument or the line `Orc review: lite` in the developer's rulebook. A diff in an extra-scrutiny area (payment, admin, authentication and the like) always runs full.

Stack-specific checks come from the reviewed repo's own `REVIEW.md`, or the file its rulebook names. Without one, the lanes skip those checks.

## Calibration

`node tools/orc.mjs calibration` reads the run logs and prints precision per lane: confirmed divided by confirmed plus false positives, shown from 5 such verdicts. A lane is flagged under 0.6 precision (`--min-precision`) or at 3 or more false positives. After 20 new triaged verdicts, or a lane's third false positive, the session offers to run the calibration report, which proposes lane fixes and waits for approval. The format is `review/calibration.md`.

## Metrics

`node tools/orc.mjs metrics capture` reads a Claude Code session transcript after the run and writes one JSON report of tokens, context and outcomes to `.orc/metrics/`; `metrics report` aggregates them. Reports keep only repo-relative paths and a hashed developer id, and never store prompt text, file contents or agent reports. Other tools write no transcript in that shape, so metrics are Claude Code only (`review/metrics.md`).

## Running it

In Claude Code: `/pre-pr-review [branch] [base] [scope keywords] [lite|full]`, `/review-verdict` and `/calibration-report`. `sync` generates these three into `commands/`. They find the setup checkout through the `ORC_HOME` environment variable, else the rulebook's "Setup checkout (this machine)" line, else `~/.claude`. On other tools, the orchestrator follows `review/PROCEDURE.md` by hand.

Next: [[The Board]]
