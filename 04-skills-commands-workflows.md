# Claude Code SuperUser Guide by Poojan Ajani

## Part 4: Skills, Commands & Workflows

Claude Code's extensibility model is built on three primitives: **skills**, **commands**, and **workflows**. Each serves a distinct purpose, triggers differently, and lives in a different location. Mastering all three transforms Claude Code from a generic coding assistant into a domain-aware development partner that enforces your standards, follows your processes, and remembers your patterns.

This guide covers the full taxonomy, catalogs every skill and command worth installing, explains the 28 standard workflows, and shows you how to create your own.

---

## 1. Skills vs Commands vs Workflows -- When to Use Which

| Property | Skill | Command | Workflow |
|----------|-------|---------|----------|
| **Lives in** | `~/.claude/skills/` (user) or `.claude/skills/` (project) | `~/.claude/commands/` (user) or `.claude/commands/` (project) | `vault/workflows/` or any docs directory |
| **Invoked by** | Auto-triggered by semantic match on the `description` field, or explicit `/skill-name` | Explicit slash command `/command-name` only | Read manually when starting a type of task |
| **Purpose** | Deep reference material, patterns, checklists | Action-oriented: do something now | Step-by-step process documentation |
| **Analogy** | A textbook chapter | A button on a dashboard | A recipe in a cookbook |
| **Execution** | Loads context into the conversation | Executes a sequence of operations | Guides Claude through a checklist |
| **Examples** | `python-testing`, `frontend-patterns`, `tdd-workflow` | `/plan`, `/tdd`, `/code-review`, `/build-fix` | `bug-fix.md`, `new-feature.md`, `refactor.md` |

### Key Distinctions

**Skills are reference material.** When Claude encounters a task that matches a skill's description, the skill's content loads automatically into the conversation. You can also force-load a skill with `/skill-name`. Skills teach Claude *how* to do something -- they contain patterns, anti-patterns, checklists, and examples. They do not execute actions on their own.

**Commands are action triggers.** When you type `/plan` or `/code-review`, Claude immediately begins executing the command's instructions. Commands are imperative: "analyze this code", "generate these tests", "verify this build". They produce output and take actions.

**Workflows are checklists.** They live in your project's documentation (typically a `vault/workflows/` directory or similar) and describe a step-by-step process for a category of work. Claude reads them at the start of a task and follows the steps in order. Workflows are the glue that connects skills, commands, and your project's quality standards.

### When to Reach for Each

| Situation | Use |
|-----------|-----|
| You want Claude to know how pytest fixtures work | **Skill** (`python-testing`) |
| You want Claude to run all tests right now | **Command** (`/tdd` or `/unit-test`) |
| You are fixing a bug and want the full process followed | **Workflow** (`bug-fix.md`) |
| You want Claude to always format code a certain way | **Skill** (`coding-standards`) |
| You want to generate a Playwright test for a specific flow | **Command** (`/e2e`) |
| You are adding a new API endpoint and need the full checklist | **Workflow** (`new-endpoint.md`) |

---

## 2. Skill Catalog

Skills are organized by domain. The following catalog represents a mature skill portfolio covering architecture, testing, learning, and optimization. You can install all of them or pick the ones relevant to your stack.

### Architecture & Patterns (6 skills)

| Skill | What It Provides |
|-------|-----------------|
| `api-design` | REST patterns: resource naming, HTTP status codes, pagination, filtering, error envelope format, versioning strategies, rate limiting |
| `backend-patterns` | Service layer architecture, repository pattern, middleware chains, caching strategies, auth patterns, background jobs |
| `frontend-patterns` | Component composition, custom hooks, state management (Zustand, TanStack Query), performance optimization (memoization, virtualization, lazy loading) |
| `coding-standards` | Naming conventions, type safety enforcement, immutability patterns, error handling hierarchies, file organization principles |
| `python-patterns` | PEP 8 compliance, type hints (mypy/pyright), decorators, async/await concurrency, package organization, dataclass vs Pydantic |
| `mcp-server-patterns` | MCP server setup, tool/resource/prompt registration, Zod schema validation, stdio vs Streamable HTTP transports |

