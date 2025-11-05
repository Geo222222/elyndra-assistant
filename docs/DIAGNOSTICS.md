# Elyndra Diagnostic System

## Overview

The diagnostic system provides **read-only checks** to identify common issues without performing any actual work. It diagnoses the three most common problems:

1. **Feature flags off** - Endpoints return 404 because features are disabled
2. **LLM/provider mis-wired** - Configuration errors prevent LLM from working
3. **Routes not bound** - Router modules not imported or registered

## Usage

### Quick Diagnostic Test

Run the diagnostic script:

```powershell
.\test_diagnostics.ps1
```

Or manually test:

```powershell
# Basic health check
irm http://localhost:8000/health

# Feature flags
irm http://localhost:8000/features

# Full diagnostics
irm http://localhost:8000/diagnostics
```

### Using the Diagnostic Endpoint

The `/diagnostics` endpoint performs comprehensive checks:

```powershell
$diag = irm http://localhost:8000/diagnostics
$diag.status        # "healthy" or "issues_found"
$diag.recommendations  # Array of actionable fixes
```

## What Gets Checked

### 1. Feature Flags (`check_feature_flags`)

- Checks all 17 feature flags
- Identifies disabled features
- Warns about missing core features (LLM, Diffs, IDE, VCS, Tests)
- Provides recommendations: `Set FEATURE_XXX=true in .env`

### 2. LLM Provider (`check_llm_provider`)

- Verifies `FEATURE_LLM` is enabled
- Checks provider selection (anthropic|openai|local)
- Validates provider-specific config:
  - **Anthropic**: `ANTHROPIC_API_KEY` required
  - **OpenAI**: `OPENAI_API_KEY` required
  - **Local**: `LOCAL_MODEL_URL` and `MODEL_ID` required
- Attempts to initialize provider (doesn't make API calls)
- Provides specific recommendations based on errors

### 3. Routes (`check_routes`)

- Verifies route modules can be imported
- Checks router objects exist
- Identifies missing route modules
- Warns if routes aren't registered in `app.py`

## Response Format

### Successful Check

```json
{
  "status": "healthy",
  "health": {
    "features": true,
    "llm": true,
    "routes": true
  },
  "features": {
    "features": { "llm": true, "diffs": true, ... },
    "disabled": [],
    "recommendations": [],
    "critical_issues": [],
    "all_core_enabled": true
  },
  "llm": {
    "configured": true,
    "provider": "local",
    "model_id": "deepseek-coder-v2:16b",
    "status": "ready",
    "issues": [],
    "recommendations": ["Provider initialized successfully"],
    "can_test": true
  },
  "routes": {
    "routes": { "/llm": true, "/ide": true, ... },
    "missing": [],
    "all_registered": true,
    "issues": [],
    "recommendations": []
  },
  "recommendations": [],
  "summary": {
    "critical_issues": [],
    "disabled_features": [],
    "llm_issues": [],
    "missing_routes": []
  }
}
```

### Issues Found

```json
{
  "status": "issues_found",
  "health": {
    "features": false,
    "llm": false,
    "routes": true
  },
  "features": {
    "disabled": ["LLM", "DIFFS", "IDE"],
    "recommendations": [
      "Set FEATURE_LLM, FEATURE_DIFFS, FEATURE_IDE=true in .env",
      "Restart backend after changing .env"
    ],
    "critical_issues": [
      "Missing core features: LLM, DIFFS, IDE. These are required for the basic plan→diff→apply→test pipeline."
    ]
  },
  "llm": {
    "configured": false,
    "provider": "local",
    "model_id": "",
    "status": "error",
    "issues": ["MODEL_ID not set"],
    "recommendations": [
      "Set MODEL_ID=deepseek-coder-v2:16b (or your model) in .env",
      "Verify model exists: `ollama list`"
    ]
  },
  ...
}
```

## Common Issues & Fixes

### Issue 1: Feature Flags Off

**Symptom**: `404` on `/llm/complete`, `/ide/plan`, etc.

**Diagnosis**: 
```json
"disabled": ["LLM", "DIFFS"]
```

**Fix**:
```bash
# In .env file
FEATURE_LLM=true
FEATURE_DIFFS=true
FEATURE_IDE=true
FEATURE_VCS=true
FEATURE_TESTS=true

# Then restart backend
python startback.py
```

### Issue 2: LLM Provider Mis-wired

**Symptom**: `500` from `/llm/complete` or provider unavailable error

**Diagnosis**:
```json
"llm": {
  "status": "error",
  "issues": ["LLM provider unavailable: Connection refused"]
}
```

**Fix**:
```bash
# For local provider
MODEL_PROVIDER=local
MODEL_ID=deepseek-coder-v2:16b
LOCAL_MODEL_URL=http://localhost:11434

# Ensure Ollama is running
ollama serve

# Verify model exists
ollama list

# Pull model if missing
ollama pull deepseek-coder-v2:16b
```

### Issue 3: Routes Not Bound

**Symptom**: `404` even when feature flags are on

**Diagnosis**:
```json
"routes": {
  "missing": ["/swarm", "/benchmark"]
}
```

**Fix**:
1. Check `backend/app.py` includes routers:
   ```python
   app.include_router(routes_swarm.router)
   app.include_router(routes_benchmark.router)
   ```
2. Verify route modules exist in `backend/api/`
3. Restart backend

## Integration with Smoke Tests

The diagnostic system integrates with the existing smoke test sequence:

```powershell
# 1. Run diagnostics first (fast, read-only)
.\test_diagnostics.ps1

# 2. If healthy, run full smoke test
.\test_smoke.ps1
```

This helps identify configuration issues before attempting actual operations.

## Design Principles

1. **Read-only**: No actual work is performed
2. **Fast**: Checks configuration only, no API calls
3. **Actionable**: Provides specific recommendations
4. **Safe**: Won't affect running system
5. **Comprehensive**: Checks all three common issue types

## Files

- `backend/services/diagnostics.py` - Diagnostic service implementation
- `backend/app.py` - `/diagnostics` endpoint
- `test_diagnostics.ps1` - PowerShell test script
- `DIAGNOSTICS.md` - This document

## API Endpoints

- `GET /health` - Basic health check with feature flags
- `GET /features` - Alias for `/health` (feature flags only)
- `GET /diagnostics` - Comprehensive diagnostic check

All endpoints return JSON and are safe to call repeatedly.


