# Claude Code SuperUser Guide by Poojan Ajani

## Part 1: The Hook System

---

### Why Hooks Matter

Hooks are the foundation of everything in this system. Without hooks, every best practice is a suggestion you'll eventually forget. With hooks, enforcement is automatic.

Claude Code provides 6 lifecycle events you can hook into. Most guides mention 2-3 of them. This system uses all 6, with 12 hooks total, to create an airtight lifecycle from session start to session end.

---

### The 6 Lifecycle Events

```mermaid
graph LR
    SS[SessionStart] --> UPS[UserPromptSubmit]
    UPS --> PTU_Pre[PreToolUse]
    PTU_Pre --> PTU_Post[PostToolUse]
    PTU_Post --> PC[PreCompact]
    PC --> Stop[Stop]

    style SS fill:#6bcb77,color:#fff
    style UPS fill:#4d96ff,color:#fff
    style PTU_Pre fill:#ffd93d,color:#333
    style PTU_Post fill:#ffd93d,color:#333
    style PC fill:#ff9f43,color:#fff
    style Stop fill:#ff6b6b,color:#fff
```

| Event | When It Fires | Use For |
|-------|--------------|---------|
| **SessionStart** | Once, when a new session begins | Loading context, syncing config, restoring state |
| **UserPromptSubmit** | Every time the user sends a message | Auto-searching knowledge base for relevant context |
| **PreToolUse** | Before Claude executes a tool (Write, Edit, etc.) | Injecting warnings before risky file edits |
| **PostToolUse** | After Claude executes a tool | Tracking changes, detecting staleness, flagging tests |
| **PreCompact** | Before context compaction occurs | Saving working state so it survives compaction |
| **Stop** | When the session ends | Persisting summaries, enforcing standards, extracting patterns |

---

### Hook Configuration Format

Hooks live in your `.claude/settings.json` (project-level) or `~/.claude/settings.json` (global). Each hook specifies a matcher (which tools it applies to), the shell command to run, and a timeout.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/my-pre-tool-hook.sh",
            "timeout": 3000
          }
        ]
      }
    ]
  }
}
```

**Key concepts:**
- `matcher` filters which tools trigger the hook (regex pattern)
- `timeout` is in milliseconds — keep hooks fast (3-5s for PreToolUse, 10-15s for Stop)
- Hook output is injected into Claude's context as a system reminder
- **Exit code 2** from a Stop hook blocks session exit (the enforcement pattern)

---

### Hook 1: SessionStart — Config Sync

**Purpose:** Ensure every session starts with the latest shared configuration (agents, rules, plugins) and vault knowledge.

**What it does:**
1. Checks a version stamp to avoid redundant syncs
2. Copies shared agent definitions to `~/.claude/agents/`
3. Copies shared rules to `~/.claude/rules/`
4. Merges plugin settings into `~/.claude/settings.json`
5. Installs any missing plugins

```bash
#!/bin/bash
# session-start-sync.sh — Sync shared config on session start

REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)"
SHARED_DIR="$REPO_ROOT/.claude/shared"
MANIFEST="$SHARED_DIR/manifest.json"
VERSION_FILE="$HOME/.claude/.project-sync-version"

# Skip if no manifest or version unchanged
[ ! -f "$MANIFEST" ] && exit 0
CURRENT_VERSION=$(jq -r '.configVersion // "0"' "$MANIFEST")
[ -f "$VERSION_FILE" ] && [ "$(cat "$VERSION_FILE")" = "$CURRENT_VERSION" ] && exit 0

# Sync agents
if [ -d "$SHARED_DIR/agents" ]; then
  mkdir -p "$HOME/.claude/agents"
  cp "$SHARED_DIR/agents/"*.md "$HOME/.claude/agents/" 2>/dev/null
fi

