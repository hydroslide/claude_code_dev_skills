# Development CLAUDE.md Instructions (Depersonalized)

This file is the **content source** for the shared Claude Code development setup. It is a
faithful, depersonalized extraction of the development / Claude-usage / productivity
instructions from the original author's global `~/.claude/CLAUDE.md`, plus notes on which
custom skills each instruction depends on.

It is **not** meant to be dropped into a `CLAUDE.md` verbatim. Instead, [SETUP-GUIDE.md](SETUP-GUIDE.md)
tells a Claude Code session how to (a) personalize the placeholders below, (b) install the
skills in [skills/](skills/), and (c) integrate the relevant instructions into the adopting
user's own `CLAUDE.md`, checking for contradictions first.

All personal values have been replaced with `{{PLACEHOLDER}}` tokens. Anything tracker- or
organization-specific is **not** hardcoded here — it lives in a per-project `tracker-config`
block (see §2 and the `configure-tracker` skill). See the **Token Legend** first.

---

## 1. Token Legend

This setup is tool-agnostic. There are only a handful of **personal** tokens, plus a couple of
**optional** environment tokens. There is **no** organization/tracker default tier — issue
trackers, project keys, and workflow states are captured per-repo at runtime by the
`configure-tracker` skill, not baked into these instructions.

### 1a. Personal tokens — every adopter sets their own

| Token | Meaning | How to obtain |
|-------|---------|---------------|
| `{{USER_FULL_NAME}}` | The adopter's display name | Ask the user |
| `{{USER_EMAIL}}` | The adopter's email | Ask the user |
| `{{GIT_BRANCH_PREFIX}}` | Prefix for personal feature branches (e.g. a username); branches look like `{{GIT_BRANCH_PREFIX}}-my-feature` | Ask the user (commonly their username) |

### 1b. Optional environment tokens — set only if they apply, otherwise omit the related content

| Token | Meaning | Notes |
|-------|---------|-------|
| `{{ENTERPRISE_GITHUB_HOST}}` | Enterprise GitHub host for the `gh` CLI (e.g. `github.example.com`) | Only if the user is on GitHub Enterprise. Public github.com users omit it and drop the reviewer workaround in §5.2. |
| `{{CREDS_REFRESH_URL}}` | URL/tool the user refreshes temporary cloud credentials from | Only if the project runs against a cloud that hands out short-lived creds (see §6.2). Omit entirely otherwise. |

> **Tracker values are not tokens.** A project's tracker tool, project key, issue-key pattern,
> workflow states, commit-prefix style, and default parent all live in that project's
> `CLAUDE.md` `tracker-config` block, written by the `configure-tracker` skill (§2). The story
> skills read them at runtime. This keeps the same setup working across a Jira repo, a Linear
> repo, an Azure DevOps repo, and a repo with no tracker at all.

---

## 2. The agile-tracker flag (read this before any story behavior)

**Every story-based behavior in this setup is gated on a per-repo flag.** A project is either
managed by an agile issue tracker or it isn't, and that answer is recorded in the project's
`CLAUDE.md` in a `tracker-config` block:

```markdown
<!-- BEGIN tracker-config -->
## Issue tracker integration
**TRACKER_MANAGED:** true | false
... (tool, project key, states, commit-prefix style, etc. when true) ...
<!-- END tracker-config -->
```

Rules:

- **No block, or `TRACKER_MANAGED: false`** → **skip ALL agile/story instructions.** No
  session-start story-continuation check (§3.2), no story search before planning (§4), no
  issue linking, no issue-key commit prefixes, no tracker comment/transition at PR time. The
  repo behaves as a plain codebase: conventional-commit messages and the normal PR workflow
  with the story close-out step omitted. Do **not** nag the user to set up a tracker.
- **`TRACKER_MANAGED: true`** → the story workflows in §3 are active; read the block's values
  (tool, access, project key, states, commit-prefix style, default parent) and apply them.
- **Determining the flag:** if a repo has no `tracker-config` block and the situation calls for
  it (a genuinely new repo, or the user asks for story/issue work, or the user asks to turn
  tracking on/off), invoke the **`configure-tracker`** skill. It runs a short interview — "is
  this project managed by an agile tracker, and if so which one?" — and writes the block. An
  absent block is treated as *unmanaged*; don't interrupt normal work to ask.

