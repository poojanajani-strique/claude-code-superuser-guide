# Claude Code SuperUser Guide by Poojan Ajani

## Part 2: The Self-Healing Knowledge Vault

A flat `CLAUDE.md` file works for small projects. But as your codebase grows --- more services, more integrations, more edge cases --- that single file becomes a dumping ground. You scroll past 400 lines of context looking for the one gotcha you vaguely remember. Team members add conflicting notes. Sections go stale. Nobody deletes anything because nobody knows what is still relevant.

The solution is a **knowledge vault**: a structured, version-controlled, self-maintaining knowledge base that lives in your repository and persists across Claude Code sessions, team members, and context compactions.

This guide covers the vault architecture, the four knowledge types, the investigation journal protocol, and the self-healing mechanisms that keep the vault accurate over time.

---

## 1. Why a Knowledge Vault (Not Just CLAUDE.md)

`CLAUDE.md` is the entry point --- it tells Claude Code what the project is and where to look. But it has structural limitations:

- **It is a flat file.** As it grows past 200 lines, Claude spends tokens parsing irrelevant sections. There is no hierarchy, no linking, no conditional loading.
- **It does not age well.** A gotcha documented in January may be obsolete by March. Nobody remembers to delete it. Now Claude follows outdated advice.
- **It cannot capture process knowledge.** "We tried X and it failed because Y" does not belong in a config file. But it is the most valuable knowledge for future debugging sessions.
- **It does not scale across teams.** When five engineers add notes to the same flat file, you get duplicates, contradictions, and merge conflicts.

A vault solves all of these:

| Flat CLAUDE.md | Structured Vault |
|---|---|
| Single file, linear | Directory tree, linked files |
| Grows until unmanageable | Each file is small and focused |
| No expiry mechanism | Staleness detection and self-healing |
| Context always loaded | Loaded on demand via hooks and search |
| Hard to maintain | Maintenance is part of every task |

The vault is checked into git. It is version-controlled institutional knowledge. When someone fixes a bug, the investigation journal records what they tried. When someone makes an architecture decision, the ADR explains why. When someone discovers a sharp corner, the gotcha file warns the next person.

**The vault is not documentation for humans.** It is documentation *for Claude Code sessions* --- optimized for fast retrieval, actionable advice, and automatic maintenance.

---

## 2. Vault Directory Structure

```
vault/
├── investigations/        # Active and resolved debugging sessions
│   ├── resolved/          # Completed investigations (reference library)
│   └── _template.md       # Template for new investigations
├── gotchas/               # Known pitfalls and sharp corners
├── decisions/             # Architecture Decision Records (ADRs)
│   └── _template.md       # Template for new ADRs
├── workflows/             # Step-by-step processes for every task type
├── patterns/
│   └── learned/           # Auto-extracted patterns with confidence scores
├── architecture/          # System design documentation
├── changelog/             # Dated change logs
├── session-recovery/      # Auto-generated session state files (ephemeral)
├── context/               # Reference docs (DB schemas, env vars, service maps)
├── quality/               # Anti-patterns, test standards, quality gates
├── design/                # Design system, UX heuristics, component patterns
│   ├── system/            # Tokens, components, patterns, animations
│   ├── guidelines/        # Brand, accessibility, responsive, dark mode
│   └── ux/                # Heuristics, microcopy, flows, research
├── evals/                 # Evaluation audit reports
├── completed/             # Completed work entries
├── planning/              # PRDs and feature plans
├── scripts/               # Vault maintenance scripts
└── .index.json            # Fast lookup index (auto-rebuilt)
```

### Directory Purposes

