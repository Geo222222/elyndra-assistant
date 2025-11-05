# EA Error Handling & Logging Analysis

## Executive Summary

This report traces error handling in EA evaluation: what exceptions are caught, what is logged, and how failed candidates are recorded. It also documents log destinations (console/file) and log levels for EA modules.

---

## Error Handling in EA Evaluation

### Error Handling Layers

The EA evaluation has **3 layers of error handling**:

1. **Run-Level** (`run()` method) - Catches exceptions that crash the entire run
2. **Population-Level** (`_evaluate_population()`) - Catches exceptions from parallel candidate evaluations
3. **Candidate-Level** (`_evaluate_candidate()`) - Catches exceptions during individual candidate evaluation

---

## Layer 1: Run-Level Error Handling

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `run()`  
**Lines**: 45-179

### Exception Handling

```python
# Lines 52-179
try:
    # Run EA evolution loop
    ...
except Exception as e:
    logger.error(f"EA run {self.run_id} failed: {e}", exc_info=True)
    self.state.status = "failed"
    self.state.error = str(e)
    self._update_run_in_db(None)
    
    await self._emit_event(
        "ea.done",
        {
            "run_id": self.run_id,
            "status": "failed",
            "error": str(e),
        },
    )
    
    raise  # Re-raise exception
```

### Exceptions Caught

- **Type**: `Exception` (catches all exceptions)
- **Examples**:
  - Database errors
  - Service initialization failures
  - Network errors (for LLM calls)
  - File system errors
  - Any unexpected errors during run execution

### What Is Logged

- **Level**: `ERROR`
- **Message**: `"EA run {run_id} failed: {e}"`
- **Exception Info**: `exc_info=True` (includes full traceback)
- **Logger**: `backend.agent.ea.engine` (line 17)

### How Failed Run Is Recorded

1. **RunState** (`self.state`):
   - `status = "failed"` (line 166)
   - `error = str(e)` (line 167)

2. **Database** (`EARun` table):
   - Updated via `_update_run_in_db(None)` (line 168)
   - `status` column set to `"failed"`

3. **WebSocket Event** (`ea.done`):
   - Event emitted with `status: "failed"` and `error: str(e)` (lines 170-177)

4. **Exception Re-raised**:
   - Exception is **re-raised** (line 179) to notify caller

---

## Layer 2: Population-Level Error Handling

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_population()`  
**Lines**: 192-224

### Exception Handling

```python
# Lines 208-224
# Evaluate in parallel with bounded concurrency
tasks = [evaluate_with_semaphore(c) for c in population]
evaluated = await asyncio.gather(*tasks, return_exceptions=True)

# Filter out exceptions
results = []
for idx, result in enumerate(evaluated):
    if isinstance(result, Exception):
        logger.error(f"Candidate {idx} evaluation failed: {result}")
        # Keep original candidate with zero fitness
        population[idx].fitness = 0.0
        population[idx].error = str(result)
        results.append(population[idx])
    else:
        results.append(result)

return results
```

### Exceptions Caught

- **Type**: Any exception raised during candidate evaluation
- **Mechanism**: `asyncio.gather(..., return_exceptions=True)` (line 210)
- **Examples**:
  - Exceptions from `_evaluate_candidate()` that weren't caught
  - Task cancellation errors
  - Timeout errors
  - Any unexpected errors during parallel evaluation

### What Is Logged

- **Level**: `ERROR`
- **Message**: `"Candidate {idx} evaluation failed: {result}"`
- **Exception Info**: **NO** (`exc_info` not set)
- **Logger**: `backend.agent.ea.engine` (line 17)

**Note**: Full traceback is **NOT** logged at this level (only exception string)

### How Failed Candidate Is Recorded

1. **CandidateResult** (`population[idx]`):
   - `fitness = 0.0` (line 218)
   - `error = str(result)` (line 219)

2. **Database**:
   - Candidate saved via `_save_candidate_to_db()` with `fitness=0.0` and `error=str(result)`
   - Saved to `EACandidate` table with `artifacts_json["error"]` field

3. **Population**:
   - Failed candidate is **kept** in population (line 220)
   - Returns population with failed candidates having `fitness=0.0`

---

## Layer 3: Candidate-Level Error Handling

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_candidate()`  
**Lines**: 226-369

### Exception Handling

