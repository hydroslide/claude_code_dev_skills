# Setup Guide — Recreate This Claude Code Development Environment

**You are a Claude Code session. This document is your task.** Follow it top to bottom to install
a shared development setup onto the current user's machine: install the custom skills in
[skills/](skills/), personalize them, and integrate the associated instructions into the user's
own `CLAUDE.md` — after checking for and resolving any contradictions with what's already there.

Your inputs:
- [skills/](skills/) — seven tokenized custom skills (`configure-tracker`, the three story
  skills, and the three parallel-dev skills).
- [CLAUDE-MD-INSTRUCTIONS.md](CLAUDE-MD-INSTRUCTIONS.md) — the depersonalized instruction content
  and the authoritative **Token Legend**.

This setup is **tracker-agnostic**. It does not assume Jira, or any particular company. Issue
tracking is optional and per-repo: the `configure-tracker` skill decides, for each project,
whether the agile/story workflows apply at all and which tool they target.

Use the **`AskUserQuestion`** tool for every choice below (batch related questions, offer sensible
defaults, mark the recommended option first). Do not guess at personal values — collect them.

---

## Phase 0 — Orient

1. Read [CLAUDE-MD-INSTRUCTIONS.md](CLAUDE-MD-INSTRUCTIONS.md) in full, especially the **Token
   Legend** (§1) and the **agile-tracker flag** (§2). Build an internal list of every `{{TOKEN}}`
   you will need to fill — there are only a few, all personal or optional.
2. List the skills you will install:
   ```bash
   find skills -maxdepth 2 -name '*.md' | sort
   ```
   Expected: `configure-tracker`, `create-story` (+ `references/tracker-conventions.md`),
   `feature-from-story`, `find-story`, `parallel-dev`, `read-parallel-sessions`, `smart-merge`.

---

## Phase 1 — Gather personalization (Q&A)

### 1a. Feature applicability
Ask which parts of the setup the user actually wants (skip installing/integrating the rest):

**Q (header "Features", multi-select):** "Which parts of this setup do you want?"
- Agile/story workflows (`configure-tracker`, `create-story`, `feature-from-story`, `find-story`)
- Parallel-session isolation + log reading (`parallel-dev`, `smart-merge`, `read-parallel-sessions`)
- Git / commit-hygiene / PR instructions (CLAUDE.md only)
- Testing + permissions instructions (CLAUDE.md only)

> Note: even if the user takes the story workflows, they stay **dormant** in any repo until
> `configure-tracker` marks that repo `TRACKER_MANAGED: true`. Installing them is safe and
> low-commitment.

### 1b. Personal tokens (always collect)
Collect these via Q&A (free-text via the "Other" path, or ask in prose for open strings):
- `{{USER_FULL_NAME}}`, `{{USER_EMAIL}}`, `{{GIT_BRANCH_PREFIX}}` (their personal feature-branch
  prefix — often their username).

### 1c. Optional environment tokens
Ask only if relevant; leave unset and drop the associated content otherwise:
- `{{ENTERPRISE_GITHUB_HOST}}` — only if the user is on **GitHub Enterprise** (enables the PR
  reviewer workaround in CLAUDE-MD §6.2). Public github.com users: leave unset and drop that
  workaround.
- `{{CREDS_REFRESH_URL}}` — only if the user's projects run against a **cloud that issues
  short-lived credentials** they refresh from a specific URL/tool (enables CLAUDE-MD §7.2). Omit
  entirely otherwise.

> **No tracker tokens here.** Project keys, cloud IDs, workflow states, commit-prefix style, and
> the tracker tool itself are captured **per-repo at runtime** by `configure-tracker`, not during
> this global setup.

### 1d. Build the token map
Assemble a single `{{TOKEN}} → value` map (personal + any optional env tokens). Confirm it back to
the user in one message before you start writing files.

---

## Phase 2 — Install the skills

1. **Choose the install location:**

   **Q (header "Skill scope"):** "Install these skills globally (all your projects) or just this
   project?"
   - **Global — `~/.claude/skills/` (Recommended)** — available in every project.
   - **Project — `<repo>/.claude/skills/`** — scoped to the current repo.

