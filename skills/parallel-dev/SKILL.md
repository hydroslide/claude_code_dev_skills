---
name: parallel-dev
description: Isolates each Claude session into a temporary git branch before making code changes, auto-escalating to a sibling-dir git worktree if a file conflict is detected. Merges back to the feature branch at commit time and refreshes for the next unit of work. Prevents parallel Claude sessions from conflicting.
---

# Parallel Session Isolation — Worktree Lifecycle

## When to invoke this skill

- **Before making the first code change in any session** (invoked proactively per CLAUDE.md instruction)
- When the user says "set up parallel isolation," "parallel-dev," or similar
- At commit time, to run the merge-back + refresh cycle

## Phase 1 — Initialization (once per session, before first code change)

Run these steps exactly once when the skill is first invoked in a session:

```bash
PROJECT_ROOT=$(git rev-parse --show-toplevel)
BASE_BRANCH=$(git branch --show-current)
SESSION_TS=$(date +%Y%m%d-%H%M%S)
SESSION_BRANCH="wt/${SESSION_TS}-session"
git checkout -b "$SESSION_BRANCH"
```

Store in session context (reference throughout the session):
- `PROJECT_ROOT` — absolute path to repo root
- `BASE_BRANCH` — the feature branch we forked from (never commit directly to this during the session)
- `SESSION_BRANCH` — current working branch name
- `SESSION_TS` — timestamp slug for naming
- `MODE` = `BRANCH_ONLY`

Announce: "Session isolated on branch `$SESSION_BRANCH` (branch-only mode, VSCode Source Control active)."

## Phase 2 — Pre-edit gate (run before the FIRST edit of each file in the session)

Before editing file `F` for the first time this session, run:

```bash
# Check 1: is the file currently dirty (someone is editing it right now)?
git -C "$PROJECT_ROOT" status --porcelain "$F"

# Check 2: was the file committed in the last 30 minutes (active parallel work)?
git -C "$PROJECT_ROOT" log --oneline -1 --since="30 minutes ago" -- "$F"
```

**If either check produces output AND `MODE == BRANCH_ONLY`**: trigger worktree escalation (Phase 3).

**If neither fires**: proceed normally. All Read/Edit/Write tool calls use the file's standard absolute path — no directory change needed in branch-only mode.

**Ongoing content-mismatch vigilance**: If you Read a file and its content differs from what your earlier exploration found (unexpected lines, changed functions, missing code), this is a signal that another session merged changes in after you started. Treat it as a conflict trigger and escalate to worktree mode (Phase 3) before making any edits to that file.

## Phase 3 — Worktree escalation (triggered automatically)

Escalation triggers:
- Pre-edit check: file is dirty
- Pre-edit check: unexpected commit within 30 minutes
- Mid-session: file content doesn't match earlier exploration
- Merge failure during Phase 4

Steps:

```bash
# 1. Stash any in-progress uncommitted changes (including untracked files)
git -C "$PROJECT_ROOT" stash push -u -m "session ${SESSION_TS} in-progress"

# 2. Return to base branch
git -C "$PROJECT_ROOT" checkout "$BASE_BRANCH"

# 3. Remove the session branch (had no useful commits yet)
git -C "$PROJECT_ROOT" branch -D "$SESSION_BRANCH"

# 4. Create sibling worktree + new session branch
WT_DIR="${PROJECT_ROOT}/../$(basename $PROJECT_ROOT)-wt-${SESSION_TS}"
WT_BRANCH="wt/${SESSION_TS}-worktree"
git -C "$PROJECT_ROOT" worktree add "$WT_DIR" -b "$WT_BRANCH"

# 5. Pop stash into worktree (if stash was created above)
git -C "$WT_DIR" stash pop

# 6. Set up dependencies in the worktree
#    Python/.venv: symlink so tests and runners work
[ -d "$PROJECT_ROOT/.venv" ] && ln -sf "$PROJECT_ROOT/.venv" "$WT_DIR/.venv"
#    .env / .env.local: copy gitignored config files
[ -f "$PROJECT_ROOT/.env" ] && cp "$PROJECT_ROOT/.env" "$WT_DIR/.env"
[ -f "$PROJECT_ROOT/.env.local" ] && cp "$PROJECT_ROOT/.env.local" "$WT_DIR/.env.local"
#    .worktreeinclude: if the project defines additional files to copy
if [ -f "$PROJECT_ROOT/.worktreeinclude" ]; then
  rsync -a --files-from="$PROJECT_ROOT/.worktreeinclude" "$PROJECT_ROOT/" "$WT_DIR/" 2>/dev/null
fi
```

