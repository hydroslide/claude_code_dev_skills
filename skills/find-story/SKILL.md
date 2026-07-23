---
name: find-story
description: Manage the full issue/story lifecycle for a feature branch on whatever agile tracker the project uses (Jira, Linear, Azure DevOps, Shortcut, GitHub Issues, …). Use this to SEARCH for a related story when you don't already know the key (MODE 1), to silently resume a linked story at session start (MODE 2), or to close out the story when a PR is requested (MODE 3). Only runs when the project's CLAUDE.md tracker-config says TRACKER_MANAGED true. If the user already named a specific story key, use the feature-from-story skill instead of MODE 1.
---

# Find Story Skill

This skill has three modes depending on context. Read the current situation and execute the
matching mode.

**If the user has named a specific story key** (e.g., "implement ABC-123", "work on issue
#456") → use the `feature-from-story` skill instead of MODE 1. This skill's MODE 1 is for
searching the tracker when the right story is unknown.

---

## Gate — is this project tracker-managed?

Read the project `CLAUDE.md` `tracker-config` block first (see the `configure-tracker` skill):

- **`TRACKER_MANAGED: false`, or no block** → this project isn't tracker-managed. **Do
  nothing** — no search, no linking, no prompts. Return silently (MODE 2/3) or tell the user
  the repo has no tracker and offer `/configure-tracker` (MODE 1, only if they explicitly
  asked for story work).
- **`TRACKER_MANAGED: true`** → read `TRACKER_TOOL`, `TRACKER_ACCESS`, `TRACKER_PROJECT`, the
  state names (`STATE_IN_PROGRESS`, `STATE_IN_REVIEW`), `ISSUE_KEY_PATTERN`, `COMMIT_PREFIX`,
  and the target branch, then proceed. These fill the bracketed placeholders below.

For the exact tracker calls (search / edit / transition / comment / user lookup), follow
`create-story/references/tracker-conventions.md` for this project's tracker.

---

## MODE 1 — New Feature Work (triggered from plan mode, or invoked manually when the story is unknown)

### Step 1 — Ask the user
Use AskUserQuestion (single-select):
> "Would you like me to search <TRACKER_TOOL> for a story that corresponds to this work?"

Options: "Yes, search <TRACKER_TOOL>" / "No, skip"

If "No, skip" → stop. Do nothing further.

### Step 2 — Search the tracker
Extract 2–4 specific keywords from the current plan/conversation that best describe the work
being planned. Avoid generic words like "update", "fix", "add".

Run the tracker's **search** call (per `tracker-conventions.md`) filtered to open/unstarted
work in `<TRACKER_PROJECT>`, ordered by most-recently-updated — for a Jira-style tracker that
means a JQL like:
```
summary ~ "keyword1" AND summary ~ "keyword2" AND statusCategory != Done ORDER BY updated DESC
```
For other trackers, use the equivalent (Linear filter, `az boards query`, `gh issue list
--search`, …). Request up to 10 results. If zero come back, broaden (fewer keywords, or search
full text instead of just the title). Try at most 2 query attempts.

### Step 3 — Present matches
From the results, pick the top 3–5 most relevant. Use AskUserQuestion (single-select) to show
them, each formatted as `[KEY] — Summary text (Status)`. Include a "None of these" option.

- If "None of these" → stop. Tell the user they can link a story later via `/find-story`.
- If they select a story → proceed to Step 4.

### Step 4 — Assign and move to in-progress
1. Resolve the user's tracker user ID (per `tracker-conventions.md`; e.g. from their email).
2. Set the selected story's **assignee** to that user.
3. Transition the story to the project's **`STATE_IN_PROGRESS`** state (use the tracker's
   transition mechanics; discover available transitions only if the direct attempt fails).
4. **Remember the story key** — this is the session's active story. It must prefix every
   commit for the rest of this session.

### Step 5 — Create feature branch
1. Derive a short kebab-case feature name from the story summary (3–5 words max, lowercase,
   hyphens only). Example: `financial-supplement-retrieval`.
2. Run the following against the project's target branch (`<TARGET_BRANCH>`, default `dev` if
   it exists — see CLAUDE.md PR workflow), stopping on any error:
   ```bash
   git fetch origin
   git checkout <TARGET_BRANCH>
   git pull origin <TARGET_BRANCH>
   git checkout -b <GIT_BRANCH_PREFIX>-[feature-name]
   ```
3. Confirm branch creation succeeded and report the branch name to the user.

### Step 6 — Confirm commit convention
Tell the user:
> "Linked to **[STORY-KEY]**: [Story summary]. All commits on
> `<GIT_BRANCH_PREFIX>-[feature-name]` will be prefixed per the project convention
> (`<COMMIT_PREFIX>`)."

---

## MODE 2 — Session Resume on a Feature Branch

Runs automatically at session start if a story key was detected in the branch's commit history
(see CLAUDE.md session-start guidance). No user prompting — just silently apply the convention.

- The active story key is the one detected from `git log` (matched against `ISSUE_KEY_PATTERN`).
- **All commits this session must carry the story key** per `COMMIT_PREFIX`.
- When the user asks to create a PR → automatically trigger MODE 3.

If you cannot determine a story key from commits and the user hasn't specified one, skip
silently — don't interrupt the session.

---

## MODE 3 — PR Completion (triggered when user asks to create a PR)

Run this **before** the normal PR creation steps from CLAUDE.md.

### Step 1 — Identify the active story key
If already known from this session → use it. Otherwise:
```bash
git log --oneline | grep -oE '<ISSUE_KEY_PATTERN>' | head -1
```
If no key found → skip all tracker steps, proceed with normal PR creation only.

### Step 2 — Summarize work done
```bash
git log <TARGET_BRANCH>..HEAD --oneline
```
Use the commit messages to write a concise 3–6 bullet summary of what was implemented.

### Step 3 — Add a tracker comment
Add a comment to the story (per `tracker-conventions.md`) like:
```
PR submitted for review.

Changes implemented:
- [bullet 1 from commit messages]
- [bullet 2 from commit messages]
- ...

Branch: <GIT_BRANCH_PREFIX>-[feature-name]
```
If a PR URL is available at this point, include it.

### Step 4 — Transition to the review state
Transition the story to the project's **`STATE_IN_REVIEW`** state (discover available
transitions only if the direct attempt fails). Then tell the user:
> "Moved **[STORY-KEY]** to <STATE_IN_REVIEW>."

---

## Commit Message Convention (applies for all of MODE 1 and MODE 2)

Once a story is linked, **every commit** carries the story key, following the project's
`COMMIT_PREFIX` from the `tracker-config` block. Common shapes:

```
[ABC-123] feat: add financial supplement S3 retrieval tool     # [<KEY>] prefix
ABC-123: feat: add financial supplement S3 retrieval tool      # <KEY>: prefix
feat: add financial supplement S3 retrieval tool (ABC-123)     # trailing (<KEY>)
```

This applies to ALL commits on the feature branch, including fixup and merge commits, so the
story key survives into the final merge commit for traceability.
