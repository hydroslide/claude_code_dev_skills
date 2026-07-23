# Tracker Conventions — <TRACKER_TOOL> / <TRACKER_PROJECT>

<!-- ============================================================================
     THIS IS A TEMPLATE. Fill it in for ONE project's issue tracker, then it
     becomes the authoritative reference the `create-story` / `find-story` /
     `feature-from-story` skills read before making any tracker call.

     • Every tracker (Jira, Linear, Azure DevOps/Boards, Shortcut, GitHub Issues,
       Asana, Rally, …) has its own field identifiers, option values, states, and
       transition mechanics. NONE are shipped here — capture your own below.
     • Fill the tables by inspecting your tracker's metadata/schema (e.g. Jira's
       issue-type metadata endpoints, Linear's workflow states, Azure Boards work-
       item type fields) OR let a Claude Code session discover and record them.
     • A row you don't have a value for: delete it. A wrong value is worse than a
       missing one — a missing value gets discovered at runtime; a wrong one fails
       silently. Leave `<ANGLE_BRACKET>` markers only where you truly haven't
       filled a value yet.
     ============================================================================ -->

> **What this document is:** a self-contained reference for managing issues in the
> **<TRACKER_PROJECT>** project on **<TRACKER_TOOL>**. When filled in, a session should not need
> to make field-metadata or option-value lookup calls — everything is here. Read it in full
> before authoring or transitioning an issue.

---

## 1. Access & constants

How Claude reaches this tracker, and the values that are identical on every call.

| Thing | Value |
|---|---|
| Access mechanism | `<e.g. mcp__claude_ai_Atlassian__* MCP server / gh CLI / az boards CLI / linear MCP>` |
| Required account/org/cloud ID | `<id, if the API requires one on every call — else delete>` |
| Project / team / board key | `<TRACKER_PROJECT>` |
| Default issue type | `<e.g. Story / Issue / User Story / Bug>` |
| Issue-key pattern | `<e.g. [A-Z]+-[0-9]+  |  #[0-9]+>` |
| Issue browse URL template | `<e.g. https://example.atlassian.net/browse/<KEY>>` |
| Default parent (epic/project/milestone) | `<KEY or "none">` |

**Tool intents → concrete calls.** Map each intent to the actual call for this tracker; record
the exact tool/command names here so future sessions don't rediscover them.

| Intent | Concrete call for this tracker |
|---|---|
| Fetch one issue | `<...>` |
| Search issues | `<...>` |
| Create an issue | `<...>` |
| Edit fields | `<...>` |
| Transition / set state | `<...>` |
| Add a comment | `<...>` |
| Resolve a person → user ID | `<...>` |

---

## 2. Fields

List the fields your team actually uses. For each, capture the API identifier, the input
format, and — for select fields — the option values. Delete fields your tracker doesn't have.

### 2.1 Auto-set fields (never ask the user)

| Field | API identifier | Value |
|---|---|---|
| Project | `<...>` | `<TRACKER_PROJECT>` |
| Issue type | `<...>` | `<...>` |
| Team (if required) | `<...>` | `<...>` |

### 2.2 Fields you ask the user about

For each, note: **API identifier**, **type/format**, and **how to source it** (ask vs. infer
vs. derive). Fill in the ones your team uses.

- **Summary / title** — `<id>` · string.
- **Parent** (epic / project / milestone) — `<id>` · `<format>`. Resolution order: default
  parent → search → ask.
- **Description** — `<id>` · `<format — markdown? rich-text/ADF? plain?>`. Note any
  create-time quirks (e.g. some APIs mangle newlines on create and need a follow-up edit).
- **Acceptance criteria** — `<id>` · `<format>`. Note if it needs a special document format
  the create call can't set.
- **Size / estimate** — `<id>` · `<format>`. If your team derives points from a T-shirt scale
  or similar, record the mapping in §2.3 and **never ask for raw points**.
- **Assignee** — `<id>` · `<format — accountId? username? email?>`. Record how "assign to me"
  resolves.
- **Priority** — `<id>` · options: `<...>`.
- **Any planning field** your workflow requires to advance an issue (sprint, iteration,
  program increment, cycle, milestone, etc.) — `<id>` · options or "dynamic, must look up".
- **Categorization fields** (story type, work category, labels, components…) — `<id>` ·
  options. For large option sets, list only the values your team commonly uses.

### 2.3 Derived values (do NOT ask the user)

If any field is derived from another (e.g. story points from a size estimate), record the
mapping here and set both fields together in one call.

| Input | → Derived field value |
|---|---|
| `<e.g. size = M>` | `<e.g. points = 5>` |

---

## 3. Status workflow

### 3.1 State map

Every workflow state and its category. The two the story skills care about by name are the
"actively being worked" state and the "awaiting review" state — mark them.

| State | Identifier | Category (To Do / In Progress / Done) | Role |
|---|---|---|---|
| `<Backlog / Funnel / Open>` | `<...>` | To Do | initial |
| `<...>` | `<...>` | To Do | ready-to-work |
| `<In Progress / Started>` | `<...>` | In Progress | **STATE_IN_PROGRESS** |
| `<In Review / Code Review>` | `<...>` | In Progress | **STATE_IN_REVIEW** |
| `<Done / Completed / Closed>` | `<...>` | Done | terminal |

### 3.2 Gated transitions (hard blocks)

Transitions the tracker will reject unless certain fields are set. Fill anything missing with
one edit before transitioning.

| Gate (→ target state) | What must be set first |
|---|---|
| `<→ ready-to-work>` | `<e.g. size + description + acceptance criteria>` |
| `<→ in progress>` | `<e.g. assignee>` |
| `<→ done (team rule)>` | `<e.g. a comment — team standard, may not be API-enforced>` |

### 3.3 What to gather by target status

Drives how deep the create/transition interview goes. Only ask about fields still missing.

- **Target: <initial/backlog>** — summary only (plus auto-set fields).
- **Target: <ready-to-work>** — summary, parent, description, acceptance criteria, size, +
  any required planning fields.
- **Target: <in progress>** — everything above, plus assignee.
- **Target: <done>** — everything above, plus a comment if the team rule requires one.

### 3.4 Transition mechanics

How to move between states on this tracker. If transitions have stable IDs (e.g. Jira), list
the known-good ones and "try first, look up on failure". If the tracker just takes a target
state name (e.g. Linear/Azure), say so.

| From → To | How (transition ID / state name / command) |
|---|---|
| `<...>` | `<...>` |

---

## 4. Gotchas

Tracker-specific traps worth remembering. Examples of the *kind* of thing to record here:

- Description/rich-text format quirks on create vs. edit.
- Fields the API metadata calls "optional" but a workflow validator actually requires.
- Fields that must be set together, or in a follow-up call.
- User-ID lookup + caching (resolve once per session, reuse).
- Dynamic values that can't be hardcoded (sprints, cycles, iterations).

*(Replace this list with the real gotchas you hit for this tracker.)*

---

## 5. Cheat sheet

A compact field-key → format table for fast reference once §2 is filled in.

| Human name | API identifier | Format |
|---|---|---|
| Title | `<...>` | `<...>` |
| Description | `<...>` | `<...>` |
| Acceptance Criteria | `<...>` | `<...>` |
| Parent | `<...>` | `<...>` |
| Size / Points | `<...>` | `<...>` |
| Assignee | `<...>` | `<...>` |
| Priority | `<...>` | `<...>` |
