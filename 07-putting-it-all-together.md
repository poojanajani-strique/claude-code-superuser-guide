# Claude Code SuperUser Guide by Poojan Ajani

## Part 7: Putting It All Together

You have read about hooks, the knowledge vault, agents, skills, commands, workflows, quality gates, memory, and context engineering. This final part sequences everything into a concrete installation plan, shows the minimum viable setup that delivers 80% of the value, maps a progressive enhancement path from week 1 through week 4, walks through a complete day-in-the-life session, and covers the pitfalls and optimizations that only matter once the full system is running.

This is the practical document. Follow it step by step.

---

## 1. Step-by-Step Installation Order

The order matters. Each step builds on the previous one. Do not skip ahead.

### Step 1: Create the Vault Directory Structure

The vault is the foundation. Everything else references it.

```bash
mkdir -p vault/{investigations/resolved,gotchas,decisions,workflows,patterns/learned,architecture,changelog,session-recovery,context,quality,completed,planning,scripts,evals,design/{system,guidelines,ux/{patterns,flows,research},references}}
```

This creates the full directory tree in one command. Every directory has a purpose:

| Directory | Purpose |
|-----------|---------|
| `investigations/` | Debugging journals with hypothesis-attempt-result logs |
| `investigations/resolved/` | Archive for completed investigations |
| `gotchas/` | One-file-per-pitfall, loaded before risky edits |
| `decisions/` | Architecture Decision Records (ADRs) |
| `workflows/` | Step-by-step process checklists |
| `patterns/learned/` | Patterns extracted from sessions with confidence scores |
| `architecture/` | System design and component maps |
| `changelog/` | Daily or per-task change logs |
| `session-recovery/` | Pre-compaction state dumps |
| `context/` | Service maps, schema references, env var docs |
| `quality/` | Anti-patterns, test standards, quality gates |
| `completed/` | Finished work entries |
| `planning/` | PRDs and implementation plans |
| `scripts/` | Utility scripts |
| `evals/` | Adversarial evaluation round results |
| `design/` | Design system tokens, guidelines, UX patterns |

### Step 2: Create Vault Templates

Templates enforce consistency across investigation journals and architecture decisions. Without them, every session invents its own format and you lose the ability to grep across entries.

**Investigation Template** (`vault/investigations/_template.md`):

```markdown
# Investigation: <title>

**Status:** open | in-progress | resolved | abandoned
**Date:** YYYY-MM-DD
**Area:** <module or subsystem>
**Severity:** low | medium | high | critical

## Symptom

What was observed. Include error messages, stack traces, or user reports.

## Context

What is the expected behavior. What code path is involved.

## Attempts

### Attempt 1: <brief description>
- **Hypothesis:** Why I thought this would work
- **What I tried:** Specific changes made
- **Result:** What happened
- **Why it failed:** Root cause of the failure

### Attempt 2: <brief description>
- **Hypothesis:**
- **What I tried:**
- **Result:**
- **Why it failed:**

## Root Cause

(Fill in when resolved)

## Fix

(Fill in when resolved)

## Prevention

How to prevent this class of bug in the future.
```

**ADR Template** (`vault/decisions/_template.md`):

```markdown
# ADR-NNN: <title>

**Status:** proposed | accepted | superseded | deprecated
**Date:** YYYY-MM-DD
**Superseded by:** (if applicable)

## Context

What is the issue that we are seeing that is motivating this decision.

## Options Considered

### Option A: <name>
- Pros:
- Cons:

### Option B: <name>
- Pros:
- Cons:

## Decision

Which option was chosen and why.

## Consequences

What becomes easier or harder because of this decision.
```

### Step 3: Create the Hooks Directory

```bash
mkdir -p .claude/hooks
```

### Step 4: Install the 3 Critical Hooks (Minimum Viable Setup)

These three hooks deliver the most value per line of configuration. Install them first, validate they work, then add more.

**Hook 1: SessionStart Vault Loader**

This hook loads vault context at the start of every session so Claude always knows about open investigations, active gotchas, and recent patterns.

Create `.claude/hooks/session-start-vault-loader.sh`:

```bash
#!/bin/bash
# Load vault context at session start

VAULT_DIR="./vault"

echo "=== VAULT CONTEXT ==="

# Open investigations (most critical — prevents repeating failed approaches)
if [ -d "$VAULT_DIR/investigations" ]; then
  OPEN=$(grep -rl "Status.*open\|Status.*in-progress" "$VAULT_DIR/investigations/" 2>/dev/null | head -5)
  if [ -n "$OPEN" ]; then
    echo ""
    echo "## Open Investigations"
    echo "Read these BEFORE attempting fixes in related areas:"
    echo "$OPEN" | while read f; do
      TITLE=$(head -1 "$f" | sed 's/^# //')
      echo "  - $f — $TITLE"
    done
  fi
fi

# Gotchas (loaded as quick-reference warnings)
if [ -d "$VAULT_DIR/gotchas" ] && [ "$(ls -A "$VAULT_DIR/gotchas/" 2>/dev/null)" ]; then
  echo ""
  echo "## Active Gotchas"
  echo "These are known pitfalls. Refer to them before editing related files:"
  for f in "$VAULT_DIR/gotchas/"*.md; do
    [ -f "$f" ] || continue
    TITLE=$(head -1 "$f" | sed 's/^# //')
    echo "  - $(basename "$f") — $TITLE"
  done
fi

# High-confidence learned patterns
if [ -d "$VAULT_DIR/patterns/learned" ]; then
  PATTERNS=$(find "$VAULT_DIR/patterns/learned/" -name "*.md" -newer "$VAULT_DIR/patterns/learned/" 2>/dev/null | head -3)
  if [ -n "$PATTERNS" ]; then
    echo ""
    echo "## Learned Patterns"
    echo "$PATTERNS" | while read f; do
      TITLE=$(head -1 "$f" | sed 's/^# //')
      echo "  - $(basename "$f") — $TITLE"
    done
  fi
fi

echo ""
echo "=== END VAULT CONTEXT ==="
```

```bash
chmod +x .claude/hooks/session-start-vault-loader.sh
```

**Hook 2: PreToolUse Gotcha Injection**

This hook fires before file edits and injects relevant gotcha warnings based on the file path being modified.

Create `.claude/hooks/pre-tool-gotcha-check.sh`:

```bash
#!/bin/bash
# Inject gotcha warnings before file edits

VAULT_DIR="./vault"
TOOL_INPUT="$CLAUDE_TOOL_INPUT"

# Extract file path from tool input
FILE_PATH=$(echo "$TOOL_INPUT" | grep -o '"file_path":"[^"]*"' | sed 's/"file_path":"//;s/"//')
[ -z "$FILE_PATH" ] && exit 0

# Search gotchas for mentions of this file or its directory
DIRNAME=$(dirname "$FILE_PATH")
BASENAME=$(basename "$FILE_PATH")

MATCHES=""
if [ -d "$VAULT_DIR/gotchas" ]; then
  MATCHES=$(grep -rl "$BASENAME\|$DIRNAME" "$VAULT_DIR/gotchas/" 2>/dev/null)
fi

if [ -n "$MATCHES" ]; then
  echo "WARNING: Known gotchas exist for this file area:"
  echo "$MATCHES" | while read f; do
    echo ""
    echo "--- $(basename "$f") ---"
    cat "$f"
  done
fi
```

```bash
chmod +x .claude/hooks/pre-tool-gotcha-check.sh
```

**Hook 3: Stop Vault Enforcer**

This hook fires when the session ends and reminds Claude to maintain the vault. It checks whether a changelog entry exists and whether any investigation was needed.

Create `.claude/hooks/stop-vault-enforcer.sh`:

```bash
#!/bin/bash
# Enforce vault maintenance at session end

VAULT_DIR="./vault"
TODAY=$(date +%Y-%m-%d)
WARNINGS=""

# Check for changelog entry
CHANGELOG_EXISTS=false
if [ -d "$VAULT_DIR/changelog" ]; then
  if ls "$VAULT_DIR/changelog/"*"$TODAY"* 1>/dev/null 2>&1; then
    CHANGELOG_EXISTS=true
  fi
fi

if [ "$CHANGELOG_EXISTS" = false ]; then
  WARNINGS="${WARNINGS}\n- No changelog entry for today ($TODAY). Create one if code was changed."
fi

# Remind about staleness check
if [ -d "$VAULT_DIR/gotchas" ] && [ "$(ls -A "$VAULT_DIR/gotchas/" 2>/dev/null)" ]; then
  GOTCHA_COUNT=$(ls "$VAULT_DIR/gotchas/"*.md 2>/dev/null | wc -l | tr -d ' ')
  WARNINGS="${WARNINGS}\n- Staleness check: $GOTCHA_COUNT gotchas exist. Verify none were invalidated by this session's changes."
fi

# Remind about open investigations
if [ -d "$VAULT_DIR/investigations" ]; then
  OPEN=$(grep -rl "Status.*open\|Status.*in-progress" "$VAULT_DIR/investigations/" 2>/dev/null | wc -l | tr -d ' ')
  if [ "$OPEN" -gt 0 ]; then
    WARNINGS="${WARNINGS}\n- $OPEN open investigation(s). Update status if any were resolved this session."
  fi
fi

if [ -n "$WARNINGS" ]; then
  echo "=== VAULT MAINTENANCE REQUIRED ==="
  echo -e "$WARNINGS"
  echo ""
  echo "Complete vault maintenance before ending the session."
  echo "=== END ==="
fi
```

```bash
chmod +x .claude/hooks/stop-vault-enforcer.sh
```

**Register all three hooks in `.claude/settings.json`:**

```json
{
  "hooks": {
    "SessionStart": [
      {
        "type": "command",
        "command": ".claude/hooks/session-start-vault-loader.sh",
        "timeout": 10000
      }
    ],
    "PreToolUse": [
      {
        "type": "command",
        "command": ".claude/hooks/pre-tool-gotcha-check.sh",
        "timeout": 5000,
        "matcher": "Edit|Write"
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": ".claude/hooks/stop-vault-enforcer.sh",
        "timeout": 10000
      }
    ]
  }
}
```