2. **Copy** each skill directory from `skills/` into the chosen location. Do not overwrite an
   existing skill of the same name without asking (if one exists, show the user and ask whether to
   overwrite, skip, or install under a suffixed name).

3. **Fill the tokens** in the copied files. Replace every `{{TOKEN}}` with its mapped value across
   all copied `*.md` files. A reliable approach (macOS/BSD `sed`, one `-e` per token, `|` delimiter
   to avoid clashing with `/` in URLs):
   ```bash
   # For each installed skill file:
   sed -i '' -e 's|{{USER_FULL_NAME}}|<value>|g' -e 's|{{USER_EMAIL}}|<value>|g' \
             -e 's|{{GIT_BRANCH_PREFIX}}|<value>|g' "$f"
   ```
   The story skills mostly use **bracketed `<PLACEHOLDER>` markers** (e.g. `<TRACKER_TOOL>`,
   `<STATE_IN_PROGRESS>`) rather than `{{TOKENS}}` — those are filled **per-repo at runtime** from
   the `tracker-config` block, so **leave them as-is**. Only the `{{...}}` tokens get replaced now.

4. **Verify no personal tokens remain** (the `<...>` runtime markers are expected to stay):
   ```bash
   grep -rnE '\{\{[A-Z_]+\}\}' <install-dir>/<skill-dirs> || echo "all {{tokens}} filled"
   ```

5. **`tracker-conventions.md` is a template, not data.** Unlike the old Jira-specific reference,
   this file ships as a fill-in-the-blank template. Leave it untouched during install — it gets
   populated per-project the first time `configure-tracker` / `create-story` runs against a real
   tracker (or the user fills it in by hand for their tracker).

6. Report which skills were installed and where.

---

## Phase 3 — Contradiction check BEFORE integrating (do this before writing any CLAUDE.md)

This is the most important step. Do **not** blindly append the new instructions.

1. **Locate the user's existing instruction files:**
   - Global: `~/.claude/CLAUDE.md`
   - Project: `<repo>/CLAUDE.md` and `<repo>/.claude/CLAUDE.md` (if present)
   Read whichever exist.

2. **Compare** each instruction you plan to add (from CLAUDE-MD-INSTRUCTIONS.md, filtered by the
   features chosen in 1a) against what those files already say. Look for genuine conflicts, e.g.:
   - Different branch/target conventions (e.g. existing "PR into `main`" vs new "PR into `dev`").
   - Different staging rules (e.g. existing guidance that allows `git add -A` vs new explicit-path-only).
   - Different testing philosophy (e.g. existing "unit tests are fine" vs new integration-first).
   - Different permission/mode guidance (e.g. existing `defaultMode` guidance vs new `auto`).
   - Different commit-message conventions.
   - Overlapping session-start behaviors that would run twice or disagree.

3. **For each conflict found, surface it clearly and let the user decide.** Present:
   - **What** conflicts (the specific behavior).
   - **Why** it's a problem (what goes wrong if both instructions coexist).
   - **Which source** each side came from: the **NEW** package (name the section of
     CLAUDE-MD-INSTRUCTIONS.md) vs **EXISTING** (name the exact file — global `~/.claude/CLAUDE.md`
     or the specific project file).
   - **Your recommendation** and one-line rationale.

   Then ask with `AskUserQuestion` (one question per conflict, or batch a few), options like:
   - "Keep EXISTING (`~/.claude/CLAUDE.md`)"
   - "Adopt NEW (from this package)"
   - "Merge both — <describe the reconciled rule>"

   Record each decision. If **no** conflicts are found, say so and proceed.

---

## Phase 4 — Integrate into CLAUDE.md (optimized, not pasted)

Only after Phase 3 decisions are settled:

1. **Choose target file:**

   **Q (header "Instr. scope"):** "Where should these instructions live?"
   - **Global — `~/.claude/CLAUDE.md` (Recommended)** — applies to all projects.
   - **Project — `<repo>/CLAUDE.md`** — scoped to this repo.

