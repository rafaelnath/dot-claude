# Planning

## Plan file
- Produce plans with plan mode (until a substitute skill or plugin is chosen). Plan mode presents the plan and waits for approval before any edit.
- Approving the plan only saves it. Execute only the parts the user names afterwards.
- Save the plan to `.claude/plans/YYYY-MM-DD-<topic>.md` in the repo. The folder is gitignored, so the plan belongs to no branch and is never committed.
- The plan's header records the base branch: the branch the user was on when the plan was made.
- Each part has a status line, starting as `pending`. Status updates and resuming are in [execution.md](execution.md) (Plan status).

## Plan parts
Each part states its scope boundary (files and modules in and out), its dependencies on other parts (prefer none), and a "done when" check (see what makes a good one in SKILL.md, Triage).
- Split a part only where the user could reject one half of the PR and approve the other.
- Fold setup, config and docs work into the part that needs it instead of making it a separate part.
- As a backstop, a part over about 5 files or about 300 changed lines needs a reason not to be split. Exclude test files from both counts.

## Plans written by Zosia
Zosia, the manager agent, runs parts in parallel. For her plans:
- **No plan mode:** she writes the spec and plan directly to `~/Documents/work/.claude/plans/<repo>/`, as `YYYY-MM-DD-<topic>-spec.md` and `YYYY-MM-DD-<topic>.md`. `<repo>` is the main checkout's folder name. The user approves them in chat.
- **Header:** also records the worktree setup, the commands a fresh checkout needs. Worktrees don't contain gitignored files such as `.env`, so ask the user how to handle those.
- **Model:** each part names Sonnet or Opus, with a one-line reason.
- **Schedule:** the plan lists which parts can run side by side and which must wait, and why. Parts that share a file never run together.

## Interfaces between parts
A part that depends on another part names the exact contract it uses from it (e.g. "uses `SkuService.findBySku(String) → Optional<Sku>` from Part 2"), and the part providing it lists the same under "Produces". Independent parts skip this. If review would change a contract, stop and ask.
