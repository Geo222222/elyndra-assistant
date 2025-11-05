# Phase 3.2 Quick Start: Real-World Validation

**Goal**: Implement benchmarking on real open-source repositories.

---

## 🎯 Overview

Phase 3.2 adds the ability to benchmark the agent on **real-world codebases**, not just built-in test scenarios. This provides:

1. **Quantitative metrics** - Success rates, latency, coverage
2. **Reproducible results** - Same repo + scenario = same outcome
3. **Continuous validation** - Prove the agent works on diverse codebases
4. **Performance insights** - Identify bottlenecks and optimization opportunities

---

## 📋 Implementation Checklist

### 1. Create Benchmark Service
**File**: `backend/services/benchmark.py`

**Key Classes**:
- `BenchmarkOrchestrator` - Main orchestration
- `BenchmarkRun` - Run state tracking
- `BenchmarkScenario` - Scenario definition

**Key Methods**:
- `run_benchmark()` - Execute full benchmark
- `clone_repo()` - Clone to `.agent/benchmarks/`
- `execute_pipeline()` - Run index → plan → diff → apply → tests
- `collect_metrics()` - Gather performance data
- `generate_report()` - Create Markdown + JSON

### 2. Define Benchmark Scenarios
**File**: `backend/services/benchmark_scenarios.py`

**Curated Repos**:
```python
BENCHMARK_REPOS = {
    "flask": {
        "url": "https://github.com/pallets/flask",
        "scenarios": [
            {
                "name": "add-type-hints",
                "goal": "Add type hints to 5 core functions",
                "files": ["src/flask/app.py", "src/flask/helpers.py"],
            },
            {
                "name": "refactor-deprecated",
                "goal": "Replace deprecated API usage",
                "files": ["src/flask/cli.py"],
            },
        ],
    },
    "requests": {
        "url": "https://github.com/psf/requests",
        "scenarios": [
            {
                "name": "add-docstrings",
                "goal": "Add missing docstrings to public methods",
                "files": ["requests/api.py", "requests/sessions.py"],
            },
        ],
    },
}
```

### 3. Add API Routes
**File**: `backend/api/routes_benchmark.py`

**Endpoints**:
```python
@router.post("/benchmark/run")
async def run_benchmark(request: dict[str, Any]) -> JSONResponse:
    """Start benchmark run."""
    pass

@router.get("/benchmark/status")
async def get_status(run_id: str) -> JSONResponse:
    """Get benchmark status."""
    pass

@router.get("/benchmark/report")
async def get_report(run_id: str) -> JSONResponse:
    """Get benchmark report."""
    pass

@router.delete("/benchmark/cleanup")
async def cleanup(run_id: str) -> JSONResponse:
    """Clean up benchmark clone."""
    pass
```

### 4. Register Routes
**File**: `backend/app.py`

```python
from backend.api import routes_benchmark

app.include_router(routes_benchmark.router)
```

### 5. Add Feature Flag
**File**: `backend/services/config.py`

```python
feature_benchmark: bool = Field(default=False, alias="FEATURE_BENCHMARK")
```

---

## 🔧 Implementation Template

### Benchmark Service Skeleton