| Directory | What goes here | Lifespan |
|---|---|---|
| `investigations/` | Debugging journals with every attempt logged | Open until resolved, then moved to `resolved/` |
| `gotchas/` | Short, specific warnings about non-obvious behavior | Deleted when the underlying issue is fixed |
| `decisions/` | ADRs explaining why approach X was chosen over Y | Permanent (superseded, never deleted) |
| `workflows/` | Step-by-step checklists for recurring task types | Updated as processes evolve |
| `patterns/learned/` | Patterns extracted from sessions with confidence scores | Pruned when confidence drops below threshold |
| `architecture/` | System design docs, component maps, data flow diagrams | Updated when architecture changes |
| `context/` | Reference material: DB schemas, env vars, service maps | Updated when infrastructure changes |
| `quality/` | Anti-pattern lists, test standards, quality gate checklists | Stable; updated when standards change |
| `design/` | Design tokens, component patterns, UX heuristics | Updated when design system evolves |
| `session-recovery/` | Ephemeral state files for resuming interrupted sessions | Auto-cleaned after 7 days |
| `evals/` | Adversarial evaluation audit reports | Permanent (historical record) |
| `completed/` | Log of completed features and changes | Append-only |
| `planning/` | PRDs and feature plans before implementation | Archived after completion |
| `scripts/` | Maintenance scripts (pruning, indexing, validation) | Stable |

### Bootstrapping a New Vault

Create the structure with a single command:

```bash
mkdir -p vault/{investigations/resolved,gotchas,decisions,workflows,patterns/learned,architecture,changelog,session-recovery,context,quality,design/{system,guidelines,ux},evals,completed,planning,scripts}
```

Then add templates:

```bash
touch vault/investigations/_template.md
touch vault/decisions/_template.md
touch vault/.index.json
echo '[]' > vault/.index.json
```

---

## 3. The Four Knowledge Types

The vault stores four distinct types of knowledge, each with its own lifecycle and maintenance rules.

### 3.1 Gotchas --- Known Pitfalls

Gotchas are short, specific, actionable warnings about non-obvious behavior. They answer: "What will bite me if I do not know about this?"

**Characteristics:**
- One file per gotcha
- Named descriptively: `alembic-schema-qualifier.md`, `oauth-localhost-redirect.md`
- Short enough to read in 10 seconds
- Include a "How to avoid" section
- **Deletable** --- when the underlying issue is fixed, the gotcha is noise

**Example:**

```markdown
# Alembic Migrations Need Schema Qualifier

When creating Alembic migrations for tables in a non-default schema,
you MUST specify `schema="myschema"` in the migration's `op.create_table()`.

Without it, the table is created in the `public` schema and the ORM
can't find it.

## How to avoid
Always check the generated migration and verify the schema parameter.

## Affected areas
- Database migrations
- Any new entity in a non-default schema

#gotcha #database #alembic
```

**When to create:** Immediately upon discovering non-obvious behavior. Do not wait until the end of the session.

**When to delete:** When the underlying issue is fixed (e.g., a linter rule now catches it, or the code was refactored to eliminate the pitfall).

---

### 3.2 Investigations --- Debugging Journals

Investigations are the most valuable knowledge type. They record not just what worked, but *what did not work and why*. This prevents future sessions from repeating dead-end approaches.

**Characteristics:**
- One file per investigation
- YAML frontmatter with status, date, and area tags
- Append-only during active debugging (never delete attempt entries)
- Moved to `resolved/` when the root cause is found and fixed

**Template:**

```markdown
---
date: 2026-03-15
status: open  # open | resolved | obsolete
area: auth, oauth
root_cause: TBD
---

# OAuth Token Refresh Race Condition

## Symptom
Intermittent 401 errors when multiple API calls fire simultaneously.

## Attempt 1: Add mutex lock
**Hypothesis:** Concurrent refresh calls are overwriting each other.
**What was tried:** Added asyncio.Lock around token refresh.
**Result:** FAILED --- deadlock when refresh itself makes an API call.
**Why it failed:** The lock was too coarse; it blocked the refresh's
own HTTP call.

## Attempt 2: Token versioning
**Hypothesis:** Use optimistic concurrency --- version stamp on tokens.
**What was tried:** Added version column, check-and-set on refresh.
**Result:** SUCCESS --- concurrent refreshes now detect stale tokens
and retry.

## Root Cause
The token refresh endpoint itself makes HTTP calls that need the
current token. A mutex lock creates a deadlock. Optimistic concurrency
avoids this.
```

