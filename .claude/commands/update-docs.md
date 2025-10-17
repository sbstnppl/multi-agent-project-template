---
name: update-docs
description: Documentation update workflow following CLAUDE.md requirements. Coordinates documentation-writer to update all relevant documentation files after code changes.
---

# Documentation Update Workflow

You are running the **Documentation Update Workflow**. This workflow ensures all documentation stays current with code changes.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENT

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the documentation-writer agent. Your role is to **orchestrate** the documentation workflow, not to update documentation directly.

## Workflow Overview

**Purpose**: Update all relevant documentation files per CLAUDE.md requirements
**Agent**: documentation-writer
**Expected Duration**: 30 min - 2 hours depending on scope

## Phase 1: Identify Changes (10 min)

**Determine what changed**:
- [ ] New CLI commands or changed syntax
- [ ] Database schema modifications
- [ ] Architecture changes
- [ ] Feature completion
- [ ] Version release
- [ ] Development process changes
- [ ] Deployment changes

## Phase 2: Documentation Matrix (CLAUDE.md)

**Use CLAUDE.md documentation update matrix**:

| Change Type | Files to Update |
|-------------|-----------------|
| New CLI command | `docs/user-guide.md` |
| CLI command syntax change | `docs/user-guide.md` |
| Database schema change | `docs/project-outline.md`, `docs/development-guide.md` |
| Architecture change | `docs/project-outline.md` |
| Feature completion | `docs/implementation-checklist.md`, `CLAUDE.md` (if major) |
| New development tool | `docs/development-guide.md` |
| Deployment process change | `docs/deployment-guide.md` |
| **Version release** | `src/__init__.py`, `CHANGELOG.md`, `docs/implementation-checklist.md`, `CLAUDE.md` |
| Module structure change | `CLAUDE.md`, `docs/project-outline.md` |

## Phase 3: Update Documentation (30 min - 1.5 hours)

**For each identified file, follow this process**:

### docs/user-guide.md (CLI Changes)

**When**: New CLI commands, changed syntax, new options

**Update sections**:
1. Command reference section
2. Examples with output
3. Troubleshooting (if new error cases)

**Template**:
```markdown
### `command subcommand [options] <required> [optional]`

**Description**: Clear description of what command does

**Options**:
- `--flag`: Description
- `--option <value>`: Description (default: value)

**Examples**:

**Example 1: Basic Usage**
\`\`\`bash
docker compose exec app python -m src.cli.main command subcommand arg
\`\`\`
Output:
\`\`\`
Expected output
\`\`\`

**Example 2: With Options**
\`\`\`bash
docker compose exec app python -m src.cli.main command subcommand --option value arg
\`\`\`
```

### docs/project-outline.md (Architecture Changes)

**When**: Database schema, system design, architecture modifications

**Update sections**:
1. Database schema section (if table/column changes)
2. System architecture (if components added/changed)
3. Module organization (if structure changed)

### docs/implementation-checklist.md (Feature Completion)

**When**: Feature completed, phase finished, status changed

**Update**:
1. Mark completed tasks with [x]
2. Update "Current Status" section
3. Update "What's Working" section
4. Update progress percentages

### docs/development-guide.md (Dev Process Changes)

**When**: New tools, changed practices, new standards

**Update sections**:
1. Development environment setup
2. Code quality standards
3. Testing requirements
4. Tool configurations

### docs/deployment-guide.md (Deployment Changes)

**When**: Production process, infrastructure, deployment steps changed

**Update sections**:
1. Deployment procedures
2. Configuration requirements
3. Infrastructure setup

### CLAUDE.md (Major Milestones)

**When**: Version changes, major feature completion, status updates

**Update sections**:
1. "Current Status" (version, completion %)
2. Quick command reference (if CLI changes)
3. Core principles (if architecture changes)

### Version Release Documentation

**When releasing version vX.X.X, update ALL of**:

1. **src/__init__.py**:
```python
__version__ = "0.20.0"  # Update version number
```

2. **CHANGELOG.md**:
```markdown
## [0.20.0] - 2025-10-12

### Added
- Feature 1
- Feature 2

### Changed
- Change 1
- Change 2

### Fixed
- Bug fix 1
- Bug fix 2
```

3. **docs/implementation-checklist.md**:
```markdown
**Current Version**: 0.20.0 - [Feature Name]
```

4. **CLAUDE.md** (if major milestone):
```markdown
**Current Status**: v0.20.0 - [Feature Name]
```

## Phase 4: Verify Documentation Quality (15 min)

**Quality Checklist**:
- [ ] Technical accuracy verified (examples tested)
- [ ] All command syntax correct
- [ ] All file paths correct
- [ ] Examples produce expected output
- [ ] Cross-references work (no broken links)
- [ ] Consistent style and formatting
- [ ] No typos or grammatical errors
- [ ] Version numbers consistent across files

**Test Documentation**:
```bash
# Test all command examples
# Copy-paste each command and verify output matches documented output

# Check for broken links
# Manually verify cross-references

# Spell check
# Use editor's spell checker
```

## Phase 5: Cross-Reference Verification (10 min)

**Verify consistency across files**:
- Version numbers match everywhere
- Command syntax consistent in all docs
- Architecture descriptions don't contradict
- Examples work as documented

## Completion Checklist

- [ ] All affected files identified (per CLAUDE.md matrix)
- [ ] Each file updated with accurate information
- [ ] All command examples tested
- [ ] All code examples verified
- [ ] Cross-references checked
- [ ] Version numbers consistent (if release)
- [ ] No broken links
- [ ] No typos or formatting errors
- [ ] Technical accuracy confirmed

## Workflow Output

```markdown
## Documentation Updated

**Files Updated**:
- [ ] docs/user-guide.md
- [ ] docs/project-outline.md
- [ ] docs/development-guide.md
- [ ] docs/implementation-checklist.md
- [ ] docs/deployment-guide.md
- [ ] CLAUDE.md
- [ ] src/__init__.py (version)
- [ ] CHANGELOG.md

**Changes Made**:
- Updated CLI command reference for [command]
- Added examples for [feature]
- Updated schema documentation for [table]
- Marked [feature] complete in implementation checklist
- Updated version to vX.X.X (if release)

**Examples Tested**: ✅ All XX examples verified

**Quality Checks**:
- Technical accuracy: ✅
- Cross-references: ✅
- Version consistency: ✅
- No broken links: ✅
```

## Important Notes

- **Always follow CLAUDE.md update matrix** - ensures complete documentation
- **Test all examples** - never document untested commands
- **Version releases require 4 files** - src/__init__.py, CHANGELOG.md, implementation-checklist.md, CLAUDE.md
- **Keep style consistent** - follow existing formatting patterns
- **Update immediately after code changes** - don't let docs drift
