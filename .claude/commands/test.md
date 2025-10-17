---
name: test
description: Comprehensive testing and coverage improvement workflow. Coordinates testing-qa-engineer and python-expert to achieve >90% test coverage with high-quality unit and integration tests.
---

# Testing & QA Workflow

You are running the **Testing & QA Workflow**. This workflow creates comprehensive test suites and improves code coverage.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the testing-qa-engineer and python-expert agents. Your role is to **orchestrate** the testing workflow, not to write tests directly.

## Workflow Overview

**Purpose**: Achieve >90% test coverage with comprehensive, maintainable tests
**Agents Involved**: testing-qa-engineer, python-expert
**Expected Duration**: 1-4 hours depending on coverage gaps

## Phase 1: Coverage Analysis (15 min)

**REQUIRED ACTION**: Invoke the testing-qa-engineer agent using the Task tool.

**Agent to Invoke**: testing-qa-engineer

**Tasks**:
1. Generate current coverage report
2. Identify untested code paths
3. Prioritize critical paths for testing
4. Create test plan

**Commands**:
```bash
# Generate coverage report
docker compose exec app pytest --cov=src --cov-report=html --cov-report=term-missing

# View detailed HTML report
open htmlcov/index.html

# Check specific module
docker compose exec app pytest --cov=src/module tests/test_module/ --cov-report=term-missing
```

**Analysis Output**:
```
Priority testing areas (by criticality):
1. Core business logic (spaced repetition, vocabulary selection)
2. Data access layer (database operations)
3. API endpoints (if applicable)
4. Error handling paths
5. Edge cases and boundary conditions
```

## Phase 2: Test Strategy (15 min)

**REQUIRED ACTION**: Continue with the testing-qa-engineer agent to create test strategy.

**Agent to Invoke**: testing-qa-engineer

**Create test matrix**:
```markdown
| Module | Current Coverage | Target | Test Types Needed |
|--------|-----------------|--------|------------------|
| vocabulary/manager.py | 75% | 95% | Unit + Integration |
| story/generator.py | 60% | 90% | Unit + Mocked API |
| spaced_repetition.py | 85% | 95% | Unit + Edge Cases |
```

**Test Categories**:
- **Unit Tests**: Isolated component testing
- **Integration Tests**: Multi-component workflows
- **Edge Case Tests**: Boundary conditions
- **Error Path Tests**: Exception handling

## Phase 3: Implement Tests (1-3 hours)

**REQUIRED ACTION**: Invoke both testing-qa-engineer and python-expert agents to implement tests.

**Agents to Invoke**: python-expert (guided by testing-qa-engineer)

**Use TodoWrite to track**:
```
- [ ] Write unit tests for module A (target: 95%)
- [ ] Write integration tests for workflow B
- [ ] Test edge cases for function C
- [ ] Test error handling for function D
```

**Test Implementation Patterns**:

**1. Unit Test Pattern**:
```python
def test_function_name_scenario():
    """Test [function] [scenario] [expected outcome].

    Tests that [function_name] correctly [behavior description]
    when [conditions].
    """
    # Arrange: Setup test data
    test_data = create_test_data()

    # Act: Execute function
    result = function_under_test(test_data)

    # Assert: Verify expected outcome
    assert result == expected_value
    assert result.property == expected_property
```

**2. Integration Test Pattern**:
```python
def test_complete_workflow(db_session):
    """Test end-to-end workflow from A to Z.

    Verifies that [workflow description] works correctly
    across multiple components.
    """
    # Setup
    user = create_test_user()
    book = create_test_book(user_id=user.id)

    # Execute workflow
    chapter = generate_chapter(book_id=book.id, session=db_session)
    vocabulary = extract_vocabulary(chapter)

    # Verify all steps succeeded
    assert chapter.id is not None
    assert len(vocabulary) > 0
```

**3. Parametrized Test Pattern**:
```python
@pytest.mark.parametrize("input,expected", [
    (1, "one"),
    (2, "two"),
    (10, "ten"),
    (-1, ValueError),
])
def test_function_with_various_inputs(input, expected):
    """Test function with multiple input scenarios."""
    if isinstance(expected, type) and issubclass(expected, Exception):
        with pytest.raises(expected):
            function_under_test(input)
    else:
        assert function_under_test(input) == expected
```