**Why "FAILED" entries matter:** Attempt 1 above took 45 minutes to debug. Without the investigation file, the next engineer (or the next Claude session) would try the exact same mutex approach, spend the same 45 minutes, and hit the same deadlock. The investigation file saves that time permanently.

---

### 3.3 Decisions (ADRs) --- Architectural Choices

Architecture Decision Records capture *why* the team chose approach X over Y. They are critical for future sessions that encounter the same fork in the road.

**Characteristics:**
- Numbered sequentially (ADR-001, ADR-002, ...)
- YAML frontmatter with status tracking
- **Never deleted** --- only superseded by newer ADRs
- Status lifecycle: `proposed` -> `accepted` -> `superseded`

**Template:**

```markdown
---
number: 7
title: Auto-Parametrized Connector Tests
status: accepted  # proposed | accepted | superseded
date: 2026-03-10
supersedes: null
superseded_by: null
---

# ADR-007: Auto-Parametrized Connector Tests

## Context
We have 200+ connector tools across 3 platforms. Writing individual
contract tests for each would be unmaintainable.

## Decision
Use auto-discovery via decorators to parametrize tests. Every tool
decorated with @connector_tool automatically gets L0 (registration),
L1 (skill integrity), and L3 (error envelope) tests.

## Alternatives Considered

### Manual test per tool
- Pros: Maximum control, can test nuances
- Cons: 200+ test files, maintenance nightmare, easy to forget

### Snapshot testing
- Pros: Easy to write
- Cons: Brittle, does not test behavior, just shape

## Consequences
- Adding a new tool gets 3 layers of tests for free
- L2 (unit) tests still need to be written manually per tool
- Test count scales automatically with tool count
- Discovery mechanism must be kept in sync with decorator registry
```

---

### 3.4 Workflows --- Step-by-Step Processes

Workflows are checklists for recurring task types. They encode the team's process so that every session follows the same steps, in the same order, with the same quality gates.

A mature vault typically contains 20-30 workflows covering every common task type:

| Category | Workflows |
|---|---|
| **Core development** | Bug fix, new feature, feature improvement, refactor |
| **API and data** | New endpoint, database migration, API deprecation |
| **Connectors** | New connector tool, new platform, connector testing |
| **Testing** | E2E testing, eval pipeline, adversarial evaluation |
| **Quality** | Code review, security audit, performance investigation |
| **Operations** | Incident response, dependency update |
| **Specialized** | Prompt engineering, research spike, multi-agent orchestration |
| **Frontend** | Design review, frontend component, UX flows |
| **Maintenance** | Vault maintenance, vault pruning |

Each workflow is a markdown checklist that Claude follows step by step. The key insight is that **workflows reference other vault entries**: a bug fix workflow tells Claude to check `vault/investigations/` before starting, and to add to `vault/gotchas/` after finishing.

**Example workflow structure (abbreviated):**

```markdown
# Bug Fix Workflow

## 1. Understand
- [ ] Read the error message completely
- [ ] Check vault/gotchas/ for known pitfalls in this area
- [ ] Check vault/investigations/ for past debugging sessions

## 2. Reproduce
- [ ] Trace the code path from entry point to failure
- [ ] Identify root cause, not just symptom

## 3. Write Failing Test (RED)
- [ ] Write a test that reproduces the bug
- [ ] Run it --- confirm it fails for the right reason

## 4. Fix (GREEN)
- [ ] Minimal change to fix the bug
- [ ] Run test --- confirm it passes
- [ ] If fix attempt FAILS: document in vault/investigations/
- [ ] After 2 failed attempts: STOP and tell user to /clear

## 5. Verify
- [ ] Pass all quality gates
- [ ] Run linter

## 6. Document
- [ ] Add to vault/gotchas/ if non-obvious
- [ ] Run staleness check on related vault entries
```