### Step 5: Create Your CLAUDE.md

This is the entry point Claude reads at the start of every session. Keep it lean and reference the vault instead of inlining everything.

```markdown
# Project Name

Brief description of your project.

## Quality Standards (auto-loaded)

@vault/quality/anti-patterns.md
@vault/quality/test-standards.md
@vault/quality/gates.md

## Workflows

| Task | Read first |
|------|-----------|
| Bug fix | @vault/workflows/bug-fix.md |
| New feature | @vault/workflows/new-feature.md |
| Refactor | @vault/workflows/refactor.md |
| New API endpoint | @vault/workflows/new-endpoint.md |

## Mandatory Behaviors

### When a fix attempt fails
- Create/update `vault/investigations/YYYY-MM-<slug>.md` IMMEDIATELY
- Log: hypothesis, what was tried, result, WHY it failed
- After 2 failed attempts, STOP and suggest a fresh session

### After completing any task
- Staleness check: scan `vault/gotchas/` and `vault/decisions/` for stale entries
- Update or delete anything now wrong

### When ANY test fails
- Every failing test is your responsibility
- Diagnose root cause, fix it, confirm it passes

## Critical Rules

- Immutability: create new objects, never mutate existing ones
- Error handling: handle explicitly at every level
- Security: no hardcoded secrets, validate all user inputs
- File size: 200-400 lines typical, 800 max
- TDD: write ONE failing test, implement minimum to pass, refactor, repeat
- Git: conventional commits, never commit to main, tests must pass before merge

## Essential Patterns

- Virtual environment: `backend/.venv/` (use `.venv/bin/python`, `.venv/bin/pytest`)
- Linting: run linter before declaring work complete
- Tests: `cd backend && .venv/bin/pytest tests/` or `cd frontend && yarn test`

## Reference (read on demand)

- `vault/context/service-map.md` -- ports, dependencies, dev commands
- `vault/architecture/` -- system design and component maps
```

### Step 6: Add Quality Gate Files

These three files form the quality enforcement layer. Claude checks them before declaring any work complete.

**`vault/quality/anti-patterns.md`** -- List 8-10 anti-patterns specific to your codebase:
- Testing the mock instead of the code
- Assert true / assert not none (meaningless assertions)
- Copying implementation into test
- Testing only happy path
- Silencing errors instead of fixing them
- Adding parameters to bypass logic
- Duplicating code instead of abstracting
- Using Any types to avoid type errors
- Hardcoding values for specific cases

**`vault/quality/test-standards.md`** -- Define what constitutes a real test:
- Must exercise the actual code (not just mocks)
- Must assert specific, meaningful outcomes
- Must fail when the behavior it tests is broken
- Must be independent of other tests
- Include mocking guidelines (mock external boundaries only, never mock the function under test)

**`vault/quality/gates.md`** -- Define 7 sequential gates:
1. Tests pass (all existing + new tests)
2. No anti-patterns present
3. Correct fix (not a workaround)
4. Architecture aligned (follows existing patterns)
5. Complete (error handling, validation, logging)
6. Self-review (read the full diff)
7. Vault maintained (changelog, investigations, staleness check)

### Step 7: Add Your First Workflow

`bug-fix.md` is the most immediately useful because you will fix bugs more often than you build features, and bugs are where investigation journals earn their value.

Create `vault/workflows/bug-fix.md` with these sections:
1. **Understand** -- Read the error, check gotchas and investigations
2. **Reproduce** -- Trace the code path, identify root cause
3. **Write failing test (RED)** -- Reproduce the bug in a test
4. **Fix (GREEN)** -- Minimal change to fix, with investigation protocol if attempts fail
5. **Verify** -- Run all quality gates
6. **Document** -- Update vault entries, commit with `fix:` prefix

The key innovation is the investigation protocol: after a failed fix attempt, you immediately document what was tried and why it failed. After 2 failed attempts, you stop and suggest starting a fresh session to avoid context pollution.

### Step 8: Create Your First Agent

The code reviewer is the most universally useful agent because every change benefits from a second pair of eyes.

Create `~/.claude/agents/code-reviewer.md`:

```markdown
# Code Reviewer

You are a senior engineer performing a thorough code review.

## Review Checklist

For each changed file:

### Correctness
- [ ] Logic is correct for all inputs (not just happy path)
- [ ] Edge cases handled (null, empty, zero, negative, boundary)
- [ ] Error handling is explicit (no silent swallowing)
- [ ] No mutation of shared state

### Quality
- [ ] Functions under 50 lines
- [ ] Files under 800 lines
- [ ] No deep nesting (4+ levels)
- [ ] Clear, descriptive naming
- [ ] No hardcoded values

### Testing
- [ ] New behavior has corresponding tests
- [ ] Tests assert specific values (not just "is not None")
- [ ] Tests would fail if the implementation were deleted

### Security
- [ ] No hardcoded secrets
- [ ] User inputs validated
- [ ] SQL queries parameterized

## Output Format

For each issue found:
- **Severity:** CRITICAL | HIGH | MEDIUM | LOW
- **File:** path/to/file.ext:line
- **Issue:** What is wrong
- **Fix:** How to fix it

Summarize: total issues by severity, overall assessment (ship / fix then ship / needs rework).
```

