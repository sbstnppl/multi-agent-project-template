# Professional Multi-Agent Project Template

A comprehensive template for Python projects with Claude Code integration, featuring a professional multi-agent workflow system for development, testing, documentation, and deployment.

## What This Template Provides

### 🤖 Multi-Agent Workflow System
- **10 specialized AI agents** for different aspects of development
- **9 slash command workflows** for common tasks
- Automatic routing based on natural language requests
- TodoWrite integration for progress tracking

### 📚 Documentation Structure
- Complete documentation templates
- Documentation maintenance matrix
- User guides and developer guides
- Implementation checklists

### ✅ Quality Standards
- mypy strict mode configuration
- pylint integration (>8.5/10 target)
- pytest with >90% coverage target
- Pre-commit hooks
- Code review workflows

### 🚀 Deployment Ready
- Docker configuration templates
- CI/CD pipeline templates
- Deployment workflows with safety checks
- Version management system

## Quick Start

### 1. Copy Template to Your Project

```bash
# Option 1: Copy entire template directory
cp -r template/ /path/to/your-new-project/

# Option 2: Copy specific components
cp -r template/.claude /path/to/your-project/
cp template/CLAUDE.md /path/to/your-project/
cp template/VERSIONING.md /path/to/your-project/
cp -r template/docs /path/to/your-project/
```

### 2. Customize CLAUDE.md

Edit `CLAUDE.md` to match your project:

```markdown
## Project Overview

[Your Project Name] - [Your one-sentence description]

**Current Status**: v0.1.0 - [Your current phase]
- ✓ [Your completed features]
- ⚠️ [Your in-progress features]
- [ ] [Your planned features]

## Core Architecture Principles

### [Your Core Principle 1]
[Description of your architectural principle]

### [Your Core Principle 2]
[Description of another principle]
```

### 3. Customize Agent Configurations (Optional)

Agents in `.claude/agents/` are already generic, but you can customize:

- **product-owner.md**: Add project-specific product knowledge
- **python-expert.md**: Add project-specific architecture patterns
- **database-architect.md**: Add project-specific data patterns

### 4. Configure Slash Commands (Optional)

Commands in `.claude/commands/` are already generic and work for most projects.

Customize if you have project-specific requirements:
- Deployment procedures
- Testing strategies
- Build processes

### 5. Set Up Documentation

Update these key documentation files:

**docs/project-outline.md**:
```markdown
# [Your Project Name] - Project Outline

## System Architecture
[Your architecture description]

## Database Schema
[Your database design]

## Core Components
[Your components]
```

**docs/implementation-checklist.md**:
```markdown
# Implementation Checklist

## Current Version
**Version**: v0.1.0
**Status**: [Your status]

## Phase 1: [Your Phase Name]
- [ ] [Your tasks]
```

**docs/user-guide.md**:
```markdown
# User Guide

## Getting Started
[Your getting started instructions]

## Commands
[Your CLI/API commands]
```

### 6. Configure Settings (Optional)

Edit `.claude/settings.local.json` to allow project-specific bash commands:

```json
{
  "permissions": {
    "allow": [
      "Bash(docker compose exec:*)",
      "Bash(git add:*)",
      "Bash(your-command:*)"
    ]
  }
}
```

## How to Use the Agent System

### Method 1: Slash Commands

```bash
/implement new-feature          # Implement a feature
/fix-bug bug-description        # Fix a bug
/test module-name               # Add tests
/plan-feature feature-name      # Plan a feature
/refactor module-name           # Refactor code
/update-docs                    # Update documentation
/commit                         # Create git commit
/deploy                         # Deploy to production
/release v1.0.0                 # Release new version
```

### Method 2: Natural Language

```
"Let's implement user authentication"
"Fix the bug where login fails"
"Add tests for the API module"
"Review the authentication code"
"Update the documentation after adding the new feature"
```

### Method 3: Explicit Agent Invocation