# Sync rules (directory-based to avoid overwrites)
for dir in $(jq -r '.ruleDirs[]' "$MANIFEST" 2>/dev/null); do
  if [ -d "$SHARED_DIR/rules/$dir" ]; then
    mkdir -p "$HOME/.claude/rules/$dir"
    cp "$SHARED_DIR/rules/$dir/"*.md "$HOME/.claude/rules/$dir/" 2>/dev/null
  fi
done

# Sync plugin enablement
for plugin in $(jq -r '.plugins[]' "$MANIFEST" 2>/dev/null); do
  SETTINGS="$HOME/.claude/settings.json"
  if ! jq -e ".enabledPlugins | index(\"$plugin\")" "$SETTINGS" >/dev/null 2>&1; then
    jq ".enabledPlugins += [\"$plugin\"]" "$SETTINGS" > "${SETTINGS}.tmp" && mv "${SETTINGS}.tmp" "$SETTINGS"
  fi
done

# Stamp version
echo "$CURRENT_VERSION" > "$VERSION_FILE"
```

**Config:**
```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/session-start-sync.sh",
        "timeout": 20000
      }]
    }]
  }
}
```

---

### Hook 2: SessionStart — Vault Context Injection

**Purpose:** Load relevant vault knowledge into every session automatically. Claude starts informed, not blank.

**What it does:**
1. Loads all open investigations (active debugging sessions)
2. Loads all gotchas with one-line descriptions
3. Detects stale vault entries (investigations >30d, gotchas >90d)
4. Loads recent session recovery files (for resuming after compaction)
5. Loads recent session summaries (for resuming from yesterday)
6. Loads recent changelog entries
7. Loads high-confidence learned patterns

```bash
#!/bin/bash
# session-start-vault-loader.sh — Inject vault context at session start

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
[ ! -d "$VAULT_DIR" ] && exit 0

OUTPUT="VAULT CONTEXT LOADED:\n"

# 1. Open investigations
OPEN_INVESTIGATIONS=""
for f in "$VAULT_DIR/investigations/"*.md; do
  [ ! -f "$f" ] && continue
  # Skip resolved/obsolete
  if grep -q "^status:.*\(resolved\|implemented\|obsolete\)" "$f" 2>/dev/null; then
    continue
  fi
  NAME=$(basename "$f" .md)
  # Extract frontmatter fields
  DATE=$(grep "^date:" "$f" | head -1 | sed 's/date: *//')
  STATUS=$(grep "^status:" "$f" | head -1 | sed 's/status: *//')
  AREA=$(grep "^area:" "$f" | head -1 | sed 's/area: *//')
  OPEN_INVESTIGATIONS+="- **${NAME}.md**: date: $DATE\nstatus: $STATUS\narea: $AREA\n"
done

if [ -n "$OPEN_INVESTIGATIONS" ]; then
  OUTPUT+="\n## OPEN INVESTIGATIONS (check before attempting fixes)\n\n$OPEN_INVESTIGATIONS"
fi

# 2. All gotchas
GOTCHAS=""
for f in "$VAULT_DIR/gotchas/"*.md; do
  [ ! -f "$f" ] && continue
  NAME=$(basename "$f" .md)
  DESC=$(head -5 "$f" | grep "^#" | head -1 | sed 's/^#* *//')
  [ -z "$DESC" ] && DESC="$NAME"
  GOTCHAS+="- **$NAME**: $DESC\n"
done

if [ -n "$GOTCHAS" ]; then
  OUTPUT+="\n## KNOWN GOTCHAS (pitfalls to avoid)\n\n$GOTCHAS"
fi

