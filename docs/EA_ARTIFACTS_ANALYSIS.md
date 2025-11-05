# EA Artifacts Persistence Analysis

## Executive Summary

This report analyzes artifact persistence for EA runs and candidates. **Critical finding**: Artifacts are **NOT** persisted to disk per run/candidate under `artifacts/<run_id>/<candidate_id>/` as expected. Artifacts are primarily stored in the database `artifacts_json` column and surfaced via `/ea/status` endpoint.

---

## Artifact Storage Analysis

### Current Implementation

#### ❌ **NOT Persisted to Disk Per Run/Candidate**

**Expected Structure** (NOT IMPLEMENTED):
```
.agent/artifacts/
  └── <run_id>/
      └── <candidate_id>/
          ├── plan.json
          ├── diff.patch
          ├── test.log
          ├── bench.json
          └── security.json
```

**Actual Structure**:
```
.agent/artifacts/
  ├── pytest_{test_id}.log      # Test logs (generic, NOT organized by run/candidate)
  ├── jest_{test_id}.log
  ├── go_{test_id}.log
  └── maven_{test_id}.log
```

**Location**: `backend/services/test_runner.py`, lines 41-42, 218, 278, 332, 393

---

### Artifact Storage in Database

#### 1. Database: `EACandidate.artifacts_json`

**Location**: `backend/db/models.py`, lines 144-189

**Column**: `artifacts_json: Mapped[dict[str, Any]]` (JSON column, default: `{}`)

**Stored Values** (`backend/agent/ea/engine.py`, lines 451-457):
```python
artifacts={
    "plan_id": candidate.plan_id,
    "worktree_path": candidate.worktree_path,
    "diff_path": candidate.diff_path,
    "log_path": candidate.log_path,
    "error": candidate.error,
}
```

**Issue**: `diff_path` and `log_path` are **NEVER SET** in `CandidateResult`:
- `CandidateResult` has fields `diff_path` and `log_path` (lines 133-134 in `schemas.py`)
- But they are **never assigned** in `_evaluate_candidate()` (lines 226-369 in `engine.py`)
- Only `plan_id`, `worktree_path`, and `error` are set

---

### Artifact Files Analysis

#### ❌ **plan.json** - NOT Written

**Status**: Plan is **NOT** persisted as `plan.json` file

**Storage**: Plan is stored in **database** (`Plan` table) with `plan_id`
- **Location**: `backend/services/planner.py`, lines 197-223
- **Table**: `backend/db/models.py`, `Plan` model (lines 101-113)
- **Columns**: `id`, `session_id`, `summary`, `risk_score`, `files_json`, `model`, `input_sha`, `created_at`

**Access**: Via `get_plan(plan_id)` function (`backend/services/planner.py`, line 240)

**In Artifacts**: Only `plan_id` stored in `artifacts_json`, not full plan data

---

#### ❌ **diff.patch** - NOT Written

**Status**: Diffs are **NOT** persisted as `diff.patch` file

**Storage**: Diffs returned as `dict[str, str]` (file_path → unified diff string)
- **Location**: `backend/services/differ.py`, `generate_diffs()` (lines 18-109)
- **Return**: `dict[str, str]` - in-memory only
- **Usage**: Passed directly to `patcher.apply_patch()` (line 301 in `engine.py`)

**In Artifacts**: `diff_path` field exists but is **NEVER SET**

---

#### ⚠️ **test.log** - Written But NOT Organized

**Status**: Test logs **ARE** written, but **NOT** organized by run/candidate

**Location**: `backend/services/test_runner.py`
- **Directory**: `.agent/artifacts/` (line 41-42)
- **Files**:
  - `pytest_{test_id}.log` (line 218)
  - `jest_{test_id}.log` (line 278)
  - `go_{test_id}.log` (line 332)
  - `maven_{test_id}.log` (line 393)

**Test ID Generation**: `test_id = str(uuid.uuid4())[:8]` (line 71)
- **Issue**: Test ID is **random**, NOT based on `run_id` or `candidate_id`
- **Issue**: Test logs are **NOT** organized by run/candidate

**In Artifacts**: `log_path` field exists but is **NEVER SET**

**Test Result**: `TestResult.artifacts` contains list of artifact file paths (line 30-31)
- But these are **NOT** linked back to EA candidate

---

#### ❌ **bench.json** - NOT Written

**Status**: Benchmark results are **NOT** persisted as `bench.json` file

