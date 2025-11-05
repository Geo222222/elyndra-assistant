# Plan → Diff → Apply → Test Autonomy + Enhancements Implementation Plan

## Overview

This document outlines the implementation plan for three major features:
1. Wire Plan → Diff → Apply → Test autonomy in the UI
2. Lock in Context Budget + Memory v2
3. Harden local tool-calling path

---

## 1. Wire Plan → Diff → Apply → Test Autonomy

### 1.1 PlansPanel Updates

**Changes Needed:**
- Add goal input field (existing)
- Add context selector (new: open files, symbols, search hits, error lines)
- Add risk score display (existing, but enhance)
- Call `/ide/plan` endpoint with full request

**Files to Update:**
- `frontend-react/src/components/panels/PlansPanel.tsx`
- `frontend-react/src/lib/api.ts` (add `ide.plan` method)
- `frontend-react/src/store/index.ts` (update `createPlan` to include context)

**API Endpoint:** `POST /ide/plan` (already exists in `backend/api/routes_ide.py`)

### 1.2 DiffsPanel Updates

**Changes Needed:**
- Monaco Diff Editor per file (already has DiffEditor)
- Apply/Reject buttons per file
- Call `/vcs/prepare` to create worktree
- Call `/ide/apply` to apply selected diffs (worktree-only)

**Files to Update:**
- `frontend-react/src/components/panels/DiffsPanel.tsx`
- `frontend-react/src/lib/api.ts` (add `vcs.prepare`, update `ide.apply`)
- `frontend-react/src/store/index.ts` (update diff state to track per-file selection)

**API Endpoints:**
- `POST /vcs/prepare` (already exists)
- `POST /ide/apply` (already exists)

### 1.3 TestsPanel Updates

**Changes Needed:**
- Call `/run/tests` endpoint
- Display live logs (WebSocket stream or polling)
- Pass/fail gating for PR step
- Show test results with pass/fail counts

**Files to Update:**
- `frontend-react/src/components/panels/TestsPanel.tsx`
- `frontend-react/src/lib/api.ts` (add `run.tests` method)
- `frontend-react/src/store/index.ts` (update tests state for live logs)

**API Endpoint:** `POST /run/tests` (already exists)

### 1.4 Dashboard/Swarm Auto-Task Toggle

**Changes Needed:**
- Add "Auto-Task" toggle to Dashboard or Swarm panel
- When enabled, run deterministic DAG: Plan→Diff→Apply→Test→(PR)
- Enforce caps: max_files_changed, max_hunks, min_confidence, allow_globs
- Show progress and results

**Files to Update:**
- `frontend-react/src/components/panels/DashboardPanel.tsx` or `SwarmPanel.tsx`
- `frontend-react/src/lib/api.ts` (add `auto.task` endpoint - may need backend endpoint)
- `frontend-react/src/store/index.ts` (add auto-task state)

**Backend Endpoint:** May need to create `POST /auto/task` that orchestrates the DAG

### 1.5 Degraded Banner Component

**Changes Needed:**
- Create reusable `<DegradedBanner />` component
- Surface whenever `degraded: true` in any API response
- Show warning with error message
- Use existing degraded banner pattern but make it reusable

**Files to Create/Update:**
- `frontend-react/src/components/DegradedBanner.tsx` (new)
- Update all panels to use DegradedBanner
- Update `frontend-react/src/lib/api.ts` to check for degraded flag

---

## 2. Context Budget + Memory v2

### 2.1 PlansPanel Context Budget

**Changes Needed:**
- Add "Context Budget" meter showing available tokens/snippets
- Show checklist of top 8-12 snippets:
  - Open files (files currently open in editor)
  - Symbol usages (where functions/classes are used)
  - Top search hits (code_search results)
  - Error lines (stack traces, error locations)
- Allow de-selection before plan generation
- Pass selected context to `/ide/plan` endpoint

**Files to Update:**
- `frontend-react/src/components/panels/PlansPanel.tsx`
- `frontend-react/src/lib/api.ts` (context selection in plan request)
- `backend/api/routes_ide.py` (accept context in PlanRequest)
- `backend/services/planner.py` (use context snippets)

