---
name: release
description: Version release workflow. Coordinates project-manager-akins, testing-qa-engineer, security-auditor, documentation-writer, and devops-engineer for complete version releases.
---

# Release Workflow

You are running the **Release Workflow**. This comprehensive workflow prepares, tests, documents, and releases a new version.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below for each phase. Your role is to **orchestrate** the release workflow, not to perform the release tasks directly.

## Workflow Overview

**Purpose**: Release new version with complete testing, documentation, and deployment
**Agents Involved**: project-manager-akins, testing-qa-engineer, security-auditor, documentation-writer, devops-engineer
**Expected Duration**: 2-4 hours

## Phase 1: Release Readiness Assessment (30 min)

**Agent**: project-manager-akins

**Verify release criteria**:
```
- [ ] All planned features complete
- [ ] All tests passing (>90% coverage)
- [ ] No known critical bugs
- [ ] Documentation updated
- [ ] Security review completed
- [ ] Performance acceptable
- [ ] Migration path from previous version clear
- [ ] Breaking changes documented (if any)
```

**Read implementation checklist**:
```bash
# Check current status
cat docs/implementation-checklist.md | grep "Current Version"
cat docs/implementation-checklist.md | grep "What's Working"
```

## Phase 2: Version Number Selection

**Semantic Versioning (vMAJOR.MINOR.PATCH)**:

- **MAJOR**: Breaking changes (API changes, incompatible updates)
  - Example: v0.19.0 → v1.0.0 (major milestone)

- **MINOR**: New features (backward compatible)
  - Example: v0.19.0 → v0.20.0 (new feature added)

- **PATCH**: Bug fixes (backward compatible)
  - Example: v0.19.0 → v0.19.1 (bug fix)

**Current version**: Read from src/__init__.py
**New version**: [User specifies or suggest based on changes]

## Phase 3: Final Testing & QA (1 hour)

**Agent**: testing-qa-engineer

**Comprehensive testing**:
```bash
# 1. Full test suite
docker compose exec app pytest tests/ -v --cov=src --cov-report=html

# 2. Type checking
docker compose exec app mypy src/

# 3. Code quality
docker compose exec app pylint src/ --fail-under=8.5

# 4. Security scan
docker compose exec app bandit -r src/
docker compose exec app safety check
```

**Manual testing**:
- [ ] Test all major user workflows
- [ ] Verify all CLI commands work
- [ ] Test database migrations
- [ ] Test edge cases
- [ ] Verify error handling

## Phase 4: Security Audit (30 min)

**Agent**: security-auditor

**Pre-release security review**:
- [ ] No hardcoded secrets
- [ ] Dependencies scanned for vulnerabilities
- [ ] Authentication/authorization secure
- [ ] Input validation comprehensive
- [ ] Error messages don't leak info
- [ ] Logs don't contain secrets
- [ ] Security headers configured

```bash
# Security scans
docker compose exec app bandit -r src/
docker compose exec app safety check
```

## Phase 5: Documentation Updates (45 min)

**Agent**: documentation-writer

**CRITICAL**: Update ALL version-related files

### 5.1 Update Version Files

**1. src/__init__.py**:
```python
__version__ = "0.20.0"  # Update version
```

**2. CHANGELOG.md**:
```markdown
## [0.20.0] - 2025-10-12

### Added
- Feature 1: Description
- Feature 2: Description

### Changed
- Change 1: Description
- Change 2: Description

### Fixed
- Bug fix 1: Description
- Bug fix 2: Description

### Breaking Changes
- Breaking change 1 (if any)

### Migration Guide
- How to upgrade from v0.19.0
```

**3. docs/implementation-checklist.md**:
```markdown
**Current Version**: 0.20.0 - [Feature Name]
**Technical Completion**: ~XX%
```

**4. CLAUDE.md**:
```markdown
**Current Status**: v0.20.0 - [Feature Name]
```

### 5.2 Update Documentation Content

**Review and update if needed**:
- [ ] docs/user-guide.md (CLI changes)
- [ ] docs/project-outline.md (architecture changes)
- [ ] docs/development-guide.md (dev process changes)
- [ ] README.md (if needed)

## Phase 6: Create Release Artifacts (30 min)

**Agent**: devops-engineer

### 6.1 Git Tag and Commit