```python
"""Benchmark service for real-world validation."""

import json
import subprocess
import uuid
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import Any

from backend.services.config import get_settings
from backend.services.logging import get_logger

logger = get_logger(__name__)


@dataclass
class BenchmarkRun:
    """Benchmark run state."""
    
    run_id: str
    repo: str
    scenario: str
    stage: str
    metrics: dict[str, Any]
    created_at: datetime
    updated_at: datetime


class BenchmarkOrchestrator:
    """Orchestrate benchmark execution."""
    
    def __init__(self) -> None:
        """Initialize orchestrator."""
        self.settings = get_settings()
        self.benchmarks_dir = Path(".agent/benchmarks")
        self.benchmarks_dir.mkdir(parents=True, exist_ok=True)
    
    async def run_benchmark(
        self,
        repo: str,
        scenario: str,
    ) -> BenchmarkRun:
        """
        Run benchmark on repo.
        
        Args:
            repo: Repository name
            scenario: Scenario name
            
        Returns:
            BenchmarkRun with results
        """
        run_id = str(uuid.uuid4())[:8]
        
        # Create run
        run = BenchmarkRun(
            run_id=run_id,
            repo=repo,
            scenario=scenario,
            stage="clone",
            metrics={},
            created_at=datetime.utcnow(),
            updated_at=datetime.utcnow(),
        )
        
        try:
            # Stage 1: Clone repo
            repo_path = await self._clone_repo(run, repo)
            
            # Stage 2: Index codebase
            await self._index_codebase(run, repo_path)
            
            # Stage 3: Generate plan
            await self._generate_plan(run, repo_path, scenario)
            
            # Stage 4: Generate diffs
            await self._generate_diffs(run, repo_path)
            
            # Stage 5: Apply patches
            await self._apply_patches(run, repo_path)
            
            # Stage 6: Run tests
            await self._run_tests(run, repo_path)
            
            # Stage 7: Generate report
            await self._generate_report(run)
            
            run.stage = "complete"
            return run
            
        except Exception as e:
            logger.error(f"Benchmark failed: {e}", exc_info=True)
            run.stage = "failed"
            run.metrics["error"] = str(e)
            raise
    
    async def _clone_repo(self, run: BenchmarkRun, repo: str) -> Path:
        """Clone repository."""
        import time
        start = time.time()
        
        repo_path = self.benchmarks_dir / run.run_id / repo
        repo_path.parent.mkdir(parents=True, exist_ok=True)
        
        # Clone
        subprocess.run(
            ["git", "clone", f"https://github.com/{repo}", str(repo_path)],
            check=True,
            capture_output=True,
        )
        
        run.metrics["clone_duration_ms"] = int((time.time() - start) * 1000)
        run.stage = "index"
        return repo_path
    
    async def _index_codebase(self, run: BenchmarkRun, repo_path: Path) -> None:
        """Index codebase."""
        import time
        start = time.time()
        
        # Call POST /index/graph
        from backend.services.code_graph import get_code_graph_builder
        
        builder = get_code_graph_builder()
        graph = builder.build_graph(str(repo_path))
        
        run.metrics["index_duration_ms"] = int((time.time() - start) * 1000)
        run.metrics["symbols_count"] = len(graph.symbols)
        run.metrics["files_count"] = len(graph.files)
        run.stage = "plan"
    
    async def _generate_plan(
        self, run: BenchmarkRun, repo_path: Path, scenario: str
    ) -> None:
        """Generate plan."""
        import time
        start = time.time()
        
        # Get scenario definition
        from backend.services.benchmark_scenarios import get_scenario
        
        scenario_def = get_scenario(run.repo, scenario)
        
        # Call POST /ide/plan
        from backend.services.planner import generate_plan
        
        plan = await generate_plan(
            goal=scenario_def["goal"],
            project_root=str(repo_path),
            constraints={},
        )
        
        run.metrics["plan_duration_ms"] = int((time.time() - start) * 1000)
        run.metrics["plan_id"] = plan.plan_id
        run.metrics["risk_score"] = plan.risk_score
        run.metrics["files_count"] = len(plan.files)
        run.stage = "diff"
    
    async def _generate_diffs(self, run: BenchmarkRun, repo_path: Path) -> None:
        """Generate diffs."""
        import time
        start = time.time()
        
        # Call POST /ide/diff
        from backend.services.differ import generate_diffs
        
        diffs = await generate_diffs(
            plan_id=run.metrics["plan_id"],
            project_root=str(repo_path),
        )
        
        run.metrics["diff_duration_ms"] = int((time.time() - start) * 1000)
        run.metrics["diffs_count"] = len(diffs)
        run.metrics["diffs"] = diffs
        run.stage = "apply"
    
    async def _apply_patches(self, run: BenchmarkRun, repo_path: Path) -> None:
        """Apply patches."""
        import time
        start = time.time()
        
        # Call POST /ide/apply
        from backend.services.patcher import get_patcher
        
        patcher = get_patcher()
        result = patcher.apply_patch(
            plan_id=run.metrics["plan_id"],
            worktree_path=str(repo_path),
            diffs=run.metrics["diffs"],
        )
        
        run.metrics["apply_duration_ms"] = int((time.time() - start) * 1000)
        run.metrics["applied_files"] = result.applied_files
        run.metrics["rejected_hunks"] = len(result.rejected_hunks)
        run.stage = "tests"
    
    async def _run_tests(self, run: BenchmarkRun, repo_path: Path) -> None:
        """Run tests."""
        import time
        start = time.time()
        
        # Call POST /run/tests
        from backend.services.test_runner import get_test_runner
        
        runner = get_test_runner()
        result = await runner.run_tests(worktree_path=str(repo_path))
        
        run.metrics["tests_duration_ms"] = int((time.time() - start) * 1000)
        run.metrics["tests_passed"] = result.passed
        run.metrics["tests_failed"] = result.failed
        run.metrics["coverage"] = result.coverage
        run.stage = "report"
    
    async def _generate_report(self, run: BenchmarkRun) -> None:
        """Generate report."""
        # Calculate total duration
        total_duration = sum([
            run.metrics.get("clone_duration_ms", 0),
            run.metrics.get("index_duration_ms", 0),
            run.metrics.get("plan_duration_ms", 0),
            run.metrics.get("diff_duration_ms", 0),
            run.metrics.get("apply_duration_ms", 0),
            run.metrics.get("tests_duration_ms", 0),
        ])
        
        run.metrics["total_duration_ms"] = total_duration
        run.metrics["success"] = run.metrics.get("tests_failed", 1) == 0
        
        # Generate Markdown
        report_md = self._format_markdown_report(run)
        
        # Save report
        report_path = Path(f".agent/benchmark_reports/{run.run_id}.md")
        report_path.parent.mkdir(parents=True, exist_ok=True)
        report_path.write_text(report_md, encoding="utf-8")
        
        run.metrics["report_path"] = str(report_path)
    
    def _format_markdown_report(self, run: BenchmarkRun) -> str:
        """Format Markdown report."""
        return f"""# Benchmark Report: {run.repo}

**Scenario**: {run.scenario}  
**Duration**: {run.metrics['total_duration_ms'] / 1000:.1f}s  
**Success**: {'✅' if run.metrics['success'] else '❌'}  

## Stages
- Clone: {run.metrics.get('clone_duration_ms', 0) / 1000:.1f}s
- Index: {run.metrics.get('index_duration_ms', 0) / 1000:.1f}s ({run.metrics.get('symbols_count', 0)} symbols)
- Plan: {run.metrics.get('plan_duration_ms', 0) / 1000:.1f}s (risk: {run.metrics.get('risk_score', 0):.2f})
- Diff: {run.metrics.get('diff_duration_ms', 0) / 1000:.1f}s ({run.metrics.get('diffs_count', 0)} files)
- Apply: {run.metrics.get('apply_duration_ms', 0) / 1000:.1f}s ({len(run.metrics.get('applied_files', []))} applied)
- Tests: {run.metrics.get('tests_duration_ms', 0) / 1000:.1f}s ({run.metrics.get('tests_passed', 0)} passed, {run.metrics.get('tests_failed', 0)} failed)

## Coverage
- Final: {run.metrics.get('coverage', 0):.1f}%
"""


# Global orchestrator
_orchestrator: BenchmarkOrchestrator | None = None


def get_orchestrator() -> BenchmarkOrchestrator:
    """Get or create global orchestrator."""
    global _orchestrator
    if _orchestrator is None:
        _orchestrator = BenchmarkOrchestrator()
    return _orchestrator
```