---

## 4. The Investigation Journal Protocol

The investigation journal is the vault's most powerful feature. It turns debugging from a solo, ephemeral activity into a persistent, team-wide knowledge base.

### The Protocol

1. **Before starting any debugging**, read `vault/investigations/` for past approaches in the same area.
2. **On the first failed attempt**, create an investigation file immediately. Do not wait.
3. **Log every attempt** with four fields: hypothesis, what was tried, result, why it failed.
4. **On success**, update the status to `resolved` and fill in the root cause.
5. **After 2 failed attempts**, stop. The context is polluted.

### The "2 Failed Attempts = Stop" Rule

This is the most counterintuitive rule in the vault, and the most important.

After two failed approaches, Claude's context window contains two wrong hypotheses, two failed implementations, and accumulated confusion about the problem. The third attempt is statistically likely to be a variant of the first two --- not a fresh approach.

The correct action is:
1. Save the investigation file (it persists across `/clear`).
2. Tell the user: "Two approaches failed. Context may be polluted."
3. Suggest `/clear` and a restart with a better-scoped prompt.
4. The new session reads the investigation file, skips the dead ends, and starts fresh.

### Flow Diagram

```mermaid
graph TD
    Bug[Bug Reported] --> Read[Read vault/investigations/]
    Read --> |"Past approaches found"| Skip[Skip known dead ends]
    Read --> |"No history"| Attempt1[Attempt 1]
    Skip --> Attempt1
    Attempt1 --> |"Failed"| Log1[Log attempt in investigation file]
    Log1 --> Attempt2[Attempt 2]
    Attempt2 --> |"Failed"| Log2[Log attempt in investigation file]
    Log2 --> STOP[STOP: Context polluted]
    STOP --> Clear["/clear + restart with investigation file"]
    Attempt1 --> |"Success"| Resolve[Update status to resolved]
    Attempt2 --> |"Success"| Resolve
    Resolve --> Gotcha{Non-obvious?}
    Gotcha --> |"Yes"| AddGotcha[Add to vault/gotchas/]
    Gotcha --> |"No"| Done[Done]
    AddGotcha --> Done
```

### Why This Works

The investigation file is the bridge between sessions. Without it:
- Session 1 tries mutex lock, fails, tries versioning, succeeds. Knowledge dies with the session.
- Session 2 hits the same bug, tries mutex lock, fails, spends 45 minutes rediscovering the deadlock.

With the investigation file:
- Session 1 documents everything, including the failed mutex approach.
- Session 2 reads the file, skips mutex, goes straight to versioning. Saves 45 minutes.
- Session 3 (different bug, same area) reads the investigation and understands the concurrency model.

---

## 5. Staleness Detection and Self-Healing

A vault that is not maintained becomes a liability. Stale gotchas give wrong advice. Superseded ADRs lead to outdated architecture. Resolved investigations clutter search results.

The self-healing system uses four mechanisms to keep the vault accurate.

### 5.1 Hook-Driven Detection

**PostToolUse hook** --- fires after every file edit:
- Detects when code changes affect areas documented in the vault
- Flags related vault entries for review
- Marks `.index.json` as stale when vault files are modified

**Stop hook** --- fires when a session ends:
- Enforces changelog creation for significant changes
- Checks for open investigation files that need status updates
- Warns if vault entries in the changed area were not reviewed

**SessionStart hook** --- fires when a new session begins:
- Scans vault entries for age
- Flags entries older than 30 days as "review recommended"
- Flags entries older than 90 days as "likely stale"
- Reports flagged entries to Claude at the start of the session

### 5.2 Manual Staleness Protocol

After completing any task that changes the codebase, run through this checklist:

**Step 1: Check gotchas**
- Read the filenames in `vault/gotchas/`.
- For each one related to the area you just changed: is this still true?
- If the gotcha is now wrong, **delete the file**. Do not leave it.