### Testing & Quality (8 skills)

| Skill | What It Provides |
|-------|-----------------|
| `python-testing` | pytest fixtures, parametrization, mocking with `unittest.mock`, async test patterns, coverage configuration, test organization |
| `tdd-workflow` | Red-green-refactor cycle enforcement, unit/integration/E2E layering, coverage targets (80%+), when to mock vs when to use real dependencies |
| `e2e-testing` | Playwright Page Object Model, configuration for CI/CD, artifact management (screenshots, videos, traces), flaky test mitigation strategies |
| `ai-regression-testing` | Sandbox mode testing for AI features, catching AI blind spots where the same model writes and reviews code, contract testing for LLM outputs |
| `eval-harness` | Eval-driven development (EDD), pass@k metrics, grader types (exact match, semantic, rubric), ground truth fixture management |
| `verification-loop` | Build, type check, lint, test, security scan, diff review -- the full verification pipeline as a single reusable pattern |
| `connector-test` | Multi-layer test framework (L0 registration, L1 skill integrity, L2 unit, L3 response schema, L4 canary, L5 routing), coverage reporting |
| `plankton-code-quality` | Auto-format + lint + AI-powered fix on every file edit via PostToolUse hooks -- write-time quality enforcement |

### Learning & Development (3 skills)

| Skill | What It Provides |
|-------|-----------------|
| `continuous-learning` | Auto-extract reusable patterns at session end, save as learned skills for future sessions |
| `continuous-learning-v2` | Instinct-based learning with confidence scoring, project-scoped instincts to prevent cross-project contamination, evolution from instincts to skills |
| `iterative-retrieval` | DISPATCH-EVALUATE-REFINE-LOOP pattern for progressively refining context retrieval when sub-agents need better information |

### Workflow & Optimization (4 skills)

| Skill | What It Provides |
|-------|-----------------|
| `strategic-compact` | Manual compaction at logical task boundaries vs arbitrary auto-compact, preserving context through task phases |
| `skill-stocktake` | Audit skill portfolio quality with verdicts: Keep, Improve, Retire, or Merge. Sequential sub-agent batch evaluation |
| `prompt-optimize` | Analyze a draft prompt and output an optimized version. Advisory only -- does not execute the task |
| `skill-create` | Analyze local git history to extract coding patterns and generate new SKILL.md files automatically |

### Installation

Skills live as markdown files (typically `SKILL.md`) in directories under `~/.claude/skills/` or `.claude/skills/`. Each skill has YAML frontmatter with `name` and `description` fields that control semantic matching:

```
~/.claude/skills/
  python-testing/
    SKILL.md
  frontend-patterns/
    SKILL.md
  tdd-workflow/
    SKILL.md
```

---

## 3. Command Catalog

Commands are action-oriented slash invocations. They split into two tiers: **user-level** (apply to all projects) and **project-level** (apply to one project).

### User-Level Commands (25)

These live in `~/.claude/commands/` and are available in every project.

#### Development Workflow (7)

| Command | What It Does |
|---------|-------------|
| `/plan` | Restates requirements, assesses risks, creates a step-by-step implementation plan. **Waits for user confirmation before touching code.** |
| `/tdd` | Enforces test-driven development: scaffold interfaces, generate tests FIRST, implement minimal code to pass, verify 80%+ coverage |
| `/e2e` | Generates and runs Playwright E2E tests with screenshot/video/trace artifact capture |
| `/code-review` | Comprehensive code review across quality, security, maintainability, and design compliance |
| `/refactor-clean` | Dead code cleanup and consolidation -- identifies unused imports, unreachable code, redundant abstractions |
| `/build-fix` | Diagnoses build errors and applies minimal diffs to resolve them without introducing new issues |
| `/verify` | Runs the full verification pipeline: build, type check, lint, test, security scan, diff review |

