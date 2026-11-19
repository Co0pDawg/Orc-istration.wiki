Five core roles cover the build loop: a scout, a researcher, a builder, a refuter and a debugger. Six more run the [[Review Panel]]. Each is a tool-neutral file in `roles/*.md` with a tier, an access level and a fixed report format, which the generator turns into each tool's agent files.

## At a glance

| Role | Tier | Access | Use it when |
|---|---|---|---|
| scout | Low | read-only | You need to know where something is |
| researcher | Mid | read-only | You need facts from docs, source or the web |
| builder | High | write | You have a written spec to implement |
| refuter | High | read-only | A builder says it is done |
| debugger | High | write (only if allowed) | A failure is not obvious |

## Scout

- **Does:** finds files, symbols, call sites and config keys. Searches first, opens a file only to confirm a hit.
- **Must not:** return file bodies, explain, judge or fix. A question that decides between designs is out of scope.
- **Reports:** `FOUND: <what>` with `path:line` hits and one line of context each; `NOT FOUND` with the patterns tried.
- **Rule of use:** one question per scout; never two scouts with overlapping briefs.

## Researcher

- **Does:** reads docs, source, specs or web pages inside a named scope and reports facts.
- **Must not:** edit files (except its scratch report), design, implement, or wander outside scope.
- **Reports:** `ANSWER`, then `FACTS` each with a source (`path:line` or URL), then `UNVERIFIED` claims with the reason.

## Builder

- **Does:** implements exactly the spec, runs the build and the filtered tests, mutation-checks at least one new test. Follows the repo's `STANDARDS.md` sections for the stacks it touches and says which it applied.
- **Must not:** touch files outside scope (it stops with BLOCKED instead), commit or push unless told, or review its own work.
- **Reports:** `STATUS` (DONE, BLOCKED, PARTIAL), `CHANGED`, `DEVIATIONS`, `VERIFIED`, `NOT VERIFIED`, `BOARD`.
- **Rule of use:** smallest diff that meets the spec; failing output pasted verbatim, never summarised as minor.

## Refuter

- **Does:** starts from the diff, the spec and the builder's report; reads whole changed files; searches for sibling implementations and other callers; reruns build and tests; checks the spec line by line. Checks the diff against the review checklist of every `STANDARDS.md` section whose stack it touches.
- **Must not:** edit files or commit, even when its tools would allow it. Its one write is board progress. On Claude Code with the artifact board it has no board tool, so the orchestrator moves its stage (see [[The Board]]).
- **Reports:** `VERDICT` (ACCEPT or REWORK), `RERAN`, numbered `MUST-FIX` items (file, line, failure scenario, fix), `SPEC GAPS`.
- **Rule of use:** defaults to REWORK when uncertain, and treats "tests pass" as a claim, not evidence.

## Debugger

- **Does:** reproduces the failure, tests one hypothesis at a time, traces the real flow, and names the root cause with evidence.
- **Must not:** guess when it cannot reproduce, shotgun fixes, or edit unless the orders allow it.
- **Reports:** `REPRODUCED`, `ROOT CAUSE` (`path:line`), `RULED OUT`, `FIX`, `VERIFY`.
- **Rule of use:** only for failures that are not obvious; ordinary red tests go back to the builder.

## The review-panel roles

| Role | Tier | Job |
|---|---|---|
| review-code-explorer | High | Correctness, security, design and simplicity lanes |
| review-failure-explorer | High | Swallowed, hidden or misreported failures |
| review-docs-explorer | High | Comment and doc accuracy |
| review-checklist-explorer | Mid | Tests, UI tests, stale secondary artifacts, ticket coverage |
| review-design-explorer | High | The design lanes, on large diffs only |
| review-verifier | High | Settles leads; raises under-rated items |

All six are read-only and run only inside the review panel. They report findings, leads and questions per `review/contract.md`; see [[Review Panel]].

## Shared rules

- Every report is capped at 40 lines. Anything longer goes to the scratch path in the orders, and the report gives the path.
- Builders and refuters post milestone lines to their own board card when their orders include a `BOARD:` line. A board write never blocks the task.
- The researcher, builder, refuter and debugger read `<file>.md` annotation files beside the code they touch. The scout searches with a trailing wildcard so those paired files show up in its results.

Next: [[Marching Orders]]
