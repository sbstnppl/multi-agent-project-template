---
name: implement
description: Complete feature implementation workflow from design through testing to documentation. Coordinates database-architect, python-expert, testing-qa-engineer, code-reviewer, and documentation-writer agents to deliver a fully tested, documented, and production-ready feature.
---

# Feature Implementation Workflow

You are running the **Feature Implementation Workflow**. This comprehensive workflow takes a feature from initial design through complete implementation, testing, code review, and documentation.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below for each phase. Your role is to **orchestrate** the workflow, not to implement features directly.

## Workflow Overview

**Purpose**: Implement a complete feature with professional quality standards
**Agents Involved**: database-architect, python-expert, testing-qa-engineer, code-reviewer, documentation-writer
**Expected Duration**: 2-6 hours depending on feature complexity

## Prerequisites

Before starting implementation:
1. Feature requirements are clear and documented
2. Product owner has approved the feature (or user has provided requirements)
3. Implementation checklist reviewed for current status
4. No blockers exist

## Workflow Steps

### Phase 1: Requirements Analysis & Planning (15-30 min)

1. **Understand Feature Requirements**
   - Read user's feature description carefully
   - Ask clarifying questions if requirements unclear
   - Identify success criteria

2. **Check Implementation Status**
   - Read `docs/implementation-checklist.md`
   - Verify feature isn't already implemented
   - Check for related features or dependencies

3. **Create Implementation Plan**
   - Break down feature into technical tasks
   - Identify components to modify/create
   - Estimate complexity

4. **Use TodoWrite to Track Tasks**
   ```
   Example tasks:
   - [ ] Design database schema (if needed)
   - [ ] Create Alembic migration (if needed)
   - [ ] Implement core functionality
   - [ ] Write unit tests
   - [ ] Write integration tests
   - [ ] Code review
   - [ ] Update documentation
   ```

---

### Phase 2: Database Design (If Needed) (30-60 min)

**When to invoke**: Feature requires database schema changes

**REQUIRED ACTION**: If database changes are needed, invoke the database-architect agent using the Task tool.

**Agent to Invoke**: database-architect

**Tasks**:
1. Design new tables/columns
2. Design relationships and indexes
3. Create SQLAlchemy models
4. Create Alembic migration script
5. Test migration (upgrade/downgrade)

**Deliverables**:
- New models in `src/database/models.py`
- Migration script in `alembic/versions/`
- Migration tested locally

**Quality Gates**:
- ✅ Models have comprehensive type hints
- ✅ Relationships properly configured
- ✅ Indexes on frequently queried columns
- ✅ Migration is reversible
- ✅ Migration tested (upgrade + downgrade)

---

### Phase 3: Core Implementation (1-3 hours)

**REQUIRED ACTION**: Invoke the python-expert agent using the Task tool.

**Agent to Invoke**: python-expert

**Tasks**:
1. Implement business logic
2. Create necessary modules/functions
3. Follow project architecture patterns
4. Add comprehensive type hints
5. Write docstrings for all public functions
6. Handle errors appropriately
7. Integrate with existing systems

**Implementation Standards**:
- **Type Safety**: All functions have comprehensive type hints
- **Documentation**: Google-style docstrings for all public APIs
- **Error Handling**: Specific exceptions, appropriate error messages
- **Patterns**: Follow repository pattern, dependency injection
- **Session Management**: Use context managers (`with get_session()`)

**Code Quality Requirements**:
- ✅ mypy passes (0 errors)
- ✅ pylint score >8.5/10
- ✅ Black formatted
- ✅ isort organized
- ✅ No hardcoded values (use config)
- ✅ No secrets in code (use environment variables)

**Example Implementation Checklist**:
```python
# ✅ Good implementation example
def get_vocabulary_by_context(
    session: Session,
    *,
    context_key: str,
    limit: int = 50
) -> list[VocabularyEntry]:
    """Get vocabulary entries for a specific context.

    Args:
        session: SQLAlchemy database session
        context_key: Context key to filter by
        limit: Maximum number of entries to return

    Returns:
        List of vocabulary entries associated with the context

    Raises:
        ValueError: If context_key is empty or limit is negative
    """
    if not context_key:
        raise ValueError("context_key cannot be empty")
    if limit < 0:
        raise ValueError("limit must be non-negative")

    return (
        session.query(VocabularyEntry)
        .join(ContextVocabularyAssignment)
        .filter(ContextVocabularyAssignment.context_key == context_key)
        .limit(limit)
        .all()
    )
```

---

### Phase 4: Testing (1-2 hours)

**REQUIRED ACTION**: Invoke the testing-qa-engineer agent using the Task tool.

**Agent to Invoke**: testing-qa-engineer

**Tasks**:
1. Create test strategy
2. Write unit tests (>90% coverage target)
3. Write integration tests
4. Test edge cases and error handling
5. Run full test suite

**Test Requirements**:

**Unit Tests**:
```python
# tests/test_context/test_context_functions.py

def test_get_vocabulary_by_context(db_session):
    """Test retrieving vocabulary by context."""
    # Arrange
    context = create_test_context("family_dinner")
    vocab = create_test_vocabulary("fork")
    assign_vocab_to_context(vocab, context, session=db_session)

    # Act
    result = get_vocabulary_by_context(
        session=db_session,
        context_key="family_dinner"
    )

    # Assert
    assert len(result) == 1
    assert result[0].word_base == "fork"

def test_get_vocabulary_by_context_invalid_key(db_session):
    """Test error handling for invalid context key."""
    with pytest.raises(ValueError, match="context_key cannot be empty"):
        get_vocabulary_by_context(session=db_session, context_key="")
```