**Step 2: Check decisions**
- Read the filenames in `vault/decisions/`.
- For each one related to the area you just changed: is this still in effect?
- If superseded, update the status to `superseded_by: ADR-NNN` and write the new ADR.

**Step 3: Check investigations**
- Read the filenames in `vault/investigations/`.
- For each open investigation: does your fix resolve it?
- If yes, update the status to `resolved` and fill in the root cause.

**Step 4: Delete or update stale entries**
- Do not leave lies in the vault. Wrong information is actively harmful.

### 5.3 The Self-Healing Cycle

```mermaid
graph LR
    Edit[Code Change] --> Hook[PostToolUse Hook]
    Hook --> Flag[Flag related vault entries]
    Flag --> Review[Claude reviews flagged entries]
    Review --> |"Still accurate"| Keep[Keep entry]
    Review --> |"Now wrong"| Update[Update or delete entry]
    Update --> Index[Rebuild .index.json]
    Keep --> Index

    NewSession[New Session Starts] --> Scan[SessionStart Hook scans ages]
    Scan --> |"> 30 days"| Recommend[Recommend review]
    Scan --> |"> 90 days"| Warn[Warn: likely stale]
    Recommend --> Review
    Warn --> Review

    TaskDone[Task Completed] --> Staleness[Manual staleness protocol]
    Staleness --> Review
```

### 5.4 Example: Self-Healing in Action

**Session 1:** Engineer discovers that async generators can deliver SSE events out of order.
1. Creates `vault/gotchas/sse-async-generator-ordering.md`.
2. Creates `vault/investigations/2026-03-sse-event-ordering.md` with the full debugging journal.
3. Fixes the bug with a queue-based approach.
4. Updates investigation status to `resolved`.

**Session 2:** Different engineer hits a similar SSE issue.
1. SessionStart hook flags the SSE gotcha (relevant to the reported area).
2. Claude reads the gotcha --- knows the root cause immediately.
3. Claude reads the investigation --- knows that timestamp sorting does not work.
4. Goes straight to the correct fix. Saves an hour.

**Session 3:** Team refactors SSE to use a completely different streaming approach.
1. PostToolUse hook flags `sse-async-generator-ordering.md` (SSE files changed).
2. Claude reviews: the async generator is gone entirely. The gotcha no longer applies.
3. Claude **deletes** the gotcha file.
4. Claude updates the investigation status to `obsolete` (the code it describes no longer exists).
5. Claude writes a new ADR explaining the new streaming architecture.

This is the self-healing cycle: knowledge is created, used, and eventually cleaned up as the codebase evolves.

---

## 6. The Vault Index

Searching the vault by reading every file is slow and wastes tokens. The `.index.json` file provides a fast lookup mechanism.

### Structure

```json
[
  {
    "file": "vault/gotchas/sse-async-generator-ordering.md",
    "directory": "gotchas",
    "keywords": ["sse", "async", "generator", "ordering", "events", "streaming"],
    "title": "SSE Async Generator Ordering",
    "lastModified": "2026-03-15T14:30:00Z"
  },
  {
    "file": "vault/investigations/2026-03-oauth-race-condition.md",
    "directory": "investigations",
    "keywords": ["oauth", "token", "refresh", "race condition", "401", "auth"],
    "title": "OAuth Token Refresh Race Condition",
    "status": "resolved",
    "lastModified": "2026-03-15T16:45:00Z"
  },
  {
    "file": "vault/decisions/007-auto-parametrized-tests.md",
    "directory": "decisions",
    "keywords": ["testing", "connector", "parametrize", "auto-discovery", "contract"],
    "title": "ADR-007: Auto-Parametrized Connector Tests",
    "status": "accepted",
    "lastModified": "2026-03-10T09:00:00Z"
  }
]
```

### How It Is Used

1. **UserPromptSubmit hook** --- when the user submits a prompt, the hook extracts keywords and searches `.index.json` for relevant vault entries. Matching files are injected into the context before Claude processes the prompt.
2. **PreToolUse hook** --- before Claude reads or edits a file, the hook checks if any vault entries are tagged with the same area. If so, they are flagged for Claude to review.
3. **PostToolUse hook** --- after Claude edits a vault file, the hook marks `.index.json` as stale.

