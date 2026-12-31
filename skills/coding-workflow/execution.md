# Execution

Follow these in order: branch, implement, pre-review gate, review loop, commits, PR, then stop.

## Parts assigned by Zosia
Zosia is the manager agent. She assigns plan parts to workers, which run in parallel, each in its own worktree. If she assigned your part, these rules replace the matching ones below:
- **Branch:** your worktree is already on its `<type>/<slug>` branch. Use it; don't create another. If it isn't on the branch she named, stop and tell her. Uncommitted changes are expected only when she says you're continuing earlier work; otherwise stop and tell her.
- **Base:** wherever this workflow uses the base branch for a diff or a test, use the exact base commit she gives you. The local base branch can be out of date. The PR still targets the base branch.
- **Plan:** read it from the absolute path she gives you. Never edit it; report progress to her and she updates the status.
- **Questions:** wherever this workflow says to stop and ask the user, send the question to Zosia and end your turn. Hard stops (see SKILL.md) are the exception: only the user can approve those, in your own terminal. First tell Zosia you're blocked on a hard stop, so she can send the user to you. Then ask in your terminal and end your turn.
- **One part, one PR:** each part gets its own branch and PR, even when the user approved several together.
- **Unfinished review findings:** if critical or important findings remain after round 3, report them to Zosia, leave the work uncommitted, and stop. She can move the part to a stronger model or ask the user.
- **After the PR:** report it to Zosia and stop. Don't start another part.

## Branch
- Before branching, run `git status --porcelain`. If anything is uncommitted, stop and ask the user how to handle it.
- Branch from the plan's base branch (for a small task or the user's own changes: the branch the user is on), unless the user chose to branch from a dependency's branch: `<type>/<short-slug>` (e.g. `fix/RBM-17-null-sku`), where `<type>` is one of the commit types below.
- The branch a part was created from is its base branch: diff and test against it, and target its PR at it.
- Never commit to the base branch.
- One PR per part by default. When the user approves several parts in one request, put them on one branch with one PR. If they're unrelated concerns, give each its own branch and PR instead, done one after another without stopping in between. Each part's commits stay separate, so one part can still be reverted. Run the pre-review gate and review loop for each part separately.

## Execution mode
Implement each part yourself in the current session. Use an implementer subagent only when the user asks for it. When the session is already heavy, suggest continuing the next part in a fresh session from the plan file.

## Plan status
For a plan part (small tasks have no plan file):
- The plan lives at `.claude/plans/YYYY-MM-DD-<topic>.md` in the repo. Zosia's plans live in `~/Documents/work/.claude/plans/<repo>/` instead.
- To resume, read the plan file, check each open PR's state with `gh pr view` (merged state isn't recorded in the file), and take the part(s) the user names.
- Update the part's status line as it moves:
  - `pending`
  - `in progress (<branch>)`: when the part starts
  - `PR #<n> open (<branch>)`: when its PR opens
  - `dropped (<reason>)`: only when the user says so
- In Zosia's plans, Zosia updates the status of the parts she assigns; her workers never do. A session the user asks directly to do a part updates that part's status itself, so she doesn't start it again. If the part's status is anything other than `pending`, stop and ask first. Zosia records `merged` for every part, whoever did it. These plans also use:
  - `in progress (<branch>, <terminal>)`: instead of the form above
  - `needs input (<branch>, <terminal>: <question>)`: when the part waits for the user
  - `merged (#<n>)`: when the PR is merged and its worktree removed

