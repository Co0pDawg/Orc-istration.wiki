The marching orders are the ten-item brief the orchestrator writes for every dispatch, always in the same order. A subagent knows only what the brief tells it, so the brief is the main lever on cost and accuracy.

## The ten items and why each exists

| # | Item | Why it exists |
|---|---|---|
| 1 | Goal, in one sentence | A goal that needs two sentences is usually two tasks. |
| 2 | Scope: exact files or URLs | The agent opens only what matters instead of rediscovering the codebase. |
| 3 | May change / must not change | A builder that needs another file stops with BLOCKED instead of widening scope. |
| 4 | Must verify: exact commands | "Tests pass" means the named commands ran green, not a guess. |
| 5 | Do not: the known traps | Mistakes already made once are not made again. |
| 6 | Output format and cap (default 40 lines) | Short reports keep the orchestrator's context small. |
| 7 | Known: facts already established, including the repo's `STANDARDS.md` | The agent does not spend tokens finding what is already known. |
| 8 | Scratch path for overflow | Long output goes to a file the next agent can read; the report is the path plus a summary. |
| 9 | Data precondition (builders, refuters) | The agent tests against the real rows or paths, not one seeded row. |
| 10 | Board line (builders, refuters) | The agent posts its own milestones and moves its own stage on its card. |

Item 9 was added after the first cost review, when review agents found requirement-level defects that the builder and refuter loop had missed. Item 10 asks for the full `cards/<id>` path because a builder once looked a card up wrong and skipped every board write. Its form is `BOARD: <board address> card cards/<id> stage <label>`; on Claude Code an artifact address is followed by `slug <uuid>`. See [[Cost Tracking]].

## Tooling

`node tools/orc.mjs brief new [--role <name>]` prints the template, parsed from `AGENTS.md`; items 9 and 10 appear only for the builder, refuter and debugger. `brief lint <file>` checks a brief: every item present, in order and filled in, item 4 naming a command, item 6 stating a cap, and the `BOARD:` line in its form. `dispatch` lints a brief before it runs a role headlessly.

## Habits around the brief

- One question per scout, and never two scouts with overlapping briefs.
- Before speccing, the orchestrator fetches and compares the checkout with its remote.
- A rule that applies across several specs is stated in one spec; the others reference it.
- After fetching the base branch, the orchestrator checks whether the docs a spec points at changed format.
- A test-coverage spec says that test-hook attribute edits in views are in scope, so the builder does not skip them.
- A scrub or redaction spec covers every tracked file, fixtures and sample output included; a named list is examples only.
- A spec that adds a top-level path in a repo with an allow-list `.gitignore` names the ignore entry.
- A spec that writes through a shared save function first reads what that function rewrites, and says what must stay untouched.
- The `dotnet-azure-devops` profile adds stack habits, such as checking a test filter against the real test class names before dispatch.

## Worked example

The brief below is an example written for this page. It is not taken from a real task.

```
1. GOAL: Reject signup requests with an invalid email address or a password
   under 12 characters, with a field-level error message.
2. SCOPE: src/signup/validate.js, src/signup/handler.js,
   tests/signup/validate.test.js.
3. MAY CHANGE: the three files above. MUST NOT CHANGE: the user table
   schema, other handlers, shared error-message strings.
4. MUST VERIFY: npm test -- tests/signup/validate.test.js ; npm run lint
5. DO NOT: add a validation library; trim the password (spaces are
   allowed); return the submitted password in any error.
6. OUTPUT: STATUS, CHANGED, DEVIATIONS, VERIFIED, NOT VERIFIED. Max 40 lines.
7. KNOWN: handler.js already returns 400 with {field, message} for a
   missing field; reuse that shape. Emails are compared lower-case.
8. SCRATCH: <session scratchpad>/builder-signup-validation.md
9. DATA PRECONDITION: run the validator over the 20 sample addresses in
   tests/fixtures/emails.txt, including the plus-addressed and
   internationalized ones, not one hand-written address.
10. BOARD: <board address> card cards/signup-validation stage Build
```

The refuter for the same task gets the same scope, the builder's report and the diff, plus a checklist: every requirement in item 1 met, the error shape in item 7 reused, a mutation check on the length rule.

In [[Sprint Mode]], items 6 to 10 are waived, so a headless `dispatch` of such a brief needs `--no-lint`. The authority is the "Marching orders" section of `AGENTS.md`.

Next: [[Review And Quality]]
