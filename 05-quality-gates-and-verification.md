# Claude Code SuperUser Guide by Poojan Ajani

## Part 5: Quality Gates & Verification

Quality is not a phase. It is not something you bolt on after implementation. In a Claude Code workflow, quality is a **system** — a set of gates, checklists, adversarial protocols, and automated hooks that run continuously from the moment you start writing code to the moment you declare "done."

This part covers the infrastructure that prevents bad code from ever reaching a commit. The goal: make it harder to ship garbage than to ship quality.

---

## Table of Contents

1. [The 7 Quality Gates](#1-the-7-quality-gates)
2. [The 10 Anti-Patterns Checklist](#2-the-10-anti-patterns-checklist)
3. [Test Standards — What Constitutes a Real Test](#3-test-standards--what-constitutes-a-real-test)
4. [Adversarial Evaluation Protocol](#4-adversarial-evaluation-protocol)
5. [The Eval Pipeline Pattern](#5-the-eval-pipeline-pattern)
6. [Continuous Verification via Hooks](#6-continuous-verification-via-hooks)
7. [The "When You're Tempted" Rule](#7-the-when-youre-tempted-rule)

---

## 1. The 7 Quality Gates

Every piece of work must pass all 7 gates **sequentially** before being declared complete. If any gate fails, fix the issue and re-check from that gate forward. Do not skip gates. Do not reorder gates. Do not declare work complete with any gate unchecked.

```mermaid
graph LR
    G1[Gate 1<br/>Tests Pass] --> G2[Gate 2<br/>No Anti-Patterns]
    G2 --> G3[Gate 3<br/>Correct, Not Safe]
    G3 --> G4[Gate 4<br/>Architecture Aligned]
    G4 --> G5[Gate 5<br/>Complete]
    G5 --> G6[Gate 6<br/>Self-Review]
    G6 --> G7[Gate 7<br/>Vault Maintained]
    G7 --> Done[Work Complete]

    style G1 fill:#e74c3c,color:#fff
    style G2 fill:#e67e22,color:#fff
    style G3 fill:#f1c40f,color:#000
    style G4 fill:#2ecc71,color:#fff
    style G5 fill:#3498db,color:#fff
    style G6 fill:#9b59b6,color:#fff
    style G7 fill:#1abc9c,color:#fff
    style Done fill:#2c3e50,color:#fff
```

---

### Gate 1: Tests Pass

This is the foundation. If tests do not pass, nothing else matters.

**Checklist:**

- [ ] All **existing** tests still pass (no regressions introduced)
- [ ] New tests written for every new or changed behavior
- [ ] Tests follow the test standards defined later in this document
- [ ] Run the **full** test suite, not just the test you wrote
- [ ] If any test was failing before your changes, fix it anyway — every failing test is your responsibility

**Why "run the full suite" matters:**

```mermaid
graph TD
    A[You change file X] --> B[Run test for X only]
    B --> C[Passes!]
    C --> D[But file Y imports X]
    D --> E[Y's tests now fail]
    E --> F[You don't know because<br/>you only ran X's test]

    A --> G[Run FULL test suite]
    G --> H[X passes, Y fails]
    H --> I[You catch the regression<br/>before it ships]

    style F fill:#e74c3c,color:#fff
    style I fill:#2ecc71,color:#fff
```

**Common commands:**

```bash
# Python project
pytest tests/ -x -v

# TypeScript / Next.js project
yarn test:single

# Run with coverage
pytest tests/ --cov=src --cov-report=term-missing
yarn test:single --coverage
```

---

### Gate 2: No Anti-Patterns

Before declaring work done, re-read the anti-patterns checklist (Section 2 of this document) and confirm **none** of the 10 listed anti-patterns are present in your change.

**Checklist:**

- [ ] Re-read the anti-patterns list (all 10)
- [ ] Confirm NONE of the anti-patterns are present in the diff
- [ ] If you were tempted to add a workaround, STOP and discuss with the user first

This gate exists because Claude Code (and developers in general) are tempted to take shortcuts when under pressure. The anti-patterns list is a concrete, actionable defense against that temptation.

---

### Gate 3: Correct, Not Safe

The most insidious failure mode is code that "works" but does not actually solve the problem. This gate ensures you shipped a **fix**, not a **bandage**.

**Checklist:**

- [ ] The fix/feature **actually solves** the stated problem
- [ ] It is not a workaround that masks the real issue
- [ ] No `try/except` blocks that silently swallow errors
- [ ] No new parameters added just to bypass logic (e.g., `skip_validation=True`)
- [ ] If unsure whether the approach is correct, state the uncertainty explicitly to the user

**The difference between "correct" and "safe":**

| Approach | Example | Problem |
|----------|---------|---------|
| **Safe (bad)** | Wrap crashing function in try/except, return `{}` | Error is hidden. Root cause persists. Next developer is surprised. |
| **Correct (good)** | Diagnose why the function crashes. Fix the root cause. | Error is resolved. No hidden surprises. |
| **Safe (bad)** | Add `skip_validation=True` parameter for "this one case" | Validation exists for a reason. Bypassing it creates a vulnerability. |
| **Correct (good)** | Fix the validation rules to handle the legitimate case | Validation still protects against invalid input. |

---

### Gate 4: Architecture Aligned

Code does not exist in isolation. Every change must fit the existing architecture or explicitly document why it deviates.

**Checklist:**

- [ ] Change follows existing patterns in the codebase
- [ ] If deviating from patterns, document why in an Architecture Decision Record (ADR)
- [ ] File sizes under 800 lines
- [ ] Functions under 50 lines
- [ ] Immutability preserved (new objects returned, existing objects never mutated)

**File size guidelines:**

| Range | Assessment |
|-------|------------|
| 0-200 lines | Ideal for focused modules |
| 200-400 lines | Typical well-structured file |
| 400-600 lines | Acceptable, consider splitting |
| 600-800 lines | Maximum. Split at next opportunity. |
| 800+ lines | **Violation.** Must be split before merge. |

---

### Gate 5: Complete

A feature is not "done" when the happy path works. It is done when every path is handled.

**Checklist:**

- [ ] Error handling for failure cases (not just happy path)
- [ ] Input validation at system boundaries
- [ ] Structured logging for debuggability (use a logging framework, not print statements)
- [ ] No `TODO`, `FIXME`, or `HACK` left in code (unless explicitly accepted by the user)
- [ ] No hardcoded secrets, IDs, or environment-specific values

**The completeness spectrum:**

```mermaid
graph LR
    HP[Happy Path Only] --> EP[+ Error Paths]
    EP --> EV[+ Edge Cases]
    EV --> IV[+ Input Validation]
    IV --> LG[+ Logging]
    LG --> Complete[Complete]

    style HP fill:#e74c3c,color:#fff
    style Complete fill:#2ecc71,color:#fff
```

Most incomplete code stops at "Happy Path Only" or "+ Error Paths." Gates 5 ensures you reach "Complete."

---

### Gate 6: Self-Review

Read your own diff as if you are reviewing someone else's code. You are looking for things the other gates do not catch: leftover artifacts, accidental changes, and cosmetic issues.

**Checklist:**

- [ ] Read the full diff (`git diff --staged` or `git diff`)
- [ ] Check for: unused imports, dead code, commented-out code, debug statements
- [ ] Run linter (e.g., `ruff check src/` for Python, `yarn lint` for TypeScript)
- [ ] Verify no files were accidentally modified outside the intended scope
- [ ] Confirm commit message follows conventional commits format

**What to look for in a self-review:**

| Find this | Action |
|-----------|--------|
| `console.log("debug")` | Remove |
| `// TODO: fix later` | Fix now or get user approval to leave it |
| `import { unused } from 'module'` | Remove |
| `/* old code commented out */` | Delete. Git has history. |
| A file you did not intend to change | Revert it |
| A 200-line function | Split it |

---

### Gate 7: Vault Maintained

The knowledge vault is the long-term memory of your project. Every session that changes the codebase must leave the vault more accurate, not less.

**Checklist:**

- [ ] If any fix attempts failed before succeeding, logged in investigations
- [ ] If a non-obvious behavior was discovered, added to gotchas
- [ ] If an architectural decision was made, added as an ADR
- [ ] **Staleness check:** scan gotchas and decisions for entries related to the area you changed
- [ ] Delete or update anything that is now wrong — stale information actively misleads future sessions
- [ ] If an open investigation is now resolved, update its status

**Why staleness checks matter:**

```mermaid
graph TD
    S1[Session 1: Discovers gotcha G1] --> V1[Writes G1 to vault]
    V1 --> S2[Session 2: Reads G1, avoids pitfall]
    S2 --> S3[Session 3: Fixes root cause of G1]
    S3 --> V2{Did Session 3<br/>delete G1?}
    V2 --> |Yes| S4A[Session 4: Clean vault.<br/>Correct behavior.]
    V2 --> |No| S4B[Session 4: Reads stale G1.<br/>Works around a problem<br/>that no longer exists.<br/>Introduces unnecessary complexity.]

    style S4A fill:#2ecc71,color:#fff
    style S4B fill:#e74c3c,color:#fff
```

---

### Gate Summary Card

Print this. Pin it to your wall.

```
+----+-------------------------+--------------------------------------+
| #  | Gate                    | Key Question                         |
+----+-------------------------+--------------------------------------+
| 1  | Tests Pass              | Does the FULL suite pass?            |
| 2  | No Anti-Patterns        | Did I re-read the list of 10?        |
| 3  | Correct, Not Safe       | Did I fix the ROOT CAUSE?            |
| 4  | Architecture Aligned    | Does this fit existing patterns?      |
| 5  | Complete                | Are ALL paths handled?               |
| 6  | Self-Review             | Did I read MY OWN diff critically?   |
| 7  | Vault Maintained        | Is the vault MORE accurate now?      |
+----+-------------------------+--------------------------------------+
```

---

## 2. The 10 Anti-Patterns Checklist

Before writing code, review this list. Before declaring code done, review it again. If you catch yourself doing any of these, stop and use the correct approach.

---

### Anti-Pattern 1: Testing the Mock, Not the Code

The test mocks the function under test and asserts the mock was called. This test passes even if the real implementation is deleted from the codebase.

**BAD:**

```python
async def test_classifier():
    classifier = MagicMock()
    classifier.classify.return_value = ClassificationResult(needs_planning=True)
    result = await classifier.classify("anything")
    assert result.needs_planning is True
```

**GOOD:**

```python
async def test_classify_multi_step_query_needs_planning():
    classifier = ComplexityClassifier()
    result = await classifier.classify("Audit campaigns and create a report")
    assert result.needs_planning is True
    assert result.estimated_steps >= 2
```

**The test:** Delete the `ComplexityClassifier` class. Does the test fail? If no, you are testing the mock.

---

### Anti-Pattern 2: Assert True / Assert Not None

Passes for any non-None value. Tells you nothing about correctness.

**BAD:**

```python
result = await service.get_campaigns(org_id)
assert result is not None
```

**GOOD:**

```python
result = await service.get_campaigns(org_id)
assert len(result) == 3
assert result[0].status == "ACTIVE"
assert result[0].org_id == org_id
```

---

### Anti-Pattern 3: Copying Implementation Into Test

The test reimplements the business logic. If the implementation has a bug, the test has the same bug.

**BAD:**

```python
def test_calculate_ctr():
    clicks, impressions = 50, 1000
    expected = clicks / impressions * 100  # duplicated logic
    assert calculate_ctr(clicks, impressions) == expected
```

**GOOD:**

```python
def test_calculate_ctr():
    assert calculate_ctr(50, 1000) == 5.0   # known correct answer
    assert calculate_ctr(0, 1000) == 0.0
    assert calculate_ctr(50, 0) == 0.0       # edge case: division by zero
```

---

### Anti-Pattern 4: Testing Only Happy Path

One test with valid inputs. No error cases, no edge cases, no boundary conditions.

**BAD:**

```python
def test_create_campaign():
    result = create_campaign(name="Test", budget=100)
    assert result.id is not None
```

**GOOD:**

```python
def test_create_campaign_valid():
    result = create_campaign(name="Test", budget=100)
    assert result.id is not None
    assert result.name == "Test"

def test_create_campaign_empty_name_raises():
    with pytest.raises(ValueError, match="name cannot be empty"):
        create_campaign(name="", budget=100)

def test_create_campaign_negative_budget_raises():
    with pytest.raises(ValueError, match="budget must be positive"):
        create_campaign(name="Test", budget=-1)

def test_create_campaign_zero_budget_raises():
    with pytest.raises(ValueError, match="budget must be positive"):
        create_campaign(name="Test", budget=0)
```

---

### Anti-Pattern 5: Overly Broad Exception Handling in Tests

Swallowing errors with try/except to make flaky tests pass.

**BAD:**

```python
def test_flaky_api_call():
    try:
        result = api.fetch_data()
        assert result.status == "ok"
    except Exception:
        pass  # "handles" intermittent failures
```

**GOOD:**

```python
def test_api_call_success(mock_http):
    mock_http.get("/data").respond(200, json={"status": "ok"})
    result = api.fetch_data()
    assert result.status == "ok"

def test_api_call_failure(mock_http):
    mock_http.get("/data").respond(500)
    with pytest.raises(ApiError, match="failed to fetch"):
        api.fetch_data()
```

---

### Anti-Pattern 6: Silencing Errors Instead of Fixing Them

Wrapping code in try/except and returning a default value. The error is hidden, the root cause persists, and the next developer is surprised.

**BAD:**

```python
def get_campaign_metrics(campaign_id: str):
    try:
        return metrics_service.fetch(campaign_id)
    except Exception:
        return {}  # silently returns empty on any error
```

**GOOD:**

```python
def get_campaign_metrics(campaign_id: str):
    try:
        return metrics_service.fetch(campaign_id)
    except MetricsNotFoundError:
        logger.info("no_metrics_found", campaign_id=campaign_id)
        return {}
    except MetricsServiceError as e:
        logger.error("metrics_fetch_failed", campaign_id=campaign_id, error=str(e))
        raise
```

---

### Anti-Pattern 7: Adding Parameters to Bypass Logic

Adding escape hatches like `skip_validation=True` instead of fixing the actual problem.

**BAD:**

```python
def process_campaign(campaign, skip_validation=False, force=False, ignore_budget=False):
    if not skip_validation:
        validate(campaign)
    ...
```

**GOOD:**

```python
def process_campaign(campaign: Campaign):
    validate(campaign)  # always validates
    ...
```

If validation fails for a legitimate case, fix the validation rules. Do not bypass them.

---

### Anti-Pattern 8: Duplicating Code Instead of Abstracting

Copy-pasting a 40-line function and changing 2 lines.

**BAD:**

```python
def get_meta_campaigns(account_id): ...     # 40 lines
def get_linkedin_campaigns(account_id): ... # 39 nearly identical lines
```

**GOOD:**

```python
def get_campaigns(account_id: str, platform: Platform) -> list[Campaign]:
    client = platform.get_client()
    return client.list_campaigns(account_id)
```

---

### Anti-Pattern 9: Using Any/Unknown Types to Avoid Type Errors

Casting to `Any` to silence the type checker instead of understanding and fixing the type mismatch.

**BAD:**

```typescript
const result: any = service.getData(); // avoids dealing with the actual type
```

**GOOD:**

```typescript
const result: CampaignMetrics = service.getData();
// If the type doesn't exist yet, create it
```

---

### Anti-Pattern 10: Hardcoding Values for "This One Case"

Special-casing specific IDs, user names, or other magic values.

**BAD:**

```python
if org_id == "org_3AXJh6Gv0tgaIJmHDfindZekbTV":
    return special_handling()
```

**GOOD:**

```python
if org.has_feature(Feature.ADVANCED_REPORTING):
    return advanced_reporting(org)
```

---

### Quick Reference Card

| # | Anti-Pattern | One-Line Test |
|---|-------------|---------------|
| 1 | Testing the Mock | Delete implementation. Does test still pass? |
| 2 | Assert Not None | Change return value. Does test catch it? |
| 3 | Copied Logic | Bug in implementation = bug in test? |
| 4 | Happy Path Only | What happens with empty/null/negative input? |
| 5 | Broad Exception | Remove try/except. Does test become flaky? |
| 6 | Silenced Errors | Is any `except` returning a default? |
| 7 | Bypass Parameters | Any `skip_*`, `force`, `ignore_*` params? |
| 8 | Duplicated Code | Two functions that are 90% identical? |
| 9 | Any Types | Any `Any`, `unknown`, or type casts? |
| 10 | Hardcoded Values | Any literal IDs or magic strings? |

---

## 3. Test Standards -- What Constitutes a Real Test

A test MUST satisfy all four criteria to be considered real:

1. **Exercise the actual code under test** (not just mocks)
2. **Assert specific, meaningful outcomes** (not `is not None` or `is True`)
3. **Fail when the behavior it tests is broken** (delete the implementation — does the test fail?)
4. **Be independent of other tests** (no shared mutable state, no ordering dependency)

If a test fails any of these criteria, it is not a test. It is a false sense of security.

---

### Test Structure Per File

Each test file should cover:

| Category | What it tests | Example |
|----------|---------------|---------|
| **Unit tests** | Individual functions (fast, no I/O) | `test_calculate_ctr_returns_percentage()` |
| **Edge case tests** | Empty inputs, None, boundary conditions, zero, negative | `test_calculate_ctr_zero_impressions()` |
| **Error case tests** | Invalid inputs, network failures, DB errors, permission denied | `test_fetch_campaigns_auth_error_raises()` |
| **Integration tests** | Service methods (may use DB fixtures or real dependencies) | `test_campaign_service_creates_and_retrieves()` |

---

### Good Test Example (Python)

```python
@pytest.mark.asyncio
async def test_classify_complexity_returns_planning_for_multi_step_query():
    """Multi-step queries requiring tool calls should be classified as needing planning."""
    classifier = ComplexityClassifier()

    result = await classifier.classify("Audit my campaigns and create a report")

    assert result.needs_planning is True
    assert result.estimated_steps >= 2
    assert "audit" in result.reasoning.lower()
```

**Why this is good:**
- Descriptive name states the behavior under test
- Arranges **real** objects (not mocking the classifier itself)
- Acts with a realistic input
- Asserts specific properties with meaningful conditions
- Would fail if classification logic broke

---

### Bad Test Example (Python)

```python
async def test_classifier():
    classifier = MagicMock()
    classifier.classify.return_value = ClassificationResult(needs_planning=True)

    result = await classifier.classify("anything")

    assert result is not None
    assert result.needs_planning == True
```

**Why this is bad:**
- Tests the mock, not the classifier
- `assert result is not None` is meaningless (mock always returns something)
- Would pass even if `ComplexityClassifier` was completely deleted
- Name is generic, does not describe behavior

---

### Good Test Example (TypeScript)

```typescript
describe('useChatApp', () => {
  it('should transition from IDLE to SUBMITTING when sending a message', async () => {
    const { result } = renderHook(() => useChatApp({ conversationId: 'test-123' }));

    act(() => {
      result.current.sendMessage('Hello');
    });

    expect(result.current.state).toBe('SUBMITTING');
    expect(result.current.pendingMessage).toBe('Hello');
  });

  it('should handle empty message gracefully', () => {
    const { result } = renderHook(() => useChatApp({ conversationId: 'test-123' }));

    act(() => {
      result.current.sendMessage('');
    });

    expect(result.current.state).toBe('IDLE');
    expect(result.current.error).toBeNull();
  });
});
```

**Why this is good:**
- Tests real hook behavior, not mock implementations
- Asserts specific state transitions
- Covers both valid input and edge case (empty message)
- Each test is independent

---

### Mocking Guidelines

The line between "mock correctly" and "test the mock" is thin. Here is the rule:

```mermaid
graph TD
    Q1{Is it an external boundary?}
    Q1 --> |Yes| Mock[Mock it]
    Q1 --> |No| Q2{Is it the code under test?}
    Q2 --> |Yes| Never[NEVER mock it]
    Q2 --> |No| Q3{Is it a pure utility?}
    Q3 --> |Yes| Call[Just call it with test inputs]
    Q3 --> |No| Depends[Depends on context]

    style Mock fill:#2ecc71,color:#fff
    style Never fill:#e74c3c,color:#fff
    style Call fill:#3498db,color:#fff
```

**Mock ONLY external boundaries:**
- Database calls (use fixtures, factory functions, or test DB)
- HTTP requests to external APIs
- File system operations
- Time/random (when determinism is needed)
- Third-party SDKs

**NEVER mock:**
- The class/function under test
- Internal utility functions called by the code under test
- Data class constructors
- Pure functions (just call them with test inputs)

**Mock correctly:**

```python
# WRONG -- mocking the function you're testing
@patch("src.services.campaign_service.CampaignService.get_campaigns")
async def test_get_campaigns(mock_get):
    mock_get.return_value = [...]
    result = await CampaignService().get_campaigns("org_123")
    # This tests nothing -- you mocked the thing you're testing

# RIGHT -- mocking the external dependency the function calls
@patch("src.services.campaign_service.ExternalApiClient")
async def test_get_campaigns(mock_client):
    mock_client.return_value.list_campaigns.return_value = [campaign_fixture()]
    service = CampaignService(client=mock_client.return_value)
    result = await service.get_campaigns("org_123")
    assert len(result) == 1
    assert result[0].name == "Test Campaign"
```

---

### Naming Convention

Test names should describe **behavior**, not implementation:

```python
# BAD -- describes implementation
def test_get_campaigns_calls_api(): ...
def test_process_returns_dict(): ...

# GOOD -- describes behavior
def test_get_campaigns_returns_active_campaigns_for_org(): ...
def test_process_rejects_expired_campaign_with_error(): ...
def test_classify_marks_multi_tool_query_as_planning_needed(): ...
```

---

## 4. Adversarial Evaluation Protocol

When AI writes code AND reviews its own code, a dangerous loop emerges: the same biases that produced the code also blind the review. The adversarial evaluation protocol breaks this cycle by introducing structured opposition.

---

### The Problem

```mermaid
graph TD
    A1[Agent A writes tests] --> A2[All tests pass]
    A2 --> A3[Agent A reviews own tests]
    A3 --> A4[Looks good to me!]
    A4 --> A5[5 tests are actually meaningless]
    A5 --> A6[Ship it anyway]

    style A4 fill:#e74c3c,color:#fff
    style A5 fill:#e74c3c,color:#fff
    style A6 fill:#e74c3c,color:#fff
```

Agent A writes tests. All pass. Agent A reviews them and says "looks good." But 5 of those tests are meaningless — they test mocks, not code. They would pass even if the entire implementation was deleted.

This happens because the same model that wrote the code has the same blind spots when reviewing it.

---

### The Solution: Convergence Protocol

```mermaid
graph TD
    A1["Step 1: Initial Work (Agent A)"] --> A2["Step 2: Adversarial Eval (Agent B)"]
    A2 --> |"Numbered issue list"| A3["Step 3: Fix ONLY issues found (Agent A/C)"]
    A3 --> A4["Step 4: Re-Eval (Agent B/D)"]
    A4 --> Check{Converged?}
    Check --> |"0 new issues +<br/>all resolved"| Done[Converged -- Done]
    Check --> |"New issues found"| A3
    Check --> |"Round 3 reached"| Escalate[Escalate to User]

    style Done fill:#2ecc71,color:#fff
    style Escalate fill:#e67e22,color:#fff
```

**Step 1: Initial Work (Agent A)**
- Write tests / audit prompts / review code
- Save output with explicit claims: "I verified X, Y, Z"

**Step 2: Adversarial Eval (Agent B -- DIFFERENT session)**
- Agent B's ONLY job is to find flaws in Agent A's work
- Agent B must produce a **numbered list of specific issues**
- Each issue must include: file, line, what is wrong, why it matters, how to fix
- Save as an eval report (e.g., `evals/YYYY-MM-DD-slug-round-N.md`)

**Step 3: Fix (Agent A or C)**
- Fix ONLY the issues Agent B found
- Do NOT add new features or refactor
- Produce a diff showing exactly what changed

**Step 4: Re-Eval (Agent B again, or Agent D for fresh eyes)**
- Evaluate ONLY the fixes from Step 3
- Check if original issues are resolved
- Check if fixes introduced NEW issues
- Save as a new round eval report

**Step 5: Convergence Check**
- Compare Round N issues vs Round N+1 issues
- **Converged** = Round N+1 found 0 new issues AND all Round N issues are resolved
- **Not converged** = repeat Steps 3-4
- **MAX 3 ROUNDS** — if not converged after 3 rounds, escalate to user

---

### Why 3 Rounds Maximum

Each round has diminishing returns:

| Round | Issues Found | Cumulative Coverage |
|-------|-------------|-------------------|
| Round 1 | 60-70% of issues | 60-70% |
| Round 2 | 20-25% more | ~90% |
| Round 3 | 5-10% more | ~95% |
| Round 4+ | Diminishing returns | Not worth the context cost |

Beyond Round 3, you are spending more context window than the quality gain justifies. Escalate to the user instead.

---

### Test Quality Checklist (for Agent B)

For EACH test, the adversarial evaluator must verify:

```
[ ] DELETE TEST:        If I delete the implementation, does this test fail?
[ ] WRONG OUTPUT:       If the function returns garbage, does this test catch it?
[ ] NOT TESTING MOCKS:  Is the test exercising real code or just verifying mock setup?
[ ] SPECIFIC ASSERTIONS: Does it assert specific values, not just "is not None"?
[ ] EDGE CASES:         Are error cases and boundaries tested?
[ ] INDEPENDENCE:       Does this test depend on other tests' state?
```

If any checkbox is unchecked, the test is flagged as an issue in the eval report.

---

### Gold Standard: Mutation Testing

The ultimate test quality check. Mutate the implementation and verify tests fail.

**How it works:**

```mermaid
graph LR
    Original[Original Code] --> Mutant1["Mutant 1:<br/>Change + to -"]
    Original --> Mutant2["Mutant 2:<br/>Change > to >="]
    Original --> Mutant3["Mutant 3:<br/>Remove if branch"]
    Mutant1 --> Run1[Run Tests]
    Mutant2 --> Run2[Run Tests]
    Mutant3 --> Run3[Run Tests]
    Run1 --> |Tests fail| Killed1[Killed -- Good]
    Run2 --> |Tests pass| Survived2[Survived -- Bad!]
    Run3 --> |Tests fail| Killed3[Killed -- Good]

    style Killed1 fill:#2ecc71,color:#fff
    style Killed3 fill:#2ecc71,color:#fff
    style Survived2 fill:#e74c3c,color:#fff
```

A "survived" mutant means your tests did not detect a code change — they are testing something other than the actual logic.

**Mutation score thresholds:**

| Score | Assessment |
|-------|------------|
| 90%+ | Excellent test suite |
| 70-90% | Good, but gaps exist |
| 50-70% | Significant gaps — many tests are likely testing mocks |
| Below 50% | Tests provide false confidence |

**Tools:**

```bash
# Python (mutmut)
pip install mutmut
mutmut run --paths-to-mutate=src/path/to/module.py --tests-dir=tests/path/

# TypeScript (stryker)
npx stryker run --mutate 'src/path/to/module.ts'
```

---

## 5. The Eval Pipeline Pattern

For AI-powered features — agents, chatbots, tool-calling systems — traditional tests are insufficient. You need an **eval pipeline**: a system that generates ground truth, runs regressions, and measures quality over time.

---

### Pipeline Architecture

```mermaid
graph TD
    subgraph "Mode 1: Ground Truth Generation"
        P1[Test Prompt] --> AI[AI System<br/>Direct Call]
        AI --> Candidate[Candidate Response]
        Candidate --> Judge[LLM Judge<br/>e.g., Gemini]
        Judge --> |Accept| GT[Ground Truth Fixture]
        Judge --> |Reject| Fix[Fix Prompt/Agent]
        Fix --> P1
    end

    subgraph "Mode 2: E2E Regression"
        GT --> Compare
        P2[Same Prompt] --> Browser[Browser UI]
        Browser --> Actual[Actual Response]
        Actual --> Compare{Compare to<br/>Ground Truth}
        Compare --> |Pass| Green[Regression Pass]
        Compare --> |Fail| Red[Regression Failure]
    end

    subgraph "Mode 3: Full Pipeline"
        Full[Generate + Verify + E2E Regression]
    end

    style GT fill:#2ecc71,color:#fff
    style Green fill:#2ecc71,color:#fff
    style Red fill:#e74c3c,color:#fff
```

---

### The Three Modes

**Mode 1: Generate Ground Truth (`gen-only`)**
Call the AI system directly (no browser), generate a candidate response, verify with a separate LLM judge. The judge checks 7 criteria: correctness, tool usage, completeness, actionability, data boundary, presentation quality, and execution state.

**Mode 2: E2E Regression (`e2e-only`)**
Run the same prompts through the browser UI and compare to ground truth. This catches UI-level regressions, rendering bugs, and integration issues that Mode 1 misses.

**Mode 3: Full Pipeline**
Generate ground truth, verify, then run E2E regression. Use for pre-release validation.

---

### SLA Thresholds

Performance matters for AI features. Define and enforce thresholds:

| Metric | What it measures | Typical threshold |
|--------|------------------|-------------------|
| Time to first token (TTFT) | How long before the user sees a response start | 30 seconds |
| Total duration | How long until the full response is complete | 180 seconds |
| Plan completion time | How long until a multi-step plan finishes | 120 seconds |

---

### Staleness Detection

Ground truth fixtures go stale. Agent behavior drifts. Prompts change. Your eval pipeline must detect and handle this:

- Fixtures older than 7 days get a warning flag in test names
- Stale fixtures should be regenerated before making quality judgments
- After any prompt or agent change, regenerate affected fixtures

---

### Eval Types

| Type | Mechanism | Strengths | Weaknesses |
|------|-----------|-----------|------------|
| **Checkpoint-based** | Verify at explicit milestones | Good for linear workflows | Misses in-between failures |
| **Continuous** | Run every N minutes or after changes | Catches drift early | Resource-intensive |
| **On-demand** | Run manually before releases | Low overhead | Misses issues between runs |

---

### Grader Types

| Grader | How it works | Cost | Reliability |
|--------|-------------|------|-------------|
| **Code-based** | String match, binary tests, static analysis | Low | High (but brittle) |
| **Model-based** | LLM rubric scoring, pairwise comparison | High | Flexible (but non-deterministic) |
| **Human** | Subject matter expert review, spot-checks | Very high | Gold standard (but slow) |

**Best practice:** Layer all three. Code-based graders for structural checks (correct JSON, required fields present), model-based graders for semantic quality (response is helpful, accurate), human review for sample validation.

---

### Key Metrics

Two metrics that matter most for AI eval:

**`pass@k`**: At least ONE of k attempts succeeds.
- Use when any success is enough (e.g., "can the agent answer this question at all?")
- Measures capability ceiling

**`pass^k`**: ALL k attempts must succeed.
- Use when consistency is essential (e.g., "does the agent reliably handle this query?")
- Measures reliability floor

```
Example:
- Agent answers correctly 3 out of 5 times
- pass@5 = 1.0 (it CAN do it)
- pass^5 = 0.0 (it CANNOT do it reliably)
```

For production systems, optimize for `pass^k`. Users do not care that the system *can* answer correctly — they care that it *does* answer correctly every time.

---

## 6. Continuous Verification via Hooks

Quality gates are only useful if they actually run. Hooks make verification automatic — you cannot skip it even if you try.

---

### How Hooks Enforce Quality

```mermaid
graph TD
    subgraph "PostToolUse Hooks"
        Edit[File Edited] --> PTU1{Is it a test file?}
        PTU1 --> |Yes| Flag[Flag for adversarial review]
        PTU1 --> |No| PTU2{Is it a frontend file?}
        PTU2 --> |Yes| Design[Remind: run design review]
        PTU2 --> |No| Continue[Continue]
    end

    subgraph "Stop Hook"
        Stop[Session Ending] --> Check1{Tests pass?}
        Check1 --> |No| Block1[Block exit]
        Check1 --> |Yes| Check2{Anti-patterns present?}
        Check2 --> |Yes| Block2[Block exit]
        Check2 --> |No| Check3{Vault maintained?}
        Check3 --> |No| Block3["Block exit (exit code 2)"]
        Check3 --> |Yes| Allow[Allow exit]
    end

    style Block1 fill:#e74c3c,color:#fff
    style Block2 fill:#e74c3c,color:#fff
    style Block3 fill:#e74c3c,color:#fff
    style Allow fill:#2ecc71,color:#fff
```

---

### Hook Types for Quality Enforcement

| Hook Type | When it fires | Quality function |
|-----------|--------------|-----------------|
| **PostToolUse** (Write/Edit) | After any file is written or edited | Flags test files for adversarial review. Reminds about design review for frontend files. |
| **PostToolUse** (Bash) | After any command runs | Can validate test output, check for errors in build logs. |
| **Stop** | When the session is about to end | Runs the full gate checklist. Blocks exit if gates are not satisfied. |

---

### The Power of Exit Code 2

A Stop hook that returns exit code 2 tells Claude Code: "Do not end this session. There is unfinished work." This is how you enforce vault maintenance:

```bash
#!/bin/bash
# stop-hook-vault-check.sh

# Check if any vault entries were supposed to be updated
if [ -f ".vault-pending-updates" ]; then
    echo "Vault maintenance incomplete. Update pending entries before ending session."
    exit 2  # Blocks session exit
fi

exit 0  # Allows session exit
```

The combination of PostToolUse and Stop hooks means:
1. Every test file edit triggers an adversarial review reminder
2. Every frontend file edit triggers a design review reminder
3. You cannot end the session without passing all quality gates
4. You cannot end the session without completing vault maintenance

This makes quality the path of least resistance. It is easier to do it right than to skip it.

---

### Example Hook Configuration

In your project's settings or hook configuration:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "bash ./hooks/post-tool-quality-check.sh $FILE_PATH"
      }
    ],
    "Stop": [
      {
        "command": "bash ./hooks/stop-quality-gate.sh"
      }
    ]
  }
}
```

---

## 7. The "When You're Tempted" Rule

This is the meta-rule. The one that governs all the others.

If you feel the urge to use any anti-pattern, add a workaround, skip a test, silence an error, add a bypass parameter, or cut any other corner — **STOP** and ask yourself three questions:

---

### The Three Questions

```
+---+----------------------------------------------------------+-------------+
| # | Question                                                 | If answer   |
+---+----------------------------------------------------------+-------------+
| 1 | Am I doing this because it's CORRECT, or because         | "Easier"    |
|   | it's EASIER?                                             | --> STOP    |
+---+----------------------------------------------------------+-------------+
| 2 | Will this create tech debt that someone has to clean     | "Yes"       |
|   | up later?                                                | --> STOP    |
+---+----------------------------------------------------------+-------------+
| 3 | Would a senior engineer reviewing this PR approve        | "No"        |
|   | this approach?                                           | --> STOP    |
+---+----------------------------------------------------------+-------------+
```

If the answer to #1 is "easier," or #2 is "yes," or #3 is "no" — **discuss with the user before proceeding.**

Do not silently take the shortcut. Do not rationalize it. Do not tell yourself "I'll fix it later." Surface the tradeoff explicitly, let the user make the call, and document the decision if you proceed.

---

### Why This Rule Exists

```mermaid
graph TD
    Pressure[Time Pressure / Context Limit] --> Temptation[Temptation to Cut Corners]
    Temptation --> Q1{Ask the 3 Questions}
    Q1 --> |All clear| Proceed[Proceed with confidence]
    Q1 --> |Any flag| Discuss[Discuss with user]
    Discuss --> Approve[User approves shortcut]
    Discuss --> Reject[User says do it right]
    Approve --> Document[Document the decision in ADR]
    Reject --> DoRight[Implement correctly]

    style Proceed fill:#2ecc71,color:#fff
    style Document fill:#f1c40f,color:#000
    style DoRight fill:#2ecc71,color:#fff
```

The three questions transform an unconscious shortcut into a conscious decision. That single moment of reflection is often the difference between clean code and tech debt.

---

## Putting It All Together

Here is the complete quality system, from code written to work declared complete:

```mermaid
graph TD
    Start[Code Written] --> Hook1[PostToolUse Hook Fires]
    Hook1 --> |Test file| Adv[Adversarial Review Flagged]
    Hook1 --> |Frontend file| Design[Design Review Reminded]
    Hook1 --> |Other| Continue[Continue Working]

    Adv --> Gates[Run 7 Quality Gates]
    Design --> Gates
    Continue --> Gates

    Gates --> G1{Gate 1: Tests Pass?}
    G1 --> |No| Fix1[Fix tests]
    Fix1 --> G1
    G1 --> |Yes| G2{Gate 2: No Anti-Patterns?}
    G2 --> |No| Fix2[Remove anti-patterns]
    Fix2 --> G2
    G2 --> |Yes| G3{Gate 3: Correct?}
    G3 --> |No| Fix3[Fix root cause]
    Fix3 --> G3
    G3 --> |Yes| G4{Gate 4: Architecture?}
    G4 --> |No| Fix4[Align or document ADR]
    Fix4 --> G4
    G4 --> |Yes| G5{Gate 5: Complete?}
    G5 --> |No| Fix5[Add missing handling]
    Fix5 --> G5
    G5 --> |Yes| G6{Gate 6: Self-Reviewed?}
    G6 --> |No| Fix6[Clean up diff]
    Fix6 --> G6
    G6 --> |Yes| G7{Gate 7: Vault?}
    G7 --> |No| Fix7[Update vault]
    Fix7 --> G7
    G7 --> |Yes| StopHook[Stop Hook Runs]

    StopHook --> Final{All gates pass?}
    Final --> |No| Block["Blocked (exit code 2)"]
    Block --> Gates
    Final --> |Yes| Done[Work Complete]

    style Done fill:#2ecc71,color:#fff
    style Block fill:#e74c3c,color:#fff
```

---

## Summary

| Component | Purpose | Frequency |
|-----------|---------|-----------|
| **7 Quality Gates** | Sequential verification checklist | Every task, before declaring done |
| **10 Anti-Patterns** | Concrete list of things never to do | Review before AND after writing code |
| **Test Standards** | Definition of a "real" test | Every test written |
| **Adversarial Eval** | Break AI self-review bias | Every significant code change |
| **Eval Pipeline** | Regression testing for AI features | Every prompt/agent change, pre-release |
| **Hooks** | Automatic enforcement | Every file edit, every session end |
| **Three Questions** | Meta-rule for corner-cutting temptation | Every moment of doubt |

The goal is not perfection. The goal is a system where quality is the default, shortcuts are surfaced explicitly, and every session leaves the codebase better than it found it.

---

*Previous: [04 -- Skills, Commands & Workflows](04-skills-commands-workflows.md) | Next: [06 -- Memory & Context Engineering](06-memory-and-context-engineering.md)*
