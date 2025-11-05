# Roadmap: From Self-Testing AI to Autonomous Development Platform

**Current Status**: Phase 3.1 Complete ✅  
**Next Milestone**: Phase 3.2 (Real-World Validation)

---

## 📍 Where We Are

### Completed Phases

| Phase | Name | Status | Key Features |
|-------|------|--------|--------------|
| **1.0** | Foundation | ✅ Complete | FastAPI, SQLite, FAISS, Security, Windows-first |
| **2.0** | Intelligence | ✅ Complete | LLM integration, Plans, Diffs, Tool-calling |
| **3.0** | Full Assistant | ✅ Complete | Worktrees, Patch application, Tests, Code graph, DAG planner |
| **3.1** | Self-Test Harness | ✅ Complete | Autonomous validation, 2 scenarios, 9-stage pipeline |

### Current Capabilities

✅ **Code Analysis** - Vector search, embeddings, syntax highlighting  
✅ **LLM Integration** - Anthropic, OpenAI, local (Ollama)  
✅ **Change Planning** - Multi-file plans with risk scoring  
✅ **Diff Generation** - Unified diffs with SHA verification  
✅ **Patch Application** - Conflict detection, sandbox enforcement  
✅ **Test Running** - Multi-framework (pytest, jest, go, maven)  
✅ **Code Graph** - Tree-sitter symbol analysis (6 languages)  
✅ **DAG Execution** - Crash recovery with resume tokens  
✅ **Self-Testing** - Autonomous end-to-end validation  
✅ **Security** - Secret redaction, audit logging, policy enforcement  

---

## 🎯 Phase 3.2: Real-World Validation Layer

**Goal**: Benchmark the assistant on real open-source repositories, not just built-in sandboxes.

### Timeline: 1-2 weeks

### Features

#### 1. Benchmark Orchestration
**New Service**: `backend/services/benchmark.py`

- Clone repos to `.agent/benchmarks/{repo_name}/`
- Execute sequence: index → plan → diff → apply → tests
- Record metrics: latency, success rate, coverage
- Support multiple scenarios per repo

**Endpoints**:
- `POST /benchmark/run` - Start benchmark
- `GET /benchmark/status?run_id=...` - Poll status
- `GET /benchmark/report?run_id=...` - Get results
- `DELETE /benchmark/cleanup?run_id=...` - Remove clone

#### 2. Benchmark Scenarios

**Curated Repos**:
- `flask/flask` - Python web framework (small)
- `requests/requests` - Python HTTP library (medium)
- `fastapi/fastapi` - Python async framework (medium)
- `lodash/lodash` - JavaScript utility library (large)

**Scenarios**:
- "Add type hints to 5 functions"
- "Refactor deprecated API usage"
- "Add missing docstrings"
- "Fix security vulnerability"

#### 3. Metrics Collection

**Per-Benchmark Metrics**:
```json
{
  "repo": "flask/flask",
  "scenario": "add-type-hints",
  "duration_ms": 45000,
  "stages": {
    "index": {"duration_ms": 5000, "files": 250},
    "plan": {"duration_ms": 8000, "risk_score": 0.3},
    "diff": {"duration_ms": 6000, "files": 5},
    "apply": {"duration_ms": 2000, "applied": 5, "rejected": 0},
    "tests": {"duration_ms": 24000, "passed": 150, "failed": 0}
  },
  "success": true,
  "degraded_count": 0,
  "coverage": 87.5
}
```

#### 4. Report Generation

**Markdown Report**:
```markdown
# Benchmark Report: flask/flask

**Scenario**: Add type hints to 5 functions  
**Duration**: 45.0s  
**Success**: ✅  

## Stages
- Index: 5.0s (250 files)
- Plan: 8.0s (risk: 0.3)
- Diff: 6.0s (5 files)
- Apply: 2.0s (5 applied, 0 rejected)
- Tests: 24.0s (150 passed, 0 failed)

## Coverage
- Before: 85.2%
- After: 87.5%
- Delta: +2.3%
```

### Acceptance Criteria

- ✅ Runs without human input
- ✅ All writes confined to `.agent/benchmarks/**`
- ✅ Produces reproducible metrics
- ✅ Completes in < 5 minutes per repo
- ✅ Generates Markdown + JSON reports

