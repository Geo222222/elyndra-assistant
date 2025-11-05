# Phase 3 Setup Guide

## 📦 Installation

### 1. Install Dependencies

```bash
# Install Python dependencies
pip install -e .

# Or with development dependencies
pip install -e ".[dev]"
```

### 2. Configure Environment

Create a `.env` file in the project root:

```bash
# Copy example
cp .env.example .env

# Edit with your settings
# Windows: notepad .env
# Unix: nano .env
```

### 3. Minimum Configuration for Phase 3

```bash
# Server
APP_HOST=127.0.0.1
APP_PORT=8787

# Enable Phase 3 Features
FEATURE_LLM=true
FEATURE_DIFFS=true
FEATURE_IDE=true
FEATURE_VCS=true
FEATURE_TESTS=true
FEATURE_GRAPH=true
FEATURE_PLANNER=true
FEATURE_POLICY=true

# LLM Provider (choose one)
MODEL_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...

# OR
MODEL_PROVIDER=openai
OPENAI_API_KEY=sk-...

# OR
MODEL_PROVIDER=local
OLLAMA_BASE_URL=http://localhost:11434

# GitHub (for PR creation)
GITHUB_TOKEN=ghp_...

# Policy
POLICY_DENY=**/.env,**/secrets/**,**/.git/**
AUDIT_DIR=.agent/audit
```

---

## 🚀 Quick Start

### Windows

```powershell
# Start server
.\scripts\dev_up.ps1
```

### Unix/Mac

```bash
# Make script executable
chmod +x scripts/dev_up.sh

# Start server
./scripts/dev_up.sh
```

The server will start on `http://localhost:8787`.

---

## 🧪 Verify Installation

### 1. Check Health

```bash
curl http://localhost:8787/health
```

Expected response:
```json
{
  "status": "healthy",
  "features": {
    "llm": true,
    "diffs": true,
    "ide": true,
    "vcs": true,
    "tests": true,
    "graph": true,
    "planner": true,
    "policy": true
  }
}
```

### 2. Test LLM

```bash
curl -X POST http://localhost:8787/llm/complete \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {"role": "user", "content": "Say hello"}
    ]
  }'
```

### 3. Build Code Graph

```bash
curl -X POST http://localhost:8787/index/graph \
  -H "Content-Type: application/json" \
  -d '{
    "project_root": "/path/to/your/repo"
  }'
```

---

## 📁 Directory Structure

After setup, you'll have:

```
your-repo/
├── .agent/
│   ├── index/           # Vector embeddings
│   ├── agent.db         # SQLite database
│   ├── worktrees/       # Isolated Git worktrees
│   │   └── {plan_id}/   # Per-plan worktree
│   ├── graph/           # Code graph cache
│   │   └── {hash}.json
│   ├── dag_state/       # DAG execution state
│   │   └── {exec_id}.json
│   ├── artifacts/       # Test logs
│   │   └── {test_id}.log
│   └── audit/           # Audit logs
│       └── audit_YYYYMMDD.jsonl
├── backend/
├── frontend/
└── .env
```

---

## 🔧 Configuration Details

### Feature Flags

| Flag | Description | Default |
|------|-------------|---------|
| `FEATURE_LLM` | Enable LLM integration | `false` |
| `FEATURE_DIFFS` | Enable diff generation | `false` |
| `FEATURE_IDE` | Enable IDE endpoints | `false` |
| `FEATURE_VCS` | Enable Git worktrees | `false` |
| `FEATURE_TESTS` | Enable test runner | `false` |
| `FEATURE_GRAPH` | Enable code graph | `false` |
| `FEATURE_PLANNER` | Enable DAG planner | `false` |
| `FEATURE_POLICY` | Enable policy enforcement | `true` |

### LLM Providers

#### Anthropic (Claude)
```bash
MODEL_PROVIDER=anthropic
MODEL_ID=claude-3-5-sonnet-20241022
ANTHROPIC_API_KEY=sk-ant-...
```

#### OpenAI (GPT-4)
```bash
MODEL_PROVIDER=openai
MODEL_ID=gpt-4-turbo-preview
OPENAI_API_KEY=sk-...
```

#### Local (Ollama)
```bash
MODEL_PROVIDER=local
MODEL_ID=codellama:13b
OLLAMA_BASE_URL=http://localhost:11434
```

### GitHub Token

Required for PR creation. Create at: https://github.com/settings/tokens

**Required scopes**:
- `repo` - Full repository access
- `workflow` - Update workflows