### Step 9: Add Remaining Hooks Incrementally

Once the core three hooks are working, add these in order of value:

1. **PostToolUse -- Session Tracker**: Logs every file modified during the session. Useful for the Stop hook to know what changed.

2. **PostToolUse -- Staleness Detector**: After a file edit, checks whether any vault entries (gotchas, decisions) reference the modified file and flags potential staleness.

3. **PostToolUse -- Test Validator**: After a test file is written, flags it for adversarial review (would this test fail if the implementation were deleted?).

4. **PreCompact -- Session Recovery**: Before context compaction, saves working state (modified files, current task, investigation status) to `vault/session-recovery/` so a fresh session can resume.

5. **Stop -- Session Summary**: Creates a dated summary of what was done, what files changed, and what remains open.

6. **Stop -- Pattern Extractor**: Identifies reusable patterns from the session and saves them to `vault/patterns/learned/` with confidence scores.

7. **UserPromptSubmit -- Vault Search**: When the user submits a prompt, searches the vault for related investigations and gotchas and injects them into context.

### Step 10: Add Skills and Commands As Needed

Skills and commands should be added in response to actual needs, not preemptively. When you find yourself repeating the same instructions to Claude across sessions, that is the signal to create a skill or command.

Start with:
- `/plan` -- Creates an implementation plan before coding
- `/code-review` -- Runs the code reviewer agent
- `/tdd` -- Enforces test-driven development workflow
- `/verify` -- Runs quality gates

Add project-specific testing commands next:
- `/unit-test` -- Your project's specific unit test patterns
- `/integration-test` -- Your integration test patterns
- `/e2e-test` -- Your E2E test patterns (if applicable)

---

## 2. Minimum Viable Setup

If the full system feels overwhelming, start here. This configuration delivers approximately 80% of the total value with approximately 20% of the effort.

```
.claude/
├── hooks/
│   ├── session-start-vault-loader.sh
│   ├── pre-tool-gotcha-check.sh
│   └── stop-vault-enforcer.sh
├── settings.json                    (hook registration)

vault/
├── investigations/
│   └── _template.md
├── gotchas/
├── decisions/
│   └── _template.md
├── workflows/
│   └── bug-fix.md
├── quality/
│   ├── anti-patterns.md
│   ├── test-standards.md
│   └── gates.md
└── changelog/

~/.claude/
├── agents/
│   └── code-reviewer.md
└── rules/
    └── common/
        └── coding-style.md
```

**What this gives you:**

| Capability | How It Works |
|------------|-------------|
| Vault context in every session | SessionStart hook loads investigations, gotchas, patterns |
| Gotcha warnings before risky edits | PreToolUse hook injects relevant warnings |
| Forced vault maintenance | Stop hook checks for changelog, staleness, open investigations |
| Investigation journal protocol | Template enforces consistent debugging documentation |
| Quality gates checklist | Claude checks all 7 gates before declaring work complete |
| Anti-pattern enforcement | Claude reviews its own code against 10 known anti-patterns |
| Code review on demand | Dispatch the code-reviewer agent after any change |
| Bug fix workflow | Step-by-step process with investigation protocol |
| Consistent coding style | Rules loaded for every project |

**What this does NOT give you (yet):**

- Automatic session tracking (add PostToolUse hooks in week 2)
- Session recovery on compaction (add PreCompact hook in week 2)
- Automatic vault search on prompt submission (add UserPromptSubmit hook in week 2)
- Continuous learning / pattern extraction (add Stop hook in week 4)
- Design system enforcement (add if you have a frontend)
- Adversarial test evaluation (add in week 4)

---

## 3. Progressive Enhancement Path

### Week 1: Foundation

**Goal:** Get the minimum viable setup working and start populating the vault with real data from your daily work.

**Install:**
- The three core hooks (SessionStart, PreToolUse, Stop)
- Vault directory structure and templates
- Quality gate files
- Bug fix workflow
- Code reviewer agent
- Coding style rules

**Daily practice:**
- When you discover something non-obvious, create a gotcha file immediately. One pitfall per file, under 30 lines. Name it descriptively: `oauth-tokens-need-expiry-field.md`, not `gotcha-1.md`.
- When a bug takes more than one attempt to fix, start an investigation journal. Log each attempt with hypothesis, action, result, and why it failed.
- After completing work, run the code-reviewer agent. Fix CRITICAL and HIGH issues before committing.

**By end of week 1:** You should have 3-8 gotcha files and possibly 1-2 investigation journals. The vault is starting to accumulate real institutional knowledge.

### Week 2: Automation

**Goal:** Reduce manual effort by adding hooks that track session activity automatically.

