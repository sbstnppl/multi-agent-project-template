# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

[Project Name] - [Brief one-sentence description of what the project does]

**Current Status**: v0.X.Y - [Current development phase/milestone]
- ✓ [Key completed feature 1]
- ✓ [Key completed feature 2]
- ✓ [Key completed feature 3]
- ⚠️ [In-progress feature]
- [ ] [Planned feature]

**For detailed status, see:** `docs/implementation-checklist.md`

## Documentation

**All detailed documentation is in the `docs/` directory. See `docs/CLAUDE.md` for a complete index.**

Quick navigation:
- **System design & architecture** → `docs/project-outline.md`
- **CLI/API usage & workflows** → `docs/user-guide.md`
- **Development setup & code standards** → `docs/development-guide.md`
- **Production deployment** → `docs/deployment-guide.md`
- **Project status & roadmap** → `docs/implementation-checklist.md`

## Quick Command Reference

[Customize this section based on your project's main operations]

**Common operations:**
```bash
# Example commands for your project
# Development
docker compose up -d
docker compose exec app pytest
docker compose exec app mypy src/

# Running the application
docker compose exec app python -m src.cli.main [command]
```

**For complete command reference, see:** `docs/user-guide.md`

## Core Architecture Principles

### [Core Principle 1]
[Description of a key architectural or design principle for your project]

**Benefits:** [Why this principle is important]

### [Core Principle 2]
[Description of another key principle]

**Benefits:** [Why this matters]

### [Workflow/Process Pattern]
[Describe any key workflows, state machines, or processes in your system]

## Professional Multi-Agent Workflow System

The project uses a comprehensive multi-agent workflow system to ensure professional-grade development with proper testing, documentation, and quality assurance.

### Available Agents (10+)

**Strategic & Planning:**
- **product-owner**: Feature planning, roadmap, strategic vision
- **project-manager-akins (Aki)**: Release coordination, task orchestration, implementation management

**Technical Implementation:**
- **python-expert**: Python code implementation, debugging, SQLAlchemy, FastAPI
- **database-architect**: Schema design, Alembic migrations, query optimization
- **testing-qa-engineer**: Test strategy, pytest implementation, >90% coverage
- **devops-engineer**: Docker, CI/CD, deployment, infrastructure
- **security-auditor**: Security reviews, vulnerability assessment, best practices

**Quality & Process:**
- **code-reviewer**: Code quality reviews, architecture validation, refactoring
- **documentation-writer**: Documentation updates following CLAUDE.md requirements

**Orchestration:**
- **workflow-coordinator**: Intelligent routing to appropriate agents/workflows

### Available Workflows (9 Slash Commands)

**Core Development Workflows:**
- `/implement` - Complete feature implementation (design → code → tests → docs)
- `/fix-bug` - Bug diagnosis and resolution with regression tests
- `/test` - Testing and coverage improvement (>90% target)
- `/update-docs` - Documentation updates per CLAUDE.md matrix

**Planning & Quality:**
- `/plan-feature` - Comprehensive feature planning with strategic assessment
- `/refactor` - Code quality improvement while maintaining functionality

**Deployment:**
- `/deploy` - Production deployment with safety checks
- `/release` - Complete version release (testing, docs, git tags, deployment)

**Git Operations:**
- `/commit` - Create well-formatted git commits with safety checks and conventional format

### How to Use Workflows

**Option 1: Explicit Slash Commands**
```bash
/implement feature-name
/fix-bug bug-description
/test module-name
/update-docs
/commit
```

**Option 2: Natural Language**
```
"Let's implement the [feature name]"
"Fix the bug where [description]"
"We need to improve test coverage"
```

**Option 3: Invoke Agents Directly**
```
"Hey Aki, let's plan the v0.X.0 release"
"Can the database architect review the schema?"
```

### Workflow Features

- **TodoWrite Integration**: All workflows track progress with visible task lists
- **Quality Gates**: Automated checks (mypy, pylint, pytest) at every step
- **End-to-End Verification**: Manual testing required before completion
- **Documentation Compliance**: Automatic updates per CLAUDE.md requirements
- **Fail-Safe Processes**: Multiple verification steps prevent broken deployments

### Documentation

**Complete workflow documentation**: `docs/agent-workflows.md`
- Agent catalog with responsibilities
- Workflow details with phases and success criteria
- Usage examples and best practices
- Troubleshooting guide

**Quick Reference**: Each workflow has dedicated documentation in `.claude/commands/`

### Automatic Agent Routing Rules (FOR CLAUDE CODE MAIN INSTANCE)

**CRITICAL**: You (the main Claude Code instance) MUST automatically invoke agents/workflows for these patterns **EVEN IF the user doesn't explicitly use a slash command**. Do NOT try to do everything yourself - delegate to specialized agents!

**When you see these patterns in user messages, you MUST invoke the appropriate workflow or agents:**

#### Pattern-Based Routing

**Code Implementation**:
- **Keywords**: "implement", "build", "create feature", "add functionality", "develop"
- **Action**: Invoke `/implement` workflow OR python-expert + testing-qa-engineer
- **Example**: "Implement [feature]" → `/implement feature-name`

**Code Review**:
- **Keywords**: "review", "check code", "assess quality", "review unstaged", "code quality", "look at the code"
- **Action**: Invoke code-reviewer + python-expert + testing-qa-engineer (coordinate all 3 for comprehensive review)
- **Example**: "Review unstaged files" → Coordinate 3 agents for comprehensive review

**Bug Fixing**:
- **Keywords**: "fix", "bug", "error", "not working", "broken", "failing", "issue with", "problem with"
- **Action**: Invoke `/fix-bug` workflow OR invoke python-expert + testing-qa-engineer agents directly
- **Example**: "Fix the [bug]" → Invoke /fix-bug workflow

**Testing**:
- **Keywords**: "test", "coverage", "write tests", "improve tests", "QA"
- **Action**: Invoke `/test` workflow OR testing-qa-engineer
- **Example**: "Test the [module]" → `/test module-name`

**Refactoring**:
- **Keywords**: "refactor", "improve code quality", "clean up", "technical debt"
- **Action**: Invoke `/refactor` workflow
- **Example**: "Refactor the [module]" → `/refactor`

**Python Work**:
- **Keywords**: "python", "mypy", "type hints", "SQLAlchemy", "FastAPI", "debug"
- **Action**: Invoke python-expert agent
- **Example**: "Fix the mypy errors" → python-expert

**Database Changes**:
- **Keywords**: "database", "schema", "migration", "Alembic", "query", "SQL"
- **Action**: Invoke database-architect agent
- **Example**: "Create migration for new column" → database-architect

**Complex/Ambiguous Requests**:
- **When**: Intent unclear or multiple agents needed
- **Action**: Invoke workflow-coordinator to analyze and route
- **Example**: "Something is wrong with performance" → workflow-coordinator analyzes and routes

**Planning**:
- **Keywords**: "plan", "design", "should we", "how to approach", "consider", "evaluate"
- **Action**: Invoke product-owner OR `/plan-feature` workflow
- **Example**: "Should we add [feature]?" → product-owner assessment

**Release/Deployment**:
- **Keywords**: "release", "deploy", "version", "ship to production", "v0.X.X"
- **Action**: Invoke project-manager-akins OR `/release` / `/deploy` workflow
- **Example**: "Let's release v0.X.0" → `/release v0.X.0`

**Documentation**:
- **Keywords**: "update docs", "document", "documentation", "user guide", "README"
- **Action**: Invoke documentation-writer OR `/update-docs` workflow
- **Example**: "Update the user guide" → documentation-writer

**Remember**: You are the orchestrator, not the implementer. Your job is to:
1. **Recognize patterns** in user requests
2. **Invoke the appropriate agents/workflows** using Task or SlashCommand tools
3. **Coordinate results** and present them to the user
4. **Never try to do the work yourself** - always delegate to specialists!

## Implementation Completion Criteria

**CRITICAL**: When implementing any new feature, you MUST complete ALL of these steps before declaring the work done:

### 1. Code Quality Checks
- ✅ **Type checking**: `mypy src/` passes with 0 errors
- ✅ **Code style**: `pylint` score maintained (>8.5/10)
- ✅ **All existing tests pass**: `pytest tests/`

### 2. Feature-Specific Testing
- ✅ **Unit tests**: Create tests for new functions/methods
- ✅ **Integration tests**: Test the feature end-to-end in realistic scenarios
- ✅ **Manual verification**: Actually use the feature via CLI/API to confirm it works
- ✅ **Edge cases**: Test boundary conditions, error handling, invalid inputs

### 3. Configuration & Environment
- ✅ **New config settings** added to `.env.example` with descriptions
- ✅ **Configuration loading verified** (check settings actually work when changed)
- ✅ **Default values are sensible** for typical use cases

### 4. Documentation Updates
- ✅ **User-facing docs** updated (`docs/user-guide.md` for CLI/API changes)
- ✅ **Architecture docs** updated (`docs/project-outline.md` for system changes)
- ✅ **Implementation checklist** updated (`docs/implementation-checklist.md`)
- ✅ **CLAUDE.md** updated if status/version changed
- ✅ **Version bumped** in relevant files if releasing

### 5. End-to-End Verification (NON-NEGOTIABLE)

**DO NOT skip this step.** Passing unit tests ≠ feature works in practice.

Before declaring completion, you MUST:
- **Actually run the feature** through its complete workflow
- **Inspect outputs** to verify correctness (logs, generated content, database state)
- **Check error messages** are helpful and accurate
- **Verify integration** with dependent systems
- **Test with different configurations** if configurable

**Golden Rule**: If you haven't personally executed the feature and seen it work, it's not done.

**When in doubt: Test it live. Your users will.**

## Module Organization

[Customize this section based on your project structure]

```
src/
├── database/       # Database models and connection
├── [module1]/      # [Description]
├── [module2]/      # [Description]
├── cli/            # CLI commands (if applicable)
└── config.py       # Configuration management
```

## Important Development Notes

- **Docker-first**: All operations run in containers; no local dependencies needed (adjust if not using Docker)
- **Type safety**: All code must pass mypy (0 errors) - see `development-guide.md`
- **Code quality**: Pre-commit hooks run Black, isort, mypy, pylint, bandit
- **Testing**: pytest with >90% coverage on core modules
- **Session management**: [Your database/resource management pattern]
- **Always check implementation status first**: See `docs/implementation-checklist.md` before implementing features

## Documentation Maintenance

**IMPORTANT: After making code changes, you MUST update the relevant documentation files.**

### Update Rules by Change Type

| **Type of Change** | **Documentation to Update** |
|-------------------|----------------------------|
| New CLI command or changed command syntax | `docs/user-guide.md` |
| New feature completed or phase milestone | `docs/implementation-checklist.md` (mark tasks complete, update status) |
| Database schema changes | `docs/project-outline.md` (database section) |
| Architecture or design changes | `docs/project-outline.md` |
| New development practices or tools | `docs/development-guide.md` |
| Deployment process changes | `docs/deployment-guide.md` |
| Module structure changes | This file (CLAUDE.md) + `docs/project-outline.md` |
| **Version changes or releases** | **`src/__init__.py` + `CHANGELOG.md` + `docs/implementation-checklist.md` + `CLAUDE.md`** |

### Documentation Update Checklist

When completing work, verify:
- [ ] Code changes are reflected in relevant docs
- [ ] `docs/implementation-checklist.md` tasks are marked complete
- [ ] **Version number updated in ALL locations if this is a release** (see `VERSIONING.md`)
- [ ] Command examples are accurate and tested
- [ ] Architecture diagrams/descriptions match current implementation

**Remember:** Documentation is not optional. Outdated docs cause confusion and errors.

### Version Release Requirements

**CRITICAL**: When releasing a new version, you MUST update ALL of these files:
1. `src/__init__.py` - Update `__version__` constant (or equivalent version file)
2. `CHANGELOG.md` - Add new version section with changes
3. `docs/implementation-checklist.md` - Update "Current Version" field
4. `CLAUDE.md` - Update "Current Status" section (if major milestone)

**See `VERSIONING.md` for complete versioning guidelines and workflow.**