# 3. Recent session recovery (last 2 hours)
RECOVERY_DIR="$VAULT_DIR/session-recovery"
if [ -d "$RECOVERY_DIR" ]; then
  TWO_HOURS_AGO=$(date -v-2H +%s 2>/dev/null || date -d '2 hours ago' +%s 2>/dev/null)
  for f in "$RECOVERY_DIR/"*.md; do
    [ ! -f "$f" ] && continue
    FILE_TIME=$(stat -f %m "$f" 2>/dev/null || stat -c %Y "$f" 2>/dev/null)
    if [ "$FILE_TIME" -gt "$TWO_HOURS_AGO" ] 2>/dev/null; then
      OUTPUT+="\n## RECENT SESSION RECOVERY (from compaction)\n$(cat "$f")\n"
      break  # Only load most recent
    fi
  done
fi

# 4. Learned patterns (confidence >= 0.7)
PATTERNS_DIR="$VAULT_DIR/patterns/learned"
if [ -d "$PATTERNS_DIR" ]; then
  for f in "$PATTERNS_DIR/"*.md; do
    [ ! -f "$f" ] && continue
    CONF=$(grep "^confidence:" "$f" | head -1 | sed 's/confidence: *//')
    if [ "$(echo "$CONF >= 0.7" | bc 2>/dev/null)" = "1" ]; then
      NAME=$(basename "$f" .md)
      OUTPUT+="\n- Pattern: $NAME (confidence: $CONF)"
    fi
  done
fi

# Output as system reminder
OUTPUT+="\n\nBefore attempting any fix, CHECK vault/investigations/ for past failed approaches."
OUTPUT+="\nBefore writing code, CHECK vault/gotchas/ for known pitfalls."

echo -e "$OUTPUT"
```

**Config:**
```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "*",
      "hooks": [
        {
          "type": "command",
          "command": ".claude/hooks/session-start-sync.sh",
          "timeout": 20000
        },
        {
          "type": "command",
          "command": ".claude/hooks/session-start-vault-loader.sh",
          "timeout": 15000
        }
      ]
    }]
  }
}
```

---

### Hook 3: UserPromptSubmit — Auto-Search Vault

**Purpose:** When the user asks a question, automatically search the vault for relevant investigations and gotchas. Claude gets context before it even starts thinking.

**What it does:**
1. Checks if the user's prompt contains domain-specific trigger words
2. Searches a pre-built vault index (fast) or falls back to grep
3. Injects matching vault entries as additional context
4. Deduplicates to avoid showing the same file twice

```bash
#!/bin/bash
# prompt-vault-checker.sh — Auto-search vault on user prompt

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
[ ! -d "$VAULT_DIR" ] && exit 0

# Read the user's prompt from stdin
PROMPT=$(cat)

# Skip short prompts
[ ${#PROMPT} -lt 20 ] && exit 0

# Define trigger words for your project
TRIGGERS="oauth|migration|streaming|auth|deployment|cache|webhook|api|database|test"

# Check if prompt contains trigger words
if ! echo "$PROMPT" | grep -iEq "$TRIGGERS"; then
  exit 0
fi

# Extract matching keywords
KEYWORDS=$(echo "$PROMPT" | grep -ioE "$TRIGGERS" | sort -u)

# Search vault index (fast path) or grep (fallback)
INDEX_FILE="$VAULT_DIR/.index.json"
RESULTS=""
SEEN_FILES=""

for keyword in $KEYWORDS; do
  if [ -f "$INDEX_FILE" ]; then
    MATCHES=$(jq -r ".entries[] | select(.keywords[]? | test(\"$keyword\"; \"i\")) | .file" "$INDEX_FILE" 2>/dev/null)
  else
    MATCHES=$(grep -rl "$keyword" "$VAULT_DIR/investigations/" "$VAULT_DIR/gotchas/" 2>/dev/null)
  fi

  for match in $MATCHES; do
    # Deduplicate
    BASENAME=$(basename "$match")
    echo "$SEEN_FILES" | grep -q "$BASENAME" && continue
    SEEN_FILES+="$BASENAME\n"
    RESULTS+="- $BASENAME\n"
  done
done

if [ -n "$RESULTS" ]; then
  echo "VAULT MATCHES for this prompt:"
  echo -e "$RESULTS"
  echo "Review these before proceeding."
fi
```

**Config:**
```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/prompt-vault-checker.sh",
        "timeout": 5000
      }]
    }]
  }
}
```

---

### Hook 4: PreCompact — Save Recovery State

**Purpose:** Before context compaction wipes your conversation history, save the critical working state so the session can recover.

**What it does:**
1. Extracts recently discussed files from the transcript
2. Captures the current todo list state
3. Records what error/task was being worked on
4. Saves everything to a timestamped recovery file

```bash
#!/bin/bash
# pre-compact-save.sh — Save state before compaction

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
RECOVERY_DIR="$VAULT_DIR/session-recovery"
mkdir -p "$RECOVERY_DIR"