> Depends on: **`configure-tracker`** (writes/updates the block). All other story skills read it.

---

## 3. Session-start behaviors

### 3.1 Model check (do FIRST, every session)
At the very start of every session, check which model is running (stated in the environment
context, e.g. "You are powered by the model named ..."). If it is a **Sonnet** model (any
`claude-sonnet-*` / "Sonnet" variant), **stop everything** and tell the user immediately — do
not proceed with any other work until they respond. Lead with a clear warning, e.g.:
"⚠️ This session is running on Sonnet (`<model id>`). Stopping as requested."

> *Rationale:* the author wants a deliberate opt-in before doing real work on a lower-capability
> model. **Candidate for a SessionStart hook** (see §8).

### 3.2 Story continuation check (silent, every session — TRACKER-GATED)
After the model check, **only if the project is `TRACKER_MANAGED: true`** (§2), silently inspect
the current git branch for an in-flight story:

1. Run `git branch --show-current`.
2. If the branch matches `{{GIT_BRANCH_PREFIX}}-*` (a personal feature branch):
   - Run `git log --oneline | grep -oE '<ISSUE_KEY_PATTERN>' | head -1` (the pattern comes from
     the `tracker-config` block; default `\b[A-Z][A-Z0-9]+-[0-9]+\b`).
   - If a story key is found (e.g. `ABC-42`): **remember it as the session's active story key**
     — do not announce it — and silently carry it into every commit (per the block's
     `COMMIT_PREFIX` style) for the rest of the session.
   - When the user later asks to create a PR → run **MODE 3 of the `find-story` skill**
     (comment + status transition) before the normal PR steps.
   - If no story key is found in commits → do nothing; the user can invoke `/find-story` manually.
3. On `dev`, `main`, or any non-`{{GIT_BRANCH_PREFIX}}-*` branch: do nothing.

If the project is **not** tracker-managed, skip this check entirely.

> Depends on: **`find-story`** (MODE 2 resume + MODE 3 close-out). **Candidate for a
> SessionStart hook** (see §8).

### 3.3 Settings check (detect-and-report, every session)
After the model check, inspect the current project's `.claude/settings.json` and
`.claude/settings.local.json`. Flag anything that fights the permissive global setup:
- a `defaultMode` more restrictive than `auto` (`default`/`manual`/`plan`/`acceptEdits`/`dontAsk`) —
  being local, it wins over the global `auto`;
- `ask` or `deny` rules that would block/prompt routine dev work.

