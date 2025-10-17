---
name: plan-feature
description: Feature planning workflow. Coordinates product-owner, language-learning-strategist (if pedagogical), database-architect, python-expert, and project-manager-akins to create a comprehensive implementation plan.
---

# Feature Planning Workflow

You are running the **Feature Planning Workflow**. This workflow creates comprehensive implementation plans with strategic, pedagogical, and technical assessment.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below for each phase. Your role is to **orchestrate** the planning workflow, not to do the analysis directly.

## Workflow Overview

**Purpose**: Create detailed, vetted implementation plans for new features
**Agents Involved**: product-owner, language-learning-strategist, database-architect, python-expert, project-manager-akins
**Expected Duration**: 1-3 hours

## Phase 1: Strategic Assessment (30 min)

**Agent**: product-owner

**Tasks**:
1. **Evaluate Strategic Fit**
   - Does this align with product vision?
   - How does it fit with existing features?
   - What's the user value?
   - Priority level (critical/high/medium/low)?

2. **Check Implementation Status**
   - Read docs/implementation-checklist.md
   - Is this already implemented/planned?
   - Any dependencies on other features?

3. **Identify Trade-offs**
   - Technical complexity vs user value
   - Development time vs priority
   - Scope creep risks

**Output**: Strategic recommendation (proceed / modify / defer)

## Phase 2: Pedagogical Evaluation (30 min - if applicable)

**Agent**: language-learning-strategist

**When to invoke**: Feature affects learning methodology

**Assessment Questions**:
- Is this pedagogically sound?
- Does it align with learning science?
- Will it improve retention/acquisition?
- Any cognitive load concerns?
- Alternatives that might be more effective?

**Output**: Pedagogical assessment with recommendations

## Phase 3: Technical Feasibility (45 min)

### Database Impact Assessment

**Agent**: database-architect

**Evaluate**:
- New tables/columns needed?
- Relationship complexity?
- Migration complexity?
- Performance implications?
- Data integrity considerations?

**Output**: Database design proposal or confirmation no DB changes needed

### Implementation Complexity

**Agent**: python-expert

**Evaluate**:
- Code changes required?
- Integration complexity?
- API changes?
- Backward compatibility concerns?
- Testing complexity?

**Output**: Technical complexity assessment (simple/moderate/complex)

## Phase 4: Implementation Planning (1 hour)

**Agent**: project-manager-akins

**Create detailed plan**:

**1. Task Breakdown**
```
Example task structure:
- Phase 1: Database Schema (if needed)
  - [ ] Design tables/relationships
  - [ ] Create SQLAlchemy models
  - [ ] Create Alembic migration
  - [ ] Test migration

- Phase 2: Core Implementation
  - [ ] Implement business logic
  - [ ] Add CLI commands (if applicable)
  - [ ] Error handling
  - [ ] Configuration

- Phase 3: Testing
  - [ ] Unit tests
  - [ ] Integration tests
  - [ ] Manual verification

- Phase 4: Documentation
  - [ ] Update user-guide.md
  - [ ] Update implementation-checklist.md
  - [ ] Update other docs as needed
```

**2. Estimate Effort**
- Simple feature: 2-4 hours
- Moderate feature: 4-12 hours
- Complex feature: 12-40 hours
- Very complex feature: 40+ hours (break into phases)

**3. Identify Dependencies**
- Blocked by other features?
- Requires external services?
- Needs design decisions first?

**4. Define Success Criteria**
```
Feature is complete when:
- [ ] All functionality implemented
- [ ] Tests pass (>90% coverage)
- [ ] Documentation updated
- [ ] Code review approved
- [ ] Manual verification successful
- [ ] No known bugs
```

## Phase 5: Risk Assessment (15 min)

**Identify risks**:
- **Technical risks**: Complexity, unknown territory, performance
- **Schedule risks**: Dependencies, scope creep, estimation uncertainty
- **Quality risks**: Testing gaps, edge cases, backward compatibility

**Mitigation strategies** for each risk

## Planning Output

```markdown
# Feature Planning: [Feature Name]

## Strategic Assessment

**Priority**: High / Medium / Low
**User Value**: [Description]
**Alignment with Product Vision**: [Assessment]
**Recommendation**: Proceed / Modify / Defer

## Pedagogical Assessment (if applicable)

**Learning Science Alignment**: [Assessment]
**Expected Impact**: [Description]
**Recommendations**: [Any modifications suggested]

## Technical Design

### Database Changes
- **Tables**: [New tables if any]
- **Columns**: [New columns if any]
- **Relationships**: [Description]
- **Migration Complexity**: Simple / Moderate / Complex

### Implementation Approach
- **Modules to Modify**: [List]
- **New Modules**: [List if any]
- **Integration Points**: [Description]
- **Complexity**: Simple / Moderate / Complex

## Implementation Plan

### Task Breakdown
[Detailed task list with phases]

### Effort Estimate
- Database: X hours
- Implementation: Y hours
- Testing: Z hours
- Documentation: A hours
**Total**: B hours

### Dependencies
- [Dependency 1]
- [Dependency 2]

### Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Risks & Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Risk 1 | High/Med/Low | High/Med/Low | Strategy |
| Risk 2 | High/Med/Low | High/Med/Low | Strategy |

## Next Steps

1. [First action]
2. [Second action]
3. [Third action]

## Approval Required From

- [ ] Product Owner (strategic fit)
- [ ] User (if requirements unclear)
- [ ] Other stakeholders (if applicable)
```

## Completion Checklist

- [ ] Strategic assessment complete
- [ ] Pedagogical evaluation (if needed)
- [ ] Database impact assessed
- [ ] Technical complexity assessed
- [ ] Detailed task breakdown created
- [ ] Effort estimated
- [ ] Dependencies identified
- [ ] Success criteria defined
- [ ] Risks assessed with mitigation
- [ ] Next steps clear
- [ ] User/stakeholder approval obtained

## Workflow to Implementation

**After planning approved**:
1. User confirms plan looks good
2. Invoke `/implement` workflow
3. Aki coordinates implementation using plan as blueprint

## Important Notes

- **Don't skip strategic assessment** - ensures feature worth building
- **Involve language-strategist for learning features** - pedagogical soundness critical
- **Be realistic with estimates** - add buffer for unknowns
- **Define success criteria clearly** - prevents scope creep
- **Get user approval** - confirm plan before implementation
