---
name: commit
description: Create a well-formatted git commit following project conventions. Analyzes changes, drafts commit message, and handles staging/committing with safety checks.
---

# Git Commit Workflow

You are running the **Git Commit Workflow**. This workflow creates professional, well-formatted commits following project conventions.

## Workflow Overview

**Purpose**: Create a git commit with proper formatting and safety checks
**Expected Duration**: 2-5 minutes
**No agents required**: Direct execution for speed

## Phase 1: Analyze Current State (1 min)

**Gather information in parallel**:

```bash
# Run these commands in parallel
git status
git diff --stat
git diff
git log -5 --oneline --format="%h %s"
```

**Check for:**
- Untracked files (should they be committed?)
- Modified files (what changed?)
- Staged files (already added?)
- Recent commit style (to match conventions)

## Phase 2: Safety Checks (30 sec)

**CRITICAL**: Verify nothing dangerous is being committed

**Check for sensitive files:**
- ❌ `.env` files (secrets)
- ❌ `credentials.json` (API keys)
- ❌ `*.pem`, `*.key` (certificates)
- ❌ Large binary files (>10MB)
- ❌ Debug statements (`console.log`, `print(debug)`, `import pdb`)
- ❌ Merge conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)

**If found:**
- **Secrets**: STOP and warn user
- **Debug statements**: Warn and offer to remove
- **Large files**: Suggest `.gitignore` or Git LFS
- **Merge conflicts**: Abort and ask user to resolve

## Phase 3: Draft Commit Message (1 min)

**Analyze changes and create message following conventional commits:**

**Message Format:**
```
<type>(<scope>): <subject>

<body>

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Commit Types:**
- `feat`: New feature or enhancement
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting (Black, isort)
- `refactor`: Code refactoring (no behavior change)
- `test`: Adding or updating tests
- `chore`: Maintenance, dependencies, config
- `perf`: Performance improvements
- `build`: Build system, Docker, CI/CD changes
- `ci`: CI configuration changes

**Scope Examples:**
- `vocabulary`: Vocabulary system
- `story`: Story generation
- `cli`: CLI commands
- `database`: Database models/migrations
- `docs`: Documentation
- `config`: Configuration
- `workflow`: Workflow/agent commands

**Subject Line:**
- Use imperative mood ("Add feature" not "Added feature")
- No period at end
- Max 72 characters
- Clear and descriptive

**Body:**
- Explain WHAT and WHY (not HOW)
- Wrap at 72 characters
- Use bullet points for multiple changes
- Reference issues if applicable (Closes #123)

**Example Good Commit:**
```
feat(workflow): add /commit command for streamlined git commits

Create new slash command to handle git commits with proper formatting
and safety checks. This streamlines the commit process and ensures
consistency across all commits.

Features:
- Automatic commit message generation from git diff
- Safety checks for secrets and debug statements
- Follows conventional commit format
- Includes Co-Authored-By for Claude attribution

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

## Phase 4: Stage Files (30 sec)

**Stage appropriate files:**

```bash
# Stage all relevant changes
git add <files>

# OR stage everything if safe
git add .
```

**Files to exclude from staging:**
- `.env` files
- Temporary files
- Build artifacts
- IDE-specific files (unless intentional)

## Phase 5: Create Commit (30 sec)

**Use HEREDOC for proper formatting:**

```bash
git commit -m "$(cat <<'EOF'
<commit message here>
EOF
)"
```

**Important:**
- ALWAYS use HEREDOC format for multi-line messages
- Single quotes around `'EOF'` prevent variable expansion
- Ensures exact formatting including emoji and Co-Authored-By

## Phase 6: Verify Success (30 sec)

**Confirm commit was created:**

```bash
# Check commit was created
git log -1 --format="%h %s"

# Show current status
git status
```

**Report to user:**
- ✅ Commit hash and subject
- ✅ Files committed
- ✅ Current branch status

## Git Safety Protocol

**CRITICAL RULES - ALWAYS FOLLOW:**

1. **NEVER update git config** (user.name, user.email)
2. **NEVER run destructive commands** without explicit user request:
   - `git push --force`
   - `git reset --hard`
   - `git clean -fd`
   - `git rebase` (interactive or otherwise)
3. **NEVER skip hooks** (`--no-verify`, `--no-gpg-sign`) unless user requests
4. **NEVER commit secrets** (check for .env, credentials, keys)
5. **ALWAYS check pre-commit hooks** pass before committing
6. **DO NOT push** unless user explicitly requests (`git push` is separate)

## Handling Pre-commit Hook Failures

**If pre-commit hooks modify files:**

1. **Check what changed:**
   ```bash
   git diff
   ```

2. **Common hook modifications:**
   - Black formatted code
   - isort organized imports
   - Trailing whitespace removed
   - YAML/JSON reformatted

3. **If changes are formatting only:**
   - Add the hook-modified files
   - Amend the commit (ONLY if not pushed and authored by current user)
   - Verify authorship first:
     ```bash
     git log -1 --format='%an %ae'
     ```

4. **Amend decision tree:**
   - ✅ Amend if: You just created commit + hook changed files + not pushed
   - ❌ Don't amend if: Commit was pushed or authored by someone else
   - Alternative: Create new commit for hook changes

## Error Handling

**Common Issues:**

**1. Nothing to commit:**
```
No changes added to the commit
```
**Action**: Inform user no changes detected, show git status

**2. Merge conflict markers:**
```
error: Committing is not possible because you have unmerged files.
```
**Action**: Ask user to resolve conflicts first

**3. Pre-commit hook failure:**
```
[ERROR] Hook failed
```
**Action**: Show error, let user fix, retry

**4. Large file warning:**
```
warning: large file added to commit
```
**Action**: Warn user, suggest Git LFS or .gitignore

## Usage Notes

**This command does NOT:**
- Push commits to remote (use `git push` separately)
- Create branches (use `git checkout -b`)
- Create tags (use `/release` for versioned releases)
- Amend previous commits (only amends current if hooks modify files)

**Best Practices:**
- Commit logical units of work
- One feature/fix per commit
- Keep commits focused and atomic
- Write clear commit messages
- Don't mix unrelated changes

## Completion Checklist

- [ ] Git status checked
- [ ] Changes reviewed (git diff)
- [ ] Safety checks passed (no secrets)
- [ ] Commit message drafted
- [ ] Files staged appropriately
- [ ] Commit created successfully
- [ ] Commit verified (git log)
- [ ] Current status reported

## Workflow Output

```markdown
## Commit Created Successfully

**Commit**: abc1234 feat(scope): commit subject
**Branch**: main
**Files Changed**: 3 files
**Insertions**: +45 lines
**Deletions**: -12 lines

**Files Committed**:
- src/module/file.py
- tests/test_module/test_file.py
- docs/user-guide.md

**Status**: Clean working directory

**Next Steps**:
- Review commit: `git show`
- Push to remote: `git push origin main`
- Continue working on feature
```

## Important Notes

- **Fast and direct**: No agent overhead for simple operations
- **Safety first**: Multiple checks for secrets and dangerous operations
- **Consistent format**: Always follows conventional commits
- **Pre-commit friendly**: Handles hook modifications gracefully
- **User control**: Never pushes without explicit request