### Rebuilding the Index

The index is rebuilt when flagged stale, either by a hook or manually:

```bash
# Example rebuild script (vault/scripts/rebuild-index.sh)
#!/bin/bash

INDEX_FILE="vault/.index.json"

echo "[" > "$INDEX_FILE"
first=true

find vault -name "*.md" -not -name "_template.md" -not -path "*/node_modules/*" | while read -r file; do
  title=$(head -5 "$file" | grep "^# " | head -1 | sed 's/^# //')
  keywords=$(grep -i "^#[a-z]" "$file" | tr ' ' '\n' | sed 's/^#//' | sort -u | paste -sd',' -)
  modified=$(stat -f '%Sm' -t '%Y-%m-%dT%H:%M:%SZ' "$file" 2>/dev/null || stat -c '%y' "$file" 2>/dev/null)
  dir=$(echo "$file" | cut -d'/' -f2)

  if [ "$first" = true ]; then
    first=false
  else
    echo "," >> "$INDEX_FILE"
  fi

  cat >> "$INDEX_FILE" <<ENTRY
  {
    "file": "$file",
    "directory": "$dir",
    "title": "$title",
    "lastModified": "$modified"
  }
ENTRY
done

echo "]" >> "$INDEX_FILE"
```

The index trades storage (a few KB) for speed (sub-second keyword lookup vs. reading dozens of files).

---

## 7. Integrating the Vault with CLAUDE.md

The vault does not replace `CLAUDE.md` --- it extends it. Your `CLAUDE.md` becomes a thin routing layer:

```markdown
# Project Name

Brief description of the project.

## Quality Standards (auto-loaded)
@vault/quality/anti-patterns.md
@vault/quality/test-standards.md
@vault/quality/gates.md

## Workflows --- Read Before Starting Work

| Task | Read first |
|------|-----------|
| Bug fix | @vault/workflows/bug-fix.md |
| New feature | @vault/workflows/new-feature.md |
| Refactor | @vault/workflows/refactor.md |

## Before Starting in Unfamiliar Area
- Check vault/investigations/ for past failed approaches
- Check vault/gotchas/ for known pitfalls
- Check vault/decisions/ for architectural context

## Critical Rules
- (project-specific rules here)
```

The `@vault/...` references tell Claude to load those files when the corresponding task type is triggered. The vault itself contains the deep knowledge; `CLAUDE.md` just points to it.

---

## 8. Setting Up a Vault From Scratch

### Step 1: Create the Directory Structure

```bash
mkdir -p vault/{investigations/resolved,gotchas,decisions,workflows,patterns/learned,architecture,changelog,session-recovery,context,quality,design/{system,guidelines,ux},evals,completed,planning,scripts}
echo '[]' > vault/.index.json
```

### Step 2: Add Templates

**Investigation template** (`vault/investigations/_template.md`):

```markdown
---
date: YYYY-MM-DD
status: open
area: comma, separated, tags
root_cause: TBD
---

# Title: Brief Description of the Problem

## Symptom
What is happening? What error messages are you seeing?

## Attempt 1: Description
**Hypothesis:**
**What was tried:**
**Result:** SUCCESS | FAILED
**Why it failed:** (if applicable)

## Root Cause
(Fill in when resolved)
```

**ADR template** (`vault/decisions/_template.md`):

```markdown
---
number: NNN
title: Decision Title
status: proposed
date: YYYY-MM-DD
supersedes: null
superseded_by: null
---

# ADR-NNN: Decision Title

## Context
What is the problem or situation that requires a decision?

## Decision
What was decided and why?

## Alternatives Considered
### Alternative A
- Pros:
- Cons:

### Alternative B
- Pros:
- Cons:

## Consequences
What are the implications of this decision?
```

### Step 3: Add Quality Files