### Implementation Files

- `backend/services/benchmark.py` - Orchestration
- `backend/api/routes_benchmark.py` - API routes
- `backend/services/benchmark_scenarios.py` - Scenario definitions
- `.agent/benchmarks/` - Temporary clones
- `.agent/benchmark_reports/` - Generated reports

---

## 🧭 Phase 3.3: Developer Experience (VS Code + Web UI)

**Goal**: Full human-in-the-loop UX with visual feedback.

### Timeline: 2-3 weeks

### Features

#### 1. VS Code Extension MVP

**Package**: `vscode-extension/`

**Commands**:
- `Agent: Explain Selection` - Analyze selected code
- `Agent: Refactor` - Generate refactoring plan
- `Agent: Run Tests` - Execute tests in worktree
- `Agent: Open PR` - Create pull request

**Features**:
- WebSocket client for real-time events
- Diff preview with accept/reject
- Test results panel
- Worktree status indicator

**Tech Stack**:
- TypeScript
- VS Code Extension API
- WebSocket client
- REST API client

#### 2. Web UI Dashboard

**Package**: `frontend-v2/` (React/Vue/Svelte)

**Tabs**:
1. **Chat** - Interactive conversation with agent
2. **Plans** - View/approve change plans
3. **Diffs** - Preview unified diffs
4. **Worktrees** - Manage active worktrees
5. **Self-Tests** - Watch autonomous validation
6. **Audit Logs** - Browse security logs
7. **Benchmarks** - View performance metrics

**Features**:
- Real-time WebSocket updates
- Syntax-highlighted diffs
- Test result streaming
- Audit log filtering
- Benchmark charts

**Tech Stack**:
- React + TypeScript
- TailwindCSS
- WebSocket client
- Chart.js for metrics

#### 3. IDE Bridge Protocol

**Specification**: `docs/IDE_BRIDGE_PROTOCOL.md`

Define standard protocol for IDE integration:
- Request/response formats
- WebSocket event schemas
- Error handling
- Authentication (API keys)

### Acceptance Criteria

- ✅ User can visually watch self-test execution
- ✅ Diffs shown with syntax highlighting
- ✅ Test results stream in real-time
- ✅ Worktree status visible
- ✅ Audit logs searchable

### Implementation Files

- `vscode-extension/` - VS Code extension
- `frontend-v2/` - React dashboard
- `docs/IDE_BRIDGE_PROTOCOL.md` - Protocol spec

---

## 🔍 Phase 3.4: Continuous Assurance (Autonomous CI)

**Goal**: The assistant maintains its own health between releases.

### Timeline: 1 week

### Features

#### 1. Self-Check Endpoint

**New Endpoint**: `POST /selfcheck/run`

**Behavior**:
- Runs all self-tests
- Runs benchmarks on curated repos
- Collects metrics
- Fails if degraded events > 0 or coverage < target

**Schedule**: Nightly via cron or GitHub Actions

#### 2. GitHub Actions Integration

**File**: `.github/workflows/selfcheck.yml`

```yaml
name: Self-Check

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM daily
  workflow_dispatch:

jobs:
  selfcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -e .
      - name: Run self-check
        run: |
          export FEATURE_SELFTEST=true
          export FEATURE_VCS=true
          export FEATURE_DIFFS=true
          export FEATURE_TESTS=true
          curl -X POST http://localhost:8787/selfcheck/run
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: selfcheck-report
          path: .agent/selfcheck_reports/
```

#### 3. Status Badge

**README Badge**:
```markdown
[![Self-Check](https://github.com/user/repo/actions/workflows/selfcheck.yml/badge.svg)](https://github.com/user/repo/actions/workflows/selfcheck.yml)
```

### Acceptance Criteria

- ✅ One-line badge in README
- ✅ Nightly automated runs
- ✅ Fails CI on degraded events
- ✅ Uploads artifacts
- ✅ Email notifications on failure

### Implementation Files

- `backend/api/routes_selfcheck.py` - Self-check endpoint
- `.github/workflows/selfcheck.yml` - CI workflow
- `.agent/selfcheck_reports/` - Generated reports

---

## 🧠 Phase 3.5: Knowledge & Memory Expansion

**Goal**: Long-term context beyond one session.