**4. Error Handling Test Pattern**:
```python
def test_function_handles_invalid_input():
    """Test that function raises appropriate error for invalid input."""
    with pytest.raises(ValueError, match="Input must be positive"):
        function_under_test(input=-1)

def test_function_handles_missing_data(db_session):
    """Test graceful handling of missing database records."""
    with pytest.raises(NotFoundError, match="Record not found"):
        get_record(session=db_session, record_id=999999)
```

**5. Database Test Pattern**:
```python
def test_database_operation(db_session):
    """Test database operation with proper session management."""
    # Create test data
    entry = VocabularyEntry(word_base="test", ...)
    db_session.add(entry)
    db_session.commit()

    # Verify persistence
    retrieved = db_session.query(VocabularyEntry)\
        .filter_by(word_base="test").first()

    assert retrieved is not None
    assert retrieved.word_base == "test"
```

## Phase 4: Fixture Design (30 min)

**Create reusable test fixtures**:

```python
# tests/conftest.py

@pytest.fixture(scope="session")
def session_factory():
    """Create database session factory (once per test session)."""
    engine = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(engine)
    return sessionmaker(bind=engine)

@pytest.fixture
def db_session(session_factory):
    """Provide clean database session for each test."""
    session = session_factory()
    yield session
    session.rollback()
    session.close()

@pytest.fixture
def sample_vocabulary(db_session):
    """Provide sample vocabulary entries."""
    entries = [
        VocabularyEntry(word_base="run", pos="verb", ...),
        VocabularyEntry(word_base="walk", pos="verb", ...),
    ]
    db_session.add_all(entries)
    db_session.commit()
    return entries

@pytest.fixture
def sample_book(db_session):
    """Provide sample book for testing."""
    book = Book(title="Test Book", genre="LitRPG", ...)
    db_session.add(book)
    db_session.commit()
    return book
```

## Phase 5: Coverage Verification (15 min)

**Run tests and verify coverage**:

```bash
# Run all tests with coverage
docker compose exec app pytest --cov=src --cov-report=term-missing

# Check if target achieved
# Target: >90% for core modules
# - vocabulary/: >95%
# - story/: >90%
# - database/models.py: >95%
```

**Coverage Report Analysis**:
```
src/vocabulary/manager.py          95%   (target: >90%)  ✅
src/vocabulary/spaced_repetition.py 92%   (target: >90%)  ✅
src/story/generator.py             88%   (target: >90%)  ⚠️  Need 2% more
src/database/models.py             97%   (target: >95%)  ✅
```

## Phase 6: Test Quality Review (15 min)

**Review test quality**:
- ✅ Tests are independent (don't depend on order)
- ✅ Tests are repeatable (same result every time)
- ✅ Tests are fast (<1s for unit tests)
- ✅ Test names are descriptive
- ✅ Assertions are clear and specific
- ✅ Fixtures are reusable
- ✅ No code duplication in tests

## Completion Checklist

- [ ] Coverage analysis completed
- [ ] Test strategy created
- [ ] Unit tests implemented
- [ ] Integration tests implemented
- [ ] Edge case tests implemented
- [ ] Error handling tests implemented
- [ ] Fixtures created for reusability
- [ ] All tests pass
- [ ] Coverage target achieved (>90%)
- [ ] Test quality reviewed

## Workflow Output

```markdown
## Testing Complete: [Module/Feature Name]

**Coverage Achieved**:
- Previous: XX%
- Current: YY%
- Improvement: +ZZ%

**Tests Added**:
- XX unit tests
- YY integration tests
- ZZ edge case tests
- AA error handling tests

**Coverage by Module**:
| Module | Coverage | Status |
|--------|----------|--------|
| module1 | 95% | ✅ |
| module2 | 92% | ✅ |
| module3 | 88% | ⚠️ |

**Test Execution**:
- Total tests: XXX
- Passed: XXX
- Failed: 0
- Duration: X.XXs

**Quality Metrics**:
- All tests independent: ✅
- All tests repeatable: ✅
- Average test duration: <1s ✅
- Fixtures reusable: ✅
```

## Important Notes

- **Prioritize critical paths** - focus on business logic first
- **Write maintainable tests** - clear names, good fixtures
- **Don't chase 100% coverage** - focus on meaningful tests
- **Use TodoWrite** to track testing progress
- **Run tests frequently** - don't wait until all written