```bash
GITHUB_TOKEN=ghp_...
```

### Policy Configuration

```bash
# Deny patterns (comma-separated)
POLICY_DENY=**/.env,**/secrets/**,**/.git/**

# Audit log directory
AUDIT_DIR=.agent/audit
```

---

## 🐛 Troubleshooting

### Issue: "LLM feature is disabled"

**Solution**: Set `FEATURE_LLM=true` in `.env` and provide API key.

### Issue: "GitHub token not configured"

**Solution**: Set `GITHUB_TOKEN=ghp_...` in `.env`.

### Issue: "Graph feature is disabled"

**Solution**: Set `FEATURE_GRAPH=true` in `.env`.

### Issue: "No test framework detected"

**Solution**: Ensure your project has:
- Python: `pytest.ini` or `pyproject.toml`
- JavaScript: `jest.config.js`
- Go: `*_test.go` files
- Java: `pom.xml`

### Issue: "Worktree creation failed"

**Possible causes**:
1. Not a Git repository
2. Branch already exists
3. Insufficient permissions

**Solution**:
```bash
# Check if Git repo
git status

# Remove existing worktrees
git worktree prune
```

### Issue: "Tree-sitter parser not found"

**Solution**:
```bash
# Reinstall tree-sitter dependencies
pip install --force-reinstall tree-sitter tree-sitter-languages
```

---

## 📊 Performance Tuning

### Vector Index

```bash
# Adjust chunk size for better embeddings
CHUNK_SIZE=512
CHUNK_OVERLAP=50
MAX_CHUNKS_PER_FILE=100
```

### LLM

```bash
# Increase context window for large files
MODEL_CONTEXT_WINDOW=200000
```

### Test Runner

```bash
# Adjust timeout for slow tests
TASK_TIMEOUT_SECONDS=600
```

---

## 🔒 Security Best Practices

### 1. Protect API Keys

```bash
# Never commit .env
echo ".env" >> .gitignore

# Use environment variables in production
export ANTHROPIC_API_KEY=...
```

### 2. Restrict File Access

```bash
# Limit filesystem read
ALLOW_FS_READ=false

# Deny sensitive paths
POLICY_DENY=**/.env,**/secrets/**,**/.git/**,**/node_modules/**
```

### 3. Review Audit Logs

```bash
# Check audit logs regularly
cat .agent/audit/audit_$(date +%Y%m%d).jsonl | jq
```

### 4. Sandbox Isolation

All writes are confined to `.agent/worktrees/**`. Main repository is **never** modified.

---

## 🧪 Testing

### Run Unit Tests

```bash
pytest backend/tests/
```

### Run with Coverage

```bash
pytest --cov=backend --cov-report=html
```

### Run E2E Tests

```bash
pytest backend/tests/e2e/
```

---

## 📚 API Documentation

### Interactive Docs

Visit: `http://localhost:8787/docs`

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/api/config` | GET | Feature flags |
| `/chat` | POST | Chat with agent |
| `/ide/plan` | POST | Generate plan |
| `/ide/diff` | POST | Generate diffs |
| `/ide/apply` | POST | Apply patches |
| `/vcs/prepare` | POST | Create worktree |
| `/vcs/commit` | POST | Commit changes |
| `/vcs/open-pr` | POST | Create PR |
| `/run/tests` | POST | Run tests |
| `/index/graph` | POST | Build code graph |
| `/graph/query` | GET | Query symbols |

---

## 🚀 Production Deployment

### 1. Environment Variables

Set all required env vars in your deployment platform:
- Railway, Render, Heroku: Use dashboard
- Docker: Use `.env` file or `-e` flags
- Kubernetes: Use ConfigMap/Secret

### 2. Database

SQLite is fine for single-instance deployments. For multi-instance:
- Use PostgreSQL with SQLAlchemy
- Update `DB_PATH` to connection string

### 3. File Storage

For distributed deployments:
- Mount shared volume for `.agent/` directory
- Or use S3/GCS for artifacts

### 4. Monitoring

```bash
# Enable telemetry (future)
FEATURE_TELEMETRY=true

# Check metrics
curl http://localhost:8787/metrics
```

---

## 🎉 You're Ready!

Phase 3 is fully set up. You can now:

1. ✅ Generate multi-file change plans
2. ✅ Apply diffs in isolated worktrees
3. ✅ Run tests automatically
4. ✅ Analyze code graphs
5. ✅ Create pull requests

**Happy coding!** 🚀