### Timeline: 2 weeks

### Features

#### 1. Vector Memory v2

**New Database**: `memory/vector_longterm.db`

**Schema**:
```sql
CREATE TABLE vector_memory (
    id TEXT PRIMARY KEY,
    scope TEXT NOT NULL,  -- 'org' | 'project' | 'global'
    type TEXT NOT NULL,   -- 'plan' | 'diff' | 'test' | 'conversation'
    embedding BLOB NOT NULL,
    content TEXT NOT NULL,
    metadata JSON,
    ttl_days INTEGER,
    created_at TIMESTAMP,
    accessed_at TIMESTAMP
);
```

**Features**:
- Store embeddings of all plans, diffs, tests, conversations
- Queryable via `/memory/search?q=...&scope=...`
- Automatic TTL (time-to-live) expiration
- Scope-based access control

#### 2. Memory Search

**Endpoint**: `GET /memory/search`

**Query Parameters**:
- `q` - Search query
- `scope` - org | project | global
- `type` - plan | diff | test | conversation
- `limit` - Max results (default: 10)

**Response**:
```json
{
  "results": [
    {
      "id": "mem_abc123",
      "type": "plan",
      "content": "Refactor authentication to use JWT",
      "similarity": 0.92,
      "metadata": {
        "plan_id": "plan_def456",
        "risk_score": 0.3,
        "files_count": 5
      },
      "created_at": "2025-11-01T12:34:56Z"
    }
  ],
  "source": "memory"
}
```

#### 3. Memory Integration

**Planner Enhancement**:
- Query memory before generating plan
- Include similar past plans in context
- Learn from past successes/failures

**Example**:
```python
# In planner.py
similar_plans = await memory.search(
    query=goal,
    scope="project",
    type="plan",
    limit=3
)

# Include in LLM prompt
prompt += f"\n\nSimilar past plans:\n{similar_plans}"
```

### Acceptance Criteria

- ✅ Memory recall improves plan accuracy
- ✅ Search returns relevant results in < 200ms
- ✅ TTL expiration works automatically
- ✅ Scope-based access enforced

### Implementation Files

- `backend/services/memory_v2.py` - Vector memory service
- `backend/api/routes_memory_v2.py` - Memory search endpoint
- `memory/vector_longterm.db` - SQLite database

---

## 🧰 Phase 3.6: Multi-Agent Mode (Parallel Roles)

**Goal**: Divide labor safely inside the DAG for scalability.

### Timeline: 2-3 weeks

### Features

#### 1. Agent Roles

| Role | Purpose | Inputs | Outputs |
|------|---------|--------|---------|
| **Planner** | Generate change plan | Goal, project root | Plan JSON |
| **Runner** | Execute Plan → Diff → Apply | Plan ID, worktree | Applied files |
| **Reviewer** | Validate code quality | Applied files | Review report |
| **Tester** | Run and summarize tests | Worktree path | Test results |
| **DocWriter** | Update docs | Changes summary | Updated README/CHANGELOG |

#### 2. Enhanced DAG Planner

**New DAG Structure**:
```
           ┌─────────┐
           │ Planner │
           └────┬────┘
                │
        ┌───────┴───────┐
        │               │
   ┌────▼────┐    ┌────▼────┐
   │ Runner  │    │DocWriter│
   └────┬────┘    └────┬────┘
        │               │
   ┌────▼────┐         │
   │Reviewer │         │
   └────┬────┘         │
        │               │
   ┌────▼────┐         │
   │ Tester  │         │
   └────┬────┘         │
        │               │
        └───────┬───────┘
                │
           ┌────▼────┐
           │   PR    │
           └─────────┘
```

**Features**:
- Parallel execution where possible
- Each role logs independently
- Crash-resume still works
- Role-specific error handling

#### 3. Role Implementation

**Base Class**:
```python
class AgentRole(ABC):
    """Base class for agent roles."""
    
    @abstractmethod
    async def execute(
        self,
        inputs: dict[str, Any],
        context: ExecutionContext,
    ) -> dict[str, Any]:
        """Execute role-specific task."""
        pass
    
    @abstractmethod
    def validate_inputs(self, inputs: dict[str, Any]) -> bool:
        """Validate inputs before execution."""
        pass
```

