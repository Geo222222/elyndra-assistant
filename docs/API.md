# API Reference - Phase 3.4

Complete API documentation for all endpoints and WebSocket events.

## Base URL

```
http://localhost:8000
```

## Authentication

Currently no authentication required for local development.  
In production, use API keys or OAuth tokens.

---

## Core Endpoints

### Health Check

#### `GET /health`

Check API health and feature flags.

**Response**:
```json
{
  "status": "healthy",
  "version": "0.1.0",
  "features": {
    "llm": true,
    "confidence": true,
    "quick": true,
    "benchmark": true,
    "selfcheck": true,
    "swarm": true,
    "review": true,
    "docs": true,
    "security": true,
    "heal": true,
    "memory_v2": true,
    "vscode_bridge": true
  },
  "source": "system"
}
```

---

### Configuration

#### `GET /api/config`

Get current configuration and capabilities.

**Response**:
```json
{
  "llm_enabled": true,
  "llm_provider": "anthropic",
  "embedding_model": "sentence-transformers/all-MiniLM-L6-v2",
  "features": {...},
  "source": "system"
}
```

---

## Chat & Messaging

### WebSocket Chat Stream

#### `WS /chat/stream?session_id=<id>`

Real-time chat with AI assistant.

**Send**:
```json
{
  "message": "Analyze this codebase",
  "capabilities": {
    "read_files": true,
    "write_files": false,
    "execute_commands": false
  },
  "context": {
    "project_root": "/path/to/project",
    "current_file": "backend/app.py",
    "languages": ["python"],
    "frameworks": ["fastapi"]
  }
}
```

**Receive** (streaming events):

**1. Token Event**:
```json
{
  "type": "token",
  "text": "I'll analyze ",
  "source": "llm"
}
```

**2. Tool Call Event**:
```json
{
  "type": "tool_call",
  "tool": "read_file",
  "args": {"path": "backend/app.py"},
  "source": "llm"
}
```

**3. Tool Result Event**:
```json
{
  "type": "tool_result",
  "tool": "read_file",
  "result": "...",
  "source": "system"
}
```

**4. Final Event** (with confidence):
```json
{
  "type": "final",
  "text": "Analysis complete...",
  "confidence": 0.87,
  "reasoning": "Analyzed 15 files • Found 3 patterns • High code quality",
  "sources": ["file://backend/app.py", "code_graph://project"],
  "source": "llm"
}
```

---

## Quick Actions

### Quick Edit

#### `POST /quick/edit`

Generate inline edit diff.

**Request**:
```json
{
  "code": "def hello(): pass",
  "instruction": "Add docstring and type hints",
  "language": "python"
}
```

**Response**:
```json
{
  "diff": "--- a/example.py\n+++ b/example.py\n...",
  "confidence": 0.89,
  "reasoning": "Added comprehensive docstring and type annotations",
  "source": "llm"
}
```

### Quick Explain

#### `POST /quick/explain`

Explain code with references.

**Request**:
```json
{
  "code": "async def process():\n    await asyncio.sleep(1)",
  "language": "python"
}
```

**Response**:
```json
{
  "explanation": "This is an async function...",
  "references": ["asyncio.sleep", "async/await"],
  "confidence": 0.92,
  "source": "llm"
}
```

### Quick Test

#### `POST /quick/test`

Generate unit tests.

**Request**:
```json
{
  "code": "def add(a, b): return a + b",
  "language": "python"
}
```

**Response**:
```json
{
  "tests": "def test_add():\n    assert add(1, 2) == 3",
  "framework": "pytest",
  "confidence": 0.91,
  "source": "llm"
}
```

### Quick Doc

#### `POST /quick/doc`

Generate documentation.

**Request**:
```json
{
  "code": "def calculate(x): return x * 2",
  "language": "python",
  "doc_type": "docstring"
}
```

**Response**:
```json
{
  "documentation": "\"\"\"Calculate double of input.\\n\\nArgs:\\n    x: Input value\\n\\nReturns:\\n    Double of x\\n\"\"\"",
  "confidence": 0.88,
  "source": "llm"
}
```

---

## Benchmarking

### Start Benchmark

#### `POST /benchmark/run`

Run benchmark on repository.

**Request**:
```json
{
  "repo_url": "https://github.com/user/repo.git"
}
```

**Response**:
```json
{
  "run_id": "uuid",
  "repo_url": "https://github.com/user/repo.git",
  "status": "started",
  "source": "system"
}
```

### Benchmark Status

#### `GET /benchmark/status?run_id=<id>`

Get benchmark progress.

**Response**:
```json
{
  "run_id": "uuid",
  "status": "completed",
  "metrics": {
    "planning_latency_ms": 1234,
    "diff_success_rate": 0.95,
    "test_pass_rate": 0.93,
    "coverage": 0.85,
    "degraded_count": 0,
    "duration_ms": 5432
  },
  "source": "system"
}
```