If found, **report what and where and offer to fix — then wait for approval** before changing
anything. Local `allow` bloat is harmless (leave it). Company-managed `deny` rules can't be
changed (don't try). If nothing conflicts, don't mention it. (Full permission philosophy in §7.)

---

## 4. Story workflows (custom skills — TRACKER-GATED)

**All of §4 applies only when the project is `TRACKER_MANAGED: true` (§2).** If it isn't, ignore
this whole section — no story search, no linking, no key prefixes.

The author drives all issue-tracker work through custom skills that read the project's
`tracker-config` block and its `tracker-conventions.md` reference, so the same routing works
whether the tracker is Jira, Linear, Azure DevOps, Shortcut, GitHub Issues, or another. The
routing rules below decide which skill fires.

### 4.1 Named story → immediate feature kickoff
When the user names a specific story key (matching the project's `ISSUE_KEY_PATTERN`, e.g.
`ABC-123`) **and** the intent is to implement/plan it, invoke the **`feature-from-story`** skill
immediately. Detection: the message contains a story key **and** implementation/planning intent
(words like "implement", "build", "fix", "work on", "plan", "start", "let's do", "pick up").
Applies to the first message of a session and to any plan request naming a key.
- **Skip** if a story key is already active this session (that's the §3.2 resume path).
- Do **not** use `find-story` MODE 1 here — the story is already identified; `feature-from-story`
  fetches it directly, fills gaps via Q&A, and drafts the plan before branching.

### 4.2 Unknown story → search (plan-mode trigger)
When a plan is shaping up as **feature work** (new functionality, bug fix, refactor, or any
substantive code change — not mere exploration) and **no key was named**, invoke
**`find-story` MODE 1** to search the tracker for a matching story before exiting plan mode.
Trigger conditions (all must hold): the project is tracker-managed; the plan includes real
implementation steps; no story linked yet this session; the branch is not already a
`{{GIT_BRANCH_PREFIX}}-*` feature branch.

### 4.3 Authoring/maintaining story content → create-story
When the intent is to **author or maintain issue content** in the project's tracker — create a
story, edit fields, transition status, add a comment, or look a story up — invoke
**`create-story`**. This is the PM/authoring workflow, distinct from the implement-in-code
skills above. Light touch: for a quick lookup or single edit/transition, just do it — don't run
a full new-story interview.

### 4.4 Commit convention once a story is linked
Once any skill links a story, **carry the key on every commit** for the whole session (per the
`tracker-config` block's `COMMIT_PREFIX` style), including inside parallel-dev session branches
so the key survives into the final merge commit. Common shapes:
```
[ABC-123] feat: description of change
ABC-123: feat: description of change
feat: description of change (ABC-123)
```

### 4.5 PR completion
When the user asks to create a PR and a story is active this session, run **`find-story`
MODE 3 first** (add a tracker comment summarizing the work + transition the story to the review
state), then proceed with the normal PR steps (§5).

> Depends on: **`feature-from-story`**, **`find-story`**, **`create-story`**.

---

## 5. Parallel session development (custom skills)

> The author assumes **at least one other Claude session may be working on the same codebase
> simultaneously.** These instructions and skills exist to keep parallel sessions from clobbering
> each other, and to *understand* what those other sessions are doing. (These skills are
> tracker-agnostic — they apply whether or not the repo is tracker-managed.)

### 5.1 Before every code change → parallel-dev
**Before making any code change**, invoke the **`parallel-dev`** skill. It will:
- Create an isolated session branch (branch-only by default; VSCode Source Control keeps working).
- Check `git status` of every file before the first edit — auto-escalate to a sibling-dir git
  worktree if a file is already being modified by another session.
- Enforce strict per-file staging (never `git add .`).
- Merge back to the feature branch at commit time and refresh the session branch for the next
  unit of work.

### 5.2 On merge conflicts → smart-merge
If a merge has conflicts, invoke the **`smart-merge`** skill — it reads both sides' intent,
classifies each hunk, and weaves the changes together surgically (never leaving conflict markers).

### 5.3 Reading other Claude sessions' logs → read-parallel-sessions
When parallel-session intent is unclear during conflict resolution, `smart-merge` calls
**`read-parallel-sessions`**, which **reads other active and recent Claude Code session logs for
the current project** to understand what concurrent sessions are working on. It can also be
invoked **directly** any time you want a situational picture — e.g. the user asks *"what are the
other sessions working on?"* or *"check parallel sessions."* Mechanism:
- Session transcripts live at `~/.claude/projects/<project-slug>/<session-uuid>.jsonl`
  (project-slug = the repo's absolute path with `/` replaced by `-`).
- Live session metadata lives at `~/.claude/sessions/<pid>.json` (has sessionId, cwd, startedAt, name).
- It summarizes each session's title, branch, last prompt, focus, and likely files touched
  (spawning a subagent per log), and excludes the current session.

> Depends on: **`parallel-dev`**, **`smart-merge`**, **`read-parallel-sessions`**.

---

## 6. Git, commits, and pull requests

### 6.1 Commit hygiene — staged-files check (before EVERY commit)
`git commit` writes the entire staged index, so a pre-existing staged change can silently ride
along. Prevent that:
- **Stage by explicit path only:** `git add path/a path/b`. **Never** `git add -A`, `git add .`,
  `git add -u`, or a bare directory/glob.
- Right before committing: run `git diff --cached --name-only` (and `git status --short`) and read
  the list. Confirm every staged path belongs to the change described in your commit message.
- If unrelated staged files appear: note exactly which, unstage them
  (`git restore --staged <files>`), commit only the related files, then re-stage the unrelated
  ones afterward so the user gets them back exactly as they were.
- Do **not** modify, delete, or "clean up" any working-tree change that isn't part of the commit
  you were asked to make.
- If anything seems amiss and there's any doubt, **stop and ask** (Q&A tool) rather than guessing.

> **Candidate for a PreToolUse hook / dedicated skill** (see §8).

### 6.2 Pull request workflow
When the user says a feature is complete:

0. **If the project is tracker-managed and a story is active this session:** run `find-story`
   MODE 3 first (§4.5). On an unmanaged repo, skip this step.
1. **Check available branches** with `git branch -r` before anything else.
2. **Target branch:** default to `dev` if it exists exactly — this is almost always correct.
   If there's no exact `dev`, check available branches and confirm the target with the user.
   **Never assume `main`** unless explicitly confirmed.
3. **Identify reviewers** from recent contributors to the target branch:
   `git log <target-branch> --format="%an" | head -20 | sort | uniq -c | sort -nr`.
4. **Create the PR** using the standard body format (below).
5. **Present the top 3–4 recent contributors as reviewer options** via the Q&A tool and let the
   user choose.

**Standard PR body:**
```markdown
# Proposed changes

Summary of changes. If it fixes a bug or resolves a feature request, link to that issue.

## Types of changes

What types of changes does your code introduce to the Project?
_Put an `x` in the boxes that apply_

- [ ] Bugfix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation Update (if none of the other choices apply)

## Further comments

If this is a relatively large or complex change, then perhaps a draft PR is more appropriate to get more team collaboration going.
```

**Enterprise GitHub reviewer workaround** *(only if `{{ENTERPRISE_GITHUB_HOST}}` is set —
public github.com users skip this):* `gh pr edit --add-reviewer` can fail on enterprise GitHub
with a "Projects (classic) is being deprecated" GraphQL error. Use the REST API directly instead:
```bash
REPO_URL=$(git remote get-url origin)   # extract OWNER/REPO from this
GH_HOST={{ENTERPRISE_GITHUB_HOST}} gh api repos/OWNER/REPO/pulls/PR_NUMBER/requested_reviewers \
  -X POST --field "reviewers[]=username1" --field "reviewers[]=username2"
```
Key points: set `GH_HOST={{ENTERPRISE_GITHUB_HOST}}`; use `gh api` (not `gh pr edit`); one
`--field "reviewers[]=username"` per reviewer; extract `OWNER/REPO` dynamically from the remote.

> **Candidate for a dedicated skill** (see §8).

---

## 7. Environment, testing, and permissions

### 7.1 Testing standards & philosophy
**Always prefer full integration tests over mocked unit tests.** Hierarchy: (1) full integration
tests with real dependencies and startup paths; (2) partial integration (real libraries, mocked
external services); (3) unit tests with mocks only when integration isn't feasible. Always include
at least one smoke test exercising the full path; test real startup, not just isolated components;
validate config loading and dependency injection with real classes.

**Integration test failure protocol** — when an integration test fails due to infrastructure
(credentials, expired tokens, missing services): **do NOT immediately pivot to mocks.** Instead:
1. **Stop** the testing process.
2. **Document the specific error.**
3. **Give clear guidance** on what the user must do to resolve it.
4. **Wait** for the user to confirm they fixed it, or to explicitly request a pivot to mocks.
5. **Only then** continue.

> *Rationale:* mock-heavy testing creates false confidence; integration failures often reveal real
> implementation issues.

### 7.2 Expired cloud credentials (optional — only if the project uses short-lived creds)
This applies only to scripts/commands that hit a cloud provider whose credentials expire (a
`{{CREDS_REFRESH_URL}}` was set during setup) — **not** to Claude Code's own model backend. If
the project doesn't use short-lived cloud creds, omit this section entirely.

- Temp creds are refreshed via **{{CREDS_REFRESH_URL}}** (a browser tool or CLI that writes fresh
  creds into the provider's standard credentials location/profile).
- If the environment may carry a stale profile that shadows the refreshed one, run the provider's
  commands with the correct profile explicitly.
- **On any expired-token error** (e.g. `ExpiredToken`, `ExpiredTokenException`, "security token …
  expired", `InvalidClientTokenId`, or the provider's equivalent): do **not** fall back to mocks.
  **Stop**, tell the user their token is expired, and ask them to refresh it at
  {{CREDS_REFRESH_URL}}. **Wait** for confirmation, then re-run — fresh creds are re-read on the
  next call/process.

> This is the cloud-credential instance of the integration-test failure protocol (§7.1).

### 7.3 Using web search generously
Use web searches generously. When the user mentions a framework or SDK, or anything vaguely
technical you're not intimately familiar with, search the web to gather more data before planning —
more info produces better plans and solutions.

### 7.4 Editing Claude Code skills / `.claude/` files
Files under any `.claude/` tree (`.claude/skills`, `.claude/settings*.json`, hooks, and
`~/.claude/` itself) are **confirmation-gated on every Edit/Write even in accept-edits mode**,
because they can change agent behavior. To avoid a prompt on every save: **edit in a working
folder OUTSIDE `.claude/`** (a scratchpad or gitignored staging dir), then sync into place with a
single Bash `cp` (Bash command permissions are honored, so the copy doesn't prompt). Seed once with
`cp -R .claude/skills/<name>/. <workdir>/`, make all edits in `<workdir>/`, smoke-test there, then
`cp` back when ready. Reserve in-place `.claude/` edits for the final sync.

### 7.5 Permission philosophy & the guardrail mechanism
**Goal:** keep Claude Code as prompt-free as possible — maximum permissiveness with only minimal
guardrails against genuinely dangerous operations — and make those guardrails hold regardless of
any project's local settings.

Verified facts that shape the approach (per official docs):
- **Settings precedence is `Managed > CLI > Local > Project > User(global)`.** The global
  `~/.claude/settings.json` is *lowest* priority, so it can never override a *scalar* (like
  `defaultMode`) set in a project's local settings. "Global cascades over local" for scalars is
  impossible — don't attempt it.
- **The override that DOES work is `deny` rules.** `allow`/`deny`/`ask` arrays **merge** across all
  scopes, and **`deny` is evaluated before any `allow`, in every mode, from any scope.** So a
  user-scope (global) `deny` can't be loosened by any local `allow`. Put "guardrails that must hold
  everywhere" in the global `deny` list — that, not scalar precedence, is the real mechanism.
- **`auto` mode is the most permissive available** where corporate managed settings set
  `"disableBypassPermissionsMode": true` (which blocks true bypass / `--dangerously-skip-permissions`).
  Use `defaultMode: "auto"` in global settings. Don't propose bypass mode.
- **Managed settings may already deny the worst, un-overridably** (e.g. `Bash(curl:*)`, all recursive
  `rm`, reads/writes of `.env` / `secrets/**`). Never try to "fix" or override managed `deny` rules —
  you can't, and shouldn't.

(The session-start settings *check* that enforces this is in §3.3.)

> Overlaps with the built-in **`update-config`** and **`fewer-permission-prompts`** skills
> (see [SETUP-GUIDE.md](SETUP-GUIDE.md) → "Recommended built-in skills").

---

## 8. Candidate skills / hooks not yet extracted

These instructions currently live only as prose in `CLAUDE.md` but are self-contained procedures —
good candidates to promote into their own skills or automate as hooks. Called out per the author's
note that "there may be skills in claude.md that I haven't actually extracted as skills yet."

| Instruction (section) | Suggested form | Why |
|---|---|---|
| Model check (§3.1) | **SessionStart hook** | Deterministic, must run first every session |
| Story continuation check (§3.2) | **SessionStart hook** | Silent, tracker-gated branch inspection; better as a hook than prose |
| Settings check (§3.3) | **SessionStart hook** or skill | Repeatable detect-and-report procedure |
| Commit hygiene / staged-files check (§6.1) | **Skill** or **PreToolUse(Bash git commit) hook** | Self-contained checklist run before every commit |
| Pull request workflow (§6.2) | **Skill** (e.g. `create-pr`) | Multi-step procedure with a fixed template + reviewer selection + enterprise workaround |
| Integration-test failure protocol (§7.1) | **Skill** or documented policy | Repeatable stop/report/wait procedure |
| Expired-cloud-credential protocol (§7.2) | **Skill** or **PreToolUse hook** | Repeatable stop/report/wait on a specific error class |
| `.claude/` edit-outside-then-cp workflow (§7.4) | **Skill** | Repeatable meta-workflow for skill development |

See [SETUP-GUIDE.md](SETUP-GUIDE.md) for how an adopting session should treat these (offer to
extract, or fold into `CLAUDE.md` as prose for now).