#### Main Try-Except Block

```python
# Lines 246-359
try:
    # 1. Generate plan
    plan = await generate_plan(...)
    
    # 2. Check file cap
    if candidate.files_touched > self.config.max_files_touched:
        candidate.error = f"Exceeded max files: ..."
        candidate.fitness = 0.0
        return candidate
    
    # 3. Generate diffs
    diffs = await generate_diffs(...)
    
    # 4. Security scan
    if candidate.security_flags > 0:
        candidate.error = f"Critical security issues: ..."
        candidate.fitness = 0.0
        return candidate
    
    # 5. Apply in worktree
    ...
    
    # 6. Run tests
    ...
    
    # 7. Calculate fitness
    candidate.fitness = calculate_fitness(...)
    candidate.success = True
    
    return candidate

except Exception as e:
    logger.error(f"Candidate evaluation failed: {e}", exc_info=True)
    candidate.error = str(e)
    candidate.fitness = 0.0
    return candidate

finally:
    # Cleanup worktree
    if worktree_path:
        try:
            manager = get_worktree_manager()
            manager.cleanup_worktree(worktree_path)
        except Exception as e:
            logger.warning(f"Failed to cleanup worktree {worktree_path}: {e}")
```

### Exceptions Caught

- **Type**: `Exception` (catches all exceptions)
- **Examples**:
  - `ValueError` from `generate_plan()` (invalid project root, LLM failures)
  - `ValueError` from `generate_diffs()` (plan not found, invalid paths)
  - `SecurityError` from `validate_path()` (path traversal, policy deny)
  - `ValueError` from `get_worktree_manager().create_worktree()` (Git errors)
  - `ValueError` from `get_patcher().apply_patch()` (invalid worktree path)
  - `ValueError` from `get_test_runner().run_tests()` (test execution failures)
  - Any unexpected errors during evaluation pipeline

### Explicit Error Conditions (Non-Exception)

1. **File Cap Violation** (lines 264-267):
   ```python
   if candidate.files_touched > self.config.max_files_touched:
       candidate.error = f"Exceeded max files: {candidate.files_touched} > {self.config.max_files_touched}"
       candidate.fitness = 0.0
       return candidate
   ```

2. **Security Flags** (lines 285-288):
   ```python
   if candidate.security_flags > 0:
       candidate.error = f"Critical security issues: {candidate.security_flags}"
       candidate.fitness = 0.0
       return candidate
   ```

3. **Patch Rejection** (lines 307-310):
   ```python
   if patch_result.rejected_hunks:
       candidate.error = f"Patch rejected: {len(patch_result.rejected_hunks)} hunks"
       candidate.fitness = 0.0
       return candidate
   ```

### What Is Logged

#### Exception Logging (line 356)

- **Level**: `ERROR`
- **Message**: `"Candidate evaluation failed: {e}"`
- **Exception Info**: `exc_info=True` (includes full traceback)
- **Logger**: `backend.agent.ea.engine` (line 17)

#### Cleanup Warning (line 368)

- **Level**: `WARNING`
- **Message**: `"Failed to cleanup worktree {worktree_path}: {e}"`
- **Exception Info**: **NO** (`exc_info` not set)
- **Logger**: `backend.agent.ea.engine` (line 17)

**Note**: Cleanup failures are logged as warnings, not errors (worktree cleanup failure is non-critical)

### How Failed Candidate Is Recorded

1. **CandidateResult** (`candidate`):
   - `error = str(e)` (line 357)
   - `fitness = 0.0` (line 358)
   - `success = False` (default, not explicitly set)
   - Returns candidate with error set

2. **Database** (`_save_candidate_to_db()`, lines 451-457):
   ```python
   artifacts={
       "plan_id": candidate.plan_id,
       "worktree_path": candidate.worktree_path,
       "diff_path": candidate.diff_path,
       "log_path": candidate.log_path,
       "error": candidate.error,  # ← Error stored here
   }
   ```
   - Saved to `EACandidate.artifacts_json["error"]` column
   - `fitness = 0.0` saved to `EACandidate.fitness` column

3. **WebSocket Event** (`ea.candidate`, lines 336-351):
   - **Note**: Failed candidates are **NOT** emitted via WebSocket event
   - Only successful candidates (`candidate.success = True`) emit `ea.candidate` event
   - Failed candidates are only saved to database

