# Quick Start Guide

Get your project set up with the professional multi-agent workflow system in 5 minutes.

## Step 1: Copy Template (1 minute)

```bash
# Copy entire template to your new project
cp -r template/ /path/to/your-new-project/
cd /path/to/your-new-project/

# Or copy to existing project
cp -r template/.claude /path/to/existing-project/
cp template/CLAUDE.md /path/to/existing-project/
cp template/VERSIONING.md /path/to/existing-project/
cp -r template/docs /path/to/existing-project/
```

## Step 2: Customize CLAUDE.md (2 minutes)

Edit `CLAUDE.md` - Replace these sections:

```markdown
## Project Overview

[Your Project Name] - [Your description]

**Current Status**: v0.1.0 - Initial Development
- ✓ [Your completed feature]
- ⚠️ [Your in-progress feature]

## Quick Command Reference

```bash
# Your project commands
docker compose exec app your-command
```

## Core Architecture Principles

### [Your Principle]
[Your principle description]
```

## Step 3: Update Implementation Checklist (1 minute)

Edit `docs/implementation-checklist.md`:

```markdown
## Current Version
**Version**: v0.1.0
**Status**: Initial Development

### Phase 1: Foundation (v0.1.0)
- [x] Project setup
- [ ] Your feature 1
- [ ] Your feature 2
```

## Step 4: Test the System (1 minute)

Try these commands:

```bash
# With Claude Code open in your project:
/commit                    # Test git commit workflow
/plan-feature auth         # Test feature planning
/implement hello-world     # Test implementation workflow
```

Or use natural language:

```
"Hey Aki, what should I work on first?"
"Let's implement user authentication"
"Review the code quality"
```

## Step 5: Start Building! (∞ minutes)

You now have:
- ✅ 10 specialized AI agents
- ✅ 9 professional workflows
- ✅ Quality gates (mypy, pylint, >90% coverage)
- ✅ Documentation system
- ✅ Deployment workflows
- ✅ Version management

**Key Commands:**
- `/implement <feature>` - Build features with full workflow
- `/fix-bug <description>` - Fix bugs with regression tests
- `/test <module>` - Add comprehensive tests
- `/commit` - Create professional git commits
- `/deploy` - Deploy to production safely
- `/release v1.0.0` - Create releases

**Natural Language:**
- "Let's implement [feature]"
- "Fix the bug where [description]"
- "Add tests for [module]"
- "Review the [code]"
- "Update documentation"

## What You Get

### Automatic Quality Enforcement
Every workflow ensures:
- mypy passes (0 errors)
- pylint >8.5/10
- Tests pass (>90% coverage)
- Documentation updated
- End-to-end verification

### Agent Coordination
Agents automatically handle:
- **python-expert**: Code implementation
- **database-architect**: Schema design
- **testing-qa-engineer**: Comprehensive testing
- **code-reviewer**: Quality review
- **documentation-writer**: Doc updates
- **security-auditor**: Security checks
- **devops-engineer**: Deployment
- **project-manager-akins**: Orchestration

### Professional Workflows
- Feature planning with strategic assessment
- Complete implementation (code + tests + docs)
- Bug fixing with regression tests
- Safe production deployments
- Version releases with all checks

## Customization (Optional)

### For Non-Python Projects

1. Rename agent:
   ```bash
   mv .claude/agents/python-expert.md .claude/agents/javascript-expert.md
   ```

2. Update agent content for your language

3. Update quality tools in workflows:
   - `mypy` → your type checker
   - `pylint` → your linter
   - `pytest` → your test framework

### Add Project-Specific Agents

Create `.claude/agents/your-agent.md`:

```markdown
---
name: your-agent
description: What this agent does
model: sonnet
color: blue
---

You are [agent role]. You specialize in [domain].

[Agent instructions...]
```

Add routing in `CLAUDE.md`:

```markdown
**Your Domain**:
- **Keywords**: keyword1, keyword2
- **Action**: Invoke your-agent
```

## Next Steps

1. **Read** `README.md` for detailed documentation
2. **Check** `docs/agent-workflows.md` for workflow details
3. **Review** `VERSIONING.md` for release process
4. **Start building** with agent support!

## Common Questions

**Q: Do I have to use all the agents?**
A: No! Use what you need. Agents are invoked automatically based on your requests.

**Q: Can I modify the agents?**
A: Yes! All agent files are markdown and fully customizable.

**Q: What if I don't use Python?**
A: Rename `python-expert` to your language and update the tools/commands.

**Q: How do I add my own workflows?**
A: Create a new `.md` file in `.claude/commands/` following the existing format.

**Q: Are the quality gates required?**
A: They're strongly recommended for production code quality, but you can adjust them in agent files.

## Getting Help

- **Agent usage**: See `docs/agent-workflows.md`
- **Customization**: See `README.md`
- **Workflows**: See files in `.claude/commands/`
- **Standards**: See `CLAUDE.md`

---

**You're ready to build professional software with AI assistance!** 🚀

Start with: `/plan-feature your-first-feature`