**Implementation**: Benchmark is **simplified calculation**, not actual benchmark run
- **Location**: `backend/agent/ea/engine.py`, lines 321-327
- **Code**: 
  ```python
  # Simplified: assume bench delta is proportional to test pass rate
  # In production, run actual benchmarks
  if candidate.tests_total > 0:
      candidate.bench_delta = (candidate.tests_passed / candidate.tests_total) - 0.5
  else:
      candidate.bench_delta = -0.5
  ```

**Storage**: `bench_delta` stored in `metrics_json`, NOT as separate file

**In Artifacts**: Not present (benchmark not run)

---

#### ❌ **security.json** - NOT Written

**Status**: Security scan results are **NOT** persisted as `security.json` file

**Implementation**: Security scan returns `dict[str, Any]` in-memory only
- **Location**: `backend/services/security_scanner.py`, `scan_security()` (lines 17-203)
- **Storage**: Security scanner **does** persist scans to `.agent/security/{scan_id}.json` (line 151)
- **Issue**: But EA engine **does NOT** capture or persist `scan_id`

**In EA**: Only `security_flags` count stored in `metrics_json`, not full scan result

**In Artifacts**: Not present (only `security_flags` count)

---

## Artifact Surfacing

### Database: `artifacts_json` Column

**Location**: `backend/db/models.py`, `EACandidate.artifacts_json` (line 155)

**Content** (from `_save_candidate_to_db`, lines 451-457):
```python
{
    "plan_id": candidate.plan_id,           # ✅ Set (line 259)
    "worktree_path": candidate.worktree_path, # ✅ Set (line 298)
    "diff_path": candidate.diff_path,       # ❌ NEVER SET
    "log_path": candidate.log_path,         # ❌ NEVER SET
    "error": candidate.error,               # ✅ Set if error occurs
}
```

**Access**: Via `EACandidate.as_dict()` (lines 178-189)
```python
{
    "id": self.id,
    "run_id": self.run_id,
    "generation": self.generation,
    "chromosome": self.chromosome_json,
    "metrics": self.metrics_json,
    "fitness": self.fitness,
    "artifacts": self.artifacts_json,  # ← Artifacts surfaced here
    "created_at": self.created_at.isoformat(),
}
```

---

### API Endpoint: `/ea/status`

**Location**: `backend/api/routes_ea.py`, lines 131-189

**Response Structure**:
```python
{
    "run_id": run_id,
    "status": run.status,
    "generation": run.generation,
    "best_fitness": run.best_fitness,
    "best_candidate_id": run.best_candidate_id,
    "config": run.config_json,
    "candidates": [c.as_dict() for c in candidates],  # ← Includes artifacts
    "source": "system",
    "degraded": False,
}
```

**Candidate Structure** (from `EACandidate.as_dict()`):
```python
{
    "id": "candidate-id",
    "run_id": "run-id",
    "generation": 1,
    "chromosome": {...},
    "metrics": {
        "tests_passed": 5,
        "tests_failed": 1,
        "tests_total": 6,
        "bench_delta": 0.2,
        "confidence": 0.8,
        "files_touched": 3,
        "security_flags": 0,
    },
    "fitness": 0.75,
    "artifacts": {  # ← Artifacts surfaced here
        "plan_id": "plan-123",
        "worktree_path": "/path/to/worktree",
        "diff_path": None,  # ❌ Never set
        "log_path": None,   # ❌ Never set
        "error": None,
    },
    "created_at": "2024-12-27T12:34:56Z",
}
```

---

## Summary Table

| Artifact File | Written? | Location | Organized by Run/Candidate? | Surfaces in DB? | Surfaces in `/ea/status`? |
|---------------|----------|----------|----------------------------|-----------------|---------------------------|
| **plan.json** | ❌ No | N/A (DB only) | N/A | ✅ Yes (`plan_id` in `artifacts_json`) | ✅ Yes |
| **diff.patch** | ❌ No | N/A (in-memory) | N/A | ❌ No (`diff_path` never set) | ❌ No |
| **test.log** | ⚠️ Partial | `.agent/artifacts/{framework}_{test_id}.log` | ❌ No | ❌ No (`log_path` never set) | ❌ No |
| **bench.json** | ❌ No | N/A (simplified calc) | N/A | ✅ Yes (`bench_delta` in `metrics_json`) | ✅ Yes |
| **security.json** | ⚠️ Partial | `.agent/security/{scan_id}.json` | ❌ No (scan_id not captured) | ✅ Yes (`security_flags` in `metrics_json`) | ✅ Yes |

---

## Issues Found

