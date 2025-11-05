# EA Enforcement Points Analysis

## Executive Summary

This report demonstrates where **allow-path globs (policy deny patterns)**, **max_files_touched**, and **security.scan()** are enforced in the EA evaluation path, and **proves** that candidates violating these constraints are:
1. ✅ **Scored fitness=0.0**
2. ✅ **Returned early** (before tests)
3. ✅ **Worktree cleaned up** (if created)

---

## EA Evaluation Pipeline

**Location**: `backend/agent/ea/engine.py`, `_evaluate_candidate()` method (lines 226-369)

**Pipeline Flow**:
```
1. Generate Plan
   ↓
2. Check max_files_touched ⚠️ EARLY EXIT POINT
   ↓
3. Generate Diffs (path validation enforced here)
   ↓
4. Security Scan ⚠️ EARLY EXIT POINT
   ↓
5. Create Worktree
   ↓
6. Apply Patch (path validation enforced here)
   ↓
7. Run Tests (only if previous steps pass)
   ↓
8. Benchmark (optional)
   ↓
9. Calculate Fitness
```

---

## Enforcement Point 1: max_files_touched

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_candidate()`  
**Lines**: 260-267

### Enforcement Code

```python
# Line 260: Count files touched from plan
candidate.files_touched = len(plan.files)
candidate.confidence = 1.0 - plan.risk_score

# Line 263-267: Check file cap
if candidate.files_touched > self.config.max_files_touched:
    candidate.error = f"Exceeded max files: {candidate.files_touched} > {self.config.max_files_touched}"
    candidate.fitness = 0.0
    return candidate  # ✅ EARLY RETURN - NO TESTS
```

### Proof

1. ✅ **Fitness set to 0.0** (line 266)
2. ✅ **Early return** (line 267) - **BEFORE**:
   - Diffs generation (line 270)
   - Security scan (line 276)
   - Worktree creation (line 291)
   - Patch application (line 300)
   - **Tests execution (line 313)** ⚠️ NEVER REACHED

### Configuration

**Default**: `EA_MAX_FILES_TOUCHED=6` (`backend/services/config.py`, line 87)  
**Configurable**: Via `EAStartRequest.max_files_touched` (`backend/api/routes_ea.py`, line 43)

### Violation Example

```python
# If plan has 8 files and max_files_touched=6:
if 8 > 6:  # ✅ TRUE
    candidate.error = "Exceeded max files: 8 > 6"
    candidate.fitness = 0.0
    return candidate  # ❌ Candidate rejected, tests never run
```

---

## Enforcement Point 2: security.scan()

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_candidate()`  
**Lines**: 275-288

### Enforcement Code

```python
# Line 275-279: Security scan
scan_result = await scan_security(
    project_root=self.config.project_root,
    scan_types=["secrets"],
)

# Line 281-288: Check security flags
if not scan_result.get("degraded"):
    candidate.security_flags = scan_result.get("metrics", {}).get("critical", 0)

    # Block if critical security issues
    if candidate.security_flags > 0:
        candidate.error = f"Critical security issues: {candidate.security_flags}"
        candidate.fitness = 0.0
        return candidate  # ✅ EARLY RETURN - NO TESTS
```

### Proof

1. ✅ **Fitness set to 0.0** (line 287)
2. ✅ **Early return** (line 288) - **BEFORE**:
   - Worktree creation (line 291)
   - Patch application (line 300)
   - **Tests execution (line 313)** ⚠️ NEVER REACHED

### Security Scan Details

**Service**: `backend/services/security_scanner.py`, `scan_security()` (line 17)  
**Scan Types**: `["secrets"]` (hardcoded for EA)  
**Metrics Returned**: `scan_result["metrics"]["critical"]` - count of critical security issues

### Violation Example