SESSION_ID="${CLAUDE_SESSION_ID:-$(date +%s)}"
TIMESTAMP=$(date +%Y-%m-%dT%H-%M-%S)
RECOVERY_FILE="$RECOVERY_DIR/${TIMESTAMP}-${SESSION_ID}.md"

# Read transcript from stdin
TRANSCRIPT=$(cat)

# Extract files being worked on (look for file paths in recent context)
FILES=$(echo "$TRANSCRIPT" | tail -200 | grep -oE '/[a-zA-Z0-9_./-]+\.(ts|tsx|py|md|json)' | sort -u)

# Extract task description (look for common patterns)
TASK=$(echo "$TRANSCRIPT" | tail -50 | grep -iE "(fix|implement|add|create|update|refactor|debug)" | head -3)

# Extract error info if present
ERROR_TYPE=$(echo "$TRANSCRIPT" | tail -100 | grep -iE "(error|exception|failed|TypeError|ValueError)" | head -1)

cat > "$RECOVERY_FILE" << EOF
---
type: session-recovery
session_id: $SESSION_ID
timestamp: $TIMESTAMP
trigger: pre-compaction
status: active
---

# Session Recovery — $TIMESTAMP

## Context Saved Before Compaction

## Task Description
$TASK

## Error Type
$ERROR_TYPE

## Files Being Worked On
$(echo "$FILES" | while read -r f; do echo "$f"; done)

## Notes
This file was auto-generated by the pre-compact hook to preserve context
that would otherwise be lost during compaction.
EOF

echo "Session state saved to $RECOVERY_FILE"
```

**Config:**
```json
{
  "hooks": {
    "PreCompact": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/pre-compact-save.sh",
        "timeout": 15000
      }]
    }]
  }
}
```

---

### Hook 5: PreToolUse — Gotcha Injection

**Purpose:** Before Claude edits a file, check if that file path matches any known gotchas. Inject the warning *before* the edit happens, not after.

This is **proactive prevention**. Claude learns about the landmine before stepping on it.

**What it does:**
1. Maps file path patterns to known gotcha files
2. Looks up matching gotchas from the vault index
3. Injects up to 3 relevant warnings
4. Only fires on Write/Edit/MultiEdit operations

```bash
#!/bin/bash
# pre-tool-gotcha-check.sh — Inject gotchas before file edits

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
[ ! -d "$VAULT_DIR/gotchas" ] && exit 0

# The file being edited comes via environment or stdin
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"
[ -z "$FILE_PATH" ] && exit 0

# Pattern → Gotcha mapping (customize for your project)
declare -A GOTCHA_MAP=(
  ["alembic/|migrations/"]="alembic-schema-qualifier"
  ["oauth.*meta|meta.*oauth"]="meta-oauth-localhost"
  ["db/entities/|models/"]="enum-ordinals"
  ["layout\\."]="nextjs-layout-before-page"
  ["stream|persist|cleanup"]="chat-persistence"
  ["google.*oauth|google.*ads"]="google-ads-token-expiry"
)

MATCHES=""
COUNT=0

