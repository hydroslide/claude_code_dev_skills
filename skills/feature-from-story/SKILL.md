---
name: feature-from-story
description: Kick off feature work from a named issue/story key on whatever agile tracker the project uses (Jira, Linear, Azure DevOps, Shortcut, GitHub Issues, …). When the user provides a story key directly (e.g. "implement ABC-123"), fetch the full story, learn its details, ask for any critical missing info, draft an implementation plan, then wire up branching and commit conventions. Use this instead of find-story MODE 1 when the story key is already known — no search needed. Only runs when the project's CLAUDE.md tracker-config says TRACKER_MANAGED true.
---

# Feature-From-Story Skill

This skill runs when the user has named a specific story key and wants to implement it. It
skips the search phase and goes straight to reading the story, filling gaps, planning, and
setting up the development context. After this skill completes, all downstream behaviors
(commit conventions, parallel-dev, PR workflow, MODE 3) apply exactly as they do for stories
found via `find-story`.

---

## Gate — is this project tracker-managed?

Read the project `CLAUDE.md` `tracker-config` block first (see the `configure-tracker` skill):

- **`TRACKER_MANAGED: false`, or no block** → this project isn't tracker-managed. Don't run
  the tracker steps. If the user pasted something that merely *looks* like a key, treat it as
  ordinary feature work: plan and branch without any tracker linking. Offer
  `/configure-tracker` if they want story tracking on. Stop here on the tracker path.
- **`TRACKER_MANAGED: true`** → read `TRACKER_TOOL`, `TRACKER_ACCESS`, `TRACKER_PROJECT`, the
  state names, `ISSUE_KEY_PATTERN`, `COMMIT_PREFIX`, and the target branch, then proceed.

For the exact tracker calls (fetch / edit / transition / user lookup), follow
`create-story/references/tracker-conventions.md` for this project's tracker.

---

## Step 1 — Extract and Fetch the Story

1. Extract the story key from the user's message (match `ISSUE_KEY_PATTERN`, e.g. `ABC-123`).
2. **Fetch the full issue** by key (per `tracker-conventions.md`).
3. If it has a parent (epic / project / milestone), fetch that too for broader scope.
4. Fetch any linked external resources / remote links the tracker exposes.

---

## Step 2 — Read and Present a Summary

From the fetched data, extract:
- **Summary** (story title)
- **Description** (full text, including any embedded acceptance criteria)
- **Issue type** (story, bug, task, spike, sub-task)
- **Status** and current **assignee**
- **Size / effort estimate**
- **Labels and components** (tech area context)
- **Recent comments** (last 3–5 — often contain clarifications, decisions, or changed scope)
- **Linked issues** (blockers, related items, dependencies)
- **Epic / parent summary** (broader initiative context)

Present a concise 3–5 sentence digest to the user:
> "Here's **[STORY-KEY]** — [Summary]. It's a [type] currently [status]. [Key acceptance
> criteria or goal in 1–2 sentences.] [Any notable context from comments or linked issues.]"

---

## Step 3 — Gap Analysis and Q&A

Before planning, identify what is genuinely unclear and would affect implementation decisions.
Common gaps:
- Acceptance criteria vague or absent
- Technical approach not specified (which service, which API, which data model)
- Ambiguous scope (in vs. out of this story)
- Dependencies on other stories or external systems not called out
- Expected test coverage or definition of done not stated

Use `AskUserQuestion` (up to 2 questions per round, at most 2 rounds) to resolve blockers. Only
ask about things that would cause the plan to differ. If the story is well-specified and the
codebase context covers the rest, skip this step.

---

## Step 4 — Draft an Implementation Plan

Call `EnterPlanMode` and draft a concrete, numbered implementation plan. Include:
- Which files to create or modify (with repo-relative paths where known)
- Integration approach (how it wires into the existing system)
- Testing approach — integration-first per CLAUDE.md standards; call out any infra
  dependencies (credentials, env vars) needed before tests can run
- Definition of done tied to the story's acceptance criteria

Exit plan mode with `ExitPlanMode` to present the plan for approval. Wait for approval before
proceeding to Step 5.

---

## Step 5 — Assign the Story and Move to In-Progress

Once the plan is approved:
1. Resolve the user's tracker user ID (per `tracker-conventions.md`; e.g. from their email).
2. Set the story's **assignee** to that user.
3. Transition the story to the project's **`STATE_IN_PROGRESS`** state (discover available
   transitions only if the direct attempt fails).
4. **Remember the story key** as the session's active story. It must prefix every commit for
   the rest of this session.

---

## Step 6 — Create Feature Branch

1. Derive a short kebab-case suffix from the story summary (3–5 words, lowercase, hyphens
   only). Example: `financial-supplement-retrieval`.
2. Run the following against the project's target branch (`<TARGET_BRANCH>`, default `dev` if
   it exists — see CLAUDE.md PR workflow), stopping on any error:
   ```bash
   git fetch origin
   git checkout <TARGET_BRANCH>
   git pull origin <TARGET_BRANCH>
   git checkout -b <GIT_BRANCH_PREFIX>-[feature-name]
   ```
3. Confirm branch creation succeeded and report the branch name to the user.

---

## Step 7 — Confirm Commit Convention

Tell the user:
> "Linked to **[STORY-KEY]**: [Story summary]. All commits on
> `<GIT_BRANCH_PREFIX>-[feature-name]` will carry the story key per the project convention
> (`<COMMIT_PREFIX>`)."

From this point, every commit follows the project's `COMMIT_PREFIX` (e.g. `[ABC-123] feat:
description of change`). This applies to all commits on the feature branch — including fixup
commits and commits inside parallel-dev session branches — so the story key survives into the
final merge commit.

---

## When PR is Ready

Before normal PR creation steps: invoke **MODE 3 of the `find-story` skill** — it adds a
tracker comment summarizing the work and transitions the story to the review state.