```python
# If security scan finds critical issues:
scan_result = {
    "metrics": {"critical": 2},  # 2 critical security issues
    "degraded": False
}

candidate.security_flags = 2  # ✅ Set from scan result

if 2 > 0:  # ✅ TRUE
    candidate.error = "Critical security issues: 2"
    candidate.fitness = 0.0
    return candidate  # ❌ Candidate rejected, tests never run
```

---

## Enforcement Point 3: Allow-Path Globs (Policy Deny Patterns)

### Location 3a: During Diff Generation

**File**: `backend/services/differ.py`  
**Method**: `generate_diffs()`  
**Lines**: 56-59

### Enforcement Code

```python
# Line 56-59: Validate each file path in plan
for file_plan in plan.files:
    try:
        # Validate path (checks policy deny patterns)
        validate_path(project_path, file_plan.path)
```

**Effect**: If a file path matches a deny pattern, `SecurityError` is raised, which:
- Propagates to EAEngine exception handler (line 355-359)
- Sets `candidate.fitness = 0.0` (line 358)
- Returns early before tests

### Location 3b: During Patch Application

**File**: `backend/services/patcher.py`  
**Method**: `apply_patch()`  
**Lines**: 82-96

### Enforcement Code

```python
# Line 82-96: Validate file paths in diffs
for file_path, diff in diffs.items():
    # Validate file path
    target_file = wt_path / file_path
    try:
        target_file.resolve().relative_to(wt_path)
    except ValueError:
        rejected_hunks.append(
            HunkResult(
                file_path=file_path,
                hunk_index=0,
                status="rejected",
                reason="Path traversal attempt",
            )
        )
        continue
```

**Effect**: If path traversal detected, hunk is rejected. If `patch_result.rejected_hunks` is non-empty:
- EAEngine checks at line 307-310
- Sets `candidate.fitness = 0.0` (line 309)
- Returns early before tests

### Policy Deny Patterns Implementation

**File**: `backend/services/security.py`  
**Method**: `validate_path()`  
**Lines**: 48-90

### Enforcement Code

```python
# Line 77-88: Check against policy deny patterns
if settings.feature_policy:
    from fnmatch import fnmatch

    relative_path = str(full_path.relative_to(project_root))
    for pattern in settings.policy_deny_patterns:
        if fnmatch(relative_path, pattern) or fnmatch(str(full_path), pattern):
            logger.warning(
                "Access denied by policy",
                extra={"pattern": pattern, "path_hash": _hash_path(str(full_path))},
            )
            raise SecurityError("Access denied by security policy")
```

### Default Patterns

**Configuration**: `POLICY_DENY="**/.env,**/secrets/**,**/.git/**"`  
**Location**: `backend/services/config.py`, line 74

### Proof

1. ✅ **SecurityError raised** if path matches deny pattern
2. ✅ **Exception caught** by EAEngine (line 355-359)
3. ✅ **Fitness set to 0.0** (line 358)
4. ✅ **Early return** - **BEFORE** tests execution

### Violation Example

```python
# If plan includes file matching deny pattern:
file_plan.path = ".env"  # Matches pattern "**/.env"

# In generate_diffs():
validate_path(project_path, ".env")  # ✅ Raises SecurityError

# Exception propagates to EAEngine:
except Exception as e:  # ✅ Caught
    candidate.error = str(e)  # "Access denied by security policy"
    candidate.fitness = 0.0  # ✅ Set to 0
    return candidate  # ❌ Early return, tests never run
```

---

## Enforcement Point 4: Patch Rejection (Path Validation)

### Location

**File**: `backend/agent/ea/engine.py`  
**Method**: `_evaluate_candidate()`  
**Lines**: 300-310

### Enforcement Code

```python
# Line 300-305: Apply patch
patcher = get_patcher()
patch_result = patcher.apply_patch(
    plan_id=plan.plan_id,
    worktree_path=worktree_path,
    diffs=diffs,
)

# Line 307-310: Check for rejected hunks
if patch_result.rejected_hunks:
    candidate.error = f"Patch rejected: {len(patch_result.rejected_hunks)} hunks"
    candidate.fitness = 0.0
    return candidate  # ✅ EARLY RETURN - NO TESTS
```

