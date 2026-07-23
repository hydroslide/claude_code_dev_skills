# Shared Claude Code Development Setup

A portable, depersonalized package of a Claude Code development environment — the custom skills
plus the `CLAUDE.md` instructions that drive agile/issue-tracker workflows, parallel-session
isolation, git/commit hygiene, and pull requests.

It is **tracker-agnostic**: the story workflows work with any agile tool (Jira, Linear, Azure
DevOps / Azure Boards, Shortcut, GitHub Issues, Asana, Rally, …), and they can be **switched off
entirely per repo** when a project isn't managed by a tracker at all.

Hand this folder (or a Claude Code session pointed at it) to a teammate and they get the same
setup, personalized to them.

## The tracker flag (how story workflows turn on and off)

Every story-based behavior is gated on a per-repo flag. The `configure-tracker` skill runs a short
interview — *"is this project managed by an agile tracker, and if so which one?"* — and writes a
`tracker-config` block into that repo's `CLAUDE.md`:

- **`TRACKER_MANAGED: true`** → story workflows are active; the block also records the tool, project
  key, issue-key pattern, workflow state names, and commit-prefix style the skills read at runtime.
- **`TRACKER_MANAGED: false`** (or no block at all) → **all agile/story instructions are skipped** —
  no issue lookups, no key-prefixed commits, no tracker steps at PR time. The repo behaves as a
  plain codebase.

The same global setup therefore serves tracker-managed repos and personal/unmanaged repos without
any changes.

## What's here

| Path | What it is |
|---|---|
| [skills/](skills/) | Seven tokenized custom skills, ready to install (see below). |
| [CLAUDE-MD-INSTRUCTIONS.md](CLAUDE-MD-INSTRUCTIONS.md) | The depersonalized `CLAUDE.md` instruction content + the **Token Legend**. The content source. |
| [SETUP-GUIDE.md](SETUP-GUIDE.md) | Instructions **for a Claude Code session** to recreate the whole setup: gather personal info via Q&A, install + personalize the skills, and integrate the instructions into the user's own `CLAUDE.md` after checking for contradictions. |

## The skills

| Skill | Purpose |
|---|---|
| [configure-tracker](skills/configure-tracker/) | Interview whether a repo is managed by an agile tracker (and which one), then write the `tracker-config` flag block into the project `CLAUDE.md`. This is the master switch every story behavior reads. |
| [create-story](skills/create-story/) | Author/maintain issue content (create, edit, transition, comment) to team field standards, on whatever tracker the repo uses. Includes a fill-in `references/tracker-conventions.md` template. |
| [feature-from-story](skills/feature-from-story/) | Kick off feature work from a named issue key: fetch the story, fill gaps, plan, branch, set commit convention. |
| [find-story](skills/find-story/) | Full story lifecycle for a feature branch: search for a story (MODE 1), resume at session start (MODE 2), close out at PR time (MODE 3). |
| [parallel-dev](skills/parallel-dev/) | Isolate each session on a temporary branch, auto-escalate to a git worktree on file conflict, merge back and refresh at commit time. |
| [smart-merge](skills/smart-merge/) | Resolve merge conflicts surgically by reading both sides' intent and weaving changes. |
| [read-parallel-sessions](skills/read-parallel-sessions/) | Read other active/recent Claude Code session logs for this project to understand what parallel sessions are doing. |

The three story skills (`create-story`, `feature-from-story`, `find-story`) are all gated on the
`tracker-config` flag — they do nothing in a repo that isn't tracker-managed. The parallel-dev
skills are tracker-agnostic and always apply.

## How to use it

Point a Claude Code session at this folder and say:

> "Follow SETUP-GUIDE.md to set up my Claude Code development environment."

The session will ask you a few questions (name, email, branch prefix; which features you want),
install and personalize the skills, merge the instructions into your `CLAUDE.md` — flagging any
conflicts with what you already have before changing anything — and optionally run
`configure-tracker` against your current repo.

## Personalization model

There is no organization/company tier to configure. Only a few placeholders exist:

- **Personal** (`{{USER_FULL_NAME}}`, `{{USER_EMAIL}}`, `{{GIT_BRANCH_PREFIX}}`) — each adopter
  sets their own.
- **Optional environment** (`{{ENTERPRISE_GITHUB_HOST}}` for GitHub Enterprise users;
  `{{CREDS_REFRESH_URL}}` for projects on a cloud that issues short-lived credentials) — set only
  if they apply; otherwise the related content is dropped.

Everything tracker-specific — tool, project key, workflow states, field IDs, commit-prefix style —
is captured **per repo at runtime** in the `tracker-config` block and the per-project
`tracker-conventions.md`, not as global tokens.

Full details: [CLAUDE-MD-INSTRUCTIONS.md → Token Legend](CLAUDE-MD-INSTRUCTIONS.md#1-token-legend)
and [§2 The agile-tracker flag](CLAUDE-MD-INSTRUCTIONS.md#2-the-agile-tracker-flag-read-this-before-any-story-behavior).