#### Session Management (5)

| Command | What It Does |
|---------|-------------|
| `/save-session` | Saves current session state to a dated file for cross-session resumption |
| `/resume-session` | Loads the most recent session file and resumes with full prior context |
| `/checkpoint` | Creates a named checkpoint of current progress within a session |
| `/aside` | Answers a quick side question without losing context from the current task, then resumes |
| `/orchestrate` | Coordinates multi-agent workflows with sequential and parallel dispatch |

#### Learning (3)

| Command | What It Does |
|---------|-------------|
| `/learn` | Extracts reusable patterns from the current session and saves them as skills |
| `/learn-eval` | Extracts patterns with self-evaluation and determines the right save location (global vs project) |
| `/prompt-optimize` | Analyzes a draft prompt and outputs an optimized version. Advisory only -- does not execute |

#### Quality & Audit (5)

| Command | What It Does |
|---------|-------------|
| `/skill-health` | Displays a skill portfolio health dashboard with charts and analytics |
| `/harness-audit` | Audits agent harness configuration for correctness and completeness |
| `/test-coverage` | Measures and reports test coverage across the project |
| `/quality-gate` | Runs all quality gates sequentially and reports pass/fail status |
| `/python-review` | Python-specific PEP 8 compliance, type hint coverage, and security review |

#### Research & Orchestration (5)

| Command | What It Does |
|---------|-------------|
| `/docs` | Looks up current library documentation via Context7 MCP |
| `/eval` | Runs evaluation scenarios against ground truth fixtures |
| `/devfleet` | Parallel agent orchestration in isolated worktrees -- plan, dispatch, monitor, merge |
| `/skill-create` | Analyzes git history to extract patterns and generate SKILL.md files |
| `/configure-ecc` | Interactive installer for skill and rule portfolios |

### Project-Level Commands (19)

These live in `.claude/commands/` within a specific project and are only available in that project's context.

#### Testing (6)

| Command | What It Does | When to Use |
|---------|-------------|-------------|
| `/unit-test` | Unit tests for Python (pytest) and TypeScript (vitest) | New functions, bug fixes, refactoring |
| `/integration-test` | Multi-component integration tests | Service methods, multi-module flows |
| `/contract-test` | API contract tests, schema validation, SSE wire format | New endpoints, connector tools, response shape changes |
| `/component-test` | React component tests with testing-library | UI components, hooks, form interactions |
| `/smoke-test` | Critical path verification | Post-deployment, health checks |
| `/e2e-test` | Playwright end-to-end tests for full user flows | Multi-step user journeys, SSE/streaming behavior |

#### Frontend Design & UX (7)

| Command | What It Does | When to Use |
|---------|-------------|-------------|
| `/design-review` | Design system compliance, accessibility, responsive, dark mode | **Primary** -- run after any frontend change |
| `/ux-review` | Deep UX analysis: heuristics, states, flows, microcopy | New features, significant UX changes |
| `/ui-audit` | Full audit: design + UX + accessibility + responsive + dark mode | Pre-release, major UI overhauls |
| `/design-iterate` | Side-by-side UI mockup exploration | Early design phase, exploring layout options |
| `/design-from-figma` | Figma frame to production React/Tailwind code | Implementing designs from Figma |
| `/design-tokens-sync` | Sync tokens between Figma variables and Tailwind config | Token drift detected |
| `/project-design` | Load project-specific design system constraints | Before any frontend implementation |

> **Tip:** Replace `/project-design` with your own project name (e.g., `/acme-design`). The pattern is what matters: a command that loads your specific design system tokens, components, and constraints before Claude writes any UI code.

#### UX Research (4)

| Command | What It Does |
|---------|-------------|
| `/ux-flows` | Generates user flow diagrams for a feature |
| `/ux-benchmark` | Crawls competitor UX online, extracts patterns |
| `/ux-competitor-analyze` | Analyzes step-by-step competitor screenshots |
| `/ux-competitor-compare` | Side-by-side comparison of UX journeys |