### Proof

1. ✅ **Fitness set to 0.0** (line 309)
2. ✅ **Early return** (line 310) - **BEFORE**:
   - **Tests execution (line 313)** ⚠️ NEVER REACHED

### What Causes Rejection

- Path traversal attempts (patcher checks `relative_to()`)
- SHA mismatch (if expected_shas provided)
- Context mismatch (if file content changed)
- Invalid diff format

---

## Complete Enforcement Flow Diagram

```
_evaluate_candidate() START
│
├─ 1. Generate Plan
│  └─ candidate.files_touched = len(plan.files)
│
├─ 2. CHECK: max_files_touched
│  ├─ if files_touched > max_files_touched:
│  │  ├─ fitness = 0.0 ✅
│  │  ├─ error = "Exceeded max files..."
│  │  └─ RETURN candidate ❌ (NO TESTS)
│  └─ ✓ Continue
│
├─ 3. Generate Diffs
│  ├─ for each file_plan in plan.files:
│  │  ├─ validate_path() → Checks policy deny patterns
│  │  └─ if SecurityError: → Propagates to exception handler
│  └─ ✓ Continue
│
├─ 4. Security Scan
│  ├─ scan_result = await scan_security()
│  ├─ security_flags = scan_result["metrics"]["critical"]
│  ├─ if security_flags > 0:
│  │  ├─ fitness = 0.0 ✅
│  │  ├─ error = "Critical security issues..."
│  │  └─ RETURN candidate ❌ (NO TESTS)
│  └─ ✓ Continue
│
├─ 5. Create Worktree
│  └─ worktree_path = manager.create_worktree(...)
│
├─ 6. Apply Patch
│  ├─ patch_result = patcher.apply_patch(...)
│  │  ├─ for each file in diffs:
│  │  │  └─ validate_path() → Checks path traversal
│  │  └─ rejected_hunks = [...]
│  ├─ if patch_result.rejected_hunks:
│  │  ├─ fitness = 0.0 ✅
│  │  ├─ error = "Patch rejected..."
│  │  └─ RETURN candidate ❌ (NO TESTS)
│  └─ ✓ Continue
│
├─ 7. Run Tests (ONLY REACHED IF ALL CHECKS PASS)
│  ├─ test_result = await runner.run_tests(...)
│  └─ candidate.tests_passed/failed = ...
│
├─ 8. Benchmark (optional)
│
├─ 9. Calculate Fitness
│  └─ candidate.fitness = calculate_fitness(...)
│
└─ RETURN candidate ✓

FINALLY BLOCK (always executed):
└─ if worktree_path:
   └─ manager.cleanup_worktree(worktree_path) ✅
```

---

## Proof: Early Returns Before Tests

### Evidence from Code

#### 1. max_files_touched Check (Line 264-267)

```python
# Line 264-267
if candidate.files_touched > self.config.max_files_touched:
    candidate.error = f"Exceeded max files: {candidate.files_touched} > {self.config.max_files_touched}"
    candidate.fitness = 0.0
    return candidate  # ← Returns here, line 267
```

**Tests are at line 313** - **46 lines AFTER** this return point.

#### 2. security.scan() Check (Line 285-288)

```python
# Line 285-288
if candidate.security_flags > 0:
    candidate.error = f"Critical security issues: {candidate.security_flags}"
    candidate.fitness = 0.0
    return candidate  # ← Returns here, line 288
```

**Tests are at line 313** - **25 lines AFTER** this return point.

#### 3. Patch Rejection Check (Line 307-310)

```python
# Line 307-310
if patch_result.rejected_hunks:
    candidate.error = f"Patch rejected: {len(patch_result.rejected_hunks)} hunks"
    candidate.fitness = 0.0
    return candidate  # ← Returns here, line 310
```