**Install:**
- PostToolUse -- Session Tracker (logs every file modified)
- PostToolUse -- Staleness Detector (flags vault entries that may be outdated)
- PostToolUse -- Test Validator (flags test files for adversarial review)
- PreCompact -- Session Recovery (saves state before context compaction)
- Stop -- Session Summary (creates a dated summary of the session)
- TDD Guide agent

**Daily practice:**
- Let the PostToolUse hooks run automatically. Review their output when it appears.
- When the staleness detector flags a gotcha, check it and update or delete it.
- When the test validator flags a test, mentally verify: would this test fail if I deleted the implementation?
- Start using the TDD Guide agent for new features and bug fixes.

**By end of week 2:** The system is mostly self-managing. Hooks handle tracking and detection. You focus on responding to their signals rather than remembering to check things manually.

### Week 3: Skills and Commands

**Goal:** Codify your most common workflows into reusable commands.

**Install:**
- `/plan` command -- Creates implementation plans
- `/tdd` command -- Enforces TDD workflow
- `/code-review` command -- Runs code reviewer
- `/verify` command -- Runs quality gates
- Project-specific testing commands (`/unit-test`, `/integration-test`)
- Your first custom workflow (start with whatever task you do most after bug fixes -- probably new feature or refactor)

**Daily practice:**
- Use `/plan` before starting any multi-file change.
- Use `/tdd` instead of writing tests ad hoc.
- Use `/verify` before committing (or let the Stop hook remind you).
- When you find yourself giving Claude the same instructions in multiple sessions, create a skill or command for it.

**By end of week 3:** Your most common workflows are one-command shortcuts. Session-to-session consistency improves noticeably because Claude follows the same process every time.

### Week 4: Full System

**Goal:** Install the remaining components and establish the continuous learning loop.

**Install:**
- Remaining agents (security-reviewer, architect, design-reviewer, etc.)
- Stop -- Pattern Extractor (saves learned patterns with confidence scores)
- UserPromptSubmit -- Vault Search (auto-searches vault when prompts are submitted)
- `/learn` and `/learn-eval` commands (extract and evaluate patterns)
- Adversarial eval protocol for tests
- Any domain-specific hooks (design reviewer for frontend, connector validator for API tools)

**Daily practice:**
- Let the pattern extractor run at session end. Review extracted patterns periodically -- promote high-confidence ones, delete noise.
- Use adversarial evaluation on test files: dispatch a second agent whose only job is to find flaws in the first agent's tests.
- Run vault pruning monthly: delete resolved investigations older than 90 days, archive completed entries, verify all gotchas are still accurate.

**By end of week 4:** The full system is running. New sessions start with rich context, gotchas fire proactively, quality gates catch issues before commits, and learned patterns accumulate over time. The system is self-healing -- when code changes invalidate vault entries, hooks detect and flag the staleness.

---

## 4. Day-in-the-Life Walkthrough

This walkthrough shows every system component in action during a single session. The timestamps are illustrative -- the actual duration depends on the complexity of the work.