---

## Exception Handling in Finally Block

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_candidate()`  
**Lines**: 361-368

### Exception Handling

```python
finally:
    # Cleanup worktree
    if worktree_path:
        try:
            manager = get_worktree_manager()
            manager.cleanup_worktree(worktree_path)
        except Exception as e:
            logger.warning(f"Failed to cleanup worktree {worktree_path}: {e}")
```

### Exceptions Caught

- **Type**: `Exception` (catches all exceptions during cleanup)
- **Examples**:
  - Git command errors
  - File system errors
  - Permission errors

### What Is Logged

- **Level**: `WARNING`
- **Message**: `"Failed to cleanup worktree {worktree_path}: {e}"`
- **Exception Info**: **NO** (`exc_info` not set)
- **Logger**: `backend.agent.ea.engine` (line 17)

**Note**: Cleanup failures are **non-critical** and don't affect candidate result

---

## Logging Configuration

### Logging Setup

**File**: `backend/services/logging.py`  
**Function**: `setup_logging()`  
**Lines**: 33-44

```python
def setup_logging(level: str = "INFO") -> None:
    """Configure structured logging."""
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(StructuredFormatter())

    root_logger = logging.getLogger()
    root_logger.setLevel(level)
    root_logger.addHandler(handler)

    # Suppress noisy loggers
    logging.getLogger("uvicorn.access").setLevel(logging.WARNING)
    logging.getLogger("httpx").setLevel(logging.WARNING)