### 1. ❌ **Artifacts NOT Persisted to Disk Per Run/Candidate**

**Expected**: `artifacts/<run_id>/<candidate_id>/` structure

**Actual**: 
- Test logs in `.agent/artifacts/` but NOT organized by run/candidate
- No other artifacts written to disk

### 2. ❌ **diff_path and log_path Never Set**

**Issue**: `CandidateResult.diff_path` and `CandidateResult.log_path` fields exist but are **never assigned** in `_evaluate_candidate()`

**Impact**: `artifacts_json` contains `null` values for these fields

### 3. ❌ **Test Logs Not Linked to Candidates**

**Issue**: Test logs saved with random `test_id`, NOT linked to `run_id` or `candidate_id`

**Impact**: Cannot trace test logs back to EA candidate

### 4. ❌ **Security Scan Not Captured**

**Issue**: Security scanner persists scans to `.agent/security/{scan_id}.json`, but EA engine does NOT capture `scan_id`

**Impact**: Cannot access full security scan results for EA candidates

---

## Recommendations

### High Priority

1. **Implement Artifact Persistence Per Run/Candidate**:
   ```python
   # In _evaluate_candidate():
   artifacts_dir = Path(f".agent/artifacts/{self.run_id}/{candidate_id}")
   artifacts_dir.mkdir(parents=True, exist_ok=True)
   
   # Save plan.json
   plan_file = artifacts_dir / "plan.json"
   plan_file.write_text(json.dumps(plan.model_dump(), indent=2))
   
   # Save diff.patch
   diff_file = artifacts_dir / "diff.patch"
   diff_file.write_text("\n".join(diffs.values()))
   
   # Save test.log (link test_id to candidate)
   test_id = f"{self.run_id}-{candidate_id}"
   # Pass test_id to test_runner
   
   # Save security.json
   security_file = artifacts_dir / "security.json"
   security_file.write_text(json.dumps(scan_result, indent=2))
   
   # Update candidate paths
   candidate.diff_path = str(diff_file)
   candidate.log_path = str(test_log_file)  # After test run
   ```

2. **Fix diff_path and log_path Assignment**:
   ```python
   # After generating diffs:
   diff_path = artifacts_dir / "diff.patch"
   diff_path.write_text("\n".join(diffs.values()))
   candidate.diff_path = str(diff_path)
   
   # After running tests:
   test_log_path = artifacts_dir / "test.log"
   # Copy or link from test_runner artifacts
   candidate.log_path = str(test_log_path)
   ```

3. **Link Test Logs to Candidates**:
   ```python
   # In _evaluate_candidate():
   candidate_id_for_test = f"{self.run_id}-{candidate_id}"  # Generate before test
   
   # Pass to test_runner:
   test_result = await runner.run_tests(
       worktree_path=worktree_path,
       test_id=candidate_id_for_test,  # Use candidate ID
   )
   ```

### Medium Priority

4. **Capture Security Scan ID**:
   ```python
   # In _evaluate_candidate():
   scan_result = await scan_security(...)
   scan_id = scan_result.get("scan_id")  # Capture scan_id
   
   # Save security.json from scan file:
   if scan_id:
       scan_file = Path(f".agent/security/{scan_id}.json")
       security_file = artifacts_dir / "security.json"
       security_file.write_text(scan_file.read_text())
   ```

5. **Implement Benchmark Persistence**:
   ```python
   # When actual benchmarks are implemented:
   if self.config.enable_bench and (generation == self.config.generations - 1):
       bench_result = await run_benchmark(...)
       bench_file = artifacts_dir / "bench.json"
       bench_file.write_text(json.dumps(bench_result, indent=2))
   ```

---

## Conclusion

✅ **Artifacts are surfaced in**:
- Database `artifacts_json` column (partial: plan_id, worktree_path, error)
- `/ea/status` endpoint (returns `candidates` with `artifacts`)

❌ **Artifacts are NOT persisted to disk per run/candidate**:
- No `artifacts/<run_id>/<candidate_id>/` structure
- Test logs saved but NOT organized by run/candidate
- `diff_path` and `log_path` never set

⚠️ **Missing Artifacts**:
- `plan.json` - Not written (plan in DB only)
- `diff.patch` - Not written (diffs in-memory only)
- `test.log` - Written but NOT linked to candidate
- `bench.json` - Not written (simplified calculation)
- `security.json` - Not written (scan_id not captured)

---

**Report Generated**: 2024-12-27  
**Analysis Complete**: ✅  
**Status**: ❌ **Artifacts NOT fully persisted as expected**

