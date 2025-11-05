# Pytest Results Summary

## Test Summary

- **Passed**: 43
- **Failed**: 4
- **Skipped**: 1
- **Warnings**: 57
- **Total Time**: 3.60s

---

## EA Tests Status

### ✅ test_db_models.py - **PASSED**
- All tests passing
- Tests EA database models (EARun, EACandidate)
- Tests relationships and persistence

### ❌ test_engine_smoke.py - **1 FAILED**
- **Failed**: `test_engine_run_with_faked_services`
- **Error**: `UNIQUE constraint failed: ea_runs.id`
- Other tests passing

### ✅ test_fitness.py - **PASSED**
- All tests passing
- Tests fitness calculation logic

### ❌ test_ops.py - **1 FAILED**
- **Failed**: `test_mutate`
- **Error**: `assert 0 >= 1` (no genes changed when mutation expected)
- Other tests passing

### ❌ test_tool_router.py - **NOT FOUND**
- File does not exist in codebase

---

## Slowest 10 Tests

| Test | Duration | Module |
|------|----------|--------|
| 1. `test_ea_run_create` (setup) | 0.04s | `test_db_models.py` |
| 2. `test_engine_run_with_faked_services` | 0.03s | `test_engine_smoke.py` |
| 3. `test_read_file_success` | 0.03s | `test_fs_reader.py` |
| 4. `test_ea_run_create` | 0.02s | `test_db_models.py` |
| 5. `test_list_memory` | 0.02s | `test_memory.py` |
| 6. `test_ea_run_candidate_relationship` | 0.02s | `test_db_models.py` |
| 7. `test_search_memory` | 0.02s | `test_memory.py` |
| 8. `test_ea_run_update` | 0.02s | `test_db_models.py` |
| 9. `test_pinned_memory` | 0.01s | `test_memory.py` |
| 10. `test_delete_memory` | 0.01s | `test_memory.py` |

---

## Failed Tests Analysis

### 1. test_engine_run_with_faked_services ❌

**Location**: `backend/tests/ea/test_engine_smoke.py::test_engine_run_with_faked_services`

**Error**:
```
sqlalchemy.exc.IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: ea_runs.id
[SQL: INSERT INTO ea_runs (id, created_at, updated_at, config_json, status, generation, best_candidate_id, best_fitness) VALUES (?, ?, ?, ?, ?, ?, ?, ?)]
[parameters: ('12a5e8d8', ...)]
```

**Root Cause**:
The test saves the run to DB first (line 270-275), then calls `engine.run()` which also tries to save the run to DB (line 54 in `engine.py`). Since the run already exists, the INSERT fails with UNIQUE constraint error.

**Traceback**:
```
backend\tests\ea\test_engine_smoke.py:279: in test_engine_run_with_faked_services
    state = await engine.run()
backend\agent\ea\engine.py:54: in run
    self._save_run_to_db()
backend\agent\ea\engine.py:397: in _save_run_to_db
    db.commit()
...
sqlite3.IntegrityError: UNIQUE constraint failed: ea_runs.id
```

**Fix**: Handle existing runs in `_save_run_to_db()` - use INSERT OR REPLACE or check if run exists first.

---

### 2. test_mutate ❌

**Location**: `backend/tests/ea/test_ops.py::test_mutate`

**Error**:
```
backend\tests\ea\test_ops.py:105: in test_mutate
    assert genes_changed >= 1
E   assert 0 >= 1
```

**Root Cause**:
The mutation logic (`jitter()`) randomly selects a gene to mutate, but there's no guarantee that it will actually change the value. For example:
- `planner_style` might be "surgical" and random choice is also "surgical"
- `n_files_cap` might be 4 and mutation result is also 4 (within bounds)
- `reasoning_depth` might be 1 and mutation flips it to 2, then back to 1

**Traceback**:
```
backend\tests\ea\test_ops.py:105: in test_mutate
    assert genes_changed >= 1
E   assert 0 >= 1
```

**Fix**: Ensure mutation logic guarantees at least one gene changes, or allow test to retry if no genes changed.

---

### 3. test_list_directory_with_patterns ❌ (Non-EA)

**Location**: `backend/tests/test_fs_reader.py::test_list_directory_with_patterns`

**Error**:
```
backend\tests\test_fs_reader.py:70: in test_list_directory_with_patterns
    assert "main.py" in files
E   AssertionError: assert 'main.py' in ['src\\module.py']
```

**Root Cause**: Test expectation mismatch - file listing doesn't match expected pattern.

---

### 4. test_list_memory ❌ (Non-EA)

**Location**: `backend/tests/test_memory.py::test_list_memory`

**Error**:
```
backend\tests\test_memory.py:55: in test_list_memory
    assert len(all_items) == 3
E   assert 5 == 3
```

**Root Cause**: Test isolation issue - previous test data not cleaned up, resulting in 5 items instead of expected 3.

---

## Warnings Summary