**Example Role**:
```python
class ReviewerRole(AgentRole):
    """Code quality reviewer."""
    
    async def execute(self, inputs, context):
        applied_files = inputs["applied_files"]
        
        # Run linters
        lint_results = await self._run_linters(applied_files)
        
        # Check style
        style_results = await self._check_style(applied_files)
        
        # Generate report
        return {
            "passed": lint_results["passed"] and style_results["passed"],
            "issues": lint_results["issues"] + style_results["issues"],
            "score": self._calculate_score(lint_results, style_results),
        }
```

### Acceptance Criteria

- ✅ Each role logs independently
- ✅ Crash-resume works across roles
- ✅ Parallel execution reduces total time
- ✅ Role failures don't crash entire pipeline

### Implementation Files

- `backend/services/agent_roles.py` - Role base class + implementations
- `backend/services/dag_planner_v2.py` - Enhanced DAG with roles
- `backend/services/reviewer.py` - Code reviewer role
- `backend/services/doc_writer.py` - Documentation writer role

---

## 🧑‍💼 Phase 4.0: Enterprise & Monetization Prep

**Goal**: Package as a professional, commercial-ready product.

### Timeline: 3-4 weeks

### Features

#### 1. Multi-User & API Keys

**New Tables**:
```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    api_key TEXT UNIQUE NOT NULL,
    role TEXT NOT NULL,  -- 'admin' | 'user' | 'viewer'
    quota_tokens INTEGER,
    created_at TIMESTAMP
);

CREATE TABLE api_keys (
    key TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    name TEXT,
    scopes TEXT,  -- JSON array
    expires_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Features**:
- API key authentication
- Per-user worktrees (`.agent/worktrees/{user_id}/{plan_id}/`)
- Per-user audit logs
- Quota enforcement

**Middleware**:
```python
@app.middleware("http")
async def authenticate(request: Request, call_next):
    api_key = request.headers.get("X-API-Key")
    if not api_key:
        return JSONResponse(status_code=401, content={"error": "API key required"})
    
    user = await get_user_by_api_key(api_key)
    if not user:
        return JSONResponse(status_code=401, content={"error": "Invalid API key"})
    
    request.state.user = user
    return await call_next(request)