**Backend Schema:** Update `PlanRequest` to include:
```python
context_snippets: list[dict] = Field(default_factory=list)  # List of {type, content, path, lines}
context_budget_max: int = Field(default=8000)  # Max tokens
```

### 2.2 MemoryPanel CRUD + Long-term Pinning

**Changes Needed:**
- Add CRUD operations (Create, Read, Update, Delete)
- Add "Pin to long-term" button for important artifacts
- Store pinned items in `vector_longterm.db` (separate from project memory)
- Show pinned items in a dedicated section
- Allow unpinning

**Files to Update:**
- `frontend-react/src/components/panels/MemoryPanel.tsx`
- `frontend-react/src/lib/api.ts` (add `memory.pin`, `memory.unpin`, `memory.delete`, `memory.update`)
- `backend/api/routes_memory.py` (add pin/unpin/delete endpoints)
- `backend/services/memory_kv.py` (support long-term vs project memory)

**Backend Endpoints to Add:**
- `POST /memory/pin` - Pin item to long-term
- `POST /memory/unpin` - Unpin from long-term
- `DELETE /memory/{id}` - Delete memory item
- `PUT /memory/{id}` - Update memory item
- `GET /memory/longterm` - Get all pinned items

---

## 3. Harden Local Tool-Calling Path

### 3.1 JSON Bridge Retries

**Changes Needed:**
- Keep `json_bridge` as primary parser
- Add two retry attempts:
  1. **First retry**: Append "STRICT JSON ONLY" + 1-2 few-shot examples
  2. **Second retry**: Drop temp to 0.0, shrink prompt, restate schema keys
- If JSON still invalid after retries → mark `degraded: true`, show operator controls, never write

**Files to Update:**
- `backend/services/json_bridge.py` (add retry logic with enhanced prompts)
- `backend/services/llm.py` (integrate retries in `LocalProvider.complete` and `stream_complete`)
- `backend/agent/core_llm.py` (handle degraded responses)

**Implementation:**
```python
async def parse_with_retries(llm_output: str, tools: list, max_retries: int = 2):
    for attempt in range(max_retries + 1):
        if attempt == 0:
            parsed = parse_llm_output(llm_output)
        elif attempt == 1:
            # Retry 1: STRICT JSON ONLY + examples
            enhanced_prompt = add_strict_json_instruction(llm_output, tools)
            parsed = parse_llm_output(enhanced_prompt)
        elif attempt == 2:
            # Retry 2: temp=0.0, shrink prompt, restate keys
            enhanced_prompt = add_temperature_zero_instruction(llm_output, tools)
            parsed = parse_llm_output(enhanced_prompt)
        
        if is_valid_json(parsed):
            return parsed
    
    # All retries failed
    return {"degraded": True, "error": "JSON parsing failed after retries"}
```

---

## Implementation Priority

1. **Phase 1**: Degraded banner + basic wiring (PlansPanel → /ide/plan, DiffsPanel → /vcs/prepare → /ide/apply, TestsPanel → /run/tests)
2. **Phase 2**: JSON bridge hardening (retries with STRICT JSON, temp 0.0)
3. **Phase 3**: Context budget + snippet checklist in PlansPanel
4. **Phase 4**: Memory v2 (CRUD + long-term pinning)
5. **Phase 5**: Auto-Task toggle with DAG execution

---

## Testing Checklist

- [ ] PlansPanel calls `/ide/plan` with goal, context, risk constraints
- [ ] DiffsPanel shows Monaco Diff per file with Apply/Reject
- [ ] DiffsPanel calls `/vcs/prepare` then `/ide/apply` (worktree-only)
- [ ] TestsPanel calls `/run/tests` and shows live logs
- [ ] Degraded banners appear when `degraded: true`
- [ ] Auto-Task toggle runs Plan→Diff→Apply→Test→PR DAG
- [ ] Context Budget meter shows available tokens/snippets
- [ ] Snippet checklist allows de-selection before plan
- [ ] MemoryPanel has CRUD operations
- [ ] MemoryPanel can pin to long-term
- [ ] JSON bridge retries work (STRICT JSON, temp 0.0)
- [ ] Degraded mode prevents writes when JSON invalid