### Benchmark Report

#### `GET /benchmark/report?run_id=<id>`

Get benchmark report.

**Response**:
```json
{
  "run_id": "uuid",
  "markdown": "# Benchmark Report...",
  "metrics": {...},
  "source": "system"
}
```

---

## Self-Check

### Start Self-Check

#### `POST /selfcheck/run`

Run autonomous self-check (selftest + benchmark).

**Response**:
```json
{
  "id": "uuid",
  "status": "started",
  "source": "system"
}
```

### Self-Check Status

#### `GET /selfcheck/status?id=<id>`

Get self-check status.

**Response**:
```json
{
  "id": "uuid",
  "status": "completed",
  "passed": true,
  "stage": "complete",
  "metrics": {
    "tests_passed": 45,
    "tests_failed": 0,
    "coverage": 0.87,
    "benchmark_success_rate": 0.95
  },
  "artifacts_path": ".agent/selfcheck/uuid",
  "source": "system"
}
```

---

## Swarm Orchestration

### Start Swarm

#### `POST /swarm/run`

Run multi-agent swarm.

**Request**:
```json
{
  "task": "Implement user authentication",
  "project_root": "/path/to/project"
}
```

**Response**:
```json
{
  "swarm_id": "uuid",
  "task": "Implement user authentication",
  "status": "started",
  "source": "system"
}
```

### Swarm Status

#### `GET /swarm/status?swarm_id=<id>`

Get swarm results.

**Response**:
```json
{
  "swarm_id": "uuid",
  "status": "completed",
  "results": {
    "planner": {...},
    "runner": {...},
    "reviewer": {...},
    "tester": {...},
    "docwriter": {...},
    "security": {...},
    "metrics": {
      "duration_ms": 3456,
      "parallelization_gain": 0.35,
      "agents_succeeded": 6,
      "agents_total": 6
    }
  },
  "source": "system"
}
```

---

## Code Review

### Start Review

#### `POST /review/pr`

Start code review.

**Request**:
```json
{
  "project_root": "/path/to/project",
  "files": ["backend/app.py", "backend/services/example.py"]
}
```

**Response**:
```json
{
  "review_id": "uuid",
  "findings": [
    {
      "severity": "error",
      "category": "type_safety",
      "message": "Missing type annotation",
      "file": "backend/app.py",
      "line": 10,
      "suggestion": "Add type hint",
      "confidence": 0.92
    }
  ],
  "fix_diffs": [...],
  "metrics": {
    "errors": 2,
    "warnings": 5,
    "info": 3,
    "total": 10
  },
  "source": "system"
}
```

### Review Status

#### `GET /review/status?review_id=<id>`

Get review report.

### Apply Fixes

#### `POST /review/apply`

Apply review fixes.

**Request**:
```json
{
  "review_id": "uuid",
  "fix_indices": [0, 2, 5]
}
```

---

## Documentation Generation

### Generate Docs

#### `POST /docs/generate`

Generate documentation.

**Request**:
```json
{
  "project_root": "/path/to/project",
  "doc_types": ["docstring", "readme", "api"]
}
```

**Response**:
```json
{
  "doc_id": "uuid",
  "doc_diffs": [
    {
      "type": "docstring",
      "file": "backend/app.py",
      "diff": "..."
    }
  ],
  "metrics": {
    "files_documented": 3
  },
  "source": "system"
}
```

### Docs Status

#### `GET /docs/status?doc_id=<id>`

Get documentation status.

---

## Security Scanning

### Start Scan

#### `POST /security/scan`

Run security scan.

**Request**:
```json
{
  "project_root": "/path/to/project",
  "scan_types": ["sast", "dependencies", "secrets"]
}
```

**Response**:
```json
{
  "scan_id": "uuid",
  "findings": [
    {
      "type": "sast",
      "severity": "high",
      "category": "sql_injection",
      "message": "Potential SQL injection",
      "file": "backend/db.py",
      "line": 45,
      "recommendation": "Use parameterized queries",
      "confidence": 0.85
    }
  ],
  "metrics": {
    "total_findings": 5,
    "critical": 1,
    "high": 2,
    "medium": 1,
    "low": 1
  },
  "source": "system"
}
```

### Scan Status

#### `GET /security/status?scan_id=<id>`

Get scan results.

---

## Self-Healing

### Start Healing

#### `POST /heal/run`

Run self-healing process.

**Request**:
```json
{
  "project_root": "/path/to/project",
  "test_failures": [
    {
      "test": "test_example",
      "file": "tests/test_example.py",
      "error": "AssertionError: Expected 42, got 41"
    }
  ]
}
```