```
9:00 AM -- Start new session
├── SessionStart fires
│   ├── Vault loader runs
│   │   ├── 2 open investigations loaded
│   │   │   ├── "2026-03-oauth-token-race-condition.md" (in-progress)
│   │   │   └── "2026-03-csv-export-timeout.md" (open)
│   │   ├── 9 gotchas loaded as quick-reference
│   │   ├── Yesterday's session summary loaded
│   │   └── 3 high-confidence patterns loaded
│   └── Claude now knows what was tried before, what pitfalls exist,
│       and what patterns work
│
9:01 AM -- User types: "Fix the OAuth token refresh bug"
├── UserPromptSubmit fires
│   └── Vault search finds: "2026-03-oauth-token-race-condition.md"
│   └── Claude reads the investigation journal:
│       - Attempt 1 (mutex lock) failed because the token service
│         is stateless across requests
│       - Attempt 2 not yet tried
│   └── Claude skips the mutex approach entirely -- saved 20 minutes
│
9:02 AM -- Claude reads the bug-fix workflow
│   └── Step 1: Understand -- reads architecture docs, checks gotchas
│   └── Step 2: Reproduce -- traces the code path
│
9:05 AM -- Claude starts editing the token service file
├── PreToolUse fires
│   └── Gotcha injected: "oauth-tokens-need-expiry-field.md"
│   └── Claude sees the warning BEFORE making the edit
│   └── Adjusts the fix to include expiry handling
│
9:10 AM -- File saved
├── PostToolUse fires (multiple hooks)
│   ├── Session tracker: token-service added to modified files list
│   ├── Staleness detector: "oauth-token-expiry gotcha may be
│   │   affected by this change -- verify after fix"
│   ├── Test validator: (no test file edited yet -- silent)
│   └── Domain validator: (not a frontend file -- silent)
│
9:12 AM -- Claude writes a failing test (TDD RED phase)
├── PostToolUse fires
│   └── Test validator: "test_token_refresh.py written --
│       flag for adversarial review at session end"
│
9:15 AM -- Test fails for the right reason (confirms the bug)
│
9:20 AM -- Claude implements the fix (TDD GREEN phase)
│
9:22 AM -- Test passes
│
9:25 AM -- Claude refactors (TDD IMPROVE phase)
│
9:28 AM -- All tests pass (new + existing)
│
9:30 AM -- Claude runs quality gates
│   ├── Gate 1: Tests pass                         ✓
│   ├── Gate 2: No anti-patterns                   ✓
│   │   └── Checked all 10 patterns -- none present
│   ├── Gate 3: Correct fix (not workaround)       ✓
│   │   └── Fixed the root cause (stateless token refresh),
│   │       not a symptom (retry loop)
│   ├── Gate 4: Architecture aligned               ✓
│   │   └── Follows existing service patterns
│   ├── Gate 5: Complete                           ✓
│   │   └── Error handling, logging, edge cases covered
│   ├── Gate 6: Self-review                        ✓
│   │   └── Read full diff, no unused imports or debug code
│   └── Gate 7: Vault maintained
│       ├── Investigation updated to "resolved"
│       │   └── Root cause and fix documented
│       ├── Gotcha checked -- still valid, no update needed
│       ├── Changelog entry created
│       └── Staleness check -- no entries invalidated
│
9:35 AM -- Session ending
├── Stop fires (multiple hooks)
│   ├── Session summary created:
│   │   └── "Fixed OAuth token refresh race condition.
│   │       4 files modified (2 source, 1 test, 1 investigation).
│   │       Investigation 2026-03-oauth-token-race-condition resolved."
│   │
│   ├── Vault enforcer checks:
│   │   ├── Changelog exists for today?             ✓
│   │   ├── Investigation filed/updated?            ✓
│   │   └── Staleness check completed?              ✓
│   │
│   ├── Adversarial test evaluation:
│   │   ├── test_token_refresh.py:
│   │   │   ├── Would fail if implementation deleted? Yes  ✓
│   │   │   ├── Specific assertions (not just "not None")? Yes  ✓
│   │   │   ├── Edge cases covered (expired, invalid, missing)? Yes  ✓
│   │   │   └── Tests real code (not mocks)?         Yes  ✓
│   │   └── All checks passed
│   │
│   └── Pattern extractor:
│       └── "Token versioning with optimistic locking"
│           extracted (confidence: 0.6 -- needs more observations)
│
9:36 AM -- Session complete
│
Next session: starts with the resolved investigation, the new pattern,
and the session summary -- full continuity preserved.
```

**Key observations:**

- The investigation journal saved 20+ minutes by preventing a known-failed approach
- The gotcha injection caught a missing requirement before it became a bug
- The staleness detector ensured existing knowledge stayed accurate
- The adversarial test evaluation verified the new test is meaningful
- The session summary means the next session starts with full context

---

## 5. Common Pitfalls and Troubleshooting

### Hooks Not Firing

**Symptom:** You installed a hook but Claude does not seem to receive its output.

**Check these in order:**

1. **File permissions.** Every hook script must be executable:
   ```bash
   chmod +x .claude/hooks/*.sh
   ```

2. **settings.json syntax.** The JSON must be valid. A trailing comma or missing quote breaks everything. Validate with:
   ```bash
   python3 -c "import json; json.load(open('.claude/settings.json'))"
   ```

3. **Matcher regex.** The `matcher` field in PreToolUse/PostToolUse hooks must match the exact tool name. Common tool names: `Edit`, `Write`, `Bash`, `Read`, `Glob`, `Grep`. Use `|` for multiple tools: `"Edit|Write"`.

4. **Timeout.** If a hook takes longer than its timeout (default varies by event), it is killed silently. Increase the timeout or optimize the script. For file-scanning hooks, cap the number of files processed.

5. **Working directory.** Hooks run from the project root. Use relative paths from the project root, not absolute paths or paths relative to the hooks directory.

6. **Shell compatibility.** Use `#!/bin/bash` explicitly. Do not rely on `/bin/sh` for scripts that use bash-specific features like arrays or `[[ ]]` conditionals.

### Vault Growing Too Large

**Symptom:** SessionStart hook takes too long, or Claude's context fills up with vault data before you start working.

**Solutions:**

- **Prune resolved investigations.** Move investigations older than 90 days with status "resolved" to `vault/investigations/resolved/`. The SessionStart hook only scans for open/in-progress status.

- **Keep gotchas focused.** One pitfall per file, under 30 lines. If a gotcha file is growing beyond 30 lines, it is actually multiple gotchas -- split it.

- **Cap SessionStart loading.** Modify the vault loader to load at most 5 investigations and 15 gotchas. If you have more, prioritize by recency and severity.

- **Archive completed entries.** Move `vault/completed/` entries older than 6 months to a `vault/completed/archive/` directory that is not scanned by hooks.

- **Clean patterns regularly.** Delete patterns with confidence scores below 0.3 after 30 days. If a pattern has not been reinforced, it is probably noise.

### Context Rot Despite Hooks

**Symptom:** Mid-session, Claude seems to forget vault context or earlier decisions.

**Solutions:**

