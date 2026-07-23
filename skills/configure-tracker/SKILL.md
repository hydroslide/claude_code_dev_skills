---
name: configure-tracker
description: Determine whether this repo/project is managed by an agile issue tracker (Jira, Linear, Azure DevOps, Shortcut, GitHub Issues, Asana, Rally, …) and record the answer as a tracker-config block in the project's CLAUDE.md. That block is the master flag every story-based behavior reads — when it says TRACKER_MANAGED false, all agile/story instructions are skipped entirely. Run this on a new repo, when the user asks to turn story tracking on/off, when they switch trackers, or when story work is requested in a project that has no tracker-config block yet.
---

# Configure Issue Tracker

This skill answers one question per repo — **"is this project managed by an agile issue
tracker, and if so, which one and how do I reach it?"** — and writes the answer into the
project's `CLAUDE.md` so every future session reads it instead of guessing.

Everything story-shaped in this setup (`find-story`, `feature-from-story`, `create-story`,
story-key commit prefixes, PR close-out) is **gated on the block this skill writes**.

---

## The tracker-config block (canonical format)

Written to the **project** `CLAUDE.md` (repo root; use `.claude/CLAUDE.md` if that's where the
project already keeps its instructions). Always delimited by the HTML comments so it can be
found and rewritten in place:

**Managed project:**

```markdown
<!-- BEGIN tracker-config -->
## Issue tracker integration

**TRACKER_MANAGED:** true

| Setting | Value |
|---|---|
| TRACKER_TOOL | Jira |
| TRACKER_ACCESS | `mcp__claude_ai_Atlassian__*` (cloudId `<id>`) |
| TRACKER_PROJECT | ABC |
| ISSUE_KEY_PATTERN | `[A-Z]+-[0-9]+` |
| ISSUE_URL_TEMPLATE | `https://example.atlassian.net/browse/<KEY>` |
| STATE_IN_PROGRESS | In Progress |
| STATE_IN_REVIEW | In Review |
| COMMIT_PREFIX | `[<KEY>] ` |
| DEFAULT_PARENT | ABC-100 |

Story workflows are ACTIVE for this project. Follow the agile/story instructions in
`CLAUDE.md`: link an issue before feature work, prefix commits with the issue key, and
close the issue out at PR time.
<!-- END tracker-config -->
```

**Unmanaged project:**

```markdown
<!-- BEGIN tracker-config -->
## Issue tracker integration

**TRACKER_MANAGED:** false

This project is NOT managed by an agile issue tracker. **Skip every story-based behavior:**
no issue search before planning, no issue linking, no issue-key commit prefixes, no
session-start story-continuation check, no issue comment/transition at PR time. Do not offer
to set one up unless the user asks. Commits use plain conventional-commit messages; PRs
follow the normal PR workflow with the story close-out step omitted.
<!-- END tracker-config -->
```

Only `TRACKER_MANAGED` is mandatory. Omit any row in the table the user doesn't have or
doesn't care about — a partially filled block is fine and better than an invented value.

---

## Step 1 — Check what already exists

1. Read the project `CLAUDE.md` (repo root) and `.claude/CLAUDE.md` if present.
2. If a `tracker-config` block is already there:
   - If the user invoked this skill to **change** something (turn it off, switch trackers,
     fix a value), show them the current block and go to Step 3.
   - If it was invoked incidentally, just report the current setting and stop. Don't
     re-interview a project that's already answered.
3. If there's no `CLAUDE.md` at all, note that you'll create one (block only — don't
   generate a whole project doc unless asked).

## Step 2 — Gather evidence before asking

Cheap, silent probes so the interview is short and pre-filled. Never ask for something you
can detect:

```bash
git log --oneline -100 | grep -oE '\b[A-Z][A-Z0-9]+-[0-9]+\b' | sort | uniq -c | sort -nr | head
git branch -r --format='%(refname:short)' | head -20
git remote -v
ls -a | grep -iE '\.jira|\.linear|azure-pipelines|\.github'
```

Also check which tracker integrations are actually reachable in this session — available MCP
servers (Atlassian/Jira, Linear, Azure DevOps, Shortcut, Asana, …) and CLIs on PATH
(`gh`, `az`, `linear`, `jira`). What's reachable determines `TRACKER_ACCESS`; if nothing is
reachable, the project can still be tracker-managed — Claude just can't call the tracker and
will do key-prefixing and manual-step prompts only. Say so rather than silently degrading.

If commits show a dominant key prefix (e.g. 43 commits with `ABC-*`), lead with that as the
recommended answer.

## Step 3 — Interview

Use `AskUserQuestion`. Keep it to two rounds, and put the evidence-backed answer first.

**Round 1 (header "Tracker"):** "Is this project managed by an agile issue tracker?"
- **Yes — <detected tool, or "Jira">** (recommended first if evidence found)
- **No — skip all story workflows** (recommended first if no evidence found)
- **Other tracker** (Linear, Azure DevOps / Azure Boards, Shortcut, GitHub Issues, Asana,
  Rally, Trello, Monday, …) — capture via the "Other" free-text path.

If **No** → skip to Step 4 and write the `false` block. Ask nothing else.

**Round 2 (only if Yes)** — batch these, pre-filled from Step 2 evidence:
- **Project/board key or identifier** (e.g. `ABC`, a Linear team key, an Azure Boards
  project). Free-text via "Other" if not detectable.
- **Issue key pattern** — offer the detected one; default `[A-Z][A-Z0-9]+-[0-9]+` (matches
  Jira, Linear, Shortcut-style keys); `#[0-9]+` for GitHub Issues.
- **Commit prefix style** — `[ABC-123] message` / `ABC-123: message` / `message (ABC-123)`.
- **Workflow state names** for "actively being worked" and "awaiting review" (e.g.
  `In Progress` / `In Review`, or `Started` / `In Review`, or `Doing` / `Code Review`).
  These are the only two states the story skills need to know by name.

Optional, ask only if the user volunteers or the tracker obviously needs it: issue URL
template, default parent (epic/project/milestone), and whether a per-tracker conventions
reference should be filled in (see `create-story/references/tracker-conventions.md`).

## Step 4 — Write the block

- Replace an existing `<!-- BEGIN tracker-config -->…<!-- END tracker-config -->` block in
  place. Never append a second one.
- Otherwise append the block to the end of the project `CLAUDE.md`, creating the file if
  needed.
- This is a `CLAUDE.md` write — show the user the exact block before writing it if the file
  already has content you're modifying around.

## Step 5 — Confirm and state the consequences

Tell the user in one or two lines what just changed, concretely:

- Managed: *"Story workflows are ON for this repo — I'll link a `<TOOL>` issue before feature
  work, prefix commits with `[ABC-123]`, and comment + transition the issue when you ask for
  a PR."*
- Unmanaged: *"Story workflows are OFF for this repo — no issue lookups, no key prefixes on
  commits, no tracker steps at PR time. Run `/configure-tracker` if that changes."*

---

## Notes

- **Scope is per-repo by design.** The flag belongs in the project `CLAUDE.md`, not the
  global one — the same user typically has both tracker-managed and personal repos.
- **Absent block = unmanaged.** A repo that has never been configured behaves exactly like
  `TRACKER_MANAGED: false`. Don't nag. The one exception: if the user explicitly asks for
  story work (names an issue key, says "find the ticket for this"), run this skill first to
  capture the answer, then continue with what they asked.
- **Don't invent tracker values.** A wrong project key or state name produces failed API
  calls and confusing output. Leave a row out and let the story skills discover it at
  runtime instead.