**Response**:
```json
{
  "heal_id": "uuid",
  "patches": [
    {
      "test": "test_example",
      "file": "backend/example.py",
      "diff": "...",
      "verified": true,
      "confidence": 0.88
    }
  ],
  "metrics": {
    "failures_detected": 1,
    "patches_generated": 1,
    "patches_verified": 1,
    "success_rate": 1.0
  },
  "source": "system"
}
```

### Heal Status

#### `GET /heal/status?heal_id=<id>`

Get healing results.

---

## Vector Memory v2

### Store Memory

#### `POST /memory/store`

Store content in vector memory.

**Request**:
```json
{
  "content": "This is a plan for implementing authentication...",
  "content_type": "plan",
  "metadata": {
    "project": "my-app",
    "author": "user"
  },
  "scope": "project"
}
```

**Response**:
```json
{
  "memory_id": "uuid",
  "scope": "project",
  "content_type": "plan",
  "source": "system"
}
```

### Search Memory

#### `POST /memory/search`

Search vector memory.

**Request**:
```json
{
  "query": "authentication implementation",
  "scope": "project",
  "top_k": 5,
  "content_type": "plan"
}
```

**Response**:
```json
{
  "query": "authentication implementation",
  "results": [
    {
      "id": "uuid",
      "content": "This is a plan for...",
      "content_type": "plan",
      "score": 0.12,
      "timestamp": 1699999999
    }
  ],
  "count": 5,
  "source": "system"
}
```

### Memory Stats

#### `GET /memory/stats?scope=project`

Get memory statistics.

**Response**:
```json
{
  "scope": "project",
  "total_entries": 42,
  "index_size": 42,
  "dimension": 384,
  "source": "system"
}
```

---

## VS Code Bridge

### Create Bridge

#### `POST /bridge/vscode`

Create VS Code extension bridge.

**Request**:
```json
{
  "extension_version": "1.0.0",
  "workspace_path": "/path/to/workspace"
}
```

**Response**:
```json
{
  "ws_token": "secure-token",
  "session_id": "uuid",
  "ws_url": "ws://localhost:8000/chat/stream?session_id=uuid",
  "permissions": {
    "read_files": true,
    "write_files": false,
    "access_chat": true
  },
  "expires_at": 1699999999,
  "source": "system"
}
```

### Bridge Status

#### `GET /bridge/status?session_id=<id>`

Get bridge status.

---

## WebSocket Events

### Chat Events

- `chat:token` - Token streaming
- `chat:tool_call` - Tool execution
- `chat:tool_result` - Tool result
- `chat:final` - Final response with confidence

### Execution Events

- `execution:start` - Task started
- `execution:progress` - Progress update
- `execution:complete` - Task completed

### Benchmark Events

- `benchmark:update` - Progress update
- `benchmark:complete` - Benchmark finished

### Self-Check Events

- `selfcheck:progress` - Stage progress
- `selfcheck:complete` - Check finished

### Swarm Events

- `swarm:update` - Pipeline progress
- `swarm:complete` - Swarm finished
- `agent:activity` - Individual agent activity

### Review Events

- `review:start` - Review started
- `review:complete` - Review finished

### Docs Events

- `docs:start` - Doc generation started
- `docs:complete` - Docs finished

### Security Events

- `security:start` - Scan started
- `security:complete` - Scan finished

### Heal Events

- `heal:start` - Healing started
- `heal:progress` - Healing progress
- `heal:complete` - Healing finished

---

## Error Responses

### Degraded Response (Feature Disabled)

```json
{
  "degraded": true,
  "source": "system",
  "error": "Feature disabled"
}
```

**HTTP Status**: `404`

### Service Error

```json
{
  "degraded": true,
  "source": "system",
  "error": "Service temporarily unavailable"
}
```

**HTTP Status**: `503`

---

## Feature Flags

Control features via environment variables:

- `FEATURE_LLM` - LLM integration
- `FEATURE_CONFIDENCE` - Confidence metadata
- `FEATURE_QUICK` - Quick actions
- `FEATURE_BENCHMARK` - Benchmarking
- `FEATURE_SELFCHECK` - Self-check
- `FEATURE_SWARM` - Multi-agent swarm
- `FEATURE_REVIEW` - Code review
- `FEATURE_DOCS` - Doc generation
- `FEATURE_SECURITY` - Security scanning
- `FEATURE_HEAL` - Self-healing
- `FEATURE_MEMORY_V2` - Vector memory
- `FEATURE_VSCODE_BRIDGE` - VS Code extension

---

## Rate Limits

Currently no rate limits for local development.  
In production, implement per-user/per-IP rate limiting.

---

## Versioning

API version: `v1`  
Current implementation: Phase 3.4

---

## Support

For issues or questions, see:
- `OPERATIONS.md` - Operational guide
- `UX_GUIDE.md` - UI/UX mapping
- `SECURITY.md` - Security model