- **DeprecationWarnings**: 57 warnings
  - `datetime.utcnow()` is deprecated (should use `datetime.now(datetime.UTC)`)
  - Pydantic class-based `config` deprecated (should use `ConfigDict`)
  - pytest-asyncio event_loop fixture redefinition
  - Date parsing ambiguity warnings

---

## Proposed Fixes

### Fix 1: test_engine_run_with_faked_services

**File**: `backend/agent/ea/engine.py`

**Location**: `_save_run_to_db()` method (lines 387-399)

**Current Code**:
```python
def _save_run_to_db(self, best: CandidateResult | None) -> None:
    """Update run in database."""
    db = get_db_manager().get_session()
    try:
        run = EARun(
            id=self.run_id,
            config_json=self.config.model_dump(),
            status=self.state.status,
            generation=self.state.generation,
        )
        db.add(run)
        db.commit()
    finally:
        db.close()
```

**Proposed Fix**:
```python
def _save_run_to_db(self, best: CandidateResult | None) -> None:
    """Save or update run in database."""
    db = get_db_manager().get_session()
    try:
        run = db.query(EARun).filter(EARun.id == self.run_id).first()
        if run:
            # Update existing run
            run.config_json = self.config.model_dump()
            run.status = self.state.status
            run.generation = self.state.generation
        else:
            # Create new run
            run = EARun(
                id=self.run_id,
                config_json=self.config.model_dump(),
                status=self.state.status,
                generation=self.state.generation,
            )
            db.add(run)
        db.commit()
    finally:
        db.close()
```

**Reasoning**: Handle case where run already exists (e.g., from test setup), use UPDATE instead of INSERT.

---

### Fix 2: test_mutate

**File**: `backend/agent/ea/schemas.py`

**Location**: `jitter()` method (lines 88-112)

**Current Code**:
```python
def jitter(self) -> "Chromosome":
    """Apply small random mutation."""
    mutated = Chromosome(
        planner_style=self.planner_style,
        n_files_cap=self.n_files_cap,
        test_focus=self.test_focus,
        diff_granularity=self.diff_granularity,
        reasoning_depth=self.reasoning_depth,
    )
    
    # Randomly mutate one gene
    gene = random.choice(["planner_style", "n_files_cap", "test_focus", "diff_granularity", "reasoning_depth"])
    
    if gene == "planner_style":
        mutated.planner_style = random.choice(["surgical", "broad", "refactor"])
    elif gene == "n_files_cap":
        mutated.n_files_cap = max(2, min(6, self.n_files_cap + random.choice([-1, 0, 1])))
    elif gene == "test_focus":
        mutated.test_focus = random.choice(["unit", "integration", "e2e", "auto"])
    elif gene == "diff_granularity":
        mutated.diff_granularity = random.choice(["line", "hunk", "file"])
    elif gene == "reasoning_depth":
        mutated.reasoning_depth = 2 if self.reasoning_depth == 1 else 1
    
    return mutated
```

**Issue**: `random.choice([-1, 0, 1])` for `n_files_cap` can result in no change (0). Similarly, other mutations can randomly select the same value.

**Proposed Fix Option 1**: Ensure at least one gene changes (retry if no change):
```python
def jitter(self) -> "Chromosome":
    """Apply small random mutation."""
    max_attempts = 10
    for attempt in range(max_attempts):
        mutated = Chromosome(
            planner_style=self.planner_style,
            n_files_cap=self.n_files_cap,
            test_focus=self.test_focus,
            diff_granularity=self.diff_granularity,
            reasoning_depth=self.reasoning_depth,
        )
        
        # Randomly mutate one gene
        gene = random.choice(["planner_style", "n_files_cap", "test_focus", "diff_granularity", "reasoning_depth"])
        
        if gene == "planner_style":
            options = ["surgical", "broad", "refactor"]
            mutated.planner_style = random.choice([o for o in options if o != self.planner_style] or options)
        elif gene == "n_files_cap":
            delta = random.choice([-1, 1])  # Always change by ±1
            mutated.n_files_cap = max(2, min(6, self.n_files_cap + delta))
        elif gene == "test_focus":
            options = ["unit", "integration", "e2e", "auto"]
            mutated.test_focus = random.choice([o for o in options if o != self.test_focus] or options)
        elif gene == "diff_granularity":
            options = ["line", "hunk", "file"]
            mutated.diff_granularity = random.choice([o for o in options if o != self.diff_granularity] or options)
        elif gene == "reasoning_depth":
            mutated.reasoning_depth = 2 if self.reasoning_depth == 1 else 1
        
        # Verify at least one gene changed
        if (mutated.planner_style != self.planner_style or
            mutated.n_files_cap != self.n_files_cap or
            mutated.test_focus != self.test_focus or
            mutated.diff_granularity != self.diff_granularity or
            mutated.reasoning_depth != self.reasoning_depth):
            return mutated
    
    # If all attempts failed, force a change
    mutated.reasoning_depth = 2 if self.reasoning_depth == 1 else 1
    return mutated
```