---

## 🧪 Testing

### Manual Test

```bash
# 1. Enable features
export FEATURE_BENCHMARK=true
export FEATURE_VCS=true
export FEATURE_DIFFS=true
export FEATURE_TESTS=true
export FEATURE_GRAPH=true
export FEATURE_LLM=true

# 2. Start server
./scripts/dev_up.sh

# 3. Run benchmark
curl -X POST http://localhost:8787/benchmark/run \
  -H "Content-Type: application/json" \
  -d '{
    "repo": "pallets/flask",
    "scenario": "add-type-hints"
  }'

# Response: {"run_id": "abc123", ...}

# 4. Poll status
watch -n 5 'curl -s "http://localhost:8787/benchmark/status?run_id=abc123" | jq'

# 5. Get report
curl "http://localhost:8787/benchmark/report?run_id=abc123"

# 6. Cleanup
curl -X DELETE "http://localhost:8787/benchmark/cleanup?run_id=abc123"
```

---

## ✅ Acceptance Criteria

- ✅ Runs without human input
- ✅ All writes confined to `.agent/benchmarks/**`
- ✅ Produces reproducible metrics
- ✅ Completes in < 5 minutes per repo
- ✅ Generates Markdown + JSON reports
- ✅ Success rate > 90% on curated repos

---

## 📊 Expected Metrics

### Per-Repo Metrics
```json
{
  "repo": "pallets/flask",
  "scenario": "add-type-hints",
  "total_duration_ms": 180000,
  "stages": {
    "clone": {"duration_ms": 15000},
    "index": {"duration_ms": 25000, "symbols": 1523},
    "plan": {"duration_ms": 8000, "risk_score": 0.3},
    "diff": {"duration_ms": 6000, "files": 5},
    "apply": {"duration_ms": 2000, "applied": 5, "rejected": 0},
    "tests": {"duration_ms": 124000, "passed": 450, "failed": 0}
  },
  "success": true,
  "coverage": 87.5
}
```

---

## 🚀 Next Steps

1. **Implement benchmark service** (2-3 days)
2. **Add API routes** (1 day)
3. **Test on 3 repos** (1 day)
4. **Generate reports** (1 day)
5. **Document findings** (1 day)

**Total**: 1-2 weeks

---

**Phase 3.2 will provide quantitative proof that the agent works on real-world codebases!** 🎯

