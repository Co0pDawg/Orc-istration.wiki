Two headless Claude Code commands sit alongside the interactive build loop: `bench` replays fixed cases to measure changes to the builder or refuter roles, and `queue` works through labelled GitHub issues unattended and opens draft pull requests. Both run on Claude Code only.

## Replay benchmark (`bench`)

`node tools/orc.mjs bench` measures what a change to `core/roles/builder.md`, `core/roles/refuter.md`, `core/AGENTS.md` or `models.json` does to the build loop: whether builders still finish the task, how often an unattended refuter ACCEPT can be trusted, and what each passing run costs. The full procedure and result schema are in [orchestration/bench.md](https://github.com/Co0pDawg/Orc-istration/blob/main/orchestration/bench.md) and [docs/cli.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/cli.md#method-tooling).

### What it replays

Each case is a small, invented, self-contained Node project in `tests/fixtures/bench/<id>/` with no real project code or history:

- `Kind: build`: a `seed/` tree, a `brief.md` marching-orders brief, and hidden `accept/` tests copied into the scratch repo only after the builder finishes, verified by the `Accept:` command in `case.md`.
- `Kind: refute`: a `seed/` tree, a `change.patch` committed on branch `change`, a `brief.md`, an `Expect: ACCEPT` or `Expect: REWORK` line, and for `REWORK` cases an `expected.md` table of planted defects (`Id`, `File`, `Lines`, `Defect`).

`bench list` prints each case with its kind and title and warns on malformed cases.

### Running and scoring

```
node tools/orc.mjs bench list
node tools/orc.mjs bench run --dry-run
node tools/orc.mjs bench run --variant my-change --runs 3
node tools/orc.mjs bench report
```

For each case run, `bench run` creates a fresh temp git repo on branch `base` (plus `change` for refute cases) and runs `claude -p` with the checkout's own generated role definition passed inline via `--agents` JSON, so edits on a branch are measured without installing them. Model and effort come from the checkout's `models.json` plus any `--models <file>`: neither `~/.orc/models.json` nor `models.local.json` is read, so runs depend only on the checkout and flags. Defaults: `--variant baseline`, `--budget-usd 2`, `--timeout 900`, `--runs 1`, `--out <main checkout>/.orc/bench` (also from a linked worktree, unless the repo tracks `.orc/`). `--case <id>` filters cases, `--keep` retains the scratch repo, and `--keep-output` saves the agent's final text beside each JSON result.

`bench report [--dir <dir>] [--out <file>] [--force]` aggregates results per variant and per case:

- **Build pass:** build runs whose hidden `Accept:` command exited 0 over all build runs (errors included).
- **Verdict right:** refute runs whose final `VERDICT: ACCEPT` or `VERDICT: REWORK` matched `Expect:` over all refute runs (errors included).
- **False ACCEPT and False REWORK:** wrong verdicts over finished `Expect: REWORK` and `Expect: ACCEPT` runs respectively (errored runs are excluded from these rates and counted under Errors).
- **Defects found:** planted defect rows cited (`path:line`) across `Expect: REWORK` runs (errored runs count as expected and not found).
- **Tokens, Cost (USD), Tokens per pass and Cost per pass:** the first two summed across all runs, the per-pass columns that total divided by the passing runs, with failed and errored runs counted in the total, with `(+n unknown)` when any run lacked figures. Rates over fewer than 5 runs show counts instead of bare percentages.

A non-zero exit, timeout, budget stop or unparseable result is recorded as `outcome: "error"` (still keeping any reported tokens and cost) and `bench run` exits 1 if any run errored. Stored JSON results contain no prompt text, agent output or absolute paths. Each run is a single-role pass (no rework loop) and is not a sandbox, since the agent runs Node, npm and git commands as the user.

## Unattended issue queue (`queue`)

`node tools/orc.mjs queue` works through open GitHub issues while nobody is watching, for example overnight during idle subscription hours. It is the shipped implementation of the unattended ops outline in [docs/ops-automation.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/ops-automation.md); full setup and scheduling details are in [orchestration/queue.md](https://github.com/Co0pDawg/Orc-istration/blob/main/orchestration/queue.md).

### Labelled issues in, draft PRs out

```
node tools/orc.mjs queue list --repo-dir <repo>
node tools/orc.mjs queue run --repo-dir <repo>
node tools/orc.mjs queue run --repo-dir <repo> --apply --max 1
```

`queue list` checks open GitHub issues carrying `--label` (default `orc-queue`) in the repo (whose `origin` must be on GitHub) and prints each as `eligible` or `skipped:` with the reason. An issue is eligible when its author is in `--author` (repeatable; default is only the logged-in `gh` user), it has no marker in the state folder, no `queue/issue-<n>` branch exists on `origin`, no open PR has that head, and no unmanaged local `queue/issue-<n>` branch exists. Only the issue number, title, body and author are read; issue comments are never read.

**Dry-run default.** `queue run` without `--apply` is always a dry run: it prints the eligible issues oldest first, the worktree path, branch names and `claude` command, and changes nothing (`--dry-run` is refused).

With `--apply`, for each issue up to `--max` (default 1) and before any `--until <HH:mm>` local deadline (a run starting less than an hour after `HH:mm` treats it as already passed and starts nothing):

1. Prepares one dedicated worktree at `<state>/wt` (default state folder `~/.orc/queue/<owner>/<repo>/`, or under `ORC_DATA_DIR`), detached at `origin/<base>` (default: the repo's default branch) with `--force` and `git clean -ffdx`, then creates branch `queue/issue-<n>`. The developer's own working tree is not touched.
2. Runs headless `claude -p` in that worktree (defaults: `--budget-usd 5`, `--timeout 3600`, `--model` from the Claude Code high tier across the layered models files, `--strict-mcp-config`, `--no-session-persistence`).
3. Classifies the outcome:
   - **done:** `QUEUE RESULT: done` with a clean tree, HEAD still on `queue/issue-<n>` and at least one commit ahead of `origin/<base>`. The script itself pushes `queue/issue-<n>` (never forced), deletes its local copy and opens a draft PR (`Refs #<n>`, never `Closes`, with the agent report and footer), writing marker `handled`.
   - **blocked:** `QUEUE RESULT: blocked` or no commit; nothing is pushed, marker `blocked`.
   - **usage limit:** a message naming a plan window or model limit (session, 5-hour, weekly, Opus and so on) or API 429; deletes the local branch, writes no marker so the next run retries the issue, and stops cleanly with exit 0.
   - **aborted:** `claude` cannot start, API 401/403/5xx, auth failure or worktree setup error; writes no marker and stops with exit 1.
   - **failed:** any other error, timeout or budget stop; writes marker `failed` and exits 1 at the end of the run.

`--issue <n>` reruns a single `failed` issue (or, if its branch was already pushed or its push failed after committing, retries only the remaining PR creation or push without running the model again). Logs and markers live in the state folder (`queue.log`, `run-<n>-<stamp>.json`, `issue-<n>.json`, `queue.lock`).

### Guard rails and limits

The queue session is not a sandbox: it runs the repo's tests as the user, so code it executes can access the user's files and credentials. The real backstops are:

- **Author allow-list:** only issues written by you (or explicitly listed `--author` logins) are read; comments and web tools are excluded.
- **Protected base branch:** protect the base branch on GitHub with pull requests required and admin enforcement turned on. `queue run` warns when classic branch protection is missing or admins can bypass it (it does not read rulesets or check the PR requirement, so check settings by hand).
- **Human review:** every pull request is opened as a draft and never merged by the queue. Treat every queue PR as an unreviewed first draft (there is no refuter pass in a queue run).

Defence-in-depth rails around the session close the plain routes:

- **Denied tools (`--disallowedTools`):** `git push`, `git -C`, `git -c`, `gh`, shells and command runners (`sh`, `bash`, `pwsh`, `powershell`, `cmd`, `npx`, `env`, `xargs`, `sudo` and others), `PowerShell`, `WebFetch`, `WebSearch` and `mcp__*` (with `--strict-mcp-config`). Deny rules beat allow rules from user or project settings.
- **`--allow` validation:** extra rules added with `--allow` reject `push`, `gh`, shells, command runners, package runners (`npm exec`, `pnpm dlx`, etc.), shell operators, quotes, environment prefixes, denied tools and git subcommands outside a short safe list.
- **Session environment:** closes plain push and `gh` routes with `GIT_ALLOW_PROTOCOL`, `protocol.allow=never`, a failing `pre-push` hook, empty `credential.helper`, disabled prompts, placeholder GitHub tokens and an empty `GH_CONFIG_DIR`.
- **Git config snapshot:** `.git/config`, `.git/info/attributes` and the worktree's `config.worktree` are snapshotted before the session and restored if modified, failing the issue with nothing pushed. The script's own git calls run with hooks off and push directly to the saved origin URL with `--no-follow-tags`.
- **Prompt fencing and locking:** issue text is wrapped in a random per-run data fence and never passed through a shell; `queue.lock` enforces one run at a time and fails closed.

Next: [[Sprint Mode]]