## Pre-review gate
Before review, check the part against its plan entry (for a small task: the scope boundary and "done when" stated at triage; for the user's own changes: their changed files, and the build plus relevant tests). Both results go in the PR description:
- Every changed file must be inside its scope boundary. Explain or revert any that aren't.
- Every changed line must trace to the request. Don't improve adjacent code, comments or formatting, or refactor what isn't broken. Remove imports, variables and functions your change made unused; mention unrelated dead code instead of deleting it.
- Its "done when" check must pass. Pre-existing failures (see Ask vs decide in SKILL.md) don't block it.

## Review loop
Once the part passes the pre-review gate:
1. Review the part with the reviewer agent for each language in its diff (e.g. `java-reviewer`, `vue-reviewer`), each on its own files. Files with no matching reviewer, or every file if no reviewer agents are installed, go to `/code-review`.
2. Sort findings by severity.
3. Fix critical and important findings, or explain why a finding isn't valid. If a fix would change a contract the part lists under "Produces" or uses from another part, stop and ask.
4. Re-review, up to 3 rounds in total.
5. If critical or important findings remain after round 3, stop and ask the user: fix further, accept them (listed under "Open findings" in the PR), or drop the part. If they drop it, ask whether to discard or keep the uncommitted work, and set its plan status to `dropped (<reason>)`.
6. Re-run the pre-review gate after the last round.
7. Remaining minor findings go in the PR description for the user to decide on.

### Reviewer agents
- Live in `~/.claude/agents/`, shared across projects.
- Report every finding as critical, important or minor.
- Apply the project's CLAUDE.md rules on top of their language checks; don't duplicate them.

## Commits
Don't commit while working on a part. Commit only after the pre-review gate and the review loop pass.
- **Atomic:** each commit is one logical change, never mixes parts, and builds with its tests passing on its own.
- **Verify each commit:** stage only that commit's changes, by file name, and confirm with `git status --porcelain` that nothing outside the scope check is staged. If it shows no unstaged or untracked files, run the build and relevant tests in place, then commit. If it shows any, check the staged changes as described below, then commit. Also run `git status --porcelain --ignored` once per part, in case a file the change needs is ignored. To stage part of a file, apply a patch to the index with `git apply --cached` (interactive `git add -p` isn't available).
- **If a change can't stand alone** (it doesn't build without another change in the same part), combine the two into one commit.
- **After the PR is open:** address feedback with new atomic commits, run through the review loop scoped to those commits. Never amend.

### Checking staged changes
Check exactly what is staged in a temporary worktree, so the rest of your changes stay where they are. Don't set changes aside with git's stash: every worktree of a repo shares it, so parallel sessions can apply each other's changes.

```sh
check=$(git commit-tree "$(git write-tree)" -p HEAD -m check)
dir=$(mktemp -d)
git worktree add --detach "$dir" "$check"
echo "$dir"
```

Shell variables don't carry over between tool calls, so use the printed path from here on. In that folder, run the project's setup (e.g. `npm ci`, or the plan's worktree setup), the build and the relevant tests. It has only tracked files, so copy in any gitignored ones the build needs, such as `.env`, from your own worktree. A failure caused by a missing file is a setup problem, not a problem with the change. Then remove it, whether they passed or failed; `--force` is fine here because the folder is throwaway:

```sh
git worktree remove --force <printed path>
```

If the check fails, fix what's staged and check again before committing.

### Commit messages
Conventional Commits: `<type>(<scope>): <summary>`
- **type:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `build`, `ci`, `style`, `revert`. It usually matches the branch type.
- **scope:** the ticket ID if there is one (`RBM-17`), otherwise the component (`receipt`).
- **summary:** lowercase imperative ("handle", not "handled"). The whole subject line is 72 characters or fewer.
- **body:** why the change was made, plus notable details, wrapped at 72 characters.
- Pass the message inline with `-m`.
- No attribution lines.

## PR
Push the branch and open a PR targeting the branch it was created from. Never merge it; the user reviews and merges. The PR description has these sections, omitting any that are empty (for a bundled PR, give the scope check and done-when result per part):
- **Scope check:** changed files, all inside the boundary, or explained
- **Done when:** the command and its result
- **Decisions made:** notable implementation choices (e.g. reused `SkuValidator` instead of adding a new check)
- **Open findings:** critical or important findings the user accepted
- **Minor findings:** for the user to decide on
- **Pre-existing failures**

## Next part
After opening a PR, stop. Start another part only when the user names it. If the named part depends on a part that is neither merged nor on the current branch, say so and ask whether to wait or branch from that part's branch.
