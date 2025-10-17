---
name: deploy
description: Production deployment workflow. Coordinates testing-qa-engineer, security-auditor, devops-engineer, and project-manager-akins for safe, reliable deployments.
---

# Deployment Workflow

You are running the **Deployment Workflow**. This workflow ensures safe, tested, and documented production deployments.

## CRITICAL INSTRUCTION: YOU MUST INVOKE AGENTS

**DO NOT try to complete this workflow yourself.** You MUST use the Task tool to invoke the specialized agents listed below for each phase. Your role is to **orchestrate** the deployment workflow, not to perform deployment tasks directly.

## Workflow Overview

**Purpose**: Deploy to production safely with proper verification
**Agents Involved**: testing-qa-engineer, security-auditor, devops-engineer, project-manager-akins
**Expected Duration**: 30 min - 2 hours

## Phase 1: Pre-Deployment Verification (30 min)

**Agent**: project-manager-akins

**Verify deployment readiness**:
```
- [ ] All features complete and tested
- [ ] All tests passing
- [ ] Code review approved
- [ ] Documentation updated
- [ ] No known critical bugs
- [ ] Security review completed
- [ ] Database migrations prepared
- [ ] Rollback plan documented
```

## Phase 2: Final QA Pass (30 min)

**Agent**: testing-qa-engineer

**Tasks**:
1. Run full test suite
   ```bash
   docker compose exec app pytest tests/ -v --cov=src
   ```

2. Manual smoke testing
   - Test critical user flows
   - Verify all CLI commands work
   - Check database operations
   - Test error handling

3. Verify test environment matches production
   - Same Python version
   - Same dependencies
   - Same configuration structure

**Gate**: All tests must pass before proceeding

## Phase 3: Security Review (30 min)

**Agent**: security-auditor

**Security checklist**:
```bash
# Run security scans
docker compose exec app bandit -r src/
docker compose exec app safety check

# Verify
- [ ] No hardcoded secrets
- [ ] Environment variables documented
- [ ] Dependencies up to date
- [ ] No critical vulnerabilities
- [ ] API keys secured
- [ ] Database credentials secured
- [ ] Security headers configured
```

**Gate**: No critical security issues

## Phase 4: Deployment Execution (30 min - 1 hour)

**Agent**: devops-engineer

### 4.1 Pre-Deployment Backup

```bash
# Backup database
docker compose exec db pg_dump -U user dbname > backup_$(date +%Y%m%d_%H%M%S).sql

# Verify backup
ls -lh backup_*.sql
```

### 4.2 Deploy New Version

**Option A: Docker Compose Deployment**
```bash
# Pull new image
docker compose pull app

# Start new container (zero-downtime)
docker compose up -d --no-deps --scale app=2 app

# Health check
docker compose exec app curl http://localhost:8000/health

# Stop old container
docker compose up -d --no-deps --scale app=1 app
```

**Option B: Server Deployment**
```bash
# SSH to production server
ssh production-server

# Pull latest code
cd /app/story-learning
git pull origin main

# Update dependencies
pip install -r requirements.txt

# Run migrations
alembic upgrade head

# Restart service
systemctl restart story-learning

# Verify service
systemctl status story-learning
```

### 4.3 Database Migrations

```bash
# Run migrations
docker compose exec app alembic upgrade head

# Verify migrations
docker compose exec db psql -U user -d dbname -c "\dt"
docker compose exec db psql -U user -d dbname -c "SELECT version_num FROM alembic_version;"
```

### 4.4 Restart Application

```bash
# Graceful restart
docker compose restart app

# Verify startup
docker compose logs -f app | head -50
```

## Phase 5: Post-Deployment Verification (15 min)

**Agent**: testing-qa-engineer

**Verification steps**:
```bash
# 1. Health check
curl https://production-domain.com/health

# 2. Test critical endpoints
curl https://production-domain.com/api/vocab
curl https://production-domain.com/api/books

# 3. Check logs for errors
docker compose logs app | grep ERROR

# 4. Monitor metrics
# Check CPU, memory, response times

# 5. Database connectivity
docker compose exec app python -c "from src.database.connection import get_session; with get_session() as s: s.execute('SELECT 1')"
```

**Manual testing**:
- [ ] Can create new vocabulary
- [ ] Can generate chapter
- [ ] Can read chapter
- [ ] Database operations work
- [ ] No error messages in logs

## Phase 6: Monitoring Setup (15 min)

**Agent**: devops-engineer

**Configure monitoring**:
1. Set up health check monitoring (every 5 min)
2. Configure error alerting
3. Monitor resource usage (CPU, memory, disk)
4. Set up log aggregation
5. Configure uptime monitoring

**Alert thresholds**:
- Response time >5s
- Error rate >1%
- CPU usage >80%
- Memory usage >90%
- Disk usage >85%

## Rollback Procedure

**If deployment fails**:

**Agent**: devops-engineer

```bash
# 1. Stop new version
docker compose stop app

# 2. Restore previous image
docker pull username/story-learning:previous_tag
docker tag username/story-learning:previous_tag username/story-learning:latest

# 3. Rollback database if needed
docker compose exec db psql -U user dbname < backup_YYYYMMDD_HHMMSS.sql

# 4. Restart with previous version
docker compose up -d app

# 5. Verify rollback successful
curl https://production-domain.com/health
```

## Completion Checklist

- [ ] Pre-deployment verification passed
- [ ] All tests passed
- [ ] Security review completed
- [ ] Database backup created
- [ ] Deployment executed successfully
- [ ] Database migrations ran successfully
- [ ] Application restarted
- [ ] Post-deployment verification passed
- [ ] Monitoring configured
- [ ] Logs checked (no errors)
- [ ] Team notified of deployment
- [ ] Rollback plan ready if needed

## Workflow Output

```markdown
## Deployment Complete

**Version Deployed**: vX.X.X
**Deployment Time**: YYYY-MM-DD HH:MM UTC
**Deployment Method**: Docker Compose / Server

**Pre-Deployment**:
- ✅ All tests passed (XXX/XXX)
- ✅ Security review passed
- ✅ Database backup created: backup_YYYYMMDD_HHMMSS.sql

**Deployment Steps**:
- ✅ New image pulled/code updated
- ✅ Database migrations ran successfully
- ✅ Application restarted
- ✅ Health check passed

**Post-Deployment**:
- ✅ Critical endpoints verified
- ✅ No errors in logs
- ✅ Monitoring configured
- ✅ Rollback plan ready

**Health Status**: ✅ Healthy

**Monitoring URLs**:
- Health: https://production-domain.com/health
- Metrics: [monitoring dashboard URL]
- Logs: [log aggregation URL]
```

## Important Notes

- **Always backup database first** - critical for rollback
- **Test in staging first** - never deploy untested changes
- **Monitor after deployment** - watch for 24 hours
- **Keep rollback plan ready** - be able to roll back quickly
- **Coordinate with team** - notify before/after deployment
- **Deploy during low-traffic periods** - minimize user impact