```bash
# 1. Commit version changes
git add src/__init__.py CHANGELOG.md docs/implementation-checklist.md CLAUDE.md
git commit -m "Release v0.20.0: [Feature Name]

- Update version to 0.20.0
- Update CHANGELOG.md with release notes
- Update documentation

Changes in this release:
- Feature 1
- Feature 2
- Bug fixes
"

# 2. Create git tag
git tag -a v0.20.0 -m "Release v0.20.0: [Feature Name]

Complete release notes in CHANGELOG.md
"

# 3. Push to repository
git push origin main
git push origin v0.20.0
```

### 6.2 Build Release Artifacts

**Docker Image**:
```bash
# Build production image
docker build -t story-learning:0.20.0 -t story-learning:latest .

# Tag for registry
docker tag story-learning:0.20.0 username/story-learning:0.20.0
docker tag story-learning:latest username/story-learning:latest

# Push to registry
docker push username/story-learning:0.20.0
docker push username/story-learning:latest
```

**Distribution Package** (if applicable):
```bash
# Build Python package
python -m build

# Upload to PyPI (if public)
python -m twine upload dist/*
```

## Phase 7: Deploy to Production (1 hour)

**Invoke /deploy workflow**

**Or manual deployment**:
```bash
# Follow deployment workflow
# See .claude/commands/deploy.md for full procedure
```

## Phase 8: Post-Release Activities (30 min)

### 8.1 Create GitHub Release

**On GitHub**:
1. Go to Releases
2. Click "Create a new release"
3. Select tag: v0.20.0
4. Title: "v0.20.0 - [Feature Name]"
5. Description: Copy from CHANGELOG.md
6. Attach any release artifacts
7. Publish release

### 8.2 Announce Release

**Communications**:
- [ ] Update project status board
- [ ] Notify team/stakeholders
- [ ] Post release notes (if public)
- [ ] Update documentation website (if applicable)

### 8.3 Monitor Post-Release

**For 24-48 hours**:
- [ ] Monitor error rates
- [ ] Check performance metrics
- [ ] Watch for user-reported issues
- [ ] Monitor resource usage
- [ ] Review logs for errors

## Rollback Plan

**If critical issues found**:

1. **Immediate**: Rollback deployment (see /deploy workflow)
2. **Create hotfix branch**: `git checkout -b hotfix/v0.20.1`
3. **Fix critical issue**
4. **Release patch version**: v0.20.1
5. **Deploy hotfix**

## Completion Checklist

- [ ] Release readiness verified
- [ ] Version number determined
- [ ] All tests passed
- [ ] Security audit completed
- [ ] All version files updated (4 files minimum)
- [ ] Documentation updated
- [ ] Git commit created
- [ ] Git tag created
- [ ] Code pushed to repository
- [ ] Release artifacts built
- [ ] Deployed to production
- [ ] GitHub release created
- [ ] Release announced
- [ ] Post-release monitoring active

## Workflow Output

```markdown
## Release Complete: v0.20.0 - [Feature Name]

**Release Date**: 2025-10-12
**Release Type**: Minor / Major / Patch

**Changes in This Release**:

### Added
- Feature 1
- Feature 2

### Changed
- Change 1
- Change 2

### Fixed
- Bug fix 1
- Bug fix 2

### Breaking Changes
- [None / List changes]

**Quality Metrics**:
- Tests: XXX/XXX passing (100%)
- Coverage: XX%
- mypy: 0 errors
- pylint: X.XX/10
- Security scan: ✅ No critical issues

**Release Artifacts**:
- Git tag: v0.20.0
- Docker image: username/story-learning:0.20.0
- GitHub release: https://github.com/user/repo/releases/tag/v0.20.0

**Deployment**:
- Status: ✅ Deployed to production
- Health: ✅ All systems healthy
- Monitoring: ✅ Active

**Documentation**:
- ✅ src/__init__.py updated
- ✅ CHANGELOG.md updated
- ✅ implementation-checklist.md updated
- ✅ CLAUDE.md updated

**Next Steps**:
- Monitor for 24-48 hours
- Address any issues promptly
- Plan next release cycle
```

## Important Notes

- **Update ALL 4 version files** - src/__init__.py, CHANGELOG.md, implementation-checklist.md, CLAUDE.md
- **Test thoroughly** - no shortcuts on release testing
- **Document breaking changes** - critical for users
- **Monitor post-release** - catch issues early
- **Be ready to hotfix** - have rollback plan ready
- **Communicate clearly** - keep stakeholders informed
