---
name: refactor
description: Code refactoring workflow. Coordinates code-reviewer, python-expert, and testing-qa-engineer to improve code quality while maintaining functionality.
---

# Refactoring Workflow

You are running the **Refactoring Workflow**. This workflow improves code quality, maintainability, and performance while ensuring functionality remains intact.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below. Your role is to **orchestrate** the refactoring workflow, not to refactor code directly.

## Workflow Overview

**Purpose**: Improve code quality without changing functionality
**Agents Involved**: code-reviewer, python-expert, testing-qa-engineer
**Expected Duration**: 1-4 hours depending on scope

## Phase 1: Assess Current State (30 min)

**Agent**: code-reviewer

**Analysis**:
1. **Identify Code Smells**
   - Long functions (>50 lines)
   - High cyclomatic complexity (>10)
   - Duplicate code
   - Unclear names
   - Mixed concerns
   - Tight coupling
   - Poor error handling

2. **Review Metrics**
   ```bash
   # Complexity analysis
   docker compose exec app pylint src/module/ --reports=y

   # Type coverage
   docker compose exec app mypy src/module/
   ```

3. **Prioritize Issues**
   - Critical: Security, bugs, major maintainability issues
   - High: Code smells affecting readability
   - Medium: Nice-to-have improvements
   - Low: Cosmetic changes

**Output**: Refactoring plan with priorities

## Phase 2: Ensure Test Coverage (30 min)

**Agent**: testing-qa-engineer

**CRITICAL**: Verify comprehensive tests exist BEFORE refactoring

**Tasks**:
1. Check current test coverage
   ```bash
   docker compose exec app pytest --cov=src/module tests/test_module/ --cov-report=term-missing
   ```

2. Write missing tests if coverage <90%
3. Verify all tests pass
4. Create baseline (all tests green)

**Safety Net**: Tests ensure refactoring doesn't break functionality

## Phase 3: Incremental Refactoring (1-3 hours)

**Agent**: python-expert

**Refactoring Techniques**:

### 1. Extract Function
```python
# BEFORE: Long function
def process_vocabulary(entry):
    # 50+ lines of code doing multiple things
    ...

# AFTER: Extracted functions
def process_vocabulary(entry):
    validated_entry = validate_entry(entry)
    enriched_entry = enrich_with_metadata(validated_entry)
    persisted_entry = save_to_database(enriched_entry)
    return persisted_entry

def validate_entry(entry): ...
def enrich_with_metadata(entry): ...
def save_to_database(entry): ...
```

### 2. Rename for Clarity
```python
# BEFORE: Unclear names
def p(d, s):
    r = []
    for i in d:
        if i['s'] == 'new':
            r.append(i)
    return r

# AFTER: Clear names
def get_new_vocabulary(entries, session):
    new_entries = []
    for entry in entries:
        if entry.status == VocabStatus.NEW:
            new_entries.append(entry)
    return new_entries
```

### 3. Extract Class
```python
# BEFORE: Related data and functions scattered
def calculate_next_review(entry): ...
def update_review_count(entry): ...
def check_if_due(entry): ...

# AFTER: Cohesive class
class SpacedRepetitionScheduler:
    def calculate_next_review(self, entry): ...
    def update_review_count(self, entry): ...
    def is_due_for_review(self, entry): ...
```

### 4. Replace Conditional with Polymorphism
```python
# BEFORE: Complex conditionals
def process_entry(entry):
    if entry.type == "word":
        # Word processing logic
    elif entry.type == "phrasal_verb":
        # Phrasal verb logic
    elif entry.type == "idiom":
        # Idiom logic

# AFTER: Strategy pattern
class WordProcessor: ...
class PhrasalVerbProcessor: ...
class IdiomProcessor: ...

def process_entry(entry, processor):
    return processor.process(entry)
```

### 5. Introduce Parameter Object
```python
# BEFORE: Long parameter list
def create_vocabulary(
    word, pos, meaning_id, definition, example,
    difficulty, status, domains, contexts, ...
):
    ...

# AFTER: Parameter object
class VocabularyData:
    word: str
    pos: str
    meaning_id: str
    ...

def create_vocabulary(data: VocabularyData):
    ...
```

### 6. Simplify Conditional Logic
```python
# BEFORE: Complex nested conditions
if entry:
    if entry.status:
        if entry.status == "new":
            if entry.times_reviewed == 0:
                return True
return False

# AFTER: Early returns
if not entry or not entry.status:
    return False

if entry.status != "new":
    return False

return entry.times_reviewed == 0
```

## Refactoring Process

**For each refactoring**:
1. **Run tests** (ensure green)
2. **Make small change** (one refactoring at a time)
3. **Run tests** (ensure still green)
4. **Commit** (with clear message)
5. **Repeat**

**Golden Rule**: Keep tests green at all times

## Phase 4: Continuous Verification (Throughout)

**After each change**:
```bash
# Run tests
docker compose exec app pytest tests/test_module/ -v

# Type checking
docker compose exec app mypy src/module/

# Code quality
docker compose exec app pylint src/module/
```

**If tests fail**: Revert change and try different approach

## Phase 5: Final Review (30 min)

**Agent**: code-reviewer

**Verify improvements**:
- ✅ Code more readable
- ✅ Functions shorter and focused
- ✅ Names clearer
- ✅ Complexity reduced
- ✅ Duplication eliminated
- ✅ All tests still pass
- ✅ mypy passes
- ✅ pylint score improved

## Completion Checklist

- [ ] Initial code smells identified
- [ ] Test coverage verified (>90%)
- [ ] All tests passing before refactoring
- [ ] Refactoring performed incrementally
- [ ] Tests run after each change
- [ ] All tests still passing
- [ ] Code quality improved
- [ ] mypy passes
- [ ] pylint score improved
- [ ] No functionality changed
- [ ] Changes committed with clear messages

## Workflow Output

```markdown
## Refactoring Complete: [Module Name]

**Code Smells Addressed**:
- Long function → Extracted into 3 smaller functions
- Complex conditional → Simplified with early returns
- Duplicate code → Extracted to shared utility
- Unclear names → Renamed for clarity

**Metrics Improvement**:
- pylint: 8.5/10 → 9.2/10 (+0.7)
- Complexity: Reduced from 15 → 8
- Function length: Reduced from 80 → 30 lines
- Type coverage: 85% → 95%

**Files Modified**:
- src/module/file.py (refactored)
- tests/test_module/test_file.py (no changes, all pass)

**Quality Gates**:
- ✅ All tests pass (XXX/XXX)
- ✅ mypy: 0 errors
- ✅ pylint: 9.2/10
- ✅ Coverage maintained: 95%
- ✅ No functionality changed
```

## Important Notes

- **Tests first** - ensure comprehensive coverage before refactoring
- **Small steps** - one refactoring at a time
- **Keep tests green** - run after every change
- **Don't mix** - don't add features during refactoring
- **Commit frequently** - each logical change gets a commit
- **Use TodoWrite** - track refactoring tasks