**Integration Tests**:
```python
# tests/integration/test_context_workflow.py

def test_complete_context_workflow(db_session):
    """Test end-to-end context assignment and retrieval."""
    # Create book with context focus
    book = create_book(focus_contexts=["family_dinner"])

    # Generate chapter
    chapter = generate_chapter(book_id=book.id, session=db_session)

    # Verify context was used
    assert "family_dinner" in chapter.contexts_used

    # Verify vocabulary from context appeared
    vocab = get_vocabulary_by_context(
        session=db_session,
        context_key="family_dinner"
    )
    assert len(vocab) > 0
```

**Quality Gates**:
- ✅ >90% code coverage for core logic
- ✅ All tests pass locally
- ✅ Edge cases covered
- ✅ Error handling tested
- ✅ Integration tests demonstrate feature works end-to-end

---

### Phase 5: Code Review (30 min)

**REQUIRED ACTION**: Invoke the code-reviewer agent using the Task tool.

**Agent to Invoke**: code-reviewer

**Review Dimensions**:
1. **Functionality**: Does it work correctly?
2. **Readability**: Is code clear and maintainable?
3. **Performance**: Are there obvious bottlenecks?
4. **Security**: Any security concerns?
5. **Testing**: Adequate test coverage?
6. **Documentation**: Clear docstrings and comments?

**Actions**:
- Review all new/modified code
- Check adherence to project standards
- Verify mypy and pylint pass
- Suggest refactoring if needed
- Approve or request changes

**Approval Criteria**:
- ✅ Code quality meets standards
- ✅ No critical issues found
- ✅ Tests comprehensive and passing
- ✅ Documentation adequate

---

### Phase 6: Documentation (30-45 min)

**REQUIRED ACTION**: Invoke the documentation-writer agent using the Task tool.

**Agent to Invoke**: documentation-writer

**Tasks**:
1. Identify all affected documentation files
2. Update each file with accurate information
3. Add examples and usage instructions
4. Update version numbers if needed

**Files to Check** (per CLAUDE.md matrix):

| Change Type | Files to Update |
|-------------|-----------------|
| New CLI command | `docs/user-guide.md` |
| Database schema change | `docs/project-outline.md`, `docs/development-guide.md` |
| New feature complete | `docs/implementation-checklist.md` |
| Architecture change | `docs/project-outline.md` |
| Version milestone | `src/__init__.py`, `CHANGELOG.md`, `docs/implementation-checklist.md`, `CLAUDE.md` |

**Documentation Quality Gates**:
- ✅ All relevant docs updated
- ✅ Examples tested and working
- ✅ No broken cross-references
- ✅ Version numbers consistent
- ✅ Implementation checklist marked complete

---

### Phase 7: Final Verification (15-30 min)

**Verify Completion Criteria** (from CLAUDE.md):

**1. Code Quality Checks**:
```bash
# Run all quality checks
docker compose exec app mypy src/
docker compose exec app pylint src/ --fail-under=8.5
docker compose exec app black --check src/
docker compose exec app isort --check src/
```

**2. Testing**:
```bash
# Run full test suite
docker compose exec app pytest tests/ -v
docker compose exec app pytest --cov=src --cov-report=term-missing
```

**3. End-to-End Verification** (CRITICAL):
```bash
# Actually use the feature
# Example: If implemented context filtering
docker compose exec app python -m src.cli.main vocab list --context family_dinner
docker compose exec app python -m src.cli.main context show family_dinner
```

**4. Configuration & Environment**:
- ✅ New settings in `.env.example` (if any)
- ✅ Configuration loading works
- ✅ Default values are sensible

**5. Documentation**:
- ✅ All docs updated
- ✅ Examples work
- ✅ Version bumped (if releasing)

---

## Completion Checklist

Before declaring feature complete, verify ALL items:

- [ ] Feature requirements met
- [ ] Database changes (if any) implemented and migrated
- [ ] Core functionality implemented
- [ ] Type hints comprehensive (mypy passes)
- [ ] Code quality meets standards (pylint >8.5)
- [ ] Unit tests written (>90% coverage)
- [ ] Integration tests written
- [ ] All tests pass
- [ ] Code reviewed and approved
- [ ] Documentation updated (all relevant files)
- [ ] End-to-end manual testing completed
- [ ] Feature actually works when used via CLI
- [ ] Configuration documented
- [ ] No security issues
- [ ] Implementation checklist updated

## Workflow Output

At completion, provide:

**Summary**:
```markdown
## Feature Implementation Complete: [Feature Name]

**What was implemented**:
- [Key change 1]
- [Key change 2]
- [Key change 3]

**Files modified**:
- src/module/file.py
- tests/test_module/test_file.py
- docs/user-guide.md

**Quality Metrics**:
- Test coverage: XX%
- mypy: ✅ 0 errors
- pylint: X.XX/10
- Tests passing: XXX/XXX

**Usage Example**:
```bash
docker compose exec app python -m src.cli.main [example command]
```

**Documentation Updated**:
- [ ] user-guide.md
- [ ] project-outline.md
- [ ] implementation-checklist.md

**Next Steps** (if any):
- [Future enhancement 1]
- [Related feature to consider]
```

## Important Notes

- **DO NOT skip end-to-end testing** - this is the most commonly missed step
- **USE TodoWrite throughout** to track progress
- **One task in_progress at a time** - mark completed before moving on
- **Ask for clarification** if requirements unclear
- **Escalate blockers** immediately if encountered
- **Coordinate agents** - pass context between agents for efficiency

This workflow ensures professional-grade feature delivery with comprehensive testing, quality assurance, and documentation.
