The git guard is a hook for Claude Code and Antigravity CLI that enforces the rulebook's hard git rules in the harness instead of only in prose. It is a PreToolUse hook on Claude Code's Bash and PowerShell tools and on Antigravity's `run_command` tool: it reads each command before it runs and either lets it through, asks you first, or denies it and sends the reason back to the agent. The full reference is [docs/git-guard.md](https://github.com/Co0pDawg/Orc-istration/blob/main/docs/git-guard.md), `tools/guard.ps1` and `tools/guard.mjs`.

## Two variants

`tools/guard.ps1` runs on PowerShell (Claude Code only) and `tools/guard.mjs` is its Node port, used by Claude Code (`node tools/orc.mjs hooks --node`) and Antigravity CLI (`node tools/orc.mjs hooks --tool antigravity`). Every shell call pays the hook's start-up: about half a second for the PowerShell variant and about a tenth of a second for the Node variant, averaged over ten runs on one Windows machine. `--node` is the lighter choice.

## What it denies

- `git commit` while the current branch is protected.
- `git push` to a protected branch: an explicit refspec (`origin main`, `HEAD:main`), `--all` when a protected branch exists locally, `--mirror`, or a push with no refspec while on one. `--tags` alone pushes only tags and is allowed.
- `git stash` other than `list` and `show` in a linked worktree, because every worktree shares one stash stack.
- For the read-only roles (`scout`, `researcher`, `refuter` and `review-*`, named by the hook's `agent_type`): `git commit`, `push`, `merge`, `rebase`, `reset`, `clean`, `stash`, `rm`, `mv`, `checkout`, `switch`, `restore`, `pull`, `cherry-pick`, `revert` and `am`. They keep `git worktree add|remove`, `git apply`, `git diff`, `log`, `show` and `status`, so a refuter can still try mutations in a throwaway worktree. This rule works on Claude Code only, because Antigravity's hook does not say which agent is running.

## Read-only roles: git inside another shell

An agent could reach a denied command by wrapping it: `bash -c 'git commit -m x'`. For the read-only roles, the guard looks inside the wrapper and judges what it finds like a direct command.

| A read-only role runs | Result |
|---|---|
| `bash -c 'git status'` | Allowed |
| `bash -c 'git commit -m x'` | Denied |
| `pwsh -EncodedCommand ...` | Denied, because the guard does not decode it |
| `git -c alias.x=commit x` | Denied: it defines an alias |
| Anything more than four wrappers deep | Denied, whatever it runs |

It knows `sh`, `bash`, `zsh`, `dash`, `ksh`, `busybox`, `pwsh`, `powershell`, `cmd` and `env -S`. Git includes set on the command line are denied like aliases.

The main session, builders and debuggers are not judged this way: for them the guard does not look inside a wrapper.

The read-only role prompts also say what the agent's sandbox is, forbid reading credentials, and tell it to report a blocked command instead of working around it. The builder and debugger prompts forbid reading or using a credential their orders do not name, and carry the same rule on blocked commands.

## What it asks about

Any force-push (`--force`, `-f`, `--force-with-lease`, `+refspec`), and `git add -A`, `git add --all` or `git add .`. The reason shows in the prompt. In a headless Claude Code run (`claude -p`, `orc dispatch`) nobody can answer, so an ask acts as a deny.

On Antigravity, a deny or ask prints `{"decision":"deny"|"ask","reason":"..."}` and an allow prints nothing so Antigravity keeps its own permission prompt. In a headless `agy -p` run the hook fires and honours a deny, but an ask does not stop the command on its own. `orc dispatch` therefore sets `ORC_HEADLESS=1` for the tool it starts, and on an Antigravity payload `guard.mjs` turns any ask into a deny when `ORC_HEADLESS=1` is set. A plain `agy -p` run started by hand does not get that automatically: set `ORC_HEADLESS=1` if you want asks refused.

## Protected branches

`main`, `develop` and `master`. Set `ORC_PROTECTED_BRANCHES` to a comma list (such as `main,release`) to replace them. The hook is installed for the user, so it applies in every repository. In one where you do commit on `main`, set `ORC_PROTECTED_BRANCHES` under `env` in that project's `.claude/settings.json` to a name no branch has (such as `none`). An empty value keeps the defaults.

## What it reads

It follows `cd` and `Set-Location`, `git -C <dir>`, chained commands (`&&`, `;`, `|`), line continuations, and shell keywords or wrappers in front of git (`then`, `do`, `!`, `{`, `time`, `env`, `command`, `exec`, `nohup`). On Antigravity it uses the PowerShell splitter on Windows and the POSIX splitter elsewhere. It also reads Bash backtick substitution. In the PowerShell tool it reads an assignment in front of git (`$r = git ...`, including typed, braced, property, comma-list and chained targets) and the first command inside a script block (`try {`, `ForEach-Object {`, `if (...) {`, `& {`). It splits blocks only on unquoted braces, so a quoted brace is text. It skips comments, heredoc bodies and PowerShell here-strings, and asks git for the current branch and whether the folder is a linked worktree.

## Fail-open, with one exception

The guard fails open. Bad input, a missing field, a folder it cannot find, or a git that does not answer (or answers with an error, such as a repository it calls dubious) lets the command run, with one `guard:` line on stderr. One case fails closed: when git cannot list the local branches, `git push --all` is denied as if every protected branch existed, with a `guard:` line naming the failure.

## Wiring and install

`adapters/claude-code/settings.example.json` runs `guard.ps1` with `-ExecutionPolicy Bypass`. Under a Restricted or AllSigned policy the script would not start, Claude Code treats that as a non-blocking hook error, and every command would run unguarded. A `settings.json` that already holds the earlier guard line (without the flag) gets the new line beside it from `hooks --apply`; delete the old one.

`install --tool claude-code` copies the hook scripts into `<home>/.claude/tools/`, where the example hooks look for them (see [[Install And Quick Start]]). The exception is a sprint kit (`install --sprint-kit`, see [[Sprint Mode]]): it wires the Node guard into `settings.json` itself, copies only `guard.mjs`, and its `uninstall` removes the entry it added.

For Antigravity, `install --tool antigravity` copies `tools/guard.mjs` into `<home>/.gemini/tools/`. `node tools/orc.mjs hooks --tool antigravity --home <dir> --apply` (dry run without `--apply`) adds or updates only the top-level `orc-guard` key in `<home>/.gemini/config/hooks.json` (`PreToolUse` on `run_command`), keeping every other named hook untouched after a backup. `--remove --apply` deletes `orc-guard`. `uninstall --tool antigravity --apply` removes `orc-guard` (with a backup) when it deletes the `guard.mjs` it runs, and reminds you otherwise; `doctor` checks the hook entry for an active Antigravity (see [[Shared State And Routing]]).

## What it cannot catch

It is a seat belt, not a sandbox. Its command parser is a best-effort reading of shell syntax, so an unusual quoting form can still slip past it or be blocked in error. The push rule is the backstop. It cannot catch:

- a write through a redirect, a script on disk (`bash do-release.sh`) or another program (`node -e`, `python -c`, `wsl`, a git library, an editor);
- an alias set before the session (`git ci`, a shell alias, a renamed binary) or a shell function;
- git settings that make git run a program, such as `core.pager` or `diff.external`;
- for read-only roles, a shell started by a launcher it does not know (`timeout`, `nice`, `xargs`), or a script piped into a shell (`echo 'git commit' | bash`);
- for everyone else, any git command inside `bash -c '...'` or another shell's command string;
- a command built at run time (`eval`, `Invoke-Expression`, variables holding the subcommand);
- a push whose remote configuration maps a feature branch onto a protected one;
- switching to a protected branch and committing in the same command (`git switch main && git commit`), because the branch is read before the command runs;
- a push destination built by command substitution (`git push origin $(git branch --show-current)`);
- a backtick substitution nested inside another, and a PowerShell assignment through an operator other than `=`, `+=`, `-=`, `*=` and `/=` (such as `$r ??= git ...`);
- `git merge`, `pull`, `cherry-pick`, `revert` and `am`, which also create commits on the current branch: only `git commit` is checked;
- a repository picked with `GIT_DIR` or `--git-dir`, since the guard asks git about the working folder;
- a file write by a read-only role through the shell: the guard checks git commands only.

`docs/git-guard.md` has the full list.

For the commit cases above, the push rule is the backstop: such a commit still cannot be pushed to the protected branch by name, by `HEAD` or by a push with no refspec while on it.

## Secret files

`settings.example.json` also carries a `permissions.deny` block: `Read(.env)`, `Read(.env.*)`, `Read(**/.credentials.json)`, `Read(~/.claude/.credentials.json)`, `Read(~/.ssh/**)`, `Read(~/.aws/**)` and `Read(~/.git-credentials)`. Claude Code applies them to its file tools and to shell commands that name the file (`cat .env`). They do not cover a command that reads without naming the file (`grep -r key .`) or a script that opens the file itself. `hooks --apply` merges only the `hooks` block, so copy `permissions` by hand if you want it.

## Merging

The guard does not judge merges on GitHub. The same example settings do: they deny `gh pr merge --admin`, and make any other `gh` merge ask you first. When an agent may merge is in [[How It Works]].

Next: [[Repo Standards]]
