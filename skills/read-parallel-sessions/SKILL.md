---
name: read-parallel-sessions
description: Reads other active and recent Claude Code session logs for the current project to understand what parallel sessions are working on. Called by the smart-merge skill when conflicting changes appear to have different intents. Can also be invoked directly to get a situational picture of concurrent work.
---

# Read Parallel Claude Sessions

## When to invoke

- Called automatically by the `smart-merge` skill when conflict intent is unclear
- Explicitly: user asks "what are the other sessions working on?" or "check parallel sessions"
- When you encounter unexpected file content and want to understand why before escalating

## Steps

### Step 1: Locate session data for this project

```bash
PROJECT_ROOT=$(git rev-parse --show-toplevel)
# Build the project slug: absolute path with / replaced by - (leading - stripped)
SLUG=$(echo "$PROJECT_ROOT" | sed 's|/|-|g' | sed 's|^-||')
SESSIONS_DIR="$HOME/.claude/projects/$SLUG"
echo "Sessions dir: $SESSIONS_DIR"
ls -lt "$SESSIONS_DIR"/*.jsonl 2>/dev/null | head -20
```

### Step 2: Find currently LIVE sessions for this project

```bash
# Check ~/.claude/sessions/<pid>.json for each active process
for f in ~/.claude/sessions/*.json; do
  python3 - "$f" "$PROJECT_ROOT" <<'EOF'
import json, sys
try:
    d = json.load(open(sys.argv[1]))
    if sys.argv[2] in d.get('cwd', ''):
        print(f"LIVE  session={d.get('sessionId','')} name={d.get('name','')} started={d.get('startedAt','')} cwd={d.get('cwd','')}")
except:
    pass
EOF
done
```

Note live session IDs — exclude the current session when scanning JSONL files.

### Step 3: Find recent JSONL files for this project (last 4 hours)

```bash
find "$SESSIONS_DIR" -maxdepth 1 -name "*.jsonl" | xargs ls -t 2>/dev/null | head -10
```

Filter out the current session JSONL (if you know the session ID from context).

### Step 4: Summarize each session with a subagent

For each session file identified in Steps 2–3, spawn an Agent subagent with this prompt:

```
You are reading a Claude Code session log file in JSONL format.
File path: <path-to-session.jsonl>

Use the Read tool to read the last 100 lines of that file.
Then do the following:

1. Find lines where "type" == "ai-title" and extract the "aiTitle" field (the session's title).
2. Find lines where "type" == "last-prompt" and extract the "lastPrompt" field (last human message).
3. Find the last 5 lines where "type" == "user" and "isSidechain" == false.
   Extract the text from message.content[].text (concatenate if multiple blocks).
4. Find the last 3 lines where "type" == "assistant" and "isSidechain" == false.
   Extract the text from message.content[].text (skip tool_use blocks, only text blocks).
5. Find any "gitBranch" fields in recent entries to know which branch was active.

Return a structured summary:
- Session title (from ai-title or "unknown")
- Git branch the session was on
- Last human prompt
- Summary of what the session was working on (2-3 sentences based on the recent user/assistant content)
- Which files were likely being modified (look for file paths mentioned in the content)
```

Collect all subagent results.

### Step 5: Return structured output

Format and present the results clearly:

```
=== Parallel Session Context ===

Session: "<ai-title>" (LIVE / recent, last active <timestamp>)
  Branch: <git-branch>
  Last prompt: "<lastPrompt>"
  Working on: <2-3 sentence summary>
  Files mentioned: <list>

Session: "<ai-title>" (recent, last active <timestamp>)
  Branch: <git-branch>
  Last prompt: "<lastPrompt>"
  Working on: <2-3 sentence summary>
  Files mentioned: <list>

(No other sessions found for this project in the last 4 hours.)
```

If no other sessions are found, report that clearly — it means the conflict came from a prior commit, not an active parallel session.

## Notes

- Session JSONL files are at: `~/.claude/projects/<project-slug>/<session-uuid>.jsonl`
- Live session metadata: `~/.claude/sessions/<pid>.json` (contains sessionId, cwd, startedAt, name)
- The JSONL is append-only, chronological — last lines are most recent
- `type: "last-prompt"` near the end of a file gives the most recent human message without reading the whole file
- `type: "ai-title"` gives the AI-assigned session title
- Subagent transcripts live in `~/.claude/projects/<slug>/<session-uuid>/subagents/` — skip these
