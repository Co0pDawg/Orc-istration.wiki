# The Roster

Five roles cover the work: a scout, a researcher, a builder, a refuter and a debugger. Each is a tool-neutral file in `roles/*.md` with a tier, an access level and a fixed report format, which the generator turns into each tool's agent files.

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

- **Does:** implements exactly the spec, runs the build and the filtered tests, mutation-checks at least one new test.
- **Must not:** touch files outside scope (it stops with BLOCKED instead), commit or push unless told, or review its own work.
- **Reports:** `STATUS` (DONE, BLOCKED, PARTIAL), `CHANGED`, `DEVIATIONS`, `VERIFIED`, `NOT VERIFIED`, `BOARD`.
- **Rule of use:** smallest diff that meets the spec; failing output pasted verbatim, never summarised as minor.

## Refuter

- **Does:** starts from the diff, the spec and the builder's report; reads whole changed files; searches for sibling implementations and other callers; reruns build and tests; checks the spec line by line.
- **Must not:** edit files or commit, even when its tools would allow it. Its one write is board progress.
- **Reports:** `VERDICT` (ACCEPT or REWORK), `RERAN`, numbered `MUST-FIX` items (file, line, failure scenario, fix), `SPEC GAPS`.
- **Rule of use:** defaults to REWORK when uncertain, and treats "tests pass" as a claim, not evidence.

## Debugger

- **Does:** reproduces the failure, tests one hypothesis at a time, traces the real flow, and names the root cause with evidence.
- **Must not:** guess when it cannot reproduce, shotgun fixes, or edit unless the orders allow it.
- **Reports:** `REPRODUCED`, `ROOT CAUSE` (`path:line`), `RULED OUT`, `FIX`, `VERIFY`.
- **Rule of use:** only for failures that are not obvious; ordinary red tests go back to the builder.

## Shared rules

- Every report is capped at 40 lines. Anything longer goes to the scratch path in the orders, and the report gives the path.
- Builders and refuters post milestone lines to their own board card when their orders include a `BOARD:` line. A board write never blocks the task.
- The researcher, builder, refuter and debugger read `<file>.md` annotation files beside the code they touch. The scout searches with a trailing wildcard so those paired files show up in its results.

Next: [[Marching Orders]]