Update session context:
- `MODE` = `WORKTREE`
- `WT_DIR` — absolute path to worktree directory
- `WT_BRANCH` — worktree branch name

**From this point forward: all Read/Edit/Write/Bash file operations use absolute paths rooted at `$WT_DIR`.** State this explicitly before continuing work.

Announce: "Escalated to worktree mode. All edits now in `$WT_DIR` on branch `$WT_BRANCH`."

## Phase 4 — Commit + merge cycle

Run at the end of each logical unit of work when ready to commit.

### Branch-only mode

```bash
# Stage ONLY files this session explicitly edited (never git add . or git add -A)
git -C "$PROJECT_ROOT" add <file1> <file2> ...

# Verify staged list — read every line, confirm all belong to this session's work
git -C "$PROJECT_ROOT" diff --cached --name-only

# Commit
git -C "$PROJECT_ROOT" commit -m "<message>"

# Return to base branch and merge
git -C "$PROJECT_ROOT" checkout "$BASE_BRANCH"
git -C "$PROJECT_ROOT" merge "$SESSION_BRANCH" --no-ff -m "Merge session branch $SESSION_BRANCH"

# On success: refresh session branch from updated base
git -C "$PROJECT_ROOT" branch -d "$SESSION_BRANCH"
SESSION_TS=$(date +%Y%m%d-%H%M%S)
SESSION_BRANCH="wt/${SESSION_TS}-session"
git -C "$PROJECT_ROOT" checkout -b "$SESSION_BRANCH"
```

Announce: "Merged and refreshed. Now on `$SESSION_BRANCH` from updated `$BASE_BRANCH`."

### Worktree mode

```bash
# Stage ONLY files this session explicitly edited
git -C "$WT_DIR" add <file1> <file2> ...

# Verify staged list
git -C "$WT_DIR" diff --cached --name-only

# Commit in worktree
git -C "$WT_DIR" commit -m "<message>"

# Merge into base branch (from main project dir)
git -C "$PROJECT_ROOT" merge "$WT_BRANCH" --no-ff -m "Merge worktree $WT_BRANCH"

# On success: cleanup worktree
git -C "$PROJECT_ROOT" worktree remove "$WT_DIR" --force
git -C "$PROJECT_ROOT" branch -d "$WT_BRANCH"

# Refresh: create fresh session branch for next unit of work
SESSION_TS=$(date +%Y%m%d-%H%M%S)
SESSION_BRANCH="wt/${SESSION_TS}-session"
MODE=BRANCH_ONLY
git -C "$PROJECT_ROOT" checkout -b "$SESSION_BRANCH"
```

Announce: "Worktree merged and cleaned. Back to branch-only mode on `$SESSION_BRANCH`."

### Merge conflicts

If either merge command exits non-zero: invoke the `smart-merge` skill, passing:
- The list of conflicted files: `git -C "$PROJECT_ROOT" diff --name-only --diff-filter=U`
- `SESSION_BRANCH` or `WT_BRANCH`
- `BASE_BRANCH`
- `PROJECT_ROOT`

## Staging discipline (critical — applies in ALL modes)

- Keep a running mental list of every file you've edited since the last commit
- Stage ONLY those files by explicit path
- **Never use**: `git add .`, `git add -A`, `git add -u`, `git add <directory>`
- Before every commit: run `git diff --cached --name-only`, read every line
- If an unexpected modified file appears in the staged list: unstage it immediately with `git restore --staged <file>`, do NOT include it in this commit, leave it as-is in the working tree

## Branch naming and remote hygiene

- Session branch names: `wt/YYYYMMDD-HHMMSS-session`
- Worktree branch names: `wt/YYYYMMDD-HHMMSS-worktree`
- **Never push `wt/*` branches to remote** — they are ephemeral local branches only
- Orphan cleanup: if a session ends mid-worktree, run `git worktree list` and `git worktree remove <path> --force` at the start of the next session

## Note for CLI users

If running Claude Code from the terminal (not VSCode), the native `claude --worktree <name>` flag (v2.1.49+) provides equivalent isolation automatically at session start. This skill is primarily for VSCode sessions where that flag is not available at launch.
