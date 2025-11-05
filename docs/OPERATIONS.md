# Operations Guide - Phase 3.4

Complete operational guide for running, monitoring, and maintaining the system.

---

## Table of Contents

1. [Installation & Setup](#installation--setup)
2. [Configuration](#configuration)
3. [Running the System](#running-the-system)
4. [Feature Flags](#feature-flags)
5. [Storage & Data](#storage--data)
6. [Monitoring & Logs](#monitoring--logs)
7. [Troubleshooting](#troubleshooting)
8. [Maintenance](#maintenance)
9. [Backup & Recovery](#backup--recovery)
10. [Performance Tuning](#performance-tuning)

---

## Installation & Setup

### Prerequisites

- Python 3.11+
- Node.js 18+ (for frontend)
- Git
- 8GB RAM minimum
- 10GB disk space

### Backend Setup

```bash
# Clone repository
git clone <repo-url>
cd <repo>

# Install Python dependencies
pip install -e .

# Install additional tools
pip install pytest pytest-cov pytest-asyncio black ruff mypy
```

### Frontend Setup

```bash
cd frontend-react
npm install
npm run build
```

### Environment Configuration

```bash
cp .env.example .env
# Edit .env with your settings
```

---

## Configuration

### Environment Variables

#### Core Settings

```bash
# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
LOG_LEVEL=INFO

# Database
DATABASE_URL=sqlite:///./agent.db

# Embedding Model
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
```

#### LLM Configuration

```bash
# LLM Provider (anthropic, openai, ollama)
LLM_PROVIDER=anthropic
LLM_MODEL=claude-sonnet-4-20250514
LLM_API_KEY=sk-...

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-4-20250514

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4

# Ollama (local)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama2
```

#### Feature Flags

```bash
# Phase 3.4 Features
FEATURE_LLM=true
FEATURE_CONFIDENCE=true
FEATURE_QUICK=true
FEATURE_BENCHMARK=true
FEATURE_SELFCHECK=true
FEATURE_SWARM=true
FEATURE_REVIEW=true
FEATURE_DOCS=true
FEATURE_SECURITY=true
FEATURE_HEAL=true
FEATURE_MEMORY_V2=true
FEATURE_VSCODE_BRIDGE=true

# Legacy Features
FEATURE_SELFTEST=true
FEATURE_VCS=true
FEATURE_TESTS=true
FEATURE_GRAPH=true
FEATURE_DAG=true
```

#### Policy Settings

```bash
# Security
POLICY_READ_ONLY_MAIN=true
POLICY_REQUIRE_CONSENT=true
POLICY_AUDIT_ALL=true
POLICY_REDACT_SECRETS=true

# Capabilities
CAPABILITY_READ_FILES=true
CAPABILITY_WRITE_FILES=false
CAPABILITY_EXECUTE_COMMANDS=false
CAPABILITY_NETWORK_ACCESS=false
```

---

## Running the System

### Development Mode

```bash
# Backend
python -m backend.main

# Frontend (separate terminal)
cd frontend-react
npm run dev
```

### Production Mode

```bash
# Backend with Gunicorn
gunicorn backend.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 300

# Frontend (served by backend)
# Build first: cd frontend-react && npm run build
```

### Docker (Optional)

```bash
# Build
docker build -t agent-app .

# Run
docker run -p 8000:8000 \
  -v $(pwd)/.agent:/app/.agent \
  -e FEATURE_LLM=true \
  agent-app
```

---

## Feature Flags

### Enabling/Disabling Features

Features can be toggled via environment variables without code changes.

**Enable a feature**:
```bash
export FEATURE_SWARM=true
```

**Disable a feature**:
```bash
export FEATURE_SWARM=false
```

When a feature is disabled:
- Related endpoints return `404` with `{"degraded": true}`
- No mock data is returned (zero-fallback policy)
- UI panels show "Feature Disabled" state

### Feature Dependencies

Some features depend on others:

- `FEATURE_CONFIDENCE` requires `FEATURE_LLM`
- `FEATURE_SELFCHECK` requires `FEATURE_SELFTEST` and `FEATURE_BENCHMARK`
- `FEATURE_SWARM` requires `FEATURE_LLM`

### Checking Active Features

```bash
curl http://localhost:8000/health | jq '.features'
```

---

## Storage & Data

### Directory Structure

```
.agent/
├── benchmarks/          # Benchmark results
│   └── {slug}-{run_id}/
├── selfcheck/           # Self-check results
│   └── {check_id}.json
├── swarm/               # Swarm execution results
│   └── {swarm_id}.json
├── reviews/             # Code review reports
│   └── {review_id}.json
├── docs/                # Generated documentation
│   └── {doc_id}.json
├── security/            # Security scan results
│   └── {scan_id}.json
├── heal/                # Self-healing patches
│   └── {heal_id}.json
├── memory/              # Vector memory indexes
│   ├── project_index.faiss
│   ├── project_metadata.json
│   ├── global_index.faiss
│   └── global_metadata.json
├── worktrees/           # Git worktrees for safe edits
│   └── {worktree_id}/
└── logs/                # Application logs
    └── agent.log
```

### Database

**SQLite** (default):
- Location: `agent.db`
- Tables: `sessions`, `messages`, `memory`, `plans`, `dag_state`

**Migrations**:
```bash
# Run migrations (if using Alembic)
alembic upgrade head
```

### Disk Usage

Typical storage requirements:
- Embeddings: ~1MB per 1000 entries
- Benchmarks: ~10MB per run
- Logs: ~1GB per month (INFO level)

**Cleanup old data**:
```bash
# Remove benchmarks older than 30 days
find .agent/benchmarks -type d -mtime +30 -exec rm -rf {} +

# Remove old logs
find .agent/logs -name "*.log" -mtime +7 -delete
```

---

## Monitoring & Logs

### Log Levels

```bash
# Set log level
export LOG_LEVEL=DEBUG  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```

### Log Files

```bash
# View live logs
tail -f .agent/logs/agent.log

# Search logs
grep "ERROR" .agent/logs/agent.log

# Filter by service
grep "benchmark" .agent/logs/agent.log
```

### Health Monitoring

```bash
# Check health
curl http://localhost:8000/health

# Check specific feature
curl http://localhost:8000/api/config
```

### Metrics

Key metrics to monitor:

1. **Response Time**
   - Chat latency: < 200ms
   - Plan generation: < 5s
   - Benchmark duration: < 5min

2. **Success Rates**
   - Self-check pass rate: 100%
   - Test pass rate: > 90%
   - Diff success rate: > 95%

3. **Resource Usage**
   - Memory: < 4GB
   - CPU: < 80%
   - Disk I/O: < 100MB/s

### Audit Logs

All tool calls are audited:

```bash
# View audit logs
grep "audit_tool_call" .agent/logs/agent.log

# Filter by tool
grep "read_file" .agent/logs/agent.log
```

---

## Troubleshooting

### Common Issues

#### 1. Feature Returns 404

**Symptom**: Endpoint returns `{"degraded": true, "error": "Feature disabled"}`

**Solution**:
```bash
# Check feature flag
curl http://localhost:8000/health | jq '.features'

# Enable feature
export FEATURE_<NAME>=true
```

#### 2. LLM Not Responding

**Symptom**: Chat hangs or returns errors

**Solution**:
```bash
# Check LLM configuration
echo $LLM_PROVIDER
echo $LLM_API_KEY

# Test LLM connection
curl http://localhost:8000/api/config | jq '.llm_enabled'

# Check logs
grep "LLM" .agent/logs/agent.log
```

#### 3. Memory Index Corrupted

**Symptom**: Memory search fails or returns errors

**Solution**:
```bash
# Rebuild index
rm .agent/memory/*.faiss
rm .agent/memory/*.json

# Restart application (will recreate index)
```

#### 4. High Memory Usage

**Symptom**: Application uses > 4GB RAM

**Solution**:
```bash
# Check FAISS index size
ls -lh .agent/memory/

# Reduce embedding dimension (requires code change)
# Or clear old memory entries
```

#### 5. WebSocket Disconnects

**Symptom**: Chat disconnects frequently

**Solution**:
```bash
# Increase timeout
export WS_TIMEOUT=300

# Check network
ping localhost

# Check logs for errors
grep "WebSocket" .agent/logs/agent.log
```

---

## Maintenance

### Daily Tasks

1. **Check Logs**
   ```bash
   tail -100 .agent/logs/agent.log | grep "ERROR"
   ```

2. **Monitor Disk Usage**
   ```bash
   du -sh .agent/
   ```

3. **Verify Self-Check**
   ```bash
   curl -X POST http://localhost:8000/selfcheck/run
   ```

### Weekly Tasks

1. **Clean Old Data**
   ```bash
   find .agent/benchmarks -mtime +7 -exec rm -rf {} +
   ```

2. **Review Audit Logs**
   ```bash
   grep "audit" .agent/logs/agent.log | tail -100
   ```

3. **Update Dependencies**
   ```bash
   pip list --outdated
   pip install --upgrade <package>
   ```

### Monthly Tasks

1. **Backup Database**
   ```bash
   cp agent.db agent.db.backup.$(date +%Y%m%d)
   ```

2. **Optimize FAISS Indexes**
   ```bash
   # Rebuild indexes (requires restart)
   rm .agent/memory/*.faiss
   ```

3. **Review Feature Usage**
   ```bash
   grep "Feature" .agent/logs/agent.log | sort | uniq -c
   ```

---

## Backup & Recovery

### Backup Strategy

**What to backup**:
1. Database: `agent.db`
2. Memory indexes: `.agent/memory/`
3. Configuration: `.env`
4. Audit logs: `.agent/logs/`

**Backup script**:
```bash
#!/bin/bash
BACKUP_DIR="backups/$(date +%Y%m%d)"
mkdir -p $BACKUP_DIR

cp agent.db $BACKUP_DIR/
cp -r .agent/memory $BACKUP_DIR/
cp .env $BACKUP_DIR/
cp -r .agent/logs $BACKUP_DIR/

tar -czf $BACKUP_DIR.tar.gz $BACKUP_DIR
rm -rf $BACKUP_DIR
```

### Recovery

**Restore from backup**:
```bash
tar -xzf backups/20241101.tar.gz
cp backups/20241101/agent.db ./
cp -r backups/20241101/memory .agent/
cp backups/20241101/.env ./
```

---

## Performance Tuning

### Database Optimization

```sql
-- Vacuum database
VACUUM;

-- Analyze tables
ANALYZE;

-- Add indexes
CREATE INDEX idx_sessions_created ON sessions(created_at);
CREATE INDEX idx_messages_session ON messages(session_id);
```

### FAISS Optimization

```python
# Use IVF index for large datasets (>100k entries)
# Requires code change in memory_longterm.py

# Instead of:
index = faiss.IndexFlatL2(dimension)

# Use:
quantizer = faiss.IndexFlatL2(dimension)
index = faiss.IndexIVFFlat(quantizer, dimension, 100)
index.train(vectors)
```

### Caching

```bash
# Enable response caching (requires Redis)
export CACHE_ENABLED=true
export REDIS_URL=redis://localhost:6379
```

### Concurrency

```bash
# Increase workers
gunicorn backend.main:app --workers 8

# Adjust worker timeout
gunicorn backend.main:app --timeout 600
```

---

## CI/CD Integration

### GitHub Actions

Self-check runs automatically:
- On push to `main`
- Nightly at 2 AM UTC
- Manual trigger via workflow_dispatch

**View results**:
```bash
# Check latest run
gh run list --workflow=selfcheck.yml

# View logs
gh run view <run-id> --log
```

### Pre-commit Hooks

```bash
# Install pre-commit
pip install pre-commit

# Setup hooks
pre-commit install

# Run manually
pre-commit run --all-files
```

---

## Security Considerations

1. **API Keys**: Never commit to repository
2. **Audit Logs**: Review regularly for suspicious activity
3. **File Access**: Enforce read-only policy on main repo
4. **Secret Redaction**: Enabled by default
5. **Network Access**: Disabled by default

See `SECURITY.md` for complete security model.

---

## Support & Resources

- **API Reference**: `API.md`
- **UX Guide**: `UX_GUIDE.md`
- **Security**: `SECURITY.md`
- **Phase Documentation**: `PHASE3.4_COMPLETE.md`

---

## Quick Reference

### Start System
```bash
python -m backend.main
```

### Check Health
```bash
curl http://localhost:8000/health
```

### Run Self-Check
```bash
curl -X POST http://localhost:8000/selfcheck/run
```

### View Logs
```bash
tail -f .agent/logs/agent.log
```

### Backup Data
```bash
./backup.sh
```

---

**Last Updated**: Phase 3.4 Complete  
**Maintained By**: Development Team