```

#### 2. Policy Dashboard

**Web UI**: `frontend-v2/admin/`

**Features**:
- Manage deny-globs
- Toggle network egress
- Set retention policies
- View user quotas
- Audit log search

**Endpoints**:
- `GET /admin/policies` - List policies
- `PUT /admin/policies` - Update policies
- `GET /admin/users` - List users
- `POST /admin/users` - Create user
- `GET /admin/audit` - Search audit logs

#### 3. Usage Billing Hook

**New Service**: `backend/services/billing.py`

**Features**:
- Track token usage per user
- Track API calls per endpoint
- Local credit counter
- Webhook for external metering (Stripe, etc.)

**Metrics**:
```json
{
  "user_id": "user_abc123",
  "period": "2025-11",
  "usage": {
    "llm_tokens": 1500000,
    "api_calls": 5000,
    "worktrees_created": 50,
    "tests_run": 200
  },
  "cost_usd": 45.00
}
```

#### 4. Documentation

**New Files**:
- `OPERATIONS.md` - Deployment, scaling, monitoring
- `SECURITY.md` - Security model, compliance
- `LICENSE.md` - Commercial license terms
- `DEPLOYMENT.md` - Docker, Kubernetes, cloud providers
- `PRICING.md` - Pricing tiers, usage limits

**Example Pricing Tiers**:
| Tier | Price | LLM Tokens | API Calls | Worktrees |
|------|-------|------------|-----------|-----------|
| Free | $0 | 100K/mo | 1K/mo | 5 |
| Pro | $29/mo | 1M/mo | 10K/mo | 50 |
| Team | $99/mo | 5M/mo | 50K/mo | 200 |
| Enterprise | Custom | Unlimited | Unlimited | Unlimited |

### Acceptance Criteria

- ✅ Multi-user authentication works
- ✅ API keys scoped per user
- ✅ Policy dashboard functional
- ✅ Usage tracking accurate
- ✅ Documentation complete

### Implementation Files

- `backend/services/auth.py` - Authentication
- `backend/services/billing.py` - Usage tracking
- `backend/api/routes_admin.py` - Admin endpoints
- `frontend-v2/admin/` - Admin dashboard
- `OPERATIONS.md`, `DEPLOYMENT.md`, `PRICING.md` - Docs

---

## 📊 Complete Roadmap Summary

| Phase | Name | Timeline | Focus | Key Outcome |
|-------|------|----------|-------|-------------|
| **3.2** | Real-World Validation | 1-2 weeks | Benchmark on real repos | Quantitative metrics |
| **3.3** | Developer Experience | 2-3 weeks | VS Code + Web UI | Visual assistant |
| **3.4** | Continuous Assurance | 1 week | Autonomous CI | Self-maintaining system |
| **3.5** | Memory v2 | 2 weeks | Long-term learning | Adaptive assistant |
| **3.6** | Multi-Agent | 2-3 weeks | Parallel roles | Scalable execution |
| **4.0** | Enterprise | 3-4 weeks | Multi-user + billing | Commercial readiness |

**Total Timeline**: ~12-16 weeks (3-4 months)

---

## 🎯 Success Metrics

### Phase 3.2 (Benchmarks)
- ✅ 10+ repos benchmarked
- ✅ 90%+ success rate
- ✅ < 5 min per repo
- ✅ Reproducible metrics

### Phase 3.3 (UX)
- ✅ VS Code extension published
- ✅ Web UI deployed
- ✅ 100+ daily active users

### Phase 3.4 (CI)
- ✅ Nightly self-checks passing
- ✅ 0 degraded events
- ✅ 90%+ test coverage

### Phase 3.5 (Memory)
- ✅ 10K+ memories stored
- ✅ < 200ms search latency
- ✅ 20%+ plan accuracy improvement

### Phase 3.6 (Multi-Agent)
- ✅ 5 roles implemented
- ✅ 40%+ time reduction via parallelism
- ✅ Crash-resume works across roles

### Phase 4.0 (Enterprise)
- ✅ 100+ paying customers
- ✅ 99.9% uptime
- ✅ SOC 2 compliance
- ✅ $10K+ MRR

---

## 🚀 Getting Started

### Immediate Next Steps (Phase 3.2)

1. **Create benchmark service**:
   ```bash
   touch backend/services/benchmark.py
   touch backend/api/routes_benchmark.py
   ```

2. **Define benchmark scenarios**:
   ```bash
   touch backend/services/benchmark_scenarios.py
   ```

3. **Add benchmark routes to app**:
   ```python
   # backend/app.py
   from backend.api import routes_benchmark
   app.include_router(routes_benchmark.router)
   ```

4. **Test on first repo**:
   ```bash
   curl -X POST http://localhost:8787/benchmark/run \
     -d '{"repo": "flask/flask", "scenario": "add-type-hints"}'
   ```

---

## 📚 Resources

### Documentation to Create
- `docs/BENCHMARKING.md` - Benchmark guide
- `docs/IDE_INTEGRATION.md` - IDE extension guide
- `docs/MULTI_AGENT.md` - Multi-agent architecture
- `docs/ENTERPRISE.md` - Enterprise features

### External Dependencies
- **VS Code Extension API** - https://code.visualstudio.com/api
- **React** - https://react.dev
- **Stripe API** - https://stripe.com/docs/api (for billing)
- **Docker** - https://docs.docker.com (for deployment)

---

## 🎉 Vision

By the end of Phase 4.0, we will have:

✅ **Autonomous AI Coding Assistant** that can:
- Analyze any codebase
- Generate safe, tested changes
- Validate itself continuously
- Learn from past experiences
- Scale with parallel execution
- Serve enterprise customers

✅ **Commercial Product** with:
- Multi-user authentication
- Usage-based billing
- Policy management
- Professional documentation
- Enterprise support

✅ **Production Platform** with:
- 99.9% uptime
- SOC 2 compliance
- Kubernetes deployment
- Monitoring & alerting
- Disaster recovery

**The agent will be a complete, production-ready, commercially viable autonomous development platform.** 🚀

---

**Current Status**: Phase 3.1 Complete ✅  
**Next Milestone**: Phase 3.2 (Real-World Validation) 🎯  
**Target Completion**: Q2 2026