#### Component Generation (2)

| Command | What It Does |
|---------|-------------|
| `/component-gen` | Generates a React component scaffold with TypeScript types, tests, and design system compliance |
| `/ux-copy` | Generates microcopy: button labels, error messages, tooltips, empty state text |

---

## 4. The 28 Workflows

Workflows are step-by-step checklists that live in your project documentation. They are not executable -- they are reference material that Claude reads and follows when performing a category of work.

### Workflow Catalog by Category

| Category | Workflows | When to Use |
|----------|----------|-------------|
| **Core Development** | `bug-fix`, `new-feature`, `feature-improvement`, `refactor` | Any code change |
| **API & Backend** | `new-endpoint`, `database-migration` | Adding routes, modifying schema |
| **Connector/Plugin** | `new-connector-tool`, `new-connector`, `connector-testing` | Extending integrations |
| **Testing** | `e2e-test`, `eval-pipeline`, `adversarial-eval` | Writing or auditing tests |
| **Quality** | `code-review`, `security-audit`, `vault-maintenance`, `vault-prune` | Before commit, periodic audits |
| **Frontend** | `design-review`, `frontend-component` | Any UI work |
| **Operations** | `incident-response`, `performance-investigation` | Production issues, slowness |
| **Maintenance** | `dependency-update`, `api-deprecation` | Package upgrades, API migration |
| **Process** | `prompt-engineering`, `research-spike`, `multi-agent-orchestration` | Agent prompts, investigations, parallel work |
| **Session** | `session-end`, `session-hooks`, `release-checklist` | Session lifecycle, releases |

### Workflow Depth: Bug Fix Example (Condensed)

Every workflow follows the same structure: understand, plan, execute, verify, document. Here is the bug-fix workflow condensed to show the pattern:

```
## Bug Fix Workflow (condensed)

1. UNDERSTAND
   - Read the error message / user report completely
   - Check vault/investigations/ for past failed approaches in this area
   - Check vault/gotchas/ for known pitfalls
   - Read the relevant architecture documentation

2. REPRODUCE
   - Trace the code path from entry point to failure
   - Read the full function AND its callers (not just the error line)
   - Identify the ROOT cause, not just the symptom

3. WRITE FAILING TEST (RED)
   - Write a test that reproduces the bug
   - Run it -- confirm it FAILS
   - The test must fail for the RIGHT reason (the actual bug)

4. FIX (GREEN)
   - Make the MINIMAL change to fix the bug
   - Do NOT refactor surrounding code
   - Run the failing test -- confirm it PASSES
   - Run the full test suite for the affected module

5. VERIFY
   - Pass all quality gates (7 gates)
   - Run linter
   - Check if other tests need updating

6. DOCUMENT
   - If non-obvious bug: add to vault/gotchas/
   - If investigation was opened: update status to resolved
   - Staleness check: are any existing vault entries now wrong?
   - Commit with fix: prefix

### If the fix attempt FAILS:
   - Log the attempt in vault/investigations/ IMMEDIATELY
   - Record: hypothesis, what was tried, result, WHY it failed
   - After 2 failed attempts: STOP
   - Tell the user context may be polluted
   - Suggest /clear and a fresh start with a better-scoped prompt
```

### Workflow Selection Guide

Not sure which workflow to follow? Use this decision tree:

```
Is something broken?
  YES --> Is it in production? --> incident-response.md
         Is it a bug?         --> bug-fix.md
  NO  --> Are you adding something new?
            New feature        --> new-feature.md
            New API endpoint   --> new-endpoint.md
            New integration    --> new-connector-tool.md
            New UI component   --> frontend-component.md
          Are you changing existing code?
            Improving a feature --> feature-improvement.md
            Restructuring code  --> refactor.md
            Updating packages   --> dependency-update.md
          Are you investigating?
            Performance issue   --> performance-investigation.md
            Research question    --> research-spike.md
            Security concern     --> security-audit.md
```

---

