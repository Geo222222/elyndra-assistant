# Implementation Status

## Completed ✅

1. **DegradedBanner Component**
   - Created `frontend-react/src/components/DegradedBanner.tsx`
   - Reusable component for degraded mode warnings
   - Shows yellow banner with dismiss option

2. **API Error Handling**
   - Updated `frontend-react/src/lib/api.ts` to return degraded data instead of throwing
   - Allows UI to gracefully handle degraded responses

3. **JSON Bridge Retries (Structure)**
   - Added `parse_with_retries()` function to `backend/services/json_bridge.py`
   - Implements retry logic with STRICT JSON and temp=0.0 prompts
   - Returns degraded flag when all retries fail

## In Progress 🔄

4. **JSON Bridge Integration**
   - Need to integrate retries into `backend/services/llm.py` LocalProvider
   - Need to call retry prompts back to LLM
   - Need to handle degraded responses in `backend/agent/core_llm.py`

## Remaining 📋

5. **PlansPanel Updates**
   - Add Context Budget meter
   - Add snippet checklist (top 8-12: open files, symbols, search hits, errors)
   - Wire to `/ide/plan` with context selection
   - Use DegradedBanner component

6. **DiffsPanel Updates**
   - Monaco Diff per file with Apply/Reject buttons
   - Wire to `/vcs/prepare` then `/ide/apply` (worktree-only)
   - Track per-file selection state
   - Use DegradedBanner component

7. **TestsPanel Updates**
   - Wire to `/run/tests` endpoint
   - Display live logs (WebSocket or polling)
   - Pass/fail gating for PR step
   - Use DegradedBanner component

8. **Dashboard/Swarm Auto-Task**
   - Add "Auto-Task" toggle
   - Implement DAG: Plan→Diff→Apply→Test→PR
   - Enforce caps: max_files, max_hunks, min_confidence, allow_globs
   - Create backend endpoint if needed

9. **MemoryPanel CRUD + Pinning**
   - Add CRUD operations (Create, Read, Update, Delete)
   - Add "Pin to long-term" button
   - Store in `vector_longterm.db`
   - Add backend endpoints: `/memory/pin`, `/memory/unpin`, `/memory/{id}` (DELETE, PUT), `/memory/longterm`

10. **Full JSON Bridge Retry Integration**
    - Integrate retries into LocalProvider.complete() and stream_complete()
    - Actually call LLM with retry prompts
    - Handle degraded responses (show operator controls, prevent writes)

---

## Next Steps

Priority order:
1. ✅ DegradedBanner (done)
2. ⚠️ JSON bridge retry integration (structure done, need LLM calls)
3. PlansPanel context budget
4. DiffsPanel Apply/Reject per file
5. TestsPanel live logs
6. MemoryPanel CRUD
7. Auto-Task toggle