2. **Integrate, don't dump.** Rewrite the chosen instructions to be maximally effective for Claude:
   - Imperative voice, second person, tight; group related rules under clear headers.
   - Merge with the user's existing content rather than duplicating — if a topic already has a
     section, extend it per the Phase 3 decision instead of adding a parallel section.
   - Fill all `{{TOKENS}}` with the user's mapped values; leave `<runtime markers>` alone.
   - Only include content for features the user selected in 1a. Drop the story/testing/creds
     sections they opted out of.
   - **Preserve the tracker gate (§2).** The agile/story instructions must stay explicitly gated
     on the per-repo `tracker-config` flag — don't flatten them into unconditional rules. This is
     what lets the same global CLAUDE.md serve tracker-managed and plain repos alike.
   - Preserve the operational specifics that give these instructions their value: the exact git
     commands, the staged-files procedure, the PR body template, the enterprise `gh api` reviewer
     workaround (if `{{ENTERPRISE_GITHUB_HOST}}` set), the integration-test failure protocol, and
     the permission `deny`-merge mechanism.
   - Reference the installed skills by name so the routing rules (§4, §5 of the instructions) point
     at real, installed skills.

3. **Back up before writing:** copy the existing target to `CLAUDE.md.bak-<stamp>` (ask the user to
   provide a timestamp/label, or use a fixed suffix — do not call `Date.now()`), then write the
   merged result.

4. **Candidate hooks/skills (§8 of the instructions):** for the session-start behaviors (model
   check, story-continuation check, settings check), the commit-hygiene check, the PR workflow, and
   the creds/skill-dev procedures, ask whether the user wants them (a) left as `CLAUDE.md` prose for
   now, or (b) promoted into hooks/skills. If (b), offer to invoke the built-in `update-config`
   skill to wire up hooks. Don't build them unprompted.

---

## Phase 5 — Configure the current repo's tracker (optional, if story workflows were chosen)

If the user took the agile/story workflows in 1a, offer to run **`configure-tracker`** against the
current repository right now so it starts in a known state:

**Q (header "Tracker now?"):** "Want me to set the issue-tracker flag for *this* repo now?"
- **Yes — run `configure-tracker`** → it interviews (managed? which tool? project key? states?
  commit-prefix style?) and writes the `tracker-config` block into this repo's `CLAUDE.md`.
- **No — leave it** → the repo stays **unmanaged by default** (all story behaviors skipped) until
  `configure-tracker` is run later.

Explain the consequence either way: **an unconfigured repo behaves as `TRACKER_MANAGED: false`** —
no issue lookups, no key prefixes, no tracker steps at PR time. Nothing story-related fires until a
repo is explicitly marked managed.

---

## Phase 6 — Recommended built-in skills

Independently of the custom skills, the original author leans on several **built-in** Claude Code
skills. Mention these to the user as recommended (they ship with Claude Code — nothing to install):

| Built-in skill | Use it for |
|---|---|
| `simplify` | Review changed code for reuse/simplification/efficiency and apply the cleanups (quality, not bug-hunting). |
| `fewer-permission-prompts` | Scan transcripts and add a prioritized allowlist to `.claude/settings.json` to reduce prompts. |
| `update-config` | Configure the harness via `settings.json` — permissions, env vars, and **hooks** (needed for any "always do X" automation). |
| `run` | Launch/drive the project's app to confirm a change works in the real app. |
| `review` | Review a GitHub pull request. |
| `security-review` | Security review of pending changes on the current branch. |
| `claude-api` | Reference for the Claude API / Anthropic SDK when building AI apps (model IDs, pricing, tool use, caching). |

These pair naturally with the setup: `simplify` + `review` + `security-review` around the PR
workflow (§6.2 of the instructions), `update-config` + `fewer-permission-prompts` around the
permission philosophy (§7.5), and `claude-api` for AI-app development.

---

## Phase 7 — Verify and summarize

1. Confirm: skills installed (list paths), no stray unfilled `{{tokens}}`, `CLAUDE.md` updated (and
   backed up).
2. Summarize for the user:
   - Which skills were installed and where.
   - Which instruction sections were added, merged, or skipped.
   - Every contradiction found and the decision taken for each.
   - The tracker state of the current repo (managed by which tool, or unmanaged).
   - Any follow-ups (tracker-conventions.md to fill for a given tracker, hooks offered).
3. Suggest a quick smoke test: start a new session and confirm the skills appear in the skill list,
   the session-start behaviors fire as expected, and — in an unmanaged repo — no story behavior
   triggers.