## 5. How to Create Your Own

### Creating a Skill

Skills are markdown files with YAML frontmatter. The `description` field is critical -- it controls semantic matching (when Claude auto-loads the skill based on the task context).

```markdown
---
name: my-custom-skill
description: One-line description used for semantic matching against user tasks
---

# My Custom Skill

## When to Use
- Trigger condition 1 (e.g., "when writing database queries")
- Trigger condition 2 (e.g., "when reviewing SQL performance")

## Patterns

### Pattern 1: Parameterized Queries
Always use parameterized queries to prevent SQL injection:
[Your reference material, examples, and rationale here]

### Pattern 2: Index Strategy
[More patterns...]

## Anti-Patterns
- NEVER do X because Y
- NEVER do Z because W

## Checklist
- [ ] All queries parameterized
- [ ] Indexes on frequently queried columns
- [ ] N+1 queries eliminated
- [ ] Connection pooling configured
```

**Skill file location:**
```
# User-level (all projects)
~/.claude/skills/my-custom-skill/SKILL.md

# Project-level (this project only)
.claude/skills/my-custom-skill/SKILL.md
```

**Tips for effective skills:**
- The `description` field should contain keywords that match how users describe the task
- Include both positive patterns ("do this") and anti-patterns ("never do this")
- Add concrete code examples -- skills that only contain prose are less useful
- Keep skills focused on one domain. A "testing" skill should not also cover deployment

### Creating a Command

Commands are markdown files that provide instructions for Claude when invoked via `/command-name`.

```markdown
---
name: my-command
description: What this command does when invoked
---

# My Command

You are executing the /my-command workflow.

## Context Gathering
1. Read the file the user referenced (or the most recently edited file)
2. Identify the module's test file
3. Check for existing test coverage

## Execution Steps
1. Analyze the code for untested paths
2. Write tests for each uncovered branch
3. Run the tests and verify they pass
4. Report coverage before and after

## Output Format
Present results as:
- Files modified
- Tests added (count)
- Coverage delta (before -> after)
- Any issues found

## Constraints
- Do NOT modify implementation code
- Do NOT skip edge cases
- Follow the project's test naming convention
```

**Command file location:**
```
# User-level (all projects)
~/.claude/commands/my-command.md

# Project-level (this project only)
.claude/commands/my-command.md
```

**Tips for effective commands:**
- Start with context gathering -- tell Claude what to read before acting
- Be explicit about output format -- commands should produce consistent results
- Include constraints to prevent scope creep
- Commands can reference skills: "Load the `python-testing` skill for test patterns"

### Creating a Workflow

