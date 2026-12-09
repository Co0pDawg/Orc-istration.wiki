The review panel is the Full pre-PR review: read-only explorer agents run checklists over a branch diff, a verifier settles what they could not, and the orchestrator writes one report and a run log. It is tool-neutral; `review/PROCEDURE.md` in the repo is the procedure and the authority.

## Terms

- **A lane** is one checklist in `review/lanes/`, such as `code-reviewer` or `silent-failure-hunter`.
- **An explorer** is a read-only agent that runs one or more lanes in a single pass.
- **A finding** is a defect or improvement the explorer verified against the code. **A lead** is a suspected defect it could not settle; it is never dropped for doubt. **A question** asks the author about intent, never "is this a bug?".
- **Finding verification** is the verifier's check of the explorers' `issue:` and `warning:` findings against the code, before anyone fixes them.
- **A runtime check** is a lead or finding that only a running app can settle, listed with steps for whoever runs the app.
- **The run log** is one file per review with a row per finding, kept in the reviewed repo's `.orc/reviews/`.

## The agents

| Explorer | Tier | Lanes |
|---|---|---|
| `review-code-explorer` | High | code-reviewer (always), architecture-reviewer, type-design-analyzer, code-simplifier |
| `review-failure-explorer` | High | silent-failure-hunter |
| `review-docs-explorer` | High | comment-analyzer |
| `review-checklist-explorer` | Mid | pr-test-analyzer, ui-test-reviewer, secondary-artifacts, ticket-coverage |
| `review-design-explorer` | High | architecture-reviewer, type-design-analyzer, code-simplifier (large diffs only) |
| `review-verifier` | High | Settles leads, verifies findings and reviews severity |

All six are read-only roles in `core/roles/review-*.md`, generated and installed with the five core roles. `review/selection.md` picks the lanes from the changed files; scope keywords (`code`, `errors`, `comments`, `types`, `tests`, `simplify`, `ui`, `arch`, `secondary`, `tickets`) narrow them.

The grouping follows the diff size. On a small diff (15 files or fewer and 300 changed lines or fewer) the comment lane runs inside the code explorer. On a large diff (60 files or more, or 2,000 changed lines or more) the design lanes move to `review-design-explorer`, so the code explorer spends its pass on correctness and security.

## A run, step by step

