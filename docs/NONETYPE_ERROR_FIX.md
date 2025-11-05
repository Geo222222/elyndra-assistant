# NoneType Path Error Fix

## Problem
Error: "argument should be a str or an os.PathLike object where _fspath_ returns a str, not 'NoneType'"

This error occurred when sending chat messages without a project_root set. The `_detect_languages_and_frameworks` method was being called with `None` and then trying to create a `Path(None)`, which fails.

## Root Cause
In `backend/agent/core_llm.py`, the code was calling:
```python
languages, frameworks = self._detect_languages_and_frameworks(context.project_root)
```

When `context.project_root` is `None`, this passed `None` to the method, which then tried to do `Path(None)`, causing the error.

## Solution Applied

### 1. Updated Method Signature
Changed `_detect_languages_and_frameworks` to accept `None`:
```python
def _detect_languages_and_frameworks(self, project_root: str | None) -> tuple[list[str], list[str]]:
```

### 2. Added None Check
Added early return if `project_root` is `None`:
```python
if not project_root:
    return [], []
```

### 3. Added Call Site Check
Added check before calling the method:
```python
if context.project_root:
    languages, frameworks = self._detect_languages_and_frameworks(context.project_root)
else:
    languages, frameworks = [], []
```

## Files Modified
- `backend/agent/core_llm.py` - Added None handling

## Testing
After restarting the backend, chat messages should work even when no project_root is set.

## Status
✅ FIXED

