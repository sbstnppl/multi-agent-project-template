# Versioning Guidelines

This document defines the versioning strategy for this project.

## Semantic Versioning

We follow [Semantic Versioning 2.0.0](https://semver.org/) with the format: **MAJOR.MINOR.PATCH**

### Version Number Meaning

- **MAJOR** (0.x.x → 1.x.x): Breaking changes, major architectural changes, public API changes
- **MINOR** (x.0.x → x.1.x): New features, significant enhancements, backward-compatible additions
- **PATCH** (x.x.0 → x.x.1): Bug fixes, minor improvements, documentation updates

### Pre-1.0.0 Versions

During initial development (0.x.x), we use a more relaxed interpretation:
- **0.MINOR.PATCH**: MINOR can include breaking changes as we refine the platform
- Version 1.0.0 will mark the first stable public release

## Version Update Workflow

### When to Increment Versions

**MAJOR version** (breaking changes):
- Database schema changes requiring data migration
- CLI command syntax changes (renamed/removed commands)
- API breaking changes
- Removal of deprecated features
- Major architectural refactoring

**MINOR version** (new features):
- New CLI commands or subcommands
- New features or capabilities
- Major documentation additions
- Significant performance improvements

**PATCH version** (fixes and minor updates):
- Bug fixes
- Type hint corrections
- Code quality improvements (mypy, pylint)
- Documentation clarifications
- Dependency updates

### Release Process

1. **Complete all features/fixes** for the version milestone
2. **Run all quality checks**:
   ```bash
   pytest
   mypy src/
   pylint src/
   ```
3. **Update version in ALL locations** (critical):
   - `src/__init__.py` - Update `__version__` (or equivalent version file)
   - `CHANGELOG.md` - Add new version section with changes
   - `docs/implementation-checklist.md` - Update "Current Version" and completion status
   - `CLAUDE.md` - Update "Current Status" section if major milestone
4. **Create version commit**:
   ```bash
   git add -A
   git commit -m "Release v0.X.Y - Brief description"
   ```
5. **Create git tag**:
   ```bash
   git tag -a v0.X.Y -m "Version 0.X.Y - Brief description"
   git push origin main --tags
   ```

### Version Commit Guidelines

**Single version commit per release:**
- ✅ Good: Multiple feature commits → single final "Release v0.X.Y" commit
- ❌ Bad: Multiple commits all claiming the same version number

**Version commit message format:**
```
Release v0.X.Y - Brief description

Detailed explanation of what this version includes.
Can be multiple paragraphs describing major changes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Non-version commits:**
- Most commits should NOT include version numbers
- Only the final release commit should declare the version

## Git Tags

Use annotated tags for all releases:

```bash
# Create annotated tag
git tag -a v0.X.Y -m "Version 0.X.Y - Brief description"

# List all tags
git tag -l

# Show tag details
git show v0.X.Y

# Push tags to remote
git push origin --tags
```

## Documentation Requirements

Every version change MUST update:

1. **`src/__init__.py`** (or equivalent) - Python version constant
2. **`CHANGELOG.md`** - Version entry with changes
3. **`docs/implementation-checklist.md`** - Current version and status
4. **`CLAUDE.md`** - Current status (if major milestone)

Missing any of these creates version inconsistency and confusion.

## Version Verification

Before releasing, verify version consistency:

```bash
# Check Python version
grep "__version__" src/__init__.py

# Check documentation version
grep "Current Version" docs/implementation-checklist.md

# Check latest git tag
git describe --tags --abbrev=0

# These should all match!
```

## Examples

### Good Version Workflow

```bash
# Working on features for v0.X.0
git commit -m "Add new feature A"
git commit -m "Add new feature B"
git commit -m "Add new feature C"

# All features complete, ready to release
# Update: src/__init__.py, CHANGELOG.md, docs/implementation-checklist.md
git add -A
git commit -m "Release v0.X.0 - New features A, B, C"
git tag -a v0.X.0 -m "Version 0.X.0 - New features"
git push origin main --tags
```

### Bad Version Workflow (Avoid)

```bash
# ❌ BAD: Version number in every commit
git commit -m "Add feature - v0.X.0"
git commit -m "Add more features - v0.X.0"
git commit -m "Update feature - v0.X.0"

# ❌ BAD: Forgot to update src/__init__.py
# Now version in code doesn't match docs!

# ❌ BAD: No git tag created
# Can't easily identify release points in git history
```

## Questions?

If unsure about versioning:
1. Check this document
2. Check `CHANGELOG.md` for patterns
3. When in doubt, increment MINOR version for new features
4. ALWAYS update all version locations before committing