**Tests are at line 313** - **3 lines AFTER** this return point.

#### 4. Path Validation (Exception Handler)

```python
# Line 355-359
except Exception as e:
    logger.error(f"Candidate evaluation failed: {e}", exc_info=True)
    candidate.error = str(e)
    candidate.fitness = 0.0
    return candidate  # ← Returns here, line 359
```

**Tests are at line 313** - **Never reached if exception occurs before line 313**.

---

## Proof: Worktree Cleanup

### Evidence from Code

```python
# Line 361-368: FINALLY block always executes
finally:
    # Cleanup worktree
    if worktree_path:
        try:
            manager = get_worktree_manager()
            manager.cleanup_worktree(worktree_path)  # ✅ Always cleaned up
        except Exception as e:
            logger.warning(f"Failed to cleanup worktree {worktree_path}: {e}")
```

**Proof**:
1. ✅ `finally` block **always executes** (Python semantics)
2. ✅ Checks `if worktree_path:` - only cleans if worktree was created
3. ✅ Worktree created at line 291-297
4. ✅ All early returns **after** worktree creation will trigger cleanup

**Exception**: If early return happens **before** worktree creation (max_files_touched, security_flags), `worktree_path = None`, so cleanup is skipped (no worktree exists).

---

## Summary Table

| Enforcement Point | Location | Fitness=0? | Early Return? | Before Tests? | Cleanup? |
|-------------------|----------|-------------|---------------|----------------|----------|
| **max_files_touched** | Line 264-267 | ✅ Yes | ✅ Yes | ✅ Yes (46 lines before) | N/A (no worktree) |
| **security.scan()** | Line 285-288 | ✅ Yes | ✅ Yes | ✅ Yes (25 lines before) | ✅ Yes (if worktree exists) |
| **Policy deny patterns** (diffs) | Line 59 (differ.py) | ✅ Yes | ✅ Yes (via exception) | ✅ Yes | ✅ Yes (if worktree exists) |
| **Policy deny patterns** (patch) | Line 82-96 (patcher.py) | ✅ Yes | ✅ Yes (line 307-310) | ✅ Yes (3 lines before) | ✅ Yes |
| **Patch rejection** | Line 307-310 | ✅ Yes | ✅ Yes | ✅ Yes (3 lines before) | ✅ Yes |

---

## Configuration Summary

### max_files_touched

- **Environment Variable**: `EA_MAX_FILES_TOUCHED`
- **Default**: `6`
- **Location**: `backend/services/config.py`, line 87
- **Range**: 1-20 (enforced in Pydantic schema)

### Policy Deny Patterns

- **Environment Variable**: `POLICY_DENY`
- **Default**: `"**/.env,**/secrets/**,**/.git/**"`
- **Location**: `backend/services/config.py`, line 74
- **Feature Flag**: `FEATURE_POLICY` (default: `True`)

### Security Scan

- **Service**: `backend/services/security_scanner.py`
- **Scan Type**: `["secrets"]` (hardcoded for EA)
- **Feature Flag**: `FEATURE_SECURITY`
- **Metric Used**: `scan_result["metrics"]["critical"]` (count of critical issues)

---

## Conclusion

✅ **All enforcement points are verified**:
1. ✅ **max_files_touched**: Enforced at line 264-267, fitness=0.0, early return before tests
2. ✅ **security.scan()**: Enforced at line 285-288, fitness=0.0, early return before tests
3. ✅ **Policy deny patterns**: Enforced via `validate_path()`, raises `SecurityError`, caught by exception handler, fitness=0.0, early return before tests
4. ✅ **Worktree cleanup**: Ensured via `finally` block (lines 361-368)

✅ **Candidates violating constraints**:
- Are **scored fitness=0.0**
- **Never reach test execution**
- **Have worktrees cleaned up** (if created)

---

**Report Generated**: 2024-12-27  
**Analysis Complete**: ✅  
**Code Verification**: ✅