```

### Log Destinations

| Destination | Type | Handler | Formatter |
|-------------|------|---------|-----------|
| **Console** | `stdout` | `StreamHandler` | `StructuredFormatter` (JSON) |
| **File** | ❌ **NOT CONFIGURED** | N/A | N/A |

**Finding**: ❌ **No file logging configured** - All logs go to `stdout` only

### Log Format

**Formatter**: `StructuredFormatter` (JSON format)

**Structure**:
```json
{
    "timestamp": "2024-12-27T12:34:56.789Z",
    "level": "ERROR",
    "logger": "backend.agent.ea.engine",
    "message": "Candidate evaluation failed: ValueError(...)",
    "exception": "Traceback (most recent call last):\n  ..."
}
```

### Log Level Configuration

**Default Level**: `INFO` (line 33)

**Logger Levels by Module**:

| Module | Logger Name | Default Level | Usage |
|--------|-------------|---------------|-------|
| **engine.py** | `backend.agent.ea.engine` | `INFO` | Run-level, population-level, candidate-level errors |
| **fitness.py** | `backend.agent.ea.fitness` | `INFO` | `DEBUG` for fitness calculations |
| **ops.py** | `backend.agent.ea.ops` | `INFO` | `DEBUG` for generation creation |

### EA Module Log Levels

#### backend.agent.ea.engine

**Logger**: `backend.agent.ea.engine` (line 17)

**Log Levels Used**:
- `INFO` (lines 41, 74, 114, 136, 160, 183, 469):
  - Run initialization
  - Generation progress
  - Run completion
  - Population seeding
  - Run stopping

- `ERROR` (lines 165, 216, 356):
  - Run failures
  - Population-level candidate failures
  - Candidate-level evaluation failures

- `WARNING` (line 368):
  - Worktree cleanup failures

#### backend.agent.ea.fitness

**Logger**: `backend.agent.ea.fitness` (line 8)

**Log Levels Used**:
- `DEBUG` (line 82):
  - Fitness calculation details (tests pass rate, bench improvement, confidence, files touched, security flags)

#### backend.agent.ea.ops

**Logger**: `backend.agent.ea.ops` (line 9)

**Log Levels Used**:
- `DEBUG` (line 229):
  - Next generation creation details

---

## Summary Table: Error Handling

| Layer | Location | Exception Type | Log Level | Exception Info | Candidate Recorded? | Database Saved? | WebSocket Event? |
|-------|----------|----------------|-----------|----------------|---------------------|-----------------|------------------|
| **Run-Level** | `run()` | `Exception` | `ERROR` | ✅ `exc_info=True` | N/A | ✅ `EARun.status="failed"` | ✅ `ea.done` with error |
| **Population-Level** | `_evaluate_population()` | `Exception` (from gather) | `ERROR` | ❌ No | ✅ `fitness=0.0`, `error=str(result)` | ✅ Saved via `_save_candidate_to_db()` | ❌ No |
| **Candidate-Level** | `_evaluate_candidate()` | `Exception` | `ERROR` | ✅ `exc_info=True` | ✅ `fitness=0.0`, `error=str(e)` | ✅ Saved via `_save_candidate_to_db()` | ❌ No (only successful emit) |
| **Cleanup** | `finally` block | `Exception` | `WARNING` | ❌ No | ❌ N/A (cleanup only) | ❌ N/A | ❌ N/A |

---

## Summary Table: Explicit Error Conditions

| Condition | Location | Error Message | Logged? | Candidate Recorded? | Database Saved? |
|-----------|----------|---------------|---------|---------------------|-----------------|
| **File Cap Violation** | Line 264-267 | `"Exceeded max files: {count} > {max}"` | ❌ No | ✅ `fitness=0.0`, `error=message` | ✅ Yes |
| **Security Flags** | Line 285-288 | `"Critical security issues: {count}"` | ❌ No | ✅ `fitness=0.0`, `error=message` | ✅ Yes |
| **Patch Rejection** | Line 307-310 | `"Patch rejected: {count} hunks"` | ❌ No | ✅ `fitness=0.0`, `error=message` | ✅ Yes |

**Note**: Explicit error conditions are **NOT logged** - they're only recorded in candidate result and database

---

## Summary Table: Log Destinations

| Module | Logger Name | Destination | Format | Default Level |
|--------|-------------|-------------|--------|---------------|
| **engine.py** | `backend.agent.ea.engine` | `stdout` (console) | JSON | `INFO` |
| **fitness.py** | `backend.agent.ea.fitness` | `stdout` (console) | JSON | `INFO` |
| **ops.py** | `backend.agent.ea.ops` | `stdout` (console) | JSON | `INFO` |

**Finding**: ❌ **No file logging configured** - All EA logs go to `stdout` only

---

## Recommendations

### High Priority

1. **Add File Logging**:
   ```python
   # In setup_logging():
   log_file = Path(".agent/logs") / f"ea_{datetime.now().strftime('%Y%m%d')}.log"
   log_file.parent.mkdir(parents=True, exist_ok=True)
   
   file_handler = logging.FileHandler(log_file)
   file_handler.setFormatter(StructuredFormatter())
   root_logger.addHandler(file_handler)
   ```

2. **Log Explicit Error Conditions**:
   ```python
   # Line 265:
   if candidate.files_touched > self.config.max_files_touched:
       logger.warning(f"Candidate exceeded max files: {candidate.files_touched} > {self.config.max_files_touched}")
       candidate.error = ...
   ```

3. **Add Exception Info to Population-Level Logging**:
   ```python
   # Line 216:
   logger.error(f"Candidate {idx} evaluation failed: {result}", exc_info=True)
   ```

### Medium Priority

4. **Emit WebSocket Events for Failed Candidates**:
   ```python
   # After saving failed candidate:
   await self._emit_event(
       "ea.candidate",
       {
           "run_id": self.run_id,
           "id": candidate_id,
           "generation": generation,
           "fitness": 0.0,
           "error": candidate.error,
       },
   )
   ```

5. **Add Structured Error Context**:
   ```python
   # Log with extra context:
   logger.error(
       f"Candidate evaluation failed: {e}",
       exc_info=True,
       extra={
           "run_id": self.run_id,
           "generation": generation,
           "candidate_id": candidate_id,
       },
   )
   ```

---

## Conclusion

✅ **Error Handling**:
- **3 layers** of error handling (run, population, candidate)
- **All exceptions caught** at appropriate levels
- **Failed candidates recorded** with `fitness=0.0` and `error` message
- **Database persistence** for all failed candidates

✅ **Logging**:
- **Structured JSON logging** to `stdout`
- **Exception tracebacks** logged at run-level and candidate-level
- **Multiple log levels** used (INFO, ERROR, WARNING, DEBUG)

❌ **Missing**:
- **File logging** not configured
- **Explicit error conditions** not logged
- **Population-level logging** lacks exception info
- **Failed candidates** not emitted via WebSocket events

---

**Report Generated**: 2024-12-27  
**Analysis Complete**: ✅  
**Status**: ✅ **Error handling robust, logging configuration needs enhancement**

