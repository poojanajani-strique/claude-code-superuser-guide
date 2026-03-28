# Claude Code SuperUser Guide by Poojan Ajani

## The System at a Glance

---

### What This Is

This is not a tips-and-tricks article. This is a complete operating system for Claude Code — built over 10+ months of daily use on a production monorepo with 200+ AI connector tools, a Next.js frontend, a FastAPI backend, and an Obsidian knowledge vault.

The system includes:

- **12 hooks** across all 6 lifecycle events (SessionStart, UserPromptSubmit, PreCompact, PreToolUse, PostToolUse, Stop)
- **17 specialized agents** with deliberate model assignments (Haiku/Sonnet/Opus)
- **23 skills** and **44 commands** organized by domain
- **28 documented workflows** for every type of task
- **7 quality gates** that must pass before work is declared complete
- **A self-healing knowledge vault** that detects when its own entries become stale
- **Adversarial evaluation protocols** with convergence guarantees
- **Continuous learning** with confidence-scored pattern extraction

### Philosophy

Three principles separate this system from basic Claude Code setups:

**1. Enforcement over advice.** Most guides tell you to "remember to run tests." This system has a Stop hook that literally blocks session exit until vault maintenance is complete. Rules that aren't enforced aren't rules — they're suggestions.

**2. Self-healing over static docs.** Documentation rots. This system detects when code changes invalidate existing knowledge and flags it immediately. PostToolUse hooks check whether your edit just made a gotcha entry obsolete. The vault heals itself.

**3. Proactive prevention over reactive fixing.** Before you edit a file that has a known pitfall, a PreToolUse hook injects the relevant gotcha into your context. You learn about the landmine before you step on it, not after.

---

### System Architecture

```mermaid
graph TB
    subgraph "Session Lifecycle"
        SS[SessionStart] --> |"Load vault context<br/>Sync config"| Work
        Work[Working Session] --> |"User submits prompt"| UPS[UserPromptSubmit]
        UPS --> |"Auto-search vault"| Work
        Work --> |"Before file edit"| PTU_Pre[PreToolUse]
        PTU_Pre --> |"Inject gotchas"| Edit[File Edit]
        Edit --> PTU_Post[PostToolUse]
        PTU_Post --> |"Track files<br/>Detect staleness<br/>Flag tests"| Work
        Work --> |"Context limit"| PC[PreCompact]
        PC --> |"Save recovery state"| Work
        Work --> Stop[Stop]
    end

    subgraph "Knowledge Vault"
        V_G[Gotchas]
        V_I[Investigations]
        V_D[Decisions / ADRs]
        V_W[Workflows]
        V_P[Patterns / Learned]
        V_C[Changelog]
    end

    subgraph "Agents"
        A_Rev[Code Reviewer]
        A_Sec[Security Reviewer]
        A_TDD[TDD Guide]
        A_Arch[Architect]
        A_Des[Design Reviewer]
        A_DB[Database Reviewer]
        A_More[+ 11 more...]
    end

    subgraph "Quality Gates"
        G1[Tests Pass]
        G2[No Anti-Patterns]
        G3[Correct Not Safe]
        G4[Architecture Aligned]
        G5[Complete]
        G6[Self-Review]
        G7[Vault Maintained]
    end

    SS --> V_G
    SS --> V_I
    UPS --> V_G
    UPS --> V_I
    PTU_Pre --> V_G
    PTU_Post --> V_I
    Stop --> |"Enforce vault<br/>maintenance"| V_C
    Stop --> |"Extract patterns"| V_P
    Stop --> |"Adversarial<br/>test eval"| G1

    Work --> A_Rev
    Work --> A_TDD
    Work --> A_Arch
    Work --> A_Sec
    Work --> A_Des
    Work --> A_DB

    style Stop fill:#ff6b6b,color:#fff
    style V_G fill:#ffd93d,color:#333
    style V_I fill:#6bcb77,color:#333
    style G1 fill:#4d96ff,color:#fff
```

### Hook Lifecycle Flow

Every session follows this lifecycle. Hooks fire automatically — you don't invoke them.

```mermaid
sequenceDiagram
    participant U as User
    participant CC as Claude Code
    participant H as Hooks
    participant V as Vault

    Note over CC: Session begins
    H->>V: SessionStart: Load investigations, gotchas, patterns
    H->>CC: Inject vault context into session

    U->>CC: Submits a prompt
    H->>V: UserPromptSubmit: Search vault for relevant context
    H->>CC: Inject matching gotchas/investigations

    CC->>CC: About to edit a file
    H->>V: PreToolUse: Look up gotchas for this file path
    H->>CC: Inject warnings before edit

    CC->>CC: File edited
    H->>H: PostToolUse: Track file, detect staleness
    H->>CC: Warn if vault entries may be outdated
    H->>CC: Flag test files for adversarial review

    Note over CC: Context getting large
    H->>V: PreCompact: Save working state to recovery file
    Note over CC: Compaction happens, context cleared

    Note over CC: Session ending
    H->>V: Stop: Create session summary
    H->>V: Stop: Enforce changelog exists (BLOCKS if missing)
    H->>CC: Stop: Prompt adversarial test evaluation
    H->>V: Stop: Extract learned patterns
```

---

### How the Pieces Connect

| Layer | What It Does | Components |
|-------|-------------|------------|
| **Lifecycle Hooks** | Automate context loading, enforcement, and knowledge capture | 12 hooks across 6 events |
| **Knowledge Vault** | Store and retrieve institutional knowledge that persists across sessions | Gotchas, investigations, decisions, workflows, patterns |
| **Agents** | Delegate specialized tasks to purpose-built sub-agents | 17 agents with model-specific assignments |
| **Skills & Commands** | Provide reusable capabilities and slash-command shortcuts | 23 skills, 44 commands |
| **Workflows** | Document step-by-step processes for every type of task | 28 workflows |
| **Quality Gates** | Enforce standards before work is declared complete | 7 sequential gates |
| **Memory** | Persist behavioral preferences and user context across sessions | 4 memory types with indexed storage |

---

### Guide Contents

| Document | What You'll Learn |
|----------|------------------|
| [01 — The Hook System](01-hooks-lifecycle.md) | All 12 hooks, lifecycle events, blocking enforcement, copy-paste configs |
| [02 — The Self-Healing Knowledge Vault](02-vault-knowledge-system.md) | Vault structure, investigation journals, staleness detection, self-healing |
| [03 — Agent Architecture](03-agents-and-orchestration.md) | 17 agents, model selection, orchestration patterns, sub-agent context fix |
| [04 — Skills, Commands & Workflows](04-skills-commands-workflows.md) | Full catalog, when to use what, how to create your own |
| [05 — Quality Gates & Verification](05-quality-gates-and-verification.md) | 7 gates, 10 anti-patterns, adversarial evals, eval pipeline |
| [06 — Memory & Context Engineering](06-memory-and-context-engineering.md) | Memory types, session persistence, continuous learning, context hierarchy |
| [07 — Putting It All Together](07-putting-it-all-together.md) | Step-by-step setup, minimum viable config, day-in-the-life walkthrough |

---

### Who This Is For

- **Intermediate Claude Code users** who have the basics working and want to go deeper
- **Teams** who want consistent, enforced quality standards across developers
- **Power users** who are frustrated by context rot, repeated mistakes, and sessions that "forget"

### Prerequisites

- Claude Code CLI installed and working
- Basic familiarity with `CLAUDE.md`, `.claude/` directory, and slash commands
- A project you use Claude Code on regularly (the system compounds over time)

---

*Next: [01 — The Hook System](01-hooks-lifecycle.md)*
