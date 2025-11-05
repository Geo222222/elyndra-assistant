# ToolRouter & EA Service Call Analysis

## ToolRouter/Adapter Search Results

### ToolRegistry (Found, but NOT for EA services)

**Location**: `backend/agent/core.py`

**Class**: `ToolRegistry` (lines 36-61)

**Purpose**: Tool registry for **chat/LLM tool calling**, NOT for EA services

**Registered Tools** (in `Agent._register_tools()`, lines 73-159):
- `read_file` → `fs_reader.read_file_with_retry`
- `list_directory` → `fs_reader.list_directory`
- `search_code` → `code_search.search_code`
- `find_todos` → `code_search.find_todos`
- `vector_search` → `Agent._vector_search_handler`
- `store_memory` → `memory_kv.store_memory`
- `retrieve_memory` → `memory_kv.retrieve_memory`
- `search_memory` → `memory_kv.search_memory`
- `system_info` → `diagnostics.get_system_info`

**Conclusion**: ❌ **No ToolRouter/Adapter for EA services** (planner, differ, patcher, tests, benchmark, security, worktree)

---

## EA Service Calls Analysis

### EAEngine Direct Service Calls

**Location**: `backend/agent/ea/engine.py`, `_evaluate_candidate()` method (lines 226-369)

**Finding**: ⚠️ **All services are called DIRECTLY, bypassing any router**

#### Service Import Pattern (lines 237-242):

```python
# Import services (avoid circular imports)
from backend.services.differ import generate_diffs
from backend.services.patcher import get_patcher
from backend.services.planner import generate_plan
from backend.services.security_scanner import scan_security
from backend.services.test_runner import get_test_runner
from backend.services.worktree import get_worktree_manager
```

#### Service Call Sequence:

1. **Planner** (line 253-257):
   ```python
   plan = await generate_plan(
       goal=self.config.goal,
       project_root=self.config.project_root,
       constraints=constraints,
   )
   ```

2. **Differ** (line 270-273):
   ```python
   diffs = await generate_diffs(
       plan_id=plan.plan_id,
       project_root=self.config.project_root,
   )
   ```

3. **Security Scanner** (line 276-279):
   ```python
   scan_result = await scan_security(
       project_root=self.config.project_root,
       scan_types=["secrets"],
   )
   ```

4. **Worktree Manager** (line 291-296):
   ```python
   manager = get_worktree_manager()
   worktree_info = manager.create_worktree(
       project_root=self.config.project_root,
       base_branch="main",
       plan_id=plan.plan_id,
   )
   ```

5. **Patcher** (line 300-305):
   ```python
   patcher = get_patcher()
   patch_result = patcher.apply_patch(
       plan_id=plan.plan_id,
       worktree_path=worktree_path,
       diffs=diffs,
   )
   ```

6. **Test Runner** (line 313-314):
   ```python
   runner = get_test_runner()
   test_result = await runner.run_tests(worktree_path=worktree_path)
   ```

7. **Benchmark** (line 321-327):
   ```python
   # ⚠️ NOT called directly - Simplified implementation
   # In production, run actual benchmarks
   if candidate.tests_total > 0:
       candidate.bench_delta = (candidate.tests_passed / candidate.tests_total) - 0.5
   else:
       candidate.bench_delta = -0.5
   ```

---

## Service Function Signatures

### 1. Planner: `generate_plan()`

**Location**: `backend/services/planner.py`, line 22

**Expected Signature**:
```python
async def generate_plan(
    goal: str,
    project_root: str,
    constraints: dict[str, Any],
    session_id: str | None = None,
) -> ChangePlan
```

**EAEngine Call** (line 253-257):
```python
plan = await generate_plan(
    goal=self.config.goal,
    project_root=self.config.project_root,
    constraints=constraints,
)
```

**Match**: ✅ **MATCHES** (session_id is optional, not provided)

---

### 2. Differ: `generate_diffs()`

**Location**: `backend/services/differ.py`, line 18

**Expected Signature**:
```python
async def generate_diffs(
    plan_id: str,
    project_root: str,
) -> dict[str, str]
```

**EAEngine Call** (line 270-273):
```python
diffs = await generate_diffs(
    plan_id=plan.plan_id,
    project_root=self.config.project_root,
)
```

**Match**: ✅ **MATCHES** (exact parameter match)

---

### 3. Security Scanner: `scan_security()`

**Location**: `backend/services/security_scanner.py`, line 17

**Expected Signature**:
```python
async def scan_security(
    project_root: str,
    scan_types: list[str] | None = None,
) -> dict[str, Any]
```

**EAEngine Call** (line 276-279):
```python
scan_result = await scan_security(
    project_root=self.config.project_root,
    scan_types=["secrets"],
)
```

**Match**: ✅ **MATCHES** (scan_types provided explicitly)

---

### 4. Worktree Manager: `get_worktree_manager().create_worktree()`

**Location**: `backend/services/worktree.py`, line 28

**Expected Signature**:
```python
def create_worktree(
    self,
    project_root: str,
    base_branch: str,
    plan_id: str | None = None,
) -> dict[str, str]
```

**EAEngine Call** (line 291-296):
```python
manager = get_worktree_manager()
worktree_info = manager.create_worktree(
    project_root=self.config.project_root,
    base_branch="main",
    plan_id=plan.plan_id,
)
```

**Match**: ✅ **MATCHES** (all parameters provided)

---

### 5. Patcher: `get_patcher().apply_patch()`

**Location**: `backend/services/patcher.py`, line 44

