# Claude Code SuperUser Guide by Poojan Ajani

## Part 6: Memory & Context Engineering

Claude Code is powerful, but it has a fundamental limitation: **sessions are ephemeral**. When a session ends, everything Claude learned during that session vanishes. When context compaction triggers mid-session, critical working state can be silently dropped. This part covers how to build persistent memory systems and engineer context so that Claude retains what matters across sessions, across compactions, and across team members.

---

## Table of Contents

1. [The Context Problem](#1-the-context-problem)
2. [Memory Types](#2-memory-types)
3. [What NOT to Save in Memory](#3-what-not-to-save-in-memory)
4. [Session Persistence Patterns](#4-session-persistence-patterns)
5. [Strategic Compaction](#5-strategic-compaction)
6. [Continuous Learning](#6-continuous-learning)
7. [Context Injection Hierarchy](#7-context-injection-hierarchy)
8. [The Vault as Long-Term Memory vs Memory Files as Behavioral Preferences](#8-the-vault-as-long-term-memory-vs-memory-files-as-behavioral-preferences)
9. [Key Principles](#9-key-principles)

---

## 1. The Context Problem

Every Claude Code session starts with amnesia. Claude does not remember what you worked on yesterday, what approach failed last week, or what patterns your team established last month. This creates four distinct problems:

**Session Termination Wipes Everything**
When you close a session or start a new one, all accumulated context disappears. Claude forgets the files it read, the debugging hypotheses it explored, the architectural decisions it reasoned through, and the half-finished plan it was executing.

**Context Compaction Drops Working State**
Claude Code has a finite context window. When the window fills up, the system automatically compacts -- summarizing earlier conversation to free space. This compaction is lossy. It often drops the precise error messages, file paths, and intermediate reasoning that Claude needs to continue working effectively. The worst part: compaction happens at arbitrary points, frequently mid-task.

**Memory Files Only Store Preferences**
Claude Code's built-in memory system (the `MEMORY.md` file and associated memory entries) stores behavioral preferences -- how you want Claude to work. It does not store working context like "we were debugging the payment webhook and narrowed the issue to a race condition in the token refresh flow."

**CLAUDE.md Is Static**
Your project instructions in `CLAUDE.md` define the project landscape. They do not capture the dynamic, evolving knowledge that accumulates during development -- failed approaches, non-obvious discoveries, architectural decisions made under pressure.

The solution requires layering multiple systems:

```mermaid
graph TD
    subgraph "Session-Level (hours)"
        WS[Working State]
        RC[Recovery Files]
    end

    subgraph "Cross-Session (days)"
        SS[Session Summaries]
        INV[Investigations]
    end

    subgraph "Permanent"
        MEM[Memory Files<br/>Behavioral Preferences]
        VAULT[Vault<br/>Institutional Knowledge]
        CMD[CLAUDE.md<br/>Project Instructions]
    end

    WS -->|PreCompact Hook| RC
    RC -->|SessionStart Hook| WS
    WS -->|Stop Hook| SS
    SS -->|SessionStart Hook| WS
    WS -->|Discovery| VAULT
    WS -->|/learn| MEM
    VAULT -->|Loaded by hooks| WS
    MEM -->|Always loaded| WS
    CMD -->|Always loaded| WS
```

---

## 2. Memory Types

Claude Code has four memory types for persistent behavioral preferences. Each serves a distinct purpose, and using the wrong type for the wrong content creates noise that degrades every future session.

### User Memories

Who you are, your role, expertise level, and how you want Claude to collaborate.

```markdown
---
name: user_profile
description: Senior backend engineer, Python/Go focus
type: user
---

Senior backend engineer with 8 years of experience. Primary languages
are Python and Go. Prefers terse, direct responses. Skip explanations
of basic concepts. Assume familiarity with distributed systems,
PostgreSQL, and async programming patterns.
```

User memories shape Claude's communication style and assumption level. A senior engineer does not need Claude to explain what a race condition is. A junior developer might.

### Feedback Memories

Corrections and confirmations from past sessions. **This is the most important memory type.** Feedback memories are Claude's learned lessons -- they prevent the same mistakes from recurring across sessions.

The critical rule: **always include WHY**, not just what. Without the reason, Claude cannot judge edge cases.

```markdown
---
name: feedback_no_preview
description: Never use preview tools for UI verification
type: feedback
---

Never use preview tools (preview_start, preview_screenshot, etc.) to
verify UI changes.

**Why:** The application requires authentication (Clerk) that the
preview browser cannot handle. Preview tools will always show a login
screen, not the actual UI.

**How to apply:** Verify frontend changes via tests, type checking,
and lint only. The developer tests UI changes in their own authenticated
browser session.
```

Another example:

```markdown
---
name: feedback_bug_test_mandate
description: Every bug fix MUST include a regression test
type: feedback
---

Every bug fix MUST include a regression test that would have caught the
original bug.

**Why:** Without a regression test, the same bug can reappear when
someone refactors the area. We have had bugs resurface three times
before this rule was established.

**How to apply:** Before fixing the bug, write a test that reproduces
it (RED). Then fix the code so the test passes (GREEN). Classify the
test gap (missing unit test, missing edge case, missing integration
test) in the commit message.
```

### Project Memories

Active initiatives, deadlines, temporary constraints. These are time-bound and should be cleaned up when they expire.

**Critical rule: convert relative dates to absolute dates.** "Next Friday" means nothing in a future session.

```markdown
---
name: project_merge_freeze
description: Merge freeze for mobile release cut
type: project
---

Merge freeze begins 2026-03-05 and ends 2026-03-12 for the mobile
release cut. During this period:
- No merges to main branch
- All PRs must target a feature branch
- Hotfixes require explicit approval

Delete this memory after 2026-03-12.
```

### Reference Memories

Pointers to external systems, dashboards, and tools. These help Claude find things it cannot discover from the codebase alone.

```markdown
---
name: reference_bug_tracker
description: Pipeline bugs tracked in Linear project INGEST
type: reference
---

Pipeline and data ingestion bugs are tracked in the Linear project
named "INGEST" (not the main project). Use the Linear MCP tool
to query issues there when investigating pipeline-related bugs.
```

### MEMORY.md Index File

`MEMORY.md` is not a memory itself -- it is an index. One line per entry, under 150 characters. Claude reads this file at the start of every session to know what memories exist.

```markdown
# Memory Index

## User
- [user_profile.md](user_profile.md) — Senior backend engineer, Python/Go, prefers terse responses

## Feedback
- [feedback_no_shortcuts.md](feedback_no_shortcuts.md) — Never take shortcuts; prefer clean rewrites
- [feedback_no_preview.md](feedback_no_preview.md) — Never use preview tools for UI verification
- [feedback_bug_test.md](feedback_bug_test.md) — Every bug fix MUST include a regression test

## Project
- [project_merge_freeze.md](project_merge_freeze.md) — Merge freeze 2026-03-05 to 2026-03-12

## Reference
- [reference_bug_tracker.md](reference_bug_tracker.md) — Pipeline bugs tracked in Linear project INGEST
```

### Memory File Location

Memory files live in two locations depending on scope:

| Scope | Location | Loaded When |
|-------|----------|-------------|
| **Global** (all projects) | `~/.claude/memory/` | Every session |
| **Project** (this repo only) | `~/.claude/projects/<project-hash>/memory/` | Sessions in this project |

Place a memory at the narrowest applicable scope. A preference like "prefer terse responses" is global. A rule like "never use preview tools" might be project-specific if only one project has the auth limitation.

---

## 3. What NOT to Save in Memory

Memory files are loaded into every session's context window. Every unnecessary memory wastes tokens and reduces the space available for actual work. Be ruthless about what goes in.

**Do NOT save:**

| Category | Why Not | Where It Belongs |
|----------|---------|-----------------|
| Code patterns and conventions | Derivable from the code itself | `CLAUDE.md` or `.claude/rules/` |
| File paths and project structure | Changes frequently, discoverable via tools | `CLAUDE.md` for critical paths only |
| Git history and recent changes | Use `git log`, `git blame`, `git diff` | Git itself |
| Debugging solutions | The fix is in the code; context is in the commit message | Vault investigations (if non-obvious) |
| Anything already in CLAUDE.md | Duplication wastes context tokens | `CLAUDE.md` |
| Ephemeral task details | "Currently working on the payment refactor" | Session recovery files (see Section 4) |
| Library API details | Look them up fresh each time | Documentation tools |
| Environment-specific config | Changes per machine | `.env` files, not memory |

**The litmus test:** If deleting the memory would not change Claude's behavior in a meaningful way, delete it. If the information can be derived from the codebase in under 30 seconds, do not save it.

---

## 4. Session Persistence Patterns

Memory files handle behavioral preferences. But what about working state -- the task you are in the middle of, the files you have been editing, the debugging context you have built up? That requires session persistence patterns implemented through hooks.

### Pattern 1: PreCompact Recovery Files

When Claude's context window fills up and compaction is about to happen, a PreCompact hook automatically saves the current working state to a recovery file.

**What gets saved:**
- Current task description and error context
- Files being worked on (paths and brief descriptions)
- Todo list state (what is done, what remains)
- Key findings so far (hypotheses, failed approaches)

**Hook implementation (`.claude/hooks/precompact.sh`):**

```bash
#!/bin/bash
# PreCompact hook: save working state before context compaction

RECOVERY_DIR="${PROJECT_ROOT}/vault/session-recovery"
mkdir -p "$RECOVERY_DIR"

TIMESTAMP=$(date +%Y%m%d-%H%M%S)
RECOVERY_FILE="${RECOVERY_DIR}/recovery-${TIMESTAMP}.md"

# The hook outputs instructions for Claude to follow
cat << 'EOF'
BEFORE COMPACTION: Save your current working state.

Create a recovery file with:
1. **Task:** One-sentence description of what you are working on
2. **Error/Issue:** The specific error or problem being solved
3. **Files:** List of files being modified (absolute paths)
4. **Progress:** What has been done, what remains
5. **Key Findings:** Non-obvious discoveries, failed approaches
6. **Next Step:** The immediate next action to take after recovery

Save to: vault/session-recovery/recovery-<timestamp>.md
TTL: 4 hours (delete files older than this)
EOF
```

**Recovery file format:**

```markdown
---
created: 2026-03-15T14:30:00
ttl: 4h
task: fixing race condition in token refresh
---

## Task
Fixing a race condition in the OAuth token refresh flow where
concurrent requests cause duplicate refresh attempts.

## Error
TypeError: Cannot read property 'access_token' of undefined
Occurs when two API calls trigger refresh simultaneously.

## Files Being Modified
- src/services/token-manager.ts (main fix)
- src/services/__tests__/token-manager.test.ts (regression test)
- src/lib/api-client.ts (caller that exposed the bug)

## Progress
- [x] Identified root cause: no mutex on refresh operation
- [x] Wrote failing test reproducing the race condition
- [ ] Implement mutex/lock on refresh
- [ ] Verify test passes
- [ ] Run full test suite

## Key Findings
- The refresh function is called from 3 different code paths
- Simple debounce does NOT work (tried it -- tokens expire at
  different times for different callers)
- Need a proper mutex that queues callers during refresh

## Next Step
Implement a promise-based mutex in token-manager.ts that
queues concurrent refresh requests behind the first one.
```

**The flow:**

```mermaid
graph LR
    Work[Working on Task] -->|Context limit approached| PC[PreCompact Hook Fires]
    PC -->|Claude saves state| RF[Recovery File Created]
    RF -->|Compaction happens| Fresh[Compacted Context]
    Fresh -->|Next user prompt| SS[SessionStart Hook]
    SS -->|Reads recovery file| Restored[Context Restored]
    Restored -->|Resumes work| Work2[Continues Task]

    style PC fill:#f9f,stroke:#333
    style RF fill:#bbf,stroke:#333
    style SS fill:#bfb,stroke:#333
```

### Pattern 2: Stop Session Summaries

When a session ends (user closes Claude Code or runs `/clear`), a Stop hook creates a persistent summary of what was accomplished.

**Summary format:**

```markdown
---
created: 2026-03-15T16:45:00
ttl: 48h
session_duration: 2h15m
---

## Session Summary

### What Was Done
- Fixed race condition in token refresh (3 files changed)
- Added mutex-based locking to prevent concurrent refreshes
- Wrote regression test covering the race condition scenario
- All tests passing (47 passed, 0 failed)

### Files Changed
- src/services/token-manager.ts (+45 -12)
- src/services/__tests__/token-manager.test.ts (+38 -0)
- src/lib/api-client.ts (+3 -1)

### Areas Modified
- Authentication / Token Management
- API Client Layer

### Continuation Notes
- The mutex implementation uses a simple promise queue. If
  performance becomes an issue under high concurrency, consider
  switching to a read-write lock pattern.
- The api-client.ts change is minimal (just awaiting the refresh
  result). May want to audit other callers of refreshToken() to
  ensure they also await properly.

### Open Questions
- Should the mutex timeout after N seconds to prevent deadlocks?
  Currently it waits indefinitely. Low risk but worth considering.
```

The 48-hour TTL is intentional -- long enough to bridge overnight breaks and weekends, short enough that stale summaries do not pollute future sessions.

### Pattern 3: SessionStart Recovery Loading

When a new session begins, the SessionStart hook automatically loads recent recovery files and session summaries to provide continuity.

**Loading priority:**

```mermaid
graph TD
    Start[New Session Starts] --> Check1{Recovery files<br/>from last 2 hours?}
    Check1 -->|Yes| Load1[Load Recovery Files<br/>Compaction recovery]
    Check1 -->|No| Check2{Session summaries<br/>from last 48 hours?}
    Load1 --> Check2
    Check2 -->|Yes| Load2[Load Session Summaries<br/>Cross-session continuity]
    Check2 -->|No| Check3{Vault context<br/>relevant to area?}
    Load2 --> Check3
    Check3 -->|Yes| Load3[Load Investigations<br/>Gotchas & Patterns]
    Check3 -->|No| Ready[Ready to Work]
    Load3 --> Ready

    style Load1 fill:#fbb,stroke:#333
    style Load2 fill:#fbf,stroke:#333
    style Load3 fill:#bbf,stroke:#333
```

**SessionStart hook output example:**

```
CONTEXT RECOVERY:

[Recovery File - 45 minutes ago]
Task: fixing race condition in token refresh
Progress: Root cause identified, failing test written, mutex implementation pending
Next step: Implement promise-based mutex in token-manager.ts

[Session Summary - 18 hours ago]
Completed: Added pagination to campaign list API (3 files, all tests passing)
Note: Frontend pagination component still needs the "load more" variant

[Vault Context]
Gotcha: Token refresh has a 60-second grace period before expiry
Investigation: 2026-03-sse-event-ordering (resolved) -- related async pattern
```

This creates a continuous chain:

```
Work --> PreCompact Save --> Compaction --> SessionStart Load --> Resume
Work --> Stop Summary --> New Session --> SessionStart Load --> Continue
```

### Cleanup

Recovery files and session summaries have TTLs. A cleanup script (run by a hook or cron job) removes expired files:

```bash
#!/bin/bash
# Clean up expired recovery files (4h TTL)
find vault/session-recovery/ -name "recovery-*.md" -mmin +240 -delete

# Clean up expired session summaries (48h TTL)
find vault/session-recovery/ -name "summary-*.md" -mmin +2880 -delete
```

---

## 5. Strategic Compaction

Auto-compaction is the default behavior in Claude Code: when the context window fills, the system automatically summarizes earlier conversation to free space. This is convenient but dangerous.

### Why Auto-Compaction Hurts

Auto-compaction happens at **arbitrary points**, often in the worst possible moment:
- Mid-debugging, when you have built up a mental model of the bug
- After reading several files but before acting on what was learned
- During a multi-step implementation, losing the plan context

The compaction algorithm does not know what is important to your current task. It treats a casual greeting the same as a critical error message.

### Strategic Compaction: Compact at Logical Boundaries

Instead of letting compaction happen randomly, disable auto-compact and trigger it manually at natural transition points.

**When to compact:**

| Transition | Why It Is Safe |
|------------|---------------|
| After exploration, before execution | You have decided what to do; the exploration context is no longer needed |
| After completing a feature, before starting the next | The completed feature's context is captured in code and tests |
| After fixing a bug, before moving on | The fix context is in the commit; the debugging journey is not needed |
| After a planning phase, before implementation | The plan is written down; the brainstorming context can go |
| When Claude starts struggling with long context | Responses slow down, Claude repeats itself, or loses track of the task |

**When NOT to compact:**

| Moment | Why It Is Dangerous |
|--------|-------------------|
| Mid-debugging | You lose the hypothesis chain and failed approaches |
| While reading multiple related files | You lose the cross-file context needed for the change |
| During a multi-file refactor | You lose track of which files were already changed |
| Right after receiving a complex prompt | You lose the full understanding of what was asked |

### The Workflow

```mermaid
graph TD
    E[Explore / Research Phase] -->|Read files, understand context| D[Decision Point]
    D -->|"Manual compact"| C[Compacted State]
    C -->|Clean context| I[Implementation Phase]
    I -->|Complete milestone| M[Milestone Done]
    M -->|"Manual compact"| C2[Compacted State]
    C2 -->|Clean context| N[Next Task]

    style D fill:#ff9,stroke:#333
    style M fill:#ff9,stroke:#333
```

### Disabling Auto-Compact

You can disable auto-compaction in your settings so that Claude only compacts when you explicitly ask:

```json
{
  "autoCompact": false
}
```

Then compact manually with `/compact` when you reach a logical transition point. If you prefer to keep auto-compact enabled, at minimum ensure your PreCompact hook saves working state (Pattern 1 above) so recovery is possible.

---

## 6. Continuous Learning

The most sophisticated teams do not just persist state -- they extract reusable patterns from every session. This turns each debugging session, each feature build, and each failed approach into institutional knowledge that benefits all future sessions.

### Pattern Extraction at Session End

The Stop hook does more than save a session summary. It also prompts Claude to review the session and identify:

1. **Non-obvious approaches that worked** -- "Sorting by creation timestamp instead of ID fixed the ordering issue because IDs are UUIDs, not sequential"
2. **Patterns that could be reused** -- "Queue-based collector pattern for async generator streams"
3. **Mistakes that should be avoided** -- "Never debounce token refresh; callers have different expiry windows"

### Pattern File Format

Patterns are saved with metadata including a confidence score:

```markdown
---
name: async-generator-ordering
confidence: 0.8
date: 2026-03-15
area: streaming, sse
---

# Async Generator Ordering

When using async generators for SSE streams, events can arrive out
of order if multiple generators feed into a single stream.

**Problem:** Direct `yield` from multiple async sources creates
interleaving that depends on task scheduling, not logical order.

**Pattern:** Use a queue-based collector that accumulates events
from all sources, sorts by logical sequence number, then yields
in order.

**Anti-pattern:** Do NOT sort by timestamp. Events within the
same millisecond will have identical timestamps, making the sort
non-deterministic.

**Confidence history:**
- 0.5 -- Initial discovery (2026-03-15)
- 0.7 -- Applied successfully in message streaming (2026-03-18)
- 0.8 -- Applied successfully in tool call streaming (2026-03-22)
```

### Confidence Scoring

Confidence scores determine whether a pattern is loaded into future sessions:

```mermaid
graph LR
    New[New Pattern<br/>confidence: 0.5] -->|Applied successfully| Up1[0.6]
    Up1 -->|Applied successfully| Up2[0.7]
    Up2 -->|Applied successfully| Up3[0.8]
    Up3 -->|Applied successfully| Up4[0.9]
    Up4 -->|Applied successfully| Max[1.0 cap]

    New -->|Applied but failed| Down1[0.3]
    Down1 -->|Failed again| Down2[0.1]
    Down2 -->|Below threshold| Del[Candidate for deletion]

    style New fill:#ff9,stroke:#333
    style Max fill:#bfb,stroke:#333
    style Del fill:#fbb,stroke:#333
```

| Event | Score Change |
|-------|-------------|
| New pattern discovered | Start at 0.5 |
| Successfully applied in a session | +0.1 (max 1.0) |
| Applied but did not help or caused issues | -0.2 |
| Below 0.3 | Candidate for deletion |
| At 0.7 or above | Loaded at session start |

This decay mechanism ensures that patterns which sounded good but do not actually help get pruned automatically, while battle-tested patterns rise to the top.

### The /learn Command

Do not wait for session end to capture a pattern. When you discover something valuable mid-session, run `/learn` immediately:

```
/learn
```

This prompts Claude to:
1. Identify the pattern or discovery from the current session
2. Format it with proper metadata
3. Assign an initial confidence score of 0.5
4. Save it to the appropriate location (global or project-level)
5. Update the pattern index

### The /learn-eval Command

A more rigorous version that adds self-evaluation:

```
/learn-eval
```

This runs `/learn` and additionally:
1. Evaluates whether the pattern is genuinely reusable or too specific
2. Checks if a similar pattern already exists (to merge rather than duplicate)
3. Determines the correct scope -- global (all projects) or project-level
4. Rates the pattern's generalizability on a 1-5 scale

Only patterns scoring 3+ on generalizability are saved. This prevents the pattern library from filling with one-off tricks.

### Pattern Loading at Session Start

The SessionStart hook selectively loads patterns based on confidence and relevance:

```mermaid
graph TD
    SS[SessionStart] --> Scan[Scan pattern files]
    Scan --> Filter1{Confidence >= 0.7?}
    Filter1 -->|Yes| Filter2{Area matches<br/>current project?}
    Filter1 -->|No| Skip[Not loaded]
    Filter2 -->|Yes| Load[Loaded into context]
    Filter2 -->|No| Skip2[Not loaded unless global]

    style Load fill:#bfb,stroke:#333
    style Skip fill:#eee,stroke:#999
    style Skip2 fill:#eee,stroke:#999
```

This ensures that only proven, relevant patterns consume context tokens.

---

## 7. Context Injection Hierarchy

Understanding how Claude Code prioritizes different input sources is essential for placing rules and context at the right level.

```
System Prompt             (highest priority -- rarely used directly)
    |
User Messages             (your typed instructions)
    |
.claude/rules/ files      (persistent behavioral rules)
    |
CLAUDE.md files           (project instructions)
    |
Memory files              (loaded at session start)
    |
Hook output               (injected as tool results)
    |
Tool Results              (lowest priority -- file reads, search results, etc.)
```

### What This Means in Practice

**Strict behavioral rules** belong in `.claude/rules/`. These have higher authority than tool results, meaning Claude will follow them even if a file it reads suggests otherwise. Example: "Never mutate existing objects" in a rules file will override a code comment that says "mutate this object for performance."

**Dynamic context** works well as hook output. Hook output arrives as tool results (lower authority), but for most purposes -- loading recovery files, injecting vault context, reminding about patterns -- this level of authority is sufficient.

**Critical overrides** can use the `--system-prompt` flag for maximum authority. This is rarely needed. Reserve it for situations where you need to override built-in behaviors.

**For 95% of use cases**, `.claude/rules/` files and hook output provide the right balance of persistence and authority.

### Practical Placement Guide

| Content Type | Where to Place | Why |
|-------------|---------------|-----|
| "Never do X" rules | `.claude/rules/` | High authority, always loaded |
| Project conventions | `CLAUDE.md` | Loaded for all sessions in the project |
| Personal preferences | Memory files | Loaded for all sessions by this user |
| Working context | Hook output via recovery files | Dynamic, session-specific |
| Discovered patterns | Pattern files loaded by hooks | Selective, confidence-gated |
| Vault knowledge | Loaded by SessionStart hook | Relevant entries only |

---

## 8. The Vault as Long-Term Memory vs Memory Files as Behavioral Preferences

These two systems serve fundamentally different purposes. Conflating them leads to either noisy memory files or an underused vault.

| Aspect | Memory Files | Vault |
|--------|-------------|-------|
| **Purpose** | Behavioral preferences | Institutional knowledge |
| **Scope** | How Claude should behave | What Claude should know |
| **Content** | "Prefer clean implementations" | "OAuth tokens race condition fixed with versioning" |
| **Lifespan** | Permanent until manually removed | Self-healing (stale entries detected and pruned) |
| **Loaded** | Always (via MEMORY.md index) | Selectively (by hook, based on relevance) |
| **Updated by** | User or /learn command | Automatically by hooks + manual staleness checks |
| **Volume** | Small (10-30 entries typical) | Large (hundreds of entries across investigations, gotchas, decisions) |
| **Failure mode** | Too many entries = wasted context | Stale entries = misleading guidance |

### Memory Files: The "How"

Memory files answer: "How should Claude work with me?"

- Communication style and expertise assumptions
- Tool usage restrictions and preferences
- Workflow preferences (TDD, commit style, review expectations)
- Active constraints (merge freezes, API limitations)

### Vault: The "What"

The vault answers: "What has happened in this project?"

- **Investigations:** Debugging journals with failed approaches and root causes
- **Gotchas:** Non-obvious constraints and "this looks like it should work but does not"
- **Decisions:** Architectural Decision Records (ADRs) with context and rationale
- **Patterns:** Discovered approaches with confidence scores

### Using Both Together

```mermaid
graph TD
    subgraph "Memory Files (Behavioral)"
        M1[feedback_no_shortcuts.md<br/>'Prefer clean implementations']
        M2[feedback_bug_test.md<br/>'Every bug fix needs a test']
        M3[user_profile.md<br/>'Senior engineer, terse responses']
    end

    subgraph "Vault (Knowledge)"
        V1[gotchas/token-refresh-race.md<br/>'Concurrent refresh causes duplicates']
        V2[investigations/2026-03-sse-ordering.md<br/>'Timestamp sort fails, use queue']
        V3[decisions/015-mutex-over-debounce.md<br/>'Mutex chosen over debounce for refresh']
    end

    Session[New Session] --> M1
    Session --> M2
    Session --> M3
    Session -->|SessionStart hook<br/>loads relevant entries| V1
    Session -->|If working on<br/>streaming code| V2
    Session -->|If working on<br/>token management| V3

    style M1 fill:#ffd,stroke:#333
    style M2 fill:#ffd,stroke:#333
    style M3 fill:#ffd,stroke:#333
    style V1 fill:#ddf,stroke:#333
    style V2 fill:#ddf,stroke:#333
    style V3 fill:#ddf,stroke:#333
```

The key insight: memory files are loaded **every session** (so keep them few and high-signal), while vault entries are loaded **selectively** (so they can be numerous without wasting context).

---

## 9. Key Principles

### 1. Session State Should Survive Compaction

The PreCompact hook saves working state. The SessionStart hook restores it. Compaction should be a speed bump, not a wall.

```
PreCompact --> Save state to file --> Compaction happens --> SessionStart --> Load state from file
```

If your setup does not have this chain, every compaction event resets Claude to zero.

### 2. Cross-Session Continuity Should Be Automatic

The Stop hook creates a session summary. The SessionStart hook in the next session loads it. You should not have to manually brief Claude on what happened yesterday.

```
Session N: Stop --> Write summary
Session N+1: Start --> Load summary --> "You were working on X, here is where you left off"
```

### 3. Learning Should Be Continuous

Every substantial session produces knowledge. The question is whether that knowledge is captured or lost. The Stop hook extracts patterns automatically. The `/learn` command captures them on demand. Neither requires manual effort beyond what the hooks provide.

### 4. Confidence Decays

A pattern discovered once is a hypothesis (0.5). A pattern applied successfully three times is reliable (0.8). A pattern that fails drops toward deletion. This natural selection ensures the pattern library stays useful over time, rather than accumulating untested ideas.

### 5. Memory Is for Behavior, Vault Is for Knowledge

Do not put debugging findings in memory files. Do not put workflow preferences in the vault. Each system has a purpose:

| Question | System |
|----------|--------|
| "How should Claude communicate with me?" | Memory |
| "What tool should Claude avoid using?" | Memory |
| "Why does the token refresh use a mutex?" | Vault |
| "What approach was tried and failed for SSE ordering?" | Vault |
| "What is the current merge freeze window?" | Memory (project type, with expiry) |
| "How was the merge freeze decision made?" | Vault (decisions) |

When in doubt, ask: "Is this about **how to work** or **what happened**?" The answer tells you where it belongs.

---

### Summary: The Complete Memory Architecture

```mermaid
graph TB
    subgraph "Permanent Layer"
        Rules[".claude/rules/<br/>Behavioral rules<br/>(highest authority)"]
        CMD["CLAUDE.md<br/>Project instructions"]
        MEM["Memory files<br/>Preferences & feedback"]
    end

    subgraph "Knowledge Layer"
        Gotchas["Vault: Gotchas<br/>Non-obvious constraints"]
        Investigations["Vault: Investigations<br/>Debugging journals"]
        Decisions["Vault: Decisions<br/>ADRs with rationale"]
        Patterns["Vault: Patterns<br/>Confidence-scored approaches"]
    end

    subgraph "Session Layer"
        Recovery["Recovery files<br/>4-hour TTL"]
        Summaries["Session summaries<br/>48-hour TTL"]
    end

    subgraph "Hooks (the glue)"
        SSHook["SessionStart<br/>Loads recovery + summaries + vault"]
        PCHook["PreCompact<br/>Saves working state"]
        StopHook["Stop<br/>Saves summary + extracts patterns"]
    end

    PCHook -->|writes| Recovery
    StopHook -->|writes| Summaries
    StopHook -->|writes| Patterns
    SSHook -->|reads| Recovery
    SSHook -->|reads| Summaries
    SSHook -->|reads| Gotchas
    SSHook -->|reads| Investigations
    SSHook -->|reads| Patterns

    Rules -->|always loaded| Session[Claude Session]
    CMD -->|always loaded| Session
    MEM -->|always loaded| Session
    SSHook -->|injects context| Session
```

The system works because each layer has clear ownership:
- **Permanent layer:** What never changes (or changes rarely)
- **Knowledge layer:** What the project has learned (self-healing, pruned for staleness)
- **Session layer:** What is happening right now (auto-expiring, hook-managed)
- **Hooks:** The glue that connects the layers, loading and saving at the right moments

Build these layers incrementally. Start with memory files and a SessionStart hook that loads vault context. Add PreCompact recovery when you start losing state to compaction. Add continuous learning when you want the system to get smarter over time.

---

*Previous: [05 -- Quality Gates & Verification](05-quality-gates-and-verification.md) | Next: [07 -- Putting It All Together](07-putting-it-all-together.md)*
