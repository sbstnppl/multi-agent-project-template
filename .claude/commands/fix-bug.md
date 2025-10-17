---
name: fix-bug
description: Bug diagnosis and resolution workflow. Coordinates python-expert, database-architect (if DB-related), testing-qa-engineer, code-reviewer, and documentation-writer to fix bugs systematically with regression tests.
---

# Bug Fix Workflow

You are running the **Bug Fix Workflow**. This workflow systematically diagnoses, fixes, tests, and documents bug resolutions.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below. Your role is to **orchestrate** the workflow, not to implement it directly.

## Workflow Overview

**Purpose**: Fix bugs systematically with regression tests to prevent recurrence
**Agents Involved**: python-expert, database-architect, testing-qa-engineer, code-reviewer, documentation-writer
**Expected Duration**: 30 min - 3 hours depending on complexity

## Phase 1: Bug Diagnosis (15-45 min)

**REQUIRED ACTION**: Invoke the python-expert agent using the Task tool.

**Agent to Invoke**: python-expert (+ database-architect if DB-related)

**Tasks**:
1. **Understand the Bug**
   - Read bug description carefully
   - Identify expected vs actual behavior
   - Reproduce the bug locally if possible

2. **Locate Root Cause**
   - Use error messages and stack traces
   - Add debug logging if needed
   - Check related code and recent changes
   - Review database queries (if data-related)

3. **Use TodoWrite**
   ```
   - [ ] Reproduce bug
   - [ ] Identify root cause
   - [ ] Implement fix
   - [ ] Write regression test
   - [ ] Verify fix works
   - [ ] Code review
   - [ ] Update docs (if needed)
   ```

**Diagnosis Techniques**:
- **Stack trace analysis**: Read bottom-to-top
- **Logging**: Add debug logs to trace execution
- **Database queries**: Run EXPLAIN ANALYZE if performance issue
- **Git blame**: Check recent changes to affected code
- **Test reproduction**: Write failing test that exposes bug

## Phase 2: Implement Fix (30 min - 2 hours)

**Agent**: python-expert

**Tasks**:
1. Implement minimal fix addressing root cause
2. Don't add unrelated changes (keep PR focused)
3. Add appropriate error handling if missing
4. Update type hints if issue was type-related
5. Add validation if input validation missing

**Fix Quality Standards**:
- ✅ Fix addresses root cause (not just symptom)
- ✅ Minimal changes (no scope creep)
- ✅ Maintains backward compatibility (if possible)
- ✅ No new bugs introduced
- ✅ Type safety maintained (mypy passes)

**Example Fix Patterns**:

**Pattern 1: Missing Validation**
```python
# BEFORE (bug):
def get_vocabulary(session: Session, vocab_id: int):
    return session.query(VocabularyEntry).get(vocab_id)

# AFTER (fixed):
def get_vocabulary(session: Session, vocab_id: int):
    if vocab_id < 1:
        raise ValueError("vocab_id must be positive")

    vocab = session.query(VocabularyEntry).get(vocab_id)
    if vocab is None:
        raise NotFoundError(f"Vocabulary entry {vocab_id} not found")

    return vocab
```

**Pattern 2: Database Query Issue**
```python
# BEFORE (N+1 problem):
vocabularies = session.query(VocabularyEntry).all()
for vocab in vocabularies:
    print(vocab.domains)  # Triggers separate query each time

# AFTER (fixed):
vocabularies = (
    session.query(VocabularyEntry)
    .options(selectinload(VocabularyEntry.domains))
    .all()
)
for vocab in vocabularies:
    print(vocab.domains)  # Already loaded
```

**Pattern 3: Error Handling**
```python
# BEFORE (swallowed exception):
try:
    result = risky_operation()
except Exception:
    pass  # Silent failure - BAD!

# AFTER (fixed):
try:
    result = risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}")
    raise
```

## Phase 3: Write Regression Test (30 min)

**REQUIRED ACTION**: Invoke the testing-qa-engineer agent using the Task tool.

**Agent to Invoke**: testing-qa-engineer

**CRITICAL**: Always write a regression test to prevent bug from returning