**Expected Signature**:
```python
def apply_patch(
    self,
    plan_id: str,
    worktree_path: str,
    diffs: dict[str, str],
    expected_shas: dict[str, str] | None = None,
) -> PatchResult
```

**EAEngine Call** (line 300-305):
```python
patcher = get_patcher()
patch_result = patcher.apply_patch(
    plan_id=plan.plan_id,
    worktree_path=worktree_path,
    diffs=diffs,
)
```

**Match**: ✅ **MATCHES** (expected_shas is optional, not provided)

---

### 6. Test Runner: `get_test_runner().run_tests()`

**Location**: `backend/services/test_runner.py`, line 44

**Expected Signature**:
```python
async def run_tests(
    self,
    worktree_path: str,
    test_pattern: str | None = None,
) -> TestResult
```

**EAEngine Call** (line 313-314):
```python
runner = get_test_runner()
test_result = await runner.run_tests(worktree_path=worktree_path)
```

**Match**: ✅ **MATCHES** (test_pattern is optional, not provided)

---

### 7. Benchmark: `run_benchmark()`

**Location**: `backend/services/benchmark.py`, line 355

**Expected Signature**:
```python
async def run_benchmark(repo_url: str) -> str
```

**EAEngine Usage** (line 321-327):
```python
# ⚠️ NOT CALLED - Simplified implementation
if self.config.enable_bench and (generation == self.config.generations - 1):
    # Simplified: assume bench delta is proportional to test pass rate
    # In production, run actual benchmarks
    if candidate.tests_total > 0:
        candidate.bench_delta = (candidate.tests_passed / candidate.tests_total) - 0.5
    else:
        candidate.bench_delta = -0.5
```

**Match**: ❌ **NOT CALLED** - Benchmark service is bypassed with simplified calculation

---

## Summary Table

| Service | ToolRouter Present? | EAEngine Call Method | Signature Match | Notes |
|---------|---------------------|---------------------|----------------|-------|
| **planner** | ❌ No | Direct: `generate_plan()` | ✅ Match | session_id optional |
| **differ** | ❌ No | Direct: `generate_diffs()` | ✅ Match | Exact match |
| **patcher** | ❌ No | Direct: `get_patcher().apply_patch()` | ✅ Match | expected_shas optional |
| **tests** | ❌ No | Direct: `get_test_runner().run_tests()` | ✅ Match | test_pattern optional |
| **benchmark** | ❌ No | ❌ **NOT CALLED** | N/A | Simplified calculation |
| **security** | ❌ No | Direct: `scan_security()` | ✅ Match | scan_types provided |
| **worktree** | ❌ No | Direct: `get_worktree_manager().create_worktree()` | ✅ Match | All params provided |

---

## Findings

### ✅ Verified

1. **No ToolRouter for EA services**: 
   - ToolRegistry exists but only for chat/LLM tools
   - No adapter/router for planner, differ, patcher, tests, benchmark, security, worktree

2. **All services called directly**:
   - EAEngine imports and calls services directly
   - No abstraction layer or router
   - No dependency injection pattern

3. **Function signatures match**:
   - All service calls match expected signatures
   - Optional parameters handled correctly
   - Return types match expectations

### ⚠️ Issues Found

1. **Benchmark not called directly**:
   - EAEngine uses simplified calculation instead of calling `run_benchmark()`
   - Comment says "In production, run actual benchmarks"
   - Recommendation: Implement actual benchmark call or document why it's simplified

2. **No abstraction layer**:
   - Direct imports create tight coupling
   - Difficult to mock/test services
   - No centralized error handling or logging for service calls

3. **Worktree cleanup pattern**:
   - EAEngine calls `get_worktree_manager()` twice (line 291 and 365)
   - Could use instance variable for efficiency

---

## Recommendations

### High Priority

1. **Implement actual benchmark call**:
   ```python
   # Line 321-327: Replace simplified calculation with:
   if self.config.enable_bench and (generation == self.config.generations - 1):
       from backend.services.benchmark import run_benchmark
       # Run actual benchmark (requires worktree_path as repo_url)
       bench_result = await run_benchmark(worktree_path)
       candidate.bench_delta = bench_result.get("delta", 0.0)
   ```

2. **Consider adding ToolRouter for EA services**:
   - Benefits: Centralized error handling, logging, monitoring
   - Pattern: Similar to `ToolRegistry` but for service functions
   - Example:
     ```python
     class ServiceRouter:
         def register_service(self, name: str, func: Callable, signature: dict):
             # Register service with signature validation
             pass
         
         async def call_service(self, name: str, **kwargs):
             # Validate signature, handle errors, log calls
             pass
     ```

### Medium Priority

3. **Optimize worktree manager access**:
   ```python
   # Store manager as instance variable instead of calling get_worktree_manager() twice
   self.worktree_manager = get_worktree_manager()
   ```

4. **Add service call error handling**:
   - Wrap service calls in try/except blocks
   - Provide meaningful error messages
   - Retry logic for transient failures

### Low Priority

5. **Add service call metrics**:
   - Track call duration
   - Track success/failure rates
   - Log for debugging

6. **Consider dependency injection**:
   - Pass services as constructor parameters
   - Makes testing easier
   - Reduces coupling

---

## Conclusion

- ❌ **No ToolRouter/Adapter for EA services** exists
- ⚠️ **All services called directly** from EAEngine
- ✅ **Function signatures match** service implementations
- ❌ **Benchmark service bypassed** with simplified calculation
- ⚠️ **Tight coupling** - direct imports, no abstraction

**Status**: Services are called correctly but lack abstraction layer. Consider adding ToolRouter for centralized management.

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