for pattern in "${!GOTCHA_MAP[@]}"; do
  if echo "$FILE_PATH" | grep -qE "$pattern"; then
    GOTCHA_FILE="$VAULT_DIR/gotchas/${GOTCHA_MAP[$pattern]}.md"
    if [ -f "$GOTCHA_FILE" ]; then
      TITLE=$(head -5 "$GOTCHA_FILE" | grep "^#" | head -1 | sed 's/^#* *//')
      MATCHES+="- **${GOTCHA_MAP[$pattern]}**: $TITLE\n"
      COUNT=$((COUNT + 1))
    fi
  fi
  # Cap at 3 to avoid noise
  [ "$COUNT" -ge 3 ] && break
done

if [ -n "$MATCHES" ]; then
  echo "GOTCHA WARNING for $(basename "$FILE_PATH"):"
  echo -e "$MATCHES"
  echo "Read the gotcha file(s) before proceeding with this edit."
fi
```

**Config:**
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Write|Edit|MultiEdit",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/pre-tool-gotcha-check.sh",
        "timeout": 3000
      }]
    }]
  }
}
```

---

### Hook 6-10: PostToolUse — The Five Watchers

Five hooks fire after every file edit. Each does one specific thing. They run sequentially and fast (3-5s each).

#### 6. Session Tracker
Tracks which files were modified in this session. Used by Stop hooks to know what was changed.

```bash
#!/bin/bash
# post-tool-session-tracker.sh — Track modified files
TRACKER_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.session-tracker"
mkdir -p "$TRACKER_DIR"
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"
[ -z "$FILE_PATH" ] && exit 0
echo "$FILE_PATH" >> "$TRACKER_DIR/modified-files.txt"
sort -u -o "$TRACKER_DIR/modified-files.txt" "$TRACKER_DIR/modified-files.txt"
```

#### 7. Staleness Detector
Warns if a code change might make a vault entry obsolete.

```bash
#!/bin/bash
# post-tool-staleness-detector.sh — Warn if vault entries are stale
VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"

# Skip vault files and test files
echo "$FILE_PATH" | grep -qE "(vault/|\.test\.|\.spec\.|test_)" && exit 0

# Get the directory of the edited file
DIR=$(dirname "$FILE_PATH" | sed "s|.*/src/||")

# Search vault for entries mentioning this directory
STALE=""
for f in "$VAULT_DIR/gotchas/"*.md "$VAULT_DIR/investigations/"*.md; do
  [ ! -f "$f" ] && continue
  if grep -ql "$DIR" "$f" 2>/dev/null; then
    DAYS_OLD=$(( ($(date +%s) - $(stat -f %m "$f" 2>/dev/null || stat -c %Y "$f")) / 86400 ))
    [ "$DAYS_OLD" -lt 1 ] && continue  # Skip same-day entries
    NAME=$(basename "$f" .md)
    STALE+="- $NAME (${DAYS_OLD}d old)\n"
  fi
done

if [ -n "$STALE" ]; then
  echo "STALENESS WARNING: These vault entries may be affected by your edit:"
  echo -e "$STALE"
  echo "Check if they are still accurate after your changes."
fi
```

#### 8. Test Validator
Flags test files for adversarial review at session end.

```bash
#!/bin/bash
# post-tool-test-validator.sh — Flag tests for adversarial review
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"
echo "$FILE_PATH" | grep -qE "(test_|_test\.|\.test\.|\.spec\.|tests/)" || exit 0

TRACKER_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.test-tracker"
mkdir -p "$TRACKER_DIR"
DATE=$(date +%Y-%m-%d)
echo "$FILE_PATH" >> "$TRACKER_DIR/${DATE}-modified-tests.txt"
sort -u -o "$TRACKER_DIR/${DATE}-modified-tests.txt" "$TRACKER_DIR/${DATE}-modified-tests.txt"

echo "This test MUST be adversarially evaluated before session ends."
```