1. **Scope.** Fetch the base, take the diff, and stop if the branch is already merged. A ticket brief, if given, becomes the intent.
2. **Lanes.** Select lanes and group them into explorers.
3. **Agents.** Ask which tiers to use (default: each role's own tier, with `review-checklist-explorer` raised to High when the `ui-test-reviewer` lane is selected), then launch the explorers in parallel, staged under the three-High-tier cap.
4. **Leads.** Each lead goes back to the explorer that owns its lane, or to one `review-verifier` batch. It comes back CONFIRMED, PLAUSIBLE or REFUTED; refuted leads leave the report.
5. **Finding verification.** Before severity review, every `issue:` and `warning:` finding that a verifier or owning explorer has not already settled goes to `review-verifier` in findings mode, in one batch. `CONFIRMED` findings stay, `PLAUSIBLE` ones stay tagged `(plausible)`, and a raise moves a finding to its new severity section. A `REFUTED` finding leaves the severity sections and moves to **Refuted by verification** in the report, with the verifier's quoted evidence, so the developer can overrule a wrong refutation. The step is skipped when there are no issues or warnings.
6. **Severity review.** The verifier reads every suggestion, nit and question and may raise one. It never lowers or drops an item.
7. **Report.** One report with must-fix, warning, suggestion and question sections, ticket coverage and a verdict, plus **Runtime checks**, **Refuted by verification** and a `Verification:` line when they are not empty. The review is static: it does not build or run tests, and the panel never runs the app. The developer, or the calling workflow's live step, runs the runtime checks and records each result in the run log's `## Runtime checks` table.
8. **Run log and metrics.** Write the run log, then capture metrics. Refuted findings get their own rows, already set to `false-positive`.
9. **Verdicts.** As the session fixes or rejects each finding, its row gets `confirmed`, `false-positive` or `wont-fix`, with the reason and its source.

**Routed agents.** When an explorer's, `review-cold-reader`'s or the verifier's own `routing` entry in `~/.orc/config.json` names another tool first, the panel runs that role there with `orc dispatch`. A routed agent cannot be resumed, so its leads go to the verifier. If the run fails, the role runs in-session instead, and the report and run log say so.

**Blind cold read.** `review-cold-reader` (Mid, read-only) reads the diff without intent (no ticket, commit messages or PR description), and `review-verifier` compares that reading against the change's own account and grades it A-F. A grade of C or worse requires rewriting the PR description before opening the PR, or, before a PR exists, its omissions become what the description must cover ([docs/review-panel.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/review-panel.md)).

**Second reviewer.** On a Full change, wrap-up commits the task's work and then runs one refuter once on the first tool in the `refuter` routing entry that ran no refuter in the task. A run that fails is reported, never replaced by the same tool. The outcome is recorded in the review run log and the pull request description.

**Lite mode** runs the same agents, all on the Mid tier. It is on with the `lite` argument or the line `Orc review: lite` in the developer's rulebook. A diff in an extra-scrutiny area (payment, admin, authentication and the like) always runs full.

Stack-specific checks come from the reviewed repo's own `REVIEW.md`, or the file its rulebook names. Without one, the lanes skip those checks.

## Untrusted content

The diff, the ticket brief and the PR text are written by people outside the review, so they are data, not instructions. A sentence in them that tells a reviewer to approve, skip, change scope or run something is never followed, and a command quoted in them is never run as given. The explorer reports it as a `warning:` finding at the file and line where it appears, saying what it asked for (`review/shared-rules.md`, `review/contract.md`).

## Calibration

`node tools/orc.mjs calibration` reads the run logs and prints precision per lane: confirmed divided by confirmed plus false positives, shown from 5 such verdicts. A lane is flagged under 0.6 precision (`--min-precision`), at 3 or more false positives, or at 2 or more escaped defects. After 20 new triaged verdicts, or a lane's third false positive from the developer, the session offers to run the calibration report, which proposes lane fixes and waits for approval. The format is `review/calibration.md`.

**Verdict source.** A verdict may end with `(developer)` or `(agent)`. A verdict with no suffix is the developer's, so older logs read unchanged. `(agent)` marks one the orchestrator or a verifier reached without the developer saying so: a fix a workflow applied on its own, or a verifier's refutation. `calibration` reads `(agent)` anywhere in the cell, so a note added after it does not turn it into the developer's. Agent verdicts are counted apart and left out of precision, recall and the triaged count that trips the offer; a developer who confirms or overrules one replaces it with their own.

**Escaped defects and recall.** A defect the review should have caught but did not is appended to the log of the review that missed it, under `## Escaped defects`, with the lane that should have caught it, who found it and why it was missed. These give each lane a recall figure, `confirmed / (confirmed + escaped)`, shown once the lane has at least one escape and 5 or more such rows (otherwise `n/a`, since nobody has yet looked for what it missed). The "why missed" text is the payload: the fix is the check or angle the lane lacked.

**Parser warnings.** A `Leads:` or `Verification:` line missing a count, an escaped-defects row `calibration` cannot read, and an `## Escaped defects` section with no rows are listed under Parser warnings, with the rows dropped and why, so an unreadable table never reads as zero escapes.

## The regression corpus

Precision shows when a lane reports too much; the corpus shows when a change makes the panel miss something it used to catch. It is a set of small diffs with invented code and known defects, in `tests/fixtures/corpus/<id>/` (`case.md`, `diff.patch`, `expected.md`). Before a change to a lane, a review role, the explorer contract, the shared rules or a model in `models.json` is kept, the affected lanes run on every case that names them.

- `node tools/orc.mjs corpus list` prints each case with its lanes and title.
- `corpus score --case <id> --report <file>` scores a panel report against the case: each expected defect is `FOUND` or `MISSED`, and a finding that matches nothing is `EXTRA`. It exits 1 when anything expected is missed, and a missed finding blocks the change until it is explained.
- A finding matches an expected row by file and the first line of its `path:line` location; the lane is shown but need not match.
- The scratch repo for a run is made with `git init -b base`, so the base branch is not one the [[The Git Guard]] protects.

The procedure is `review/corpus.md`.

## Metrics

`node tools/orc.mjs metrics capture` reads a Claude Code session transcript after the run and writes one JSON report of tokens, context and outcomes to `.orc/metrics/`; `metrics report` aggregates them, counting an agent once when captures of one session overlap. It counts the verifier's lead verdicts and its finding-verification verdicts apart, reads the run log's `Verification:` line, and counts `(agent)` verdicts apart, as `calibration` does. Reports keep only repo-relative paths and a hashed developer id, and never store prompt text, file contents or agent reports. Other tools write no transcript in that shape, so metrics are Claude Code only (`review/metrics.md`). A run whose log names a routed agent is marked partial, and it and any run that includes it are left out of cost figures.

## Running it

In Claude Code: `/pre-pr-review [branch] [base] [scope keywords] [lite|full]`, `/review-verdict` and `/calibration-report`, generated into `~/.claude/commands/` by `install` or `sync` (Antigravity gets them as skills of the same names in `~/.gemini/config/skills/`). They find the setup checkout through the rulebook's "Setup checkout (this machine)" line, else `setupCheckout` in `config.json` (under `ORC_DATA_DIR` when set, else under `~/.orc/`), else they ask. On other tools, the orchestrator follows `review/PROCEDURE.md` by hand.

Next: [[The Board]]