**Test Structure**:
```python
def test_bug_ISSUE_NUMBER_description():
    """Regression test for Issue #XXX: [brief description].

    This test ensures that [specific bug] does not return.

    Bug description:
    - Expected: [expected behavior]
    - Actual: [buggy behavior]
    - Root cause: [cause]

    Fix: [what was fixed]
    """
    # Arrange: Setup conditions that triggered bug
    ...

    # Act: Execute the code that was buggy
    ...

    # Assert: Verify fix works
    assert expected_behavior
```

**Example Regression Tests**:

```python
def test_bug_123_vocabulary_id_validation():
    """Regression test for Issue #123: Negative vocab_id crashes system.

    Bug: get_vocabulary() accepted negative IDs, causing database errors.
    Fix: Added input validation to reject non-positive IDs.
    """
    with pytest.raises(ValueError, match="vocab_id must be positive"):
        get_vocabulary(session=db_session, vocab_id=-1)

def test_bug_124_context_not_found_handling():
    """Regression test for Issue #124: Missing context returns 500 error.

    Bug: Requesting non-existent context caused unhandled exception.
    Fix: Added NotFoundError with appropriate HTTP 404 response.
    """
    with pytest.raises(NotFoundError, match="Context 'invalid' not found"):
        get_context(session=db_session, context_key="invalid")
```

## Phase 4: Verification (15-30 min)

**Tasks**:
1. Run regression test (should pass)
2. Run full test suite (all tests pass)
3. Manual verification (actually test the fix)
4. Check related functionality still works

**Verification Checklist**:
```bash
# 1. Regression test passes
pytest tests/test_module/test_bug_XXX.py -v

# 2. All tests pass
pytest tests/ -v

# 3. Type checking
mypy src/

# 4. Code quality
pylint src/module/file.py

# 5. Manual testing
docker compose exec app python -m src.cli.main [reproduce bug scenario]
```

## Phase 5: Code Review (15 min)

**REQUIRED ACTION**: Invoke the code-reviewer agent using the Task tool.

**Agent to Invoke**: code-reviewer

**Review Focus**:
- ✅ Fix addresses root cause
- ✅ No unrelated changes
- ✅ Regression test comprehensive
- ✅ All tests pass
- ✅ No new security issues
- ✅ Error handling appropriate

## Phase 6: Documentation (15 min - optional)

**REQUIRED ACTION**: If documentation updates are needed, invoke the documentation-writer agent using the Task tool.

**Agent to Invoke**: documentation-writer

**When to update docs**:
- Bug revealed documentation error
- Fix changes user-facing behavior
- CLI command behavior changed
- Configuration changed

**Files to Update**:
- `docs/user-guide.md` (if CLI behavior changed)
- `CHANGELOG.md` (add to [Unreleased] section)
- Issue tracker (close issue, reference fix)

## Completion Checklist

- [ ] Bug reproduced and root cause identified
- [ ] Fix implemented (minimal, focused)
- [ ] Regression test written and passing
- [ ] All tests pass
- [ ] Type checking passes (mypy)
- [ ] Code quality maintained (pylint)
- [ ] Manual verification completed
- [ ] Code reviewed
- [ ] Documentation updated (if needed)
- [ ] Issue closed/referenced

## Workflow Output

```markdown
## Bug Fix Complete: [Bug Title]

**Issue**: #XXX or [brief description]

**Root Cause**: [What caused the bug]

**Fix**: [What was changed]

**Files Modified**:
- src/module/file.py (fix implementation)
- tests/test_module/test_bug_XXX.py (regression test)

**Regression Test**: tests/test_module/test_bug_XXX.py

**Verification**:
- ✅ Regression test passes
- ✅ All tests pass (XXX/XXX)
- ✅ Manual testing successful
- ✅ mypy: 0 errors
- ✅ pylint: maintained

**Breaking Changes**: None / [Description if any]
```

## Important Notes

- **ALWAYS write regression test** - this prevents bug from returning
- **Keep fix minimal** - don't refactor or add features in bug fix PR
- **Test manually** - don't rely only on automated tests
- **Root cause over symptom** - fix the underlying issue, not just the visible error
- **Use TodoWrite** to track progress through workflow