#### 9. Domain-Specific Validator (example: connector tools)
Reminds when domain-specific files need specialized tests.

```bash
#!/bin/bash
# post-tool-domain-validator.sh — Remind about domain-specific tests
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"

# Example: connector/plugin tool files need contract tests
if echo "$FILE_PATH" | grep -qE "src/connectors/.*\.py$|src/plugins/.*\.py$"; then
  # Skip infrastructure files
  BASENAME=$(basename "$FILE_PATH")
  echo "$BASENAME" | grep -qE "^(__init__|errors|utils|base)" && exit 0

  echo "CONNECTOR EDIT: This tool needs L2 unit tests."
  echo "Run contract tests: pytest tests/connectors/contracts/ -x"
  echo "Run coverage: pytest tests/connectors/ --connector-coverage"
fi
```

#### 10. Design Review Nudge
Reminds to run design review for frontend changes.

```bash
#!/bin/bash
# post-tool-design-reviewer.sh — Nudge design review for UI changes
FILE_PATH="${CLAUDE_TOOL_INPUT_FILE_PATH:-}"
echo "$FILE_PATH" | grep -qE "\.(tsx|css|scss)$" || exit 0
echo "$FILE_PATH" | grep -qE "(\.spec\.|\.test\.)" && exit 0

echo "Run /design-review before completing to check design system, dark mode, accessibility, and state coverage."
```

**Config for all PostToolUse hooks:**
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit|MultiEdit",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/post-tool-session-tracker.sh", "timeout": 3000 },
        { "type": "command", "command": ".claude/hooks/post-tool-staleness-detector.sh", "timeout": 3000 },
        { "type": "command", "command": ".claude/hooks/post-tool-test-validator.sh", "timeout": 5000 },
        { "type": "command", "command": ".claude/hooks/post-tool-domain-validator.sh", "timeout": 5000 },
        { "type": "command", "command": ".claude/hooks/post-tool-design-reviewer.sh", "timeout": 3000 }
      ]
    }]
  }
}
```

---

### Hooks 11-14: Stop — The Four Enforcers

The Stop hooks are the most important. They fire when you end a session and they **enforce** standards rather than suggest them.

#### 11. Session Summary
Creates a persistent summary for cross-session continuity.

```bash
#!/bin/bash
# stop-session-summary.sh — Create session summary

TRACKER_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.session-tracker"
TRACKER_FILE="$TRACKER_DIR/modified-files.txt"
[ ! -f "$TRACKER_FILE" ] && exit 0

FILE_COUNT=$(wc -l < "$TRACKER_FILE" | tr -d ' ')
[ "$FILE_COUNT" -lt 5 ] && exit 0  # Skip trivial sessions

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
RECOVERY_DIR="$VAULT_DIR/session-recovery"
mkdir -p "$RECOVERY_DIR"

TIMESTAMP=$(date +%Y-%m-%dT%H-%M-%S)
SUMMARY_FILE="$RECOVERY_DIR/summary-${TIMESTAMP}.md"

# Count file types
PY_COUNT=$(grep -cE "\.py$" "$TRACKER_FILE" || echo 0)
TS_COUNT=$(grep -cE "\.(ts|tsx)$" "$TRACKER_FILE" || echo 0)

cat > "$SUMMARY_FILE" << EOF
---
type: session-summary
date: $(date +%Y-%m-%d)
timestamp: $TIMESTAMP
status: incomplete
file_count: $FILE_COUNT
---

# Session Summary — $(date +%Y-%m-%d)

## Files Changed ($FILE_COUNT total)
Python: $PY_COUNT | TypeScript: $TS_COUNT

$(cat "$TRACKER_FILE")

## Continuation Notes
1. Review the files listed above for context
2. Check vault/investigations/ for any related open investigations
3. Run tests for modified areas before making further changes
EOF
```

#### 12. Vault Enforcer (THE BLOCKING HOOK)

This is the most powerful hook in the system. It **blocks session exit** (exit code 2) if vault maintenance isn't done.

```bash
#!/bin/bash
# stop-vault-enforcer.sh — Block exit until vault is maintained

