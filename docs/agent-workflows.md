# Agent Workflow System

This document describes the multi-agent workflow system for professional-grade development.

## Overview

The project uses specialized AI agents coordinated through workflows to ensure:
- Professional code quality
- Comprehensive testing
- Complete documentation
- Security compliance
- Smooth deployments

## Available Agents

### Strategic & Planning

**product-owner**
- **Purpose**: Feature planning, roadmap, strategic vision
- **When to use**: Feature assessment, prioritization, product decisions
- **Expertise**: Product knowledge, strategic fit, user value

**project-manager-akins (Aki)**
- **Purpose**: Release coordination, task orchestration, implementation management
- **When to use**: Complex implementations, releases, multi-agent coordination
- **Expertise**: Project planning, agent coordination, quality gates

### Technical Implementation

**python-expert**
- **Purpose**: Python code implementation, debugging, refactoring
- **When to use**: Writing/reviewing Python code, fixing bugs, optimization
- **Expertise**: Python, SQLAlchemy, FastAPI, pytest, type safety

**database-architect**
- **Purpose**: Schema design, migrations, query optimization
- **When to use**: Database changes, performance issues, data modeling
- **Expertise**: PostgreSQL, SQLAlchemy, Alembic, database performance

**testing-qa-engineer**
- **Purpose**: Test strategy, pytest implementation, coverage improvement
- **When to use**: Writing tests, improving coverage, QA workflows
- **Expertise**: pytest, test design, coverage analysis, quality assurance

**devops-engineer**
- **Purpose**: Docker, CI/CD, deployment, infrastructure
- **When to use**: Deployment, infrastructure, CI/CD setup, monitoring
- **Expertise**: Docker, GitHub Actions, deployment automation

**security-auditor**
- **Purpose**: Security reviews, vulnerability assessment
- **When to use**: Security review, deployment preparation, audit
- **Expertise**: OWASP Top 10, security best practices, vulnerability scanning

### Quality & Process

**code-reviewer**
- **Purpose**: Code quality reviews, architecture validation, refactoring
- **When to use**: Code review, architecture assessment, quality improvement
- **Expertise**: Code quality, SOLID principles, refactoring patterns

**documentation-writer**
- **Purpose**: Documentation creation and updates
- **When to use**: Doc updates after code changes, new feature documentation
- **Expertise**: Technical writing, API docs, user guides

### Orchestration

**workflow-coordinator**
- **Purpose**: Intelligent request routing to appropriate agents
- **When to use**: Complex/ambiguous requests needing analysis
- **Expertise**: Intent recognition, agent selection, workflow orchestration

## Available Workflows (Slash Commands)

### Core Development

**/implement**
- **Purpose**: Complete feature implementation (design → code → tests → docs)
- **Phases**: Planning → DB design → Implementation → Testing → Review → Documentation
- **Agents**: database-architect, python-expert, testing-qa-engineer, code-reviewer, documentation-writer
- **Duration**: 2-6 hours

**/fix-bug**
- **Purpose**: Bug diagnosis and resolution with regression tests
- **Phases**: Diagnosis → Fix → Testing → Documentation
- **Agents**: python-expert, testing-qa-engineer, documentation-writer
- **Duration**: 30 min - 2 hours

**/test**
- **Purpose**: Testing and coverage improvement (>90% target)
- **Phases**: Strategy → Implementation → Verification
- **Agents**: testing-qa-engineer, python-expert
- **Duration**: 1-3 hours

**/update-docs**
- **Purpose**: Documentation updates following CLAUDE.md requirements
- **Phases**: Analysis → Updates → Verification
- **Agents**: documentation-writer
- **Duration**: 30 min - 1 hour

### Planning & Quality

**/plan-feature**
- **Purpose**: Comprehensive feature planning with strategic assessment
- **Phases**: Strategic → Technical → Planning
- **Agents**: product-owner, database-architect, python-expert, project-manager-akins
- **Duration**: 1-3 hours

**/refactor**
- **Purpose**: Code quality improvement while maintaining functionality
- **Phases**: Analysis → Refactoring → Testing → Review
- **Agents**: code-reviewer, python-expert, testing-qa-engineer
- **Duration**: 2-4 hours

### Deployment

**/deploy**
- **Purpose**: Production deployment with safety checks
- **Phases**: Pre-checks → Testing → Security → Deployment → Verification
- **Agents**: testing-qa-engineer, security-auditor, devops-engineer, project-manager-akins
- **Duration**: 30 min - 2 hours

**/release**
- **Purpose**: Complete version release (testing, docs, git tags, deployment)
- **Phases**: Testing → Documentation → Security → Versioning → Deployment
- **Agents**: testing-qa-engineer, documentation-writer, security-auditor, devops-engineer, project-manager-akins
- **Duration**: 1-4 hours

### Git Operations

**/commit**
- **Purpose**: Create well-formatted git commits with safety checks
- **No agents**: Direct execution for speed
- **Duration**: 2-5 minutes

## How to Use Workflows

### Method 1: Explicit Slash Commands
```
/implement authentication-system
/fix-bug login-error
/test user-module
/deploy
```

### Method 2: Natural Language
```
"Let's implement the new feature"
"Fix the bug where X happens"
"Improve test coverage for Y"
```

### Method 3: Agent Invocation
```
"Hey Aki, plan the v1.0 release"
"Can the security auditor review this?"
```

## Workflow Best Practices

### When Planning Features
1. Start with `/plan-feature` for complex features
2. Get product-owner assessment for strategic fit
3. Break down into phases with clear success criteria
4. Identify dependencies and risks

### When Implementing
1. Use `/implement` for structured feature development
2. Follow all phases (don't skip testing or docs)
3. Use TodoWrite to track progress
4. Verify end-to-end before declaring complete

### When Fixing Bugs
1. Use `/fix-bug` for systematic resolution
2. Add regression tests
3. Update docs if behavior changed
4. Verify fix doesn't break other functionality

### When Deploying
1. Always use `/deploy` for production deployments
2. Never skip security review
3. Create database backups first
4. Have rollback plan ready
5. Monitor after deployment

## Troubleshooting

### "Which workflow should I use?"
- **New feature**: `/plan-feature` then `/implement`
- **Bug fix**: `/fix-bug`
- **Tests needed**: `/test`
- **Docs update**: `/update-docs`
- **Production deploy**: `/deploy`
- **Version release**: `/release`

### "Can I skip phases?"
No. Each phase has important checks. Skipping leads to:
- Bugs in production
- Missing documentation
- Security vulnerabilities
- Failed deployments

### "Workflow is taking too long"
Some workflows are intentionally thorough:
- Quality over speed
- Prevents production issues
- Comprehensive testing saves debugging time
- Complete docs prevent user confusion

## Quality Gates

All workflows enforce:
- ✅ mypy strict mode (0 errors)
- ✅ pylint score >8.5/10
- ✅ Test coverage >90%
- ✅ All tests passing
- ✅ Documentation updated
- ✅ End-to-end verification

**No exceptions.** Quality gates prevent:
- Broken deployments
- Security vulnerabilities
- Undocumented features
- Technical debt accumulation

## Getting Help

For workflow questions:
1. Check this documentation
2. Check individual workflow files in `.claude/commands/`
3. Invoke workflow-coordinator for routing help
4. Consult project-manager-akins for complex orchestration