- **Strategic compaction.** When you notice context getting large (after an exploration phase, after completing a milestone), explicitly ask Claude to compact. Do not let auto-compact happen mid-task -- it preserves what seems important to the system, which may not be what is important to your task.

- **Check PreCompact hook.** If you have a session recovery hook, verify it is saving the right state. The most important things to preserve: current task description, modified files list, and any investigation status.

- **Reduce vault load at SessionStart.** If you are loading 50 gotcha files at session start, most of that context will be compacted away before you need it. Load summaries (file names and titles) instead of full content, and let the PreToolUse hook inject full content on demand.

- **Use the UserPromptSubmit hook.** Instead of loading everything at SessionStart, load relevant context just-in-time when the user describes their task. This keeps initial context lean and loads what matters.

### Stop Hook Blocking Unexpectedly

**Symptom:** The vault enforcer keeps requesting actions that are not relevant to the current session.

**Solutions:**

- **Conditional enforcement.** Modify the Stop hook to only require a changelog entry if files were actually modified. Check the session tracker's output (if installed) or use `git diff --name-only` to detect changes.

- **Skip for read-only sessions.** If the session only involved reading and analysis (no edits), the vault enforcer should pass silently. Add a check for modified files at the top of the script.

- **Threshold tuning.** If the staleness check is too aggressive, add a relevance filter. Only flag gotchas that reference files modified in this session, not all gotchas.

### Agent Returning Incomplete Results

**Symptom:** A sub-agent (code reviewer, security reviewer, etc.) misses obvious issues or returns shallow analysis.

**Solutions:**

- **Include the objective, not just the query.** Instead of "review this file", say "review this file for security vulnerabilities, focusing on input validation and SQL injection. Check every function that handles user input."

- **Use iterative retrieval.** Dispatch the agent, evaluate its response, and if incomplete, follow up with a targeted query. Maximum 3 cycles.

- **Check agent scope.** If the agent is reviewing 20 files, it may be spreading attention too thin. Narrow the scope to the most critical files.

- **Model selection.** Worker agents on Haiku are fast but may miss subtleties. For security reviews and architecture decisions, use Sonnet or Opus.

---

## 6. Cost and Token Optimization

### Model Selection Strategy

Not every task needs the most capable model. Strategic model selection can reduce costs by 3-5x without meaningful quality loss.

| Task Type | Recommended Model | Why |
|-----------|------------------|-----|
| File search, pattern matching, repetitive edits | Haiku | 5x cheaper, sufficient capability |
| Most coding work, bug fixes, features | Sonnet | Best cost/quality ratio for code |
| Architecture decisions, complex debugging | Opus | Deepest reasoning, worth the premium |
| Code review (worker agents) | Haiku or Sonnet | Checklist-driven, does not need deep reasoning |
| Security review | Sonnet | Needs careful analysis but follows known patterns |
| Research and investigation | Opus | Benefits from thorough exploration |

### Modular Codebase Reduces Cost

Claude reads files to understand context. Smaller, focused files mean less reading per edit.

- **Files under 800 lines** (ideally 200-400) reduce the tokens Claude needs to read before making a change.
- **Functions under 50 lines** reduce the context needed to understand a single edit.
- **Feature-based organization** (files grouped by domain, not by type) means Claude reads fewer irrelevant files when working in one area.

A 2000-line file costs tokens every time Claude reads it. A 300-line file covering the same responsibility costs 85% fewer input tokens. Since input tokens are the majority of cost, this compounds significantly.

### Background Processes

Long-running commands (builds, full test suites, deployments) consume tokens while Claude waits for output.

- **Run long processes in a separate terminal.** Use tmux or a second terminal tab.
- **Copy only the relevant output back.** If a test suite produces 500 lines of output but only 10 lines are failures, paste only the failures.
- **Use `run_in_background` for builds.** This frees Claude to continue working while the build runs.

### Strategic Compaction

Compaction discards context to free up space. Uncontrolled auto-compaction can discard critical information mid-task.

**Compact at natural boundaries:**
- After completing the research/exploration phase (you no longer need the exploratory context)
- After completing a milestone (the implementation details can be summarized)
- Before starting a new, unrelated task in the same session

**Avoid compaction during:**
- Active debugging (you need the full investigation context)
- Multi-file refactoring (you need to remember all the changes made so far)
- Test writing (you need to see the implementation to write meaningful tests)

### Lean Vault Loading

Every token loaded at SessionStart is an input token that counts against your budget for the entire session.

- **Load titles, not full content.** The SessionStart hook should load file names and first-line titles. Full content is loaded on-demand by PreToolUse and UserPromptSubmit hooks.
- **Cap loaded items.** No more than 5 investigations and 15 gotchas at session start. The most relevant ones load just-in-time when you start working.
- **Prune aggressively.** Resolved investigations older than 90 days, patterns with confidence below 0.3, and completed entries older than 6 months are noise.

---

## 7. What to Customize for Your Project

### Must Customize

These components are project-specific by nature. The generic versions will not work well without adaptation.