TRACKER_FILE="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.session-tracker/modified-files.txt"
[ ! -f "$TRACKER_FILE" ] && exit 0

FILE_COUNT=$(wc -l < "$TRACKER_FILE" | tr -d ' ')
[ "$FILE_COUNT" -le 2 ] && exit 0  # Skip trivial sessions

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
WARNINGS=""

# Check 1: Changelog entry exists for today
TODAY=$(date +%Y-%m-%d)
if [ ! -f "$VAULT_DIR/changelog/${TODAY}.md" ]; then
  WARNINGS+="- No changelog entry for today ($TODAY). Create one before stopping.\n"
fi

# Check 2: If many failures detected, investigation must exist
TRANSCRIPT=$(cat 2>/dev/null || true)
FAILURE_COUNT=$(echo "$TRANSCRIPT" | grep -ciE "(failed|error|broke|regression|rollback)" 2>/dev/null || echo 0)
if [ "$FAILURE_COUNT" -gt 3 ]; then
  RECENT_INVESTIGATION=$(find "$VAULT_DIR/investigations/" -name "$(date +%Y-%m)*" -newer "$TRACKER_FILE" 2>/dev/null | head -1)
  if [ -z "$RECENT_INVESTIGATION" ]; then
    WARNINGS+="- Multiple failures detected but no investigation file found. Document what failed.\n"
  fi
fi

# Check 3: Clean up old recovery files
find "$VAULT_DIR/session-recovery/" -name "*.md" -mmin +240 -not -name "summary-*" -delete 2>/dev/null
find "$VAULT_DIR/session-recovery/" -name "summary-*.md" -mmin +2880 -delete 2>/dev/null

if [ -n "$WARNINGS" ]; then
  echo "VAULT MAINTENANCE REQUIRED before session can end:"
  echo -e "$WARNINGS"
  exit 2  # EXIT CODE 2 BLOCKS SESSION EXIT
fi
```

#### 13. Adversarial Test Evaluator
Prompts evaluation of tests written during this session.

```bash
#!/bin/bash
# eval-tests-adversarial.sh — Adversarial test evaluation prompt

TRACKER_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.test-tracker"
DATE=$(date +%Y-%m-%d)
TRACKER_FILE="$TRACKER_DIR/${DATE}-modified-tests.txt"
[ ! -f "$TRACKER_FILE" ] && exit 0

echo "ADVERSARIAL TEST EVALUATION REQUIRED"
echo "===================================="
echo "Tests written/modified this session:"
echo ""

while IFS= read -r test_file; do
  echo "  $test_file"
done < "$TRACKER_FILE"

echo ""
echo "For EACH test, verify:"
echo "  1. Would the test FAIL if the implementation was deleted?"
echo "  2. Would the test FAIL if the function returned wrong values?"
echo "  3. Is it testing real code, not just mock return values?"
echo "  4. Are assertions specific (not just 'is not None')?"
echo "  5. Are edge cases and error paths covered?"

# Clean up
rm -f "$TRACKER_FILE"
```

#### 14. Pattern Extractor
Prompts extraction of reusable patterns from the session.

```bash
#!/bin/bash
# stop-pattern-extractor.sh — Extract learned patterns

TRACKER_FILE="$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.session-tracker/modified-files.txt"
[ ! -f "$TRACKER_FILE" ] && exit 0

FILE_COUNT=$(wc -l < "$TRACKER_FILE" | tr -d ' ')
[ "$FILE_COUNT" -lt 5 ] && exit 0  # Only for substantial sessions

VAULT_DIR="$(git rev-parse --show-toplevel 2>/dev/null)/vault"
PATTERNS_DIR="$VAULT_DIR/patterns/learned"
mkdir -p "$PATTERNS_DIR"

