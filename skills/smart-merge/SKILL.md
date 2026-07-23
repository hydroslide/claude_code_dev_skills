---
name: smart-merge
description: Surgically resolves git merge conflicts by reading both sides' intent, classifying each hunk, and weaving changes together. Escalates to reading parallel session logs when intent is unclear, and uses Q&A as a last resort. Called by the parallel-dev skill when a merge exits non-zero.
---

# Smart Merge — Intelligent Conflict Resolution

## When to invoke

- Called automatically by `parallel-dev` when `git merge` exits with conflicts
- Explicitly: user says "resolve these merge conflicts" or "smart-merge"

## Inputs (passed in by the caller or stated in context)

- `CONFLICTED_FILES`: list from `git diff --name-only --diff-filter=U`
- `SESSION_BRANCH` or `WT_BRANCH`: the branch being merged in (THEIRS)
- `BASE_BRANCH`: the target branch (OURS)
- `PROJECT_ROOT`: absolute path to repo root

## Step 1: Read both sides of every conflict

For each conflicted file `F`:

```bash
# OURS (current state of base branch HEAD, before merge)
git -C "$PROJECT_ROOT" show HEAD:"$F"

# THEIRS (what the session branch has)
git -C "$PROJECT_ROOT" show "$SESSION_BRANCH":"$F"

# Full diff between the two
git -C "$PROJECT_ROOT" diff HEAD "$SESSION_BRANCH" -- "$F"

# Commit intent on each branch since they diverged
MERGE_BASE=$(git -C "$PROJECT_ROOT" merge-base HEAD "$SESSION_BRANCH")
git -C "$PROJECT_ROOT" log "${MERGE_BASE}..HEAD" --oneline -- "$F"          # OURS changes
git -C "$PROJECT_ROOT" log "${MERGE_BASE}..$SESSION_BRANCH" --oneline -- "$F"  # THEIRS changes
```

Also read the current conflicted file as-is (with conflict markers) using the Read tool — this gives you the exact hunk boundaries.

## Step 2: Classify each conflict hunk

For every `<<<<<<< HEAD` … `=======` … `>>>>>>> SESSION_BRANCH` block, determine the category:

**Category A — Non-overlapping intents**: Both sides added *different* functionality to the same region (e.g., one added function `foo`, the other added function `bar` in the same file section). Both contributions are valid and independent.
→ Resolution: include BOTH. Order them logically (alphabetically, by feature area, or by dependency order within the file).

**Category B — Complementary changes**: Both sides modified the *same* code but in compatible ways (e.g., one changed a function signature, the other added a new parameter or a docstring update to the same function).
→ Resolution: merge surgically. Produce a single unified version that incorporates both modifications.

**Category C — Directly conflicting intents**: Both sides changed the same logic to achieve *different, incompatible goals* (e.g., two different implementations of the same feature, two different default values for the same config).
→ Go to Step 3.

For Categories A and B: write the resolved file content using the Edit tool (absolute path). Remove ALL `<<<<<<<`, `=======`, `>>>>>>>` markers. The resulting file must be syntactically valid and logically correct.

## Step 3: Conflicting intent — read session context

If any hunk is Category C:

1. Invoke the `read-parallel-sessions` skill to understand what the other session(s) were trying to accomplish.
2. Read the full commit messages on both branches:
   ```bash
   git -C "$PROJECT_ROOT" log "${MERGE_BASE}..HEAD" --format="%H %s%n%b" | head -30
   git -C "$PROJECT_ROOT" log "${MERGE_BASE}..$SESSION_BRANCH" --format="%H %s%n%b" | head -30
   ```
3. Determine precedence using this priority order:
   - **Bugfix beats feature**: if one side fixes a bug and the other adds a new feature to the same code, the bugfix takes precedence and the feature is grafted on top
   - **More complete wins**: if one side has a more complete implementation (more tests, handles more edge cases, further along), prefer it and incorporate non-conflicting parts of the other
   - **This session's goal wins**: if both are features and one aligns with the explicit goal of the current session (as stated by the user), prefer this session's version
   - **Newer wins as tiebreaker**: the more recent commit's intent takes precedence

4. Apply the winning side's changes as the base, then surgically add any non-conflicting parts from the losing side.

## Step 4: Cannot determine — Q&A

If after reading session context and commit history you genuinely cannot determine which change should win:

Use AskUserQuestion with concrete, specific options (not abstract):

```
Option A: Use THIS session's version
  — [one sentence: what this version does]
  
Option B: Use the OTHER session's version  
  — [one sentence: what that version does]
  
Option C: Combine both
  — [one sentence: what the combined result would look like]
```

Wait for the user's selection, then apply it.

**Never leave conflict markers in files.** Never produce a file with `<<<<<<<` in it. Never commit a partially-resolved conflict. Always resolve completely.

## Step 5: Finalize and complete the merge

After all conflicted files are resolved:

```bash
# Stage all resolved files
git -C "$PROJECT_ROOT" add <all-previously-conflicted-files>

# Verify nothing unexpected is staged
git -C "$PROJECT_ROOT" diff --cached --name-only

# Complete the merge commit
git -C "$PROJECT_ROOT" commit -m "Merge $SESSION_BRANCH: resolved conflicts (smart-merge)"
```

Then return control to `parallel-dev` to continue with its cleanup phase (Phase 4 → Phase 4 cleanup).

## Quality checklist before finalizing

- [ ] No `<<<<<<<`, `=======`, `>>>>>>>` markers remain in any file
- [ ] All resolved files are syntactically valid (no broken Python/JS/etc)
- [ ] Both sides' non-conflicting contributions are preserved
- [ ] Commit message accurately describes what was resolved
- [ ] Only the conflicted files (plus any files that were cleanly merged) are staged