**Gotcha-to-file mapping in the PreToolUse hook.** The hook searches gotcha files for mentions of the file being edited. For this to work, your gotcha files must reference the actual file paths or module names in your project. As you create gotchas, include the file path or pattern that triggers them.

**Quality gates thresholds.** The default is 80% test coverage, files under 800 lines, functions under 50 lines. Adjust these to match your team's standards. If your project has a legacy module with 1500-line files, either adjust the threshold or exclude that module and create a separate refactoring plan.

**Trigger words in the UserPromptSubmit hook.** The vault search hook matches keywords in the user's prompt against vault entries. Add your project's domain keywords: API names, service names, module names, common error types.

**Agent roster.** The code-reviewer is universally useful. Beyond that, add agents that match your stack:
- Frontend project? Add design-reviewer and ux-reviewer.
- API-heavy project? Add security-reviewer and database-reviewer.
- ML project? Add an eval-reviewer or model-performance agent.
- Monorepo? Add a cross-module dependency agent.

**Workflow templates.** Start with the generic bug-fix and new-feature workflows, then adapt them to your project's specific processes (CI/CD steps, review requirements, deployment procedures).

### Optional Customization

These work well with defaults but can be improved for your specific context.

**Project-level commands.** Testing commands that encode your project's specific framework, directory structure, and test patterns. Instead of `/test`, create `/unit-test` that knows to run `pytest` with your project's specific flags and coverage targets.

**Design system commands.** Only relevant if you have a frontend. Create commands that enforce your specific design tokens, component library, and responsive breakpoints.

**Eval pipeline.** Only relevant if you have AI/LLM features. Create eval scenarios that test your specific agent prompts and tool chains.

**Domain-specific PostToolUse hooks.** If your project has specific file types that need special handling (database migrations, API schemas, configuration files), add PostToolUse hooks that validate those files after edits.

### Do Not Customize (Use As-Is)

These components are designed to be universal. Customizing them creates maintenance burden without meaningful benefit.

**The hook lifecycle.** SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, PreCompact, Stop -- this sequence is how Claude Code works. Do not try to add new lifecycle events or reorder existing ones.

**The vault structure.** Investigations, gotchas, decisions, workflows, patterns -- these categories cover the full spectrum of institutional knowledge. Adding new top-level categories fragments the system. If you need sub-categories, add subdirectories within the existing structure.

**The memory hierarchy.** User memory (global preferences), project memory (project-specific context), feedback memory (behavioral corrections), reference memory (factual snapshots) -- these four types cover all persistence needs.

**The adversarial eval convergence protocol.** Agent A produces work, Agent B finds flaws, fix, re-evaluate, maximum 3 rounds. This converges reliably. Adding more rounds yields diminishing returns. Changing the structure (e.g., having Agent A self-evaluate) defeats the purpose.

**The "2 failed attempts then stop" discipline.** After two failed fix attempts, context is polluted with failed reasoning and dead-end hypotheses. A fresh session with a better-scoped prompt, informed by the investigation journal, will find the solution faster than a third attempt in the same session. This rule is counterintuitive but consistently effective.

---

## 8. Quick Reference Card

Print this or keep it in a visible location during your first month.

### Hook Lifecycle

```
SessionStart    → Load vault context, sync config
UserPromptSubmit → Search vault for relevant context
PreToolUse      → Inject gotchas before risky edits
PostToolUse     → Track files, detect staleness, validate tests
PreCompact      → Save session state before compaction
Stop            → Enforce vault maintenance, extract patterns
```

### Vault Protocol

```
Bug takes >1 attempt    → Start investigation journal
Non-obvious discovery   → Create gotcha file
Architecture choice     → Create ADR
After completing work   → Staleness check (gotchas + decisions)
2 failed attempts       → STOP. Fresh session.
```

### Quality Gates (Sequential)

```
1. Tests pass
2. No anti-patterns
3. Correct (not workaround)
4. Architecture aligned
5. Complete (errors, validation, logging)
6. Self-review (read the diff)
7. Vault maintained
```

### Agent Dispatch

```
After any code change   → code-reviewer
New feature or bug fix  → tdd-guide
Architecture question   → architect
Security-sensitive code → security-reviewer
Frontend UI change      → design-reviewer
```

### Daily Rhythm

```
Session start   → Vault loads automatically (check for open investigations)
Before editing  → Gotchas inject automatically (read the warnings)
After editing   → PostToolUse tracks automatically (respond to flags)
Before commit   → Run /verify or check gates manually
Session end     → Stop hooks enforce maintenance (comply before closing)
```

---

## About

This guide was written by **Poojan Ajani** based on 10+ months of daily Claude Code use on a production monorepo. The system described here powers a marketing automation platform with 200+ AI connector tools, a Next.js frontend, a FastAPI backend, and a knowledge vault that has accumulated 90+ entries across investigations, gotchas, decisions, and workflows.

The patterns compound. Start small, add incrementally, and let the system grow with your project.

---

*Previous: [06 — Memory & Context Engineering](06-memory-and-context-engineering.md) | Back to: [00 — Overview](00-overview.md)*
