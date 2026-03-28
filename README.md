# Claude Code SuperUser Guide

### By Poojan Ajani

A complete operating system for Claude Code — built over 10+ months of daily use on a production monorepo with 200+ AI connector tools.

This isn't a tips-and-tricks article. It's a battle-tested system with **12 hooks**, **17 agents**, **23 skills**, **44 commands**, **28 workflows**, **7 quality gates**, a **self-healing knowledge vault**, and **adversarial evaluation protocols** — all working together.

---

## The Philosophy

| Principle | What It Means |
|-----------|--------------|
| **Enforcement over advice** | Stop hooks that *block* session exit until standards are met. Rules that aren't enforced aren't rules. |
| **Self-healing over static docs** | PostToolUse hooks detect when code changes invalidate vault knowledge. The system fixes itself. |
| **Proactive prevention over reactive fixing** | PreToolUse hooks inject known pitfalls *before* you edit a file, not after you've broken something. |

---

## System Architecture

```mermaid
graph TB
    subgraph "Session Lifecycle"
        SS[SessionStart] --> |"Load vault + sync config"| Work[Working Session]
        Work --> |"User prompt"| UPS[UserPromptSubmit]
        UPS --> |"Auto-search vault"| Work
        Work --> |"Before edit"| Pre[PreToolUse]
        Pre --> |"Inject gotchas"| Edit[File Edit]
        Edit --> Post[PostToolUse]
        Post --> |"Track + detect staleness"| Work
        Work --> |"Context limit"| PC[PreCompact]
        PC --> |"Save recovery state"| Work
        Work --> Stop[Stop]
    end

    subgraph "Knowledge Vault"
        G[Gotchas]
        I[Investigations]
        D[Decisions]
        W[Workflows]
        P[Learned Patterns]
    end

    subgraph "Quality Gates"
        G1[Tests] --> G2[Anti-Patterns] --> G3[Correctness] --> G4[Architecture] --> G5[Completeness] --> G6[Self-Review] --> G7[Vault Maintained]
    end

    SS -.-> G & I
    UPS -.-> G & I
    Pre -.-> G
    Stop -.-> |"Enforces"| G7

    style Stop fill:#ff6b6b,color:#fff
    style G7 fill:#ff6b6b,color:#fff
```

---

## What's Inside

| # | Document | What You'll Learn |
|---|----------|------------------|
| 0 | [**Overview**](00-overview.md) | System architecture, philosophy, how all pieces connect |
| 1 | [**The Hook System**](01-hooks-lifecycle.md) | All 12 hooks across 6 lifecycle events, copy-paste configs, the blocking stop hook pattern |
| 2 | [**The Self-Healing Knowledge Vault**](02-vault-knowledge-system.md) | Vault structure, investigation journals, staleness detection, the "2 failed attempts = stop" rule |
| 3 | [**Agent Architecture & Orchestration**](03-agents-and-orchestration.md) | 17 agents, model selection (Haiku/Sonnet/Opus), 4 orchestration patterns, the sub-agent context fix |
| 4 | [**Skills, Commands & Workflows**](04-skills-commands-workflows.md) | 23 skills, 44 commands, 28 workflows — full catalog with when-to-use guidance |
| 5 | [**Quality Gates & Verification**](05-quality-gates-and-verification.md) | 7 sequential gates, 10 anti-patterns, adversarial eval protocol, eval pipeline |
| 6 | [**Memory & Context Engineering**](06-memory-and-context-engineering.md) | 4 memory types, session persistence across compaction, continuous learning with confidence scoring |
| 7 | [**Putting It All Together**](07-putting-it-all-together.md) | Step-by-step setup, minimum viable config, day-in-the-life walkthrough, troubleshooting |

---

## Quick Start

Want the full system? Start with [Part 7](07-putting-it-all-together.md) — it has a step-by-step installation guide.

Want the minimum viable setup? You need 3 things:

1. **A vault** — `mkdir -p vault/{investigations,gotchas,decisions,workflows,changelog}`
2. **3 hooks** — SessionStart (load vault), PreToolUse (inject gotchas), Stop (enforce maintenance)
3. **1 agent** — code-reviewer

That gets you 80% of the value. Add the rest incrementally over 4 weeks.

---

## The Numbers

| Component | Count | Purpose |
|-----------|-------|---------|
| Hooks | 12 | Automate context, enforce standards, capture knowledge |
| Agents | 17 | Specialized sub-agents with model-specific assignments |
| Skills | 23 | Deep reference material loaded by semantic match |
| Commands | 44 | Action-oriented slash commands (user + project level) |
| Workflows | 28 | Step-by-step checklists for every task type |
| Quality Gates | 7 | Sequential verification before work is declared complete |
| Anti-Patterns | 10 | Explicit patterns to avoid (with good/bad examples) |
| Memory Types | 4 | Behavioral preferences that persist across sessions |

---

## Who This Is For

- **Intermediate Claude Code users** — you have the basics working and want to level up
- **Teams** — you want consistent, enforced quality across developers
- **Power users** — you're frustrated by context rot, repeated mistakes, and sessions that forget

## Prerequisites

- Claude Code CLI installed and working
- Basic familiarity with `CLAUDE.md`, `.claude/` directory, and slash commands
- A project you use Claude Code on regularly (the system compounds over time)

---

## Contributing

Found an issue or have a pattern to share? Open an issue or PR.

## License

MIT

---

*Built with Claude Code. Enforced by Claude Code.*