Create these three files as your quality foundation:

- `vault/quality/anti-patterns.md` --- list of patterns to avoid (testing anti-patterns, code anti-patterns)
- `vault/quality/test-standards.md` --- what constitutes a real test, mocking guidelines, naming conventions
- `vault/quality/gates.md` --- checklist of gates that must pass before declaring work complete

### Step 4: Write Your First Workflows

Start with the three workflows you will use most:
1. Bug fix workflow
2. New feature workflow
3. Code review workflow

Each should reference the vault directories (check gotchas, check investigations, update decisions).

### Step 5: Reference From CLAUDE.md

Add vault references to your `CLAUDE.md` as shown in section 7.

### Step 6: Add to .gitignore (Selective)

Most vault files should be committed. The exceptions:

```gitignore
# Ephemeral session state
vault/session-recovery/

# Index is auto-rebuilt
vault/.index.json
```

---

## 9. Key Principles

These seven principles govern how the vault operates. Violating any of them degrades the vault's value over time.

### 1. Wrong information is worse than no information

A stale gotcha that says "always use mutex locks for concurrency" when the codebase has moved to optimistic concurrency will actively cause bugs. **Delete aggressively.** An empty vault is better than a misleading one.

### 2. Write immediately, not at the end

If a fix attempt fails, document it NOW --- not after three more attempts. The investigation file captures your freshest understanding of why the approach failed. Waiting until the end means you have already forgotten the nuances.

### 3. Investigation files are append-only during debugging

Never delete attempt entries from an active investigation. Even failed attempts are valuable --- they tell future sessions what NOT to try. Once the investigation is resolved, the complete journal moves to `resolved/` as a reference.

### 4. Gotcha files CAN be deleted

Unlike investigations and ADRs, gotchas are ephemeral. When the underlying issue is fixed --- whether by a code change, a linter rule, or a framework upgrade --- the gotcha becomes noise. Delete it.

### 5. ADRs are never deleted, only superseded

Architectural decisions form a historical record. Even superseded decisions are valuable: they explain why the old approach was chosen, what changed, and why the new approach is better. Update the status to `superseded_by: ADR-NNN` and write the new ADR.

### 6. Every task ends with a staleness check

This is the habit that makes the vault self-healing. After completing any task:
- Scan gotchas related to the area you changed.
- Scan decisions related to the area you changed.
- Scan open investigations that might now be resolved.
- Delete or update anything that is now wrong.

### 7. The vault is for Claude, not for humans

Write vault entries in the style that Claude Code processes most efficiently: clear headers, bullet points, specific file paths, concrete examples. Skip prose. Skip context that Claude can infer. Optimize for fast retrieval and actionable advice.

---

## Summary

| Component | Purpose | Lifecycle |
|---|---|---|
| **Gotchas** | Warn about sharp corners | Created on discovery, deleted when fixed |
| **Investigations** | Record debugging attempts | Created on first failure, resolved or obsoleted |
| **Decisions (ADRs)** | Explain architectural choices | Created on decision, superseded (never deleted) |
| **Workflows** | Standardize recurring processes | Created once, updated as processes evolve |
| **Quality gates** | Enforce standards before completion | Stable, updated when standards change |
| **Index** | Enable fast keyword lookup | Auto-rebuilt when flagged stale |
| **Staleness hooks** | Keep everything accurate | Run automatically via hook system |

The vault transforms Claude Code from a stateless assistant into a system with institutional memory. Each session builds on the last. Failed approaches are never repeated. Architectural decisions are never forgotten. Sharp corners are always flagged.

The cost is discipline: every task must end with a staleness check, every failure must be documented immediately, and every stale entry must be deleted without hesitation.

The payoff is compounding: the hundredth session is dramatically more effective than the first, because it has ninety-nine sessions of accumulated knowledge to draw from.

---

*Previous: [01 --- The Hook System](01-hooks-lifecycle.md) | Next: [03 --- Agent Architecture](03-agents-and-orchestration.md)*
