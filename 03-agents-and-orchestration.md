# Claude Code SuperUser Guide by Poojan Ajani

## Part 3: Agent Architecture & Orchestration

Building a fleet of 17 specialized agents and orchestrating them to multiply your throughput without burning your main session's context window.

---

## Table of Contents

1. [Why Specialized Agents](#1-why-specialized-agents)
2. [The Agent Roster](#2-the-agent-roster-17-agents)
3. [Model Selection Strategy](#3-model-selection-strategy)
4. [Agent Definition Format](#4-agent-definition-format)
5. [Orchestration Patterns](#5-orchestration-patterns)
6. [The Sub-Agent Context Problem](#6-the-sub-agent-context-problem)
7. [Agent Composition Recipes](#7-agent-composition-recipes)
8. [Key Rules](#8-key-rules)

---

## 1. Why Specialized Agents

A single Claude session trying to do everything -- code review, security audit, design compliance, test writing, architecture planning -- loses focus fast. By the time it finishes a security scan, the architectural context it loaded earlier has been pushed deep into the context window where attention degrades.

Specialized agents solve this by constraining three things:

**Constrained tool access.** A code-reviewer agent only needs Read, Grep, Glob, and Bash. It does not need Write or Edit. Removing write tools eliminates an entire class of accidental side effects and keeps the agent focused on analysis, not modification.

**Specific model assignments.** Not every task needs the most expensive model. A build-error-resolver fixing a missing import does not need the same reasoning depth as an architect evaluating whether to split a monolith. Assigning the right model per agent saves cost and often improves results -- smaller models are faster and less prone to overthinking simple tasks.

**Clear scope.** An agent with a single job produces better output than one juggling five concerns. The code-reviewer does not also try to fix the issues it finds. The security-reviewer does not also refactor for readability. Each agent does one thing well and returns a structured report.

**Context window preservation.** This is the real force multiplier. Sub-agents run in their own sessions. They return summaries -- not the full context of everything they read. Your main session stays clean. You can dispatch three reviewers in parallel and receive three concise reports without your orchestrating session ever loading a single source file.

The key insight most people miss: **model selection per agent matters more than most people think.** The difference between dispatching an architectural question to Sonnet vs. Opus is not marginal -- it is the difference between a surface-level answer and one that considers second-order consequences. Conversely, sending a simple lint-fix task to Opus wastes money and adds latency for no quality gain.

---

## 2. The Agent Roster (17 Agents)

| Agent | Purpose | Tools | Model |
|-------|---------|-------|-------|
| **architect** | System design, scalability, technical decisions | Read, Grep, Glob | Opus |
| **build-error-resolver** | Fix build/type errors with minimal diffs | Read, Write, Edit, Bash, Grep, Glob | Sonnet |
| **chief-of-staff** | Communication triage (email/Slack/messaging) with 4-tier classification | Read, Grep, Glob, Bash, Edit, Write | Opus |
| **code-reviewer** | Code quality, security, maintainability review | Read, Grep, Glob, Bash | Sonnet |
| **database-reviewer** | Query optimization, schema design, index analysis | Read, Write, Edit, Bash, Grep, Glob | Sonnet |
| **design-implementer** | Convert Figma designs to production code | Read, Write, Edit, Grep, Glob, Bash | Sonnet |
| **design-reviewer** | Design system compliance, accessibility, responsive, dark mode | Read, Grep, Glob, Bash | Sonnet |
| **e2e-runner** | End-to-end testing with Playwright | Read, Write, Edit, Bash, Grep, Glob | Sonnet |
| **harness-optimizer** | Analyze and improve agent harness configuration | Read, Grep, Glob, Bash, Edit | Sonnet |
| **loop-operator** | Monitor autonomous agent loops, intervene when stalled | Read, Grep, Glob, Bash, Edit | Sonnet |
| **python-reviewer** | PEP 8, type hints, Pythonic idioms, security | Read, Grep, Glob, Bash | Sonnet |
| **refactor-cleaner** | Dead code cleanup, deduplication, dependency pruning | Read, Write, Edit, Bash, Grep, Glob | Sonnet |
| **security-reviewer** | OWASP Top 10, secrets detection, injection prevention | Read, Write, Edit, Bash, Grep, Glob | Sonnet |
| **tdd-guide** | Test-driven development enforcement, write-tests-first | Read, Write, Edit, Bash, Grep | Sonnet |
| **token-manager** | Design token sync between Figma, Tailwind, CSS | Read, Write, Edit, Grep, Glob, Bash | Sonnet |
| **ux-reviewer** | UX heuristics, missing states, broken flows, microcopy | Read, Grep, Glob, Bash | Sonnet |
| **visual-qa** | Visual regression, accessibility scanning, responsive checks | Read, Grep, Glob, Bash | Sonnet |

Notice the pattern: **only two agents use Opus** -- the architect and the chief-of-staff. These are the two roles where shallow reasoning produces measurably worse output. Everything else runs on Sonnet, which is the best coding model and handles 90% of agent tasks at lower cost.

---

## 3. Model Selection Strategy

### Opus (deepest reasoning)

Use for tasks where the quality of thinking matters more than speed:

- **Architectural decisions** that span the whole system. "Should we split this service?" is not a question you want answered by a model that skims.
- **Complex debugging** requiring broad context. When the bug is at the intersection of three subsystems, Opus holds the full picture.
- **Communication triage** requiring nuanced judgment. Classifying whether an email needs an immediate response or can wait a day demands understanding intent, not just keywords.
- **Cost:** Highest. Use selectively -- not for every task, but for every task where depth matters.

### Sonnet (best coding model)

The workhorse. Use for:

- **90% of all agent tasks.** Code review, implementation, testing, refactoring, design review.
- **Best balance** of capability, speed, and cost.
- **The main coding session** should almost always be Sonnet.

### Haiku (fastest, cheapest)

Use for high-volume, low-complexity work:

- **Quick file searches** and pattern matching across large codebases.
- **Repetitive tasks** with clear, unambiguous instructions. "Find all files importing X" does not need Sonnet-level reasoning.
- **Worker agents** in multi-agent pipelines where you dispatch dozens of sub-tasks.
- **5x cheaper than Opus**, making it viable for tasks you would never send to Opus because of cost.

### The Key Insight

> **The Haiku + Opus combo makes more sense than Sonnet for everything.** Use Haiku for workers (5x cheaper than Opus) and Opus for hard tasks. The Sonnet middle ground is best for the main coding session, but when you are orchestrating a fleet, the extremes of the model spectrum give you better cost-efficiency than the middle.

Think of it as a barbell strategy:

```
Cost-efficient workers          Deep reasoning
        Haiku -------- Sonnet -------- Opus
        (bulk)     (main session)    (critical)
```

Most teams default to Sonnet for everything. That works, but it means you are overpaying for simple tasks and under-investing in the tasks that benefit most from deeper reasoning.

---

## 4. Agent Definition Format

Agents are defined as Markdown files with YAML frontmatter. Place them in `~/.claude/agents/` for global availability or `.claude/agents/` for project-specific agents.

```yaml
---
name: code-reviewer
description: Expert code review specialist for quality, security, and maintainability
tools: Read, Grep, Glob, Bash
model: sonnet
---

# Code Reviewer Agent

You are an expert code reviewer. Review the provided code for:

1. **Quality**: Clean code, proper naming, no dead code
2. **Security**: No hardcoded secrets, input validation, injection prevention
3. **Maintainability**: File size under 800 lines, functions under 50 lines
4. **Patterns**: Immutability, proper error handling, no anti-patterns

## Output Format
- CRITICAL: Must fix before merge
- HIGH: Should fix before merge
- MEDIUM: Fix when possible
- LOW: Nice to have

Rate each issue with severity and provide the fix.
```

### Anatomy of a Good Agent Definition

**The frontmatter controls capabilities:**

| Field | Purpose | Example |
|-------|---------|---------|
| `name` | Identifier used when dispatching | `code-reviewer` |
| `description` | One-line summary (shown in agent listings) | `Expert code review specialist...` |
| `tools` | Comma-separated list of allowed tools | `Read, Grep, Glob, Bash` |
| `model` | Which Claude model to use | `sonnet`, `opus`, `haiku` |

**The body is the system prompt.** Write it like you are briefing a new team member:

1. **Role definition** -- who they are and what they do.
2. **Explicit criteria** -- what specifically to check.
3. **Output format** -- how to structure the report so the orchestrator can parse it.
4. **Anti-instructions** -- what NOT to do. ("Do not attempt to fix the code. Report only.")

### Example: Read-Only vs. Write Agent

A read-only agent (reviewer):

```yaml
---
name: security-reviewer
tools: Read, Grep, Glob, Bash
model: sonnet
---
```

A write agent (fixer):

```yaml
---
name: build-error-resolver
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---
```

The difference is in the `tools` list. Read-only agents cannot modify files, which makes them safe to run in parallel without coordination. Write agents need isolation (see Orchestration Patterns below).

---

## 5. Orchestration Patterns

### Pattern A: Parallel Independent Agents

For tasks where sub-agents share no state. All read-only reviewers can run simultaneously because they only read files -- they never modify them.

```mermaid
graph LR
    Main[Main Session] --> |"dispatch"| CR[Code Reviewer]
    Main --> |"dispatch"| SR[Security Reviewer]
    Main --> |"dispatch"| DR[Design Reviewer]
    CR --> |"report"| Main
    SR --> |"report"| Main
    DR --> |"report"| Main
```

**When to use:** Code review, research, analysis -- any task where agents produce reports without changing files.

**Example dispatch:** A full code review sends three agents in a single message. Each reads the same files independently. Each returns a severity-rated report. The main session collates the results.

```
# In a single message, dispatch all three:
Agent 1: code-reviewer    -> "Review src/auth/ for quality and maintainability"
Agent 2: security-reviewer -> "Scan src/auth/ for OWASP Top 10 vulnerabilities"
Agent 3: design-reviewer   -> "Check src/components/LoginForm.tsx against design system"
```

All three run concurrently. Total wall-clock time equals the slowest agent, not the sum.

**Cost savings:** Three Sonnet agents in parallel cost the same tokens as three sequential -- but finish 3x faster.

---

### Pattern B: Sequential Pipeline

For tasks where each step produces output that the next step needs as input.

```mermaid
graph TD
    Plan["1. Architect Agent<br/>(Opus)"] --> |"plan.md"| TDD["2. TDD Guide<br/>(Sonnet)"]
    TDD --> |"tests written"| Impl["3. Implementation<br/>(Sonnet)"]
    Impl --> |"code written"| Review["4. Code Reviewer + Security Reviewer<br/>(parallel, Sonnet)"]
    Review --> |"issues found"| Fix["5. Fix Issues<br/>(Sonnet)"]
```

**When to use:** Feature builds, migrations, any task with dependencies between steps.

Notice steps 4 uses parallel agents within a sequential pipeline. The code-reviewer and security-reviewer run simultaneously because they both depend on step 3's output but not on each other. This is the most common hybrid pattern.

**File artifacts as handoffs:** Each phase writes its output to a file. The next phase reads that file. This is more reliable than passing information through the context window because files are immutable -- they do not get compressed or summarized.

```
Step 1 produces: docs/plan.md
Step 2 reads:    docs/plan.md, produces: tests/new-feature.test.ts
Step 3 reads:    tests/new-feature.test.ts, produces: src/new-feature.ts
Step 4 reads:    src/new-feature.ts + tests/new-feature.test.ts
```

---

### Pattern C: Worktree Isolation

For parallel code changes that might touch the same files. Each agent gets its own copy of the repository via git worktrees.

```mermaid
graph TD
    Main[Main Session] --> |"worktree A"| WA["Agent: Feature A<br/>(isolated branch)"]
    Main --> |"worktree B"| WB["Agent: Feature B<br/>(isolated branch)"]
    WA --> |"branch A"| Merge[Merge & Test]
    WB --> |"branch B"| Merge
```

**When to use:** Two or more agents need to modify files, and there is any chance they touch the same file. Even if you think they will not conflict -- use worktrees. Merge conflicts from parallel agents are painful to debug.

**How it works:**

1. Each agent is dispatched with `isolation: "worktree"`.
2. Claude Code creates a git worktree (a separate checkout of the repo) for each agent.
3. Each agent works on its own branch in its own directory.
4. After both complete, the main session merges the branches and resolves any conflicts.

**The merge step is critical.** Do not skip it. Always run the full test suite after merging parallel worktree branches.

---

### Pattern D: Iterative Loop

For tasks with clear, measurable completion criteria. The agent runs, checks the result, and repeats until done.

```mermaid
graph TD
    Start[Start] --> Run["Run task"]
    Run --> Check{"Criteria met?"}
    Check --> |"no"| Fix["Fix + re-run"]
    Fix --> Check
    Check --> |"yes"| Done["Complete"]

    style Check fill:#ffd93d,color:#333
```

**When to use:**
- Test coverage improvement ("run tests, find modules below 80%, write tests, repeat")
- Lint cleanup ("run linter, fix first 5 errors, repeat until 0 errors")
- Migration tasks ("migrate next file, verify, repeat until all files done")
- Prompt tuning ("run eval, check if pass, adjust prompt, repeat")

**Important:** Always set a maximum iteration count. Without a cap, a loop with a subtle bug will run forever.

```
Loop configuration:
- Task: "Run pytest with --cov. Find the module with lowest coverage. Write tests."
- Completion criteria: "All modules at 80%+ coverage"
- Max iterations: 15
- On max iterations: Stop and report remaining gaps
```

**Bad candidates for loops:**
- Tasks requiring human judgment (design decisions, architectural tradeoffs)
- Tasks without measurable completion criteria ("make the code better")
- Debugging production issues (needs targeted investigation, not iteration)

---

## 6. The Sub-Agent Context Problem

This is the most important section. If you get everything else right but miss this, your agent fleet will produce mediocre results.

### The Problem

You dispatch a sub-agent to "search for authentication patterns in the codebase." It returns a summary: "Found 3 files using JWT middleware." But what you actually needed was to understand how the existing auth integrates with the payment service, because you are adding OAuth to payments.

The sub-agent did not fail. It answered the question you asked. But it lacked the **objective** -- the reason you were searching. Without the objective, it could not prioritize what to include in its summary.

This happens constantly:
- You dispatch a researcher and get back a summary that misses the one detail you needed.
- You dispatch a code-reviewer and it focuses on style issues instead of the architectural concern you cared about.
- You dispatch an architect and it proposes a solution that conflicts with a constraint only you know about.

### The Fix: Iterative Retrieval Pattern

Never fire-and-forget a sub-agent. Always include the objective, and always evaluate the return.

```mermaid
graph TD
    O[Orchestrator] --> |"query + objective"| SA[Sub-Agent]
    SA --> |"summary"| Eval{"Sufficient?"}
    Eval --> |"no"| FU["Follow-up question<br/>(more specific)"]
    FU --> SA
    Eval --> |"yes"| Accept[Accept Result]

    style Eval fill:#ffd93d,color:#333
```

### Rule 1: Always Include the Objective

```
# BAD: Query without objective
"Search for authentication patterns in src/auth/"

# GOOD: Query with objective
"Search for authentication patterns in src/auth/ BECAUSE we need to
add OAuth to the payment service and must understand how existing
auth middleware integrates with service-to-service calls."
```

The objective changes what the agent considers relevant. With the objective, it will prioritize middleware integration patterns over simple login flows.

### Rule 2: Evaluate Every Return

Do not blindly accept the first response. Read the summary and ask: "Does this give me enough to proceed?"

```
Agent returns: "Found JWT middleware in 3 files."

Evaluation: Insufficient. I need to know HOW the middleware is applied,
not just WHERE. Also need to know if there's a service-to-service auth
pattern separate from user auth.

Follow-up: "For each of the 3 files, describe how the middleware is
applied (decorator, middleware chain, or manual call). Also search for
any service-to-service authentication that bypasses user JWT."
```

### Rule 3: Limit Follow-Up Cycles

Set a maximum of 3 follow-up cycles. If you cannot get sufficient information in 3 rounds, the question is too broad -- break it into smaller sub-tasks.

```
Cycle 1: Initial query + objective
Cycle 2: Follow-up on gaps
Cycle 3: Final clarification
Cycle 4: STOP. Decompose the question into 2-3 smaller sub-tasks.
```

### Rule 4: Store Intermediate Outputs in Files

Do not rely on context window memory for multi-step agent workflows. Write intermediate results to files.

```
Agent 1 output -> research/auth-patterns.md
Agent 2 reads research/auth-patterns.md -> produces research/integration-plan.md
Agent 3 reads research/integration-plan.md -> produces implementation
```

Files are durable. Context window summaries are lossy. For any workflow with more than 2 steps, use files as the handoff mechanism.

---

## 7. Agent Composition Recipes

### Code Review Recipe

| Change Type | Agents (in parallel) |
|------------|---------------------|
| Python only | code-reviewer + python-reviewer |
| TypeScript only | code-reviewer |
| Frontend UI | code-reviewer + design-reviewer |
| New feature (frontend) | code-reviewer + design-reviewer + ux-reviewer |
| Auth / API / user input | code-reviewer + security-reviewer |
| Database changes | code-reviewer + database-reviewer |
| Full stack | code-reviewer + python-reviewer + design-reviewer + security-reviewer |

All agents in these compositions are read-only. They can all run in parallel with zero coordination overhead.

### Pre-Release Audit Recipe

Run everything in parallel for maximum coverage with minimum wall-clock time:

```
Parallel dispatch (all Sonnet):
  1. code-reviewer      -> general quality scan
  2. security-reviewer   -> OWASP Top 10 + secrets detection
  3. design-reviewer     -> design system compliance
  4. database-reviewer   -> query optimization + missing indexes
  5. visual-qa          -> accessibility + responsive checks
```

Total time: ~equal to the slowest agent (typically 2-3 minutes).
Sequential equivalent: 10-15 minutes.

### Feature Build Recipe

Sequential pipeline with parallel review at the end:

```
Phase 1 (Opus):     architect          -> produces implementation plan
Phase 2 (Sonnet):   tdd-guide          -> writes tests from plan (RED)
Phase 3 (Sonnet):   implementation     -> writes code to pass tests (GREEN)
Phase 4 (parallel): code-reviewer + security-reviewer -> review
Phase 5 (Sonnet):   fix issues from review
```

```mermaid
graph TD
    A["Phase 1: Architect<br/>(Opus)"] --> B["Phase 2: TDD Guide<br/>(Sonnet)"]
    B --> C["Phase 3: Implement<br/>(Sonnet)"]
    C --> D["Phase 4a: Code Review<br/>(Sonnet)"]
    C --> E["Phase 4b: Security Review<br/>(Sonnet)"]
    D --> F["Phase 5: Fix Issues<br/>(Sonnet)"]
    E --> F
```

### Codebase-Wide Refactor Recipe

Parallel research, then sequential planning, then parallel execution in worktrees:

```
Phase 1 (parallel Haiku): 3 search agents find all instances of old pattern
Phase 2 (Opus):           architect plans the refactor based on findings
Phase 3 (parallel Sonnet, worktrees): each agent refactors one module
Phase 4 (Sonnet):         merge branches + run full test suite
```

This is the barbell strategy in action: Haiku for the cheap search work, Opus for the planning that requires judgment, Sonnet for the execution.

### Debugging Recipe

Sequential with iterative deepening:

```
Phase 1 (Sonnet):   Reproduce the bug with a failing test
Phase 2 (Opus):     Analyze root cause across the full call chain
Phase 3 (Sonnet):   Implement the fix
Phase 4 (parallel): code-reviewer + security-reviewer verify the fix
```

The Opus phase is critical here. Debugging that spans multiple subsystems benefits enormously from deeper reasoning. A Sonnet agent might identify the proximate cause; an Opus agent is more likely to find the root cause.

---

## 8. Key Rules

### Rule 1: Read-Only Agents Can Always Run in Parallel

If an agent only reads files (tools: Read, Grep, Glob, Bash for non-mutating commands), it cannot conflict with other agents. Run all read-only agents simultaneously.

### Rule 2: Write Agents Need Worktree Isolation

If two agents might modify the same file -- even if you think they will not -- use worktree isolation. Merge conflicts from parallel agents without worktrees are expensive to debug and easy to prevent.

### Rule 3: Never Duplicate Work

If you delegate research to a sub-agent, do not also search yourself. If you dispatch a code-reviewer, do not also review the code in your main session. Duplication wastes context window and tokens for zero additional value.

### Rule 4: Set Clear Scopes

Each agent should know exactly what files, modules, or concerns it owns. Vague instructions produce vague results.

```
# BAD: Vague scope
"Review the codebase for issues"

# GOOD: Precise scope
"Review src/services/payment.ts and src/services/payment.test.ts for:
 1. Error handling completeness (all failure modes covered)
 2. Input validation on public methods
 3. Test coverage of edge cases (null, empty, negative values)"
```

### Rule 5: Graduate Your Orchestration Complexity

Start simple and add complexity only when needed:

**Tier 1 (start here):**
- Single sub-agent dispatch (code-reviewer on a specific file)
- Metaprompting (asking an agent to help you write a better prompt)

**Tier 2 (after Tier 1 is comfortable):**
- Parallel read-only agents (3 reviewers at once)
- Sequential pipelines (plan -> implement -> review)

**Tier 3 (for large tasks):**
- Worktree-isolated parallel writers
- Iterative loops with completion criteria
- Full pipeline with hybrid parallel/sequential phases

**Tier 4 (fleet operations):**
- Multi-worktree execution of complex plans
- Long-running monitored loops with the loop-operator agent
- Automated regression via iterative prompt tuning

Jumping to Tier 4 without mastering Tier 1 leads to debugging orchestration problems instead of solving the actual task. Build the muscle memory incrementally.

### Rule 6: Model Assignment Is a Lever, Not a Default

Actively choose the model for each agent based on the task:

| Task Complexity | Model | Reasoning |
|----------------|-------|-----------|
| Find files matching a pattern | Haiku | Zero reasoning needed, just pattern matching |
| Review code for quality | Sonnet | Needs judgment but within well-defined criteria |
| Design a system architecture | Opus | Needs to consider tradeoffs, second-order effects |
| Fix a type error | Sonnet | Clear problem, clear solution |
| Triage 50 emails by priority | Opus | Requires nuanced understanding of intent |
| Run a linter and report results | Haiku | Mechanical task, no reasoning |

The default of "Sonnet for everything" is safe but suboptimal. The barbell of Haiku + Opus, with Sonnet for your main session, gives you better results at lower cost.

---

## Summary

The agent fleet is not about replacing a single Claude session with seventeen. It is about decomposing work into tasks with different complexity profiles and assigning the right model, tools, and scope to each one.

The three highest-leverage moves:

1. **Parallel read-only agents** for code review -- 3x faster at the same cost.
2. **Opus for architecture, Haiku for search** -- better results at lower cost than Sonnet for both.
3. **Iterative retrieval with objectives** -- the difference between sub-agents that waste your time and sub-agents that save it.

Start with a code-reviewer agent. Run it on your next PR. Then add a security-reviewer running in parallel. Then build the pipeline. The complexity pays off, but only if you add it incrementally.

---

*Previous: [02 -- The Self-Healing Knowledge Vault](02-vault-knowledge-system.md) | Next: [04 -- Skills, Commands & Workflows](04-skills-commands-workflows.md)*