```
"Hey Aki, what should we work on next?"
"Can the database architect review this schema?"
"Security auditor, please check for vulnerabilities"
```

## Available Agents

### Strategic & Planning
- **product-owner**: Feature planning, roadmap, strategic vision
- **project-manager-akins (Aki)**: Release coordination, task orchestration

### Technical Implementation
- **python-expert**: Python code implementation, debugging, refactoring
- **database-architect**: Schema design, migrations, query optimization
- **testing-qa-engineer**: Test strategy, pytest implementation, >90% coverage
- **devops-engineer**: Docker, CI/CD, deployment, infrastructure
- **security-auditor**: Security reviews, vulnerability assessment

### Quality & Process
- **code-reviewer**: Code quality reviews, architecture validation, refactoring
- **documentation-writer**: Documentation updates following CLAUDE.md requirements

### Orchestration
- **workflow-coordinator**: Intelligent routing to appropriate agents/workflows

## Workflow Examples

### Implementing a New Feature

```
You: "I want to add user authentication"

Claude routes to /plan-feature workflow:
1. product-owner: Strategic assessment
2. database-architect: Schema design
3. python-expert: Implementation complexity assessment
4. project-manager-akins: Creates implementation plan

You approve plan

Claude routes to /implement workflow:
1. database-architect: Creates User table, Alembic migration
2. python-expert: Implements authentication logic
3. testing-qa-engineer: Writes comprehensive tests
4. code-reviewer: Reviews code quality
5. documentation-writer: Updates docs

Result: Complete, tested, documented feature
```

### Fixing a Bug

```
You: "The login endpoint returns 500 error"

Claude routes to /fix-bug workflow:
1. python-expert: Diagnoses issue
2. python-expert: Implements fix
3. testing-qa-engineer: Adds regression test
4. documentation-writer: Updates if needed

Result: Bug fixed with regression test
```

### Preparing a Release

```
You: "Let's release v1.0.0"

Claude routes to /release workflow:
1. testing-qa-engineer: Full test suite
2. security-auditor: Security review
3. documentation-writer: Final doc updates
4. project-manager-akins: Version updates
5. devops-engineer: Deployment

Result: Production-ready release
```

## Quality Standards

The template enforces these quality gates:

### Code Quality
- ✅ mypy: 0 errors (strict mode)
- ✅ pylint: Score >8.5/10
- ✅ Black: Code formatting
- ✅ isort: Import organization

### Testing
- ✅ pytest: All tests passing
- ✅ Coverage: >90% for core modules
- ✅ Integration tests: End-to-end workflows
- ✅ Unit tests: Isolated components

### Documentation
- ✅ User guide: All features documented
- ✅ Developer guide: Setup and contribution
- ✅ API/CLI reference: Complete command docs
- ✅ Architecture: System design documented

### Security
- ✅ No hardcoded secrets
- ✅ Input validation
- ✅ Dependency scanning
- ✅ OWASP Top 10 compliance

## Customization Guide

### Adding a New Agent

1. Create `template/.claude/agents/your-agent.md`:

```markdown
---
name: your-agent
description: Agent description and when to use
model: sonnet
color: blue
---

You are [agent role]. You specialize in [expertise].

## Core Competencies
[List competencies]

## Workflow
[Describe workflow phases]
```

2. Add routing rules to `CLAUDE.md`:

```markdown
**Your Domain**:
- **Keywords**: keyword1, keyword2
- **Action**: Invoke your-agent
- **Example**: "User request" → your-agent
```

### Adding a New Workflow

1. Create `.claude/commands/your-workflow.md`:

```markdown
---
name: your-workflow
description: Workflow description
---

# Your Workflow

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS
[Agent coordination instructions]

## Workflow Overview
[Phases and steps]
```

2. Document in `docs/agent-workflows.md`

### Adapting for Non-Python Projects

The template works for any language! Customize:

1. **Replace python-expert** with language-specific agent:
   - `javascript-expert`
   - `rust-expert`
   - `go-expert`

2. **Update quality tools** in agent workflows:
   - Replace `mypy` with language-specific type checker
   - Replace `pylint` with language-specific linter
   - Replace `pytest` with language-specific test framework

3. **Update commands** in workflows:
   ```bash
   # Python
   pytest tests/

   # JavaScript
   npm test

   # Rust
   cargo test
   ```

## File Structure

```
your-project/
├── .claude/
│   ├── agents/                 # AI agent configurations
│   │   ├── python-expert.md
│   │   ├── database-architect.md
│   │   ├── testing-qa-engineer.md
│   │   ├── code-reviewer.md
│   │   ├── project-manager-akins.md
│   │   ├── product-owner.md
│   │   ├── devops-engineer.md
│   │   ├── security-auditor.md
│   │   ├── documentation-writer.md
│   │   └── workflow-coordinator.md
│   ├── commands/              # Slash command workflows
│   │   ├── implement.md
│   │   ├── fix-bug.md
│   │   ├── test.md
│   │   ├── plan-feature.md
│   │   ├── refactor.md
│   │   ├── update-docs.md
│   │   ├── commit.md
│   │   ├── deploy.md
│   │   └── release.md
│   └── settings.local.json    # Claude Code permissions
├── docs/
│   ├── CLAUDE.md              # Documentation index
│   ├── implementation-checklist.md
│   ├── agent-workflows.md
│   ├── project-outline.md     # Create for your project
│   ├── user-guide.md          # Create for your project
│   ├── development-guide.md   # Create for your project
│   └── deployment-guide.md    # Create for your project
├── CLAUDE.md                  # Main project instructions
├── VERSIONING.md              # Version management guide
└── README.md                  # This file (replace with your README)
```

## Best Practices

### 1. Always Use Workflows for Complex Tasks
- ❌ Don't: "I'll just write some tests quickly"
- ✅ Do: Use `/test` workflow for comprehensive coverage

### 2. Update Documentation Immediately
- ❌ Don't: "I'll update docs later"
- ✅ Do: Documentation updates are part of every workflow

### 3. Never Skip Quality Gates
- ❌ Don't: "Tests are failing but I'll fix them later"
- ✅ Do: Fix failing tests before moving on

### 4. Use TodoWrite for Visibility
- ❌ Don't: Work without tracking
- ✅ Do: Create todos for all multi-step tasks

### 5. Trust the Agents
- ❌ Don't: Try to do everything yourself
- ✅ Do: Let specialized agents handle their domains

## Troubleshooting

### "Which agent should I use?"
Let workflow-coordinator decide! Just describe what you want in natural language.

### "Workflows are too slow"
Quality takes time. Fast bugs cost more time fixing.

### "I want to customize an agent"
Edit the agent file in `.claude/agents/`. The agents are markdown files with frontmatter.

### "Can I add my own workflows?"
Yes! Create a new file in `.claude/commands/` following the existing format.

### "Does this work for languages other than Python?"
Yes! Customize the language-specific agents and quality tools.

## Examples of Projects Using This Template

This template works for:
- ✅ Web applications (FastAPI, Django, Flask)
- ✅ CLI tools
- ✅ Data processing pipelines
- ✅ Machine learning projects
- ✅ Microservices
- ✅ Libraries and packages
- ✅ Any Python project (or adapt for other languages)

## Contributing to the Template

To improve this template:
1. Test changes in a real project
2. Ensure agents remain generic
3. Update documentation
4. Add examples

## License

This template is derived from the Story Learning Platform project and is available for use in your own projects.

## Getting Help

For questions about:
- **Agent usage**: See `docs/agent-workflows.md`
- **Customization**: See this README
- **Workflows**: See individual files in `.claude/commands/`
- **Quality standards**: See `CLAUDE.md`

---

**Happy building with AI-powered workflows!** 🚀