echo "PATTERN EXTRACTION"
echo "=================="
echo "This was a substantial session ($FILE_COUNT files modified)."
echo ""
echo "Review what was done and identify:"
echo "  1. Non-obvious approaches that worked"
echo "  2. Patterns that could be reused"
echo "  3. Mistakes that should be avoided"
echo ""

# List existing patterns for comparison
if [ -d "$PATTERNS_DIR" ] && [ "$(ls -A "$PATTERNS_DIR" 2>/dev/null)" ]; then
  echo "Existing learned patterns:"
  for f in "$PATTERNS_DIR/"*.md; do
    NAME=$(basename "$f" .md)
    CONF=$(grep "^confidence:" "$f" 2>/dev/null | head -1 | sed 's/confidence: *//')
    echo "  - $NAME (confidence: ${CONF:-unknown})"
  done
fi

# Clean up session tracker
rm -rf "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/hooks/.session-tracker"
```

**Config for all Stop hooks:**
```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/stop-session-summary.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/stop-vault-enforcer.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/eval-tests-adversarial.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/stop-pattern-extractor.sh", "timeout": 10000 }
      ]
    }]
  }
}
```

---

### Complete Hook Configuration

Here's the full `settings.json` hooks section combining everything:

```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "*",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/session-start-sync.sh", "timeout": 20000 },
        { "type": "command", "command": ".claude/hooks/session-start-vault-loader.sh", "timeout": 15000 }
      ]
    }],
    "UserPromptSubmit": [{
      "matcher": "*",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/prompt-vault-checker.sh", "timeout": 5000 }
      ]
    }],
    "PreCompact": [{
      "matcher": "*",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/pre-compact-save.sh", "timeout": 15000 }
      ]
    }],
    "PreToolUse": [{
      "matcher": "Write|Edit|MultiEdit",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/pre-tool-gotcha-check.sh", "timeout": 3000 }
      ]
    }],
    "PostToolUse": [{
      "matcher": "Write|Edit|MultiEdit",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/post-tool-session-tracker.sh", "timeout": 3000 },
        { "type": "command", "command": ".claude/hooks/post-tool-staleness-detector.sh", "timeout": 3000 },
        { "type": "command", "command": ".claude/hooks/post-tool-test-validator.sh", "timeout": 5000 },
        { "type": "command", "command": ".claude/hooks/post-tool-domain-validator.sh", "timeout": 5000 },
        { "type": "command", "command": ".claude/hooks/post-tool-design-reviewer.sh", "timeout": 3000 }
      ]
    }],
    "Stop": [{
      "matcher": "*",
      "hooks": [
        { "type": "command", "command": ".claude/hooks/stop-session-summary.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/stop-vault-enforcer.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/eval-tests-adversarial.sh", "timeout": 10000 },
        { "type": "command", "command": ".claude/hooks/stop-pattern-extractor.sh", "timeout": 10000 }
      ]
    }]
  }
}
```

---

### Key Takeaways

1. **SessionStart hooks load context so you never start blind.** Every session begins with vault knowledge injected.

2. **UserPromptSubmit hooks match your question to past knowledge.** Before Claude even starts thinking, it has relevant investigations and gotchas.

3. **PreToolUse hooks prevent known mistakes.** Gotcha injection means Claude learns about pitfalls before making the edit.

4. **PostToolUse hooks track, detect, and flag.** Five watchers run after every edit to maintain awareness.

5. **Stop hooks enforce and extract.** The vault enforcer blocks exit until maintenance is done. The pattern extractor captures what was learned.

6. **Exit code 2 is the enforcement mechanism.** A Stop hook returning exit code 2 blocks session exit. This is the difference between a rule and a suggestion.

---

*Previous: [00 — Overview](00-overview.md) | Next: [02 — The Self-Healing Knowledge Vault](02-vault-knowledge-system.md)*