Workflows are documentation files (not loaded into Claude's skill/command system) that Claude reads when instructed to follow a process.

```markdown
# Task Type Workflow

Step-by-step process for [type of work]. Follow every step in order.

## 1. Understand
- [ ] Read the relevant context (architecture docs, existing code)
- [ ] Check for past approaches (investigation journals, gotchas)
- [ ] Identify what files will need to change

## 2. Plan
- [ ] Break the work into discrete steps
- [ ] Identify dependencies between steps
- [ ] Present the plan to the user before writing code

## 3. Execute
- [ ] Write tests first (RED)
- [ ] Implement minimal change (GREEN)
- [ ] Refactor if needed (IMPROVE)
- [ ] Run tests after each step

## 4. Verify
- [ ] All quality gates pass
- [ ] Linter clean
- [ ] No unintended file changes

## 5. Document
- [ ] Update relevant documentation
- [ ] Log any non-obvious discoveries
- [ ] Check for stale documentation that needs updating

## If Execution Fails
- Document the failed attempt immediately
- After 2 failed attempts, stop and escalate
```

**Workflow file location:**
```
# In your project's knowledge base
vault/workflows/my-workflow.md
docs/workflows/my-workflow.md
.claude/workflows/my-workflow.md   # also works
```

**Tips for effective workflows:**
- Use checkboxes (`- [ ]`) -- Claude treats these as items to complete
- Include failure handling ("if this step fails, do X")
- Reference skills and commands within the workflow ("run `/code-review` at this step")
- Keep workflows prescriptive, not descriptive. "Do X" not "X should be done"

---

## 6. Skill Triggering and Priority

### How Skills Get Loaded

Skills enter the conversation through three mechanisms:

1. **Semantic match** -- Claude reads the `description` field of each available skill and loads ones that match the current task context. If you ask about "writing pytest fixtures for async code", the `python-testing` skill will auto-load because its description matches.

2. **Explicit invocation** -- Typing `/python-testing` in the chat forces the skill to load regardless of semantic relevance.

3. **Command reference** -- A command's instructions can reference a skill: "Load the `tdd-workflow` skill before proceeding."

### Priority When Multiple Skills Match

When several skills could apply to a task, Claude processes them in this order:

1. **Process skills first** -- Skills related to the *type* of work (debugging, brainstorming, planning) take priority because they shape the approach
2. **Implementation skills second** -- Skills related to the *domain* of work (frontend, backend, database) provide the technical patterns
3. **Quality skills last** -- Skills related to verification (testing, review, security) apply as a final check

### Explicit Always Wins

If you invoke a skill with `/skill-name`, it takes absolute priority over any auto-loaded skill. Use explicit invocation when Claude auto-loaded a skill that is not relevant, or when you need a specific skill that did not trigger automatically.

---

## 7. User-Level vs Project-Level

### Scope Rules

| Level | Location | Applies To | Good For |
|-------|----------|-----------|----------|
| **User-level** | `~/.claude/skills/`, `~/.claude/commands/` | ALL projects on your machine | Language patterns, general workflows, personal preferences |
| **Project-level** | `.claude/skills/`, `.claude/commands/` | THIS project only | Domain-specific testing, design system, framework-specific patterns |

### Conflict Resolution

When a user-level and project-level item share the same name, **project-level wins**. This follows the standard layered configuration pattern (like CSS specificity or `.gitignore` precedence).

**Example:** You have a user-level `/unit-test` command that uses generic pytest patterns. Your project has a project-level `/unit-test` command that includes project-specific fixtures, naming conventions, and coverage thresholds. When you type `/unit-test` in that project, the project-level version runs.

### What Goes Where

**User-level (portable across projects):**
- Language-agnostic skills (`coding-standards`, `api-design`)
- General development commands (`/plan`, `/tdd`, `/code-review`)
- Session management (`/save-session`, `/resume-session`)
- Learning and optimization (`/learn`, `/skill-health`)

**Project-level (specific to one codebase):**
- Project-specific test commands (`/unit-test` with your fixtures and patterns)
- Design system commands (`/design-review` with your tokens and components)
- Domain-specific skills (`connector-test` with your test framework layers)
- Component generation (`/component-gen` with your tech stack)

### Team Sharing

Project-level skills and commands live in the repo (`.claude/` directory) and are version-controlled. When a teammate clones the repo, they automatically get all project-level customizations. This is how you standardize Claude Code behavior across a team:

```
.claude/
  commands/
    unit-test.md        # Team's test command
    code-review.md      # Team's review checklist
    deploy-check.md     # Team's deploy verification
  skills/
    project-patterns/
      SKILL.md          # Project architecture patterns
    test-framework/
      SKILL.md          # Project test conventions
```

---

## 8. Composing Skills, Commands, and Workflows

The real power emerges when you compose all three layers. Here is how they work together in a typical feature implementation:

### Example: Adding a New API Endpoint

```
WORKFLOW: new-endpoint.md
  |
  |--> Step 1: Research
  |      Loads SKILL: backend-patterns (service layers, repository pattern)
  |      Loads SKILL: api-design (REST conventions, error responses)
  |
  |--> Step 2: Plan
  |      Runs COMMAND: /plan (creates implementation plan, waits for approval)
  |
  |--> Step 3: Write Tests
  |      Runs COMMAND: /contract-test (API contract tests)
  |      Runs COMMAND: /unit-test (service layer tests)
  |      Loads SKILL: python-testing (pytest fixtures, parametrization)
  |
  |--> Step 4: Implement
  |      Loads SKILL: coding-standards (naming, error handling)
  |      Loads SKILL: backend-patterns (middleware, auth)
  |
  |--> Step 5: Review
  |      Runs COMMAND: /code-review (general quality)
  |      Runs COMMAND: /python-review (PEP 8, type hints)
  |
  |--> Step 6: Verify
  |      Runs COMMAND: /verify (build + type + lint + test + security)
```

### Example: Fixing a Production Bug

```
WORKFLOW: bug-fix.md
  |
  |--> Step 1: Understand
  |      Read vault/investigations/ and vault/gotchas/
  |
  |--> Step 2: Reproduce
  |      Trace code path manually
  |
  |--> Step 3: Write Failing Test
  |      Runs COMMAND: /unit-test (write the regression test)
  |      Loads SKILL: tdd-workflow (red-green-refactor)
  |
  |--> Step 4: Fix
  |      Minimal change, guided by SKILL: coding-standards
  |
  |--> Step 5: Verify
  |      Runs COMMAND: /quality-gate (all 7 gates)
  |
  |--> Step 6: Document
  |      Update vault entries, run staleness check
```

---

## 9. Quick Reference Card

### Everyday Commands

```bash
/plan              # Before starting any complex task
/tdd               # When writing new code (tests first)
/code-review       # After finishing implementation
/verify            # Before committing
/build-fix         # When the build breaks
/aside             # Quick question without losing context
```

### Testing Commands

```bash
/unit-test         # Individual functions
/integration-test  # Multi-component flows
/contract-test     # API schemas and wire format
/component-test    # React components
/smoke-test        # Critical paths post-deploy
/e2e-test          # Full user journeys
```

### Design Commands

```bash
/design-review     # After any frontend change (auto-triggered by hook)
/ux-review         # For new features or flow changes
/ui-audit          # Pre-release comprehensive check
/component-gen     # Scaffold a new component
/ux-copy           # Generate microcopy
```

### Session Commands

```bash
/save-session      # Save progress for later
/resume-session    # Pick up where you left off
/checkpoint        # Mark a milestone within a session
/learn             # Extract patterns before ending
```

---

## 10. Building Your Skill Portfolio

### Starting from Zero

If you are setting up Claude Code for the first time, install skills and commands in this order:

**Week 1: Foundation**
1. `coding-standards` skill -- establishes baseline code quality
2. `/plan` command -- prevents jumping into code without thinking
3. `/verify` command -- catches issues before commit
4. `bug-fix.md` and `new-feature.md` workflows -- the two most common task types

**Week 2: Testing**
1. `tdd-workflow` skill -- enforces test-first development
2. `/unit-test` and `/integration-test` commands -- project-specific test generation
3. `python-testing` or equivalent language skill -- framework-specific patterns

**Week 3: Quality**
1. `/code-review` command -- automated review before commit
2. `verification-loop` skill -- full pipeline enforcement
3. `adversarial-eval.md` workflow -- catches issues the first review misses

**Week 4: Optimization**
1. `continuous-learning` skill -- auto-extracts patterns from sessions
2. `/skill-health` command -- audits your skill portfolio
3. `strategic-compact` skill -- manages context window efficiently

### Auditing Your Portfolio

Run `/skill-health` periodically to check for:
- **Stale skills** -- patterns that no longer match your codebase
- **Redundant skills** -- two skills covering the same domain
- **Gaps** -- areas of your codebase with no skill coverage
- **Low-quality skills** -- skills that are too vague to be useful

Use the `skill-stocktake` skill for a deeper audit that produces Keep/Improve/Retire/Merge verdicts for each skill.

---

*Previous: [03 -- Agent Architecture](03-agents-and-orchestration.md) | Next: [05 -- Quality Gates & Verification](05-quality-gates-and-verification.md)*