**Proposed Fix Option 2**: Update test to allow retries or accept that mutation might not always change:
```python
# In test_ops.py
def test_mutate():
    original = Chromosome(
        planner_style="surgical",
        n_files_cap=4,
        test_focus="auto",
        diff_granularity="hunk",
        reasoning_depth=1,
    )
    
    cfg = EAConfig(goal="test", project_root="/tmp", seed=42)
    
    # Try mutation up to 10 times to ensure at least one gene changes
    max_attempts = 10
    mutated = None
    for attempt in range(max_attempts):
        mutated = original.jitter()
        genes_changed = sum([
            mutated.planner_style != original.planner_style,
            mutated.n_files_cap != original.n_files_cap,
            mutated.test_focus != original.test_focus,
            mutated.diff_granularity != original.diff_granularity,
            mutated.reasoning_depth != original.reasoning_depth,
        ])
        if genes_changed >= 1:
            break
    
    assert genes_changed >= 1, f"Mutation failed to change any genes after {max_attempts} attempts"
```

**Reasoning**: Option 1 ensures mutation always changes at least one gene. Option 2 makes the test more tolerant of rare cases where mutation doesn't change values.

---

## Minimal Diffs

### Diff 1: Fix _save_run_to_db (UNIQUE constraint)

```diff
--- a/backend/agent/ea/engine.py
+++ b/backend/agent/ea/engine.py
@@ -387,12 +387,21 @@ class EAEngine:
     def _save_run_to_db(self, best: CandidateResult | None) -> None:
-        """Update run in database."""
+        """Save or update run in database."""
         db = get_db_manager().get_session()
         try:
-            run = EARun(
-                id=self.run_id,
-                config_json=self.config.model_dump(),
-                status=self.state.status,
-                generation=self.state.generation,
-            )
-            db.add(run)
+            run = db.query(EARun).filter(EARun.id == self.run_id).first()
+            if run:
+                # Update existing run
+                run.config_json = self.config.model_dump()
+                run.status = self.state.status
+                run.generation = self.state.generation
+            else:
+                # Create new run
+                run = EARun(
+                    id=self.run_id,
+                    config_json=self.config.model_dump(),
+                    status=self.state.status,
+                    generation=self.state.generation,
+                )
+                db.add(run)
             db.commit()
         finally:
             db.close()
```

### Diff 2: Fix jitter mutation (ensure change)

```diff
--- a/backend/agent/ea/schemas.py
+++ b/backend/agent/ea/schemas.py
@@ -95,13 +95,19 @@ class Chromosome:
     def jitter(self) -> "Chromosome":
         """Apply small random mutation."""
+        max_attempts = 10
+        for attempt in range(max_attempts):
             mutated = Chromosome(
                 planner_style=self.planner_style,
                 n_files_cap=self.n_files_cap,
                 test_focus=self.test_focus,
                 diff_granularity=self.diff_granularity,
                 reasoning_depth=self.reasoning_depth,
             )
             
             # Randomly mutate one gene
             gene = random.choice(["planner_style", "n_files_cap", "test_focus", "diff_granularity", "reasoning_depth"])
             
             if gene == "planner_style":
-                mutated.planner_style = random.choice(["surgical", "broad", "refactor"])
+                options = ["surgical", "broad", "refactor"]
+                mutated.planner_style = random.choice([o for o in options if o != self.planner_style] or options)
             elif gene == "n_files_cap":
-                mutated.n_files_cap = max(2, min(6, self.n_files_cap + random.choice([-1, 0, 1])))
+                delta = random.choice([-1, 1])  # Always change by ±1
+                mutated.n_files_cap = max(2, min(6, self.n_files_cap + delta))
             elif gene == "test_focus":
-                mutated.test_focus = random.choice(["unit", "integration", "e2e", "auto"])
+                options = ["unit", "integration", "e2e", "auto"]
+                mutated.test_focus = random.choice([o for o in options if o != self.test_focus] or options)
             elif gene == "diff_granularity":
-                mutated.diff_granularity = random.choice(["line", "hunk", "file"])
+                options = ["line", "hunk", "file"]
+                mutated.diff_granularity = random.choice([o for o in options if o != self.diff_granularity] or options)
             elif gene == "reasoning_depth":
                 mutated.reasoning_depth = 2 if self.reasoning_depth == 1 else 1
             
+            # Verify at least one gene changed
+            if (mutated.planner_style != self.planner_style or
+                mutated.n_files_cap != self.n_files_cap or
+                mutated.test_focus != self.test_focus or
+                mutated.diff_granularity != self.diff_granularity or
+                mutated.reasoning_depth != self.reasoning_depth):
+                return mutated
+        
+        # If all attempts failed, force a change
+        mutated.reasoning_depth = 2 if self.reasoning_depth == 1 else 1
         return mutated
```

---

## Summary

- **EA Tests**: 2 failures in EA tests (engine_smoke, ops)
- **Non-EA Tests**: 2 failures in other tests (fs_reader, memory)
- **test_tool_router.py**: Not found (doesn't exist)

**Fixes Proposed**:
1. ✅ Fix `_save_run_to_db()` to handle existing runs (UPDATE instead of INSERT)
2. ✅ Fix `jitter()` to ensure at least one gene changes during mutation

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

