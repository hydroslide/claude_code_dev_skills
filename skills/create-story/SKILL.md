---
name: create-story
description: Author or maintain issue/story content in the project's agile tracker (Jira, Linear, Azure DevOps, Shortcut, GitHub Issues, …) — create a story, edit fields, transition status, add a comment, or look one up — to the team's field standards. This is the PM/authoring workflow (the story's own content and status), NOT implementing a story in code (use feature-from-story / find-story for that). Also handles quick lookups and single-field edits without a full interview.
---

# Create / Update Story

Authoring and maintaining issue **content** in the project's agile tracker: create stories,
edit fields, change status, add comments, look things up. This is a product-management /
authoring workflow.

**Distinct from the dev-implementation skills** — do not confuse them:
- `feature-from-story` / `find-story` → link a story to a feature branch to **implement it in
  code** (branch, plan, commits, PR).
- **This skill** → the **story itself** — its content, fields, or status — with no code change
  involved.

---

## Gate — is this project tracker-managed?

Before doing anything, confirm the project uses an issue tracker:

1. Read the project `CLAUDE.md` for a `tracker-config` block (see the `configure-tracker`
   skill).
2. **`TRACKER_MANAGED: false`, or no block at all** → this project isn't tracker-managed.
   Don't author stories. Tell the user the repo has no tracker configured and offer to run
   `/configure-tracker` if they want to enable one. Stop.
3. **`TRACKER_MANAGED: true`** → read `TRACKER_TOOL`, `TRACKER_ACCESS`, `TRACKER_PROJECT`,
   and the state names from the block, then proceed. These replace every bracketed
   `<PLACEHOLDER>` below.

---

## Philosophy — match effort to the ask (light touch)

The user often just wants to read or tweak something. Do the lightest thing that satisfies the
request; **don't push a full new-story interview when the user only wants to look something up,
make a quick edit, or change status.**

- **Lookup** → fetch the issue, report what they asked, stop.
- **Single edit / transition / comment** → do it directly with minimal Q&A.
- **New story** → run the creation flow below, with depth scaled to the target status.
- **Paraphrasing agreement** (state once, at the start of any content-authoring flow): you
  formalize descriptions and acceptance criteria unless the user quotes text they want kept
  verbatim.
- **Autonomous after approval:** once the user confirms the plan/content, execute the whole
  sequence (create → edit → transition → comment) without per-step check-ins.
- **Propose-and-confirm, not open-ended:** once you have enough context, draft the title /
  description / acceptance criteria and present them for a one-click accept via
  `AskUserQuestion` (e.g. `["Use it", "Let me revise"]`) rather than asking open questions.
- **No filler in tracker comments** — skip closers like "ready to transition" or "acceptance
  criteria met."
- Ask clarifying questions **one topic at a time**, batching independent bounded choices into
  a single `AskUserQuestion` call. Re-evaluate queued questions after each answer and drop any
  that became moot (e.g. if the target status is the earliest backlog state, skip
  sizing/assignee questions).

---

## The field standards live in the reference — read it before writing

Trackers differ wildly in field names, required fields, sizing scales, status workflows, and
transition mechanics. Before any create / edit / transition, read
**`references/tracker-conventions.md`** — the per-project reference filled in for *this*
tracker. It holds the exact field identifiers, option values, status map, transition rules,
and any rich-text/description format quirks.

- If that reference is **filled in** for the project's tracker, treat its data as
  authoritative — don't guess field IDs, and don't make metadata-discovery calls unless a
  value is genuinely missing or a call fails.
- If it's **still a template** (never customized for this project), discover what you need at
  runtime from the tracker's own metadata/schema tools, and offer to record the results into
  `tracker-conventions.md` so the next session is fast.

---

## Tool access

Use whatever the `tracker-config` block's `TRACKER_ACCESS` names — an MCP server
(`mcp__…__*`), a CLI (`gh`, `az`, `linear`, `jira`), or a REST endpoint. Every operation below
is described by **intent**; map each to the concrete call for the project's tracker:

| Intent | Typical shape |
|---|---|
| Fetch one issue | get-issue by key |
| Search issues | query / JQL / list with a filter |
| Create an issue | create-issue with project + type + summary + fields |
| Edit fields | update-issue with a fields object |
| Change status | transition / set-state |
| Add a comment | comment on issue |
| Look up a person | resolve display name/email → account/user ID |

Record the exact tool names and required constants (cloud/org ID, project key) in
`tracker-conventions.md` the first time you resolve them.

---

## Flow — Create a new story

1. **Paraphrasing note** (once).
2. **Duplicate check FIRST — always.** Search the **whole project**, not just one parent, for
   the capability's keywords, ordered by most-recently-updated. If a candidate exists, show it
   and confirm whether it **fully** covers the capability or only a slice (full vs. partial)
   before creating a new story. Users frequently catch planned stories already covered by an
   existing issue.
3. **Title** — propose via `AskUserQuestion`: `["Use: <proposed title>", "Let me write my own"]`.
4. **Parent** — resolve the parent (epic / project / milestone, per the tracker): default →
   search → ask; confirm the identifier. Skip entirely if the tracker has no parent concept.
5. **Target status** — `AskUserQuestion` with this tracker's real state names (from the
   reference / config). This decides how many fields to gather. **Backlog items stay lean** —
   leave them unsized unless the user explicitly asks otherwise.
6. **Gather by target** (only what's missing), per the reference's "what each status requires":
   - Ready-to-work → description (draft → confirm), acceptance criteria (draft → confirm),
     size estimate, and any tracker-required planning fields.
   - Actively-worked → also assignee.
7. **Batch bounded choices** into `AskUserQuestion` calls. It appends an "Other" choice
   automatically — for large option sets present the ~3 most likely and let the user pick
   Other.
8. **Confirm the whole thing, then execute autonomously:**
   1. Create the issue with the summary, parent, description, assignee (if actively-worked),
      and all required fields.
   2. If the tracker auto-assigns or mangles any field on create (some do), verify the result
      and correct it.
   3. Set any fields that can't be set at create time (e.g. rich-text acceptance criteria that
      need a specific format) with a follow-up edit.
   4. Transition through each hop to the target status, honoring any gated transitions the
      reference calls out.
9. Report the created key + issue URL (from `ISSUE_URL_TEMPLATE`).

## Flow — Update an existing story

Ask for the key if not given. Fetch only if you need current values. **Batch all changes into
a single edit call.**

## Flow — Transition a story

Need the key + target status. Use the known transition mechanics from the reference directly
(try first; only discover transitions on failure). Honor **gated** transitions the reference
lists (e.g. a "ready" state that requires size + description + acceptance criteria; an
"in progress" state that requires an assignee) — fill anything missing with one edit, then
transition.

**If the team standard requires a comment on a given transition** (e.g. moving to a
done/completed state) — captured in the reference — ask what the comment should say, add it,
**then** transition.

## Comments

Single comment call. No filler closers.

## Attachments

If the tracker's programmatic access can't upload file attachments (many MCP integrations
can't), tell the user to attach via the tracker UI, or link the file from elsewhere, or paste
the content as a comment.
